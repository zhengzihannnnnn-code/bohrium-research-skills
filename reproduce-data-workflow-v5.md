# 让每个图点都能回到原始记录

## 好任务

一张实验读数表和一张分组表常需要清洗、关联、汇总、统计和制图。技术重复会夸大独立样本数。本工具按任务独立定义分析单位，并生成可回查的报告与重跑记录。适用于明确字段和设计的本地分析，复杂纵向模型需另接适用方法。

## 好作品

study.py 对每项任务建立样本映射。prepare.py 记录清洗和连接去向，analysis.py 计算指标并绘图，workflow.py 通过 SQLite 和行号独立核对统计量、图点和文字。复跑先核验封存文件和代码，只重算确有变化或失败的任务。

## 好效果

本地 demo.py 的合成案例含 17 行和两个分析请求。合并后 16 次测量对应 8 个个体，Welch 差为 −4 cm，95% 区间约 [−6.234, −1.766]。首轮故意给错另一项列名，修正后复核并复用一项、重算一项。人为改报告后校验失败。它验证了复用范围，未估算其他机器上的时间收益。

[下载独立包](reproduce-data-workflow-v5.zip) · [返回 V5 目录](V5.md) · [查阅 V4](reproduce-data-workflow-v4.md)

ZIP SHA-256  `a01f02b81ff07c02b49b6b595ed556609b1b8b6617a86b364c451353c1dafe04`

下方逐文件列出使用说明、可复现示例与源码。

## SKILL.md

~~~~~~markdown
---
name: reproduce-data-workflow
description: 多表数据清洗、样本对齐、统计、制图和报告一键复算。保留每个分母的来源，检测多对多膨胀，按已验证的阶段恢复失败任务。
---

# 让每个图点都能回到原始记录

先打开 task.md、case.json、字典及要求的全部文件。读清目标人群、分组与方向、独立样本、技术重复、筛选、方法、单位、交付名与输出结构。先列出每项交付物和可核对来源。不要先罗列方法。优先交付一次完整分析，再做复核和敏感性分析。

## 最短执行路线

S 为本包所在目录。在可写工作区把真实列填入 study.json。最小计划如下。文件相对数据根，数值列和单位只按字典确定。

~~~json
{"question":"不同组的测量如何分布","inputs":{"primary":{"file":"example.csv"}},"jobs":{"main":{"group":"group","y":"value","method":"describe","plot":true}}}
~~~

~~~sh
python "$S/study.py" run study.json /input first
python "$S/study.py" check first
~~~

打开 first/report.md、facts.json、source/flow.json 和每个任务的 independent.json、origin.csv、analysis/marks.csv、figure.png、analysis.json。每个结论要给数值、分母、方向和范围，再给局限。正式报告按工单语言和篇幅改写，保留数值来源。需文件时将相应分析与图、规则、代码一并交付，保持报告链接有效。仅给图名或分析计划不能代替成品。

## 按数据结构选择

1. 同一批对象不同字段用 inputs.joins。若是两份镜像，按 EXAMPLE.md 的 workflow.py 单独对账。不可拼接两份快照扩大分母。按题意处理单位、哨兵值、版本与缺键。看行数漏斗，查所有重复组、未匹配的键及排除对结论的影响。
2. 每个问题建一项 jobs。给出 where、unit_key 和研究设计依据。技术重复才能按规则取均值，纵向观测不得作为独立样本。先核分组描述和完整病例，再做指定的比较。Welch 用 order 明确先减谁，配对用同一行 y−x。相关与回归核实模型诊断。分别报告效应、区间与检验，多终点校正单列。小样本不下等效结论。
3. 选图与结论匹配。报告里分组均值、散点、样本量必须来自同一口径，区分分布区间与均值置信区间。打开实际 PNG/PDF 查看文字、轴、颜色、图例及截断。来源追踪为 marks.source_row → origin.analysis_row → __main 及辅助表记录。
4. 任务失败先看 progress.json 和 source/flow.json。保留通过的部分，修复后用 python "$S/study.py" run revised.json /input second first。只复用输入、规则、代码、任务及文件核验均一致的结果，并再验算。改过原包时新建目录从头跑。对于工单指定的特殊 SQL、模型、折线图或文件格式，写与当前材料同目录的补充脚本，使用已审计的中间表，补齐限定输出并交叉验证。不要用近似方法冒充指定算法。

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

Python 3.10+，依赖 numpy、scipy、pandas、matplotlib。仅处理本地授权文件。下列命令在包目录执行，新建输出目录。

~~~sh
python demo.py example-run
python study.py check example-run/complete
python study.py run example-run/plan.json example-run repeat
~~~

demo.py 创建两张表和一份含错误的 draft.json。先保留可用分析，再用 plan.json 恢复。示例由 17 条入组记录折叠为 16 条测量，按 8 个 ID 取均值后比较 A、B，均值分别为 3 和 7 cm。facts.json 中 /jobs/difference/facts/tests/0/difference 为 −4。交付目录还含 receipt.json、progress.json、报告、来源和图件。check 检测归档变动，因此额外报告放在归档外。重新运行需保留相同输入和代码。

