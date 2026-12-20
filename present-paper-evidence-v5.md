# 用论文证据组织一场学术汇报

## 好任务

将论文组织成适合特定听众的学术汇报，需要同时控制叙事、证据和时间。本工具从原始论文与指定母版出发，输出可编辑幻灯片、逐页讲稿、引用记录和版面核验信息。它不会代替研究者判断图表是否支持因果结论。

## 好作品

narrate.py 读取简报和真实版式，按内容区排布标题、图表、解读和引文。deck.py 保留原生表格与分类图。talkcheck.py 核对指定来源页的引文、时长、母版和演讲稿，生成逐页可疑数字与渲染差异。

## 好效果

用 pilot.md 生成 3 页、90 秒合成演示并用 PowerPoint 导出 PDF。核对了原生图、引用、讲稿、页数和提取文字。逐段检查能识别测试中的整句漏失与改错数字。栏间文字提取顺序、扫描页及图像证据仍需人工复核。

[下载独立包](present-paper-evidence-v5.zip) · [返回 V5 目录](V5.md) · [查阅 V4](present-paper-evidence-v4.md)

ZIP SHA-256  `a38c4bb4652f0d9a3a9bf4f40625f3a03e1265bb7e53b079cfc586a3f1d80ee7`

下方逐文件列出使用说明、可复现示例与源码。

## SKILL.md

~~~~~~markdown
---
name: present-paper-evidence
description: 将原论文按听众与时长组织成逐页主张和证据，在真实母版中生成带讲稿和来源的可编辑学术 PPTX，检查渲染和数值。
---

# 用论文证据组织一场学术汇报

S 指本包所在目录。在可写区读取任务与全文，先拿到真实版式和原文索引。阅读关键页、图注与补充资料，按实际材料填写 brief.json，参见 pilot.json。先在 render=false 下产出工作稿。

~~~sh
python "$S/deck.py" template.pptx > slots.json
python "$S/talkcheck.py" index article.pdf 800 > paper-pages.txt
python "$S/narrate.py" brief.json run
~~~

1. 确定听众最需要回答的问题。把研究问题、比较设计、关键证据、稳健性、限制与研究意义排成主线。每页一句可核实主张，和一条可见证据。按工单决定是否需要封面、文献页、精确页数及顺序。给关键结果留足解释时间，先检查精确时长总和。遇到综述按研究间共识和分歧讲，理论文按前提和结论的依赖讲，不套用实验模板。
2. 为每页填写简报，选择真实 layout。标题是短结论，lines 留少量必要解释，visual 放可编辑表、图或已核实的局部原图，caption 写观察对象、单位、误差与解读范围，cite 给读者可定位的图号和来源。引用图片要保留坐标、标尺和面板标识，原文未给数据时不能反向编造。notes 单独写成可口述的引导、证据和过渡，不照读标题。记录全部取舍和不确定性。
3. 在 run/layout.json 查estimated_overflow，在 run/review 中核对证据。短句优先，必要时换占位符或换版，不能缩小到看不清。任何科学主张均需回到原文。遇到复杂模板，用 deck.py 的定点计划按实际母版和槽位排版。只对可核实内容成稿。

## 交付前逐页复核

以原始工单里的听众、页数、时长、指定模板、语言和修改范围为准。先用 python "$S/talkcheck.py" index article.pdf 640 定位原文，再读相关页、附录和图表。检查单位、分母、符号、误差线定义、比较方向及未报告的不确定性。结论分开写作者报告、直接计算和解释。讲稿要指出看哪里、数据能支持什么、不能推出什么、如何过渡到下一页。口述时间按页相加，标题页也计时。复杂对象不要用整页截图替代。

用 python "$S/talkcheck.py" deck.pptx brief.json review render 导出并检查。brief 结构见 EXAMPLE.md。核对所有原始页图，逐一处理 audit.json 提示，检查页脚与占位符、裁切、字号、对比度、图表可编辑性和备注。修改后重新渲染。最终交付可编辑稿、从它实际导出的预览、页码到证据及讲稿表、修改与限制记录，并附契约要求的文件。原文件留在输入区。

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

在包目录执行，实际案例务必替换指定模板、来源和页计划。以下只测试合成材料，不引用真实研究。

~~~sh
python -c "from pptx import Presentation; Presentation().save('template.pptx')"
python narrate.py pilot.json run
python talkcheck.py run/deck.pptx pilot.json review render
~~~

示例产生 3 页可编辑汇报，90 秒。第 2 页是原生分类图和解读，数值 8.0 与 13.2 mV 对应 pilot.md。每次用全新输出目录。run/deck.pptx、layout.json、figures.json 和 review 文件夹保留结果。

每页增加 layout、lines 或 visual、notes、cite、caption。title 缺省取 claim。visual 用 {"picture":"figure.png"}、{"table":[["Visit","s"],["First","4.5"]]} 或 pilot.json 的 chart。需原文面板时在简报顶层给 paper 的 PDF 路径，visual 用 {"panel":{"page":2,"region":[0.1,0.2,0.9,0.7]}}，区域为归一化左、上、右、下。visual_side 可用 right，visual_fraction 默认 0.61。标题及内容槽可用 title_idx、body_idx 指定，布局缺槽时按模板安全区填 body_box（英寸）。未指定实际模板时应说明所用通用模板。

## 从大纲到交付

- Python 3.10+、python-pptx 1.0.2、Pillow、lxml。参考安装命令为 python -m pip install python-pptx==1.0.2 Pillow pypdf。优先用已提供环境，PDF 页检索用 pdftotext 或 pypdf，截图需 pdftoppm。LibreOffice 采用隔离用户目录。没有适用渲染器就保留 PPTX，报告未渲染。
- python deck.py template.pptx > template.json 会列出真实母版、版式、占位符及原始对象。页号从 1 开始，master 与 layout 从 0 开始，占位符使用 idx。python deck.py --draft template.pptx 6 > draft.json 仅生成待填写的页计划，不能把空白骨架交付。
- talkcheck.py 使用简报 JSON。顶层有 audience、count、duration（总秒数）、可选 template 和 pages 数组。每页写 role、claim、evidence、limits、seconds。可选 cite 为上屏引用，must_show 为上屏原文数组，anchors 示例为 [{"file":"article.pdf","page":2,"quote":"exact short passage","locator":"Table 1"}]，引文按指定页内唯一片段检索。证据位于图像时记录图号、面板、区域和目视结果，文字命中不能代替图像核对。未匹配留待核查。
- 执行 python talkcheck.py deck.pptx brief.json review render，用真实演示稿导出 PDF 并复核。第四个参数也可给实际导出的 PDF，省略它只检查 PPTX。review/audit.json 记录模板绑定、时间、来源、未核实数字、漏字和空间风险。speaker.md 保留逐页讲稿。review 页图需另看坐标、颜色、上下标、遮挡和清晰度。文字提取顺序、数字格式转换和设计性叠放可能误报。重新导出后按最终文件复查。打开可编辑文件检查原生图表、表格、链接及讲稿。
~~~~~~

## SUBMISSION.md

~~~~~~markdown
# 用论文证据组织一场学术汇报

## 好任务

将论文组织成适合特定听众的学术汇报，需要同时控制叙事、证据和时间。本工具从原始论文与指定母版出发，输出可编辑幻灯片、逐页讲稿、引用记录和版面核验信息。它不会代替研究者判断图表是否支持因果结论。

## 好作品

narrate.py 读取简报和真实版式，按内容区排布标题、图表、解读和引文。deck.py 保留原生表格与分类图。talkcheck.py 核对指定来源页的引文、时长、母版和演讲稿，生成逐页可疑数字与渲染差异。

## 好效果

用 pilot.md 生成 3 页、90 秒合成演示并用 PowerPoint 导出 PDF。核对了原生图、引用、讲稿、页数和提取文字。逐段检查能识别测试中的整句漏失与改错数字。栏间文字提取顺序、扫描页及图像证据仍需人工复核。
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

## deck.py

