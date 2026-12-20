# 按投稿规格导出图稿并实测文件

## 好任务

针对作者已有图稿、但编辑部要求另交指定尺寸、色彩和格式的场景。输入是一份技术单和返回 Figure 的本地脚本。交付真实图件和可以逐项复核的报告。工具不改研究内容，也不能重建低清位图缺失的采样信息。

## 好作品

spec.py 解释单位与要求，export_artwork.py 调整固定画布、绘制并保存，readback.py 独立读文件、渲染并报告证据。区分画布上的字号与线条、文件可读属性及图像原始分辨率。先按 EXAMPLE.md 跑示例，再替换两项输入。

## 好效果

本地 exercise.py 导出了 600 dpi CMYK LZW、361 dpi 灰度 Deflate、PDF 和 EPS。前者为 2126 × 1512 像素。两种矢量稿均已渲染并核对示例画面。另检出字节数超限、重新打标并改压缩及模式、文件损坏和低清矩阵。矩阵在 PDF 中约 4 dpi，源数据约 3.88 dpi。复杂混合透明度、任意变换下的精确线宽和印前打样仍需人工核对。

[下载独立包](export-research-artwork-v5.zip) · [返回 V5 目录](V5.md)

ZIP SHA-256  `a762028e9b5b6242075a286fee853252d371f44f1875982d8b61684f193b7f51`

下方逐文件列出使用说明、可复现示例与源码。

## SKILL.md

~~~~~~markdown
---
name: export-research-artwork
description: 运行既有 Matplotlib make_figure，按技术单生成 TIFF、PDF 或 EPS，回读实际文件与渲染，逐项记录 required、measured、pass、all_pass。
---

# 按投稿规格导出图稿并实测文件

## 第一次执行就生成文件

找到真实的作图脚本、要求 JSON 及其相对资源，读完工单和输出约定。仅运行经确认的本地作图来源。S 是含 SKILL.md 的目录。先在可写工作区运行下面的真实输入，把占位路径换成实际值。导出必须使用提供的 make_figure()，原始数据、曲线、图例、面板、标签和科学含义保持一致。

~~~sh
S=/skills/weekly-skill
python "$S/export_artwork.py" "$JOB" "$PLOT" /app/output
~~~

打开 /app/output 下 file_name 指定的图和 preflight.json，核对工具回读的格式、尺寸、色彩、字体、线宽、文件大小与渲染。脚本生成的 result.json 是通用记录，按本次 output_contract 逐键转换到最终结构并补齐 case_id。若要求 JSON 内嵌在案例，先原样提取到工作区，保持资源可定位。输入脚本有相对路径时在它预期的目录运行。

## 技术单不同或某项失败时

1. 读 spec.py 的映射和 preflight 的 unmapped。陌生字段按单位与定义明确映射。修改工作副本并复跑，保留原阈值，在最终报告中用工单原键与单位。没有明确的规格不要推测为必需。字体、字号、压缩类型、色彩配置、背景与透明度分别核对。
2. TIFF 在最终英寸及实际 dpi 下直接绘制。像素期望值为 round(mm × dpi / 25.4)。Pillow 解码整图并核对像素数、X/YResolution、单位、模式、BitsPerSample、Compression、文件字节和边缘。CMYK 有指定 ICC 时提供 profile 路径。无 ICC 的数值转换不能当作印刷打样。超限时只选允许的无损压缩或简化重复的非数据元素。
3. PDF、EPS 必须保留矢量文本与路径时使用原生保存。检查 PDF 的 MediaBox、字体对象/字体流、绘制指令、图片及透明图形状态。用 pdftoppm 或可用的渲染器打开。EPS 核对文件头、BoundingBox 与 HiResBoundingBox、FontType、线条与渲染。EPS 不支持原生透明叠加，单色背景可合成颜色，重叠半透明对象须对照原图，必要时只合成允许栅格化的局部。不可把整张稿截成一张图片。
4. 字符警告先查系统字体覆盖，再修复缺失字符。边缘不足时向内收子图、调整图例锚点或换行。保留规定画布，避免 tight 裁掉尺寸。按最终尺度看四周、上下标、希腊字母、负号、图例和遮挡。边缘检查不等同于完整的视觉检查。修订后重新生成文件和实测记录。
5. 用 python "$S/readback.py" "$JOB" "文件路径" 独立复查。实测以最后交付的字节为准，文件哈希应相同。位图字号和线宽只能在原绘制对象中审计。矢量整页无全局 dpi，嵌入图像分别算其显示尺寸与原始像素。不得把单纯插值上采样当成有效细节。遇到旋转、嵌套变换或分色空间需按实际变换复算，缺少工具时说明未验证项。
6. 每条检查都用 required、measured、pass，all_pass 取逻辑与。严格布尔值。通用格式为 checks 映射，若指定扁平格式或列表则转换结构并重新检查。最终文件若有改动，报告随之重做。不得用要求值填充未知测量。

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

Python 3.10+，matplotlib 3.8+、numpy、Pillow、pypdf。PDF 渲染用 Poppler 的 pdftoppm，pdfimages 辅助查嵌图，也可使用 PyMuPDF。EPS 预览与矢量颜色转换需 Ghostscript 的 gs 或 gswin64c，路径可用 GS_EXECUTABLE 指定。仅运行可信的 make_figure 脚本。

~~~sh
python export_artwork.py job.json sample_plot.py demo
python readback.py job.json demo/paper.tif
python exercise.py test-output
~~~

job.json 的示例是 90 × 64 mm、600 dpi、CMYK、LZW、6 MiB 上限，输出 2126 × 1512 像素。文件和 preflight.json、result.json 同目录。readback.py 独立检查文件本身，无法从成品读回的源对象会留空。exercise.py 另建 PDF、EPS、灰度 TIFF、超限文件和篡改副本。

