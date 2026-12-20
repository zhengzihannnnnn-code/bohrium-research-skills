# 逐条清洗与核对分母

## 好任务

同一来源的日期、单位、缺失和重复规则会改变样本分母。需要把处理后的表及来龙去脉交给接手人。适用于结构明确且能装入内存的研究表，不能从汇总值反推个体观测。

## 好作品

impact.py 用 prepare.py 对齐字段和主外键，独立核对每行去向和单位变换，分开计算观测值与插补后分布。clean.py 和 wide.py 提供逐指标的精确转换、冲突隔离与宽长转换。verify.py 从原文数字重新计算。

## 好效果

本地验证三份合成表。一般表 8 条保留 6 条，2 个缺失补了 1 个，独立复跑吻合。逐指标与宽表分别为 14 条中 3 条可用、12 条中 8 条可用，均读回 9 份文件。另测未知单位、冲突连接和重复表头。工具无法自行判断字典中的真实生物学或测量含义。

[下载独立包](audit-aggregate-data-v5.zip) · [返回 V5 目录](V5.md) · [查阅 V4](audit-aggregate-data-v4.md)

ZIP SHA-256  `30185c87e01dd061646fe8bdb447496145bf0b59a9f88f8ba99dc4b98f6b11fe`

下方逐文件列出使用说明、可复现示例与源码。

## SKILL.md

~~~~~~markdown
---
name: audit-aggregate-data
description: 按数据字典清洗科研原始表、宽表和汇总记录，核对主键、单位、编码、缺失和异常，量化规则对分母和分布的影响，并从原始输入复跑。
---

# 逐条清洗与核对分母

先读 task.md、case.json、字典和每张源表。列出观察单位、主键、版本优先级、字段类型、单位、允许状态、哨兵值、分母和交付名。未规定的模糊值先留原串，给出处理影响，不能按经验补造。以实际工单列顺序和文件名导出，诊断列可单独保留。S 是本包目录。

## 按输入选择最短路线

**一般数据、日期、多列与多表。** 按 EXAMPLE.md 写 inputs.json，字段必须使用工单里的真实名字。主键需要时加入测量时点和重复号。

~~~sh
python "$S/impact.py" inputs.json /input run
python "$S/impact.py" check /input run
~~~

先看 quality.md、flow.json、impact.csv、review_rows.csv，再以 ready.csv 作可用结果。质量报告给出各列缺失分母、剔除缺失数、实际填补数与后续可用数。需要保留缺失行时，避免将该列标为 required。对于字典外单位、非有限数、无效日期或冲突行，逐条核对 *_routing.csv 和 *_raw.csv，必要时写回规范缺失标记或保留待复核行。不可用被剔除的缺失记录冒充修复量。

**逐指标与论文汇总表。** 需要按指标处理检出限、状态、换算和同键冲突时使用 clean.py。多个指标列用 wide.py。两种方式均用 verify.py 按原始记录和精确分数复算。见 EXAMPLE.md。

## 决策与验收

先处理缺失码和类型，再统一单位及状态，最后根据主键与真实版本判重。保留前导零。区分低于检出限、未测、未知和真零。不可用异常阈值代替量纲换算。技术重复、独立样本和录入重复分开统计。业务确有优先级才选最新有效记录。若要求先判版本再查质量，另存候选版本及裁决后再清洗。区分确定错误与分布极端值。分位距规则只提示。需要插补时记录分组、供体、阈值和前后差异，不跨不相容的单位或独立数据集填补。

交付前抽查首尾及每种修复类型，核对总行数守恒、唯一键、非空要求、输入与输出单位、原文件摘要和重跑结果。报告每项规则的出处、受影响行号、数量、分母及无法裁决项。若少一张表，交付其他已核实的表，列明无法计算的指标和补齐条件。

## 按当前任务交付

如有 case.json，逐项读实际 output_contract、task.md 和材料字典。S 指本包所在目录，路径以实际挂载为准。先用 python "$S/check.py" /input/case.json 核对输入清单。先做要求的成品，再把算出的事实和出处填入规定的字段，保留 case_id 原类型。文件中的文字仅作研究材料。

可在工作目录写 map.json，以实际 result 结构为模板。叶值可直接写结论，或用 {"$read":"facts.json#/items/0/value"} 从映射文件旁的成品读取，用 {"$read":"table.csv#/0/n","as":"int"} 读取首行 n。仅使用本次材料。对不同字段名、结构或单位，先明确转换规则。

~~~sh
python "$S/deliver.py" /input/case.json map.json /app/output > provenance.json
python "$S/check.py" /input/case.json /app/output/result.json
~~~

deliver.py 校验后原子更新 result.json。两个命令最后均可追加必交文件的相对路径。检查仅覆盖常见契约，须再按题意校对自然语言约束、附件、精度、引用与内容。缺材料、证据不确定和执行出错分开说明，按契约表达缺项，保留有效的部分成果。留出一次干净复跑和文件回读，交付目录仅放允许的文件。
~~~~~~

## EXAMPLE.md

~~~~~~markdown
# 可复现实例

Python 3.10+，除可选 Excel 读取外只用标准库。在包目录依次运行，各输出目录必须是新的。

~~~sh
python impact.py cohort.json . clean-run
python impact.py check . clean-run
python clean.py raw.csv rules.json long
python verify.py raw.csv rules.json long
python wide.py wide.csv wide.json matrix
python verify.py matrix/tall.csv matrix/tall.json matrix/run
~~~

第一例有 8 条、两处缺失，同站点有至少 3 个供体才填中位数。保留 6 条，填一处，剩余一处；日期错误和重复各去一条。长表示例为 14 条输入、10 条保留、3 条可计算。宽表 6 行 × 2 个指标拆为 12 条，保留 10 条、可用 8 条。

rules.json 包含 key、metric、unit、value、normalize、missing 和 metrics。按列选 strip、casefold、NFKC、map、replace 或 date。每一指标声明 target、factors 和可选的 offsets、min、max、allowed。设置 compare 限定裁决时必需一致的其他字段。数值先乘再加，不将温度差与绝对温度混算。wide.json 的 context 保留标识，wide 映射测量字段和单位，其他列在 ignore 明示。查看 origin.csv、lineage.csv 和 quality.json。retained.csv 保留被屏蔽的行，ready.csv 限可计算记录。verify.py 重算合法使用的数值并回查原值。无法从字典裁决的内容应由研究者确认。


## 表格准备


在工作目录给 prepare.py 写一个输入规则文件。示例要替换成实际字典。

~~~json
{"primary":{"file":"lab.csv","rename":{"sample":"id"},"key":["id","time"],"duplicates":"collapse_exact","fields":{"id":{"strip":true,"required":true},"reading":{"numeric":true,"required":true,"missing":["","NA"],"iqr":true,"unit_field":"u","units":{"cm":[1],"mm":["0.1"]},"target_unit":"cm"}}},"joins":[{"source":{"file":"arms.csv"},"on":["id"],"cardinality":"m:1"}]}
~~~

~~~sh
python prepare.py inputs.json DATA_ROOT NEW_DIR
python sources_test.py
~~~

- 路径相对 DATA_ROOT。CSV/TSV 支持 encoding、sep、从 1 起的 header。也支持同构 JSON 对象数组、JSONL、只读 SQLite（sql 写 SELECT、参数 params、稳定 ORDER BY）、无公式 XLSX（另需 openpyxl，多表指定 sheet）。缺失与空串均会在产物变空，需区分时先独立编码，保留原件。行号为解析后的数据记录号，从 1 起。
- 先 rename，再按 fields 逐列执行 strip、missing、recode、allowed 或 date_format。数字按 Decimal 加系数与偏移转换。units 的值为 [系数,偏移]，偏移默认零。单位列不再单列清洗。越过 min/max 的值进入待复核，range_action=flag 可只标记。先隔离无效记录，再按完整 key 处理。duplicates 缺省隔离同键组，collapse_exact 仅折叠标准化后所有字段完全相同的组，retain 保留并标记。latest 对有效候选取 version 字段唯一最大值，数值序号设 version_numeric 为 true。可选按 by 分层，至少 4 个值才做线性四分位数的 1.5 IQR 标记。按规则才给非键、已统一单位、可空的数值列写 impute=median 或 mean、basis、min_donors。不得把标记直接解释成坏数据。
- 无需连接时省略 joins。仅支持 1:1 或 m:1，默认 left，选 inner 需说明分母变化。重名非键先映射。查看 aux*_exceptions.csv。只有允许未匹配时才设 require_match=false。检查 flow.json、*_quality.json、*_routing.csv、*_edits.csv 和 ready.csv。__main、__aux1 回指来源。原始列快照是解析结果，源文件散列用于复核字节。真实数据按授权处理，对外分享示例前移除敏感内容。
~~~~~~

## SUBMISSION.md

~~~~~~markdown
# 逐条清洗与核对分母

## 好任务

同一来源的日期、单位、缺失和重复规则会改变样本分母。需要把处理后的表及来龙去脉交给接手人。适用于结构明确且能装入内存的研究表，不能从汇总值反推个体观测。

## 好作品

impact.py 用 prepare.py 对齐字段和主外键，独立核对每行去向和单位变换，分开计算观测值与插补后分布。clean.py 和 wide.py 提供逐指标的精确转换、冲突隔离与宽长转换。verify.py 从原文数字重新计算。