- inputs 就是下节的规则对象。jobs 用英文字母开头的名称。每项至少给 y。可选 group、x、units、label、title、font、dpi、plot、interval。where 是字段到允许原文值数组的交集。unit_key 为独立分析单位列名数组。重复时必须先确认技术重复，replicate_summary 可选 mean、median。不同层级分别建任务。
- method 支持 describe、welch、welch_anova、anova、kruskal、paired、pearson、spearman、ols。推断需 independence_basis。分组可用 order 明确顺序。回归用 predictors 数组，配对用宽表 x 与 y。posthoc 为可选的组间事后比较。interval 可选 iqr、sd、ci95、none。一般描述用 IQR，置信区间须给样本独立依据。多个独立 jobs 之间不自动调整 p 值。
- 同源快照对账可用 python workflow.py run mirror.json audit 及 python workflow.py verify audit。mirror.json 示例为 {"file":"example.csv","mirror":{"file":"example.csv"},"group":"group","y":"value","numeric":["value"]}。用于分发同源分析包可运行 python handoff.py run mirror.json . package，再用 python package/handoff.py replay . separate 重算。本路径的 file 相对数据根，明细与镜像须语义等价。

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
# 让每个图点都能回到原始记录

## 好任务

一张实验读数表和一张分组表常需要清洗、关联、汇总、统计和制图。技术重复会夸大独立样本数。本工具按任务独立定义分析单位，并生成可回查的报告与重跑记录。适用于明确字段和设计的本地分析，复杂纵向模型需另接适用方法。

## 好作品

study.py 对每项任务建立样本映射。prepare.py 记录清洗和连接去向，analysis.py 计算指标并绘图，workflow.py 通过 SQLite 和行号独立核对统计量、图点和文字。复跑先核验封存文件和代码，只重算确有变化或失败的任务。

## 好效果

本地 demo.py 的合成案例含 17 行和两个分析请求。合并后 16 次测量对应 8 个个体，Welch 差为 −4 cm，95% 区间约 [−6.234, −1.766]。首轮故意给错另一项列名，修正后复核并复用一项、重算一项。人为改报告后校验失败。它验证了复用范围，未估算其他机器上的时间收益。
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

## demo.py

~~~~~~python
"""Run python demo.py FRESH_DIR for a two-file case with technical repeats."""
from pathlib import Path
from study import run,check,dump,table,load,read
from copy import deepcopy
import sys
def run_example(root):
    root.mkdir(parents=True,exist_ok=False)
    rows=[];groups=[]
    for i,value in enumerate([1,2,3,4,5,6,7,8]):
        sid=f'{i:03d}'
        groups.append({'id':sid,'arm':'A' if i<4 else 'B'})
        for r in (0,1):
            rows.append({'id':sid,'run':r,'reading':(value+r)*10,'unit':'mm'})
    rows.append(dict(rows[2]))
    table(root/'lab.csv',rows,list(rows[0]))
    table(root/'arms.csv',groups,list(groups[0]))
    job={'label':'Response by group','group':'arm','order':['A','B'],'y':'reading','units':{'reading':'cm'},'unit_key':['id'],'replicate_summary':'mean',
        'method':'welch','independence_basis':'Synthetic independent IDs, two technical readings per ID.'}
    spec={'question':'How large is the mean difference?',
       'inputs':{'primary':{'file':'lab.csv','key':['id','run'],'duplicates':'collapse_exact',
          'fields':{'reading':{'numeric':True,'unit_field':'unit','units':{'mm':['0.1']},'target_unit':'cm'}}},
          'joins':[{'source':{'file':'arms.csv'},'on':['id'],'cardinality':'m:1'}]},
       'jobs':{'difference':job,'broken':dict(job,y='missing')}}
    dump(root/'draft.json',spec)
    partial=run(spec,root,root/'partial')
    assert partial['status']=='partial',partial
    corrected=deepcopy(spec)
    corrected['jobs']['broken']=dict(job,plot=False,method='describe',where={'run':['0']},label='First reading only')
    dump(root/'plan.json',corrected)
    final=run(corrected,root,root/'complete',root/'partial')
    assert final['status']=='complete' and final['progress'][0][1]=='rechecked unchanged',final
    res=load(root/'complete/facts.json')['jobs']['difference']['facts']
    assert res['qc']['used']==8 and res['tests'][0]['difference']==-4
    assert len(read(root/'complete/difference/origin.csv'))==16
    print(final,'Welch result',res['tests'][0])
    report=root/'partial/report.md'
    original=report.read_bytes();report.write_text('drift','utf8')
    try:check(root/'partial')
    except ValueError:print('PASS: edited report blocked, restored for review')
    else:raise AssertionError('missed drift')
    report.write_bytes(original)
    assert check(root/'partial')=='partial'
if __name__=='__main__':run_example(Path(sys.argv[1]))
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

## handoff.py

~~~~~~python
"""Run from an input directory, then replay from any path bound to the same files."""
from pathlib import Path
import json,sys,shutil,platform,sqlite3,os
from importlib.metadata import version
from workflow import load,save,digest,run,verify,require,jobs

