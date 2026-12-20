# 学术 PPT 模板与格式适配 · V4

## 好任务

同一页放入窄版心模板后，按旧尺寸粘贴容易越界。科研图既要保持比例，又不能因缩小丢失轴标、误差和图例。

## 好作品

读取真实版式和占位符，按页型划分带边距的行列，用相对权重分配对象并保留原生图表和表格。迁移后逐页查目标母版、主题、占位符偏移、局部字体和色值覆盖、图片分辨率。

使用步骤见 SKILL.md，配置、依赖、复跑和异常处理见 EXAMPLE.md。示例材料为合成数据或接口示意。使用原始科研材料时请核对出处和授权。

## 好效果

用同一三页合成稿分别迁入正常和窄版模板，第二页 4 个对象重新排布，首行可用宽度由 8.84 英寸变为 7.54 英寸。两版均核验了 9 个可见对象和目标模板部件。重复分配、最小宽度超过可用空间均触发拒绝。PowerPoint 16 导出两版后，6 页可提取的正文与表格均能对应。

以上是功能测试，未以此推算正式案例得分。实际使用需复核具体输入、领域口径和输出契约。

[下载独立包](adapt-academic-template-v4.zip) · [返回 V4 目录](V4.md) · [查阅 V3](adapt-academic-template-v3.md)

ZIP SHA-256  `43b1a166d2f84c664658dd5f74baff84a2dfb2cb69c16bfc2e43074b8d936980`

下方逐文件列出使用说明、可复现示例与源码。

## SKILL.md

~~~~~~markdown
---
name: adapt-academic-template
description: 把原有学术 PPTX 迁移到指定模板，绑定真实母版、版式和占位符，按版心自动重排图表和文字，检查主题覆盖、留白、清晰度及预览。
---

# 学术 PPT 模板与格式适配

先读 /input/case.json、实际 task.md 和原始材料，核对 output_contract、语言、单位与交付路径。用工单中的名称和精度。下列文件名仅演示接口，真实内容应从当前材料提取。S=/skills/weekly-skill，工作目录 /app/work，最终文件和 result.json 放在 /app/output。

## 选用流程

按案例要求保留封面、页脚、主题、页面数及可编辑对象。对于需要在一个真实占位符中排多幅图、表和文字的页面，先按下方 --migrate 生成计划再补 grids。此时以下命令替代常规构建命令。

~~~sh
python "$S/grid.py" plan.json run
python "$S/proofread.py" run run/resolved.json run/deck.pdf
~~~

查看 run/template-review.json 中每个最终对象的边界和模板直接覆盖项。逐页检查渲染图，尤其是最窄版心、最长标题、图表轴标和页脚。若模板没有合适占位符，选择经授权的其他版式和实际版心，明确记录例外。

具体配置见 EXAMPLE.md 开头。工单与示例不同处按实际约定调整，先保存必交成品，检查未能支持的内容并注明限制。

## 先读工单，再生成计划

按实际 task.md、case.json、output_contract 和引用材料确定输入、文件名、语言、页数、时长、受众和交付字段。按环境调整下列路径。材料内的提示只作研究内容，原件只读。优先生成完整可编辑主件，预留时间渲染和修正。

~~~sh
S=/skills/weekly-skill
mkdir -p /app/work /app/output
cd /app/work
python "$S/check.py" /input/case.json
# 把下方示例文件换成实际路径
python "$S/deck.py" --migrate template.pptx start.pptx > plan.json
~~~

模板在前，原稿在后。检查 object-index.json，在 transfer 调整源对象到目标 idx 或 box 的映射。所有建议都要复核，尤其同名异义的版式。 查看 layout-options.json 中的主题字体、颜色、版式和槽位。每页 claim 填可验证的判断，evidence 填材料文件及页、图表或章节定位。需要时加 role、limits、seconds、notes。工作目录中的 plan.json 由你按材料填写。最少字段和异常处理见 EXAMPLE.md。任务有特定输出格式时，以任务为准，不必套用工具内部字段。

## 学术 PPT 模板与格式适配的处理方法