表单使用 file_name、format、width_mm、height_mm、dpi、color_mode、compression、min_font_size_pt、min_line_width_pt、max_file_size_bytes 等。可选 embed_fonts、font_type、no_type3_fonts、require_vector、allow_transparency、min_image_dpi、icc_profile_path。max_file_size_mb 按 1024² 换算，若工单按十进制请换算为字节。可用 size_mm 数组或指定 cm、in、pt。一个任务对应一张图，默认限制 8500 万像素。测量值在 preflight.json 的 measured，逐项证据在 checks，源画布观察在 render_audit。若任务只允许指定字段，工作报告留在工作区，再导出指定结构。
~~~~~~

## SUBMISSION.md

~~~~~~markdown
# 按投稿规格导出图稿并实测文件

## 好任务

针对作者已有图稿、但编辑部要求另交指定尺寸、色彩和格式的场景。输入是一份技术单和返回 Figure 的本地脚本。交付真实图件和可以逐项复核的报告。工具不改研究内容，也不能重建低清位图缺失的采样信息。

## 好作品

spec.py 解释单位与要求，export_artwork.py 调整固定画布、绘制并保存，readback.py 独立读文件、渲染并报告证据。区分画布上的字号与线条、文件可读属性及图像原始分辨率。先按 EXAMPLE.md 跑示例，再替换两项输入。

## 好效果

本地 exercise.py 导出了 600 dpi CMYK LZW、361 dpi 灰度 Deflate、PDF 和 EPS。前者为 2126 × 1512 像素。两种矢量稿均已渲染并核对示例画面。另检出字节数超限、重新打标并改压缩及模式、文件损坏和低清矩阵。矩阵在 PDF 中约 4 dpi，源数据约 3.88 dpi。复杂混合透明度、任意变换下的精确线宽和印前打样仍需人工核对。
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

## exercise.py

~~~~~~python
"""Off-line examples and deliberate corruption tests. Output only to the given work folder."""
import json,sys
from pathlib import Path
from export_artwork import main
from spec import Ticket
from readback import preflight
from PIL import Image
def run(dest):
    folder=Path(__file__).parent
    source=folder/'sample_plot.py'
    dest.mkdir(exist_ok=True,parents=True)
    t=json.loads((folder/'job.json').read_text())
    v=dict(width_mm=96,height_mm=71,embed_fonts=True,require_vector=True,forbid_type3_fonts=True,
        min_font_size_pt=8,min_line_width_pt=.55,allow_transparency=False,color_mode='RGB')
    jobs=[t,dict(file_name='vector.pdf',**v),dict(file_name='vector.eps',**v),
          dict(file_name='mono.tiff',size_mm=[86,68],color_mode='grayscale',compression='deflate',dpi=361),
          dict(file_name='over.tif',width_mm=110,height_mm=80,color_mode='RGB',dpi=150,max_file_size_bytes=80)]
    passed=[]
    for i,job in enumerate(jobs):
        job['case_id']='test-'+str(i+1)
        cfg=dest/('job'+str(i)+'.json')
        cfg.write_text(json.dumps(job))
        out=dest/('run'+str(i))
        report=main(cfg,source,out)
        if report['all_pass']!=(i!=4):
            print('READBACK',str(report['measured'])[:750])
            print('ISSUES',{k:v for k,v in report['checks'].items() if not v['pass']})
        passed.append(report['all_pass'])
    assert passed==[True,True,True,True,False],passed
    f=dest/'run0'/t['file_name']
    bad=dest/t['file_name']
    with Image.open(f) as im:im.convert('RGB').save(bad,dpi=(72,72),compression='raw')
    checks=preflight(bad,Ticket(t))['checks']
    assert all(not checks[k]['pass'] for k in ('dpi','compression','color_mode','width_mm','height_mm'))
    assert checks['width_px']['pass']
    bad.write_bytes(b'broken')
    assert preflight(bad,Ticket(t))['checks']['readable']['pass']==False
    small=dest/'matrix.py'
    small.write_text("import matplotlib.pyplot as plt\nimport numpy as np\ndef make_figure():\n    fig, ax = plt.subplots()\n    ax.imshow(np.arange(100).reshape(10,10),interpolation='nearest')\n    ax.set_title('Grid')\n    return fig\n")
    job={'file_name':'grid.pdf','min_image_dpi':300,'width_mm':90,'height_mm':85,'font_type':42}
    cfg=dest/'low.json';cfg.write_text(json.dumps(job))
    report=main(cfg,small,dest/'matrix')
    metric=report['checks']['min_image_dpi']
    assert not metric['pass'] and metric['measured']['source'][0]<10
    print('source/embedded resolution',metric['measured'])
    assert report['checks']['font_type']['pass']
    print('PASS: four nominal exports and rejection of size overflow, retagged, unreadable and under-resolved files')
if __name__=='__main__':run(Path(sys.argv[1]))
~~~~~~

## export_artwork.py

~~~~~~python
"""Usage: python export_artwork.py requirements.json existing_plot.py output_dir"""
import sys, os, json, re, warnings, tempfile, subprocess, shutil, hashlib, runpy
from pathlib import Path
import matplotlib as mpl
mpl.use('Agg')
import matplotlib.pyplot as plt
from matplotlib.figure import Figure
from matplotlib.text import Text
from matplotlib.lines import Line2D
from matplotlib.patches import Patch
from matplotlib.collections import Collection
from matplotlib.backends.backend_agg import FigureCanvasAgg
from matplotlib import colors, font_manager as fm
import numpy as np
from PIL import Image,ImageCms
from spec import Ticket,canon
from readback import preflight, ghostscript

def make(script):
    sys.path.insert(0,str(script.parent))
    try:
        ns=runpy.run_path(str(script),run_name='artwork_source')
        fig=ns['make_figure']()
    finally:sys.path.pop(0)
    if not isinstance(fig,Figure):raise TypeError('make_figure() must return a matplotlib Figure')
    return fig

def opaque(c,bg,alpha):
    rgba=np.array(colors.to_rgba(c),dtype=float)
    a=rgba[3] if alpha is None or rgba[3]==0 else float(alpha)
    if a<=0:return (0,0,0,0)
    return tuple(rgba[:3]*a+bg*(1-a))+(1.,)

