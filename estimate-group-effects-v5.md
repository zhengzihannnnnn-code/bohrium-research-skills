# 从样本设计到可复核的效应估计

## 好任务

科研人员需要知道组间差多大、哪些记录进入计算以及结果对少量观测是否敏感。输入是本地表和设计信息，产出包含分析集、效应、置信区间及不确定性说明。仅凭列名无法判断可交换性和独立性。

## 好作品

contrast.py 按 ID 校对长表，用手写标准误及自由度和 SciPy 双重核算，输出逐对差值、逐个剔除影响和可选的枚举或随机化检验。analysis.py 和 family.py 覆盖常见多组与多终点情形，prepare.py 提供前置清洗。

## 好效果

在合成数据上验证了配对方向、缺失流失、重复 ID 拒绝、独立组和置换。配对平均差 2，95% 区间约 [−0.484, 4.484]，交换方向后符号及区间相应翻转。枚举 8 种配对与 20 种独立分派。复杂相关结构仍需专门模型。

[下载独立包](estimate-group-effects-v5.zip) · [返回 V5 目录](V5.md) · [查阅 V4](estimate-group-effects-v4.md)

ZIP SHA-256  `4d903d5a41a3e527f8ad494878537510fefce43e79baafa6ca60a1810d5f5c79`

下方逐文件列出使用说明、可复现示例与源码。

## SKILL.md

~~~~~~markdown
---
name: estimate-group-effects
description: 从组别与受试者 ID 判断配对结构，进行组间估计、效应量、区间、假设诊断和多重比较，导出可复核结果与解释。
---

# 从样本设计到可复核的效应估计

先读 task.md、完整 case.json、数据字典、原始数据及补充材料。列出逐项问题、分析单位、实验设计、比较方向、分析集、单位、缺失和多重性范围。先给工单所需的主结果，再给敏感性分析。S 指本包所在目录。

## 按设计计算

1. 检查 ID、组别、访视、技术重复、哨兵码和非有限数。按明确规则清洗，必要时先用 prepare.py。对于重复测量，按 ID 对齐，禁止靠行号配对。极端值默认标记和保留，按预定纳排重跑对照，写明各组原 n、可分析 n 和流失原因。
2. 两条件长表优先按 paired.json 写实际计划，运行 python "$S/contrast.py" plan.json run。order 的第一项减第二项，配对表按 ID 取完整对。核对 flow.csv 的缺失及重复，pairs.csv 逐对差值和 contrast.json。结果包括均值差及区间、t、df、双侧 p、效应量、分布提示和逐一剔除后的范围。无设计依据时不要添加 exchangeability_basis 或做置换推断。
3. 多组、相关、回归或描述统计按 EXAMPLE.md 运行 analysis.py。均值比较先看独立性、方差、残差与样本量。独立异方差比较优先 Welch，配对时看差值分布。秩检验并不自动估计中位数差。相关先查散点、分层、异常与非线性，回归报告系数单位、诊断和调整方式。小 n 或极端分布不要以不显著正态性检验宣称正态。多终点先写清检验族与校正范围。
4. 工单要求特定检验、调整变量、复杂抽样、混合模型或特殊区间时，使用适当的本地库和配套脚本。不能把技术重复、同一中心下的相关观测当独立样本，也不能以现成方法替换指定方法。证据不足时先交付可核验描述统计。

## 解释与复核

正文明确谁相对谁、差多少、单位、区间、方法和自由度、p 值与多重性。区分效应大小和统计显著性，区间跨零不证明等效。写明缺失对可推广性的影响，观察性研究不得将相关当因果。用另一实现或手算复核主估计、区间端点与方向。数字从未四舍五入的成品回填，保存脚本、配置、行号、版本和单位。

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

Python 3.10+，依赖 numpy、scipy、pandas、matplotlib。先在本包目录跑合成例。

~~~sh
python contrast.py paired.json run
python contrast_test.py tests
~~~

9 行、3 对完整记录，另外 3 行因缺测或缺配偶不进入主分析。after−before 的差值为 2、1、3，均值 2，样本标准差 1，配对 t 自由度 2。对每对互换标签的 8 种组合双侧 p=0.25。独立组改用 design=independent，id 不能重复。必须填 basis。confidence 默认 0.95。交换性有依据时按 exchangeability_basis 启用额外检验。组合数不超过 draws 时枚举，否则按 seed 随机抽样并用加一修正。margin 与 margin_basis 可说明预设实际重要范围，仅作区间比较。

常规分析另存 ordinary.json，运行 python analysis.py ordinary.json ordinary。example.csv 中 A 和 B 各 3 人，均值差 −2。

~~~json
{"file":"example.csv","group":"group","y":"value","order":["A","B"],"method":"welch","plot":true,"independence_basis":"Synthetic independent observations"}
~~~

analysis.py 的 method 可为 describe、paired（宽表 y−x）、welch、anova、welch_anova、kruskal、pearson、spearman 或 ols。回归指定 predictors 数组。SQL 输入通过 file、sql、params 指定只读有序查询。输出包括 analysis.json、used.csv、excluded.csv、report.md 与可选的 figure.png、marks.csv。多结局用 family.py plan.json out，将 y 改成 outcomes 数组，选 anova、welch_anova 或 kruskal，并按需 posthoc=true。family.json 分别调整所有总体检验与所有两两检验，局部与跨结局结果不要混淆。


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
# 从样本设计到可复核的效应估计

## 好任务

科研人员需要知道组间差多大、哪些记录进入计算以及结果对少量观测是否敏感。输入是本地表和设计信息，产出包含分析集、效应、置信区间及不确定性说明。仅凭列名无法判断可交换性和独立性。

## 好作品