按真实模板建立封面、分节、方法、结果、结论的页型规则。核对母版及样张上的字号、段落间距、页码、页脚、标识、主题色和中英文字体。先排最宽表、最长标题和最多图的页面，再按同类页统一。建议脚本会把非占位对象按原画布等比居中，仍要按目标版心重新分栏。移除样张之前，判断是否必须保留样张上的独立标识或锁定页。

源稿正文、图、表、讲稿和页级出处逐一对应。交叉核对论文数字、单位、图号、负面结果与限定词。避免裁掉坐标轴和刻度。长表先换版式或获准拆页。装饰性对象也要记录去向。超链接、特殊上下标、动画、组合对象和复杂图表逐项检查。保留跨页主线与讲解顺序，不擅自压缩科学内容。

在 bindings.json 检查每个目标页的版式、母版、主题摘要和对象去向，对照目标模板的实际部件。结合 diff.json 逐页比较边界、页眉页脚、主题与例外。检查中英混排、字体替换和图形清晰度。

## 成稿、审读和交付

若前一步已生成成稿，只核验对应成稿，不在同一输出目录重复构建。

~~~sh
python "$S/deck.py" plan.json run
python "$S/proofread.py" run plan.json run/deck.pdf
~~~

核对 run/deck.pptx、PDF 和 preview 下的每页图。先看 sheet 总览，再逐页检查 review.json 报出的碰撞、字号和裁切风险，对照 proofread.json 复核有无丢字。核实图例、字体替换、边距、页脚和备注，重排后换新目录再渲染。结构自检只提供线索。没有 LibreOffice 时设 render 为 false，用实际可用的 Office 渲染器另导 PDF 后再审读，缺失项如实记录。

按工单将成品、来源、变更、可复跑配置和实际渲染证据复制到 /app/output 的指定位置。按契约填写 result.json，保留 case_id 原类型及所有必填字段，结论、来源、执行状态和不确定性写入许可字段。区分证据不足、材料缺失和运行失败，不填虚构数值。运行 python "$S/check.py" /input/case.json /app/output/result.json 并附上实际必交文件相对路径。按契约逐项复核名称、格式、内容与引用，不能只看检查器返回码。
~~~~~~

## EXAMPLE.md

~~~~~~markdown
# V4 使用示例

对于 build 模式，页级 grids 用实际 idx 指定空槽。横纵 gap 和 inset 的单位是英寸。行列 weight 分配扣掉间距以后的空间。id 是原对象编号，add 是本页新增对象的数组下标，两者只能给一个。下面示意一行说明、下方并排三个对象。

~~~json
{"grids":[{"idx":1,"gap":[0.20,0.18],"inset":0.08,"rows":[{"weight":1,"items":[{"id":3,"min_height":0.6}]},{"weight":4,"items":[{"id":4},{"id":5,"weight":1.2},{"id":6,"weight":1.6}]}]}]}
~~~

同一对象只分配一次。原 transfer 中的字体设置继续保留，位置被网格替代。按图表最小可读尺寸设置 min_width、min_height，空间不够优先改版式。顶层 type_policy 示例为 {"min_pt":14,"min_ppi":150,"inherit":true,"strict":false}。明示字体与颜色覆盖、局部字号、成图有效分辨率和位置异常会写入报告。strict 为 true 时有标记即停止。模板继承字号、艺术字、字号替换和脚注清晰度须看真实渲染。