def style(fig,t):
    bg=np.array(colors.to_rgb(t.bg));changed=0
    fonts={f.name:f.fname for f in fm.fontManager.ttflist}
    names=([t.family] if isinstance(t.family,str) else list(t.family or []))
    choices=names+['DejaVu Sans','Noto Sans CJK SC','Noto Sans CJK JP','Microsoft YaHei','SimHei','SimSun','Arial Unicode MS','WenQuanYi Zen Hei']
    usable=[c for c in choices if c in fonts]
    # Materialise ticks first. Preserve existing font choices if they cover the string.
    for ax in fig.axes:
        ax.get_xticklabels();ax.get_yticklabels()
        if t.line:ax.tick_params(axis='both',which='both',width=max(t.line,mpl.rcParams['xtick.major.width']))
    for a in fig.findobj():
        if not a.get_visible():continue
        if isinstance(a,Text):
            if t.font and a.get_fontsize()<t.font:a.set_fontsize(t.font);changed+=1
            if names or any(ord(c)>255 for c in a.get_text()):
                if usable:
                    base=[] if names else a.get_fontfamily()
                    a.set_fontfamily(list(dict.fromkeys(base+usable)))
        if t.line:
            if isinstance(a,(Line2D,Patch)):
                if 0<a.get_linewidth()<t.line:a.set_linewidth(t.line);changed+=1
                if isinstance(a,Line2D) and 0<a.get_markeredgewidth()<t.line:a.set_markeredgewidth(t.line)
            if isinstance(a,Collection):
                lw=np.asarray(a.get_linewidths())
                if lw.size and np.any((lw>0)&(lw<t.line)):a.set_linewidths(np.where(lw>0,np.maximum(lw,t.line),lw));changed+=1
        # EPS has no live alpha. Flatten partial opacity in vector paint against the requested ground.
        if t.fmt=='EPS' or (t.fmt=='PDF' and t.alpha is False):
            alpha=a.get_alpha()
            if isinstance(a,Collection):
                a.update_scalarmappable()
                for part in ['face','edge']:
                    v=getattr(a,'get_'+part+'colors')()
                    if len(v) and np.any((v[:,3]>0)&(v[:,3]<1)):
                        m=v.copy();ix=(m[:,3]>0)&(m[:,3]<1)
                        m[ix,:3]=m[ix,:3]*m[ix,3:]+bg*(1-m[ix,3:]);m[ix,3]=1
                        a.set_alpha(None);getattr(a,'set_'+part+'colors')(m)
            elif isinstance(a,(Text,Line2D,Patch)):
                parts=['facecolor','edgecolor'] if isinstance(a,Patch) else ['color']
                if isinstance(a,Line2D):parts+=['markerfacecolor','markeredgecolor']
                updates={}
                for prop in parts:
                    c=getattr(a,'get_'+prop)()
                    if isinstance(c,str) and c.lower() in ('none','auto'):continue
                    try:
                        if 0<colors.to_rgba(c)[3]<1 or (alpha is not None and 0<alpha<1):
                            updates[prop]=opaque(c,bg,alpha)
                    except (ValueError,TypeError):pass
                if updates:
                    a.set_alpha(None)
                    for k,v in updates.items():getattr(a,'set_'+k)(v)
    return changed

def margins(fig,canvas):
    canvas.draw()
    b=fig.get_tightbbox(canvas.get_renderer())
    w,h=fig.get_size_inches()
    return (b.x0*72,b.y0*72,(w-b.x1)*72,(h-b.y1)*72)

def fit(fig,t):
    # Fixed media, no bbox_inches='tight' (which silently changes the trim size).
    if t.fmt=='TIFF':
        fig.set_size_inches(*[(p+.00001)/t.dpi for p in t.pixels],forward=False)
        fig.set_dpi(t.dpi)
    else:
        fig.set_size_inches(t.w/25.4,t.h/25.4,forward=False);fig.set_dpi(min(t.dpi,180))
    cv=FigureCanvasAgg(fig)
    changes=style(fig,t)
    gap=2.5
    now=margins(fig,cv)
    if fig.get_layout_engine() is not None:fig.set_layout_engine('none')
    for _ in range(7):
        if min(now)>=gap-.05:break
        w,h=fig.get_size_inches()*72
        l,b,r,top=[max(0,gap-v) for v in now]
        sx=1-(l+r)/w;sy=1-(b+top)/h
        if min(sx,sy)<.25:break
        for ax in fig.axes:
            x,y,dx,dy=ax.get_position(original=True).bounds
            ax.set_position([l/w+x*sx,b/h+y*sy,dx*sx,dy*sy])
        for text in fig.texts:
            if text.get_transform()==fig.transFigure:
                x,y=text.get_position();text.set_position((l/w+x*sx,b/h+y*sy))
        after=margins(fig,cv)
        if min(after)<=min(now)+.001:now=after;break
        now=after
    strokes=[float(a.get_linewidth()) for a in fig.findobj() if isinstance(a,(Line2D,Patch)) and a.get_visible() and a.get_linewidth()>0]
    strokes.extend(float(lw) for a in fig.findobj(Collection) if a.get_visible() for lw in a.get_linewidths() if lw>0)
    native=[]
    for ax in fig.axes:
        for im in ax.images:
            bb=im.get_window_extent(cv.get_renderer())
            h,w=im.get_array().shape[:2]
            if bb.width>0 and bb.height>0:
                native.append(round(float(min(w*fig.dpi/bb.width,h*fig.dpi/bb.height)),3))
    return {'changes':changes,'figure_margins_pt':[round(float(x),3) for x in now],
        'native_image_dpi':native,
        'stroke_pt':min(strokes,default=None),
        'families':sorted({a.get_fontproperties().get_name() for a in fig.findobj(Text) if a.get_visible() and a.get_text()}),
        'text_pt':min([float(a.get_fontsize()) for a in fig.findobj(Text) if a.get_visible() and a.get_text()] or [0]),
        'source_images':[list(im.get_array().shape[:2]) for ax in fig.axes for im in ax.images],
        'source_text_count':sum(1 for a in fig.findobj(Text) if a.get_visible() and a.get_text())}