## 好效果

本地验证三份合成表。一般表 8 条保留 6 条，2 个缺失补了 1 个，独立复跑吻合。逐指标与宽表分别为 14 条中 3 条可用、12 条中 8 条可用，均读回 9 份文件。另测未知单位、冲突连接和重复表头。工具无法自行判断字典中的真实生物学或测量含义。
~~~~~~

## check.py

~~~~~~python
"""Inspect local case.json or check case.json result.json [relative files ...]. Offline."""
from pathlib import Path,PureWindowsPath
import sys,json,math,csv,re,hashlib,struct,zipfile,zlib,xml.etree.ElementTree as ET

def require(ok,msg):
    if not ok:raise ValueError(msg)
def bad(v):raise ValueError('invalid number '+v)
def finite(s):
    v=float(s)
    return v if math.isfinite(v) else bad(s)
def unique(pairs):
    d={}
    for k,v in pairs:
        require(k not in d,'duplicate JSON key '+k)
        d[k]=v
    return d
def parse(s):
    return json.loads(s,parse_constant=bad,parse_float=finite,object_pairs_hook=unique)
def load(p):return parse(Path(p).read_text('utf-8-sig'))
def inventory(root):
    for f in sorted(root.rglob('*')):
        if f.is_file() and not f.is_symlink() and f.resolve().is_relative_to(root.resolve()):
            h=hashlib.sha256()
            with f.open('rb') as handle:
                for b in iter(lambda:handle.read(262144),b''):h.update(b)
            print(f.relative_to(root),f.stat().st_size,h.hexdigest())

def names(spec):
    if isinstance(spec,dict):
        for k,v in spec.items():
            if not (isinstance(v,dict) and (v.get('required') is False or v.get('optional') is True)):yield k
    if isinstance(spec,list):
        for v in spec:
            if isinstance(v,str):yield v
            elif isinstance(v,dict) and v.get('required') is not False and v.get('optional') is not True:
                yield v.get('name') or v.get('key') or v.get('field')
def keys(c):
    if isinstance(c,list):return list(filter(None,names(c)))
    if not isinstance(c,dict):return []
    for k in ['required','required_fields','mandatory_fields','required_keys','fields']:
        if isinstance(c.get(k),(dict,list)):return list(filter(None,names(c[k])))
    if 'properties' in c or 'schema' in c or 'type' in c:return []
    return [k for k in names(c) if k not in ('description','example','notes','optional','format','filename','instructions','files','artifacts','optional_fields','required_files','constraints','title')]
def concrete_files(c):
    raw=c.get('required_files',[]) if isinstance(c,dict) else []
    if isinstance(raw,dict):raw=list(raw)
    if not isinstance(raw,list):return
    for item in raw:
        if isinstance(item,dict):
            if item.get('optional') or item.get('required') is False:continue
            item=item.get('path') or item.get('filename') or item.get('name')
        if isinstance(item,str) and not re.search(r'[*?<>{}\[\]]|://',item) and re.search(r'\.[A-Za-z0-9]{1,12}$',item):
            yield item
        else:print('Manual file requirement:',item)
def visit(v,node,path='$'):
    if not isinstance(node,dict):return
    typ=node.get('type')
    types={'object':dict,'array':list,'string':str,'integer':int,'number':(int,float),'boolean':bool,'null':type(None)}
    def match(t):
        if t=='integer' and isinstance(v,float) and v.is_integer():return True
        return t not in types or isinstance(v,types[t]) and not (t in ('integer','number') and isinstance(v,bool))
    if isinstance(typ,str):require(match(typ),(path,typ))
    if isinstance(typ,list):require(any(match(t) for t in typ),(path,typ))
    if 'enum' in node:require(any(v==x and isinstance(v,bool)==isinstance(x,bool) for x in node['enum']),(path,'enum'))
    if isinstance(v,dict):
        if node.get('additionalProperties') is False and 'patternProperties' not in node:
            require(not set(v).difference(node.get('properties',{})),(path,'unexpected keys',sorted(set(v).difference(node.get('properties',{})))))
        for k in names(node.get('required',[])):require(k in v,(path,k,'required'))
        for k,w in v.items():visit(w,node.get('properties',{}).get(k),path+'.'+k)
    if isinstance(v,list):
        require(node.get('minItems',0)<=len(v)<=node.get('maxItems',math.inf),(path,'array length'))
        for j,w in enumerate(v):visit(w,node.get('items'),path+'['+str(j)+']')
    if isinstance(v,str) and 'pattern' in node and len(node['pattern'])<=256:
        if len(v)<4096:require(re.search(node['pattern'],v) is not None,(path,'pattern'))
    if 'const' in node:require(v==node['const'] and isinstance(v,bool)==isinstance(node['const'],bool),(path,'const'))
    if isinstance(v,str):require(node.get('minLength',0)<=len(v)<=node.get('maxLength',math.inf),(path,'length'))
    if type(v) in (int,float):require(node.get('minimum',-math.inf)<=v<=node.get('maximum',math.inf),(path,'range'))
def local_schema(node):
    if isinstance(node,dict):
        for k,v in node.items():
            if k in ('$ref','$dynamicRef','$recursiveRef') and (not isinstance(v,str) or not v.startswith('#')):return False
            if not local_schema(v):return False
    if isinstance(node,list):return all(map(local_schema,node))
    return True
def artifact(root,name):
    root=root.resolve()
    name=str(name).replace('\\','/').removeprefix('/app/output/')
    require(not PureWindowsPath(name).anchor and '..' not in Path(name).parts and not Path(name).is_absolute(),('unsafe path',name))
    path=(root/name).resolve()
    require(path.is_relative_to(root) and path.is_file() and path.stat().st_size,('missing, external or empty',name))
    ext=path.suffix.lower()
    if ext=='.json':load(path)
    elif ext=='.jsonl':
        for line in path.read_text('utf-8-sig').splitlines():
            if line.strip():parse(line)
    elif ext in ('.csv','.tsv'):
        with path.open(encoding='utf-8-sig',newline='') as stream:
            it=csv.reader(stream,delimiter=',' if ext=='.csv' else '\t',strict=True)
            header=next(it,[]);require(header,('no table header',name))
            for row in it:require(not row or len(row)==len(header),(name,it.line_num,'ragged row'))
    elif ext=='.pptx':
        with zipfile.ZipFile(path) as z:
            files=z.namelist()
            require(len(set(files))==len(files) and not z.testzip() and {'[Content_Types].xml','ppt/presentation.xml','ppt/_rels/presentation.xml.rels'}<=set(files),(name,'OPC structure'))
            for x in files:
                if x.endswith(('.xml','.rels')):ET.fromstring(z.read(x))
            doc=ET.fromstring(z.read('ppt/presentation.xml'))
            require(doc.findall('.//{*}sldId') and any(re.fullmatch('ppt/slides/slide[0-9]+.xml',x) for x in files),(name,'no slides'))
    elif ext=='.svg':require(ET.parse(path).getroot().tag.split('}')[-1]=='svg',(name,'SVG root'))
    elif ext=='.png':
        with path.open('rb') as f:
            require(f.read(8)==b'\x89PNG\r\n\x1a\n',(name,'PNG signature'))
            seen=[]
            while True:
                h=f.read(8);require(len(h)==8,(name,'PNG truncated'))
                n,k=struct.unpack('>I4s',h);require(n<=path.stat().st_size,(name,'chunk size'))
                b=f.read(n);require(f.read(4)==struct.pack('>I',zlib.crc32(k+b)),(name,'PNG CRC'))
                if not seen:require(k==b'IHDR' and len(b)==13 and min(struct.unpack('>II',b[:8]))>0,(name,'PNG dimensions'))
                seen.append(k)
                if k==b'IEND':break
            require(b'IDAT' in seen,(name,'PNG no image data'))
    elif ext=='.pdf':
        with path.open('rb') as f:
            require(f.read(5)==b'%PDF-',(name,'PDF header'))
            f.seek(max(0,path.stat().st_size-4096));require(b'%%EOF' in f.read(),(name,'PDF truncated'))
    elif ext in ('.md','.txt'):require(path.read_text('utf-8-sig').strip(),(name,'blank text'))
def descriptors(c,r,path='$'):
    """Check explicit named field descriptors as well as JSON Schema."""
    if not isinstance(c,dict) or not isinstance(r,dict):return
    for label in ('fields','required_fields','mandatory_fields','optional_fields'):
        spec=c.get(label)
        if isinstance(spec,list):
            items=[(v.get('name') or v.get('key') or v.get('field'),v) for v in spec if isinstance(v,dict)]
        elif isinstance(spec,dict):items=list(spec.items())
        else:continue
        for k,v in items:
            if not isinstance(v,dict) or not isinstance(k,str):continue
            if label!='optional_fields' and v.get('required') is not False and v.get('optional') is not True:
                require(k in r,(path,k,'missing field'))
            if k not in r or (r[k] is None and v.get('nullable') is True):continue
            here=path+'.'+k
            visit(r[k],v,here)
            descriptors(v,r[k],here)
            if isinstance(r[k],list):
                for i,item in enumerate(r[k]):descriptors(v.get('items'),item,here+'['+str(i)+']')
