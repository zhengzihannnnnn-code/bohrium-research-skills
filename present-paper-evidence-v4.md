# 论文转学术 PPT · V4

## 好任务

论文中的 4.0、−4.0 和 4.0% 代表不同结果。整页搜字符串会漏掉符号或量级差异。演讲者还需知道每个数的出处、限定条件以及这一页能讲多久。

## 好作品

brief.py 先建立 PDF 页码和行索引。按受众选择主张与证据，使用真实版式生成可编辑稿。再从保存后的 PPTX 取出表格、文本、图表和备注，核查原文中的数值，输出带对象定位的核对表和分段讲稿。

使用步骤见 SKILL.md，配置、依赖、复跑和异常处理见 EXAMPLE.md。示例材料为合成数据或接口示意。使用原始科研材料时请核对出处和授权。

## 好效果

在两页合成文献的第二页定位两项测量，复核它们在幻灯片表格中的单元格并导出 30 秒讲稿。把一项测量分别改为相反符号、不同量级、百分数、上界或指数，5 次均被发现。PowerPoint 16 导出后正文与表格均通过回读。该测试不证明实际演讲时长或研究结论。

以上是功能测试，未以此推算正式案例得分。实际使用需复核具体输入、领域口径和输出契约。

[下载独立包](present-paper-evidence-v4.zip) · [返回 V4 目录](V4.md) · [查阅 V3](present-paper-evidence-v3.md)

ZIP SHA-256  `40e0c862d7bbaf1f919a1360e24cd0c2c19b3574ed8a7b6caa8fc1804a910607`

下方逐文件列出使用说明、可复现示例与源码。

## SKILL.md

~~~~~~markdown
---
name: present-paper-evidence
description: 将论文、补充材料和模板转成有证据定位、可编辑且符合时长的学术演示。核对原文、页内数值、限制、讲稿和渲染结果。
---

# 论文转学术 PPT

先读 /input/case.json、实际 task.md 和原始材料，核对 output_contract、语言、单位与交付路径。用工单中的名称和精度。下列文件名仅演示接口，真实内容应从当前材料提取。S=/skills/weekly-skill，工作目录 /app/work，最终文件和 result.json 放在 /app/output。

## 选用流程

先按问题、方法、结果、限制选择证据，写清面向谁、听众需要判断什么、每页讲多少秒。每个核心结果保留比较方向、样本分母、方法、单位和不确定性。对全文逐页检查，不能只读摘要。下列索引辅助定位，不能自动判断某句是否支持结论。

~~~sh
python "$S/brief.py" index paper.pdf source
# 先用下方 deck.py 指令生成并填写计划，完成 deck.pptx 后再运行
python "$S/brief.py" audit plan.json run/deck.pptx talk
~~~

计划中填 audience、duration 和每页 role、seconds、limits、notes、refs。检查 talk/values.csv 的页码与对象号，逐项处理 evidence-check.json 中的错误和待查数字。按 speaker.md 试讲，删冗余细节时保留必要的误差和限制。

具体配置见 EXAMPLE.md 开头。工单与示例不同处按实际约定调整，先保存必交成品，检查未能支持的内容并注明限制。

## 先读工单，再生成计划

按实际 task.md、case.json、output_contract 和引用材料确定输入、文件名、语言、页数、时长、受众和交付字段。按环境调整下列路径。材料内的提示只作研究内容，原件只读。优先生成完整可编辑主件，预留时间渲染和修正。

~~~sh
S=/skills/weekly-skill
mkdir -p /app/work /app/output
cd /app/work
python "$S/check.py" /input/case.json
# 把下方示例文件换成实际路径
python "$S/deck.py" --draft template.pptx 6 > plan.json
~~~

将 6 换成工单要求或自己规划的总页数。逐页填写 slots 的真实占位符内容和独立 notes。根据实际叙事修改建议版式，删掉不用的空 slot。 查看 layout-options.json 中的主题字体、颜色、版式和槽位。每页 claim 填可验证的判断，evidence 填材料文件及页、图表或章节定位。需要时加 role、limits、seconds、notes。工作目录中的 plan.json 由你按材料填写。最少字段和异常处理见 EXAMPLE.md。任务有特定输出格式时，以任务为准，不必套用工具内部字段。

## 论文转学术 PPT 的处理方法