~~~~~~python
"""Template-first assembly and targeted editing. Page references are 1-based, layout indexes 0-based."""
import collections.abc,sys,json,hashlib,subprocess,shutil,zipfile,platform
from pathlib import Path
import pptx
from pptx import Presentation
from pptx.util import Inches,Pt
from PIL import Image

def dump(p,d):p.write_text(json.dumps(d,ensure_ascii=False,indent=2),'utf8')
def sha(p):return hashlib.sha256(Path(p).read_bytes()).hexdigest()
def describe(s):
    def inch(v):return None if v is None else round(v/914400,4)
    r={'id':s.shape_id,'name':s.name,'bounds':[inch(getattr(s,k)) for k in ('left','top','width','height')]}
    if s.is_placeholder:r.update(idx=s.placeholder_format.idx,kind=str(s.placeholder_format.type))
    if s.has_text_frame:r['text']=s.text
    if s.has_table:r['table']=[[c.text for c in row.cells] for row in s.table.rows]
    if s.has_chart:
        try:r.update(chart=str(s.chart.chart_type),data=chart_payload(s.chart))
        except (ValueError,TypeError,IndexError,AttributeError,NotImplementedError):r['chart']='manual review'
    if hasattr(s,'image'):
        r['crop']=[getattr(s,'crop_'+k) for k in ('left','top','right','bottom')]
        r['image_sha256']=hashlib.sha256(s.image.blob).hexdigest()
    r['hash']=obj_digest(s)
    if hasattr(s,'shapes'):r['children']=[describe(a) for a in s.shapes]
    return r
def inspect(pr):
    return dict(size=[pr.slide_width/914400,pr.slide_height/914400],
      masters=[[dict(layout=i,name=l.name,slots=[describe(s) for s in l.placeholders]) for i,l in enumerate(m.slide_layouts)] for m in pr.slide_masters],
      slides=[dict(page=i+1,layout=s.slide_layout.name,layout_part=str(s.slide_layout.part.partname),master_part=str(s.slide_layout.slide_master.part.partname),shapes=[describe(a) for a in s.shapes],
       notes=s.notes_slide.notes_text_frame.text if s.has_notes_slide and s.notes_slide.notes_text_frame is not None else '') for i,s in enumerate(pr.slides)])
def drop(pr,i):
    ids=pr.slides._sldIdLst
    pr.part.drop_rel(ids[i].rId);ids.remove(ids[i])
def box(obj):return [Inches(x) for x in obj['box']]
def put(s,val):
    if isinstance(val,str):val={'text':val}
    if not s.has_text_frame:raise ValueError('not a text slot')
    tf=s.text_frame
    if 'old' in val and tf.text!=val['old']:raise ValueError(('stale edit',s.name,tf.text))
    if 'replace' in val:
        replace_fragment(tf,*val['replace'])
    else:
        tf.text=val['text']
        tf.word_wrap=True
    for par in tf.paragraphs:
        for r in par.runs:
            if 'pt' in val:r.font.size=Pt(val['pt'])
            if 'font' in val:r.font.name=val['font']
def insert(s,o):
    x,y,w,h=box(o)
    if 'chart' in o:sh=add_chart(s,o,x,y,w,h)
    elif 'picture' in o:
        with Image.open(o['picture']) as img:iw,ih=img.size
        scale=min(w/iw,h/ih);a,b=int(scale*iw),int(scale*ih)
        sh=s.shapes.add_picture(o['picture'],int(x+(w-a)/2),int(y+(h-b)/2),a,b)
    elif 'table' in o:
        rows=o['table'];sh=s.shapes.add_table(len(rows),len(rows[0]),x,y,w,h)
        for j,row in enumerate(rows):
            if len(row)!=len(rows[0]):raise ValueError('ragged table')
            for k,value in enumerate(row):
                cell=sh.table.cell(j,k);cell.text=str(value)
                for p in cell.text_frame.paragraphs:p.font.size=Pt(o.get('pt',16))
    else:
        sh=s.shapes.add_textbox(x,y,w,h);put(sh,o)
    sh.name=o.get('name',sh.name)
def replace_fragment(tf,a,b):
    if not a or tf.text.count(a)!=1 or any(c in a+b for c in '\n\v\r'):raise ValueError('require one inline match')
    for p in tf.paragraphs:
        if a not in p.text:continue
        if ''.join(r.text for r in p.runs)!=p.text:raise ValueError('field or break in paragraph')
        lo=p.text.index(a);hi=lo+len(a);cursor=0
        for r in p.runs:
            v=r.text;end=cursor+len(v)
            if end>lo and cursor<hi and v:
                r.text=v[:max(0,lo-cursor)]+(b if cursor<=lo else '')+v[max(0,hi-cursor):]
            cursor=end
        return
    raise ValueError('not an inline match')

def prooflinks(p,out):
    import re,unicodedata
    def norm(s):return re.sub(r'\s+',' ',unicodedata.normalize('NFC',s)).strip()
    src=Path(p['paper'])
    if src.suffix.lower()=='.pdf':
        txt=subprocess.check_output(['pdftotext','-layout','-enc','UTF-8',str(src),'-'],timeout=60).decode('utf8')
    else:txt=src.read_text('utf-8-sig')
    pp=txt.split('\f')
    if not pp[-1].strip():pp.pop()
    rows=[]
    next_number=p.get('count',0)-sum('existing' not in row for row in p['pages'])
    for i,page in enumerate(p['pages'],1):
        if 'existing' not in page:next_number+=1
        n=page.get('existing',next_number)
        for ref in page.get('refs',[]):
            j=ref['page'];quote=norm(ref['quote'])
            if not quote or j<1 or j>len(pp) or norm(pp[j-1]).count(quote)!=1:raise ValueError(('check quote',n,j,quote))
            t=norm(pp[j-1]);k=t.index(quote)
            rows.append(dict(slide=n,page=j,quote=quote,context=t[max(0,k-90):k+len(quote)+90],claim=page['claim']))
        if p.get('require_refs') and not page.get('refs'):raise ValueError(('no page anchor',n))
    dump(out/'anchors.json',dict(sha256=sha(src),pages=len(pp),matches=rows))
def fingerprint(pr):
    from lxml.etree import tostring
    return [{str(a.shape_id):obj_digest(a) for a in slide.shapes} for slide in pr.slides]
def check_changes(p,before,after,orig,now,out):
    changes=[]
    for j,(a,b) in enumerate(zip(orig,now),1):
        page=next((v for v in p['pages'] if v.get('existing')==j),{})
        ids=set(map(str,page.get('ids',{})))
        ids.update(str(z['id']) for z in before['slides'][j-1]['shapes'] if str(z.get('idx')) in page.get('slots',{}))
        touched={k for k in a if a[k]!=b.get(k)}
        extra=set(b)-set(a)
        changes.append(dict(page=j,changed=sorted(touched),added=sorted(extra),unchanged=sorted(set(a)-touched)))
        if touched-ids or len(extra)!=len(page.get('add',[])):raise ValueError(('unplanned object',j,touched-ids,extra))
        for k in ('layout_part','master_part','notes'):
            if k=='notes' and 'notes' in page:continue
            if before['slides'][j-1][k]!=after['slides'][j-1][k]:raise ValueError(('unexpected',j,k))
    dump(out/'changes.json',changes)