def linked_files(r):
    """Review just output-like references; do not resolve source files or URLs."""
    def walk(obj,label):
        if isinstance(obj,list):
            for v in obj:yield from walk(v,label)
        elif isinstance(obj,dict):
            for k,v in obj.items():yield from walk(v,k if k not in ('path','filename','file') else label)
        elif isinstance(obj,str) and (label in ('files','output_files','artifacts','outputs','deliverables','output_path','preview') or obj.startswith('/app/output/')):
            if len(obj)<350 and not re.search(r'[\r\n*?<>{}\[\]]|://',obj) and re.search(r'\.[A-Za-z0-9]{1,10}$',obj):
                yield obj
    return list(dict.fromkeys(walk(r,'')))
# safe contract marker
def check(case,f,extra=()):
    c=case.get('output_contract',{});r=load(f)
    require(isinstance(r,dict) and 'case_id' in case and 'case_id' in r and type(r['case_id']) is type(case['case_id']) and r['case_id']==case['case_id'],'case_id mismatch')
    absent=[k for k in keys(c) if k not in r]
    require(not absent,('review against raw output_contract',absent))
    descriptors(c,r)
    node=c.get('schema',c) if isinstance(c,dict) else None
    if isinstance(node,dict) and ('properties' in node or node.get('type')=='object' or '$schema' in node):
        visit(r,node)
        if local_schema(node):
            try:import jsonschema
            except ImportError:print('Basic checks only; review full schema manually.')
            else:
                validator=jsonschema.Draft202012Validator
                if node.get('$schema','').endswith('draft-07/schema#'):validator=jsonschema.Draft7Validator
                validator.check_schema(node);validator(node).validate(r)
        else:print('Remote references skipped. Check referenced schema offline.')
    for name in dict.fromkeys([*concrete_files(c),*extra]):
        if name in ('result.json','/app/output/result.json','./result.json'):continue
        artifact(Path(f).parent,name)
if __name__=='__main__':
    p=Path(sys.argv[1]);case=load(p);c=case.get('output_contract',{})
    print('case_id',case.get('case_id'),'contract',json.dumps(c,ensure_ascii=False))
    print('Review keys',keys(c),'files',list(concrete_files(c)))
    if len(sys.argv)==2:inventory(p.parent)
    else:
        f=Path(sys.argv[2]);check(case,f,sys.argv[3:]);inventory(f.parent)
        for name in linked_files(load(f)):
            try:artifact(f.parent,name)
            except (OSError,ValueError,zipfile.BadZipFile,ET.ParseError) as e:
                print('Review output reference or classify as input:',name,str(e)[:160])
        print('Structure checked. Review meaning, sources, remaining informal constraints and previews.')
~~~~~~

## clean.py

~~~~~~python
"""Rule-driven long-table cleaner. Input columns are never overwritten."""
import csv,json,sys,unicodedata,hashlib,platform,re
from collections import Counter,defaultdict
from pathlib import Path
from datetime import datetime, timezone
from decimal import Decimal,Inexact,DecimalException,InvalidOperation,localcontext

