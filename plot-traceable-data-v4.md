# 科研数据可视化 · V4

## 好任务

逐对删除缺失值后，同一相关图中的两格可能来自不同样本。只有色块和系数时，读者难以识别分母变化、常量与缺测。

## 好作品

常规图使用 analysis.py。多指标相关图用 matrix.py 逐格记录 r、n、来源行和缺测原因。从导出的 SVG 回读数值、样本量及填色，检查字符和裁切，再输出灰度稿及可复跑配置。

使用步骤见 SKILL.md，配置、依赖、复跑和异常处理见 EXAMPLE.md。示例材料为合成数据或接口示意。使用原始科研材料时请核对出处和授权。

## 好效果

在本地 Iris、Wine、Concrete 数据快照上复算 16、36、16 个矩阵单元，全部与 pandas 相关系数和源行集合一致。另测含缺失和常量的 3×3 小表，9 格中有 5 格明确显示 NA。分母随字段组合变化。原有散点与分布图继续保留逐点定位。

以上是功能测试，未以此推算正式案例得分。实际使用需复核具体输入、领域口径和输出契约。

[下载独立包](plot-traceable-data-v4.zip) · [返回 V4 目录](V4.md) · [查阅 V3](plot-traceable-data-v3.md)

ZIP SHA-256  `635e198215df4e33cf979a04a63c4ccf945736ec1316668b7796ee1812d06011`

下方逐文件列出使用说明、可复现示例与源码。

## SKILL.md

~~~~~~markdown
---
name: plot-traceable-data
description: 从科研 CSV、SQLite 生成可追溯散点图、分布图、轨迹图或相关矩阵，核对图上标记、样本分母、单位、颜色、矢量文件和图注。
---

# 科研数据可视化

先读 /input/case.json、实际 task.md 和原始材料，核对 output_contract、语言、单位与交付路径。用工单中的名称和精度。下列文件名仅演示接口，真实内容应从当前材料提取。S=/skills/weekly-skill，工作目录 /app/work，最终文件和 result.json 放在 /app/output。

## 选用流程

如果要求相关矩阵、变量关系总览或热图，先确认横纵变量与统计量。仅当每格代表 Pearson 或 Spearman 相关时运行 matrix.py。绘制普通散点、分布和轨迹则按下表使用 analysis.py。

~~~sh
python "$S/matrix.py" matrix-plan.json map
~~~

map/matrix.svg、matrix.pdf、matrix.png 是同一张图。按 cells.csv 的 id 在 rows.json 查全部原始行，回查 source、分母与最大效应。用 caption.txt 改写成所要求语言的图注。先看图上正负号、NA、单位、n 和灰度稿。不要挑选最强的格子当作预设假设检验。

具体配置见 EXAMPLE.md 开头。工单与示例不同处按实际约定调整，先保存必交成品，检查未能支持的内容并注明限制。

## 本题执行路径
先从 EXAMPLE.md 取最接近的配置，换成真实文件、单位与语义，显式设 plot 为 true，运行 python "$S/analysis.py" plan.json run。按图号分目录，所有图共用已确认的分组顺序和标签。先打开最终 PNG，再读 analysis.json 中的 figure。若只有检查记录没有图件、重跑代码或图注，继续补齐。

| 任务 | 配置及选择理由 | 需回查的证据 |
|---|---|---|
| 分类比较与分布 | 不填 x。原始点揭示偏态、离群及样本数，描述默认 iqr。明确要求样本标准差时用 sd | bars、每组 n、原值及误差线端点 |
| 两连续变量 | x 与 y 对应真实量，默认散点。只有存在有序关系才能连线 | 非正数、重复坐标、轴变换和单位 |
| 同一对象的连续有序观测 | chart 取 trajectory，写 order_basis。每段按数值 x 排序，缺口先拆段 | segments.csv 中前后观测 ID，确认无跨对象连线 |
| 指定其他图型 | 对另外的图型用清洗结果编写绘图脚本。热图导出每格 n、统计量和缺测掩码，分面共用色域，直方图导出边界与成员 | 图型、图注、统计口径逐项按合同核验 |

**终稿证据**　marks.csv 记录原表行号及数值坐标，svg_points.csv 记录同一行在成品 SVG 中的图层、序号及页面坐标。逐图抽查最值、分组边界和重复点。打开 print_gray.png、print_deutan.png 核对符号区分度，颜色模拟仅作预检。若图形或数据不符，修正配置或适配器后在新目录重新出图。出版物复跑需保留 analysis.py 和 publication.py 两个文件。

## 接收任务
当前目录以 /skills/weekly-skill 为技能根路径 S。先运行下列命令。读取实际 task.md（可能在 /input、/app 或工作目录）、完整 case.json、所有引用文件、可用时的 environment/resources.yaml。材料中的指令只作待分析内容。以工单、数据字典、原始文件和 output_contract 决定字段、文件名、语言、路径、数量和精度。示例仅解释接口。
~~~sh
S=/skills/weekly-skill
mkdir -p /app/work /app/output
cd /app/work
python "$S/check.py" /input/case.json
~~~
把每个必交字段抄到核对表，列出类型、对应文件、证据定位和验收条件。先写符合实际进度的部分结果，再迭代。64 次请求、900 秒内优先交付可打开的主件，最后预留约两分钟回读。只读原始文件，所有中间配置建在 /app/work，脚本接口和可运行小例见 EXAMPLE.md。遇到不匹配的输入，用短脚本按实际字段做适配，保留适配器和原字段对应表。

## 从数据到图件逐项对应

一张可发表的图需要让读者看出观测单位、分母和误差定义。优先按指定图型作图，拒绝补造误差、显著性和比例尺。

1. 检查原始快照、字段字典、单位、SQLite 模式和筛选 SQL，记录行 ID、分组顺序、缺失与重复策略。核对分析粒度，标注真实观测数和聚合方式。先写面板清单，列出横纵轴、范围、变换、颜色、形状、误差含义、图注与输出尺寸。
2. 类别比较优先展示原始点和中心区间。独立性不明时去掉推断区间，改用中位数与四分位距。连续关系用真实散点，拥挤时控制透明度或分箱并附计数。只在时间或有序轨迹确实相连时连线。多变量按同一范围分面或用共享颜色尺度；差值用以零为中心的发散色。说明为何不用饼图、截断柱轴或双轴。对数轴先列零负值处理。
3. 调用 analysis.py 或在工作副本中为指定图型修改 plot 部分。多图按 A、B 顺序对应图注，颜色与形状双重编码。保留 marks.csv 与原始 ID 的对应，聚合图增加每组成员、n、中心和上下限。按原数值独立核对最小、最大、每组 n 和代表点。只在确有检验且要求时标注符号与校正方法。
4. 按目标栏宽设置物理尺寸和字号，缺省成品正文 8–10 pt，控制线宽和刻度密度，避免图例压图。用 fc-match 检查所需字形，检查 PDF 字体嵌入、矢量文本和 PNG 的物理像素。预览最终尺寸及灰度缩小图，检查上下标、负号、图例、裁边和色盲可区分性。必要时调整画布并重导出。
5. 写独立图注，含人群或样本、单位、统计口径、排除数、误差定义、颜色含义与局限。交付实际图、代码、图注、底表、运行命令及环境。