code=['analysis.py','workflow.py','handoff.py']
def bind(p,root,stamp=None):
    root=root.resolve();refs={}
    require(root.is_dir(),'specify existing source directory')
    plan=json.loads(json.dumps(p))
    for label,item in [('primary',plan),('mirror',plan.get('mirror'))]:
        if not item:continue
        f=Path(item['file'])
        if stamp is None and not f.is_absolute() and f.is_file() and f.resolve().is_relative_to(root):
            f=f.resolve()
        f=(root/f).resolve()
        require(f.is_relative_to(root) and f.is_file(),('input not found or outside base',label))
        item['file']=f.relative_to(root).as_posix()
        refs[label]=dict(name=item['file'],sha256=digest(f))
    if stamp is not None:require(refs==stamp,'source paths or bytes changed')
    return plan,refs

def fact(t):
    labels=['first','second','group','n','difference','hedges_g','cliffs_delta','r','ci95','F','H','t','df','p','holm_p','sample_eta2','omega2','r2','adjusted_r2','rmse']
    def fmt(v):
        if isinstance(v,float):return f'{v:.6g}'
        if isinstance(v,list):return '['+', '.join(fmt(x) for x in v)+']'
        return str(v)
    return ' · '.join(k+'='+fmt(t[k]) for k in labels if k in t)
def summarize(pack,plan,refs):
    out=pack/'run'; conclusions={}
    lines=['# 数据分析与复核记录','', '## 来源与处理','']
    for k,v in refs.items():lines.append(f"- {k} · {v['name']} · SHA-256 {v['sha256']}")
    lines.extend(['','[字段与单位](run/primary-mapping.json) · [逐项变更](run/primary-changes.csv) · [阶段日志](run/stages.json)',''])
    if 'mirror' in plan:
        cmp=load(out/'reconcile.json')
        lines.append(f"按 {len(cmp['columns'])} 列和每种记录的出现次数核对。主表与镜像分别有 {cmp['counts']} 行，未匹配 {cmp['unmatched']}。只将主表用于分析。未比较字段为 {cmp['ignored_primary']} 和 {cmp['ignored_mirror']}。")
    for name,job in jobs(plan).items():
        d=out/name;r=load(d/'analysis.json');ev=load(d/'independent.json');q=r['qc']
        conclusions[name]=dict(method=r['method'],used=q['used'],row_count=q['rows'],groups=r['groups'],tests=r['tests'],
            pairwise=r.get('pairwise',[]),evidence=ev,rows={n:digest(d/n) for n in ['used.csv','excluded.csv','marks.csv'] if (d/n).exists()})
        u=job.get('units',{}).get(job['y'],'单位未注明')
        lines+=['',f"## {name} · {job.get('title',job['y'])}",'',
            f"方法 {r['method']}。纳入 {q['used']} / {q['rows']} 行，排除 {q['rows']-q['used']} 行。完全重复的额外行数 {q['repeated_rows']}，未据此擅自删除。结局 {job['y']}（{u}）。",
            job.get('independence_basis','仅作描述。'),'', '分组 | n | 均值 | 中位数 | 范围','---|---:|---:|---:|---:']
        for v in ev['groups']:
            lines.append(f"{v['group']} | {v['n']} | {v['mean']:.6g} | {v['median']:.6g} | {v['min']:.6g} 至 {v['max']:.6g}")
        lines+=['']+['- '+fact(t) for t in (r['tests']+r.get('pairwise',[]))]
        lines+=['',f"[统计与解释](run/{name}/report.md) · [全精度数据](run/{name}/analysis.json) · [SQL 复核](run/{name}/independent.json) · [纳入行](run/{name}/used.csv) · [排除行](run/{name}/excluded.csv)"]
        if job.get('plot'):
            lines+=['',f"![{name}](run/{name}/figure.png)",'',(d/'caption.txt').read_text('utf8'),f"[图上坐标与记录号](run/{name}/marks.csv)"]
    lines+=['','两组差值按前组减后组。配对差按 y 减 x。置信区间与校正范围参见各分析报告。不能仅凭这些对照推断因果。独立 SQL 核验覆盖描述量及数据点，研究设计、来源语义与推断前提仍须复查。']
    save(pack,'facts.json',conclusions)
    (pack/'report.md').write_text('\n'.join(lines)+'\n','utf8')
    return conclusions

def validate(pack):
    receipt=load(pack/'handoff.json')
    for name,sha in receipt['files'].items():
        f=(pack/name).resolve()
        require(f.is_relative_to(pack.resolve()) and f.is_file() and digest(f)==sha,('pack drift',name))
    return receipt
def compare(a,b,path='root'):
    if isinstance(a,dict) and isinstance(b,dict):
        require(a.keys()==b.keys(),('keys changed',path))
        for k in a:compare(a[k],b[k],path+'.'+k)
    elif isinstance(a,list) and isinstance(b,list):
        require(len(a)==len(b),('size changed',path))
        for i,(v,w) in enumerate(zip(a,b)):compare(v,w,f'{path}[{i}]')
    elif type(a) in [float,int] and type(b) in [float,int]:
        import math
        require(math.isclose(a,b,rel_tol=1e-10,abs_tol=1e-12),('numeric drift',path))
    else:require(a==b,('fact drift',path))