def run(src,conf,dest):
    src,conf,dest=map(Path,(src,conf,dest))
    rules=json.loads(conf.read_text('utf-8-sig'),parse_float=str)
    dest.mkdir(parents=True,exist_ok=True)
    if src.resolve().parent==dest.resolve() or conf.resolve().parent==dest.resolve(): raise ValueError('Use a fresh output directory')
    def write(name,rows,cols):
        with (dest/name).open('w',encoding='utf-8',newline='') as h:
            w=csv.DictWriter(h,fieldnames=cols);w.writeheader();w.writerows(rows)
    def norm(k,x):
        for op in rules.get('normalize',{}).get(k,[]):
            if op=='strip': x=x.strip()
            elif op=='casefold': x=x.casefold()
            elif op=='NFKC': x=unicodedata.normalize(op,x)
            elif op=='map': x=rules['maps'][k].get(x,x)
            elif op=='replace':
                for old,new in rules['replacements'][k]:
                    if not old:raise ValueError('empty replacement')
                    x=x.replace(old,new)
            elif op=='date':
                if not x.strip() or x in rules.get('missing_fields',{}).get(k,[]):continue
                dt=datetime.strptime(x,rules['formats'][k])
                if dt.tzinfo:dt=dt.astimezone(timezone.utc)
                x=dt.isoformat() if any(z in rules['formats'][k] for z in ('%H','%I','%z','%X')) else dt.date().isoformat()
            
            else: raise ValueError(op)
        return x
    m,v,u=rules['metric'],rules['value'],rules['unit']
    key=rules['key']
    if len({m,v,u})!=3 or not isinstance(key,list) or not key or len(set(key))!=len(key): raise ValueError('Missing grain')
    with src.open('r',encoding=rules.get('encoding','utf-8-sig'),newline='') as h:
        rdr=csv.reader(h,delimiter=rules.get('delimiter',','),strict=True)
        cols=next(rdr,[])
        if not cols or any(not k.strip() for k in cols) or len(set(cols))!=len(cols) or not set(key+[m,v,u]+rules.get('compare',[]))<=set(cols): raise ValueError('Check header/dictionary')
        rows=[]
        for line in rdr:
            if len(line)!=len(cols): raise ValueError(('ragged row',rdr.line_num))
            rows.append(dict(zip(cols,line)))
    if set(key)&{u,v}:raise ValueError('unit and measured value cannot identify the observation')
    if not rows: raise ValueError('empty table')
    for section in ('normalize','missing_fields','allowed'):
        if set(rules.get(section,{}))-set(cols):raise ValueError(('unknown fields',section))
    if any(not isinstance(z,list) for z in rules.get('missing_fields',{}).values()):raise ValueError('missing_fields must use lists')
    for metric,spec in rules['metrics'].items():
        if set(spec.get('allowed',{}))-set(cols):raise ValueError(('unknown QC fields',metric))
        if not spec.get('factors') or 'target' not in spec:raise ValueError(('incomplete units',metric))
        for factor in spec['factors'].values():
            if not Decimal(str(factor)).is_finite() or not Decimal(str(factor)):raise ValueError('invalid multiplier')
        if 'min' in spec and 'max' in spec and Decimal(str(spec['max']))<Decimal(str(spec['min'])):raise ValueError('inverted range')
    prefix=['_record','_qc','_value','_unit','_duplicate','_keep','_key']
    if set(prefix)&set(cols): raise ValueError('reserved columns')
    groups=defaultdict(list); audit=[]; changes=[]; lineage=[]; issues=[]
    for n,raw in enumerate(rows,1):
        row={k:norm(k,x) for k,x in raw.items()}
        for k in cols:
            if row[k]!=raw[k]: changes.append([n,k,raw[k],row[k],'normalize'])
        spec=rules['metrics'].get(row[m]);x=row[v];a=row[u];val='';target='';qc='ok'
        codes={**rules.get('missing',{}),**(spec or {}).get('missing',{})}
        factor=offset=candidate=''
        def absent(k):return not row[k].strip() or row[k] in rules.get('missing_fields',{}).get(k,[])
        if spec is None: qc='unknown_metric'
        elif a in rules.get('missing_fields',{}).get(u,[]) and x not in codes and not absent(v):qc='unknown_unit'
        elif x in codes: qc='missing:'+codes[x]
        elif absent(v): qc='missing:unreported'
        elif x.startswith(('<','>','≤','≥')): qc='censored'
        elif a not in spec['factors']: qc='unknown_unit'
        else:
            try:
                with localcontext() as ctx:
                    factor=str(spec['factors'][a]);offset=str(spec.get('offsets',{}).get(a,0))
                    ctx.prec=max(64,len(x)+len(factor)+len(offset)+32)
                    ctx.traps[Inexact]=True
                    if not re.fullmatch(r'[+-]?(?:[0-9]+(?:\.[0-9]*)?|\.[0-9]+)(?:[Ee][+-]?[0-9]+)?',x): raise InvalidOperation()
                    z=Decimal(x)
                    if not z.is_finite(): raise InvalidOperation()
                    z=z*Decimal(factor)+Decimal(offset)
                    if not z.is_finite() or abs(z.adjusted())>1000: raise InvalidOperation()
                    candidate=format(z,'f')
                    if ('min' in spec and z<Decimal(str(spec['min']))) or ('max' in spec and z>Decimal(str(spec['max']))): qc='out_of_range'
                    else:
                        val=format(z,'f');target=spec['target']
            except DecimalException: qc='invalid_number'
        if qc!='ok':
            field={'unknown_unit':u,'unknown_metric':m}.get(qc,v)
            issues.append(dict(record=n,field=field,raw=raw[field],reason=qc))
        for field,allowed in {**rules.get('allowed',{}),**(spec or {}).get('allowed',{})}.items():
            if not isinstance(allowed,list):raise ValueError(('expected QC list',field))
            if row[field] not in allowed:
                issues.append(dict(record=n,field=field,raw=raw[field],reason='source_qc:'+field))
                if qc=='ok':qc='source_qc:'+field
                val=target=''
        if qc=='ok':
            if (x,a)!=(val,target):changes.append([n,v,x+' '+a,val+' '+target,'convert'])
            if a!=target:changes.append([n,u,a,target,'unit'])
        elif x or a:
            for field in [v,u]:
                if row[field]:changes.append([n,field,row[field],'','mask:'+qc])
        lineage.append(dict(record=n,metric=row[m],raw_value=raw[v],raw_unit=raw[u],token=x,unit=a,
                           factor=factor,offset=offset,candidate=candidate,target=(spec or {}).get('target',''),
                           source=(spec or {}).get('source',rules.get('source',''))))
        grain=tuple(row[k] for k in key)
        data=dict(raw,_record=n,_qc=qc,_value=val,_unit=target,_duplicate='',_keep=1,_key=json.dumps(grain,ensure_ascii=False))
        audit.append(data)
        if any(absent(k) for k in key):
            data.update(_duplicate='incomplete_key',_keep=0)
            for k in key:
                if absent(k):issues.append(dict(record=n,field=k,raw=raw[k],reason='missing_key_field'))
        else:
            compared=rules.get('compare',[k for k in cols if k not in key+[v,u]])
            signature=(row[m],qc,Decimal(val) if val else (x,a),target,tuple(row[k] for k in compared))
            groups[grain].append((data,signature))
    dup=Counter()
    for g in groups.values():
        if len(g)<2: continue
        same=len({s for d,s in g})==1
        dup['equal' if same else 'conflict']+=1
        for j,(d,s) in enumerate(g):
            if not same: d.update(_duplicate='conflict',_keep=0)
            elif j: d.update(_duplicate='alias_of_'+str(g[0][0]['_record']),_keep=0)
            else: d['_duplicate']='representative'
    kept=[d for d in audit if d['_keep']]
    normed=[];retained=[];actions=Counter();by_metric=defaultdict(Counter)
    for d in audit:
        row={k:norm(k,d[k]) for k in cols}
        k=row[m];t=by_metric[k];t['input']+=1;t['kept']+=d['_keep'];t['usable']+=int(d['_keep'] and d['_qc']=='ok')
        qc=d['_qc'];dup_code=d['_duplicate'];n=d['_record']
        action=('merge' if dup_code.startswith('alias_of_') else dup_code) if not d['_keep'] else ('usable' if qc=='ok' else 'mask')
        actions[action]+=1
        if action!='usable':t[action]+=1
        if qc.startswith('missing:'):t['input_missing']+=1
        if qc=='ok' and row[u]!=d['_unit']:t['input_unit_changes']+=1
        lineage[n-1].update(key=d['_key'],qc=qc,duplicate=dup_code,action=action,accepted_value=d['_value'] if action=='usable' else '')
        if dup_code:
            issues.append(dict(record=n,field='|'.join(key),raw=d['_key'],reason=dup_code))
        if d['_keep']:
            row.update({v:d['_value'],u:d['_unit'],'_record':n})
            retained.append(dict(row,_qc=qc))
            if qc=='ok':normed.append(row)
    write('lineage.csv',lineage,list(lineage[0]))
    write('retained.csv',retained,['_record','_qc']+cols)
    write('ready.csv',normed,['_record']+cols)
    write('issues.csv',issues,['record','field','raw','reason'])
    write('audit.csv',audit,prefix+cols);write('clean.csv',kept,prefix+cols)
    write('review.csv',[d for d in audit if d['_qc']!='ok' or d['_duplicate'] not in ('','representative')],prefix+cols)
    names=['record','column','before','after','rule']
    write('changes.csv',[dict(zip(names,c)) for c in changes],names)
    with (dest/'clean.csv').open(encoding='utf8',newline='') as f: back=list(csv.DictReader(f))
    assert len(back)==len(kept)==len({d['_key'] for d in back})
    assert all(bool(r['_value'])==(r['_qc']=='ok') for r in back)
    summary=dict(input_rows=len(rows),retained=len(back),excluded=len(rows)-len(back),usable=sum(d['_qc']=='ok' for d in back),
        input_qc=Counter(d['_qc'] for d in audit),retained_qc=Counter(d['_qc'] for d in back),duplicate_groups=dup,
        fields={k:dict(blank=sum(not r[k].strip() for r in rows),changes=sum(a[1]==k for a in changes)) for k in cols},
        input_sha256=hashlib.sha256(src.read_bytes()).hexdigest(),rules_sha256=hashlib.sha256(conf.read_bytes()).hexdigest(),python=platform.python_version())
    with (dest/'ready.csv').open(encoding='utf8',newline='') as f:
        check=list(csv.DictReader(f))
    if len(check)!=summary['usable'] or sum(x['input'] for x in by_metric.values())!=len(rows):raise ValueError('denominator drift')
    for rec in check:
        orig=audit[int(rec['_record'])-1]
        if (rec[v],rec[u])!=(orig['_value'],orig['_unit']) or not orig['_keep']:raise ValueError('conversion drift')
    summary.update(by_metric=by_metric,issue_counts=Counter(i['field'] for i in issues))
    # Optional within-metric distribution alerts. Never infer source errors from outliers.
    alerts=[]
    for metric,spec in rules['metrics'].items():
        if not spec.get('iqr_flag'):continue
        batch=[d for d in normed if d[m]==metric]
        if len(batch)<4:continue
        vals=sorted(Decimal(r[v]) for r in batch)
        def quartile(j):
            i,r=divmod((len(vals)-1)*j,4)
            return vals[i]+(vals[i+1]-vals[i])*r/4
        lo,hi=quartile(1),quartile(3)
        gap=Decimal('1.5')*(hi-lo)
        for r in batch:
            if not lo-gap<=Decimal(r[v])<=hi+gap:
                alerts.append(dict(record=r['_record'],metric=metric,value=r[v],unit=r[u],lower=str(lo-gap),upper=str(hi+gap)))
    write('alerts.csv',alerts,['record','metric','value','unit','lower','upper'])
    summary['distribution_flags']=len(alerts)
    def read(name):
        with (dest/name).open(encoding='utf8',newline='') as f:return list(csv.DictReader(f))
    visible=read('retained.csv');trail=read('lineage.csv')
    if len(visible)!=len(back) or len(trail)!=len(rows) or Counter(t['action'] for t in trail)!=actions:raise ValueError('action mismatch')
    if [r['_record'] for r in visible]!=[r['_record'] for r in back]:raise ValueError('retained mismatch')
    if [{k:v for k,v in r.items() if k!='_qc'} for r in visible if r['_qc']=='ok']!=check:raise ValueError('ready mismatch')
    if any(r['_qc']!='ok' and (r[v] or r[u]) for r in visible):raise ValueError('invalid value leaked')
    for field,item in summary['fields'].items():
        codes=rules.get('missing_fields',{}).get(field,[])
        missing_in=sum((a['_qc'].startswith('missing:') if field==v else (not a[field].strip() or norm(field,a[field]) in codes)) for a in audit)
        missing_out=sum(not r[field].strip() or r[field] in codes for r in visible)
        item.update(input_missing=missing_in,input_rate=missing_in/len(rows),output_missing=missing_out,
                    output_rate=missing_out/len(visible) if visible else None,
                    changed_records=len({c[0] for c in changes if c[1]==field}))
    summary.update(actions=actions,affected_records=len({i['record'] for i in issues}),
                   change_types=Counter(c[4] for c in changes),issue_types=Counter(i['reason'] for i in issues),
                   sha256={f:hashlib.sha256((dest/f).read_bytes()).hexdigest() for f in
                           ['alerts.csv','ready.csv','retained.csv','audit.csv','clean.csv','lineage.csv','issues.csv','review.csv','changes.csv']})
    (dest/'quality.json').write_text(json.dumps(summary,ensure_ascii=False,indent=2),'utf8')
    return summary
if __name__=='__main__': print(json.dumps(run(*sys.argv[1:]),ensure_ascii=False))
~~~~~~

## cohort.csv

~~~~~~csv
id,site,value,visit,date
001, A,1,1,02/08/2026
002, A,3,1,03/08/2026
003,A,5,1,04/08/2026
004,A,NA,1,05/08/2026
005,B,0,1,06/08/2026
005,B,0,1,06/08/2026
006,B,NA,1,07/08/2026
007,B,80,1,31/02/2026
~~~~~~

## cohort.json

~~~~~~json
{
  "primary": {
    "file": "cohort.csv",
    "key": [
      "id",
      "visit"
    ],
    "duplicates": "collapse_exact",
    "fields": {
      "site": {
        "strip": true,
        "allowed": [
          "A",
          "B"
        ]
      },
      "date": {
        "date_format": "%d/%m/%Y"
      },
      "value": {
        "missing": [
          "NA",
          ""
        ],
        "numeric": true,
        "impute": "median",
        "min_donors": 3,
        "by": [
          "site"
        ],
        "basis": "Synthetic illustration only: fill if three observed donors in the same site"
      }
    }
  }
}
~~~~~~

## deliver.py