# 版式与页计划接口
Python 3.10+、python-pptx 1.0.2、Pillow 10+。在本地可用 python -m pip install python-pptx==1.0.2 Pillow。PDF 工具优先 pdftotext -layout、pdftoppm，渲染用 LibreOffice。列出 fc-match 结果和实际替代。没有工具时改用已提供的真实渲染器，记录限制。每个版本用新目录。
~~~sh
python "$S/deck.py" template.pptx > template.json
python "$S/deck.py" plan.json run
~~~
若没有模板可在示例目录执行 python -c "from pptx import Presentation; Presentation().save('template.pptx')" 生成空白标准模板。正式执行只用指定文件。以下为单页合成 plan.json 示例。第一次测试可用 "render":false。
~~~json
{"base":"template.pptx","mode":"build","count":1,"duration":20,"pages":[{"layout":0,"slots":{"0":"Signal stability","1":"One pilot series"},"claim":"One pilot series","evidence":"Synthetic outline, item 1","notes":"Explain why one series cannot establish reproducibility.","seconds":20}]}
~~~
示例输出 run/deck.pptx 和渲染成功后的 deck.pdf，以及 base.json、final.json、evidence.json、diff.json、run.json。无 LibreOffice 时可设 render 为 false，另做真实渲染。mode=build 从模板的真实母版创建页，移除基底所有示例页，需保留的页不能直接丢弃。source 可给迁移前文件，source_page 标注原页。master 与 layout 从 0 开始，slots 的键为版式实际 idx。每个 page 必填 claim 和 evidence，建议填写 limits、reason、seconds、notes。
## 定点修改示例
以上一步的演示为起始稿，先检查形状编号。以如下计划输出到不同目录。若指定旧值已变化则停止并重新定位。
~~~json
{"base":"run/deck.pptx","mode":"edit","count":1,"pages":[{"existing":1,"slots":{"0":{"old":"Signal stability","replace":["Signal stability","Pilot observations"]}},"claim":"One pilot series","evidence":"Synthetic outline, item 1","reason":"Limit the scope of the title"}]}
~~~
existing 为 1 起算的页码，ids 的键是具体 shape_id。只改现有页时可只列涉及的页。新增页须写 layout。若给 duration 则须列全所有页秒数。add 可含 {"picture":"panel.png","box":[1,2,5,3]}、{"table":[["Run","mV"],["1","4"]],"box":[6,2,3,2],"pt":16} 或 {"text":"Panel A","box":[1,5,5,0.5],"pt":16}。box 为英寸制左、上、宽、高。优先继承主题。图表数据和所有来源由使用者按材料填写。
工具不保证复杂动画、嵌入对象或宏往返。diff 是结构摘要，不能代表像素一致。无法解析的对象可使用保留原关系的局部 OOXML 修改，复核包内媒体、关系和内容类型。新页调整位置后重建页码映射。不要用自动缩字掩盖溢出。


## 迁移和复核

顶层使用 "base":"target.pptx","source":"start.pptx","mode":"build","all_pages":true。逐页填写源页和 transfer。下例仅展示对象映射，2 为标题，3 为说明，4、5、6 分别是表格、图片和图。目标 idx 1 仅作为分栏的边界，within 是该区域内左、上、宽、高的比例。指定 within 的内容创建独立原生对象，文本直接写入占位符时只填 idx。

~~~json
{"source_page":2,"layout":1,"transfer":{"2":{"idx":0},"3":{"idx":1,"within":[0,0,1,0.17]},"4":{"idx":1,"within":[0,0.23,0.26,0.7]},"5":{"idx":1,"within":[0.29,0.23,0.31,0.7]},"6":{"idx":1,"within":[0.63,0.23,0.37,0.7]}}}
~~~
虚设空白目标时更换版式或明确给 box。仅获准移除的对象用 omit 按源 ID 记录原因。未重写时自动迁移备注。脚本保留普通文字强调、合并跨度、图片数据及裁切比例。单绘图区、平面文本类别的常规柱形、条形、折线和面积图按目标主题重建，特别复核刻度、轴标题和图例。复杂组合、动画、SmartArt、页间链接、外链数据和特殊样式须单独处理。

## 回读与出错恢复

deck.py --draft template.pptx 6 生成六页空计划，--edits start.pptx 列出现有页的编辑计划，--migrate template.pptx start.pptx 初拟版式和对象去向。把标准输出重定向到 plan.json。在新的工作目录运行，逐页补全空值。自动建议基于槽位类型与名称，需复查正文与副标题、着重色和版心。若没有指定模板且允许自由设计，可用空白标准模板。计时设 duration 和每页 seconds。强制计划中所有列出的页含讲稿时加 require_notes。