def export(fig,t,path,ticket_dir):
    transparent=bool(t.alpha)
    bg='none' if transparent else t.bg
    if t.fmt=='TIFF':
        if transparent:fig.patch.set_alpha(0)
        else:fig.patch.set_facecolor(bg);fig.patch.set_alpha(1)
        fig.canvas.draw()
        im=Image.fromarray(np.asarray(fig.canvas.buffer_rgba()).copy())
        if im.size!=t.pixels:raise ValueError('native render pixel dimensions differ from target')
        if not transparent:
            canvas=Image.new('RGBA',im.size,colors.to_hex(bg))
            im=Image.alpha_composite(canvas,im).convert('RGB')
        opts={}
        if t.icc:
            profile=ImageCms.getOpenProfile(str(ticket_dir/t.icc))
            im=ImageCms.profileToProfile(im,ImageCms.createProfile('sRGB'),profile,outputMode=t.mode)
            opts['icc_profile']=profile.tobytes()
        elif canon(t.col)=='srgb':
            opts['icc_profile']=ImageCms.ImageCmsProfile(ImageCms.createProfile('sRGB')).tobytes()
        if im.mode!=t.mode:im=im.convert(t.mode)
        im.save(path,format='TIFF',dpi=(t.dpi,t.dpi),compression=t.comp,**opts)
    else:
        with mpl.rc_context({'pdf.fonttype':42,'ps.fonttype':42,'pdf.use14corefonts':False,'ps.useafm':False,
                              'pdf.compression':9,'savefig.bbox':None,'savefig.pad_inches':0}):
            for ax in fig.axes:
                for img in ax.images:
                    if img.get_interpolation() in ('none','nearest'):img.set_interpolation('none')
            fig.savefig(path,format=t.fmt.lower(),dpi=t.dpi,transparent=transparent,facecolor=bg,bbox_inches=None)
        if t.mode in ('CMYK','L'):
            gs=ghostscript()
            if not gs:raise RuntimeError('Ghostscript required to convert vector color')
            target='CMYK' if t.mode=='CMYK' else 'Gray'
            with tempfile.TemporaryDirectory() as d:
                dest=Path(d)/path.name
                args=[gs,'-q','-dSAFER','-dBATCH','-dNOPAUSE','-dEPSCrop','-dEmbedAllFonts=true','-dSubsetFonts=true',
                    '-sDEVICE='+('pdfwrite' if t.fmt=='PDF' else 'eps2write'),'-sColorConversionStrategy='+target,
                    '-dProcessColorModel=/Device'+target,'-sOutputFile='+str(dest),str(path)]
                subprocess.run(args,check=True,timeout=60,capture_output=True)
                shutil.copyfile(dest,path)

def save(p,j):
    p.write_text(json.dumps(j,indent=2,ensure_ascii=False,allow_nan=False)+'\n',encoding='utf8')

def main(config,script,out):
    config,script,out=[Path(p).resolve() for p in (config,script,out)]
    raw=json.loads(config.read_text('utf-8-sig'))
    t=Ticket(raw);out.mkdir(parents=True,exist_ok=True)
    dest=out/t.name
    if dest.resolve() in (config,script) or dest.is_symlink():raise ValueError('unsafe target')
    fig=None
    with warnings.catch_warnings(record=True) as notices:
        warnings.simplefilter('always')
        try:
            fig=make(script);t.finish(fig)
            proof=fit(fig,t)
            with tempfile.TemporaryDirectory(dir=out) as d:
                stage=Path(d)/t.name
                export(fig,t,stage,config.parent)
                stage.replace(dest)
        finally:
            if fig is not None:plt.close(fig)
    proof['glyph_warnings']=sorted(set(str(e.message) for e in notices if 'glyph' in str(e.message).lower() and 'missing' in str(e.message).lower()))
    proof['source_sha256']=hashlib.sha256(script.read_bytes()).hexdigest()
    report=preflight(dest,t,proof)
    save(out/'preflight.json',report)
    result={'case_id':raw.get('case_id'),'file_name':t.name,'artwork':t.name,'preflight':'preflight.json',
        'all_pass':report['all_pass'],'status':'ok' if report['all_pass'] else 'needs_review',
        'failed_checks':[n for n,c in report['checks'].items() if c['pass'] is not True],
        'unmapped':report['unmapped'],'sha256':report['sha256']}
    save(out/'result.json',result)
    print(json.dumps(result,ensure_ascii=False))
    return report
if __name__=='__main__':
    if len(sys.argv)!=4:sys.exit(__doc__)
    main(*sys.argv[1:])
~~~~~~

## job.json

~~~~~~json
{"case_id":"demo","file_name":"paper.tif","format":"TIFF","width_mm":90,"height_mm":64,"dpi":600,"compression":"LZW","color_mode":"CMYK","min_font_size_pt":8,"min_line_width_pt":0.55,"max_file_size_mb":6,"allow_transparency":false}
~~~~~~

## readback.py

~~~~~~python
"""File-only checks and separately labelled renderer observations."""
import hashlib, json, math, os, re, shutil, subprocess, tempfile
from pathlib import Path
from PIL import Image, ImageChops, ImageOps
from spec import Ticket, compress, yes, num, canon, color

def ghostscript():
    return os.environ.get('GS_EXECUTABLE') or next((shutil.which(p) for p in ('gs','gswin64c','gswin32c') if shutil.which(p)),None)

def border(im):
    if 'A' in im.getbands():
        im=Image.alpha_composite(Image.new('RGBA',im.size,'white'),im.convert('RGBA'))
    rgb=im.convert('RGB')
    pixels=[rgb.getpixel((x,y)) for x in (0,im.width-1) for y in (0,im.height-1)]
    bg=max(pixels,key=pixels.count)
    diff=ImageChops.difference(rgb,Image.new('RGB',im.size,bg))
    bb=diff.point(lambda x:255 if x>8 else 0).getbbox()
    if not bb:return {'rendered_px':list(im.size),'blank':True,'ink_margin_px':None}
    return {'rendered_px':list(im.size),'blank':False,'ink_margin_px':[bb[0],bb[1],im.width-bb[2],im.height-bb[3]]}