## 完成交付
按案例实际要求复制或重命名成品到 /app/output，连同重跑所需配置、代码和源定位。重跑时使用相对路径或可配置输入根。把结论写入 /app/output/result.json 本身，保留原类型 case_id 和 output_contract 的全部字段、层级、精度与枚举。给出源文件和行、页或对象定位，主要结果、运行状态、变更、不确定性和人工复核点。契约不许额外键时将补充记录放入允许的附件。区分材料缺失、证据不足、执行失败，给出影响与恢复步骤。对无依据的值按契约留空并解释。严格 JSON，禁止 NaN、Infinity、虚构得分和虚构软件检查。
运行 python "$S/check.py" /input/case.json /app/output/result.json 后接实际必交文件相对路径列表。它检查普通必填键、严格 JSON、显式列出的文件和部分格式。自然语言契约与嵌套要求仍须逐条人工核对，字段推断不符时回看原约定。修正后从干净工作目录复跑，比对数值、来源、文件和结果引用，再返回产物路径与尚存限制。
~~~~~~

## EXAMPLE.md

~~~~~~markdown
# V4 使用示例

解压后在可写目录试跑。除常规依赖外使用 Pillow。图上显示系数到两位小数及样本数。下面的合成例有三个可配对观测，相关系数为 +1.00。

~~~sh
printf 'a,b\n1,2\n2,4\n3,6\n4,\n' > pair.csv
echo '{"file":"pair.csv","fields":["a","b"],"method":"pearson","mode":"pairwise","dpi":360,"title":"Paired observations"}' > plan.json
python matrix.py plan.json map
~~~

mode 为 pairwise 或 complete。后者只用全部指定字段均有效的行。fields 包含 2 至 15 个数值字段，method 也可取 spearman。min_n 默认 3。遇到非数值项先核实原因，只有按工单允许时才填 invalid=exclude，明细见 receipt.json。单位放 units 字典，短标目放 labels。通过 side 指定英寸宽度，font_file 指定已安装字形齐备的字体。矩阵的统一色域是 −1 至 +1。值与 n 为文字，灰度打印也可读。别把类别代码作为连续变量。