contrast.py 按 ID 校对长表，用手写标准误及自由度和 SciPy 双重核算，输出逐对差值、逐个剔除影响和可选的枚举或随机化检验。analysis.py 和 family.py 覆盖常见多组与多终点情形，prepare.py 提供前置清洗。

## 好效果

在合成数据上验证了配对方向、缺失流失、重复 ID 拒绝、独立组和置换。配对平均差 2，95% 区间约 [−0.484, 4.484]，交换方向后符号及区间相应翻转。枚举 8 种配对与 20 种独立分派。复杂相关结构仍需专门模型。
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
            df=pd.read_sql_query(p['sql'],db,params=p.get('params',[]))
            df.attrs['storage']={'engine':'SQLite','version':sqlite3.sqlite_version,'query_types':{k:str(v) for k,v in df.dtypes.items()}}
            return df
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
    aux=e**2;total=((aux-aux.mean())**2).sum()
    bp=n*(1-((aux-X@(inv@aux))**2).sum()/total) if total>0 else None
    diagnostics=dict(koenker_lm=bp,koenker_df=k-1,koenker_p=stats.chi2.sf(max(0,bp),k-1) if bp is not None else None,
                     residual_shapiro_p=stats.shapiro(e).pvalue if 3<=n<=5000 else None,
                     leverage_over_2k_n=int((h>2*k/n).sum()),residual_sd=np.sqrt(s2),
                     note='Koenker auxiliary regression uses the model covariates. Shapiro on residuals is a heuristic.')
    return dict(n=n,df=df,diagnostics=diagnostics,r2=rs,adjusted_r2=1-(1-rs)*(n-1)/df,rmse=np.sqrt(e@e/n),loo_rmse=np.sqrt(np.mean(loo**2)),
      classical_F=f,F_df=[k-1,df],F_p=stats.f.sf(f,k-1,df),max_cook_row=int(z.source_row.iloc[worst]),
      cook_over_4_n=int((cook>4/n).sum()),coefficients=rows,assumptions='OLS with intercept. HC3 t intervals are approximate. Does not account for dependence. Leave-one-out is by row.')
def save(out,name,data):
    (out/name).write_text(json.dumps(data,ensure_ascii=False,indent=2,allow_nan=False,default=lambda v:v.item()),'utf8')
def delta(a,b,names):
    return [dict(row=dict(zip(names,[str(q) if isinstance(q,Decimal) else q for q in k])),count=v) for k,v in (a-b).items()]


def holm(items):
    best=0.
    for j,item in enumerate(sorted(items,key=lambda x:x['p'])):
        best=max(best,min(1.,(len(items)-j)*item['p']))
        item['holm_p']=best

def pairwise(names,samples,ranks=False):
    from itertools import combinations
    pairs=[];family=math.comb(len(names),2)
    for (ka,a),(kb,b) in combinations(zip(names,samples),2):
        na,nb=len(a),len(b)
        if ranks:
            # asymptotic tie-corrected test with continuity correction
            u,prob=stats.mannwhitneyu(a,b,alternative='two-sided',method='asymptotic',use_continuity=True)
            pairs.append(dict(first=ka,second=kb,U=u,p=prob,cliffs_delta=2*u/(na*nb)-1,
                              probability_superiority_ties_half=u/(na*nb)))
            continue
        va,vb=a.var(ddof=1)/na,b.var(ddof=1)/nb
        df=(va+vb)**2/(va**2/(na-1)+vb**2/(nb-1))
        diff=a.mean()-b.mean();se=math.sqrt(va+vb)
        h=stats.t.isf(.025,df)*se;sim=stats.t.isf(.025/family,df)*se
        q=stats.ttest_ind(a,b,equal_var=False)
        if not np.isclose(q.statistic,diff/se):raise ValueError('Welch check')
        dfp=na+nb-2
        pool=math.sqrt(((na-1)*a.var(ddof=1)+(nb-1)*b.var(ddof=1))/dfp)
        correction=math.exp(math.lgamma(dfp/2)-.5*math.log(dfp/2)-math.lgamma((dfp-1)/2))
        pairs.append(dict(first=ka,second=kb,difference=diff,se=se,df=df,t=diff/se,p=q.pvalue,ci95=[diff-h,diff+h],
                          simultaneous_bonferroni_ci95=[diff-sim,diff+sim],cohen_d=diff/pool,hedges_g=diff/pool*correction))
    holm(pairs)
    return pairs

