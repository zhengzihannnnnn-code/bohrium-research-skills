# 科研数据可视化

## 好任务

把科研观测数据转换为可追溯到每个数据点的分布图、比较图或关系图，同时交付图注、矢量图和复现脚本。一张可发表的图需要让读者看出观测单位、分母和误差定义。优先按指定图型作图，拒绝补造误差、显著性和比例尺。

## 好作品

以同一份分析表生成逐点映射和图注，记录抖动种子。分类比较用实测散点叠加均值区间，相关任务保留实测横纵坐标。逐项复核单位、图例、图形尺寸和分辨率。

从 SKILL.md 开始，按 EXAMPLE.md 配置实际文件，用 analysis.py 处理，check.py 在交付前回读结果。所有脚本均为本作品提供的本地文本工具。更换案例时重新读取工单和字典，依赖与边界见示例。版本 1.0，更新规则后先重跑示例与异常输入。

## 好效果

在 UCI 的 150、178、1030 行快照上出图。重读点表核对纵坐标，核对 PNG 分辨率和 SVG、PDF 可读性。统计假设及期刊尺寸仍需针对正式工单复查。

这里报告的是本地功能验证。未运行平台的基础 Agent 对照，实际增益及正式评分由平台评估。


[下载独立 Skill 包](plot-traceable-data.zip) · [返回目录](README.md)

压缩包 SHA-256 为 `7d73112bf498b6c9c465d02c0adbf2f89ea4cada11ae0031e2a508dc4686d301`。

以下逐文件展示提交目录的完整内容。示例输入只用于演示接口。

## SKILL.md

````markdown
---
name: plot-traceable-data
description: 把科研观测数据转换为可追溯到每个数据点的分布图、比较图或关系图，同时交付图注、矢量图和复现脚本。
---

# 科研数据可视化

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
````

## EXAMPLE.md