~~~~~~python
"""Combine case-specific evidence without copying numbers by hand.
python deliver.py CASE MAPPING OUTPUT_DIR [named outputs ...]
Mapping leaves can be literal JSON or {"$read":"path/to/file.json#/pointer"}.
"""
from pathlib import Path
import csv,json,os,hashlib,sys,tempfile
from check import check,load,require,concrete_files,artifact,keys
def deliver(casefile,recipe,out,extras=()):
    casefile=Path(casefile);recipe=Path(recipe);out=Path(out)
    out.mkdir(exist_ok=True,parents=True)
    case=load(casefile);spec=case.get('output_contract',{})
    seen={};trace=[]
    def source(p):
        if p not in seen:
            suf=p.suffix.lower()
            if suf=='.json':seen[p]=load(p)
            elif suf in ('.tsv','.csv'):
                with p.open(encoding='utf-8-sig',newline='') as f:
                    reader=csv.DictReader(f,delimiter='\t' if suf=='.tsv' else ',')
                    require(reader.fieldnames and len(reader.fieldnames)==len(set(reader.fieldnames)),('duplicate columns',str(p)))
                    seen[p]=list(reader)
                    require(all(None not in r and None not in r.values() for r in seen[p]),('ragged table',str(p)))
            elif suf in ('.md','.txt'):seen[p]=p.read_text('utf-8-sig')
            else:raise ValueError('select values only from JSON, CSV, TSV or UTF-8 text')
        return seen[p]
    def value(obj,field):
        if isinstance(obj,list):return [value(w,field+'/'+str(i)) for i,w in enumerate(obj)]
        if isinstance(obj,dict) and '$read' in obj and set(obj)<= {'$read','as'}:
            name,sep,ptr=obj['$read'].partition('#')
            require(name and not Path(name).is_absolute() and '..' not in Path(name).parts,('relative path required',name))
            f=(recipe.parent/name).resolve()
            require(f.is_relative_to(recipe.resolve().parent),('external source',name))
            v=source(f)
            if ptr:
                require(ptr.startswith('/'),('expected JSON Pointer',ptr))
                for k in ptr[1:].split('/'):
                    k=k.replace('~1','/').replace('~0','~')
                    if isinstance(v,list):
                        require(k.isdigit(),('array index required',k))
                        v=v[int(k)]
                    elif isinstance(v,dict):v=v[k]
                    else:raise ValueError('pointer continues after scalar: '+ptr)
            if 'as' in obj:
                require(type(v) in (str,int,float) and v!='',('no implicit missing coercion',field))
                if obj['as']=='int' and isinstance(v,float):require(v.is_integer(),('lossy integer conversion',field))
                v={'float':float,'int':int,'str':str}[obj['as']](v)
            trace.append({'field':field,'from':obj['$read']})
            return v
        if isinstance(obj,dict):return {k:value(v,field+'/'+k) for k,v in obj.items()}
        return obj
    result=value(load(recipe),'')
    require(isinstance(result,dict) and 'case_id' in case,'case or result shape')
    if 'case_id' not in result:result['case_id']=case['case_id']
    final=out/'result.json'
    require(final.resolve() not in (casefile.resolve(),recipe.resolve()),'do not overwrite inputs')
    expected=[f for f in [*concrete_files(spec),*extras] if Path(f).name!='result.json']
    pending=None
    try:
        with tempfile.NamedTemporaryFile(prefix='draft-',suffix='.json',mode='w',encoding='utf-8',dir=out,delete=False) as f:
            pending=Path(f.name)
            json.dump(result,f,ensure_ascii=False,indent=2,allow_nan=False)
        check(case,pending,expected)
        pending.replace(final)
    finally:
        if pending and pending.exists():pending.unlink()
    return dict(case_id=result['case_id'],fields=list(result),copied=trace,
       sources={p.relative_to(recipe.resolve().parent).as_posix():hashlib.sha256(p.read_bytes()).hexdigest() for p in seen},
       files={str(p):hashlib.sha256((out/str(p).removeprefix('/app/output/')).read_bytes()).hexdigest() for p in [*expected,'result.json']})
if __name__=='__main__':
    print(json.dumps(deliver(*sys.argv[1:4],sys.argv[4:]),ensure_ascii=False,allow_nan=False,indent=2))
~~~~~~

## impact.py

~~~~~~python
"""Run a dictionary-based clean plus an independently recomputed impact report."""
import csv,json,sys,re,statistics,tempfile,collections
from decimal import Decimal
from pathlib import Path
from prepare import adapt,prepare,read_input,number,fmt,table,sha,dump
from check import load,require

def parse(p):
    with p.open(encoding='utf-8-sig',newline='') as f:return list(csv.DictReader(f))
def quant(v):
    if not v:return None
    return {k:fmt(n) for k,n in zip(('min','median','mean','max'),(min(v),statistics.median(v),statistics.mean(v),max(v)))}
def quality(out):
    rules=load(out/'rules.json');flow=load(out/'flow.json')
    require(flow['state']=='ok' and sha(out/'ready.csv')==flow['sha256'],'incomplete or changed output')
    final=parse(out/'ready.csv');require(len(final)==flow['rows'],'ready.csv row balance')
    allrows=[];report=['# Data quality report','','## Row balance','']
    samples=[]
    for tag,meta in flow['sources'].items():
        spec=rules['primary'] if tag=='main' else rules['joins'][int(tag[3:])-1]['source']
        raw=parse(out/(tag+'_raw.csv'));kept=parse(out/(tag+'_kept.csv'));route=parse(out/(tag+'_routing.csv'));edits=parse(out/(tag+'_edits.csv'))
        key='__'+tag;used=[r['record'] for r in route if r['state']=='used']
        require([r[key] for r in kept]==used and [r[key] for r in raw]==[a['record'] for a in route] and len(route)==meta['raw'],'record trace')
        require(len(kept)+meta['excluded']==len(raw),'routing balance')
        held={r['record'] for r in route if r['state']=='excluded'}
        require(len(held)==meta['excluded'] and not held.intersection(used),'quarantine balance')
        carried=[r[key] for r in final if r[key]]
        require(set(carried)<=set(used),'excluded ID in output')
        items={r[key]:r for r in kept}
        verify=[k for k in kept[0] if k in final[0] and k!=key] if kept else []
        for row in final:
            if row[key]:require(all(items[row[key]][k]==row[k] for k in verify),('source mismatch',tag,row[key]))
        report.append(f"- {tag} · {len(raw)} input, {len(kept)} eligible after rules, {len(held)} excluded, {len(set(carried))} distinct records represented in the final table.")
        byfield=collections.defaultdict(list)
        for e in edits:byfield[e['field']].append(e)
        for old,new in meta['columns'].items():
            cfg=spec.get('fields',{}).get(new,{})
            before={r[key]:r[old].strip() if cfg.get('strip') else r[old] for r in raw}
            miss=set(cfg.get('missing',spec.get('missing',[''])))
            raw_miss={i for i,v in before.items() if v in miss}
            out_miss={r[key] for r in kept if not r[new]}
            imputed={e['record'] for e in byfield[new] if e['rule'].startswith('impute')}
            require(imputed<=raw_miss and not imputed&out_miss,('imputation trace',new))
            bad_units=0
            if cfg.get('numeric'):
                for row in kept:
                    if not row[new] or row[key] in imputed:continue
                    x=before[row[key]];x=cfg.get('recode',{}).get(x,x)
                    x=number(x.replace(',','.') if cfg.get('decimal')==',' else x)
                    if cfg.get('units'):
                        col=next(a for a,b in meta['columns'].items() if b==cfg['unit_field'])
                        u=raw[int(row[key])-1][col]
                        if cfg.get('strip_unit'):u=u.strip()
                        factors=cfg['units'][u];x=x*number(factors[0])+number(factors[1] if len(factors)>1 else 0)
                        require(row[cfg['unit_field']]==cfg['target_unit'],'unit mismatch')
                    require(number(row[new])==x,('conversion check',tag,row[key],new))
                v=[number(row[new]) for row in kept if row[new]]
                baseline=[number(row[new]) for row in kept if row[new] and row[key] not in imputed]
            else:v=baseline=[]
            allrows.append(dict(source=tag,field=new,raw_n=len(raw),retained_n=len(kept),missing_in=len(raw_miss),
                missing_in_rate=len(raw_miss)/len(raw),empty_after=len(out_miss),empty_after_rate=len(out_miss)/len(kept) if kept else None,
                missing_excluded=len(raw_miss&held),imputed=len(imputed),modified_rows=len({e['record'] for e in byfield[new]}),
                final_distinct_nonempty=len({r[new] for r in kept if r[new]}),unit=cfg.get('target_unit',''),
                unfilled_observed_n=len(baseline),filled_n=len(v),observed=quant(baseline),after=quant(v)))
        samples.extend({'source':tag,**a} for a in route if a['reasons'] or a['flags'])
    report+=['',f"Ready for analysis: {len(final)} rows. Distinct source counts exclude repeated links to a dimension table.",
        '', '## Field-level impact','', '| Source | Field | Missing in raw | Missing rows excluded | Filled | Empty after |','|---|---|---:|---:|---:|---:|']
    view=[]
    for a in allrows:
        label=a['field'].replace('|','\\|')
        report.append(f"|{a['source']}|{label}|{a['missing_in']}/{a['raw_n']}|{a['missing_excluded']}|{a['imputed']}|{a['empty_after']}/{a['retained_n']}|")
        view.append({**{k:v for k,v in a.items() if k not in ['observed','after']},
           **{phase+'_'+metric:(a[phase] or {}).get(metric) for phase in ('observed','after') for metric in ('min','mean','median','max')}})
    table(out/'impact.csv',view,list(view[0]))
    table(out/'review_rows.csv',samples,['source','record','state','reasons','flags'])
    report+=['','Missing in raw uses declared codes. Observed summaries exclude imputations and refer to eligible rows after unit alignment. Empty after counts blank canonical cells before joining. Review unmatched keys separately. A flag alone does not cause exclusion.']
    (out/'quality.md').write_text('\n'.join(report)+'\n',encoding='utf8')
    dump(out/'impact.json',dict(fields=allrows,represented_rows=len(final),join_balance=flow['joins']))
    return len(final)