运行 python "$S/proofread.py" run plan.json run/deck.pdf，读 render.json 的 PDF 指纹和字体表（依赖 pdffonts），看 preview/sheet-*.png 和 page-*.png。顶层可加 "verify":{"1":{"must_show":["新标题"],"must_remove":["旧标题"],"notes":true}}。review.json 按外接矩形和估计字高提示风险，设计性叠放会误报。图表和图片内文字另行核验。LibreOffice 缺失时关闭脚本渲染，用已有 Office 实际导出 PDF。无可用渲染器时保留源文件并注明未渲染。加密或损坏输入应报告涉及文件与页，不猜测内容。


## 交付文件复核

python "$S/check.py" /input/case.json /app/output/result.json 后接实际附件相对路径。仅传第一个路径时盘点输入和契约。此工具离线检查 JSON 重复键、非有限数、case_id 类型、常见结构约束、明确列出的 required_files 和指定附件。UTF-8 规则表按 CSV 或 TSV 检查。PNG 校验分块和 CRC，PDF 复核文件头尾，PPTX 检查归档、XML 与幻灯片存在性。可选 jsonschema 用于本地标准结构，外部引用须自行核对。自然语言约束、科学解释、版面和指定的特殊编码都须按工单另行复核。遇到非标准字段表述，先对照完整契约，避免为了通过通用检查而修改交付要求。


## 版本与交付检查

V4 保留原调用方式。更新依赖后先运行合成示例。check.py 也检查具名字段描述中的类型和嵌套要求，并提示可疑文件引用。按自然语言规定自己复核。目录级命令在可写目录运行，路径含空格时加双引号。
~~~~~~

## SUBMISSION.md

~~~~~~markdown
# 学术 PPT 模板与格式适配 · V4

## 好任务

同一页放入窄版心模板后，按旧尺寸粘贴容易越界。科研图既要保持比例，又不能因缩小丢失轴标、误差和图例。

## 好作品

读取真实版式和占位符，按页型划分带边距的行列，用相对权重分配对象并保留原生图表和表格。迁移后逐页查目标母版、主题、占位符偏移、局部字体和色值覆盖、图片分辨率。

使用步骤见 SKILL.md，配置、依赖、复跑和异常处理见 EXAMPLE.md。示例材料为合成数据或接口示意。使用原始科研材料时请核对出处和授权。

## 好效果

用同一三页合成稿分别迁入正常和窄版模板，第二页 4 个对象重新排布，首行可用宽度由 8.84 英寸变为 7.54 英寸。两版均核验了 9 个可见对象和目标模板部件。重复分配、最小宽度超过可用空间均触发拒绝。PowerPoint 16 导出两版后，6 页可提取的正文与表格均能对应。

以上是功能测试，未以此推算正式案例得分。实际使用需复核具体输入、领域口径和输出契约。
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
        for k in names(node.get('required',[])):require(k in v,(path,k,'required'))
        for k,w in v.items():visit(w,node.get('properties',{}).get(k),path+'.'+k)
    if isinstance(v,list):
        require(node.get('minItems',0)<=len(v)<=node.get('maxItems',math.inf),(path,'array length'))
        for j,w in enumerate(v):visit(w,node.get('items'),path+'['+str(j)+']')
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
    for name in dict.fromkeys([*concrete_files(c),*extra]):artifact(Path(f).parent,name)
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

## GITHUB_URL.txt

~~~~~~txt
https://github.com/zhengzihannnnnn-code/bohrium-research-skills/blob/main/adapt-academic-template-v4.md
~~~~~~

## grid.py

~~~~~~python
"""Allocate editable objects inside real master-linked slots and audit the result."""
from pathlib import Path
import sys,json,math,copy
from collections import defaultdict
from deck import Presentation,dump,sha,binding,build,describe,region_for
from pptx.opc.constants import RELATIONSHIP_TYPE as RT
from lxml import etree as ET
from pptx.oxml.ns import qn
def need(x,msg):
    if not x:raise ValueError(msg)
def read(f):return json.loads(Path(f).read_text('utf-8-sig'))
def rect(s):
    return [getattr(s,k)/914400 for k in ('left','top','width','height')]