def build(p,root,pack,baseline=None):
    root=root.resolve();pack=pack.resolve()
    require(not pack.exists(),'choose a new output path')
    if baseline:
        baseline=baseline.resolve();stamp=validate(baseline)['sources']
        require(all(digest(Path(__file__).with_name(n))==digest(baseline/n) for n in code),'use bundled scripts')
    else:stamp=None
    plan,refs=bind(p,root,stamp)
    pack.mkdir(parents=True)
    for n in code:shutil.copyfile(Path(__file__).with_name(n),pack/n)
    save(pack,'plan.json',plan)
    deps=['numpy','scipy','pandas']
    if any(j.get('plot') for j in jobs(plan).values()):deps.append('matplotlib')
    (pack/'requirements.txt').write_text(''.join(f'{name}=={version(name)}\n' for name in deps),'utf8')
    prev=Path.cwd()
    try:
        os.chdir(root)
        passed=run(plan,pack/'run')
        require(verify(pack/'run')==passed,'job list drift')
    finally:os.chdir(prev)
    facts=summarize(pack,plan,refs)
    if baseline:compare(load(baseline/'facts.json'),facts)
    (pack/'REPLAY.md').write_text('# Replay\n\nFrom this directory run `python handoff.py replay DATA_ROOT NEW_DIR` with the original directory tree. See requirements.txt and handoff.json. Supply authorized input files separately. No installation occurs. Compare groups, tests, source-row tables, marks and SQL summaries. Rendered metadata may vary. Use `python handoff.py check .` for an offline byte audit of the finished pack.\n','utf8')
    files={f.relative_to(pack).as_posix():digest(f) for f in sorted(pack.rglob('*')) if f.is_file() and '__pycache__' not in f.parts}
    save(pack,'handoff.json',dict(completed=passed,python=platform.python_version(),sqlite=sqlite3.sqlite_version,sources=refs,files=files,replay_verified=bool(baseline)))
    return validate(pack)['completed']

if __name__=='__main__':
    op=sys.argv[1]
    if op=='run':print(build(load(sys.argv[2]),Path(sys.argv[3]),Path(sys.argv[4])))
    elif op=='check':print(validate(Path(sys.argv[2]))['completed'])
    elif op=='replay':
        parent=Path(__file__).resolve().parent
        print(build(load(parent/'plan.json'),Path(sys.argv[2]),Path(sys.argv[3]),parent))
    else:raise SystemExit('run PLAN ROOT NEW | replay ROOT NEW | check PACK')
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

## study.py

~~~~~~python
"""Versioned analysis of related tables. python study.py run plan.json DATA fresh [earlier] | check DIR"""
from pathlib import Path
import csv,json,math,re,sys,shutil,statistics
from collections import defaultdict
from prepare import prepare,load,require,dump,sha,table,fmt,number,D
from workflow import independent
from analysis import calc

def read(p):
    with p.open(encoding='utf-8-sig',newline='') as f:return list(csv.DictReader(f))
def hashes(p):
    return {f.relative_to(p).as_posix():sha(f) for f in sorted(p.rglob('*')) if f.is_file() and f!=p/'receipt.json'}
def engine():
    return {n:sha(Path(__file__).with_name(n)) for n in ['check.py','prepare.py','analysis.py','workflow.py','study.py']}

def design(d,job,folder):
    """Save a separate denominator and source map for every request."""
    supported={'x','y','group','predictors','method','units','plot','independence_basis','posthoc','interval','seed','bootstrap','dpi','title','font','where','unit_key','replicate_summary','label','order'}
    require(set(job)<=supported,('unknown analysis options',sorted(set(job)-supported)))
    keep=job.get('where',{})
    require(all(k in d[0] and isinstance(v,list) and v for k,v in keep.items()),'where: source field to list of literal strings')
    keep={k:set(map(str,v)) for k,v in keep.items()}
    cohort=[r for r in d if all(r[k] in allowed for k,allowed in keep.items())]
    require(cohort,'empty selection')
    for k,levels in keep.items():require(levels=={r[k] for r in cohort},('selection level lost',k))
    g=job.get('group');y=job['y'];x=job.get('x');u=job.get('unit_key',[])
    groups=defaultdict(list);summ=job.get('replicate_summary')
    if u:
        require(isinstance(u,list) and all(k in d[0] for k in u),'unknown unit_key')
        for r in cohort:
            key=tuple(r[k] for k in u)
            require(all(a.strip() for a in key),'null analysis unit')
            groups[key].append(r)
        repeated=any(len(rs)>1 for rs in groups.values())
        require(not repeated or summ in ('mean','median'),'repeated analysis unit: provide a justified replicate_summary or a repeated-measures model')
    else:
        require(not summ,'replicate summary requires unit_key')
        groups={(r['__main'],):[r] for r in cohort}
    fields=list(dict.fromkeys(u+[k for k in (g,x,y) if k]+job.get('predictors',[])))
    require(set(fields)<=set(d[0]),('unknown fields',set(fields)-set(d[0])))
    require(not set(u)&set([y,x]),'outcome cannot identify a unit')
    records=[];mapping=[]
    units=list(groups.values())
    if job.get('order'):
        order=job['order']
        require(g and len(order)==len(set(order)) and set(order)=={r[g] for r in cohort},'check group order')
        units.sort(key=lambda rows:order.index(rows[0][g]))
    for idx,rs in enumerate(units,1):
        observation={}
        for k in fields:
            vs=[r[k] for r in rs]
            if len(rs)==1 or k in u or k==g:
                require(len(set(vs))==1,('conflicting strata',u,k))
                observation[k]=vs[0]
            else:
                require(all(s!='' for s in vs),'incomplete replicate set; define missing policy first')
                fn=statistics.mean if summ=='mean' else statistics.median
                observation[k]=fmt(fn([number(v) for v in vs]))
        records.append(observation)
        for r in rs:
            mapping.append({'analysis_row':idx,**{k:v for k,v in r.items() if k.startswith('__')}})
    table(folder/'observations.csv',records,fields)
    table(folder/'origin.csv',mapping,list(mapping[0]))
    selected={r['__main'] for r in cohort}
    table(folder/'filter.csv',[{'__main':r['__main'],'included':int(r['__main'] in selected)} for r in d],['__main','included'])
    return dict(imported=len(d),selected=len(cohort),units=len(records),summary=summ or 'no collapse')

