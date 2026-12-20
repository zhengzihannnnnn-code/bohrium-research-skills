# 从原始记录到可复核的科研图

## 好任务

一组在第 3 天漏测，常见折线图仍会把第 1 天连到第 7 天。读者容易把这段线当作观测证据。还要能解释每个点、样本量与误差线的计算依据。

## 好作品

按数据粒度选择原始点比较、连续量散点或按计划访视的趋势图。执行 EXAMPLE.md 两个例子后替换列与排程。脚本按单位查重，输出图件、图注和成员表，从最终 SVG 反查均值、连接与区间坐标，附可读性预览。

## 好效果

合成例中 28 条记录有 1 条缺测，10 个计划组次保留 9 个均值、9 条逐点区间及 6 条相邻连线。直接连接非空均值会多画一段。测试核对了该缺口、区间参考值和 4 种无效输入。结果限于本地示例。

[下载独立包](plot-traceable-data-v5.zip) · [返回 V5 目录](V5.md) · [查阅 V4](plot-traceable-data-v4.md)

ZIP SHA-256  `b82eed00e82f5bed91a1b281af755466b1f4c3f854a5a1d73248b2f4926c42f7`

下方逐文件列出使用说明、可复现示例与源码。

## SKILL.md

~~~~~~markdown
---
name: plot-traceable-data
description: 从研究数据生成带底表、误差定义和可回查图元的比较图、散点图与访视趋势图，核查导出文件、样本口径和缺测。
---

# 从原始记录到可复核的科研图

先列出任务要回答的问题、观察单位、有效分母、列和单位、图号与成品规格。实际交付每张图、图注、对应数据和可运行代码。先做一张主图并检查，再批量出图。工作目录与源数据分离。

| 目标 | 路径与依据 | 核对 |
|---|---|---|
| 分布与无序组间比较 | analysis.py 不填 x，用抖动原始点显示样本密度。偏态用中位数与四分位，均值区间要有独立依据 | 组序、点数、上下端点及剔除记录 |
| 两连续量 | 填 x，散点保留重复点记录。只有同一对象内有序时才给 chart=trajectory 和 order_basis | 检查对数非正值、单位、极值、跨对象误连 |
| 分组随访均值 | 独立单位在同一访视只贡献一次，使用 trajectory.py。先按方案填全计划时间点，缺站不能跨线 | 由图元回查访视、成员、分母及区间，逐时点区间不用于推断变化 |
| 其他指定图 | 用 prepare.py 后改工作副本并保存适配代码。直方图保存边界及成员，热图保存各格分母和缺失掩码，组成图先验总量再做百分比条形图 | 分面共用可比坐标与色阶，差值色阶跨零，柱长从零开始 |

清洗前保留输入摘要和字典。只按规则排错，异常点默认保留并标记。图中编码颜色与形状并用，类别过多按科学分组拆面板。按目标栏宽设物理尺寸、字体下限、像素与矢量格式。检查 SVG、PDF 与实际 PNG，查看 print_gray.png 和 print_deutan.png，逐项看重叠、裁切、缺字、上下标、负号及刻度。没有 pypdf 时另用 pdffonts 查嵌入。限制与修复写到图注或交付说明。

图注要能独立读懂，写清样本、单位、组序、n、缺测与排除、中心、区间、图例、模型和比较方法。如有多重比较，按任务校正后再标注。每张图回查最值与至少一个组的全部成员。不要从图形重叠与否声称显著，也不要把显示偏移当作观测值。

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

Python 3.10+。使用 numpy pandas scipy matplotlib pillow pypdf。S 为包目录。以下为合成例。

~~~sh
python "$S/visits_check.py" visit_test
python "$S/trajectory.py" "$S/series.json" visits
cp "$S/example.csv" .
echo '{"file":"example.csv","y":"value","group":"group","method":"welch","plot":true,"independence_basis":"synthetic independent groups"}' > plan.json
python "$S/analysis.py" plan.json comparison
~~~