def raster(path):
    with Image.open(path) as im:
        im.load()
        tags=im.tag_v2
        def dpi(code):
            v=tags.get(code);unit=tags.get(296,2)
            return None if v is None or float(v)<=0 or unit not in (2,3) else float(v)*(2.54 if unit==3 else 1)
        dx,dy=dpi(282),dpi(283)
        bits=tags.get(258,(1,));bits=(bits,) if isinstance(bits,int) else bits
        return dict(format=im.format,width_px=im.width,height_px=im.height,dpi=dx,dpi_y=dy,
            width_mm=im.width/dx*25.4 if dx else None,height_mm=im.height/dy*25.4 if dy else None,
            color_mode=im.mode,compression=compress(tags.get(259)),compression_tag=tags.get(259),
            transparency='A' in im.getbands(),bits_per_channel=list(bits),icc_profile=bool(im.info.get('icc_profile')),
            pages=im.n_frames,renderer='Pillow',**border(im))

def render(path,fmt):
    with tempfile.TemporaryDirectory() as d:
        img=Path(d)/'p.png'
        options=[]
        if fmt=='PDF' and shutil.which('pdftoppm'):
            options.append(['pdftoppm','-scale-to','1400','-f','1','-singlefile','-png',str(path),str(img.with_suffix(''))])
        gs=ghostscript()
        if gs:options.append([gs,'-q','-dBATCH','-dNOPAUSE','-dSAFER','-dEPSCrop','-dFirstPage=1','-dLastPage=1','-sDEVICE=png16m','-r144','-dTextAlphaBits=4','-sOutputFile='+str(img),str(path)])
        for args in options:
            try:
                subprocess.run(args,capture_output=True,timeout=45,check=True)
                with Image.open(img) as im:return dict(renderer=Path(args[0]).name,**border(im))
            except Exception:continue
    if fmt=='PDF':
        try:
            import fitz
            with fitz.open(str(path)) as pdf:
                b=pdf[0].get_pixmap()
                return dict(renderer='PyMuPDF',**border(Image.frombytes('RGB',(b.width,b.height),b.samples)))
        except Exception:pass
    return {'renderer':None}

def pdfinfo(path):
    try:from pypdf import PdfReader
    except ImportError:
        try:from PyPDF2 import PdfReader
        except ImportError:return pdf_alt(path)
    pdf=PdfReader(str(path));p=pdf.pages[0]
    w,h=[float(x) for x in (p.mediabox.width,p.mediabox.height)]
    fonts=[];alpha=[];images=[];colors=set();widths=[];sizes=[];strokes=0;seen=set()
    def inspect(obj,res):
        nonlocal strokes
        res=res.get_object()
        for ff in res.get('/Font',{}).get_object().values() if '/Font' in res else []:
            f=ff.get_object();f=f.get('/DescendantFonts',[f])[0].get_object()
            de=f.get('/FontDescriptor')
            embedded=bool(de and any(k in de.get_object() for k in ('/FontFile','/FontFile2','/FontFile3')))
            fonts.append([str(f.get('/BaseFont','')),str(f.get('/Subtype','')),embedded])
        if '/ExtGState' in res:
            for vv in res['/ExtGState'].values():
                g=vv.get_object()
                for k in ('/CA','/ca'):
                    if k in g:alpha.append(float(g[k]))
                if str(g.get('/SMask','/None'))!='/None':alpha.append(.5)
        if '/XObject' in res:
            for x,v in res['/XObject'].items():
                key=str(v)
                if key in seen:continue
                seen.add(key)
                im=v.get_object()
                if im.get('/Subtype')=='/Image':
                    images.append([int(im['/Width']),int(im['/Height']),str(im.get('/ColorSpace',''))[:30]])
                    if '/SMask' in im:alpha.append(.5)
                    mode=str(im.get('/ColorSpace',''))
                    if 'DeviceRGB' in mode:colors.add('RGB')
                    if 'DeviceCMYK' in mode:colors.add('CMYK')
                elif im.get('/Subtype')=='/Form':
                    inspect(im,im.get('/Resources',res))
        stream=obj.get_contents() if hasattr(obj,'get_contents') else obj
        if not hasattr(stream,'operations'):
            from importlib import import_module
            cls=import_module(PdfReader.__module__.split('.')[0]+'.generic').ContentStream
            stream=cls(stream,pdf)
        width=1;stack=[]
        for args,op in stream.operations:
            if op==b'q':stack.append(width)
            elif op==b'Q' and stack:width=stack.pop()
            elif op==b'w':width=float(args[0])
            elif op in (b'S',b's',b'B',b'b',b'B*',b'b*'):
                strokes+=1
                if width>0:widths.append(width)
            elif op in (b'f',b'f*',b'F'):strokes+=1
            elif op==b'Tf':sizes.append(float(args[-1]))
            elif op in (b'RG',b'rg'):colors.add('RGB')
            elif op in (b'K',b'k'):colors.add('CMYK')
    inspect(p,p['/Resources'])
    mode=next(iter(colors)) if len(colors)==1 else 'mixed' if colors else 'L'
    return dict(format='PDF',width_mm=w*25.4/72,height_mm=h*25.4/72,pages=len(pdf.pages),fonts=fonts,
        fonts_embedded=bool(fonts) and all(f[2] for f in fonts),no_type3=all(f[1]!='/Type3' for f in fonts),
        transparency=any(0<x<1 for x in alpha),min_line_width_pt=min(widths,default=None),
        min_font_size_pt=min(sizes,default=None),vector=strokes>1 or bool(sizes),paint_ops=strokes,
        raster_images=images,color_mode=mode)