def review(sub,j):
    proof=independent(sub/'analysis',{'plot':True,**j})
    origins=read(sub/'origin.csv');inputs=read(sub/'observations.csv')
    require(sorted(set(int(v['analysis_row']) for v in origins))==list(range(1,len(inputs)+1)),'unit map')
    require(len({r['__main'] for r in origins})==len(origins),'reused source row')
    for r in read(sub/'analysis'/'used.csv'):
        src=inputs[int(r['source_row'])-1]
        for k in [j['y'],j.get('x'),*j.get('predictors',[])]:
            if k:require(math.isclose(float(src[k]),float(r[k]),rel_tol=1e-10,abs_tol=1e-12),'value changed')
        if j.get('group'):require(src[j['group']]==r[j['group']],'group changed')
    return proof

def result_summary(study,flow,plans,products,failures):
    lines=['# '+study.get('question','Analysis'),'',
        '## Cohort and denominator','']
    for name,s in flow['sources'].items():
        lines.append(f"- {name} ({s['file']}) · {s['raw']} input → {s['eligible']} eligible → {s['kept']} retained. Reasons {json.dumps(s['exclusions'],ensure_ascii=False)}. Flags {json.dumps(s['flags'],ensure_ascii=False)}.")
    for j in flow['joins']:
        lines.append(f"- {j['how']} {j['rule']} on {', '.join(j['on'])} · {j['left']} × {j['right']} → {j['output']} rows. Unmatched left {j['unmatched_left']}, right {j['unmatched_right']}.")
    lines+=['','See source/*_routing.csv, *_edits.csv and flow.json for every disposition. Flags may overlap.','']
    for name,record in products.items():
        j=plans[name];y=j['y'];units=j.get('units',{}).get(y,'')
        r=record['facts'];m=record['flow']
        lines+=['## '+j.get('label',name),'',
           f"{r['method']} · {m['selected']} selected rows → {m['units']} analysis units → {r['qc']['used']} complete observations. Aggregation: {m['summary']}.",
           j.get('independence_basis','No independence claim; descriptive analysis.'),'',
           '| Group | n | Mean | SD | Median | Q1–Q3 |','|---|---:|---:|---:|---:|---:|']
        for g,v in r['groups'].items():
            a=v[y]
            lines.append('| '+str(g).replace('|','\\|')+' | '+str(a['n'])+' | '+ ' | '.join('NA' if a[k] is None else f"{a[k]:.6g}" for k in ('mean','sd','median'))+f" | {a['q1']:.6g}–{a['q3']:.6g} |")
        lines+=['',f"Outcome {y} ({units or 'unit not specified'})."]
        for t in r['tests']:
            if 'difference' in t:
                pair=[t['first'],t['second']] if 'first' in t else t['contrast']
                lo,hi=t['ci95'];interpret='includes zero' if lo<=0<=hi else 'above zero' if lo>0 else 'below zero'
                lines.append(f"Difference {pair[0]} − {pair[1]} = {t['difference']:.6g} {units}, 95% CI [{lo:.6g}, {hi:.6g}] ({interpret}), p={t['p']:.5g}.")
            else:
                lines.append(' · '.join(k+'='+str(t[k]) for k in ('group','r','F','H','df','p','eta2','ci95','r2','rmse') if k in t))
        if j.get('plot',True):
            lines+=['',f"![{y}]({name}/analysis/figure.png)",record['caption']]
        lines+=['',f"[Detailed analysis]({name}/analysis/report.md) · [Source map]({name}/origin.csv) · [Cross-check]({name}/independent.json)",'']
    if failures:
        lines+=['## Incomplete','']+[f'- {n} · {r}' for n,r in failures.items()]
    lines+=['','## Scope','',study.get('limitations','Observational comparisons do not establish causality. Review selection, units, missingness and sample independence. Results use individual intervals unless explicitly adjusted.')]
    return '\n'.join(lines)+'\n'