visit_test 自检 9 个均值、一个缺口、六条连接、首个区间下限和不合法输入。visits/summary.csv 的 cell 对应 svg_points.csv 的 source_row，members.csv 按 cell 追溯至输入数据行（从 1 起）。第 3 天干预组没有有效数据，故无误差线或穿越该时点的线段。edges.csv 对应 SVG 连线 id，ci_ 加 cell 为区间路径。caption.txt 为英文草稿，请按实际工单改写。audit.json 包含版本、源摘要与图元核查。重跑保留 series.json、同目录的相对输入、trajectory.py、analysis.py、publication.py。

series.json 的 subject 全局唯一标识一个单位，重复单位同一时间、换组、未排程或非法数值会终止。时间数值严格递增，最多 4 组，单位间在同组同访视独立且分布适宜时方可用 t 区间。n=1 只画点，n=0 留缺口。组间首访接近时可按需给 display_step，以横轴单位作对称显示偏移，图注自动记录，默认 0。严格按实际时刻时保持零，必要时分面。size_mm 指整幅图宽高，dpi 为 300 至 1200，font 指已安装字体。不能代替配对变化、聚类或纵向模型。

comparison 中 A−B 均值差为 −2，两组各 3 个点。analysis.py 输入相对工作目录，支持 file、y、group、order、x、key、labels、units、missing、encoding、sep、title、font、size（英寸）、dpi、xscale 和 yscale（linear/log）。method 默认 describe，另有 welch、anova、welch_anova、kruskal、pearson、spearman 与 ols。推断时据实填写 independence_basis。interval 可取 iqr、sd、ci95、none。检查 used.csv、excluded.csv、analysis.json 和 marks.csv。plot 为 true 时导出 figure.svg、figure.pdf、figure.png，核对 SVG 图层内第 use_1based 个点和页面坐标。核对正文中的每个结果与分组所用行。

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
# 从原始记录到可复核的科研图

## 好任务

一组在第 3 天漏测，常见折线图仍会把第 1 天连到第 7 天。读者容易把这段线当作观测证据。还要能解释每个点、样本量与误差线的计算依据。

## 好作品

按数据粒度选择原始点比较、连续量散点或按计划访视的趋势图。执行 EXAMPLE.md 两个例子后替换列与排程。脚本按单位查重，输出图件、图注和成员表，从最终 SVG 反查均值、连接与区间坐标，附可读性预览。

## 好效果

合成例中 28 条记录有 1 条缺测，10 个计划组次保留 9 个均值、9 条逐点区间及 6 条相邻连线。直接连接非空均值会多画一段。测试核对了该缺口、区间参考值和 4 种无效输入。结果限于本地示例。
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

## series.csv

~~~~~~csv
unit,arm,day,response
A1,Standard,0,8.0
A2,Standard,0,8.1
A3,Standard,0,7.9
A1,Standard,1,7.2
A2,Standard,1,7.6
A3,Standard,1,7.4
A1,Standard,3,7.1
A2,Standard,3,6.9
A3,Standard,3,7.0
A1,Standard,7,6.8
A2,Standard,7,6.9
A3,Standard,7,6.7
A1,Standard,14,6.6
A2,Standard,14,6.7
A3,Standard,14,6.5
B1,Intervention,0,8.0
B2,Intervention,0,7.8
B3,Intervention,0,8.1
B1,Intervention,1,6.1
B2,Intervention,1,6.3
B3,Intervention,1,6.2
B1,Intervention,3,NA
B1,Intervention,7,4.8
B2,Intervention,7,5.1
B3,Intervention,7,4.9
B1,Intervention,14,4.1
B2,Intervention,14,4.3
B3,Intervention,14,4.2
~~~~~~

## series.json