def migrate(src,s,page,out):
    from io import BytesIO
    copied=[];taken=set()
    keys={str(a.shape_id) for a in src.shapes}
    pick=set(page['transfer']);skip=set(page.get('omit',{}))
    if (pick|skip)-keys or pick&skip:raise ValueError('unknown or ambiguous source id')
    for obj in src.shapes:
        key=str(obj.shape_id)
        if key in page.get('omit',{}):
            if not page['omit'][key].strip():raise ValueError('give omission reason')
            continue
        if obj.has_text_frame and not obj.text and obj.is_placeholder:continue
        dest=page['transfer'].get(key,{'idx':obj.placeholder_format.idx} if obj.is_placeholder else {})
        if 'idx' in dest and (not obj.has_text_frame or 'within' in dest):
            dest=region_for(s,dest)
        elif 'within' in dest:dest=region_for(s,dest)
        if 'idx' in dest:
            idx=dest['idx']
            if idx in taken or str(idx) in page.get('slots',{}):raise ValueError(('slot reused',idx))
            taken.add(idx);target=s.placeholders[idx]
            if not obj.has_text_frame or not target.has_text_frame:raise ValueError(('use box',key))
            put(target,obj.text)

        elif 'box' in dest:
            x,y,w,h=box(dest)
            if obj.has_table:
                insert(s,dict(dest,table=describe(obj)['table']));target=s.shapes[-1]
                transfer_table(obj,target,dest.get('pt',16))
            elif obj.has_chart:
                target=copy_native_plot(obj,s,dest)
            elif hasattr(obj,'image'):
                if obj.rotation or obj._element.xpath('.//a:xfrm[@flipH="1" or @flipV="1"]'):raise ValueError('rotated or flipped media')
                pic=obj.image;u,v=pic.size
                u*=1-obj.crop_left-obj.crop_right;v*=1-obj.crop_top-obj.crop_bottom
                if min(u,v)<=0:raise ValueError('empty media crop')
                scale=min(w/u,h/v);u,v=int(scale*u),int(scale*v)
                target=s.shapes.add_picture(BytesIO(pic.blob),int(x+(w-u)/2),int(y+(h-v)/2),u,v)
                for k in ('top','bottom','left','right'):setattr(target,'crop_'+k,getattr(obj,'crop_'+k))
            elif obj.has_text_frame and obj.text:
                insert(s,dict(dest,text=obj.text));target=s.shapes[-1]
            else:raise ValueError(('manual object transfer',key))
        else:raise ValueError(('missing transfer destination',key))
        if obj.has_text_frame and target.has_text_frame:
            # Keep meaningful emphasis while inheriting theme, size and font from destination.
            for u,v in zip(obj.text_frame.paragraphs,target.text_frame.paragraphs):
                v.level=u.level
                if ''.join(r.text for r in u.runs)==u.text and u.runs:
                    v.clear()
                    for old in u.runs:
                        r=v.add_run();r.text=old.text
                        r.font.bold=old.font.bold;r.font.italic=old.font.italic;r.font.underline=old.font.underline
                        if 'pt' in dest:r.font.size=Pt(dest['pt'])
                        if 'font' in dest:r.font.name=dest['font']
                        if old._r.rPr is not None and old._r.rPr.get('baseline') is not None:
                            r._r.get_or_add_rPr().set('baseline',old._r.rPr.get('baseline'))
                        if old._r.xpath('./a:rPr/a:hlinkClick') and old.hyperlink.address:r.hyperlink.address=old.hyperlink.address
        copied.append(dict(source=obj.shape_id,target=target.shape_id,dest=dest))
    if src.has_notes_slide and 'notes' not in page and src.notes_slide.notes_text_frame is not None:
        s.notes_slide.notes_text_frame.text=src.notes_slide.notes_text_frame.text
    return copied
def binding(slide):
    from pptx.opc.constants import RELATIONSHIP_TYPE as RT
    master=slide.slide_layout.slide_master
    theme=master.part.part_related_by(RT.THEME)
    return [hashlib.sha256(a.blob).hexdigest() for a in (slide.slide_layout.part,master.part,theme)]
def add_chart(s,o,x,y,w,h):
    from pptx.chart.data import CategoryChartData
    from pptx.enum.chart import XL_CHART_TYPE
    data=CategoryChartData();c=o['chart'];data.categories=c['categories']
    if not c['series'] or not c['categories']:raise ValueError('empty chart')
    for name,v in c['series'].items():
        if len(v)!=len(c['categories']):raise ValueError('chart length')
        data.add_series(name,v)
    sh=s.shapes.add_chart(getattr(XL_CHART_TYPE,c.get('type','COLUMN_CLUSTERED')),x,y,w,h,data)
    sh.chart.has_legend=len(c['series'])>1
    sh.chart.value_axis.has_title=True;sh.chart.value_axis.axis_title.text_frame.text=c['axis']
    return sh

def chart_payload(c):
    """Lossless inputs for plain, flat text category charts. Don't guess dates or XY."""
    if len(c.plots)!=1 or c.chart_type.name not in (
        'COLUMN_CLUSTERED','COLUMN_STACKED','BAR_CLUSTERED','BAR_STACKED','LINE','LINE_MARKERS','AREA'):
        raise ValueError('needs manual audit of plot type')
    cats=c.plots[0].categories
    if cats.depth!=1 or not c._chartSpace.xpath('.//c:cat/c:strRef'):
        raise ValueError('need flat text categories')
    series={s.name:list(s.values) for s in c.series}
    if len(series)!=len(c.series):raise ValueError('duplicate series name')
    return dict(type=c.chart_type.name,categories=[x.label for x in cats],series=series,
        axis=c.value_axis.axis_title.text_frame.text if c.value_axis.has_title else '')

def obj_digest(a):
    from lxml.etree import tostring
    h=hashlib.sha256(tostring(a._element,method='c14n'))
    if a.has_chart:
        part=a.chart.part
        h.update(part.blob)
        for rel in part.rels.values():
            if not rel.is_external and rel.reltype.endswith('/package'):h.update(rel.target_part.blob)
    if hasattr(a,'image'):h.update(a.image.blob)
    return h.hexdigest()

def checked_edit(slide,sh,val):
    if not isinstance(val,dict):put(sh,val);return
    if 'before_hash' in val and val['before_hash']!=obj_digest(sh):raise ValueError('stale object digest')
    commands=set(val)&{'cells','chart_update','replace','text'}
    if len(commands)>1 or (not commands and 'box' not in val):raise ValueError('select one operation; optional box')
    if 'cells' in val:
        seen=set()
        for q in val['cells']:
            rc=(q['row'],q['col'])
            if min(rc)<0 or rc in seen:raise ValueError('invalid cell')
            seen.add(rc)
            c=sh.table.cell(*rc)
            if c.is_spanned or c.text!=q['old']:raise ValueError(('stale or merged cell',rc,c.text))
            if 'replace' in q:replace_fragment(c.text_frame,*q['replace'])
            else:c.text=q['text']
    elif 'chart_update' in val:
        from pptx.chart.data import CategoryChartData
        c=sh.chart;prev=chart_payload(c);change=val['chart_update']
        if change['before']!=prev['series'] or change['categories']!=prev['categories']:raise ValueError('stale chart')
        if list(change['series'])!=list(prev['series']):raise ValueError('keep series order/names')
        if any(rel.is_external for rel in c.part.rels.values()):raise ValueError('external chart')
        if sum(a.has_chart and a.chart.part is c.part for page in slide.part.package.presentation_part.presentation.slides for a in page.shapes)!=1:
            raise ValueError('shared chart')
        data=CategoryChartData();data.categories=prev['categories']
        for name,values in change['series'].items():
            if len(values)!=len(data.categories):raise ValueError('chart length')
            data.add_series(name,values)
        c.replace_data(data)
        if chart_payload(c)['series']!=change['series']:raise ValueError('chart cache mismatch')
    elif commands:put(sh,val)
    if 'box' in val:
        sh.left,sh.top,sh.width,sh.height=box(val)

def region_for(slide,o):
    o=dict(o)
    if 'idx' in o:
        if 'box' in o:raise ValueError('use one of idx/box')
        ph=slide.placeholders[o.pop('idx')]
        if getattr(ph,'text','').strip():raise ValueError('occupied slot')
        o['box']=[getattr(ph,k)/914400 for k in ('left','top','width','height')]
    if 'within' in o:
        u,v,a,b=o.pop('within')
        if min(u,v)<0 or min(a,b)<=0 or u+a>1.000001 or v+b>1.000001:raise ValueError('relative bounds')
        x,y,w,h=o['box'];o['box']=[x+u*w,y+v*h,a*w,b*h]
    if min(o['box'][2:])<=0:raise ValueError('nonpositive dimensions')
    return o