def pdf_alt(path):
    import fitz
    with fitz.open(str(path)) as pdf:
        page=pdf[0];draw=page.get_drawings();bb=page.mediabox
        fonts=[[v[3],v[2],bool(pdf.extract_font(v[0])[-1])] for v in page.get_fonts()]
        spans=[s for b in page.get_text('dict')['blocks'] for l in b.get('lines',[]) for s in l['spans']]
        widths=[a['width'] for a in draw if a.get('width')]
        return dict(format='PDF',pages=len(pdf),width_mm=bb.width*25.4/72,height_mm=bb.height*25.4/72,
          fonts=fonts,fonts_embedded=bool(fonts) and all(f[2] for f in fonts),no_type3=all('Type3' not in f[1] for f in fonts),
          min_line_width_pt=min(widths,default=None),min_font_size_pt=min((s['size'] for s in spans),default=None),
          vector=len(draw)>1 or bool(spans),raster_images=[list(x[2:4]) for x in page.get_images()])

def epsinfo(path):
    s=path.read_bytes().decode('latin1')
    assert s.startswith('%!PS-Adobe') and 'EPSF' in s[:100]
    pairs=re.findall(r'^%%(?:HiRes)?BoundingBox:\s*([-0-9.]+)\s+([-0-9.]+)\s+([-0-9.]+)\s+([-0-9.]+)',s,re.M)
    box=re.findall(r'^%%HiResBoundingBox:\s*([-0-9.]+)\s+([-0-9.]+)\s+([-0-9.]+)\s+([-0-9.]+)',s,re.M)
    a,b,c,d=map(float,(box or pairs)[-1])
    types=re.findall(r'/FontType\s+(\d+)\s+def',s)
    fonts=re.findall(r'/FontName\s+/([^\s]+)',s)
    widths=[float(x) for x in re.findall(r'([\d.]+)\s+setlinewidth\b',s) if float(x)>0]
    sizes=[float(x) for x in re.findall(r'([\d.]+)\s+(?:scalefont|selectfont)\b',s)]
    return dict(format='EPS',pages=1,width_mm=(c-a)*25.4/72,height_mm=(d-b)*25.4/72,bbox=[a,b,c,d],
       fonts=fonts,fonts_embedded=bool(types and ('/sfnts' in s or '/CharStrings' in s)),no_type3='3' not in types,
       min_line_width_pt=min(widths,default=None),min_font_size_pt=min(sizes,default=None),
       transparency=False,color_mode='CMYK' if 'setcmykcolor' in s else 'RGB' if 'setrgbcolor' in s else 'L',
       vector=bool(re.search(r'(?m)^\s*stroke|glyphshow|lineto|curveto',s)),font_types=types)

def effective_dpi(path):
    """Compute effective resolution from the stored sample count and on-page placement."""
    if shutil.which('pdfimages'):
        r=subprocess.run(['pdfimages','-list',str(path)],capture_output=True,timeout=20)
        if r.returncode==0:
            rows=[s.split() for s in r.stdout.decode('utf-8','replace').splitlines()[2:] if s.strip()]
            if all(len(r)>=16 for r in rows):
                return [min(float(r[-4]),float(r[-3])) for r in rows if r[2]=='image']
    try:
        import fitz
        with fitz.open(str(path)) as doc:
            return [min(72*i['width']/math.hypot(*i['transform'][:2]),72*i['height']/math.hypot(*i['transform'][2:4])) for i in doc[0].get_image_info()]
    except Exception:return None

def preflight(path,t,proof=None):
    path=Path(path);data=path.read_bytes();proof=proof or {}
    props={'file_size_bytes':len(data)};checks={}
    def add(k,required,value,ok,source='file'):
        checks[k]={'required':required,'measured':value,'pass':bool(ok),'source':source}
    fmt='PDF' if data.startswith(b'%PDF-') else 'EPS' if data.startswith(b'%!PS') else 'TIFF' if data[:4] in (b'II*\0',b'MM\0*') else None
    try:
        if fmt=='TIFF':props.update(raster(path))
        if fmt in ('PDF','EPS'):
            props.update(render(path,fmt));props.update(pdfinfo(path) if fmt=='PDF' else epsinfo(path))
    except Exception as e:props['read_error']=type(e).__name__+': '+str(e)[:170]
    add('format',t.fmt,fmt,t.fmt==fmt)
    add('file_name',t.name,path.name,t.name==path.name)
    add('readable',True,bool(props.get('renderer')),props.get('renderer') and props.get('pages')==1 and not props.get('blank') and 'read_error' not in props)
    for k,target in [('width_mm',t.w),('height_mm',t.h)]:
        v=props.get(k)
        if target is not None:add(k,target,v,v is not None and abs(target-v)<=max(t.tol,.5001*25.4/t.dpi if fmt=='TIFF' else 1e-6))
    if t.fmt=='TIFF':
        for k,parent in [('width_px',t.w),('height_px',t.h)]:
            if parent:
                req=round(t.dpi*parent/25.4);add(k,req,props.get(k),req==props.get(k))
        add('dpi',t.dpi,props.get('dpi'),all(abs((props.get(k) or 0)-t.dpi)<.1 for k in ('dpi','dpi_y')))
        if t.compression is not None:add('compression',t.compression,props.get('compression'),props.get('compression')==t.comp)
        if t.bpc is not None:add('bits_per_channel',t.bpc,props.get('bits_per_channel'),set(props.get('bits_per_channel',[]))=={int(num(t.bpc))})
        if t.icc:add('icc_profile',True,props.get('icc_profile'),props.get('icc_profile') is True)
    if t.col is not None:add('color_mode',t.col,props.get('color_mode'),props.get('color_mode')==t.mode)
    if t.font_type is not None:
        ft=canon(t.font_type);fs=props.get('font_types') or [f[1] for f in props.get('fonts',[]) if isinstance(f,list)]
        ok=bool(fs) and ft in ('42','type42','truetype','ttf','cidfonttype2') and all(tag in ('42','/CIDFontType2','/TrueType','TrueType','CIDFontType2') for tag in fs)
        add('font_type',t.font_type,fs,ok)
    if t.min_image_dpi is not None:
        target=num(t.min_image_dpi);native=proof.get('native_image_dpi')
        try:actual=effective_dpi(path) if fmt=='PDF' else [props['dpi']] if fmt=='TIFF' else None
        except Exception:actual=None
        add('min_image_dpi',target,{'embedded_or_output':actual,'source':native},
            actual is not None and native is not None and all(x+.5>=target for x in actual+native),
            'stored pixels and source pixels per displayed inch; empty arrays indicate no such images')
    if t.maxbytes is not None:add('max_file_size_bytes',t.maxbytes,len(data),len(data)<=t.maxbytes)
    if t.alpha is not None:add('transparency',t.alpha,props.get('transparency'),props.get('transparency')==t.alpha)
    for k,raw in [('fonts_embedded',t.embedded),('no_type3',t.no_type3),('vector',t.vector)]:
        if raw is not None and yes(raw):add(k,True,props.get(k),props.get(k) is True)
    for k,required in [('min_font_size_pt',t.font),('min_line_width_pt',t.line)]:
        if not required:continue
        val=props.get(k);source='file (unscaled vector operands)'
        if fmt=='TIFF':
            val=proof.get('text_pt' if 'font' in k else 'stroke_pt');source='render artist audit before flattening; not recoverable as point objects from TIFF'
        add(k,required,val,val is not None and val+.0005>=required,source)
    if t.family is not None:
        fonts=props.get('fonts',[]) if fmt!='TIFF' else proof.get('families',[])
        names=t.family if isinstance(t.family,list) else [t.family]
        add('font_family',t.family,fonts,any(canon(n) in canon(str(fonts)) for n in names),'font records' if fmt!='TIFF' else 'render artist audit')
    edge=props.get('ink_margin_px');gaps=proof.get('figure_margins_pt')
    add('content_inside_canvas',True,edge,edge is not None and min(edge)>0 and (gaps is None or min(gaps)>=-.01),'rendered border + source bounds when available')
    if proof:add('missing_glyph_warnings',[],proof.get('glyph_warnings'),proof.get('glyph_warnings')==[],'render warnings; visual check still needed')
    if t.extra:add('unmapped_fields',[],sorted(t.extra),False,'job ticket requires review')
    return {'file_name':path.name,'sha256':hashlib.sha256(data).hexdigest(),'checks':checks,'all_pass':all(c['pass'] for c in checks.values()),
       'measured':props,'render_audit':proof,'unmapped':sorted(t.extra),
       'limitations':['Inspect labels, overlaps and scientific meaning visually. Background is estimated from image corners.',
          'DPI tags are measured only on TIFF. A vector page has no global DPI. Original embedded raster detail is never inferred from output dimensions.']}