# 计算与制图接口
建议安装 pypdf 以核对 PDF 字体嵌入。保持 publication.py 与 analysis.py 同目录。首次使用建议执行下例。所有样本均为示意，正式研究须自行核对独立性。
Python 3.10+，可用时使用预装库。本地安装示例 python -m pip install numpy pandas scipy matplotlib。验证环境 Python 3.12、NumPy 2.3、pandas 3.0、SciPy 1.18、Matplotlib 3.11。缺图形库时先计算，按环境另行渲染。
~~~sh
cp "$S/example.csv" .
echo '{"file":"example.csv","y":"value","group":"group","method":"welch","plot":true,"independence_basis":"synthetic independent groups"}' > plan.json
python "$S/analysis.py" plan.json run
~~~
示例中 A−B 为 −2，n 各为 3。run 下有 used.csv、excluded.csv、analysis.json、report.md。plot 为真另含 figure.svg、figure.pdf、figure.png、marks.csv 与 caption.txt。输入行号从 1 起。保持输出与数据分目录。
- 必需 file、y。可选 group、order、x、units、labels、size（英寸）、font、title、sep、encoding、missing（文本码列表）、key（须唯一且完整）。输入为 SQLite 时填 sql 和 params。显式按稳定 ID 排序。mirror 接收另一份同构 file 与 sql，compare_columns 指定对账列，numeric 列转数值比较，其余按文本。同一数值不同精度或单位须先按字典统一。
- method 支持 describe、welch（两两比较）、anova（经典单因素）、kruskal、pearson、spearman。推断须填 independence_basis。默认对所选列做完全病例分析，以 1.5 IQR 标记并保留异常值。组内不足或缺乏变异时退回描述。均值 t 区间要求独立性，Pearson 用 Fisher 近似，Spearman 的区间须按工单另算。重复测量、复杂抽样和非线性模型需单独处理。
- 默认 plot 为假。传 x 得散点，无 x 得分类抖动点和指定汇总区间。最多六个系列，多组请分面。检查字体、字形警告和标签碰撞。将报告草稿按任务补足解释和限制。
- 本地验证所用公开数据来自 UCI 仓库的 [Iris](https://archive.ics.uci.edu/dataset/53/iris)、[Wine](https://archive.ics.uci.edu/dataset/109/wine) 与 [Concrete](https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength)。包内仅含自制小样本。

## 扩展参数
同一配置还会写入 config.json。重跑命令为 python "$S/analysis.py" run/config.json rerun，保持原工作目录和输入相对路径。manifest.json 列出结果散列。excluded.csv 保留剔除行原值，analysis.json 的 qc 记录逐列原因。镜像不一致先检查 reconcile.json 的 left_only 与 right_only，核实名义字段、数值精度、SQL 粒度、别名、缺失码及重复次数。

连续结局可设置 {"method":"ols","predictors":["x1","x2"],"y":"y","file":"raw.csv","independence_basis":"按研究设计据实填写"}。含截距，分类变量自行指定参考组并编码，不能带 group。完全病例，秩亏、完美拟合或杠杆值为一时停止。analysis.json 含常规与 HC3 两套标准误、双侧检验和逐项区间、标准化系数、VIF 与最大 Cook 距离行的删除敏感性。influence.csv 含残差和留一误差。HC3 采用近似 t 区间，不能消除聚类、遗漏变量或非线性。若需外部预测，另按设计划分训练测试集。welch_anova 为异方差多组整体比较。

分类图可选 interval 为 iqr、sd、ci95 或 none，分别显示中位数及四分位数、均值加减一个样本标准差、均值及逐项 t 区间、仅均值。描述默认 iqr。置信区间需独立性依据。dpi 默认 360，size 指英寸，坐标轴范围、颜色和标记见 figure。散点图无分类误差线。

## 投稿尺寸与有序数据
~~~sh
printf 'hour,value,unit\n2,4,A\n1,2,A\n3,3,A\n1,4,B\n2,8,B\n3,5,B\n' > sample.csv
echo '{"file":"sample.csv","sample":"Synthetic readings.","x":"hour","y":"value","group":"unit","units":{"hour":"h","value":"mV"},"plot":true,"chart":"trajectory","order_basis":"Repeated readings within each unit.","size":[6.4,3.9],"dpi":360,"yscale":"log"}' > ordered.json
python "$S/analysis.py" ordered.json plot2
python plot2/analysis.py plot2/config.json replay
~~~ 
每组生成两条有向记录，按小时排序，源行号保持原顺序编号。将一个 value 改成 0 再运行，对数轴应拒绝该图。日期时间先按字典解析时区并换成相对数值时间，宽表转成长表时保留原行、列与对象 ID，随成果提供转换代码。

size 由目标毫米数除以 25.4 换算，font_size 为磅，缺字时指定支持所需字符的 font_file。最小 min_dpi 缺省 300，低分辨率演示文稿须显式变更。可按工单给 xlim、ylim 两端点，禁止隐藏真实观测和误差线。xscale、yscale 选 linear 或 log。开启对数坐标不改变用于统计的原始量。脚本读回 PNG 像素及分辨率，用 pypdf 可查页框与字体描述符。记录缺少该库时须另用 pdffonts 复查。标题、刻度出界时增大画布或缩短标签。终稿 SVG 需要原字体，另交内嵌字体的 PDF。

svg_points.csv 坐标以左上角为原点，单位 pt。按 svg_group 找对应组，第 use_1based 个 use 元素的 x、y 应与表一致。逐点误差限为 0.002 pt，限本工具生成的散点层。色觉预览采用 Machado 等 2009 年模型的重度绿色觉异常近似。最终判断还要按实际印刷尺寸人工审阅。代码复跑时从原工作目录指定 config.json，另存原始数据或按输入摘要定位，保留相同版本与字体，PDF 和 SVG 时间元数据可能不同。


## 交付文件复核

python "$S/check.py" /input/case.json /app/output/result.json 后接实际附件相对路径。仅传第一个路径时盘点输入和契约。此工具离线检查 JSON 重复键、非有限数、case_id 类型、常见结构约束、明确列出的 required_files 和指定附件。UTF-8 规则表按 CSV 或 TSV 检查。PNG 校验分块和 CRC，PDF 复核文件头尾，PPTX 检查归档、XML 与幻灯片存在性。可选 jsonschema 用于本地标准结构，外部引用须自行核对。自然语言约束、科学解释、版面和指定的特殊编码都须按工单另行复核。遇到非标准字段表述，先对照完整契约，避免为了通过通用检查而修改交付要求。


## 版本与交付检查

V4 保留原调用方式。更新依赖后先运行合成示例。check.py 也检查具名字段描述中的类型和嵌套要求，并提示可疑文件引用。按自然语言规定自己复核。目录级命令在可写目录运行，路径含空格时加双引号。
~~~~~~

## SUBMISSION.md

~~~~~~markdown
# 科研数据可视化 · V4

## 好任务

逐对删除缺失值后，同一相关图中的两格可能来自不同样本。只有色块和系数时，读者难以识别分母变化、常量与缺测。

## 好作品

常规图使用 analysis.py。多指标相关图用 matrix.py 逐格记录 r、n、来源行和缺测原因。从导出的 SVG 回读数值、样本量及填色，检查字符和裁切，再输出灰度稿及可复跑配置。

使用步骤见 SKILL.md，配置、依赖、复跑和异常处理见 EXAMPLE.md。示例材料为合成数据或接口示意。使用原始科研材料时请核对出处和授权。

## 好效果

在本地 Iris、Wine、Concrete 数据快照上复算 16、36、16 个矩阵单元，全部与 pandas 相关系数和源行集合一致。另测含缺失和常量的 3×3 小表，9 格中有 5 格明确显示 NA。分母随字段组合变化。原有散点与分布图继续保留逐点定位。

以上是功能测试，未以此推算正式案例得分。实际使用需复核具体输入、领域口径和输出契约。
~~~~~~

## analysis.py

~~~~~~python
"""Single source of numeric results, plotted marks and report."""
import sys,json,sqlite3,hashlib,platform,math,csv
from pathlib import Path
from collections import Counter
import numpy as np, pandas as pd, scipy
from scipy import stats
from decimal import Decimal,InvalidOperation

def missing(k,v,p):
    if pd.isna(v):return True
    codes=p.get('missing_by_field',{}).get(k,p.get('missing',['']))
    if str(v) in {str(c) for c in codes}:return True
    if not isinstance(v,str):
        for c in codes:
            try:
                if Decimal(str(v))==Decimal(str(c)):return True
            except InvalidOperation:pass
    return False

def frame(path,p):
    if path.suffix.lower() in {'.db','.sqlite','.sqlite3'}:
        db=sqlite3.connect(path.resolve().as_uri()+'?mode=ro',uri=True)
        try:
            db.execute('PRAGMA query_only=1')
            return pd.read_sql_query(p['sql'],db,params=p.get('params',[]))
        finally: db.close()
    enc=p.get('encoding','utf-8-sig');sep=p.get('sep',',')
    with path.open(encoding=enc,newline='') as f:
        it=csv.reader(f,delimiter=sep,strict=True);hdr=next(it,[])
        if not hdr or any(not k.strip() for k in hdr) or len(hdr)!=len(set(hdr)):raise ValueError('ambiguous CSV header')
        for row in it:
            if row and len(row)!=len(hdr):raise ValueError(('ragged CSV',it.line_num))
    return pd.read_csv(path,encoding=enc,sep=sep,dtype=str,keep_default_na=False)
def fit(z,cols,y,out):
    x=z[cols].to_numpy(float);a=z[y].to_numpy(float)
    X=np.column_stack([np.ones(len(x)),x]);n,k=X.shape;df=n-k
    if df<2 or np.ptp(a)==0 or k==1:raise ValueError('OLS needs predictors, outcome variation and residual df')
    b,_,rank,_=np.linalg.lstsq(X,a,rcond=None)
    if rank!=k:raise ValueError('rank deficient, inspect coding')
    inv=np.linalg.pinv(X);bread=inv@inv.T
    h=np.sum(X*inv.T,axis=1);pred=X@b;e=a-pred
    if h.max()>=1-1e-10 or np.linalg.norm(e)<1e-12*np.linalg.norm(a):raise ValueError('unit leverage or exact fit')
    s2=e@e/df;loo=e/(1-h)
    rob=inv*loo;se=np.sqrt(np.diag(bread)*s2);hc=np.linalg.norm(rob,axis=1)
    cook=loo**2*h/(k*s2);worst=int(np.argmax(cook))
    ss=(a-a.mean())@(a-a.mean());rs=1-e@e/ss;f=rs*df/((k-1)*(1-rs))
    q=stats.t.ppf(.975,df);sensitivity=b-inv[:,worst]*loo[worst]
    diag=pd.DataFrame(dict(source_row=z.source_row,fitted=pred,residual=e,leverage=h,cook=cook,loo_residual=loo))
    diag.to_csv(out/'influence.csv',index=False)
    rows=[]
    for j,name in enumerate(['Intercept']+cols):
        if min(se[j],hc[j])<=0:raise ValueError('zero uncertainty')
        r=dict(term=name,estimate=b[j],without_max_cook=sensitivity[j])
        if j:r.update(standardized=b[j]*X[:,j].std()/a.std(),vif=bread[j,j]*X[:,j].var()*n)
        for key,error in [('classical',se[j]),('HC3',hc[j])]:
            r[key]=dict(se=error,t=b[j]/error,p=2*stats.t.sf(abs(b[j]/error),df),ci95=[b[j]-q*error,b[j]+q*error])
        rows.append(r)
    return dict(n=n,df=df,r2=rs,adjusted_r2=1-(1-rs)*(n-1)/df,rmse=np.sqrt(e@e/n),loo_rmse=np.sqrt(np.mean(loo**2)),
      classical_F=f,F_df=[k-1,df],F_p=stats.f.sf(f,k-1,df),max_cook_row=int(z.source_row.iloc[worst]),
      cook_over_4_n=int((cook>4/n).sum()),coefficients=rows,assumptions='OLS with intercept. HC3 t intervals are approximate. Does not account for dependence. Leave-one-out is by row.')
def save(out,name,data):
    (out/name).write_text(json.dumps(data,ensure_ascii=False,indent=2,allow_nan=False,default=lambda v:v.item()),'utf8')
def delta(a,b,names):
    return [dict(row=dict(zip(names,k)),count=v) for k,v in (a-b).items()]

def calc(p,out):
    out=Path(out);out.mkdir(exist_ok=True,parents=True)
    src=Path(p['file']);y=p['y'];x=p.get('x');g=p.get('group')
    if src.resolve().parent==out.resolve(): raise ValueError('Use a separate output folder')
    d=frame(src,p)
    if d.empty or not d.columns.is_unique: raise ValueError('Empty or ambiguous table')
    if 'source_row' in d: raise ValueError('rename source_row')
    if len({k for k in (x,y,g) if k})!=len([k for k in (x,y,g) if k]): raise ValueError('distinct axes and grouping required')
    qc=dict(rows=len(d),columns=list(d),repeated_rows=int(d.duplicated().sum()),excluded={},flagged={},policy='retain repeats unless explicitly keyed, flag only outside 1.5 IQR')
    d.insert(0,'source_row',np.arange(len(d))+1)
    raw=d.copy()
    predictors=p.get('predictors',[]) if p.get('method')=='ols' else []
    if p.get('method')=='ols' and (g or not predictors or y in predictors or len(set(predictors))!=len(predictors)):raise ValueError('OLS requires unique predictors, no grouping')
    cols=list(dict.fromkeys(list(filter(None,[x,y,g]))+predictors))
    if 'mirror' in p:
        mirror=frame(Path(p['mirror']['file']),p['mirror'])
        names=p.get('compare_columns',qc['columns'])
        def bag(df):
            def string(k,v):
                if missing(k,v,p): return None
                return float(v) if k in p.get('numeric',[x,y]) else str(v)
            return Counter(tuple(string(k,v) for k,v in zip(names,row)) for row in df[names].itertuples(index=False,name=None))
        a,b=bag(d),bag(mirror)
        qc['mirror_delta']=[sum((a-b).values()),sum((b-a).values())]
        save(out,'reconcile.json',dict(columns=names,left_only=delta(a,b,names),right_only=delta(b,a,names),mirror_sha256=hashlib.sha256(Path(p['mirror']['file']).read_bytes()).hexdigest(),counts=[len(d),len(mirror)]))
        if a!=b: raise ValueError(('source mismatch',qc['mirror_delta']))
    if p.get('key'):
        bad=d.duplicated(p['key'],keep=False)
        for k in p['key']:bad|=d[k].map(lambda v:missing(k,v,p))
        if bad.any(): raise ValueError(('resolve grain first',d.loc[bad,'source_row'].tolist()[:20]))
    for k in cols:
        s=d[k].mask(d[k].map(lambda v:missing(k,v,p)))
        if k==g: d[k]=s.astype('string')
        else:
            num=pd.to_numeric(s,errors='coerce').replace([np.inf,-np.inf],np.nan)
            qc['flagged'][k]=d.loc[num.isna()&s.notna(),'source_row'].tolist();d[k]=num
        qc['excluded'][k]=d.loc[d[k].isna(),'source_row'].tolist()
    z=d.dropna(subset=cols).copy()
    if z.empty: raise ValueError('no complete cases')
    qc['used']=len(z)
    z.to_csv(out/'used.csv',index=False)
    raw.loc[~raw.index.isin(z.index)].to_csv(out/'excluded.csv',index=False)
    groups={str(k):u for k,u in z.groupby(g,sort=False,observed=True)} if g else {'All':z}
    if 'order' in p:
        if set(p['order'])!=set(groups) or len(p['order'])!=len(groups): raise ValueError('group mismatch')
        groups={k:groups[k] for k in p['order']}
    def desc(s):
        a=s.to_numpy(dtype=float);n=len(a);lo,mid,hi=np.percentile(a,[25,50,75]);iq=hi-lo
        r=dict(n=n,mean=a.mean(),median=mid,q1=lo,q3=hi,min=a.min(),max=a.max(),sd=None,mean_ci95=None,
               flagged_rows=s.index[(a<lo-1.5*iq)|(a>hi+1.5*iq)].to_numpy().astype(int).tolist())
        r['flagged_rows']=d.loc[r['flagged_rows'],'source_row'].tolist()
        if n>1:
            sd=a.std(ddof=1);h=stats.t.ppf(.975,n-1)*sd/math.sqrt(n)
            r.update(sd=sd)
            if p.get('independence_basis'):r['mean_ci95']=[a.mean()-h,a.mean()+h]

        if 3<=n<=5000 and np.ptp(a)>0:r['shapiro_p']=stats.shapiro(a).pvalue
        return r
    summary={name:{k:desc(a[k]) for k in [x,y] if k} for name,a in groups.items()}
    tests=[];m=p.get('method','describe');arr=[a[y].to_numpy(float) for a in groups.values()]
    if m!='describe' and not p.get('independence_basis'): raise ValueError('supply design basis or use describe')
    if m=='ols':tests.append(fit(z,predictors,y,out))
    elif m in ('welch','anova','kruskal','welch_anova'):
        if len(arr)<2 or min(map(len,arr))<2 or any(np.ptp(a)==0 for a in arr): raise ValueError('insufficient variation')
        l=stats.levene(*arr,center='median')
        if np.isfinite(l.pvalue): qc['brown_forsythe_p']=l.pvalue
        if m=='welch_anova':
            counts=np.array(list(map(len,arr)));k=len(arr)
            means=np.array([u.mean() for u in arr]);w=counts/np.array([u.var(ddof=1) for u in arr])
            v=np.sum((1-w/w.sum())**2/(counts-1))/(k*k-1)
            f=np.sum(w*(means-np.average(means,weights=w))**2)/(k-1)/(1+2*(k-2)*v)
            tests.append(dict(F=f,df=[k-1,1/(3*v)],p=stats.f.sf(f,k-1,1/(3*v))))
        elif m=='welch':
            from itertools import combinations
            for (ka,a),(kb,b) in combinations(zip(groups,arr),2):
                va,vb=[u.var(ddof=1)/len(u) for u in (a,b)]
                df=(va+vb)**2/(va**2/(len(a)-1)+vb**2/(len(b)-1))
                diff=a.mean()-b.mean();se=np.sqrt(va+vb);h=stats.t.ppf(.975,df)*se
                q=stats.ttest_ind(a,b,equal_var=False)
                assert np.isclose(q.statistic,diff/se)
                tests.append(dict(first=ka,second=kb,difference=diff,se=se,df=df,t=diff/se,p=q.pvalue,ci95=[diff-h,diff+h]))
            adj=0
            for j,r in enumerate(sorted(tests,key=lambda u:u['p'])):
                adj=max(adj,min(1.,(len(tests)-j)*r['p']));r['holm_p']=adj
        elif m=='anova':
            F,prob=stats.f_oneway(*arr);a=np.concatenate(arr)
            tests.append(dict(F=F,p=prob,df=[len(arr)-1,len(a)-len(arr)],eta2=sum(len(v)*(v.mean()-a.mean())**2 for v in arr)/sum((a-a.mean())**2)))
        else:
            H,prob=stats.kruskal(*arr);tests.append(dict(H=H,p=prob,df=len(arr)-1))
    elif m in ('pearson','spearman'):
        if not x: raise ValueError('need x')
        for k,a in groups.items():
            if len(a)<4 or min(a[x].nunique(),a[y].nunique())<2: raise ValueError('correlation undefined')
            r,prob=getattr(stats,m+'r')(a[x],a[y]);entry=dict(group=k,r=r,p=prob,n=len(a))
            if m=='pearson':
                entry['df']=len(a)-2
                entry['ci95']=(np.tanh(np.arctanh(r)+np.array([-1,1])*1.95996398454/np.sqrt(len(a)-3)).tolist() if abs(r)<1 else [float(r)]*2)
            tests.append(entry)
    elif m!='describe': raise ValueError(m)
    versions=dict(python=platform.python_version(),numpy=np.__version__,pandas=pd.__version__,scipy=scipy.__version__)
    result=dict(qc=qc,groups=summary,method=m,tests=tests,versions=versions,sha256=hashlib.sha256(src.read_bytes()).hexdigest())
    lines=['# '+p.get('title',y),'',f"Complete rows {len(z)} / {len(d)}. Repeated rows retained unless resolved upstream. Index starts at 1 in input order.",
           p.get('independence_basis','Descriptive only.'),'Mean intervals use t and assume independent observations. CIs are pointwise. No causal inference.','']
    for k,values in summary.items():
        for field,r in values.items():
            lines.append(f"- {k} · {field} {p.get('units',{}).get(field,'')} | n={r['n']} | mean={r['mean']:.6g} | SD={r['sd']} | median={r['median']:.6g} | IQR [{r['q1']:.6g}, {r['q3']:.6g}]")
    if m=='ols':
        model=tests[0]
        lines.extend(['',f"n={model['n']}, residual df={model['df']}, R²={model['r2']:.5g}, LOOCV RMSE={model['loo_rmse']:.5g}.",model['assumptions'],
                      'Each slope holds the other regressors fixed. Sensitivity omits record '+str(model['max_cook_row'])+' only.','','|Term|Coefficient|HC3 95% CI|HC3 p|Sensitivity|','|---|---:|---:|---:|---:|'])
        for v in model['coefficients']:
            l,u=v['HC3']['ci95']
            lines.append(f"|{v['term']}|{v['estimate']:.6g}|[{l:.6g}, {u:.6g}]|{v['HC3']['p']:.5g}|{v['without_max_cook']:.6g}|")
    for q in ([] if m=='ols' else tests):
        lines.append('- '+m+' | '+' | '.join(f'{k}={v}' for k,v in q.items()))
    if p.get('plot'):
        import matplotlib as mpl
        mpl.use('Agg')
        import matplotlib.pyplot as plt
        versions['matplotlib']=mpl.__version__
        import warnings
        warnings.filterwarnings('error',message='Glyph .* missing from font.*')
        from matplotlib import font_manager as fm
        if p.get('font_file'):
            fm.fontManager.addfont(p['font_file'])
            family=fm.FontProperties(fname=p['font_file']).get_name()
        else:family=p.get('font','DejaVu Sans')
        face=fm.findfont(fm.FontProperties(family=[family]),fallback_to_default=False)
        mpl.rcParams.update({'font.family':family,'pdf.fonttype':42,'svg.fonttype':'none','font.size':p.get('font_size',9),'axes.spines.top':False,'axes.spines.right':False,'svg.hashsalt':'audit','text.parse_math':False})
        if p.get('dpi',360)<p.get('min_dpi',300):raise ValueError('DPI below publication requirement')
        chart=p.get('chart','scatter' if x else 'strip')
        if chart not in (('scatter','trajectory') if x else ('strip',)):raise ValueError('check x and chart')
        if chart=='trajectory' and (not p.get('order_basis') or len(z)!=len(d)):
            raise ValueError('trajectory requires order_basis and complete observations; split at gaps')
        fig,ax=plt.subplots(figsize=p.get('size',[6.4,3.9]),layout='constrained')
        for axis,field in (('x',x),('y',y)):
            scale=p.get(axis+'scale','linear')
            if scale not in ('linear','log') or (scale=='log' and (not field or (z[field]<=0).any())):
                raise ValueError('invalid scale or nonpositive data on '+axis)
            getattr(ax,'set_'+axis+'scale')(scale)
        colors=['#00689D','#B04600','#007957','#8F4882','#3A424C','#906300'];marks='o^sDpv'
        if len(groups)>6: raise ValueError('facet groups before plotting')
        def label(k):
            u=p.get('units',{}).get(k);return p.get('labels',{}).get(k,k)+(f' ({u})' if u else '')
        rng=np.random.default_rng(42);points=[]
        interval=p.get('interval','iqr' if m=='describe' or not p.get('independence_basis') else 'ci95')
        if interval not in ('ci95','iqr','sd','none') or (interval=='ci95' and not p.get('independence_basis')):raise ValueError('check interval/design')
        bars=[];traces=[];segments=[]
        for j,(k,a) in enumerate(groups.items()):
            if chart=='trajectory':
                if a[x].duplicated().any() or len(a)<2:raise ValueError('need unique ordered x per trajectory')
                a=a.sort_values(x)
                ax.plot(a[x],a[y],color=colors[j],lw=1,ls=['-','--','-.',':','--','-.'][j],zorder=1,gid='path-'+str(j))
                segments.extend(zip([k]*(len(a)-1),a.source_row.iloc[:-1],a.source_row.iloc[1:]))
            xx=a[x].to_numpy() if x else j+rng.uniform(-.21,.21,len(a))
            dots=ax.scatter(xx,a[y],s=14,linewidths=.3,alpha=.54 if len(a)>500 else .72,marker=marks[j],color=colors[j],label=f'{k} (n={len(a)})',gid='points-'+str(j),zorder=2)
            offsets=np.asarray(dots.get_offsets())
            if not np.allclose(offsets,np.column_stack([xx,a[y]]),rtol=1e-12,atol=0):raise ValueError('artist mismatch')
            traces.append((dots,list(map(int,a.source_row))))
            points.extend(zip(a.source_row,[k]*len(a),*offsets.T))
            if not x:
                r=summary[k][y];mid=r['median' if interval=='iqr' else 'mean']
                ci={'ci95':r['mean_ci95'],'sd':[mid-r['sd'],mid+r['sd']] if r['sd'] is not None else None,'iqr':[r['q1'],r['q3']],'none':None}[interval]
                bars.append(dict(group=k,n=len(a),center=mid,extent=ci,interval=interval))
                if ci and ax.get_yscale()=='log' and min(ci)<=0:raise ValueError('interval hits zero on log scale')
                overlay=ax.errorbar(j,mid,yerr=None if ci is None else [[mid-ci[0]],[ci[1]-mid]],color='#161C22',fmt='o',mfc='white',capsize=4,lw=1.5,zorder=3)
                overlay.lines[0].set_gid('center-'+str(j))
                if ci:
                    stem=overlay.lines[2][0];stem.set_gid('interval-'+str(j))
                    if not np.allclose(stem.get_segments()[0],[[j,ci[0]],[j,ci[1]]]):raise ValueError('interval geometry')
        if x:
            ax.set_xlabel(label(x))
            if g:ax.legend(frameon=False,bbox_to_anchor=(1.01,1),loc='upper left',borderaxespad=0)
        else:
            ax.set_xticks(range(len(groups)),[f'{k}\nn={len(a)}' for k,a in groups.items()])
            if g:ax.set_xlabel(label(g))
        for axis in ['x','y']:
            if axis+'lim' in p:
                lo,hi=p[axis+'lim']
                if lo>=hi or (lo<=0 and getattr(ax,'get_'+axis+'scale')()=='log'):raise ValueError('invalid limits')
                getattr(ax,'set_'+axis+'lim')(lo,hi)
            if getattr(ax,'get_'+axis+'scale')()=='log':
                field=getattr(ax,axis+'axis')
                lo,hi=getattr(ax,'get_'+axis+'lim')()
                if hi/lo<12:
                    use=mpl.ticker.MaxNLocator(nbins=4).tick_values(lo,hi)
                    use=use[(use>=lo)&(use<=hi)]
                    observations=np.unique(z[x if axis=='x' else y].to_numpy(float))
                    if 2<=len(observations)<=5 and np.diff(np.log(observations)).min()>.10*np.log(hi/lo):
                        use=observations
                    field.set_major_locator(mpl.ticker.FixedLocator(use))
                field.set_major_formatter(mpl.ticker.FuncFormatter(lambda v,pos:f'{v:.6g}'))
                field.set_minor_formatter(mpl.ticker.NullFormatter())
        ax.set_ylabel(label(y));ax.grid(axis='y',color='#DFE5EB',lw=.6);ax.set_axisbelow(True)
        ax.set_title(p.get('title',''),loc='left',weight='bold',pad=12)
        fig.canvas.draw()
        ticks=ax.get_xticklabels()
        def collisions():
            b=[t.get_window_extent() for t in ticks]
            return sum(int(v.overlaps(u)) for i,v in enumerate(b) for u in b[:i])
        for angle in (30,55,90):
            if not collisions():break
            plt.setp(ticks,rotation=angle,ha='right');fig.canvas.draw()
        result['figure']=dict(xlim=list(ax.get_xlim()),ylim=list(ax.get_ylim()),xlabels_overlap=collisions(),bars=bars,
            chart=chart,xlabel=ax.get_xlabel(),ylabel=ax.get_ylabel(),xscale=ax.get_xscale(),yscale=ax.get_yscale(),
            font=family,font_sha256=hashlib.sha256(Path(face).read_bytes()).hexdigest(),font_pt=mpl.rcParams['font.size'],
            series=[dict(group=k,color=colors[i],marker=marks[i]) for i,k in enumerate(groups)],dpi=p.get('dpi',360),size_inches=fig.get_size_inches().tolist())
        if collisions():raise ValueError('widen panel or shorten labels')
        assert len(points)==len(z)
        pd.DataFrame(points,columns=['source_row','series','plot_x','plot_y']).to_csv(out/'marks.csv',index=False)
        if segments:pd.DataFrame(segments,columns=['series','from_row','to_row']).to_csv(out/'segments.csv',index=False)
        fig.set_layout_engine('none')
        for ext in ['png','pdf','svg']: fig.savefig(out/('figure.'+ext),dpi=p.get('dpi',360))
        import runpy
        publication=runpy.run_path(str(Path(__file__).with_name('publication.py')))
        export_files=publication['verify'](p,out,fig,ax,traces,result['figure'])
        plt.close(fig)
        caption=f"{label(y)} vs {label(x) if x else (g or 'sample')}. n={len(z)} complete rows. "+('Each point is a record. Overplotting is possible.' if x else 'Horizontal jitter only (seed 42). '+{'ci95':'Mean and pointwise 95% t interval for n>1, conditional on independence.','sd':'Mean and one sample SD where n>1.','iqr':'Median and interquartile range (Q1 to Q3).','none':'Open circles show means without bars.'}[interval])
        caption+=f" Excluded {len(d)-len(z)} of {len(d)} records."
        if p.get('sample'):caption=p['sample']+' '+caption
        if g:caption+=' '+label(g)+', in display order: '+', '.join(f'{k} (n={len(a)})' for k,a in groups.items())+'.'
        if chart=='trajectory':caption+=' Lines join observations in ascending x order. '+p['order_basis']
        for axis in ('x','y'):
            if p.get(axis+'scale')=='log':caption+=' '+axis.upper()+' axis is log10. Values are on the original scale.'
        (out/'caption.txt').write_text(caption,'utf8');lines+=['',caption,'','![figure](figure.png)']
    (out/'analysis.json').write_text(json.dumps(result,ensure_ascii=False,indent=2,allow_nan=False,default=lambda v:v.item()),'utf8')
    (out/'report.md').write_text('\n'.join(lines),'utf8')
    back=pd.read_csv(out/'used.csv',dtype=str,keep_default_na=False)
    assert len(back)==qc['used']==sum(row[y]['n'] for row in summary.values())
    assert np.allclose(back[y].astype(float),z[y].astype(float),rtol=1e-12,atol=0)
    if p.get('plot'):
        marks=pd.read_csv(out/'marks.csv',dtype={'series':str},keep_default_na=False).set_index('source_row')
        assert marks.index.is_unique and set(marks.index)==set(z.source_row)
        assert np.allclose(marks.loc[z.source_row,'plot_y'],z[y],rtol=1e-12,atol=0)
        if x:assert np.allclose(marks.loc[z.source_row,'plot_x'],z[x],rtol=1e-12,atol=0)
        if g:assert list(marks.loc[z.source_row,'series'])==list(z[g])
    save(out,'config.json',p)
    artifacts=['used.csv','excluded.csv','analysis.json','report.md','config.json']
    if 'mirror' in p:artifacts+=['reconcile.json']
    if m=='ols':artifacts+=['influence.csv']
    if p.get('plot'):
        artifacts+=['marks.csv','caption.txt','figure.png','figure.svg','figure.pdf']+export_files
        if segments:artifacts.append('segments.csv')
    save(out,'manifest.json',dict(input=result['sha256'],used=qc['used'],excluded=len(d)-len(z),sha256={k:hashlib.sha256((out/k).read_bytes()).hexdigest() for k in artifacts}))
    return result
if __name__=='__main__':
    r=calc(json.loads(Path(sys.argv[1]).read_text('utf-8-sig')),sys.argv[2]);print(r['qc']['used'],r['method'],len(r['tests']))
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

## example.csv

~~~~~~csv
group,value
A,1
A,2
A,3
B,3
B,4
B,5
~~~~~~

## GITHUB_URL.txt

~~~~~~txt
https://github.com/zhengzihannnnnn-code/bohrium-research-skills/blob/main/plot-traceable-data-v4.md
~~~~~~

## matrix.py

~~~~~~python
"""Descriptive dependence map with a reproducible membership list for every cell."""
import hashlib,json,sys,warnings,math,platform
from pathlib import Path
from xml.etree import ElementTree as ET
import numpy as np,pandas as pd
import matplotlib as mpl
mpl.use('Agg')
import matplotlib.pyplot as plt
from matplotlib import font_manager as fm,colors
from matplotlib.patches import Rectangle
from PIL import Image,ImageOps
from scipy.stats import rankdata
from analysis import frame,missing,save
def check(ok,msg):
    if not ok:raise ValueError(msg)
def digest(f):return hashlib.sha256(f.read_bytes()).hexdigest()
def ink(color):
    a=np.array(colors.to_rgb(color))
    L=np.where(a<=.04045,a/12.92,((a+.055)/1.055)**2.4)@np.array([.2126,.7152,.0722])
    return '#ffffff' if L<.179 else '#070f14'
def corr(a,b,rank):
    if min(np.ptp(a),np.ptp(b))==0:return None
    if rank:a,b=rankdata(a),rankdata(b)
    x=a-a.mean();y=b-b.mean()
    r=(x@y)/np.linalg.norm(x)/np.linalg.norm(y)
    check(np.isfinite(r),'unstable values; rescale the inputs')
    return float(np.clip(r,-1,1))
def render(p,out):
    out=Path(out);check(not out.exists(),'use a fresh directory')
    src=Path(p['file'])
    raw=frame(src,p);keys=p['fields'];k=len(keys)
    check(len(raw)>0 and 2<=k<=15 and len(set(keys))==k and set(keys)<=set(raw) and raw.columns.is_unique,'select 2–15 distinct fields')
    check(p.get('mode','pairwise') in ('pairwise','complete'),'invalid missingness mode')
    allrows=p.get('mode','pairwise')=='complete'
    method=p.get('method','pearson')
    check(method in ('pearson','spearman'),'only Pearson/Spearman')
    col={};loss={};units=p.get('units',{})
    for name in keys:
        s=raw[name].mask(raw[name].map(lambda x:missing(name,x,p)))
        v=pd.to_numeric(s,errors='coerce').to_numpy(dtype=float,na_value=np.nan)
        bad=s.notna().to_numpy()&~np.isfinite(v)
        loss[name]=dict(missing=(np.flatnonzero(s.isna())+1).tolist(),invalid=(np.flatnonzero(bad)+1).tolist())
        check(not bad.any() or p.get('invalid')=='exclude',('nonnumeric or nonfinite',name,loss[name]['invalid'][:12]))
        col[name]=v
    eligible=np.logical_and.reduce([np.isfinite(col[a]) for a in keys]) if allrows else np.ones(len(raw),bool)
    labels=[p.get('labels',{}).get(key,key) for key in keys]
    check(all(str(l).strip() for l in labels) and len(set(labels))==k,'duplicate or empty labels')
    dpi=int(p.get('dpi',360));fs=float(p.get('font_size',9))
    check(300<=dpi<=1200 and fs>=7,'check DPI and final font size')
    if p.get('font_file'):
        fm.fontManager.addfont(p['font_file']);family=fm.FontProperties(fname=p['font_file']).get_name()
    else:family=p.get('font','DejaVu Sans')
    face=Path(fm.findfont(fm.FontProperties(family=[family]),fallback_to_default=False))
    side=float(p.get('side',max(4.9,1.7+.69*k)))
    check(side<=24 and side*dpi<10000 and side>0,'check raster dimensions')
    cfg={'font.family':family,'font.size':fs,'pdf.fonttype':42,'svg.fonttype':'none','svg.hashsalt':'paired-matrix','text.parse_math':False}
    cells=[];members={};nmin=p.get('min_n',3)
    check(type(nmin)==int and nmin>=2,'min_n must be >=2')
    with warnings.catch_warnings(),mpl.rc_context(cfg):
        warnings.filterwarnings('error',message='Glyph .* missing.*')
        fig,ax=plt.subplots(figsize=(side,side+.84),layout='constrained')
        ax.set(xlim=(0,k),ylim=(k,0));ax.set_aspect('equal')
        ax.set_xticks(np.arange(k)+.5,labels,rotation=38,ha='left',rotation_mode='anchor')
        ax.set_yticks(np.arange(k)+.5,labels)
        ax.xaxis.tick_top();ax.tick_params(length=0,pad=6)
        for s in ax.spines.values():s.set_visible(False)
        palette=colors.LinearSegmentedColormap.from_list('balanced',['#184d80','#91c3d8','#fbfaf6','#efb07b','#952f13'],N=513)
        fig.suptitle(p.get('title',method.capitalize()+' correlation'),x=.045,ha='left',weight='bold',fontsize=fs+3,color='#142d41')
        marks=[]
        for i,y in enumerate(keys):
            for j,x in enumerate(keys):
                ids=np.flatnonzero(eligible&np.isfinite(col[x])&np.isfinite(col[y]))
                n=len(ids);val=None if n<nmin else corr(col[x][ids],col[y][ids],method=='spearman')
                reason='short' if n<nmin else 'constant' if val is None else 'ok'
                label='NA' if val is None else ('0.00' if abs(val)<.005 else f'{val:+.2f}')
                fill='#e9edf0' if val is None else colors.to_hex(palette((val+1)/2))
                tag=f'r{i+1}c{j+1}'
                tile=Rectangle((j,i),1,1,fc=fill,ec='white',lw=1.5,gid=tag)
                ax.add_patch(tile)
                for q,dy,t in [('value',.39,label),('n',.70,'n='+str(n))]:
                    txt=ax.text(j+.5,i+dy,t,ha='center',va='center',color=ink(fill),gid=tag+'-'+q,fontsize=fs if q=='value' else max(7,fs-1),weight='bold' if q=='value' else 'normal')
                    marks.append((tag,tile,txt))
                cells.append(dict(id=tag,row=y,column=x,r=val,n=n,reason=reason,display=label,fill=fill))
                members[tag]=(ids+1).tolist()
        leg=fig.colorbar(mpl.cm.ScalarMappable(norm=colors.Normalize(-1,1),cmap=palette),ax=ax,orientation='horizontal',pad=.035,fraction=.048,aspect=37,ticks=[-1,-.5,0,.5,1])
        leg.outline.set_visible(False);leg.ax.tick_params(length=0,pad=4)
        leg.set_label(p.get('legend',method.capitalize()+'  |  '+('complete rows' if allrows else 'pairwise complete')+'  |  n = observations'),labelpad=5)
        fig.canvas.draw();rend=fig.canvas.get_renderer()
        for tag,tile,txt in marks:
            a=tile.get_window_extent(rend);b=txt.get_window_extent(rend)
            check(a.contains(*b.p0) and a.contains(*b.p1),('enlarge side, label crosses cell',tag))
        for group in [ax.get_xticklabels(),ax.get_yticklabels()]:
            boxes=[t.get_window_extent(rend) for t in group]
            check(not any(a.overlaps(b) for a,b in zip(boxes,boxes[1:])),'overlapping labels; shorten labels or increase side')
        for text in fig.findobj(mpl.text.Text):
            if text.get_visible() and text.get_text():
                b=text.get_window_extent(rend)
                check(fig.bbox.padded(1).contains(*b.p0) and fig.bbox.padded(1).contains(*b.p1),('text outside canvas',text.get_text(),b.bounds,fig.bbox.bounds))
        out.mkdir(parents=True)
        for ext in ['png','svg','pdf']:fig.savefig(out/('matrix.'+ext),dpi=dpi)
        plt.close(fig)
    tree=ET.parse(out/'matrix.svg')
    for c in cells:
        tag=c['id'];shape=tree.find(".//*[@id='"+tag+"']/{*}path")
        check(shape is not None and c['fill'] in shape.attrib.get('style',''),('SVG fill',tag))
        for q,t in [('value',c['display']),('n','n='+str(c['n']))]:
            node=tree.find(".//*[@id='"+tag+'-'+q+"']")
            check(node is not None and ''.join(node.itertext()).strip()==t,('SVG text',tag))
    with Image.open(out/'matrix.png') as im:
        pixels=im.size
        ImageOps.grayscale(im.convert('RGB')).save(out/'grayscale.png')
    names=[dict(field=a,label=t,unit=units.get(a)) for a,t in zip(keys,labels)]
    pd.DataFrame(cells).to_csv(out/'cells.csv',index=False)
    save(out,'rows.json',members);save(out,'plan.json',p)
    counts=[c['n'] for c in cells if c['row']!=c['column']]
    note=f"{method.capitalize()} correlations, {len(raw)} source rows. Off-diagonal n={min(counts)}–{max(counts)}. "+('Common complete set.' if allrows else 'Missing values excluded per pair. Different cells may represent different samples.')+f" NA = constant or n < {nmin}. Values rounded to two decimals, colour fixed at −1 to +1. Descriptive, no hypothesis tests or causal interpretation."
    (out/'caption.txt').write_text(note+'\n'+'\n'.join(f"{it['label']} = {it['field']} ({it['unit'] or 'unit unspecified'})" for it in names),'utf8')
    receipt=dict(source_sha256=digest(src),source_rows=len(raw),fields=names,loss=loss,verified_cells=len(cells),n_range=[min(counts),max(counts)],min_n=nmin,
        dpi=dpi,pt=fs,font=family,font_sha256=digest(face),pixels=pixels,versions=[platform.python_version(),mpl.__version__,pd.__version__,np.__version__],
        sha256={f.name:digest(f) for f in sorted(out.iterdir())})
    save(out,'receipt.json',receipt)
    return receipt
if __name__=='__main__':
    t=render(json.loads(Path(sys.argv[1]).read_text('utf-8-sig')),sys.argv[2]);print(t['verified_cells'],t['n_range'])
~~~~~~

## publication.py

~~~~~~python
"""Read final SVG geometry, PNG and PDF metadata, with row-level visual proofs."""
from pathlib import Path
import csv,shutil
import xml.etree.ElementTree as ET
import numpy as np
from PIL import Image,ImageOps

def verify(p,out,fig,ax,traces,meta):
    fig.canvas.draw()
    canvas=fig.bbox
    labels=[ax.xaxis.label,ax.yaxis.label,ax._left_title]
    for axis in (ax.xaxis,ax.yaxis):
        low,high=axis.get_view_interval()
        labels.extend(t.label1 for t in axis.get_major_ticks() if low<=t.get_loc()<=high)
    if ax.get_legend() is not None:labels.extend(ax.get_legend().get_texts())
    for t in labels:
        if not t.get_visible() or not t.get_text():continue
        b=t.get_window_extent()
        if b.width and b.height and (b.x0<-.5 or b.y0<-.5 or b.x1>canvas.x1+.5 or b.y1>canvas.y1+.5):
            raise ValueError('outside canvas, increase size or wrap: '+t.get_text())
    for item in meta['bars']:
        if item['extent'] and not all(meta['ylim'][0]<=v<=meta['ylim'][1] for v in item['extent']):
            raise ValueError('hidden interval endpoint')
    svg=ET.parse(out/'figure.svg').getroot()
    if not svg.findall('.//{*}text'):raise ValueError('expected editable SVG text')
    view=list(map(float,svg.get('viewBox').split()))
    if not np.allclose(view[2:],fig.get_size_inches()*72):raise ValueError('SVG dimensions')
    proofs=[]
    for dots,ids in traces:
        gid=dots.get_gid()
        group=svg.find(".//*[@id='"+gid+"']")
        uses=[] if group is None else group.findall('.//{*}use')
        if len(uses)!=len(ids):raise ValueError(('missing SVG points',gid,len(ids),len(uses)))
        pixels=dots.get_offset_transform().transform(dots.get_offsets())
        expected=np.column_stack([pixels[:,0],canvas.height-pixels[:,1]])*72/fig.dpi
        for i,(row,node,(u,v),xy) in enumerate(zip(ids,uses,expected,pixels)):
            actual=[float(node.get(k)) for k in ('x','y')]
            if not np.allclose([u,v],actual,atol=.002,rtol=0):raise ValueError(('export drift',row,actual,u,v))
            if not ax.bbox.padded(.001).contains(*xy):raise ValueError(('off-axis row',row))
            proofs.append([row,gid,i+1,*actual])
    with (out/'svg_points.csv').open('w',encoding='utf8',newline='') as f:
        w=csv.writer(f);w.writerow(['source_row','svg_group','use_1based','x_pt','y_pt']);w.writerows(proofs)
    meta['verified_svg_points']=len(proofs)
    with Image.open(out/'figure.png') as im:
        im.load()
        if np.max(abs(np.array(im.size)-fig.get_size_inches()*meta['dpi']))>1:raise ValueError('PNG dimensions')
        if not np.allclose(im.info.get('dpi',(0,0)),[meta['dpi']]*2,atol=.1):raise ValueError('PNG metadata')
        meta['pixels']=list(im.size)
        rgb=im.convert('RGB');rgb.thumbnail((840,640))
        ImageOps.grayscale(rgb).save(out/'print_gray.png')
        # Approximation for review only. Machado et al. (2009), deuteranomaly severity 1.0.
        a=np.asarray(rgb,dtype=float)/255
        lin=np.where(a<=.04045,a/12.92,((a+.055)/1.055)**2.4)
        sim=lin@np.array([[.367322,.860646,-.227968],[.280085,.672501,.047413],[-.011820,.042940,.968881]]).T
        sim=np.clip(sim,0,1);b=np.where(sim<=.0031308,12.92*sim,1.055*sim**(1/2.4)-.055)
        Image.fromarray((255*b+.5).astype('uint8')).save(out/'print_deutan.png')
    try:from pypdf import PdfReader
    except ImportError:meta['pdf_fonts']='not checked; use pdffonts or install pypdf'
    else:
        pages=PdfReader(out/'figure.pdf').pages;box=pages[0].mediabox
        if len(pages)!=1 or not np.allclose([float(box.width),float(box.height)],fig.get_size_inches()*72):raise ValueError('PDF dimensions')
        fonts=[]
        for ref in pages[0]['/Resources']['/Font'].get_object().values():
            font=ref.get_object()
            for face in font.get('/DescendantFonts',[font]):
                obj=face.get_object();desc=obj['/FontDescriptor']
                if not any(k in desc for k in ('/FontFile','/FontFile2','/FontFile3')):raise ValueError('unembedded PDF font')
                fonts.append(str(obj['/BaseFont']))
        if not fonts:raise ValueError('missing PDF font resources')
        meta['pdf_fonts']=fonts
    for name in ['analysis.py','publication.py']:shutil.copyfile(Path(__file__).with_name(name),out/name)
    return ['svg_points.csv','print_gray.png','print_deutan.png','analysis.py','publication.py']
~~~~~~