def extract_panel(p,n,o,out,seq,assets):
    spec=o['panel'];j=spec['page'];l,t,r,b=spec['region']
    if type(j)!=int or j<1 or not (0<=l<r<=1 and 0<=t<b<=1):raise ValueError('invalid paper region')
    source=Path(p['paper']).resolve()
    if source.suffix.lower()!='.pdf':raise ValueError('panel requires a PDF')
    stem=out/('paper-%03d'%j)
    if not any(a['page']==j for a in assets):
        subprocess.run(['pdftoppm','-singlefile','-f',str(j),'-l',str(j),'-scale-to','2600','-png',str(source),str(stem)],check=True,timeout=65)
    file=out/('panel-%03d-%02d.png'%(n,seq))
    with Image.open(stem.with_suffix('.png')) as img:
        bounds=[round(x*s) for x,s in zip((l,t,r,b),img.size*2)]
        chunk=img.crop(bounds)
        if min(chunk.size)<24:raise ValueError('tiny panel')
        chunk.save(file)
    assets.append(dict(slide=n,page=j,region=spec['region'],pixels=chunk.size,file=file.name,sha256=sha(file),figure=spec['figure']))
    return dict(o,picture=str(file),name=o.get('name',spec['figure']+' / PDF p.'+str(j)))

def transfer_table(src,dst,pt):
    a,b=src.table,dst.table
    dw,dh=dst.width,dst.height
    aw=sum(x.width for x in a.columns);ah=sum(x.height for x in a.rows)
    for i,col in enumerate(a.columns):b.columns[i].width=round(dw*col.width/aw)
    for j,row in enumerate(a.rows):b.rows[j].height=round(dh*row.height/ah)
    for i,row in enumerate(a.rows):
        for j,c in enumerate(row.cells):
            if c.is_merge_origin:b.cell(i,j).merge(b.cell(i+c.span_height-1,j+c.span_width-1))
    for i,row in enumerate(a.rows):
        for j,c in enumerate(row.cells):
            if not c.is_spanned:
                cell=b.cell(i,j);cell.text=c.text
                for par in cell.text_frame.paragraphs:par.font.size=Pt(pt)
    for flag in ('first_row','first_col','last_row','last_col','horz_banding','vert_banding'):
        setattr(b,flag,getattr(a,flag))

def layout_review(pr,out):
    import unicodedata,math
    problems=[]
    for i,s in enumerate(pr.slides,1):
        active=[]
        for a in s.shapes:
            label=getattr(a,'text','').strip()
            if not (label or a.has_chart or a.has_table or hasattr(a,'image')):continue
            x,y,w,h=[getattr(a,k) for k in ('left','top','width','height')]
            if None in (x,y,w,h) or min(w,h)<=0:continue
            for k,X,Y,W,H in active:
                area=max(0,min(x+w,X+W)-max(x,X))*max(0,min(y+h,Y+H)-max(y,Y))
                ratio=area/min(w*h,W*H)
                if ratio>.04:problems.append(dict(page=i,ids=[k,a.shape_id],risk='overlap',fraction=round(ratio,3)))
            active.append((a.shape_id,x,y,w,h))
            if hasattr(a,'image') and any(getattr(a,'crop_'+side) for side in ('left','right','top','bottom')):
                problems.append(dict(page=i,ids=[a.shape_id],risk='source crop: inspect axis labels, legend and panel boundaries'))
            if label:
                size=max([r.font.size.pt for p in a.text_frame.paragraphs for r in p.runs if r.font.size] or [26 if a==s.shapes.title else 18])
                lengths=[sum(1 if unicodedata.east_asian_width(u) in 'WF' else .51 for u in l) for l in label.splitlines()]
                lines=sum(max(1,math.ceil(length*size/max(1,w/12700-14.4))) for length in lengths)
                if lines*size*1.13>h/12700:problems.append(dict(page=i,ids=[a.shape_id],risk='estimate text height',lines=lines,assumed_pt=size))
            if a.has_table and any(r.height/12700<14 for r in a.table.rows):problems.append(dict(page=i,ids=[a.shape_id],risk='tight row'))
    dump(out/'review.json',problems)
    return len(problems)


def page_record(p,loaded,evidence,assets,out):
    """Link primary-source excerpts to exact editable values, including visible chart data."""
    import re,unicodedata
    def normal(t):return re.sub(r'\s+','',unicodedata.normalize('NFC',str(t)))
    def tokens(shape):
        if shape.has_text_frame:yield shape.text
        if shape.has_table:
            for c in shape.table.iter_cells():yield c.text
        if shape.has_chart:
            try:d=chart_payload(shape.chart)
            except (ValueError,AttributeError,IndexError,TypeError):return
            yield d['axis']
            for v in d['categories']:yield v
            for name,items in d['series'].items():
                yield name
                for v in items:
                    if v is not None:yield str(v)
        for child in getattr(shape,'shapes',[]):yield from tokens(child)
    def match(v,text):
        v=normal(v)
        if not v:return False
        pre=r'(?<![\d.+−-])' if v[0].isdigit() else ''
        post=r'(?!\d|\.\d)' if v[-1].isdigit() else ''
        return bool(re.search(pre+re.escape(v)+post,normal(text)))
    rows=[]
    for pg,e in zip(p['pages'],evidence):
        j=e['page'];s=loaded.slides[j-1];notes=s.notes_slide.notes_text_frame.text if s.has_notes_slide and s.notes_slide.notes_text_frame is not None else ''
        items=[(a.shape_id,t) for a in s.shapes for t in tokens(a)]
        if p.get('require_notes') and not notes.strip():raise ValueError(('empty speaker notes',j))
        checks=[]
        for ref in pg.get('refs',[]):
            for v in ref.get('values',[]):
                if not p.get('paper') or not match(v,ref['quote']):raise ValueError(('not in quote',j,v))
                ids=sorted({k for k,t in items if match(v,t)})
                if not ids:raise ValueError(('missing or changed value',j,v))
                checks.append(dict(source_page=ref['page'],value=v,object_ids=ids))
        rows.append(dict(**e,title=s.shapes.title.text if s.shapes.title and s.shapes.title.has_text_frame else '',
            notes=notes,role=pg.get('role'),refs=pg.get('refs',[]),value_checks=checks,layout=s.slide_layout.name,
            panels=[a for a in assets if a['slide']==j]))
    dump(out/'page-map.json',sorted(rows,key=lambda d:d['page']))

def copy_native_plot(obj,s,dest):
    # Rebuild with target theme; reject information that a plain chart would discard.
    c=obj.chart;d=chart_payload(c)
    unsupported=('errBars','trendline','dLbls','dispUnits','logBase','extLst')
    if any(c._chartSpace.xpath('.//c:'+tag) for tag in unsupported) or any(r.is_external for r in c.part.rels.values()):
        raise ValueError('custom labels, errors, trends, external sources or extensions need manual preservation')
    dst=add_chart(s,dict(chart=d),*box(dest));target=dst.chart
    target.has_legend=c.has_legend
    if c.has_legend:target.legend.position=c.legend.position
    if c.has_title:target.chart_title.text_frame.text=c.chart_title.text_frame.text
    for a,b in [(c.value_axis,target.value_axis),(c.category_axis,target.category_axis)]:
        b.has_title=a.has_title
        if a.has_title:b.axis_title.text_frame.text=a.axis_title.text_frame.text
        b.reverse_order=a.reverse_order
        if a.tick_labels.number_format!='General':
            b.tick_labels.number_format=a.tick_labels.number_format
            b.tick_labels.number_format_is_linked=a.tick_labels.number_format_is_linked
    target.value_axis.minimum_scale=c.value_axis.minimum_scale
    target.value_axis.maximum_scale=c.value_axis.maximum_scale
    return dst