if __name__=='__main__':
    import sys
    job=Ticket(json.loads(Path(sys.argv[1]).read_text('utf-8-sig')))
    print(json.dumps(preflight(Path(sys.argv[2]),job),indent=2,ensure_ascii=False,allow_nan=False))
~~~~~~

## sample_plot.py

~~~~~~python
import matplotlib.pyplot as plt
def make_figure():
    f,ax=plt.subplots(figsize=(6,4))
    x=[0,2,4,6];y=[2,5,4,7]
    ax.plot(x,y,'o-',color='#175884',lw=.16)
    ax.fill_between(x,[v-.4 for v in y],[v+.4 for v in y],color='#175884',alpha=.2)
    ax.set(xlabel='Elapsed time (h)',ylabel='Response (µV)',xticks=x,ylim=(0,9))
    ax.set_title('Pilot series · mean ± 0.4',fontsize=9,loc='left')
    return f
~~~~~~

## spec.py

~~~~~~python
"""Normalize the job ticket while keeping all unrecognized fields visible."""
import math, re
from pathlib import Path

def key(v):
    return re.sub('[^a-z0-9]+','_',re.sub(r'([a-z0-9])([A-Z])',r'\1_\2',str(v)).lower()).strip('_')
def canon(v):
    return key(v).replace('_','')
def num(v):
    m=re.match(r'^\s*(?:[≥≤=<>~]+\s*)?([0-9]+(?:\.[0-9]+)?)',str(v))
    if not m:raise ValueError('not a positive quantity: '+str(v))
    return float(m[1])
def yes(v):
    if isinstance(v,bool):return v
    if canon(v) in ('required','true','allow','allowed','yes','1','on','keep','preserve','embedded','embed','transparent','vector','must','mustembed','all','retain'):return True
    if canon(v) in ('no','0','false','off','none','deny','forbidden','prohibited','disallow','notallowed','flatten','opaque','flattened','white','remove','flattenonwhite','flattenwhite','noalpha','forbid'):return False
    raise ValueError('ambiguous requirement '+str(v))
def mm(value,unit='mm'):
    s=str(value).lower()
    unit=next((u for u in ('mm','cm','inch','in','pt') if s.endswith(u)),unit)
    return num(value)*{'mm':1,'cm':10,'in':25.4,'inch':25.4,'pt':25.4/72}[unit]
def compress(value):
    s=canon(value)
    return {'none':'raw','uncompressed':'raw','raw':'raw','tiffraw':'raw','1':'raw','lzw':'tiff_lzw','tifflzw':'tiff_lzw','5':'tiff_lzw',
      'deflate':'tiff_adobe_deflate','zip':'tiff_adobe_deflate','tiffdeflate':'tiff_adobe_deflate','tiffadobedeflate':'tiff_adobe_deflate','adobedeflate':'tiff_adobe_deflate','8':'tiff_adobe_deflate','32946':'tiff_adobe_deflate','packbits':'packbits','32773':'packbits','jpeg':'jpeg','tiffjpeg':'jpeg','7':'jpeg'}.get(s,s)
def color(s):
    k=canon(s)
    if k in ('gray','grey','grayscale','greyscale','gray8','l','devicegray','grayscale8bit'):return 'L'
    if k in ('rgb','srgb','devicergb','rgb8','rgb24','rgb8bit'):return 'RGB'
    if k in ('devicecmyk','cmyk','cmyk8'):return 'CMYK'
    if k in ('rgba','srgba'):return 'RGBA'
    if k in ('1','bw','bilevel','monochrome'):return '1'
    raise ValueError('unsupported color space '+str(s))