~~~~~~json
{
  "file":"series.csv", "subject":"unit", "group":"arm", "time":"day", "y":"response",
  "groups":["Standard","Intervention"], "schedule":[0,1,3,7,14], "missing":["","NA"],
  "xlabel":"Time (days)", "ylabel":"Concentration (mg/L)", "title":"Concentration by visit",
  "basis":"Synthetic independent units within each arm at each visit. The same units can return across visits.",
  "size_mm":[146,87], "dpi":350, "display_step":0.22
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

## trajectory.py

~~~~~~python
"""Pointwise cohort means with source membership, missing visits and final SVG checks."""
from pathlib import Path
import csv, json, math, statistics, sys, shutil, hashlib, platform, warnings
import xml.etree.ElementTree as ET
import matplotlib as mpl
mpl.use('Agg')
import matplotlib.pyplot as plt
import numpy as np
import scipy
from scipy.stats import t
from publication import verify

def write(path, head, rows):
    with path.open('w',encoding='utf8',newline='') as f:
        w=csv.writer(f);w.writerow(head);w.writerows(rows)

def data(c,path):
    groups=c['groups'];times=list(map(float,c['schedule']))
    if not str(c.get('basis','')).strip():raise ValueError('explain independence at each time first')
    if not 1<=len(groups)<=4 or len(groups)!=len(set(groups)) or not all(groups):
        raise ValueError('one to four distinct arms per panel')
    if len(times)<2 or not all(map(math.isfinite,times)) or sorted(set(times))!=times:
        raise ValueError('strictly increasing numeric schedule required')
    keys=[c[k] for k in ('subject','group','time','y')]
    rows={(g,x):[] for g in groups for x in times};seen=set();arms={};ex=[]
    with path.open(encoding='utf-8-sig',newline='') as f:
        table=csv.DictReader(f)
        if len(set(keys))!=4 or len(set(table.fieldnames))!=len(table.fieldnames) or set(keys)-set(table.fieldnames):
            raise ValueError('check input columns')
        for row,d in enumerate(table,1):
            if None in d or None in d.values():raise ValueError(('row width',row))
            uid,g,x,s=(d[k].strip() for k in keys);x=float(x)
            if not uid or (g,x) not in rows:raise ValueError(('unknown unit/arm/visit',row))
            if (uid,x) in seen or arms.setdefault(uid,g)!=g:raise ValueError(('repeated unit/visit or arm change',row))
            seen.add((uid,x))
            if s in c.get('missing',['']):ex.append([row,uid,g,x,s,'missing outcome']);continue
            v=float(s)
            if not math.isfinite(v):raise ValueError(('nonfinite outcome',row))
            rows[g,x].append((row,uid,v))
    if not arms:raise ValueError('no records')
    return groups,times,rows,arms,ex

def run(config,folder):
    cfg=Path(config);c=json.loads(cfg.read_text('utf-8-sig'));path=cfg.parent/c['file']
    groups,times,rows,arms,ex=data(c,path)
    out=Path(folder);out.mkdir(parents=True,exist_ok=False)
    dpi=int(c.get('dpi',300));size=np.array(c.get('size_mm',[150,90]))/25.4
    if not 300<=dpi<=1200 or min(size)<1 or np.prod(size)*dpi**2>40000000:raise ValueError('check page and resolution')
    mpl.rcParams.update({'font.family':c.get('font','DejaVu Sans'),'font.size':9,'axes.spines.top':False,
                         'axes.spines.right':False,'svg.fonttype':'none','pdf.fonttype':42,'svg.hashsalt':'visit'})
    warnings.filterwarnings('error',message='Glyph .* missing.*')
    fig,ax=plt.subplots(figsize=size,dpi=100)
    ax.set(xlabel=c['xlabel'],ylabel=c['ylabel'],xticks=times)
    ax.set_title(c.get('title',''),loc='left',pad=29,fontsize=11,weight='bold')
    ax.grid(axis='y',color='#d9e2e8',lw=.55);ax.set_axisbelow(True)
    ax.tick_params(length=3);ax.margins(x=.052,y=.12)
    meta=dict(bars=[],dpi=dpi,unit_count=len(arms),source_sha256=hashlib.sha256(path.read_bytes()).hexdigest(),
              versions=[platform.python_version(),mpl.__version__,scipy.__version__,np.__version__],basis=c['basis'])
    traces=[];summary=[];links=[];members=[];paths={};caps=[];scale=[]
    step=float(c.get('display_step',0))
    if not 0<=step*(len(groups)-1)<.4*min(np.diff(times)):raise ValueError('excessive display displacement')
    for a,g in enumerate(groups):
        color=['#075785','#B04312','#6E4292','#007960'][a];marker='os^D'[a]
        fmt=['-','--',':','-.'][a];xs=[];ys=[];ids=[];prev=None;ns=[]
        for b,x in enumerate(times):
            cell='a%dv%d'%(a+1,b+1);vals=rows[g,x];n=len(vals);ns.append(n)
            visit=x;x=visit+(a-(len(groups)-1)/2)*step
            if not n:
                summary.append([cell,g,visit,x,0,None,None,None,'gap']);prev=None;continue
            y=[v for _,_,v in vals];m=statistics.mean(y);lo=hi=None
            if n>1:
                w=t.ppf(.975,n-1)*statistics.stdev(y)/math.sqrt(n);lo=float(m-w);hi=float(m+w)
                if not all(map(math.isfinite,(lo,hi))):raise ValueError('nonfinite interval')
                ident='ci_'+cell
                ax.plot([x,x],[lo,hi],lw=1.1,color=color,marker='_',ms=6,gid=ident,zorder=2)
                paths[ident]=[(x,lo),(x,hi)];meta['bars'].append({'extent':[lo,hi]})
            if prev:
                p,u,v=prev;ident='edge_'+p+'_'+cell
                ax.plot([u,x],[v,m],fmt,lw=1.4,color=color,gid=ident,zorder=1.7)
                paths[ident]=[(u,v),(x,m)];links.append([ident,g,p,cell])
            xs.append(x);ys.append(m);ids.append(cell);prev=cell,x,m
            members.extend([[cell,r,uid,g,visit,value] for r,uid,value in vals])
            summary.append([cell,g,visit,x,n,m,lo,hi,'pointwise 95% t CI' if n>1 else 'single observation, no interval'])
        if not ids:raise ValueError(('arm without observations',g))
        dots=ax.scatter(xs,ys,s=28,marker=marker,facecolor='white' if a%2 else color,
                        edgecolor=color,linewidth=1.15,zorder=4,gid='means_'+str(a+1))
        traces.append((dots,ids));ax.plot([],[],fmt,marker=marker,color=color,label=g,lw=1.4,ms=4.6,
                                           markerfacecolor='white' if a%2 else color)
        caps.append(g+' ('+['circle','square','triangle','diamond'][a]+'), n = '+', '.join(map(str,ns)))
        scale.append([g,color,marker,fmt])
    leg=ax.legend(loc='lower left',bbox_to_anchor=(0,1.005),borderaxespad=0,ncol=len(groups),frameon=False,fontsize=8)
    fig.tight_layout(pad=.9);fig.canvas.draw()
    if leg.get_window_extent().overlaps(ax._left_title.get_window_extent()) and c.get('title'):raise ValueError('legend and title overlap')
    boxes=[s.get_window_extent() for s in ax.get_xticklabels()]
    if any(i.overlaps(j) for i,j in zip(boxes,boxes[1:])):raise ValueError('crowded visit ticks; widen or split panel')
    for ext in ('png','pdf','svg'):fig.savefig(out/('figure.'+ext),dpi=dpi)
    meta['ylim']=list(ax.get_ylim());meta['key']='svg_points.source_row = visit cell in summary.csv'
    verify(c,out,fig,ax,traces,meta)
    svg=ET.parse(out/'figure.svg').getroot()
    for ident,xy in paths.items():
        d=svg.find(".//*[@id='"+ident+"']/{*}path").attrib['d'].split()
        if d[0]!='M' or d[3]!='L' or len(d)!=6:raise ValueError(('unexpected SVG path',ident))
        pix=ax.transData.transform(xy);pix[:,1]=fig.bbox.height-pix[:,1]
        if not np.allclose(np.asarray([d[1:3],d[4:6]],float),pix*72/fig.dpi,rtol=0,atol=.002):
            raise ValueError(('SVG endpoint drift',ident))
    plt.close(fig)
    meta.update(verified_svg_paths=len(paths),missing_observations=len(ex),encoding=scale)
    write(out/'summary.csv',['cell','arm','visit','display_x','n','mean','lo','hi','status'],summary)
    write(out/'members.csv',['cell','source_row','unit','arm','visit','value'],members)
    write(out/'excluded.csv',['source_row','unit','arm','visit','raw','reason'],ex)
    write(out/'edges.csv',['svg_id','arm','from_cell','to_cell'],links)
    (out/'audit.json').write_text(json.dumps(meta,ensure_ascii=False,indent=2,allow_nan=False),'utf8')
    (out/'caption.txt').write_text(c['ylabel']+' by '+c['xlabel']+'. Mean and pointwise 95% Student t CI for n >= 2; '
        +'adjacent observed visit means connected. Scheduled visits: '+', '.join(f'{x:g}' for x in times)+'. '
        +'. '.join(caps)+'. Missing outcomes excluded: '+str(len(ex))+'. No interpolation. '
        +('Arms offset symmetrically for legibility only (step '+str(step)+' horizontal axis units). ' if step else '')
        +'Observations may recur across visits. Intervals do not test change or group differences. '+c['basis'],'utf8')
    shutil.copyfile(Path(__file__),out/'trajectory.py');shutil.copyfile(cfg,out/'plan.json')
    return {'cells':len(summary),'observed':len(members),'gaps':sum(not v for v in rows.values()),
            'verified_means':meta['verified_svg_points'],'verified_intervals_and_edges':len(paths),'edges':len(links)}
if __name__=='__main__':print(run(*sys.argv[1:]))
~~~~~~

## visits_check.py

~~~~~~python
from pathlib import Path
import sys,json,math,csv
import trajectory
def test(out):
    c=Path(__file__).with_name('series.json');out=Path(out)
    stats=trajectory.run(c,out)
    def read(name):
        with (out/name).open(encoding='utf8',newline='') as f:return list(csv.DictReader(f))
    cells=read('summary.csv');edges=read('edges.csv')
    assert stats['verified_means']==9 and stats['gaps']==1 and len(edges)==6
    assert all((r['from_cell'],r['to_cell']) not in [('a2v2','a2v4'),('a2v2','a2v3'),('a2v3','a2v4')] for r in edges)
    assert cells[7]['status']=='gap' and cells[7]['mean']==''
    assert float(cells[0]['mean'])==8 and math.isclose(float(cells[0]['lo']),8-4.30265273*.1/math.sqrt(3),abs_tol=1e-7)
    assert len(read('members.csv'))==27 and read('excluded.csv')[0]['source_row']=='22'
    src=c.with_name('series.csv').read_text('utf8').strip()
    for i,variant in enumerate([src+'\nA1,Standard,0,0',src.replace('A2,Standard,1','A2,Intervention,1'),src.replace(',14,',',15,'),src.replace(',8.0',',inf')]):
        tmp=out/'invalid.csv';tmp.write_text(variant,'utf8')
        try:trajectory.data(json.loads(c.read_text('utf8')),tmp)
        except ValueError:continue
        raise AssertionError(i)
    print(stats,'CI reference, exclusions and 4 invalid inputs passed')
if __name__=='__main__':test(sys.argv[1])
~~~~~~