def build(plan,dest):
    p=json.loads(Path(plan).read_text('utf-8-sig'));out=Path(dest);out.mkdir(exist_ok=True,parents=True)
    path=out/'deck.pptx';base=Path(p['base'])
    for artefact in ('deck.pptx','deck.pdf','plan.json','base.json','source.json','final.json','run.json'):
        target=(out/artefact).resolve()
        if any(target==Path(p[k]).resolve() for k in ('base','source','paper') if p.get(k)):raise ValueError('output would overwrite input')
    if path.resolve()==base.resolve():raise ValueError('immutable base')
    pr=Presentation(base);before=inspect(pr);dump(out/'base.json',before)
    if any(pg.get('refs') or any('panel' in v for v in pg.get('add',[])) for pg in p['pages']) and not p.get('paper'):raise ValueError('paper path required')
    if p.get('paper') and (p.get('require_refs') or any(pg.get('refs') for pg in p['pages'])):prooflinks(p,out)
    original=fingerprint(pr);moves=[];bindings={}
    if p.get('source'):
        if path.resolve()==Path(p['source']).resolve():raise ValueError('immutable source')
        sp=Presentation(p['source'])
    source=inspect(Presentation(p['source'])) if p.get('source') else before
    if p.get('source'):dump(out/'source.json',source)
    if p['mode']=='build':
        for i in reversed(range(len(pr.slides))):drop(pr,i)
    elif p['mode']!='edit':raise ValueError('mode')
    evidence=[];seen=set();assets=[]
    if p.get('require_refs') and not p.get('paper'):raise ValueError('paper required for anchors')
    for n,page in enumerate(p['pages'],1):
        if not str(page['evidence'] or '').strip() or not str(page['claim'] or '').strip(): raise ValueError('claim and source required')
        if 'existing' in page:
            j=page['existing']
            if j<1 or j in seen or p['mode']!='edit':raise ValueError('page selector')
            seen.add(j);s=pr.slides[j-1]
        else:
            s=pr.slides.add_slide(pr.slide_masters[page.get('master',0)].slide_layouts[page['layout']]);j=len(pr.slides)
        bindings[j]=binding(s)
        if 'transfer' in page:
            if p['mode']!='build' or not p.get('source') or not 1<=page['source_page']<=len(sp.slides):raise ValueError('source selection')
            src=sp.slides[page['source_page']-1]
            moves.append(dict(page=j,source=page['source_page'],objects=migrate(src,s,page,out),omitted=page.get('omit',{})))
        for key,v in page.get('slots',{}).items():put(s.placeholders[int(key)],v)
        for key,v in page.get('ids',{}).items():
            sh,=[z for z in s.shapes if z.shape_id==int(key)];checked_edit(s,sh,v)
        for seq,o in enumerate(page.get('add',[])):
            opt=region_for(s,o)
            if 'panel' in o:opt=extract_panel(p,j,opt,out,seq,assets)
            insert(s,opt)
        if 'notes' in page:s.notes_slide.notes_text_frame.text=page['notes']
        evidence.append(dict(page=j,claim=page['claim'],evidence=page['evidence'],limits=page.get('limits'),seconds=page.get('seconds'),reason=page.get('reason'),source_page=page.get('source_page')))
    if len(pr.slides)!=p['count']:raise ValueError('slide count')
    if 'duration' in p and (len(evidence)!=p['count'] or any(not isinstance(e['seconds'],(int,float)) or e['seconds']<0 for e in evidence) or abs(sum(e['seconds'] for e in evidence)-p['duration'])>1e-6):raise ValueError('duration must cover all pages')
    if p.get('all_pages') and (not p.get('source') or {e['source'] for e in moves}!=set(range(1,len(sp.slides)+1))):raise ValueError('missing source page')
    pr.save(path)
    with zipfile.ZipFile(path) as z:assert not z.testzip()
    after=inspect(Presentation(path));dump(out/'final.json',after);dump(out/'evidence.json',evidence)
    loaded=Presentation(path)
    if p['mode']=='edit':check_changes(p,before,after,original,fingerprint(loaded),out)
    for j,b in bindings.items():
        if binding(loaded.slides[j-1])!=b:raise ValueError(('layout/master/theme drift',j))
    for row in moves:
        a=sp.slides[row['source']-1];b=loaded.slides[row['page']-1]
        pg=p['pages'][row['page']-1]
        if 'notes' not in pg and source['slides'][row['source']-1]['notes']!=after['slides'][row['page']-1]['notes']:
            raise ValueError('lost notes')
        for item in row['objects']:
            src,=[x for x in a.shapes if x.shape_id==item['source']]
            dst,=[x for x in b.shapes if x.shape_id==item['target']]
            if src.has_chart and chart_payload(src.chart)!=chart_payload(dst.chart):raise ValueError('chart lost')
            if hasattr(src,'image') and describe(src)['crop']!=describe(dst)['crop']:raise ValueError('crop lost')
            if src.has_table and [(c.span_width,c.span_height) for c in src.table.iter_cells()]!=[(c.span_width,c.span_height) for c in dst.table.iter_cells()]:raise ValueError('table merge lost')
            if src.has_text_frame and src.text!=dst.text or src.has_table and describe(src)['table']!=describe(dst)['table'] or hasattr(src,'image') and src.image.blob!=dst.image.blob:raise ValueError(('lost content',item))
    dump(out/'bindings.json',dict(layout_master_theme=bindings,moves=moves))
    page_record(p,loaded,evidence,assets,out)
    diff=[];warnings=[]
    for i,slide in enumerate(after['slides']):
        ref=next((e['source_page'] for e in evidence if e['page']==i+1),None) or i+1
        orig=source['slides'][ref-1] if 1<=ref<=len(source['slides']) else None
        diff.append(dict(page=i+1,source_page=ref if orig else None,changed=orig!=slide,layout=slide['layout'],before=orig,after=slide))
        if not slide['notes']:warnings.append([i+1,'missing notes'])
        for sh in slide['shapes']:
            x,y,w,h=sh['bounds']
            if None not in (x,y,w,h) and (x<-.002 or y<-.002 or x+w>after['size'][0]+.002 or y+h>after['size'][1]+.002):warnings.append([i+1,sh['name'],'off canvas'])
    dump(out/'diff.json',diff)
    log=dict(review_flags=layout_review(loaded,out),base=sha(base),plan=sha(plan),deck=sha(path),python=platform.python_version(),pptx=pptx.__version__,warnings=warnings,render='not requested')
    if p.get('source'):log['source']=sha(p['source'])
    if p.get('paper'):log['paper']=sha(p['paper'])
    dump(out/'run.json',log)
    if p.get('render',True):
        exe=shutil.which('soffice') or shutil.which('libreoffice')
        if not exe: raise RuntimeError('PPTX saved. Render separately, no LibreOffice found.')
        import tempfile
        with tempfile.TemporaryDirectory() as tmp:
            subprocess.run([exe,'-env:UserInstallation='+Path(tmp).as_uri(),'--headless','--convert-to','pdf','--outdir',tmp,str(path.resolve())],check=True,timeout=100)
            pdf=Path(tmp)/'deck.pdf'
            if not pdf.is_file() or not pdf.stat().st_size:raise ValueError('render failed')
            shutil.copyfile(pdf,out/'deck.pdf')
        log['renderer']=subprocess.run([exe,'--version'],capture_output=True,timeout=15).stdout.decode('utf8','replace').strip()
        log['render']='PDF generated, inspect all pages'
        dump(out/'run.json',log)
    return log