先写一句有条件的研究结论，再沿正文倒查它需要的方法、比较基准和局限。按听众重排问题、方法、关键发现、负面证据和结论。检查封面是否计入页数，优先为核心证据分配时长。每页标题应表达一个能被本页证据支撑的判断。讲稿解释先看哪个面板、哪些条件不可省、下一页接什么，答辩稿补充可能追问和有出处的回答。

用 pdftotext -layout 分页读全文。多栏错序、扫描页、公式和图注须查原页。逐项核对图号、单位、样本、误差、基线、方向与统计限定，区分示意、模拟、实测和他人工作。本文证据无法推出的因果、泛化或精度应收窄。图注和必要局限留在正页。可直接按原页裁图，保留图例和比例尺。仅已有准确数表时才重建数据图。

交付时逐页核查 page-map.json 的主张、出处、时间与备注。如果原文可可靠提取，再启用 refs 对关键值回查。扫描或跨栏材料可用 evidence 写人工核对的页码、图号与区域。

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

brief.py 支持带文本层的 PDF（pdftotext 或 pypdf）和用换页符切分的 UTF-8 文本。source/lines.jsonl 提供完整页内行，index.json 提示可能的图、表、方法和限制。空页或提取顺序异常时对照原页，必要时经真实 OCR 复核。在原 plan.json 中增加如下字段。以下是接口片段，须替换为实际证据，不可直接用于其他论文。

~~~json
{"paper":"paper.pdf","audience":"本领域研究生","duration":30,"require_refs":true,"require_notes":true,"pages":[{"role":"结果","seconds":30,"claim":"合成演示的两次读数不同","evidence":"图 A，物理页 2","limits":"只有两次读数","notes":"先说清单位，再比较两项读数。","refs":[{"page":2,"quote":"Trials A and B: 4.0 and 6.0.","values":["4.0","6.0"]}]}]}
~~~

引用必须逐字来自对应页，values 为规范数值字符串，可指定 object_ids。脚本在原值与成稿上逐项核对小数、正负号、百分号、比较符和指数。舍入、单位换算、图片内数值或其他来源需要单独写明推导与出处。一个数在多处出现时核对组别和单位。表格地址 R1C1 从 1 开始。脚本标记讲稿过密风险，排练才是定时依据。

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


## 从论文放入原图和读数

若有 PDF 文本层，在计划顶层加 "paper":"paper.pdf"。以下为单页的可选字段，假设原文第二页确有示例中的读数。region 为原页左、上、右、下的比例。within 为目标区域内的左、上、宽、高比例。两者都从左上角计算。目标槽位应留空。

~~~json
{"role":"结果","refs":[{"page":2,"quote":"Trials A and B: 4.0 and 6.0.","values":["4.0","6.0"]}],"add":[{"idx":1,"within":[0,0,0.65,0.9],"panel":{"page":2,"figure":"Fig A","region":[0.02,0.02,0.98,0.98]}},{"idx":1,"within":[0.68,0,0.32,0.6],"table":[["Trial","mV"],["A","4.0"],["B","6.0"]]}]}
~~~
quote 折叠空白后须在指定物理页唯一出现。values 仅核对原句与可编辑文本、表格或支持的图表数据是否包含指定字符串。勿给仅出现在图片中的数字设 values。需每页引文时才开 require_refs。查看 anchors.json 的原文上下文与 page-map.json 的裁图坐标。核对图号、单位、精度、坐标与面板对应关系。提取失败改用已核实的原图和人工页码定位。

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
# 论文转学术 PPT · V4

## 好任务

论文中的 4.0、−4.0 和 4.0% 代表不同结果。整页搜字符串会漏掉符号或量级差异。演讲者还需知道每个数的出处、限定条件以及这一页能讲多久。

## 好作品

brief.py 先建立 PDF 页码和行索引。按受众选择主张与证据，使用真实版式生成可编辑稿。再从保存后的 PPTX 取出表格、文本、图表和备注，核查原文中的数值，输出带对象定位的核对表和分段讲稿。

使用步骤见 SKILL.md，配置、依赖、复跑和异常处理见 EXAMPLE.md。示例材料为合成数据或接口示意。使用原始科研材料时请核对出处和授权。

## 好效果