def bootstrap(x,y,nboot,rng,rank):
    # preserve pairing, batch to cap the number of floating point values in memory
    values=[];block=max(1,min(256,1000000//len(x)))
    for i in range(0,nboot,block):
        ids=rng.integers(len(x),size=(min(block,nboot-i),len(x)))
        a,b=x[ids],y[ids]
        if rank:a,b=stats.rankdata(a,axis=1),stats.rankdata(b,axis=1)
        a-=a.mean(axis=1,keepdims=True);b-=b.mean(axis=1,keepdims=True)
        denom=np.linalg.norm(a,axis=1)*np.linalg.norm(b,axis=1)
        valid=denom>0
        values.extend(np.clip((a*b).sum(axis=1)[valid]/denom[valid],-1.,1.))
    return dict(draws=nboot,valid=len(values),ci95=np.percentile(values,[2.5,97.5]).tolist() if len(values)>=.95*nboot else None)

def profile(raw,p,cols,g):
    result={};numeric=set(p.get('numeric',[]))|set(cols)
    for k in raw.columns:
        if k=='source_row':continue
        null=raw[k].map(lambda a:missing(k,a,p))
        info=dict(missing=int(null.sum()),rate=float(null.mean()),distinct_nonmissing=int(raw.loc[~null,k].nunique()),
                  unit=p.get('units',{}).get(k),role='group' if k==g else 'numeric' if k in numeric else 'other')
        if info['role']=='numeric':
            num=pd.to_numeric(raw[k].mask(null),errors='coerce').replace([np.inf,-np.inf],np.nan)
            info.update(invalid=int((num.isna()&~null).sum()),available=int(num.count()))
            if num.count():
                a=num.dropna().to_numpy(float);lo,hi=np.percentile(a,[25,75])
                info.update(mean=a.mean(),sd=a.std(ddof=1) if len(a)>1 else None,min=a.min(),max=a.max(),
                            median=np.median(a),q1=lo,q3=hi,iqr=hi-lo)
        result[k]=info
    return result

def fmt(x):
    if x is None:return 'unavailable'
    if isinstance(x,(list,tuple)):return '['+', '.join(map(fmt,x))+']'
    return f'{x:.6g}'

def extra_lines(p,result,y):
    qc=result['qc'];m=result['method'];tests=result['tests'];lines=['','## Checks and interpretation','']
    unit=p.get('units',{}).get(y,'[unit unspecified]')
    lines.append(f"Complete-case loss {qc['rows']-qc['used']}/{qc['rows']}. Exact row repetitions after first occurrence {qc['repeated_rows']}. Outlier flags are retained.")
    for k,values in result['groups'].items():
        r=values[y]
        lines.append(f"- {k} ({unit}) · Shapiro p {fmt(r.get('shapiro_p'))} · IQR flags {len(r['flagged_rows'])} · pointwise mean 95% CI {fmt(r['mean_ci95'])}")
    if 'brown_forsythe_p' in qc:lines+=['',f"Median-centered Levene p={qc['brown_forsythe_p']:.5g}. Diagnostics cannot establish independent sampling."]
    if m=='ols':
        model=tests[0];diagnostics=model['diagnostics']
        lines+=['',f"Koenker heteroscedasticity p={diagnostics['koenker_p']}. Residual Shapiro p={diagnostics['residual_shapiro_p']}. Check residuals against fitted values. These are diagnostics only."]
        for r in model['coefficients'][1:]:
            a,b=r['HC3']['ci95']
            lines.append(f"- One additional {p.get('units',{}).get(r['term'],'unit')} of {r['term']} corresponds to an adjusted difference of {r['estimate']:.5g} {unit}. HC3 interval {scope(a,b)}. VIF={r['vif']:.4g}.")
    if m in ('anova','welch_anova','kruskal'):
        test=tests[0]
        lines.extend(['',f"Overall {m} p={test['p']:.6g}. The global test alone does not locate pair differences."])
        if 'sample_eta2' in test:lines.append(f"Between-group differences account for {100*test['sample_eta2']:.4g}% of the observed sum of squares. This is descriptive.")
        if m=='kruskal':lines.append("This tests rank distributions. Median shifts require comparable shapes.")
    pairs=result.get('pairwise',tests if m=='welch' else [])
    if pairs and m!='kruskal':
        lines+=['','Welch contrasts in '+unit+'. Differences are first minus second. Holm tests and Bonferroni intervals cover the listed family separately. Pooled-SD effects depend on group spread.','',
                '|First − second|Difference|Pointwise 95% CI|Family 95% CI|Holm p|Hedges g|Family interval|','|---|---:|---:|---:|---:|---:|---|']
        for r in pairs:
            a,b=r['ci95'];l,h=r['simultaneous_bonferroni_ci95']
            lines.append(f"|{r['first']} − {r['second']}|{r['difference']:.5g}|[{a:.5g}, {b:.5g}]|[{l:.5g}, {h:.5g}]|{r['holm_p']:.5g}|{r['hedges_g']:.5g}|{scope(l,h)}|")
    elif pairs:
        lines+=['','Pairwise Mann–Whitney with ties, continuity correction and Holm adjustment. A positive delta favors the first group.']
        for r in pairs:lines.append(f"- {r['first']} vs {r['second']} · Cliff delta {r['cliffs_delta']:.6g} · adjusted p={r['holm_p']:.5g}")
    if m=='paired':
        r=tests[0]
        lines.extend(['',f"Mean paired difference ({y} minus {p['x']}) {r['difference']:.5g} {unit}, CI {fmt(r['ci95'])}, t({r['df']})={r['t']:.5g}, p={r['p']:.5g}, dz={r['cohen_dz']:.5g}. Check differences for skew and outliers."])
    if m in ('pearson','spearman'):
        lines+=['',f"{m} measures {'linear' if m=='pearson' else 'monotone'} association. Estimates are unitless. Check the scatter and possible group confounding."]
        for r in tests:lines.append(f"- {r['group']} · r={r['r']:.5g} · pointwise 95% CI {fmt(r.get('ci95'))} · Holm p={r['holm_p']:.5g}")
    if m!='describe':lines+=['','An interval spanning zero does not establish equivalence. Practical importance requires a subject-specific threshold.']
    return lines

def scope(lo,hi):
    return 'above zero' if lo>0 else 'below zero' if hi<0 else 'includes zero'

def calc(p,out):
    out=Path(out);out.mkdir(exist_ok=True,parents=True)
    src=Path(p['file']);y=p['y'];x=p.get('x');g=p.get('group')
    if src.resolve().parent==out.resolve() or ('mirror' in p and Path(p['mirror']['file']).resolve().parent==out.resolve()): raise ValueError('Use a separate output folder')
    d=frame(src,p)
    if d.empty or not d.columns.is_unique: raise ValueError('Empty or ambiguous table')
    if 'source_row' in d: raise ValueError('rename source_row')
    if len({k for k in (x,y,g) if k})!=len([k for k in (x,y,g) if k]): raise ValueError('distinct axes and grouping required')
    qc=dict(rows=len(d),columns=list(d),repeated_rows=int(d.duplicated().sum()),excluded={},flagged={},policy='retain repeats unless explicitly keyed, flag only outside 1.5 IQR')
    qc['storage']=d.attrs.get('storage',{'engine':'text','encoding':p.get('encoding','utf-8-sig')})
    d.insert(0,'source_row',np.arange(len(d))+1)
    raw=d.copy()
    predictors=p.get('predictors',[]) if p.get('method')=='ols' else []
    if p.get('method')=='ols' and (g or not predictors or y in predictors or len(set(predictors))!=len(predictors)):raise ValueError('OLS requires unique predictors, no grouping')
    cols=list(dict.fromkeys(list(filter(None,[x,y,g]))+predictors))
    qc['field_profile']=profile(raw,p,cols,g)
    qc['repeated_source_rows']=raw.loc[raw[qc['columns']].duplicated(keep=False),'source_row'].tolist()
    if not set(cols)<=set(qc['columns']):raise ValueError(('unknown analysis columns',set(cols)-set(qc['columns'])))
    if 'mirror' in p:
        mirror=frame(Path(p['mirror']['file']),p['mirror'])
        if not mirror.columns.is_unique:raise ValueError('ambiguous mirror header')
        qc['mirror_storage']=mirror.attrs.get('storage',{'engine':'text'})
        names=p.get('compare_columns',qc['columns'])
        if not names or not set(names)<=set(qc['columns']):raise ValueError('invalid mirror comparison fields')
        def bag(df):
            def string(k,v):
                if missing(k,v,p): return None
                if k not in p.get('numeric',[x,y]+predictors):return str(v)
                try:
                    num=Decimal(str(v))
                    if not num.is_finite():raise InvalidOperation()
                    return num
                except InvalidOperation:return str(v)
            return Counter(tuple(string(k,v) for k,v in zip(names,row)) for row in df[names].itertuples(index=False,name=None))
        a,b=bag(d),bag(mirror)
        qc['mirror_delta']=[sum((a-b).values()),sum((b-a).values())]
        save(out,'reconcile.json',dict(columns=names,left_only=delta(a,b,names),right_only=delta(b,a,names),mirror_sha256=hashlib.sha256(Path(p['mirror']['file']).read_bytes()).hexdigest(),counts=[len(d),len(mirror)]))
        if a!=b: raise ValueError(('source mismatch',qc['mirror_delta']))
    if p.get('key'):
        if not isinstance(p['key'],list):raise ValueError('key must be a list')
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
    if g:
        qc['group_counts']=[dict(group=str(k) if pd.notna(k) else None,rows=len(b),used=int(b.index.isin(z.index).sum()),
                                 excluded_by_field={f:int(b[f].isna().sum()) for f in cols})
                            for k,b in d.groupby(g,dropna=False,sort=False,observed=True)]
        if p.get('method','describe')!='describe' and d[g].nunique()!=z[g].nunique():raise ValueError('entire group lost in complete cases')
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

        r.update(iqr=iq,span=a.max()-a.min(),variance=a.var(ddof=1) if n>1 else None)
        if n>=3 and np.ptp(a)>0:
            skew=stats.skew(a,bias=False);r['skewness']=skew if np.isfinite(skew) else None
            if n<=5000:
                w,prob=stats.shapiro(a);r.update(shapiro_W=w,shapiro_p=prob)
        return r
    summary={name:{k:desc(a[k]) for k in [x,y] if k} for name,a in groups.items()}
    extra={};tests=[];m=p.get('method','describe');arr=[a[y].to_numpy(float) for a in groups.values()]
    if m!='describe' and not p.get('independence_basis'): raise ValueError('supply design basis or use describe')
    if m=='ols':
        tests.append(fit(z,predictors,y,out))
        for key in ['HC3','classical']:holm([b[key] for b in tests[0]['coefficients'][1:]])
    elif m in ('welch','anova','kruskal','welch_anova'):
        if len(arr)<2 or min(map(len,arr))<2 or any(np.ptp(a)==0 for a in arr): raise ValueError('insufficient variation')
        l=stats.levene(*arr,center='median')
        if np.isfinite(l.pvalue): qc.update(brown_forsythe_p=l.pvalue,brown_forsythe_F=l.statistic,brown_forsythe_df=[len(arr)-1,len(z)-len(arr)])
        if m!='welch' and p.get('posthoc',False):
            extra['pairwise']=pairwise(groups,arr,m=='kruskal')
            extra['pair_method']='Mann-Whitney continuity-corrected asymptotic' if m=='kruskal' else 'Welch'

        if m=='welch_anova':
            counts=np.array(list(map(len,arr)));k=len(arr)
            means=np.array([u.mean() for u in arr]);w=counts/np.array([u.var(ddof=1) for u in arr])
            v=np.sum((1-w/w.sum())**2/(counts-1))/(k*k-1)
            f=np.sum(w*(means-np.average(means,weights=w))**2)/(k-1)/(1+2*(k-2)*v)
            tests.append(dict(F=f,df=[k-1,1/(3*v)],p=stats.f.sf(f,k-1,1/(3*v))))
        elif m=='welch':
            tests=pairwise(groups,arr)
        elif m=='anova':
            F,prob=stats.f_oneway(*arr);a=np.concatenate(arr)
            tests.append(dict(F=F,p=prob,df=[len(arr)-1,len(a)-len(arr)],eta2=sum(len(v)*(v.mean()-a.mean())**2 for v in arr)/sum((a-a.mean())**2)))
        else:
            H,prob=stats.kruskal(*arr);tests.append(dict(H=H,p=prob,df=len(arr)-1,epsilon2_rank=H/(len(z)-1),eta2_H=(H-len(arr)+1)/(len(z)-len(arr))))
        if m in ('anova','welch_anova'):
            a=np.concatenate(arr);ssb=sum(len(v)*(v.mean()-a.mean())**2 for v in arr)
            ssw=sum(np.sum((v-v.mean())**2) for v in arr);mse=ssw/(len(a)-len(arr))
            tests[0].update(ss_between=ssb,ss_within=ssw,sample_eta2=ssb/(ssb+ssw))
            if m=='anova':tests[0]['omega2']=(ssb-(len(arr)-1)*mse)/(ssb+ssw+mse)

    elif m=='paired':
        if not x or g or not p.get('key'):raise ValueError('paired requires one row per pair, key, x and y, no group')
        if p.get('units',{}).get(x)!=p.get('units',{}).get(y):raise ValueError('unit mismatch')
        diff=z[y]-z[x];n=len(diff)
        if n<2 or diff.nunique()<2:raise ValueError('degenerate paired differences')
        mean=diff.mean();sd=diff.std(ddof=1);se=sd/math.sqrt(n);h=stats.t.isf(.025,n-1)*se
        t,prob=stats.ttest_rel(z[y],z[x])
        tests.append(dict(n=n,difference=mean,contrast=[y,x],df=n-1,se=se,t=t,p=prob,ci95=[mean-h,mean+h],cohen_dz=mean/sd,differences=desc(diff)))
    elif m in ('pearson','spearman'):
        if not x: raise ValueError('need x')
        draws=p.get('bootstrap',2000 if m=='spearman' else 0)
        if draws and (not isinstance(draws,int) or draws<200):raise ValueError('use >=200 draws')
        rng=np.random.default_rng(p.get('seed',42))
        if draws:extra.update(seed=p.get('seed',42),resampling='Within-group paired rows, percentile CI. Omitted if >5% draws degenerate.')
        for k,a in groups.items():
            if len(a)<4 or min(a[x].nunique(),a[y].nunique())<2: raise ValueError('correlation undefined')
            r,prob=getattr(stats,m+'r')(a[x],a[y]);entry=dict(group=k,r=r,p=prob,n=len(a))
            if m=='pearson':
                entry['df']=len(a)-2
                entry['ci95']=(np.tanh(np.arctanh(r)+np.array([-1,1])*1.95996398454/np.sqrt(len(a)-3)).tolist() if abs(r)<1 else [float(r)]*2)
            entry['sensitivity_r']=(stats.pearsonr if m=='spearman' else stats.spearmanr)(a[x],a[y]).statistic
            entry['sensitivity_metric']='pearson' if m=='spearman' else 'spearman'
            if draws:
                entry['bootstrap']=bootstrap(a[x].to_numpy(float),a[y].to_numpy(float),draws,rng,m=='spearman')
                if m=='spearman':entry['ci95']=entry['bootstrap']['ci95']
            tests.append(entry)
        holm(tests)
    elif m!='describe': raise ValueError(m)
    versions=dict(python=platform.python_version(),numpy=np.__version__,pandas=pd.__version__,scipy=scipy.__version__)
    result=dict(qc=qc,groups=summary,method=m,tests=tests,versions=versions,sha256=hashlib.sha256(src.read_bytes()).hexdigest())
    lines=['# '+p.get('title',y),'',f"Complete rows {len(z)} / {len(d)}. Repeated rows retained unless resolved upstream. Index starts at 1 in input order.",
           p.get('independence_basis','Descriptive only.'),'Mean intervals use t and assume independent observations. Intervals are pointwise unless labelled as family intervals. No causal inference.','']
    for k,values in summary.items():
        for field,r in values.items():
            lines.append(f"- {k} · {field} {p.get('units',{}).get(field,'')} | n={r['n']} | mean={r['mean']:.6g} | SD={fmt(r['sd'])} | median={r['median']:.6g} | IQR [{r['q1']:.6g}, {r['q3']:.6g}]")
    if m=='ols':
        model=tests[0]
        lines.extend(['',f"n={model['n']}, residual df={model['df']}, R²={model['r2']:.5g}, LOOCV RMSE={model['loo_rmse']:.5g}.",model['assumptions'],
                      'Each slope holds the other regressors fixed. Sensitivity omits record '+str(model['max_cook_row'])+' only.','','|Term|Coefficient|HC3 95% CI|HC3 p|Sensitivity|','|---|---:|---:|---:|---:|'])
        for v in model['coefficients']:
            l,u=v['HC3']['ci95']
            lines.append(f"|{v['term']}|{v['estimate']:.6g}|[{l:.6g}, {u:.6g}]|{v['HC3']['p']:.5g}|{v['without_max_cook']:.6g}|")
    result.update(extra)
    lines+=extra_lines(p,result,y)
    if m in ('anova','kruskal','welch_anova'):
        lines+=['','- '+m+' | '+' | '.join(f'{k}={fmt(v)}' for k,v in tests[0].items())]
    if m in ('welch','kruskal','anova','welch_anova') and ('pairwise' in result or m=='welch'):
        pd.DataFrame(result.get('pairwise',tests)).to_csv(out/'contrasts.csv',index=False)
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
        interval=p.get('interval','iqr' if m=='describe' or not p.get('independence_basis') else 'ci95')
        if interval not in ('ci95','iqr','sd','none') or (interval=='ci95' and not p.get('independence_basis')):raise ValueError('check interval/design')
        bars=[]
        for j,(k,a) in enumerate(groups.items()):
            xx=a[x].to_numpy() if x else j+rng.uniform(-.21,.21,len(a))
            ax.scatter(xx,a[y],s=14,linewidths=.3,alpha=.62,marker=marks[j],color=colors[j],label=f'{k} (n={len(a)})')
            points.extend(zip(a.source_row,[k]*len(a),xx,a[y]))
            if not x:
                r=summary[k][y];mid=r['median' if interval=='iqr' else 'mean']
                ci={'ci95':r['mean_ci95'],'sd':[mid-r['sd'],mid+r['sd']] if r['sd'] is not None else None,'iqr':[r['q1'],r['q3']],'none':None}[interval]
                bars.append(dict(group=k,n=len(a),center=mid,extent=ci,interval=interval))
                ax.errorbar(j,mid,yerr=None if ci is None else [[mid-ci[0]],[ci[1]-mid]],color='#161C22',fmt='o',mfc='white',capsize=4,lw=1.5)
        if x:
            ax.set_xlabel(label(x))
            if g:ax.legend(frameon=False,bbox_to_anchor=(1.01,1),loc='upper left',borderaxespad=0)
        else:ax.set_xticks(range(len(groups)),[f'{k}\nn={len(a)}' for k,a in groups.items()])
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
            series=[dict(group=k,color=colors[i],marker=marks[i]) for i,k in enumerate(groups)],dpi=p.get('dpi',360),size_inches=fig.get_size_inches().tolist())
        if collisions():raise ValueError('widen panel or shorten labels')
        assert len(points)==len(z)
        pd.DataFrame(points,columns=['source_row','series','plot_x','plot_y']).to_csv(out/'marks.csv',index=False)
        for ext in ['png','pdf','svg']: fig.savefig(out/('figure.'+ext),dpi=p.get('dpi',360))
        plt.close(fig)
        caption=f"{label(y)} vs {label(x) if x else (g or 'sample')}. n={len(z)} complete rows. "+('Each point is a record. Overplotting is possible.' if x else 'Horizontal jitter only (seed 42). '+{'ci95':'Mean and pointwise 95% t interval for n>1, conditional on independence.','sd':'Mean and one sample SD where n>1.','iqr':'Median and interquartile range (Q1 to Q3).','none':'Open circles show means without bars.'}[interval])
        (out/'caption.txt').write_text(caption,'utf8');lines+=['',caption,'','![figure](figure.png)']
    (out/'analysis.json').write_text(json.dumps(result,ensure_ascii=False,indent=2,allow_nan=False,default=lambda v:v.item()),'utf8')
    (out/'report.md').write_text('\n'.join(lines),'utf8')
    back=pd.read_csv(out/'used.csv',dtype=str,keep_default_na=False)
    assert len(back)==qc['used']==sum(row[y]['n'] for row in summary.values())
    assert np.allclose(back[y].astype(float),z[y].astype(float),rtol=1e-12,atol=0)
    if p.get('plot'):
        marks=pd.read_csv(out/'marks.csv').set_index('source_row')
        assert marks.index.is_unique and set(marks.index)==set(z.source_row)
        assert np.allclose(marks.loc[z.source_row,'plot_y'],z[y],rtol=1e-12,atol=0)
    save(out,'config.json',p)
    artifacts=['used.csv','excluded.csv','analysis.json','report.md','config.json']
    if 'mirror' in p:artifacts+=['reconcile.json']
    if 'pairwise' in result or m=='welch':artifacts+=['contrasts.csv']
    if m=='ols':artifacts+=['influence.csv']
    if p.get('plot'):artifacts+=['marks.csv','caption.txt','figure.png','figure.svg','figure.pdf']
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

## contrast.py

~~~~~~python
"""ID-aligned two-condition contrasts and explicit sensitivity analysis."""
from pathlib import Path
import sys,csv,hashlib,json,math,itertools
from collections import defaultdict
import numpy as np
from scipy import stats
from prepare import load,dump,table,read_input,sha,number,require

def quant(x,p):
    n=len(x)
    if not n:return None
    return None if n==1 else float(stats.t.ppf((1+p)/2,n-1)*np.std(x,ddof=1)/math.sqrt(n))
def summary(v,p):
    x=np.asarray(v,float);n=len(x);q=np.quantile(x,[.25,.5,.75]);h=quant(x,p);m=float(np.mean(x))
    return dict(n=n,mean=m,sd=float(np.std(x,ddof=1)) if n>1 else None,median=float(q[1]),q1=float(q[0]),q3=float(q[2]),
                min=float(np.min(x)),max=float(np.max(x)),mean_ci=None if h is None else [m-h,m+h])

def permutation(a,b,paired,seed,limit):
    require(1000<=limit<=200000,'set draws between 1000 and 200000')
    observed=abs(a.mean()-b.mean())
    space=2**len(a) if paired else math.comb(len(a)+len(b),len(a))
    exact=space<=limit;d=a-b if paired else None;z=np.r_[a,b]
    rng=np.random.default_rng(seed)
    if paired:
        masks=itertools.product((-1,1),repeat=len(a)) if exact else (rng.choice([-1,1],len(a)) for _ in range(limit))
        draws=(abs(float(d@np.array(sign)/len(a))) for sign in masks)
    else:
        n=len(a);total=z.sum()
        comb=itertools.combinations(range(len(z)),n) if exact else (rng.choice(len(z),size=n,replace=False) for _ in range(limit))
        def diff(idx):
            s=z[list(idx)].sum()
            return abs(float(s/n-(total-s)/len(b)))
        draws=map(diff,comb)
    hits=sum(v>=observed-1e-12*max(1,observed) for v in draws)
    tested=space if exact else limit
    return dict(p=hits/tested if exact else (hits+1)/(tested+1),mode='enumerated' if exact else 'random +1',
         permutations=tested,seed=None if exact else seed,statistic='absolute difference of arithmetic means',
         scheme='within-pair sign changes' if paired else 'unrestricted assignment with fixed group sizes')
def compare(p,out):
    source=Path(p['file']);out=Path(out)
    require(not out.exists() or not list(out.iterdir()),'select new output directory')
    out.mkdir(exist_ok=True,parents=True)
    design=p['design'];require(design in ('paired','independent') and p.get('basis'),'design and design basis required')
    akey,bkey=order=list(map(str,p['order']));require(akey!=bkey,'distinct levels')
    paired=design=='paired'
    conf=float(p.get('confidence',.95));require(.5<=conf<1,'confidence between .5 and 1')
    cols=[p[x] for x in ('id','group','y')];require(len(set(cols))==3,'use three distinct fields')
    digest=sha(source);header,records=read_input(source,p);require(set(cols)<=set(header),'map required headers')
    rows=[];buckets=defaultdict(dict);missing=set(map(str,p.get('missing',['','NA'])))
    for i,r in enumerate(records,1):
        uid,g,v=[r[k] for k in cols]
        require(g in order and uid.strip() and uid not in missing,('group or ID',i))
        require(g not in buckets[uid] and (paired or not buckets[uid]),('repeat needs design-aware aggregation',i,uid))
        value=float(number(v)) if v not in missing else None
        require(value is None or math.isfinite(value),('nonfinite',i))
        entry={'record':i,'id':uid,'group':g,'original':v,'value':value,'state':'pending'}
        buckets[uid][g]=entry;rows.append(entry)
    samples={g:[] for g in order};aligned=[]
    for k,u in sorted(buckets.items()):
        use=all(g in u and u[g]['value'] is not None for g in order) if paired else next(iter(u.values()))['value'] is not None
        for g,r in u.items():
            r['state']='used' if use else 'missing outcome' if r['value'] is None else 'pair incomplete'
            if use:samples[g].append(r['value'])
        if paired and use:
            aligned.append(dict(id=k,row_a=u[akey]['record'],row_b=u[bkey]['record'],first=u[akey]['value'],second=u[bkey]['value'],delta=u[akey]['value']-u[bkey]['value']))
    table(out/'flow.csv',rows,list(rows[0]))
    if aligned:table(out/'pairs.csv',aligned,list(aligned[0]))
    a,b=[np.array(samples[g],dtype=float) for g in order];na,nb=len(a),len(b)
    require(min(na,nb)>1,'insufficient complete observations, see flow.csv')
    delta=float(np.mean(a-b) if paired else a.mean()-b.mean());h=0
    group={g:summary(samples[g],conf) for g in order}
    effect={'unit':p.get('unit'),'contrast':order,'difference':delta}
    if paired:
        v=a-b;df=na-1;se=float(np.std(v,ddof=1)/math.sqrt(na))
        require(se>0,'constant changes: no finite standardized statistic')
        effect['cohen_dz']=delta/float(np.std(v,ddof=1));method='paired t'
        result=stats.ttest_rel(a,b)
        effect['median_change']=float(np.median(v))
        effect['paired_sign_p']=float(stats.binomtest(int((v>0).sum()),int(np.count_nonzero(v))).pvalue)
        estimates=(v.sum()-v)/(na-1)
        diag=[v]
    else:
        va=float(a.var(ddof=1));vb=float(b.var(ddof=1))
        ra,rb=va/na,vb/nb
        se=math.sqrt(ra+rb);require(se>0,'no within-group variation')
        df=(ra+rb)**2/(ra**2/(na-1)+rb**2/(nb-1))
        pooled=math.sqrt((va*(na-1)+vb*(nb-1))/(na+nb-2))
        effect['cohen_d']=delta/pooled
        effect['hedges_g_approx']=effect['cohen_d']*(1-3/(4*(na+nb)-9))
        u=stats.mannwhitneyu(a,b,alternative='two-sided',method='auto')
        effect['cliffs_delta']=float(2*u.statistic/(na*nb)-1)
        effect['mann_whitney_p']=float(u.pvalue);method='Welch t'
        estimates=np.r_[(a.sum()-a)/(na-1)-b.mean(),a.mean()-(b.sum()-b)/(nb-1)]
        result=stats.ttest_ind(a,b,equal_var=False);diag=[a,b]
    t=delta/se;pv=float(2*stats.t.sf(abs(t),df));h=float(stats.t.ppf((1+conf)/2,df)*se)
    require(math.isclose(t,float(result.statistic),abs_tol=1e-11,rel_tol=1e-10) and math.isclose(pv,float(result.pvalue),abs_tol=1e-11,rel_tol=1e-10),'scipy verification mismatch')
    effect.update(se=se,t=t,df=float(df),p=pv,confidence=conf,ci=[delta-h,delta+h],
        leave_one_out_range=[float(estimates.min()),float(estimates.max())])
    if p.get('exchangeability_basis'):
        effect['randomization']=permutation(a,b,paired,p.get('seed',2026),p.get('draws',12000))
    diagnostic=[]
    for v in diag:
        q1,q3=np.quantile(v,[.25,.75]);span=q3-q1
        shapiro=float(stats.shapiro(v).pvalue) if 3<=len(v)<=5000 and np.ptp(v)>0 else None
        diagnostic.append(dict(n=len(v),shapiro_p=shapiro,retained_iqr_flags=int(((v<q1-1.5*span)|(v>q3+1.5*span)).sum())))
    interpretation='区间跨过或接触零，未据此认定等效。' if delta-h<=0<=delta+h else f"按该方向，区间整体位于零{'上' if delta>0 else '下'}方。"
    if p.get('margin') is not None:
        margin=float(p['margin']);require(margin>0 and p.get('margin_basis'),'justify relevance margin')
        effect['margin']=margin
        effect['ci_within_margin']=bool(-margin<=delta-h and delta+h<=margin)
        interpretation+=' 预设实际意义界限为 ±'+str(margin)+'，区间'+('完全在界限内。' if effect['ci_within_margin'] else '超出或跨越界限。')
    nused=sum(r['state']=='used' for r in rows)
    results=dict(method=method,group=group,design=p['basis'],input_rows=len(rows),used_rows=nused,excluded_rows=len(rows)-nused,
         analysis_units=na if paired else na+nb,diagnostics=diagnostic,effect=effect,interpretation=interpretation,sha256=digest)
    require(sha(source)==digest,'input changed')
    dump(out/'contrast.json',results);dump(out/'plan.json',p)
    report=[f"# {akey} − {bkey}",'',f"输入 {len(rows)} 条，纳入 {nused} 条，排除 {len(rows)-nused} 条。分析单位共 {results['analysis_units']} 个。{p['basis']}",'']
    for k,v in group.items():report+=[f"- {k} · n={v['n']}，平均值 {v['mean']:.6g}，样本标准差 {v['sd']:.6g}，中位数 {v['median']:.6g}。"]
    report+=['',f"{method}，均值差 {delta:.6g} {p.get('unit','')}，{conf:.4%} 区间 [{delta-h:.6g}, {delta+h:.6g}]，t={t:.6g}，df={df:.6g}，双侧 p={pv:.6g}。{interpretation}",'',
        ('配对标准化差 dz='+format(effect['cohen_dz'],'.5g') if paired else 'Hedges g 近似值为 '+format(effect['hedges_g_approx'],'.5g')),
        f"。逐一移除一个分析单位，均值差范围 [{estimates.min():.6g}, {estimates.max():.6g}]。",'',
        '诊断按配对差值或各独立组分别计算。分布检验只作提示，极端值保留。区间依赖抽样设计和分布近似，缺失造成的选择偏倚需要另查。秩与符号检验回答的问题和均值检验不同。']
    if 'randomization' in effect:report+=['',f"置换依据为 {p['exchangeability_basis']}。双侧敏感性 p={effect['randomization']['p']:.6g}，仅作预设补充。"]
    (out/'report.md').write_text('\n'.join(report)+'\n',encoding='utf8')
    return results
if __name__=='__main__':
    res=compare(load(sys.argv[1]),sys.argv[2])
    print(res['method'],res['effect'])
~~~~~~

## contrast_test.py

~~~~~~python
from contrast import compare,load,Path
import os,sys,csv,math
def run(root):
    root=root.resolve();root.mkdir(parents=True)
    os.chdir(Path(__file__).resolve().parent)
    plan=load('paired.json')
    a=compare(plan,root/'paired')
    assert a['analysis_units']==3 and a['excluded_rows']==3
    assert a['effect']['difference']==2.0 and a['effect']['randomization']['p']==.25
    assert a['effect']['cohen_dz']==2 and math.isclose(a['effect']['p'],.07417990022744853)
    b=compare(dict(plan,order=plan['order'][::-1]),root/'reverse')
    assert b['effect']['difference']==-2 and b['effect']['ci']==[-v for v in reversed(a['effect']['ci'])]
    try:compare(dict(plan,design='independent'),root/'wrong')
    except ValueError:pass
    else:raise AssertionError('pseudoreplication')
    raw=root/'groups.csv'
    raw.write_text('subject,arm,outcome\n1,A,1\n2,A,2\n3,A,3\n4,B,3\n5,B,4\n6,B,5\n')
    c=compare(dict(file=str(raw),id='subject',group='arm',order=['A','B'],y='outcome',design='independent',
        basis='Each synthetic ID appears once.',exchangeability_basis='Synthetic complete randomized assignment.'),root/'unpaired')
    assert c['effect']['difference']==-2.0 and c['effect']['df']==4 and c['effect']['randomization']['permutations']==20
    print('PASS paired, reversed, missing, duplicate IDs, independent, manual t/df/p, exact permutation',a['effect']['ci'],c['effect']['randomization']['p'])
if __name__=='__main__':run(Path(sys.argv[1]))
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

## family.py

~~~~~~python
"""Multiple independent-group outcomes with one prespecified multiplicity family."""
from pathlib import Path
import json, sys, hashlib
from analysis import calc, holm, save

def run(plan,out):
    p=plan.copy();out=Path(out)
    outcomes=p.pop('outcomes')
    if not outcomes or len(set(outcomes))!=len(outcomes) or 'y' in p or p.get('x') or p.get('method') not in ('anova','welch_anova','kruskal'):
        raise ValueError('use distinct outcomes, group, omnibus method and no x or y')
    overall=[];contrasts=[]
    for i,y in enumerate(outcomes,1):
        folder=f'endpoint_{i:02d}'
        r=calc(dict(p,y=y,title=y),out/folder)
        t=r['tests'][0]
        overall.append(dict(y=y,n=r['qc']['used'],p=t['p'],folder=folder,
            groups={k:item[y]['n'] for k,item in r['groups'].items()},
            sha256=hashlib.sha256((out/folder/'analysis.json').read_bytes()).hexdigest()))
        for pair in r.get('pairwise',[]):
            contrasts.append(dict(y=y,first=pair['first'],second=pair['second'],p=pair['p'],within_endpoint_holm_p=pair['holm_p']))
    holm(overall);holm(contrasts)
    family=dict(overall=overall,contrasts=contrasts,method=p['method'],
                scope='Two separate Holm families, all omnibus tests and all pair contrasts respectively. Endpoint files use within-endpoint multiplicity only. Each endpoint uses its own complete cases.')
    save(out,'family.json',family);save(out,'plan.json',plan)
    return family
if __name__=='__main__':
    r=run(json.loads(Path(sys.argv[1]).read_text('utf-8-sig')),sys.argv[2]);print(len(r['overall']),len(r['contrasts']))
~~~~~~

## paired.csv

~~~~~~csv
person,visit,score
003,after,9
001,before,2
002,before,3
005,before,6
001,after,4
003,before,6
004,before,5
002,after,4
004,after,NA
~~~~~~

## paired.json

~~~~~~json
{
  "file": "paired.csv",
  "design": "paired",
  "id": "person",
  "group": "visit",
  "order": [
    "after",
    "before"
  ],
  "y": "score",
  "unit": "points",
  "basis": "合成演示中不同编号相互独立，访视按同一编号配对。",
  "exchangeability_basis": "示例假设零假设下每对标签可交换。"
}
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