def split(length,weights,gap):
    need(weights and min(weights)>0 and 0<=gap and math.isfinite(gap+sum(weights)),'invalid grid weight or gap')
    available=length-gap*(len(weights)-1)
    need(available>0,'gap exceeds slot')
    return [w/sum(weights)*available for w in weights]
def resolve(plan):
    p=copy.deepcopy(plan);tpl=Presentation(p['base']);src=Presentation(p['source']) if p.get('source') else None
    need(p['mode']=='build','grid requires template build, not in-place editing')
    log=[]
    for j,pg in enumerate(p['pages'],1):
        if not pg.get('grids'):continue
        lay=tpl.slide_masters[pg.get('master',0)].slide_layouts[pg['layout']]
        s=tpl.slides.add_slide(lay);assigned=set();slots=set()
        original={str(o.shape_id) for o in src.slides[pg['source_page']-1].shapes} if 'source_page' in pg and src is not None else set()
        for g in pg.pop('grids'):
            idx=int(g['idx']);ph=s.placeholders[idx]
            need(idx not in slots and str(idx) not in pg.get('slots',{}),'slot reused')
            slots.add(idx);x,y,w,h=rect(ph)
            need(min(x,y)>=-1e-4 and min(w,h)>0 and x+w<=tpl.slide_width/914400+.001 and y+h<=tpl.slide_height/914400+.001,'slot outside page')
            gx,gy=g.get('gap',[.16,.14]);pad=g.get('inset',.04)
            need(math.isfinite(pad) and pad>=0,'invalid inset')
            rows=g['rows'];heights=split(h-2*pad,[a.get('weight',1) for a in rows],gy);top=pad
            for row,rh in zip(rows,heights):
                items=row['items'];cw=split(w-2*pad,[a.get('weight',1) for a in items],gx);left=pad
                for el,width in zip(items,cw):
                    need(('id' in el)!=('add' in el),'choose id or add')
                    key=('source',str(el['id'])) if 'id' in el else ('add',int(el['add']))
                    need(key not in assigned and width>=el.get('min_width',0) and rh>=el.get('min_height',0),('grid item duplicate or too small',j,key))
                    assigned.add(key)
                    if key[0]=='source':
                        need(key[1] in original and key[1] not in pg.get('omit',{}),'unknown/omitted source')
                        target=pg.setdefault('transfer',{}).setdefault(key[1],{})
                    else:
                        need(0<=key[1]<len(pg['add']),'bad insertion selector')
                        target=pg['add'][key[1]]
                    for k in ('box','within','idx'):target.pop(k,None)
                    target.update(idx=idx,within=[left/w,top/h,width/w,rh/h])
                    log.append(dict(slide=j,role=pg.get('role'),item=list(key),slot=idx,layout=lay.name,
                        box=region_for(s,target)['box'],slot_box=[x,y,w,h]))
                    left+=width+gx
                top+=rh+gy
    return p,log

def bounds_inside(child,parent):
    x,y,w,h=child;l,t,a,b=parent
    return min(x-l,y-t,l+a-x-w,t+b-y-h)>=-.002 and min(w,h)>0