def suggest(argv):
    """Propose real layout and slot selectors. No inferred claims or evidence."""
    from pptx.opc.constants import RELATIONSHIP_TYPE as RT
    from lxml.etree import fromstring
    cmd,base,*args=argv
    if cmd not in ('--draft','--edits','--migrate'):raise ValueError('use --draft template.pptx N | --edits start.pptx | --migrate template.pptx start.pptx')
    p=Presentation(base)
    src=Presentation(args[0]) if cmd=='--migrate' else p
    n=int(args[0]) if cmd=='--draft' else len(src.slides)
    if n<1:raise ValueError('empty presentation')
    def role(a):
        if a.shape_type is None or not a.is_placeholder:return 'other'
        kind=str(a.placeholder_format.type).split(' ')[0]
        if kind in ('TITLE','CENTER_TITLE','VERTICAL_TITLE'):return 'title'
        if kind in ('BODY','OBJECT','VERTICAL_BODY','VERTICAL_OBJECT','SUBTITLE'):return 'body'
        if kind in ('PICTURE','TABLE','CHART','BITMAP'):return 'visual'
        return 'other'
    choices=[];themes=[]
    for m,master in enumerate(p.slide_masters):
        raw=fromstring(master.part.part_related_by(RT.THEME).blob)
        ns={'a':'http://schemas.openxmlformats.org/drawingml/2006/main'}
        colors={el.tag.split('}')[-1]:el[0].get('lastClr',el[0].get('val')) for el in raw.xpath('.//a:clrScheme/*',namespaces=ns) if len(el)}
        fonts=[el.get('typeface') for el in raw.xpath('.//a:fontScheme/*/a:latin | .//a:fontScheme/*/a:font[@script="Hans"]',namespaces=ns)]
        themes.append(dict(master=m,fonts=fonts,colors=colors))
        for i,l in enumerate(master.slide_layouts):
            slots={str(a.placeholder_format.idx):dict(role=role(a),bounds=describe(a)['bounds']) for a in l.placeholders if role(a)!='other'}
            choices.append(dict(master=m,layout=i,name=l.name,slots=slots))
    plan=dict(base=base,count=n,mode='edit' if cmd=='--edits' else 'build',pages=[])
    if cmd=='--migrate':plan.update(source=args[0],all_pages=True)
    for j in range(1,n+1):
        if cmd=='--edits':
            plan['pages'].append(dict(existing=j,ids={},reason='',claim='',evidence=''))
            continue
        slide=None if cmd=='--draft' else src.slides[j-1]
        objects=[] if slide is None else [a for a in slide.shapes if not(a.is_placeholder and a.has_text_frame and not a.text)]
        roles=[role(a) for a in objects]
        def rank(q):
            offered=[v['role'] for v in q['slots'].values()]
            shortage=sum(max(0,roles.count(k)-offered.count(k)) for k in ('title','body'))
            wanted=max(1,roles.count('body')) if slide is not None else 1
            ideal=(q['name']==slide.slide_layout.name) if slide is not None else (q['layout']==(0 if j==1 and n>1 else 1))
            same_index=slide is not None and slide.slide_layout.part.partname==p.slide_masters[q['master']].slide_layouts[q['layout']].part.partname
            return (shortage,'title' not in offered,'body' not in offered,not ideal,not same_index,abs(offered.count('body')-wanted))
        best=min(choices,key=rank);pg=dict(master=best['master'],layout=best['layout'],claim='',evidence='')
        if slide is None:
            pg.update(slots={k:'' for k,v in best['slots'].items() if v['role'] in ('title','body')},notes='')
        else:
            pg.update(source_page=j,transfer={})
            free=dict(best['slots'])
            for a in objects:
                k=role(a)
                matches=[idx for idx,v in free.items() if v['role']==k and k in ('title','body') and a.has_text_frame]
                if matches:
                    idx=matches[0];del free[idx];destination=dict(idx=int(idx))
                else:
                    scale=min(p.slide_width/src.slide_width,p.slide_height/src.slide_height)
                    ox=(p.slide_width-src.slide_width*scale)/2;oy=(p.slide_height-src.slide_height*scale)/2
                    coords=(a.left,a.top,a.width,a.height)
                    destination={} if None in coords else dict(box=[round((v*scale+d)/914400,5) for v,d in zip(coords,(ox,oy,0,0))])
                pg['transfer'][str(a.shape_id)]=destination
        plan['pages'].append(pg)
    Path('layout-options.json').write_text(json.dumps(dict(size=[p.slide_width/914400,p.slide_height/914400],themes=themes,layouts=choices),ensure_ascii=False),'utf8')
    if cmd!='--draft':
        Path('object-index.json').write_text(json.dumps(inspect(src)['slides'],ensure_ascii=False),'utf8')
    print(json.dumps(plan,ensure_ascii=False,indent=2))


if __name__=='__main__':
    if sys.argv[1].startswith('--'):suggest(sys.argv[1:]);sys.exit(0)
    if len(sys.argv)==2:print(json.dumps(inspect(Presentation(sys.argv[1])),ensure_ascii=False,indent=2))
    else:print(json.dumps(build(*sys.argv[1:]),ensure_ascii=False))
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

## narrate.py

~~~~~~python
"""Template-bound slide assembly from short evidence cards; no inferred scientific content."""
import sys,math,re,unicodedata,subprocess
from pathlib import Path
from pptx import Presentation
from pptx.util import Pt, Inches
from pptx.enum.text import PP_ALIGN,MSO_ANCHOR,MSO_AUTO_SIZE
from pptx.enum.dml import MSO_THEME_COLOR
from deck import insert,drop,binding,dump,extract_panel
from check import load,require
from talkcheck import anchor,audit

def kind(x):return x.placeholder_format.type.name
def rect(sh):return [v/914400 for v in (sh.left,sh.top,sh.width,sh.height)]
def cost(s):
    return sum(1.02 if unicodedata.east_asian_width(c) in 'WF' else .31 if c in ' il.,:;|' else .93 if c in 'WM@' else .64 if c.isupper() else .54 for c in s)
def write(shape,lines,points,minimum,bold=False,accent=False,align=None):
    require(all(isinstance(x,str) and x for x in lines),'empty text')
    frame=shape.text_frame;frame.clear();frame.word_wrap=True;frame.auto_size=MSO_AUTO_SIZE.NONE
    left=frame.margin_left+frame.margin_right;top=frame.margin_top+frame.margin_bottom
    w=(shape.width-left)/12700;h=(shape.height-top)/12700
    def height(pt):
        return sum(math.ceil(cost(line)*pt/max(1,w*.93))*pt*1.29 for line in lines)+(len(lines)-1)*pt*.46
    while points>minimum and height(points)>h:points-=1
    for i,line in enumerate(lines):
        par=frame.add_paragraph() if i else frame.paragraphs[0];par.text=line
        par.font.size=Pt(points);par.space_after=Pt(points*.42 if i+1<len(lines) else 0)
        if bold:par.font.bold=True
        if align is not None:par.alignment=align
        if accent:par.font.color.theme_color=MSO_THEME_COLOR.ACCENT_1
    return {'id':shape.shape_id,'pt':points,'estimated_overflow':height(points)>h,'box':rect(shape)}

def area(slide,info,frame):
    options=[]
    for sh in slide.placeholders:
        if kind(sh) not in ('BODY','OBJECT','SUBTITLE','CHART','TABLE','PICTURE'):continue
        try:coords=rect(sh)
        except TypeError:continue
        options.append((coords[2]*coords[3],sh.placeholder_format.idx,sh,coords))
    options.sort(key=lambda a:-a[0])
    if 'body_idx' in info:options=[v for v in options if v[1]==info['body_idx']]
    if not options:
        require('body_box' in info,'choose a layout with a body slot or specify a safe body_box in inches')
        return None,info['body_box']
    a,key,body,box=options[0]
    return body,info.get('body_box',box)

def box(shapes,coords):
    require(min(coords[2:])>0,'body slot too small')
    o=shapes.add_textbox(*[Inches(v) for v in coords])
    tf=o.text_frame
    tf.margin_left=tf.margin_right=tf.margin_top=tf.margin_bottom=0
    tf.vertical_anchor=MSO_ANCHOR.TOP
    return o
def set_box(sh,coords):sh.left,sh.top,sh.width,sh.height=[Inches(v) for v in coords]