def check(folder):
    receipt=load(folder/'receipt.json')
    require(receipt['engine']==engine() and receipt['files']==hashes(folder),'artifact or engine drift')
    study=load(folder/'study.json');plans=study['jobs']
    facts=load(folder/'facts.json');done=facts['jobs']
    for name,r in done.items():
        sub=folder/name
        require(review(sub,plans[name])==load(sub/'independent.json'),'independent check changed')
        require(load(sub/'analysis/analysis.json')==r['facts'],'report values changed')
    require((folder/'report.md').read_text('utf8')==result_summary(study,load(folder/'source/flow.json'),plans,done,facts['failures']),'regenerated report differs')
    return facts['status']

def run(study,root,out,previous=None):
    require(not out.exists() or not any(out.iterdir()),'use a fresh directory')
    out.mkdir(parents=True,exist_ok=True);dump(out/'study.json',study)
    jobs=study['jobs'];require(jobs and all(re.fullmatch('[A-Za-z][A-Za-z0-9_-]{0,47}',k) and k.lower()!='source' for k in jobs) and len({k.lower() for k in jobs})==len(jobs),'invalid or duplicate job names')
    flow=prepare(study['inputs'],root,out/'source')
    data=read(out/'source/ready.csv');prev={}
    if previous:
        check(previous)
        if flow==load(previous/'source/flow.json') and study['inputs']==load(previous/'study.json')['inputs']:prev=load(previous/'study.json')['jobs']
    done={};failures={};journal=[]
    for name,job in jobs.items():
        sub=out/name
        try:
            if prev.get(name)==job and name in load(previous/'facts.json')['jobs']:
                shutil.copytree(previous/name,sub)
                m=load(sub/'selection.json');state='rechecked unchanged'
            else:
                sub.mkdir()
                m=design(data,job,sub)
                dump(sub/'selection.json',m)
                p={k:job[k] for k in ('x','y','group','predictors','method','units','plot','independence_basis','posthoc','interval','seed','bootstrap','dpi','title','font') if k in job}
                p.update(file=str(sub/'observations.csv'),missing=[''],plot=job.get('plot',True))
                calc(p,sub/'analysis')
                dump(sub/'independent.json',review(sub,p))
                state='calculated'
            require(review(sub,job)==load(sub/'independent.json'),'drift')
            facts=load(sub/'analysis/analysis.json')
            done[name]=dict(facts=facts,flow=m,caption=(sub/'analysis/caption.txt').read_text('utf8') if job.get('plot',True) else '')
            journal.append([name,state,m['units'],facts['qc']['used']])
        except Exception as exc:
            failures[name]=type(exc).__name__+': '+str(exc);journal.append([name,'failed',str(exc)])
        dump(out/'progress.json',journal)
    status='complete' if not failures else 'partial' if done else 'failed'
    dump(out/'facts.json',dict(status=status,jobs=done,failures=failures))
    (out/'report.md').write_text(result_summary(study,flow,jobs,done,failures),'utf8')
    dump(out/'receipt.json',dict(files=hashes(out),engine=engine()))
    require(check(out)==status,'final check failed')
    return dict(status=status,progress=journal)
if __name__=='__main__':
    op=sys.argv[1]
    if op=='check':print(check(Path(sys.argv[2])))
    elif op=='run':
        result=run(load(sys.argv[2]),Path(sys.argv[3]),Path(sys.argv[4]),Path(sys.argv[5]) if len(sys.argv)>5 else None)
        print(json.dumps(result,ensure_ascii=False))
        if result['status']!='complete':sys.exit(2)
    else:raise SystemExit(__doc__)
~~~~~~

## workflow.py

~~~~~~python
"""Local, restartable CSV/SQLite analysis. Run with a fresh directory for each plan."""
import hashlib, json, math, sqlite3, sys
from pathlib import Path
from collections import Counter
from decimal import Decimal
import pandas as pd
import numpy as np
from analysis import frame,calc,missing,save

def load(path):
    return json.loads(Path(path).read_text('utf-8-sig'))
def digest(f):
    h=hashlib.sha256()
    with Path(f).open('rb') as stream:
        for block in iter(lambda:stream.read(262144),b''): h.update(block)
    return h.hexdigest()
def require(test,msg):
    if not test: raise ValueError(msg)
def profile(f):
    if f.suffix.lower() not in {'.db','.sqlite','.sqlite3'}:
        return describe(frame(f,{}))
    db=sqlite3.connect(f.resolve().as_uri()+'?mode=ro',uri=True)
    try:
        db.execute('PRAGMA query_only=ON')
        tables={}
        for name, in db.execute("SELECT name FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%' ORDER BY name"):
            q='"'+name.replace('"','""')+'"'
            tables[name]=dict(columns=[list(r) for r in db.execute('PRAGMA table_info('+q+')')],
                              rows=db.execute('SELECT count(*) FROM '+q).fetchone()[0])
        return tables
    finally:db.close()
def describe(d):
    return dict(n=len(d),duplicates=int(d.duplicated().sum()),columns={k:dict(dtype=str(d[k].dtype),
      null=int(d[k].isna().sum()),blank=int(d[k].astype('string').str.strip().eq('').sum()),distinct=int(d[k].nunique())) for k in d})