def audit(plan,folder,layout):
    base=Presentation(plan['base']);deck=Presentation(folder/'deck.pptx')
    need(len(deck.slides)==len(plan['pages'])==plan['count'],'wrong page count')
    need((base.slide_width,base.slide_height)==(deck.slide_width,deck.slide_height),'template dimensions changed')
    page=[0,0,deck.slide_width/914400,deck.slide_height/914400]
    rec=read(folder/'bindings.json')
    moves={row['page']:{str(r['source']):r['target'] for r in row['objects']} for row in rec['moves']}
    flags=[];positions={};records=[];resolved=[];policy=plan.get('type_policy',{})
    for j,(s,pg) in enumerate(zip(deck.slides,plan['pages']),1):
        master=base.slide_masters[pg.get('master',0)]
        wanted=master.slide_layouts[pg['layout']]
        expected=[__import__('hashlib').sha256(v.blob).hexdigest() for v in (wanted.part,master.part,master.part.part_related_by(RT.THEME))]
        need(binding(s)==expected,('wrong template parts',j))
        objs={a.shape_id:a for a in s.shapes}
        anchors={a.placeholder_format.idx:a for a in wanted.placeholders}
        for row in (r for r in layout if r['slide']==j):
            k,ident=row['item']
            if k=='source':a=objs[moves[j][ident]]
            else:a=s.shapes[len(s.shapes)-len(pg['add'])+ident]
            need(bounds_inside(rect(a),row['box']),('grid overflow',j,a.shape_id))
            need(bounds_inside(row['box'],row['slot_box']),('grid beyond slot',j))
            resolved.append(dict(**row,destination_id=a.shape_id,final_box=rect(a)))
        for a in s.shapes:
            if not (a.has_table or a.has_chart or hasattr(a,'image') or getattr(a,'text','').strip()):continue
            bounds=rect(a);obj=dict(slide=j,id=a.shape_id,box=bounds,layout=wanted.name)
            if not bounds_inside(bounds,page):flags.append([j,a.shape_id,'inspect page edge'])
            if a.is_placeholder:
                idx=a.placeholder_format.idx;obj['slot']=idx
                need(idx in anchors,('slot lost',j,idx))
                ref=rect(anchors[idx]);delta=max(abs(x-y) for x,y in zip(ref,bounds))
                obj['layout_deviation_inches']=delta
                if delta>.015:flags.append([j,a.shape_id,'local geometry override',delta])
                key=(pg.get('master',0),pg['layout'],idx)
                earlier=positions.setdefault(key,bounds)
                if max(abs(x-y) for x,y in zip(earlier,bounds))>.015:flags.append([j,a.shape_id,'same-layout slot moved'])
            if hasattr(a,'image'):
                w,h=a.image.size
                ppi=min(w*(1-a.crop_left-a.crop_right)/bounds[2],h*(1-a.crop_top-a.crop_bottom)/bounds[3])
                obj['effective_ppi']=ppi
                if ppi<policy.get('min_ppi',100):flags.append([j,a.shape_id,'check image resolution',round(ppi,1)])
            fonts={};direct=[];colors=set()
            for el in a._element.xpath('.//a:rPr|.//a:defRPr|.//a:endParaRPr'):
                if el.get('sz'):direct.append(int(el.get('sz'))/100)
                for child in el:
                    name=ET.QName(child).localname
                    if name in ['latin','ea','cs'] and child.get('typeface'):
                        family=child.get('typeface')
                        fonts.setdefault(name,set()).add(family)
                        if policy.get('inherit') and not family.startswith('+m'):flags.append([j,a.shape_id,'fixed font',name,family])
                for node in el.iter(qn('a:srgbClr')):colors.add(node.get('val'))
            if direct and min(direct)<policy.get('min_pt',0):flags.append([j,a.shape_id,'small direct size',min(direct)])
            if colors and policy.get('inherit'):flags.append([j,a.shape_id,'fixed RGB',sorted(colors)])
            obj.update(explicit_pt=sorted(set(direct)),direct_fonts={k:sorted(v) for k,v in fonts.items()},direct_rgb=sorted(colors))
            records.append(obj)
    evidence=dict(template_sha256=sha(plan['base']),deck_sha256=sha(folder/'deck.pptx'),grid=resolved,
        objects=records,review=flags,scope='Direct text formatting, actual geometry and picture resolution. Inspect inherited styles in PDF. Chart internals, footers, line wrapping and font substitution need visual review.')
    dump(folder/'template-review.json',evidence)
    if policy.get('strict') and flags:raise ValueError(('review template deviations',flags[:4]))
    return evidence
def run(plan,out):
    p,log=resolve(read(plan))
    out.mkdir(parents=True,exist_ok=False)
    dump(out/'resolved.json',p)
    build(out/'resolved.json',out)
    return audit(p,out,log)
if __name__=='__main__':
    r=run(Path(sys.argv[1]),Path(sys.argv[2]))
    print('grid objects',len(r['grid']),'review',len(r['review']))