def generate(plan,out):
    out=Path(out);out.mkdir(exist_ok=False,parents=True)
    pr=Presentation(plan['template']);frame=[v/914400 for v in (pr.slide_width,pr.slide_height)]
    require(plan['count']==len(plan['pages']) and plan['audience'],'specify audience and page count')
    require(abs(plan['duration']-sum(p['seconds'] for p in plan['pages']))<.001,'time allocation')
    for i in reversed(range(len(pr.slides))):drop(pr,i)
    meta=[];assets=[]
    for n,p in enumerate(plan['pages'],1):
        require(all(p.get(k) for k in ('claim','role','evidence','limits','seconds','notes','cite')),'missing evidence, boundary, timing or note')
        for a in p.get('anchors',[]):anchor(a)
        layout=pr.slide_masters[p.get('master',0)].slide_layouts[p['layout']]
        s=pr.slides.add_slide(layout)
        title=s.shapes.title
        if 'title_idx' in p:title=s.placeholders[p['title_idx']]
        if title is None:
            require('title_box' in p,'choose a title slot or specify title_box')
            title=box(s.shapes,p['title_box'])
        fit=[write(title,[p.get('title') or p['claim']],p.get('title_pt',32),plan.get('min_title',25),True)]
        body,coords=area(s,p,frame)
        x,y,w,h=coords
        require(x>=0 and y>=0 and x+w<=frame[0]+.01 and y+h<=frame[1]+.01,'content extends outside the slide')
        media=p.get('visual');lines=p.get('lines',[])
        require(lines or media,'add at least one evidence point or visual')
        cap=p.get('caption','')
        foot_h=p.get('credit_height',.38 if not cap else .7)
        active=h-foot_h-.12
        if media:
            require(cap and sum(k in media for k in ('table','chart','picture','panel'))==1,'one visual with a caption')
            frac=p.get('visual_fraction',.61) if lines else 1.0
            require(.28<=frac<=1,'invalid evidence proportion')
            dest=[x,y,w*frac,active]
            if p.get('visual_side')=='right':dest[0]=x+w-w*frac
            obj=dict(media,box=dest)
            if 'panel' in media:obj=extract_panel(plan,n,obj,out,0,assets)
            insert(s,obj)
            if lines:
                column=[x if p.get('visual_side')=='right' else x+w*frac+.25,y,w*(1-frac)-.25,active]
        else:column=[x,y,w,active]
        if lines:
            if body is not None and body.has_text_frame and kind(body) in ('SUBTITLE','OBJECT','BODY'):
                set_box(body,column);text=body
            else:text=box(s.shapes,column)
            text.text_frame.vertical_anchor=MSO_ANCHOR.MIDDLE if p['role'] in ('cover','title') else MSO_ANCHOR.TOP
            fit.append(write(text,lines,p.get('body_pt',22),plan.get('min_body',17)))
        credit=box(s.shapes,[x,y+h-foot_h,w,foot_h])
        fit.append(write(credit,([cap] if cap else [])+[p['cite']],p.get('credit_pt',13),plan.get('min_credit',11),align=PP_ALIGN.LEFT))
        s.notes_slide.notes_text_frame.text=p['notes']
        meta.append({'page':n,'layout':layout.name,'binding':binding(s),'fit':fit})
    dest=out/'deck.pptx';pr.save(dest);dump(out/'layout.json',meta);dump(out/'figures.json',assets)
    dump(out/'brief.json',plan)
    markers=audit(dest,plan,out/'review')
    issues=[p['page'] for p in meta if any(k['estimated_overflow'] for k in p['fit'])]
    print('PPTX saved, review estimated fit on',issues,'and evidence on',markers)
    if plan.get('render'):print('rendered review',audit(dest,plan,out/'review',render=True))
if __name__=='__main__':generate(load(sys.argv[1]),sys.argv[2])
~~~~~~

## pilot.json

~~~~~~json
{
  "template": "template.pptx",
  "audience": "lab meeting",
  "duration": 90,
  "count": 3,
  "render": false,
  "pages": [
    {
      "layout": 0,
      "role": "cover",
      "title": "Do the two instruments agree?",
      "claim": "The pilot concerns agreement on matched material.",
      "lines": [
        "One specimen, two readings"
      ],
      "evidence": "Pilot design, opening sentence",
      "cite": "Pilot note · Design",
      "limits": "Single specimen",
      "notes": "Ask what we would have to repeat before trusting an agreement estimate.",
      "seconds": 15,
      "anchors": [
        {
          "file": "pilot.md",
          "quote": "The pilot compares two instruments on matched samples."
        }
      ]
    },
    {
      "layout": 1,
      "role": "result",
      "claim": "Instrument B gave the larger reading",
      "lines": [
        "Same specimen",
        "One observation per instrument",
        "No replicate precision estimate"
      ],
      "visual": {
        "chart": {
          "categories": [
            "A",
            "B"
          ],
          "series": {
            "Signal": [
              8,
              13.2
            ]
          },
          "axis": "Signal (mV)"
        }
      },
      "caption": "Measured signal in the paired pilot. No error bars are estimable.",
      "cite": "Pilot note · Table 1",
      "limits": "No independent replication",
      "notes": "Read the common axis first. Instrument A gave 8.0 mV and B gave 13.2 mV for this specimen. We do not know how variable those readings would be.",
      "seconds": 45,
      "evidence": "Pilot note, Table 1",
      "anchors": [
        {
          "file": "pilot.md",
          "quote": "Instrument A recorded 8.0 mV and instrument B recorded 13.2 mV."
        },
        {
          "file": "pilot.md",
          "quote": "The same specimen was read once per instrument, with no independent replication."
        }
      ]
    },
    {
      "layout": 1,
      "role": "limit",
      "claim": "One pair cannot establish agreement",
      "lines": [
        "The observed difference belongs to this specimen.",
        "Repeated measurements would separate precision from specimen variation."
      ],
      "evidence": "Pilot note, conclusion",
      "cite": "Pilot note · Interpretation",
      "limits": "Replication is a proposal, not an observed result.",
      "notes": "Distinguish the reported observation from a future design. Ask which specimens would represent intended use.",
      "seconds": 30,
      "anchors": [
        {
          "file": "pilot.md",
          "quote": "A difference in this pair cannot establish performance on new specimens."
        }
      ]
    }
  ]
}
~~~~~~

## pilot.md

~~~~~~markdown
Pilot repeatability note (synthetic)
The pilot compares two instruments on matched samples.
The same specimen was read once per instrument, with no independent replication.
Table 1. Instrument A recorded 8.0 mV and instrument B recorded 13.2 mV.
A difference in this pair cannot establish performance on new specimens.
~~~~~~

## talkcheck.py

~~~~~~python
"""Independent file audit: source anchors, notes, slide text, evidence and render."""
from pathlib import Path
from functools import lru_cache
from copy import deepcopy
import hashlib,json,math,re,sys,unicodedata,shutil,subprocess,tempfile,zipfile
from xml.etree import ElementTree as ET
import collections.abc
from pptx import Presentation
from deck import binding,sha,chart_payload,dump
from check import load,require

def clean(x):
    x=unicodedata.normalize('NFKC',str(x)).replace('−','-').replace('\u00ad','')
    return re.sub(r'\s+',' ',x).strip()

def compact(x):return re.sub(r'\s+','',clean(x)).casefold()
def in_render(phrase,alternatives):
    def norm(s):return re.sub('[•●▪◦‣]','',compact(s))
    choices=[norm(t) for t in alternatives]
    return all(any(norm(line) in page for page in choices) for line in phrase.splitlines() if line.strip())
def numbers(s):
    return re.findall(r'(?<![\d.])[+\-]?(?:\d+(?:\.\d+)?|\.\d+)(?:[Ee][+\-]?\d+)?%?',clean(s))
def text_of(shapes,prefix=''):
    for sh in shapes:
        k=prefix+str(sh.shape_id)
        if sh.has_text_frame and sh.text.strip():yield k,sh.text
        if sh.has_table:
            for r,row in enumerate(sh.table.rows):
                for i,c in enumerate(row.cells):
                    if c.text:yield f'{k}[{r},{i}]',c.text
        if sh.has_chart:
            try:d=chart_payload(sh.chart)
            except Exception:yield k+'.chart',None;continue
            for label,values in d['series'].items():
                for i,v in enumerate(values):yield k+'.series',f"{d['categories'][i]} {label} {v}"
        if hasattr(sh,'shapes'):yield from text_of(sh.shapes,k+'.')

@lru_cache(maxsize=10)
def pages(file):
    p=Path(file)
    if p.suffix.lower()=='.pdf':
        if shutil.which('pdftotext'):
            b=subprocess.run(['pdftotext','-layout','-enc','UTF-8',str(p),'-'],check=True,timeout=90,capture_output=True).stdout
            a=b.decode('utf-8').split('\f')
            return a[:-1] if not a[-1].strip() else a
        from pypdf import PdfReader
        return [pg.extract_text() or '' for pg in PdfReader(p).pages]
    if p.suffix.lower()=='.pptx':return ['\n'.join(x or '' for k,x in text_of(s.shapes)) for s in Presentation(p).slides]
    return p.read_text('utf-8-sig').split('\f')