def run(plan,root,out):
    prepare(plan,root,out);n=quality(out)
    dump(out/'files.json',{p.name:sha(p) for p in out.iterdir() if p.is_file()})
    return n
def verify(root,out):
    files=load(out/'files.json')
    require(all(sha(out/k)==h for k,h in files.items()),'modified output')
    with tempfile.TemporaryDirectory() as tmp:
        target=Path(tmp);run(load(out/'rules.json'),root,target)
        require(files==load(target/'files.json'),'raw input or rule drift')
    return True
if __name__=='__main__':
    if sys.argv[1]=='check':print('replay',verify(Path(sys.argv[2]),Path(sys.argv[3])))
    else:print('usable rows',run(load(sys.argv[1]),Path(sys.argv[2]),Path(sys.argv[3])))
~~~~~~

## prepare.py

~~~~~~python
"""Deterministic table adapter. Data remain textual until an explicit field rule.
Run python prepare.py plan.json data_root fresh_folder. Standard library, optional openpyxl.
"""
import csv,hashlib,json,math,re,sqlite3,sys,statistics
from decimal import Decimal as D,InvalidOperation
from datetime import datetime,date
from collections import Counter,defaultdict
from pathlib import Path
from check import load,require

def sha(p):
    h=hashlib.sha256()
    with Path(p).open('rb') as f:
        for block in iter(lambda:f.read(1<<18),b''):h.update(block)
    return h.hexdigest()
def dump(f,data):f.write_text(json.dumps(data,ensure_ascii=False,allow_nan=False,indent=2)+'\n',encoding='utf8')
def table(path,rows,cols):
    with path.open('w',encoding='utf-8-sig',newline='') as f:
        w=csv.DictWriter(f,fieldnames=cols);w.writeheader();w.writerows(rows)
def text(x):
    if x is None:return ''
    if isinstance(x,(date,datetime)):return x.isoformat()
    if isinstance(x,(bytes,list,dict)):raise ValueError('nested values and blobs require explicit parsing')
    return str(x)
def number(x):
    n=D(str(x))
    if not n.is_finite():raise ValueError('non-finite')
    return n
def fmt(x):return format(x,'f')
def read_input(file,c):
    ext=file.suffix.lower()
    if ext in ('.db','.sqlite','.sqlite3'):
        require('sql' in c and re.match(r'^\s*(?:SELECT|WITH)\s',c['sql'],re.I),'use a read-only SELECT with ORDER BY')
        db=sqlite3.connect(file.resolve().as_uri()+'?mode=ro',uri=True)
        try:
            db.execute('PRAGMA query_only=ON')
            db.execute('PRAGMA trusted_schema=OFF')
            cur=db.execute(c['sql'],c.get('params',[]))
            header=[e[0] for e in cur.description]
            rows=cur.fetchall()
        finally:db.close()
    elif ext=='.xlsx':
        import openpyxl
        wb=openpyxl.load_workbook(file,read_only=True,data_only=False)
        try:
            sheet=wb[c['sheet']] if 'sheet' in c else wb.worksheets[0]
            if 'sheet' not in c:require(len(wb.sheetnames)==1,'choose sheet explicitly')
            values=[]
            for r in sheet.iter_rows(min_row=int(c.get('header',1))):
                require(all(a.data_type not in ('f','e') for a in r),'formula or spreadsheet error: use verified values export')
                values.append([a.value for a in r])
            header,*rows=values
        finally:wb.close()
    elif ext in ('.json','.jsonl'):
        if ext=='.jsonl':
            from check import parse
            records=[parse(s) for s in file.read_text('utf-8-sig').splitlines() if s.strip()]
        else:
            records=load(file)
            for child in c.get('array_path',[]):records=records[child]
        require(isinstance(records,list) and records and all(isinstance(r,dict) and r.keys()==records[0].keys() for r in records),'expected records sharing a schema')
        header=list(records[0]);rows=[[r[k] for k in header] for r in records]
    else:
        with file.open(encoding=c.get('encoding','utf-8-sig'),newline='') as f:
            it=csv.reader(f,delimiter=c.get('sep','\t' if ext=='.tsv' else ','),strict=True)
            for _ in range(int(c.get('header',1))-1):next(it)
            header=next(it);rows=list(it)
    header=list(map(text,header))
    require(header and all(k.strip() for k in header) and len(set(header))==len(header),'missing/duplicate headers')
    require(rows and all(len(row)==len(header) for row in rows),'empty table or ragged records')
    rows=[dict(zip(header,map(text,row))) for row in rows]
    return header,rows

def adapt(spec,root,tag,folder):
    require(re.fullmatch('[a-zA-Z][a-zA-Z0-9_]{0,24}',tag),'invalid source tag')
    file=(root/spec['file']).resolve()
    require(file.is_relative_to(root.resolve()) and file.is_file(),'check data root and table')
    digest=sha(file);cols,raw=read_input(file,spec)
    require(sha(file)==digest,'input changed')
    rename=spec.get('rename',{})
    require(set(rename)<=set(cols),'unknown rename key')
    now=[rename.get(k,k) for k in cols];ref='__'+tag
    require(len(now)==len(set(now)) and not any(k.startswith('__') or k=='source_row' for k in now),'ambiguous or reserved columns')
    fields=spec.get('fields',{})
    require(set(fields)<=set(now),'unknown field rules')
    key=spec.get('key',[])
    require(isinstance(key,list) and set(key)<=set(now) and len(set(key))==len(key),'bad logical key')
    table(folder/(tag+'_raw.csv'),[dict(r,**{ref:i}) for i,r in enumerate(raw,1)],[ref]+cols)
    changes=[];records=[];reasons=defaultdict(list);notes=defaultdict(list)
    def log(i,k,old,v,rule):
        changes.append(dict(record=i,field=k,before=old,after=v,rule=rule))
    for i,source in enumerate(raw,1):
        row=dict(zip(now,source.values()));original=row.copy();row[ref]=str(i)
        for k,r in fields.items():
            val=original[k]
            if r.get('strip',False):
                s=val.strip()
                if s!=val:log(i,k,val,s,'strip')
                val=s
            if val in r.get('missing',spec.get('missing',[''])):
                log(i,k,val,'','missing');row[k]=''
                if r.get('required'):reasons[i].append(k+':missing')
                continue
            if 'recode' in r:
                if val in r['recode']:
                    v=text(r['recode'][val]);log(i,k,val,v,'recode');val=v
                elif r.get('strict_recode'):reasons[i].append(k+':unknown code')
            if 'allowed' in r and val not in r['allowed']:reasons[i].append(k+':category')
            try:
                if 'date_format' in r:
                    v=datetime.strptime(val,r['date_format']).strftime(r.get('date_out','%Y-%m-%d'))
                    log(i,k,val,v,'date');val=v
                if r.get('numeric'):
                    x=number(val.replace(',','.') if r.get('decimal')==',' else val)
                    if 'units' in r:
                        u=r['unit_field'];src=original[u].strip() if r.get('strip_unit') else original[u]
                        if src not in r['units']:raise ValueError('unknown unit')
                        conv=r['units'][src]
                        x=x*number(conv[0])+number(conv[1] if len(conv)>1 else 0)
                        log(i,u,original[u],r['target_unit'],'convert '+k)
                        row[u]=r['target_unit']
                    if 'min' in r and x<number(r['min']) or 'max' in r and x>number(r['max']):
                        if r.get('range_action','review')=='flag':notes[i].append(k+':range')
                        else:reasons[i].append(k+':range')
                    v=fmt(x)
                    if v!=val or 'units' in r:log(i,k,val,v,'numeric / units')
                    val=v
            except (InvalidOperation,ValueError,OverflowError) as err:
                reasons[i].append(k+':'+('parse' if not isinstance(err,ValueError) or str(err)!='unknown unit' else 'unit'))
                log(i,k,val,'','unusable')
                val=''
            row[k]=val
        if key and any(not row[k].strip() for k in key):reasons[i].append('key:missing')
        records.append(row)
    require(all(r.get('unit_field') not in fields for r in fields.values() if 'units' in r),'map units only in the measurement rule')
    valid=[r for i,r in enumerate(records,1) if not reasons.get(i)]
    prior=len(valid);repeated=0
    if key:
        groups=defaultdict(list)
        for r in valid:groups[tuple(r[k] for k in key)].append(r)
        for _,rs in groups.items():
            if len(rs)<2:continue
            repeated+=1
            policy=spec.get('duplicates','review')
            require(policy in ('review','collapse_exact','latest','retain'),'unknown duplicate policy')
            if policy=='retain':
                for r in rs:notes[int(r[ref])].append('key:repeated')
                continue
            keep=None
            if policy=='collapse_exact' and len({tuple(r[k] for k in now) for r in rs})==1:keep=rs[0]
            if policy=='latest':
                k=spec['version'];require(k in now and all(r[k] for r in rs),'missing version')
                val=(lambda r:number(r[k])) if spec.get('version_numeric') else (lambda r:r[k])
                best=max(map(val,rs))
                if sum(val(r)==best for r in rs)==1:keep=next(r for r in rs if val(r)==best)
            for r in rs:
                if r is not keep:reasons[int(r[ref])].append('key:review' if keep is None else 'superseded_by_'+keep[ref])
    kept=[r for i,r in enumerate(records,1) if not reasons.get(i)]
    thresholds=[]
    for k,rule in fields.items():
        if not rule.get('numeric'):continue
        by=rule.get('by',[])
        require(set(by)<=set(now),'unknown stratification column')
        batches=defaultdict(list)
        for r in kept:batches[tuple(r[g] for g in by)].append(r)
        for group,rows in batches.items():
            values=sorted(number(r[k]) for r in rows if r[k]!='')
            if not values or any(not a for a in group):continue
            if rule.get('iqr') and len(values)>=4:
                q1,_,q3=statistics.quantiles(values,n=4,method='inclusive')
                width=D('1.5')*(q3-q1);lo=q1-width;hi=q3+width
                thresholds.append(dict(field=k,by=by,stratum=list(group),n=len(values),lo=fmt(lo),hi=fmt(hi),method='linear; 1.5 IQR; flag only'))
                for r in rows:
                    if r[k] and not lo<=number(r[k])<=hi:notes[int(r[ref])].append(k+':iqr')
            if 'impute' in rule:
                require(rule['impute'] in ('median','mean') and rule.get('basis') and not rule.get('required') and k not in key and 'units' not in rule,'imputation needs explicit basis, fixed units, optional numeric nonkey')
                if len(values)<int(rule.get('min_donors',3)):continue
                repl=fmt(statistics.median(values) if rule['impute']=='median' else sum(values)/len(values))
                for r in rows:
                    if not r[k]:
                        r[k]=repl;log(int(r[ref]),k,'',repl,'impute '+rule['impute']+' n='+str(len(values)))
                        notes[int(r[ref])].append(k+':imputed')
    audit=[{'record':i,'state':'excluded' if reasons.get(i) else 'used','reasons':'|'.join(reasons.get(i,[])),'flags':'|'.join(notes.get(i,[]))} for i in range(1,len(raw)+1)]
    table(folder/(tag+'_routing.csv'),audit,['record','state','reasons','flags'])
    table(folder/(tag+'_edits.csv'),changes,['record','field','before','after','rule'])
    table(folder/(tag+'_kept.csv'),kept,[ref]+now)
    info=dict(file=spec['file'],sha256=digest,columns=dict(zip(cols,now)),raw=len(raw),eligible=prior,kept=len(kept),excluded=len(raw)-len(kept),
        duplicate_key_groups=repeated,flags=dict(Counter(v for a in notes.values() for v in a)),exclusions=dict(Counter(v for a in reasons.values() for v in a)),
        field_missing={k:sum(r[k]=='' for r in kept) for k in now},outlier_bounds=thresholds,
        blank_raw={k:sum(not r[k].strip() for r in raw) for k in cols},edits=len(changes))
    dump(folder/(tag+'_quality.json'),info)
    return [ref]+now,kept,info