def normalize(spec,p,tag,out):
    src=Path(spec['file'])
    sha=digest(src)
    d=frame(src,spec)
    require(not d.empty and d.columns.is_unique,'empty or duplicate headers')
    d.to_csv(out/(tag+'-input.csv'),index=False)
    names=spec.get('rename',{})
    require(set(names)<=set(d),'unknown input name in rename')
    meta=dict(file=str(src),sha256=sha,raw=describe(d),mapping={k:names.get(k,k) for k in d},query=spec.get('sql'),rules=spec.get('scale',{}))
    d=d.rename(columns=names)
    require(d.columns.is_unique and 'source_row' not in d,'ambiguous mapped names')
    require(set(spec.get('scale',{}))<=set(d),'unknown unit conversion')
    edits=[]
    for k in d:
        scale=spec.get('scale',{}).get(k)
        def convert(i,v):
            if missing(k,v,p): result,reason=None,'missing'
            elif scale is not None:
                require(scale.get('basis') and scale.get('from') and scale.get('to')==p.get('units',{}).get(k) and scale.get('to'),'specify conversion source, destination and basis')
                a=Decimal(str(scale['factor']));b=Decimal(str(scale.get('offset',0)))
                require(a.is_finite() and a!=0 and b.is_finite(),'invalid conversion')
                value=Decimal(str(v))*a+b
                require(value.is_finite(),'non-finite conversion')
                result,reason=str(value),'unit'
            else:return str(v)
            edits.append([i,k,str(v),result,reason]);return result
        d[k]=[convert(i,v) for i,v in enumerate(d[k],1)]
    pd.DataFrame(edits,columns=['source_row','field','before','after','reason']).to_csv(out/(tag+'-changes.csv'),index=False)
    meta.update(changes=len(edits),aligned=describe(d))
    save(out,tag+'-mapping.json',meta)
    require(digest(src)==sha,'input changed during import')
    return d,sha
def reconcile(a,b,p,out):
    fields=p.get('compare_columns',list(a))
    require(fields and len(fields)==len(set(fields)) and set(fields)<=set(a)&set(b),'explicit common fields required')
    if 'compare_columns' not in p:require(set(a)==set(b),'name all compared fields or fix schema drift')
    numbers=set(p.get('numeric',[p.get('x'),p['y'],*p.get('predictors',[])]))
    key=p.get('key',[])
    require(set(key)<=set(fields),'include keys in comparison')
    def canon(name,x):
        if pd.isna(x):return None
        if name not in numbers:return str(x)
        v=Decimal(str(x))
        require(v.is_finite(),('nonfinite',name))
        return v
    def data(d):
        return [tuple(canon(k,v) for k,v in zip(fields,row)) for row in d[fields].itertuples(name=None,index=False)]
    l,r=data(a),data(b)
    counts=[Counter(l),Counter(r)]
    diff=[counts[i]-counts[1-i] for i in (0,1)]
    detail=[]
    def fmt(v):return None if v is None else str(v)
    for side,rows,excess in zip(('primary','mirror'),[l,r],diff):
        for i,row in enumerate(rows,1):
            if excess[row]:
                detail.append([side,i,excess[row],json.dumps(dict(zip(fields,map(fmt,row))),ensure_ascii=False)])
                excess[row]-=1
    pd.DataFrame(detail,columns=['source','row','unmatched_remaining','values']).to_csv(out/'unmatched.csv',index=False)
    cell=[]
    if key:
        def index(rows):
            pairs={}
            for j,row in enumerate(rows,1):
                idx=tuple(row[fields.index(k)] for k in key)
                require(None not in idx and idx not in pairs,('incomplete or repeated key',j))
                pairs[idx]=(j,row)
            return pairs
        left,right=index(l),index(r)
        for idx,(i,row) in left.items():
            if idx not in right:continue
            j,other=right[idx]
            for k,v,w in zip(fields,row,other):
                if v!=w:cell.append([i,j,k,fmt(v),fmt(w)])
    pd.DataFrame(cell,columns=['primary_row','mirror_row','field','primary','mirror']).to_csv(out/'conflicts.csv',index=False)
    info=dict(counts=[len(l),len(r)],columns=fields,ignored_primary=sorted(set(a)-set(fields)),ignored_mirror=sorted(set(b)-set(fields)),
             unmatched=[sum((counts[i]-counts[1-i]).values()) for i in (0,1)],keyed_conflicts=len(cell))
    save(out,'reconcile.json',info)
    require(not detail,('source mismatch, inspect unmatched.csv and conflicts.csv',info))
    return info