def anchor(a):
    path=Path(a['file']);page=a.get('page',1);q=a['quote']
    parts=pages(path)
    require(type(page) is int and 1<=page<=len(parts),'check anchor page')
    doc=parts[page-1];needle=clean(q);source=clean(doc)
    require(needle and source.count(needle)==1,('quote not unique or absent',str(path),page,needle[:50]))
    pos=source.index(needle)
    return dict(file=str(path),sha256=sha(path),page=page,quote=needle,locator=a.get('locator',''),offset_normalized=pos,
        context=source[max(0,pos-65):pos+len(needle)+65])

def convert(deck):
    exe=shutil.which('soffice') or shutil.which('libreoffice');require(exe,'no LibreOffice, export original PPTX from available Office renderer')
    with tempfile.TemporaryDirectory() as tmp:
        folder=Path(tmp)
        args=[exe,'-env:UserInstallation='+(folder/'profile').as_uri(),'--headless','--convert-to','pdf','--outdir',str(folder),str(deck.resolve())]
        subprocess.run(args,capture_output=True,check=True,timeout=110)
        pdf=folder/(deck.stem+'.pdf')
        require(pdf.is_file() and pdf.stat().st_size,'PDF not generated')
        shutil.copyfile(pdf,deck.with_suffix('.pdf'))
    return Path(exe).name

def audit(path,plan,folder,render=False,pdf=None):
    pages.cache_clear()
    folder=Path(folder);folder.mkdir(exist_ok=True,parents=True);path=Path(path)
    pr=Presentation(path)
    require(len(pr.slides)==plan['count']==len(plan['pages']),'expected slide count')
    with zipfile.ZipFile(path) as z:
        require(z.testzip() is None,'broken archive')
        for n in z.namelist():
            if n.endswith(('.xml','.rels')):ET.fromstring(z.read(n))
    renderer=convert(path) if render else 'provided' if pdf else None
    page_text=None;alt=None;pdf=Path(pdf) if pdf else path.with_suffix('.pdf') if render else None
    if pdf:
        page_text=pages(pdf)
        require(len(page_text)==len(pr.slides),'PDF length')
        if shutil.which('pdftotext'):
            b=subprocess.run(['pdftotext','-raw','-enc','UTF-8',str(pdf),'-'],capture_output=True,check=True,timeout=60)
            raw=b.stdout.decode('utf8').split('\f')
            if len(raw)>=len(page_text):alt=raw
    reference=Presentation(plan['template']) if plan.get('template') else None
    known=set()
    if reference:
        from pptx.opc.constants import RELATIONSHIP_TYPE as RT
        for master in reference.slide_masters:
            for layout in master.slide_layouts:
                known.add(tuple(hashlib.sha256(part.blob).hexdigest() for part in (layout.part,master.part,master.part.part_related_by(RT.THEME))))
    reports=[];seconds=0;flags=[]
    for i,(s,p) in enumerate(zip(pr.slides,plan['pages']),1):
        objects=list(text_of(s.shapes));notes=s.notes_slide.notes_text_frame.text if s.has_notes_slide and s.notes_slide.notes_text_frame is not None else ''
        sec=p['seconds'];require(type(sec) in (float,int) and sec>0,'positive speaking time')
        seconds+=sec;issues=[]
        if not notes.strip():issues.append('missing notes')
        if not p.get('limits'):issues.append('no scope/uncertainty recorded')
        if not p.get('claim') or not p.get('role'):issues.append('no claim or narrative role')
        if known and tuple(binding(s)) not in known:issues.append('layout/master/theme differs from template')
        checked=[]
        for a in p.get('anchors',[]):
            try:checked.append(anchor(a))
            except Exception as e:issues.append('check source: '+str(e)[:150])
        if not checked:issues.append('check source manually')
        citation=p.get('cite','')
        shown=clean(' '.join(t or '' for k,t in objects))
        if citation and compact(citation) not in compact(shown):issues.append('citation not found on slide')
        tokens={n for r in checked for n in numbers(r['quote'])}
        unexplained={};not_rendered=[]
        for key,txt in objects+[('notes',notes)]:
            if txt is None:issues.append('check chart manually: '+key);continue
            missing=[v for v in numbers(txt) if v not in tokens and v not in numbers(citation)]
            if missing:unexplained.setdefault(key,[]).extend(missing)
            if page_text and key!='notes' and '.series' not in key:
                if not in_render(txt,[page_text[i-1],(alt or page_text)[i-1]]):not_rendered.append({'id':key,'text':txt[:85]})
        for v in p.get('must_show',[]):
            if compact(v) not in compact(shown):issues.append('not visible: '+str(v))
            if page_text and not in_render(str(v),[page_text[i-1],(alt or page_text)[i-1]]):issues.append('not extracted in PDF: '+str(v))
        speech=re.sub(r'\[.*?\]','',notes.split('\n\n')[0])
        chars=len(re.findall(r'[\u3400-\u9fff]',speech))
        words=len(re.findall('[a-zA-Z0-9]+',speech))
        if chars/4+words/2.4>1.25*sec:issues.append('notes may exceed speaking time')
        frame=[pr.slide_width,pr.slide_height]
        off=[];boxes=[]
        for sh in s.shapes:
            x,y,w,h=sh.left,sh.top,sh.width,sh.height
            if None in (x,y,w,h):continue
            if min(x,y)<-2000 or x+w>frame[0]+2000 or y+h>frame[1]+2000:off.append(sh.shape_id)
            if sh.has_text_frame and not sh.text.strip():continue
            if w*h>0:boxes.append((sh.shape_id,x,y,x+w,y+h,w*h))
        overlaps=[]
        for j,(k,x,y,r,b,a) in enumerate(boxes):
            for key,l,t,u,v,area in boxes[:j]:
                frac=max(0,min(u,r)-max(l,x))*max(0,min(v,b)-max(t,y))/min(area,a)
                if frac>.08:overlaps.append([key,k,round(frac,3)])
        if pdf and shutil.which('pdftoppm'):
            prefix=folder/('page-%02d'%i)
            subprocess.run(['pdftoppm','-f',str(i),'-l',str(i),'-singlefile','-scale-to','1400','-png',str(pdf),str(prefix)],check=True,timeout=40,capture_output=True)
        if off:issues.append('off canvas')
        if any([issues,not_rendered,overlaps,unexplained]):flags.append(i)
        reports.append(dict(page=i,role=p.get('role'),claim=p.get('claim'),timing_s=sec,evidence=p.get('evidence'),anchors=checked,
            uncertainty=p.get('limits'),citation=citation,notes=notes,layout=s.slide_layout.name,binding=binding(s),
            source_page=p.get('source_page'),reason=p.get('reason'),text_objects=objects,
            review_numbers=unexplained,review_pdf_text=not_rendered,review_overlaps=overlaps,off_canvas=off,issues=issues))
    require(math.isclose(seconds,plan['duration'],abs_tol=1.e-5),'speaking budget mismatch')
    summary=dict(deck=path.name,sha256=sha(path),count=len(reports),duration=seconds,audience=plan.get('audience'),
        pdf_sha256=sha(pdf) if pdf else None,renderer=renderer,review_pages=flags,pages=reports)
    dump(folder/'audit.json',summary)
    lines=[]
    for r in reports:
        lines+=[f"## {r['page']} · {r['role']} ({r['timing_s']} s)",'',r['claim'] or '', '',r['notes'],'',
          'Evidence · '+(r['evidence'] or ''),'Scope · '+(r['uncertainty'] or ''),'']
    (folder/'speaker.md').write_text('\n'.join(lines),'utf8')
    return flags

if __name__=='__main__':
    if sys.argv[1]=='index':
        for i,page in enumerate(pages(Path(sys.argv[2])),1):
            print('[page %d]'%i,clean(page)[:int(sys.argv[3]) if len(sys.argv)>3 else 350])
    else:
        deck,plan,out=sys.argv[1:4];arg=sys.argv[4] if len(sys.argv)>4 else ''
        print('review pages',audit(deck,load(plan),out,render=arg=='render',pdf=arg if arg not in ('render','') else None))
~~~~~~