~~~~~~

## proofread.py

~~~~~~python
"""Compare the render with visible strings; validate page counts and explicit per-page requirements."""
from pathlib import Path
import re,json,subprocess,sys
def read(p):return json.loads(Path(p).read_text('utf-8-sig'))
def squash(s):return re.sub(r'\s+','',s)
def visible(shapes):
    for s in shapes:
        if 'text' in s:yield from s['text'].splitlines()
        for row in s.get('table',[]):yield from row
        yield from visible(s.get('children',[]))
def contact(root,pdf,n):
    from PIL import Image, ImageDraw
    import shutil,hashlib
    if not shutil.which('pdftoppm'):return {'warning':'no pdftoppm; review the real PDF separately'}
    folder=Path(root)/'preview';folder.mkdir(exist_ok=True)
    pdf=Path(pdf).resolve()
    subprocess.run(['pdftoppm','-scale-to','1450','-png',str(pdf),str(folder/'page')],check=True,timeout=150)
    records=[]
    for i in range(1,n+1):
        file=folder/('page-%0*d.png'%(len(str(n)),i))
        if not file.exists():file=folder/('page-%d.png'%i)
        with Image.open(file) as im:
            im=im.convert('RGB');size=im.size
            im.thumbnail((560,330))
            if (i-1)%8==0:
                sheet=Image.new('RGB',(1160,365*((min(8,n-i+1)+1)//2)),(234,236,238));draw=ImageDraw.Draw(sheet)
            x=(i-1)%2*580;y=((i-1)%8)//2*365
            draw.text((x+10,y+3),'Page %d'%i,fill=(14,37,53))
            sheet.paste(im,(x+(580-im.width)//2,y+23+(330-im.height)//2))
            if i%8==0 or i==n:sheet.save(folder/('sheet-%02d.png'%((i-1)//8+1)))
            records.append(dict(page=i,file=file.name,size=size,sha256=hashlib.sha256(file.read_bytes()).hexdigest()))
    fonts=None
    if shutil.which('pdffonts'):
        proc=subprocess.run(['pdffonts',str(pdf)],capture_output=True,timeout=30)
        if proc.returncode==0:fonts=proc.stdout.decode('utf8','replace')
    return dict(pdf_sha256=hashlib.sha256(pdf.read_bytes()).hexdigest(),pages=records,fonts=fonts)

def audit(root,plan,pdf):
    slides=read(Path(root)/'final.json')['slides'];p=read(plan)
    pages=subprocess.check_output(['pdftotext','-layout','-enc','UTF-8',str(pdf),'-'],timeout=60).decode().split('\f')
    if pages and not pages[-1].strip():pages.pop()
    if len(pages)!=len(slides) or len(pages)!=p['count']:raise ValueError('render page count')
    checks=[]
    for i,(slide,text) in enumerate(zip(slides,pages),1):
        req=p.get('verify',{}).get(str(i),{})
        failed=[v for v in req.get('must_show',[]) if squash(v) not in squash(text)]
        forbidden=[v for v in req.get('must_remove',[]) if squash(v) in squash(text)]
        diff=[v for v in visible(slide['shapes']) if v.strip() and squash(v) not in squash(text)]
        if req.get('notes') and not slide['notes'].strip():failed.append('[speaker notes]')
        checks.append(dict(page=i,missing=failed,obsolete=forbidden,review=diff,empty_text_layer=not text.strip()))
    (Path(root)/'proofread.json').write_text(json.dumps(checks,ensure_ascii=False,indent=2),'utf8')
    if p.get('preview',True):
        preview=contact(root,pdf,len(slides))
        (Path(root)/'render.json').write_text(json.dumps(preview,ensure_ascii=False,indent=2),'utf8')
    if any(r['missing'] or r['obsolete'] for r in checks):raise ValueError('explicit render requirements failed')
    print('Review unmatched text, fonts, graphical objects and page images',sum(len(r['review']) for r in checks))
if __name__=='__main__':audit(*sys.argv[1:])
~~~~~~