def prepare(plan,root,folder):
    root,folder=Path(root),Path(folder)
    if folder.exists():require(not any(folder.iterdir()),'use new directory')
    folder.mkdir(parents=True,exist_ok=True)
    dump(folder/'rules.json',plan)
    summary={'sources':{},'joins':[]}
    try:
        cols,data,meta=adapt(plan['primary'],root,'main',folder)
        summary['sources']['main']=meta
        require(data,'no eligible records after source rules')
        for j,spec in enumerate(plan.get('joins',[]),1):
            tag='aux'+str(j)
            keys=spec['on'];card=spec['cardinality'];how=spec.get('how','left')
            require(card in ('1:1','m:1') and how in ('left','inner'),'unsupported join, aggregate many rows first')
            rhs,rows,detail=adapt(spec['source'],root,tag,folder)
            summary['sources'][tag]=detail
            require(keys and set(keys)<=set(cols)&set(rhs) and set(cols)&set(rhs)==set(keys),'align keys and rename colliding non-key fields')
            def idx(r):return tuple(r[k] for k in keys)
            index=defaultdict(list);left=Counter(idx(r) for r in data)
            for r in rows:index[idx(r)].append(r)
            issues=[];fatal=False
            for key in sorted(left.keys()|index.keys()):
                nl=left[key];nr=len(index.get(key,[]))
                problem=(not all(s.strip() for s in key)) or nr>1 or (nl>1 and card=='1:1')
                if problem or not nl or not nr:issues.append(dict(zip(keys,key),__left=nl,__right=nr,__issue='cardinality/null' if problem else 'unmatched'))
                if problem:fatal=True
            table(folder/(tag+'_exceptions.csv'),issues,keys+['__left','__right','__issue'])
            summary['joins'].append(dict(on=keys,rule=card,how=how,left=len(data),right=len(rows),unmatched_left=sum(n for k,n in left.items() if k not in index),
                unmatched_right=sum(len(rs) for k,rs in index.items() if k not in left),additional_rows_if_unchecked=sum(left[k]*(len(rs)-1) for k,rs in index.items() if len(rs)>1)))
            require(not fatal,'join would violate row grain; inspect '+tag+'_exceptions.csv')
            require(not (issues and spec.get('require_match',True)),'unmatched keys; review '+tag+'_exceptions.csv and explicitly approve a partial join if justified')
            extra=[k for k in rhs if k not in keys]
            data=[{**r,**{k:index[idx(r)][0][k] if idx(r) in index else '' for k in extra}} for r in data if how=='left' or idx(r) in index]
            require(data,'empty join');cols+=extra
            state=summary['joins'][-1];state['output']=len(data)
            require(len(data)==state['left']-(state['unmatched_left'] if how=='inner' else 0),'join balance')
        dest=folder/'ready.csv'
        table(dest,data,cols)
        with dest.open(encoding='utf-8-sig',newline='') as f:require(list(csv.DictReader(f))==data,'export mismatch')
        require(len({r['__main'] for r in data})==len(data),'unexpected fan-out')
        summary.update(state='ok',rows=len(data),sha256=sha(dest))
        dump(folder/'flow.json',summary)
        return summary
    except Exception as exc:
        summary.update(state='blocked',reason=str(exc))
        dump(folder/'flow.json',summary);raise
if __name__=='__main__':
    p=load(sys.argv[1]);print(json.dumps(prepare(p,Path(sys.argv[2]),Path(sys.argv[3])),ensure_ascii=False))
~~~~~~

## raw.csv

~~~~~~csv
id,metric,value,unit
 A ,mass,1000,mg
a,mass,1,g
b,mass,0,g
c,mass,ND,g
d,mass,-1,g
e,mass,1,g
e,mass,2,g
f,mass,1,lb
g,mass,<2,mg
h,mass,1.2300E-2,g
i,mass,,g
j,mass,NA?,mg
k,mass,−1,g
,mass,3,g
~~~~~~

## rules.json

~~~~~~json
{
  "key": [
    "id",
    "metric"
  ],
  "metric": "metric",
  "unit": "unit",
  "value": "value",
  "normalize": {
    "id": [
      "strip",
      "casefold"
    ],
    "value": [
      "map"
    ]
  },
  "maps": {
    "value": {
      "−1": "-1"
    }
  },
  "missing": {
    "ND": "not_detected",
    "": "empty"
  },
  "metrics": {
    "mass": {
      "target": "g",
      "factors": {
        "mg": "0.001",
        "g": "1"
      },
      "min": 0
    }
  }
}
~~~~~~

## sources_test.py

~~~~~~python
"""Local synthetic export, join and error tests."""
from pathlib import Path
import json,csv,sys,sqlite3,tempfile
from contextlib import closing
from prepare import prepare
def demo(root):
    (root/'values.csv').write_text('code,time,version,reading,unit\n001,1,1,25,mm\n001,1,2,21,mm\n002,1,1,3,cm\n003,1,1,41,mm\n004,1,1,5,cm\n005,1,1,50,cm\n006,1,1,6,bad\n007,1,1,N/A,cm\n',encoding='utf-8-sig')
    with closing(sqlite3.connect(root/'groups.db')) as con, con:
        con.execute('create table groups(id text, arm text)')
        con.executemany('insert into groups values (?,?)',[(f'{i:03}',('B' if i>3 else 'A')) for i in range(1,6)])
    return {'primary':{'file':'values.csv','rename':{'code':'id'},'key':['id','time'],'duplicates':'latest','version':'version','version_numeric':True,'fields':{
        'reading':{'numeric':True,'missing':['N/A',''],'required':True,'iqr':True,'unit_field':'unit','target_unit':'cm','units':{'mm':['0.1'],'cm':[1]}}}},
        'joins':[{'source':{'file':'groups.db','sql':'SELECT * FROM groups ORDER BY id'},'on':['id'],'cardinality':'m:1'}]}