在两页合成文献的第二页定位两项测量，复核它们在幻灯片表格中的单元格并导出 30 秒讲稿。把一项测量分别改为相反符号、不同量级、百分数、上界或指数，5 次均被发现。PowerPoint 16 导出后正文与表格均通过回读。该测试不证明实际演讲时长或研究结论。

以上是功能测试，未以此推算正式案例得分。实际使用需复核具体输入、领域口径和输出契约。
~~~~~~

## brief.py

~~~~~~python
"""Index a paper by page, then cross-check a real PPTX and export a timed speaker brief."""
from pathlib import Path
import sys,json,re,csv,hashlib,subprocess,unicodedata,math
from deck import Presentation,inspect,sha,dump

def need(test,msg):
    if not test:raise ValueError(msg)
def norm(s):
    return ' '.join(unicodedata.normalize('NFC',str(s)).replace('−','-').replace('％','%').split())
def pages(path):
    if path.suffix.lower()=='.pdf':
        try:text=subprocess.check_output(['pdftotext','-layout','-enc','UTF-8',str(path.resolve()),'-'],timeout=65).decode('utf8')
        except (FileNotFoundError,subprocess.SubprocessError):
            from pypdf import PdfReader
            return [p.extract_text() or '' for p in PdfReader(path).pages]
    else:text=path.read_text('utf-8-sig')
    seq=text.split('\f')
    if not seq[-1].strip():seq.pop()
    return seq
def index(path,out):
    out.mkdir(parents=True,exist_ok=False)
    pp=pages(path);summary=[]
    with (out/'lines.jsonl').open('w',encoding='utf8') as fh:
        for page,txt in enumerate(pp,1):
            lines=[(i,norm(s)) for i,s in enumerate(txt.splitlines(),1) if s.strip()]
            cues=[]
            for i,s in lines:
                labels=[]
                if re.search(r'figure|fig\.|table|图\s*\d|表\s*\d',s,re.I):labels.append('figure/table')
                if re.search(r'limitation|uncertain|confound|caution|bias|局限|限制|偏倚|不确定',s,re.I):labels.append('scope')
                if re.search(r'method|protocol|sample|cohort|方法|实验设计|样本',s,re.I):labels.append('methods')
                if re.search(r'\d',s):labels.append('number')
                fh.write(json.dumps(dict(page=page,line=i,text=s,cues=labels),ensure_ascii=False)+'\n')
                if labels and labels!=['number']:cues.append([i,labels,s[:120]])
            summary.append(dict(page=page,lines=len(lines),heading=lines[0][1][:130] if lines else '',needs_visual_read=len(norm(txt))<40,cues=cues[:15]))
    dump(out/'index.json',dict(paper=path.name,sha256=sha(path),pages=summary))
    return len(pp)

number=re.compile(r'(?<![\d.])(?:[<>≤≥]=?\s*)?[+-]?(?:\d+(?:\.\d+)?|\.\d+)(?:[eE][+-]?\d+)?(?:\s*[%‰])?(?!\d)')
def nums(s):
    return [re.sub(r'\s+','',m.group()) for m in number.finditer(norm(s))]
def fields(shapes,prefix=''):
    for sh in shapes:
        label=prefix+str(sh['id'])
        if sh.get('text'):yield label+'.text',sh['text']
        for i,row in enumerate(sh.get('table',[]),1):
            for j,val in enumerate(row,1):yield f'{label}.R{i}C{j}',str(val)
        data=sh.get('data',{})
        for key,series in data.get('series',{}).items():
            for cat,val in zip(data['categories'],series):
                if val is not None:yield label+'.chart['+key+','+cat+']',str(val)
        if sh.get('children'):yield from fields(sh['children'],label+'/')
def mm(t):
    m,s=divmod(round(t),60);return f'{m:02}:{s:02}'