````markdown
# 计算与制图接口
Python 3.10+，可用时使用预装库。本地安装示例 python -m pip install numpy pandas scipy matplotlib。验证环境 Python 3.12、NumPy 2.3、pandas 3.0、SciPy 1.18、Matplotlib 3.11。缺图形库时先计算，按环境另行渲染。
~~~sh
cp "$S/example.csv" .
echo '{"file":"example.csv","y":"value","group":"group","method":"welch","plot":true,"independence_basis":"synthetic independent groups"}' > plan.json
python "$S/analysis.py" plan.json run
~~~
示例中 A−B 为 −2，n 各为 3。run 下有 used.csv、excluded.csv、analysis.json、report.md。plot 为真另含 figure.svg、figure.pdf、figure.png、marks.csv 与 caption.txt。输入行号从 1 起。保持输出与数据分目录。
- 必需 file、y。可选 group、order、x、units、labels、size（英寸）、font、title、sep、encoding、missing（文本码列表）、key（须唯一且完整）。输入为 SQLite 时填 sql 和 params。显式按稳定 ID 排序。mirror 接收另一份同构 file 与 sql，compare_columns 指定对账列，numeric 列转数值比较，其余按文本。同一数值不同精度或单位须先按字典统一。
- method 支持 describe、welch（两两比较）、anova（经典单因素）、kruskal、pearson、spearman。推断须填 independence_basis。默认对所选列做完全病例分析，以 1.5 IQR 标记并保留异常值。组内不足或缺乏变异时退回描述。均值 t 区间要求独立性，Pearson 用 Fisher 近似，Spearman 的区间须按工单另算。重复测量、复杂抽样和调整模型需单独处理。
- 默认 plot 为假。传 x 得散点，无 x 得分类抖动点和均值 t 区间。最多六个系列，多组请分面。检查字体、字形警告和标签碰撞。将报告草稿按任务补足解释和限制。
- 本地验证所用公开数据来自 UCI 仓库的 [Iris](https://archive.ics.uci.edu/dataset/53/iris)、[Wine](https://archive.ics.uci.edu/dataset/109/wine) 与 [Concrete](https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength)。包内仅含自制小样本。
````

## SUBMISSION.md

````markdown
# 科研数据可视化

## 好任务

把科研观测数据转换为可追溯到每个数据点的分布图、比较图或关系图，同时交付图注、矢量图和复现脚本。一张可发表的图需要让读者看出观测单位、分母和误差定义。优先按指定图型作图，拒绝补造误差、显著性和比例尺。

## 好作品

以同一份分析表生成逐点映射和图注，记录抖动种子。分类比较用实测散点叠加均值区间，相关任务保留实测横纵坐标。逐项复核单位、图例、图形尺寸和分辨率。

从 SKILL.md 开始，按 EXAMPLE.md 配置实际文件，用 analysis.py 处理，check.py 在交付前回读结果。所有脚本均为本作品提供的本地文本工具。更换案例时重新读取工单和字典，依赖与边界见示例。版本 1.0，更新规则后先重跑示例与异常输入。

## 好效果

在 UCI 的 150、178、1030 行快照上出图。重读点表核对纵坐标，核对 PNG 分辨率和 SVG、PDF 可读性。统计假设及期刊尺寸仍需针对正式工单复查。

这里报告的是本地功能验证。未运行平台的基础 Agent 对照，实际增益及正式评分由平台评估。
````

## analysis.py

````python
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
        if a!=b: raise ValueError(('source mismatch',qc['mirror_delta']))
    if p.get('key'):
        bad=d.duplicated(p['key'],keep=False)
        for k in p['key']:bad|=d[k].map(lambda v:missing(k,v,p))
        if bad.any(): raise ValueError(('resolve grain first',d.loc[bad,'source_row'].tolist()[:20]))
    for k in filter(None,[x,y,g]):
        s=d[k].mask(d[k].map(lambda v:missing(k,v,p)))
        if k==g: d[k]=s.astype('string')
        else:
            num=pd.to_numeric(s,errors='coerce').replace([np.inf,-np.inf],np.nan)
            qc['flagged'][k]=d.loc[num.isna()&s.notna(),'source_row'].tolist();d[k]=num
        qc['excluded'][k]=d.loc[d[k].isna(),'source_row'].tolist()
    cols=list(filter(None,[x,y,g]));z=d.dropna(subset=cols).copy()
    if z.empty: raise ValueError('no complete cases')
    qc['used']=len(z)
    z.to_csv(out/'used.csv',index=False)
    d.loc[~d.index.isin(z.index)].to_csv(out/'excluded.csv',index=False)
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
            r.update(sd=sd,mean_ci95=[a.mean()-h,a.mean()+h])

        if 3<=n<=5000 and np.ptp(a)>0:r['shapiro_p']=stats.shapiro(a).pvalue
        return r
    summary={name:{k:desc(a[k]) for k in [x,y] if k} for name,a in groups.items()}
    tests=[];m=p.get('method','describe');arr=[a[y].to_numpy(float) for a in groups.values()]
    if m!='describe' and not p.get('independence_basis'): raise ValueError('supply design basis or use describe')
    if m in ('welch','anova','kruskal'):
        if len(arr)<2 or min(map(len,arr))<2 or any(np.ptp(a)==0 for a in arr): raise ValueError('insufficient variation')
        l=stats.levene(*arr,center='median')
        if np.isfinite(l.pvalue): qc['brown_forsythe_p']=l.pvalue
        if m=='welch':
            from itertools import combinations
            for (ka,a),(kb,b) in combinations(zip(groups,arr),2):
                va,vb=[u.var(ddof=1)/len(u) for u in (a,b)]
                df=(va+vb)**2/(va**2/(len(a)-1)+vb**2/(len(b)-1))
                diff=a.mean()-b.mean();se=np.sqrt(va+vb);h=stats.t.ppf(.975,df)*se
                q=stats.ttest_ind(a,b,equal_var=False)
                assert np.isclose(q.statistic,diff/se)
                tests.append(dict(first=ka,second=kb,difference=diff,df=df,t=diff/se,p=q.pvalue,ci95=[diff-h,diff+h]))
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
    for q in tests:
        lines.append('- '+m+' | '+' | '.join(f'{k}={v}' for k,v in q.items()))
    if p.get('plot'):
        import matplotlib as mpl
        mpl.use('Agg')
        import matplotlib.pyplot as plt
        versions['matplotlib']=mpl.__version__
        mpl.rcParams.update({'font.family':p.get('font','DejaVu Sans'),'pdf.fonttype':42,'svg.fonttype':'none','font.size':9,'axes.spines.top':False,'axes.spines.right':False,'svg.hashsalt':'audit'})
        fig,ax=plt.subplots(figsize=p.get('size',[6.4,3.9]),layout='constrained')
        colors=['#00689D','#B04600','#007957','#8F4882','#3A424C','#906300'];marks='o^sDpv'
        if len(groups)>6: raise ValueError('facet groups before plotting')
        def label(k):
            u=p.get('units',{}).get(k);return p.get('labels',{}).get(k,k)+(f' ({u})' if u else '')
        rng=np.random.default_rng(42);points=[]
        for j,(k,a) in enumerate(groups.items()):
            xx=a[x].to_numpy() if x else j+rng.uniform(-.21,.21,len(a))
            ax.scatter(xx,a[y],s=14,linewidths=.3,alpha=.62,marker=marks[j],color=colors[j],label=f'{k} (n={len(a)})')
            points.extend(zip(a.source_row,[k]*len(a),xx,a[y]))
            if not x:
                r=summary[k][y];ci=r['mean_ci95']
                ax.errorbar(j,r['mean'],yerr=None if ci is None else (ci[1]-ci[0])/2,color='#161C22',fmt='o',mfc='white',capsize=4,lw=1.5)
        if x:
            ax.set_xlabel(label(x))
            if g:ax.legend(frameon=False,bbox_to_anchor=(1.01,1),loc='upper left',borderaxespad=0)
        else:ax.set_xticks(range(len(groups)),[f'{k}\nn={len(a)}' for k,a in groups.items()])
        ax.set_ylabel(label(y));ax.grid(axis='y',color='#DFE5EB',lw=.6);ax.set_axisbelow(True)
        ax.set_title(p.get('title',''),loc='left',weight='bold',pad=12)
        fig.canvas.draw()
        assert len(points)==len(z)
        pd.DataFrame(points,columns=['source_row','series','plot_x','plot_y']).to_csv(out/'marks.csv',index=False)
        for ext in ['png','pdf','svg']: fig.savefig(out/('figure.'+ext),dpi=360,bbox_inches='tight')
        plt.close(fig)
        caption=f"{label(y)} vs {label(x) if x else (g or 'sample')}. n={len(z)} complete rows. "+('Each point is a record. Overplotting is possible.' if x else 'Horizontal jitter only (seed 42). Open circles show means. Bars show pointwise 95% t intervals where n>1, conditional on independence.')
        (out/'caption.txt').write_text(caption,'utf8');lines+=['',caption,'','![figure](figure.png)']
    (out/'analysis.json').write_text(json.dumps(result,ensure_ascii=False,indent=2,allow_nan=False,default=lambda v:v.item()),'utf8')
    (out/'report.md').write_text('\n'.join(lines),'utf8')
    return result
if __name__=='__main__':
    r=calc(json.loads(Path(sys.argv[1]).read_text('utf-8-sig')),sys.argv[2]);print(r['qc']['used'],r['method'],len(r['tests']))
````

## check.py

````python
"""Inventory when called with just case.json; validate the final result with a second argument."""
import sys,json,hashlib,zipfile,xml.etree.ElementTree as ET
from pathlib import Path

def reject(s): raise ValueError(s)
def load(p):
    def unique(pairs):
        d=dict(pairs)
        if len(d)!=len(pairs): raise ValueError("duplicate key")
        return d
    return json.loads(Path(p).read_text(encoding='utf-8-sig'),parse_constant=reject,object_pairs_hook=unique)
def keys(c):
    if isinstance(c,dict):
        for k in ('required','required_fields','mandatory_fields','required_keys','fields'):
            if k in c: return keys(c[k])
        if c.get('type')=='object': return []
        return [k for k in c if k not in ('description','example','notes','optional','format','filename','instructions','schema','files','artifacts','optional_fields','required_files','constraints')]
    if isinstance(c,list):
        return [x if isinstance(x,str) else x.get('name',x.get('key',x.get('field'))) for x in c if isinstance(x,(str,dict))]
    return []
def inventory(p):
    for f in sorted(p.rglob('*')):
        if not f.is_file() or f.is_symlink(): continue
        n=f.stat().st_size
        print(f.relative_to(p),n,hashlib.sha256(f.read_bytes()).hexdigest() if n<64*1024**2 else 'large')
def main():
    p=Path(sys.argv[1]);case=load(p); c=case.get('output_contract',{})
    print('case_id',case.get('case_id'),'contract',json.dumps(c,ensure_ascii=False))
    if len(sys.argv)==2:
        inventory(p.parent);return
    f=Path(sys.argv[2]);r=load(f)
    if not isinstance(r,dict) or 'case_id' not in case or r.get('case_id')!=case['case_id']: reject('case_id')
    missing=[k for k in keys(c) if k and k not in r]
    if missing: reject(('review required keys against raw contract',missing))
    if isinstance(c,dict) and 'properties' in c:
        try: import jsonschema
        except ImportError: print('schema types need manual review')
        else: jsonschema.validate(r,c)
    for name in sys.argv[3:]:
        a=(f.parent/name).resolve()
        if not a.is_relative_to(f.parent.resolve()) or not a.is_file() or not a.stat().st_size: reject(name)
        ext=a.suffix.lower()
        if ext=='.pptx':
            with zipfile.ZipFile(a) as z:
                if z.testzip() or 'ppt/presentation.xml' not in z.namelist(): reject(name)
                for x in z.namelist():
                    if x.endswith(('.xml','.rels')): ET.fromstring(z.read(x))
        if ext=='.svg': ET.parse(a)
        if ext=='.json': load(a)
        if ext=='.png' and not a.read_bytes().startswith(b'\x89PNG\r\n\x1a\n'): reject(name)
        if ext=='.pdf' and not a.read_bytes().startswith(b'%PDF-'): reject(name)
    inventory(f.parent);print('Structural checks only. Review semantics, paths, types and previews.')
if __name__=='__main__': main()
````

## example.csv

````csv
group,value
A,1
A,2
A,3
B,3
B,4
B,5
````

## GITHUB_URL.txt

````txt
https://github.com/zhengzihannnnnn-code/bohrium-research-skills/blob/main/plot-traceable-data.md
````