def independent(folder,p):
    r=load(folder/'analysis.json');z=pd.read_csv(folder/'used.csv',dtype=str,keep_default_na=False)
    discarded=pd.read_csv(folder/'excluded.csv',dtype=str,keep_default_na=False)
    index=z.source_row.astype(int).tolist()+discarded.source_row.astype(int).tolist()
    require(sorted(index)==list(range(1,r['qc']['rows']+1)),'missing or reused source rows')
    g=p.get('group');y=p['y'];evidence=[]
    if g:require(set(z[g])==set(r['groups']),'group levels changed')
    with sqlite3.connect(':memory:') as conn:
        view=pd.DataFrame({'id':z.source_row.astype(int),'stratum':z[g] if g else 'All','y':z[y].astype(float)})
        view.to_sql('checked',conn,index=False)
        query='SELECT stratum, COUNT(*), AVG(y), MIN(y), MAX(y) FROM checked GROUP BY stratum ORDER BY stratum'
        for name,n,avg,low,high in conn.execute(query):
            item=r['groups'][name][y]
            vals=sorted(view.y[view.stratum==name])
            median=(vals[(n-1)//2]+vals[n//2])/2
            for label,value in (('n',n),('mean',avg),('median',median),('min',low),('max',high)):
                require(math.isclose(value,item[label],rel_tol=1e-10,abs_tol=1e-12),('SQL mismatch',name,label))
            evidence.append(dict(group=name,n=n,mean=avg,median=median,min=low,max=high,field=y,unit=p.get('units',{}).get(y,'')))
    if p.get('plot'):
        marks=pd.read_csv(folder/'marks.csv',dtype=str,keep_default_na=False).set_index('source_row')
        require(marks.index.is_unique and set(marks.index)==set(z.source_row),'mark identities')
        marks=marks.loc[z.source_row]
        require(list(marks.series)==list(view.stratum),'mark group mapping')
        for label,k in [('plot_x',p.get('x')),('plot_y',y)]:
            if k:require(np.allclose(marks[label].astype(float),z[k].astype(float),rtol=1e-12,atol=1e-12),'wrong '+label)
    report=(folder/'report.md').read_text('utf8')
    for v in evidence:
        needle=f"{v['group']} · {y} {v['unit']} | n={v['n']} | mean={v['mean']:.6g} |"
        require(needle in report,('report drift',needle))
    return dict(sql=query,groups=evidence,marks=len(z) if p.get('plot') else None,partition=len(index))
def verify(out):
    man=load(out/'verified.json')
    for f,h in man['files'].items():
        require(digest(out/f)==h,('artifact drift',f))
    for f,h in man['sources'].items():
        require(digest(f)==h,('source drift',f))
    for f,h in man['code'].items():
        require(digest(Path(__file__).with_name(f))==h,('code drift',f))
    p=load(out/'plan.json')
    for name,job in jobs(p).items():
        require(independent(out/name,job)==load(out/name/'independent.json'),('cross-check failed',name))
    return man['completed']
def jobs(p):
    variants=p.get('analyses',{'main':{}})
    import re
    require(isinstance(variants,dict) and variants and all(re.fullmatch('[a-zA-Z][a-zA-Z0-9_-]{0,50}',s) for s in variants),'invalid job name')
    require(len(set(s.lower() for s in variants))==len(variants),'duplicate job folder')
    fixed={'file','mirror','sql','params','rename','encoding','sep','scale','missing','missing_by_field','key','numeric','compare_columns','units','analyses'}
    require(not any(set(v)&fixed for v in variants.values()),'change source via new plan')
    return {n:{**{k:v for k,v in p.items() if k not in fixed},'units':p.get('units',{}),'key':p.get('key',[]),**v} for n,v in variants.items()}
def run(p,out):
    out.mkdir(parents=True,exist_ok=True)
    require(not list(out.iterdir()),'use a new directory; previous runs are immutable')
    save(out,'plan.json',p);history=[];sources={};passed=[];failures={}
    def log(step,**kwargs):
        history.append(dict(step=step,**kwargs));save(out,'stages.json',history)
    try:
        plans=jobs(p)
        a,h=normalize(p,p,'primary',out);sources[p['file']]=h;log('import',rows=len(a))
        if 'mirror' in p:
            m=p['mirror'];b,h=normalize(m,p,'mirror',out);sources[m['file']]=h
            log('compare',**reconcile(a,b,{**p,'y':next(iter(plans.values()))['y']},out))
        require(not (a=='').any().any(),'literal blank indistinguishable from missing, choose a lossless adapter')
        a.to_csv(out/'aligned.csv',index=False)
        for n,v in plans.items():
            try:
                sub=out/n;log('start',job=n)
                r=calc(dict(v,file=str(out/'aligned.csv'),missing=['']),sub)
                evidence=independent(sub,v);save(sub,'independent.json',evidence)
                passed.append(n)
                log('verified',job=n,used=r['qc']['used'],rows=len(a),method=r['method'],plot=evidence['marks'])
            except Exception as exc:
                failures[n]=str(exc);log('failed',job=n,error=str(exc))
        require(not failures,('partial, keep verified jobs and repair',failures))
        for f,h in sources.items():require(digest(f)==h,('source changed',f))
        log('complete',jobs=passed)
        files={f.relative_to(out).as_posix():digest(f) for f in sorted(out.rglob('*')) if f.is_file()}
        save(out,'verified.json',dict(files=files,sources=sources,completed=passed,code={k:digest(Path(__file__).with_name(k)) for k in ('analysis.py','workflow.py')}))
    except Exception as exc:
        log('stopped',error=str(exc),passed=passed);raise
    return passed
if __name__=='__main__':
    op=sys.argv[1]
    if op=='inspect':
        for f in sys.argv[2:]:print(f,json.dumps(profile(Path(f)),ensure_ascii=False))
    elif op=='verify':print('Verified',verify(Path(sys.argv[2])))
    elif op=='run':print('Completed',run(load(sys.argv[2]),Path(sys.argv[3])))
    else:raise SystemExit('inspect files... | run plan.json NEW_DIRECTORY | verify RUN_DIRECTORY')
~~~~~~