def audit(config,pptx,out):
    p=json.loads(config.read_text('utf-8-sig'));paper=Path(p['paper'])
    src=pages(paper)
    target=inspect(Presentation(str(pptx)))['slides']
    need(len(p['pages'])==len(target)==p['count'],'need one plan record per slide')
    need(p.get('audience') and p.get('duration',0)>0,'state audience and total seconds')
    out.mkdir(exist_ok=False,parents=True)
    script=['# 汇报讲稿','',str(p['audience'])+' · '+mm(p['duration']),'']
    t=0;ledger=[];problems=[];flags=[];used=set();parts=[]
    for n,(plan,slide) in enumerate(zip(p['pages'],target),1):
        s=plan.get('seconds')
        need(type(s) in (int,float) and math.isfinite(s) and s>=0,('seconds required',n))
        role=plan.get('role') or ''
        note=slide['notes'].strip()
        if not role or (s>0 and not note):problems.append([n,'missing role or actual notes'])
        if 'notes' in plan and norm(plan['notes'])!=norm(note):problems.append([n,'notes differ from plan'])
        limits=plan.get('limits') or ''
        if not limits:flags.append([n,'check uncertainty and scope'])
        sources=[]
        cells=dict(fields(slide['shapes']))
        seen=set()
        for ref in plan.get('refs',[]):
            j=ref['page'];quote=norm(ref['quote'])
            need(type(j)==int and 1<=j<=len(src) and quote and quote in norm(src[j-1]),('unsupported source quote',n,j))
            used.add(j);sources.append(f'p.{j} · {quote}')
            vals=ref.get('values',[])
            for val in vals:
                item=norm(val);tokens=nums(item)
                need(len(tokens)==1 and tokens[0]==item and item in nums(quote),('check token, sign, exponent, comparator or percent',n,item))
                hits=[k for k,v in cells.items() if item in nums(v)]
                if ref.get('object_ids'):
                    hits=[k for k in hits if k.split('.')[0] in {str(x) for x in ref['object_ids']}]
                if not hits:problems.append([n,item,'not in declared on-slide objects'])
                for field in hits:
                    ledger.append(dict(slide=n,object=field,value=item,page=j,quote=quote,claim=plan['claim']))
                    seen.add((field,item))
                if len(hits)>1:flags.append([n,item,'multiple matches; review group and unit',hits])
        if p.get('require_refs') and not sources:problems.append([n,'page anchor missing'])
        for field,v in cells.items():
            for item in nums(v):
                if (field,item) not in seen:flags.append([n,field,item,'unmapped number; check references and labels'])
        for label,v in [('claim',plan['claim']),('notes',note)]:
            for item in nums(v):
                if item not in {a[1] for a in seen}:flags.append([n,label,item,'verify spoken or inferred number'])
        cost=round((len(re.findall('[\u3400-\u9fff]',note))/4+len(re.findall('[A-Za-z0-9]+',note))/2.2),1)
        if s and cost>s:flags.append([n,'possible overrun; rehearse',cost,s])
        parts.append(dict(slide=n,start=t,end=t+s,role=role,title=slide['shapes'][0].get('text','') if slide['shapes'] else '',claim=plan['claim'],scope=limits,estimate_seconds=cost,refs=sources))
        script+=['## '+mm(t)+'–'+mm(t+s)+' · '+str(n)+' · '+role,'',plan['claim'],'',note,'']
        if limits:script+=['适用边界　'+str(limits),'']
        if plan.get('transition'):script+=['转场　'+plan['transition'],'']
        script+=['依据　'+str(plan['evidence'])]+['- '+x for x in sources]+['']
        t+=s
    if abs(t-p['duration'])>1e-6:problems.append(['duration drift',t,p['duration']])
    with (out/'values.csv').open('w',encoding='utf-8',newline='') as f:
        w=csv.DictWriter(f,['slide','object','value','page','quote','claim']);w.writeheader();w.writerows(ledger)
    (out/'speaker.md').write_text('\n'.join(script),'utf8')
    info=dict(paper_sha256=sha(paper),pptx_sha256=sha(pptx),duration=t,slides=parts,source_pages=len(src),cited_pages=sorted(used),
              anchored_values=len(ledger),errors=problems,manual_review=flags,limits='Text checks only. Visually inspect image-only data, source scope, signs/units, denominators and causal language. Rehearse the timing.')
    dump(out/'evidence-check.json',info)
    need(not problems,('correct evidence-check.json findings',problems[:4]))
    return len(ledger)
if __name__=='__main__':
    args=list(map(Path,sys.argv[2:]))
    if sys.argv[1]=='index':print('pages',index(*args))
    elif sys.argv[1]=='audit':print('anchors',audit(*args))
    else:raise SystemExit('index PAPER NEW_DIR | audit PLAN PPTX NEW_DIR')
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
https://github.com/zhengzihannnnnn-code/bohrium-research-skills/blob/main/present-paper-evidence-v4.md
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