class Ticket:
    def __init__(self,raw):
        self.raw=raw
        values={};self.used=set()
        def walk(x,prefix=''):
            for k,v in x.items():
                k=key(k);label=prefix+k
                if k in ('case_id','task_id','notes','output_contract','description','title','id','metadata','instructions','caption','input_files'):continue
                if isinstance(v,dict):
                    if 'required' in v and not isinstance(v['required'],dict):values[label]=v['required']
                    elif 'value' in v:values[label]=v['value']
                    else:walk(v,label+'_')
                else:values[label]=v
        walk(raw)
        def get(*names,default=None):
            for n in names:
                candidates=[k for k in values if k==n] or [k for k in values if k.endswith('_'+n)]
                if candidates:
                    found=[values[k] for k in candidates]
                    if any(v!=found[0] for v in found):raise ValueError('conflicting keys '+repr(candidates))
                    self.used.update(candidates)
                    return found[0]
            return default
        self.name=get('file_name','filename','output_file')
        if not isinstance(self.name,str) or Path(self.name).name!=self.name or any(c in self.name for c in '\\/:') or self.name.startswith('.'):raise ValueError('expected a single file_name')
        ext=Path(self.name).suffix[1:].upper()
        self.fmt=str(get('file_format','format',default=ext)).upper().strip('.')
        if self.fmt=='TIF':self.fmt='TIFF'
        if self.fmt not in ('TIFF','PDF','EPS') or (ext!=self.fmt and not(ext=='TIF' and self.fmt=='TIFF')):raise ValueError('format and file_name disagree')
        size=get('physical_size_mm','size_mm','dimensions_mm')
        unit=key(get('size_unit','unit',default='mm'))
        def measure(attr,idx):
            if isinstance(size,(list,tuple)):return mm(size[idx])
            for u in ('mm','cm','in','inch','pt'):
                v=get(attr+'_'+u,attr+u)
                if v is not None:return mm(v,u)
            v=get(attr)
            return mm(v,unit) if v is not None else None
        self.w=measure('width',0);self.h=measure('height',1)
        self.min_image_dpi=get('min_image_dpi','min_embedded_image_dpi','min_effective_dpi','minimum_raster_dpi','min_raster_dpi','min_dpi')
        self.res=get('resolution_dpi','target_dpi','raster_dpi','dpi','resolution','ppi',default=self.min_image_dpi)
        self.dpi=int(num(self.res or 300))
        self.line=num(get('min_line_width_pt','min_linewidth_pt','minimum_linewidth_pt','minimum_line_width_pt','min_stroke_width_pt','min_stroke_pt','min_linewidth','min_line_width','min_line_pt',default=0))
        self.font=num(get('minimum_font_size_pt','min_font_size_pt','min_font_pt','min_font_size','font_min_size_pt',default=0))
        self.family=get('font_family','required_font','font_name','preferred_font')
        self.embedded=get('embed_fonts','fonts_embedded','font_embedding','require_embedded_fonts','fonts_embed','embedded_fonts','font_embedding_required','require_font_embedding','embed_all_fonts','fonts_must_be_embedded')
        self.font_type=get('pdf_fonttype','ps_fonttype','pdf_font_type','ps_font_type','font_type')
        self.vector=get('preserve_vector','vector_required','require_vector','keep_vector','vector_only','preserve_vectors','vector')
        self.no_type3=get('no_type3_fonts','forbid_type3','no_type3','forbid_type3_fonts','avoid_type3','disallow_type3_fonts')
        allowtype=get('allow_type3_fonts','allow_type3')
        if allowtype is not None:self.no_type3=not yes(allowtype)
        self.col=get('color_mode','colour_mode','color_space','colorspace','mode')
        self.mode=color(self.col or 'RGB')
        self.compression=get('tiff_compression','compression')
        self.comp=compress(self.compression or 'tiff_lzw')
        self.maxbytes=None
        for k,mult in [('bytes',1),('kb',1024),('mb',1048576)]:
            limit=get('max_file_size_'+k,'file_size_limit_'+k,'max_size_'+k,'max_file_'+k,'max_'+k,'file_size_max_'+k)
            if limit is not None:
                self.maxbytes=int(num(limit)*mult)
                break
        self.alpha=get('transparency_policy','transparency','alpha_policy','transparent','transparent_background','preserve_transparency','alpha')
        no=get('no_transparency','flatten_transparency','forbid_transparency','flatten_alpha')
        allow=get('allow_transparency','transparency_allowed','allow_alpha')
        if self.alpha is not None:
            a=canon(self.alpha)
            if a in ('allowed','allow','optional','permitted'):self.alpha=None if self.fmt=='PDF' else False
            elif a.startswith(('flatten','opaque','disallow')) or a in ('off','notransparency','mustbeopaque'):self.alpha=False
            else:self.alpha=yes(self.alpha)
        elif no is not None:self.alpha=not yes(no)
        elif allow is not None and not yes(allow):self.alpha=False
        elif self.mode=='RGBA':self.alpha=True
        elif self.fmt!='PDF':self.alpha=False
        self.bg=get('background_color','background',default='white')
        self.tol=num(get('size_tolerance_mm','tolerance_mm',default=0.05))
        self.crop=get('check_clipping','no_clipping','avoid_clipping')
        self.icc=get('icc_profile_path','icc_profile')
        self.bpc=get('bits_per_channel','bit_depth')
        self.extra={k:v for k,v in values.items() if k not in self.used}
        if self.alpha is True and self.fmt=='TIFF' and self.col is None:self.mode='RGBA'
        if not 1<=self.dpi<=9600:raise ValueError('invalid DPI')
    def finish(self,fig):
        width,height=fig.get_size_inches()*25.4
        if self.w is None:self.w=(self.h or height)*width/height
        if self.h is None:self.h=self.w*height/width
        self.pixels=tuple(round(x*self.dpi/25.4) for x in (self.w,self.h))
        if min(self.pixels)<2 or math.prod(self.pixels)>85000000:raise ValueError('invalid size or memory limit; use tiled rendering for very large jobs')
~~~~~~