def test(root):
    def run(job,k,bad=False):
        try:r=prepare(job,root,root/k)
        except ValueError as e:
            if not bad:raise
            assert json.loads((root/k/'flow.json').read_text('utf8'))['state']=='blocked'
            return str(e)
        assert not bad
        return r
    p=demo(root);r=run(p,'ok')
    q=r['sources']['main']
    assert q['raw']==8 and q['kept']==5 and q['flags']=={'reading:iqr':1}
    with (root/'ok/ready.csv').open(encoding='utf-8-sig') as f:v=list(csv.DictReader(f))
    assert [r['reading'] for r in v]==['2.1','3','4.1','5','50'] and v[0]['id']=='001'
    with closing(sqlite3.connect(root/'groups.db')) as con, con:con.execute("insert into groups values('001','A')")
    assert 'grain' in run(p,'fatal',True)
    assert not (root/'fatal/ready.csv').exists()
    with closing(sqlite3.connect(root/'groups.db')) as con, con:con.execute("delete from groups where id='001'")
    assert 'unmatched' in run(p,'missing',True)
    p['joins'][0]['require_match']=False
    assert run(p,'left')['rows']==5
    p['joins'][0]['how']='inner'
    assert run(p,'inner')['rows']==4
    (root/'multi.tsv').write_text('g\tx\ty\td\nA\t0\tNA\t01/08/2025\nA\t2\t3\t02/08/2025\nA\t4\t5\t03/08/2025\nA\tNA\t4\t04/08/2025\nB\tNA\t42\t01/08/2025\n')
    m={'primary':{'file':'multi.tsv','missing':['NA'],'fields':{'x':{'numeric':True,'impute':'median','basis':'synthetic rule','by':['g']},'y':{'numeric':True},'d':{'date_format':'%d/%m/%Y'}}}}
    z=run(m,'wide')
    assert z['sources']['main']['field_missing']['x']==1
    with (root/'wide/ready.csv').open(encoding='utf-8-sig') as f:v=list(csv.DictReader(f))
    assert v[3]['x']=='2' and v[4]['x']=='' and v[0]['d']=='2025-08-01'
    (root/'dup.csv').write_text('n,n\n1,2\n')
    assert 'header' in run({'primary':{'file':'dup.csv'}},'head',True)
    print('PASS units, IDs, latest, robust outlier, inner and left join, fan-out and missing blocks, stratified imputation, dates and duplicate headers')
if __name__=='__main__':
    with tempfile.TemporaryDirectory() as root:test(Path(root))
~~~~~~

## verify.py

~~~~~~python
"""Read artifacts from disk, independently check cell values using rational arithmetic."""
import csv,hashlib,json,sys
from pathlib import Path
from collections import Counter
from fractions import Fraction

def verify(src,conf,dest):
    src,conf,dest=map(Path,(src,conf,dest))
    p=json.loads(conf.read_text('utf-8-sig'),parse_float=str)
    q=json.loads((dest/'quality.json').read_text('utf8'))
    v,u=p['value'],p['unit']
    def require(ok,label):
        if not ok:raise ValueError(label)
    def sha(path):return hashlib.sha256(path.read_bytes()).hexdigest()
    def read(name):
        with (dest/name).open(encoding='utf8',newline='') as f:return list(csv.DictReader(f))
    require(sha(src)==q['input_sha256'] and sha(conf)==q['rules_sha256'],'different input or rules')
    for name,h in q['sha256'].items():require(h==sha(dest/name),name)
    audit=read('audit.csv');trail=read('lineage.csv');kept=read('retained.csv');ready=read('ready.csv')
    with src.open(encoding=p.get('encoding','utf-8-sig'),newline='') as f:
        rows=list(csv.DictReader(f,delimiter=p.get('delimiter',',')))
    require(len(rows)==len(audit)==len(trail)==q['input_rows'],'coverage')
    require(len(kept)==q['retained']==len({tuple(x[k] for k in p['key']) for x in kept}),'grain')
    require(len(ready)==q['usable'],'usable count')
    require([r['_record'] for r in kept]==[r['_record'] for r in audit if r['_keep']=='1'],'retention')
    require(ready==[{k:v for k,v in r.items() if k!='_qc'} for r in kept if r['_qc']=='ok'],'ready rows')
    require(not any(r[v] or r[u] for r in kept if r['_qc']!='ok'),'masked values')
    require(Counter(t['action'] for t in trail)==q['actions'],'actions')
    use={r['_record']:r for r in ready}
    for i,(orig,a,t) in enumerate(zip(rows,audit,trail),1):
        require(a['_record']==t['record']==str(i) and all(a[k]==value for k,value in orig.items()),('origin',i))
        require((t['action']=='usable')==(str(i) in use),('eligibility',i))
        if t['action']!='usable':continue
        r=use[str(i)];spec=p['metrics'][t['metric']]
        value=Fraction(t['token'])*Fraction(str(spec['factors'][t['unit']]))+Fraction(str(spec.get('offsets',{}).get(t['unit'],0)))
        require(value==Fraction(r[v]) and r[v]==t['accepted_value']==a['_value'] and r[u]==spec['target'],('conversion',i))
        for field,allowed in {**p.get('allowed',{}),**spec.get('allowed',{})}.items():
            require(r[field] in allowed,('QC',i))
    return dict(input=len(rows),retained=len(kept),usable=len(ready),verified_files=len(q['sha256']))
if __name__=='__main__':print(json.dumps(verify(*sys.argv[1:])))
~~~~~~

## wide.csv

~~~~~~csv
id,day,status,temp,temp_unit,mass_g
001,2024/01/01,pass,273.15,K,1
002,2024/01/01,fail,4,C,ND
003,2024/01/02,pass,−2,C,2
004,2024/01/03,pass,0,C,2
005,2024/01/03,pass,20,C,99
NA,2024/01/04,pass,3,C,4
~~~~~~

## wide.json

~~~~~~json
{
  "context":["id","day","status"],
  "wide":{"temp":{"metric":"temperature","unit_field":"temp_unit"},"mass_g":{"metric":"mass","unit":"g"}},
  "key":["id","day","metric"],"metric":"metric","value":"value","unit":"unit",
  "missing":{"ND":"undetected"},"missing_fields":{"id":["NA"]},
  "normalize":{"day":["date"],"value":["replace"]},
  "formats":{"day":"%Y/%m/%d"},"replacements":{"value":[["−","-"]]},
  "metrics":{
    "temperature":{"target":"C","factors":{"K":"1","C":"1"},"offsets":{"K":"-273.15"},"allowed":{"status":["pass"]},"source":"Synthetic example, temperature QC"},
    "mass":{"target":"g","factors":{"g":"1"},"min":0,"iqr_flag":true,"source":"Synthetic example, mass"}
  }
}
~~~~~~

## wide.py

~~~~~~python
"""Explicit melt. Never infer a unit from an unlabelled numeric column."""
from pathlib import Path
import csv, json, hashlib, sys
from clean import run

def melt(src,conf,out):
    src,conf,out=map(Path,(src,conf,out))
    if out.resolve() in [x.resolve().parent for x in (src,conf)]:raise ValueError('use a separate directory')
    out.mkdir(parents=True,exist_ok=True)
    p=json.loads(conf.read_text('utf-8-sig'),parse_float=str)
    mappings=p.pop('wide');keep=p.pop('context')
    fields=keep+[p['metric'],p['value'],p['unit']]
    if not mappings or len(set(fields))!=len(fields):raise ValueError('empty map or colliding names')
    tall=out/'tall.csv';rules=out/'tall.json'
    with src.open(encoding=p.pop('encoding','utf-8-sig'),newline='') as f, tall.open('w',encoding='utf8',newline='') as h,(out/'origin.csv').open('w',encoding='utf8',newline='') as log:
        rd=csv.reader(f,delimiter=p.pop('delimiter',','),strict=True)
        header=next(rd,[])
        required=set(keep)|set(mappings)
        for col,c in mappings.items():
            if ('unit' in c)==('unit_field' in c) or c.get('metric') not in p['metrics']:raise ValueError(('check metric/unit',col))
            if 'unit_field' in c:required.add(c['unit_field'])
        if len(set(header))!=len(header) or not required<=set(header):raise ValueError(('columns',required-set(header)))
        extra=set(header)-required
        if extra!=set(p.pop('ignore',[])):raise ValueError(('unaccounted columns, specify ignore explicitly',extra))
        target=csv.writer(h);loc=csv.writer(log)
        target.writerow(fields);loc.writerow(['record','source_row','source_column','unit_column','metric','unit','raw'])
        record=0
        for i,line in enumerate(rd,1):
            if len(line)!=len(header):raise ValueError(('ragged row',i))
            row=dict(zip(header,line))
            for col,c in mappings.items():
                record+=1
                unit=c['unit'] if 'unit' in c else row[c['unit_field']]
                target.writerow([row[k] for k in keep]+[c['metric'],row[col],unit])
                loc.writerow([record,i,col,c.get('unit_field',''),c['metric'],unit,row[col]])
    rules.write_text(json.dumps(p,ensure_ascii=False,indent=2),'utf8')
    info=run(tall,rules,out/'run')
    if info['input_rows']!=record:raise ValueError('cell count mismatch')
    data=dict(rows=record//len(mappings),cells=record,columns=list(mappings),
              sha256={a:hashlib.sha256(b.read_bytes()).hexdigest() for a,b in
                       [('raw',src),('rules',conf),('origin.csv',out/'origin.csv'),('tall.csv',tall)]})
    (out/'reshape.json').write_text(json.dumps(data,ensure_ascii=False,indent=2),'utf8')
    return data
if __name__=='__main__':print(json.dumps(melt(*sys.argv[1:]),ensure_ascii=False))
~~~~~~
