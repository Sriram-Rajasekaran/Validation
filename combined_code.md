## figures.py

```python
"""Figures for the MTS pipeline report (reads panel + ledger only). Writes reports/figures/m1..m3.
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.figures
"""
import os

import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt  # noqa: E402
import numpy as np  # noqa: E402
import pandas as pd  # noqa: E402

import prep  # noqa: E402
from mts import taxonomy as T  # noqa: E402
from mts.ledger import _read  # noqa: E402
from mts.peek import load  # noqa: E402

FIG = os.path.join(os.path.dirname(prep.O.rstrip('/')), '..', 'reports', 'figures')
P, C = load()
L = _read()


def ser(sid):
    return P[P.series_id == sid].set_index('date').value.sort_index()


def shade(ax):
    ax.axvspan(pd.Timestamp('2022-10-01'), pd.Timestamp('2026-09-30'), color='0.93', zorder=0)
    ax.axvline(pd.Timestamp('2025-10-01'), color='0.5', ls=':', lw=1)


# m1: upstream order pipeline (indexed 2022Q4 = 100)
fig, ax = plt.subplots(figsize=(9, 4.8))
def idx(s, base):
    return 100 * s / s[s.index <= base].iloc[-1]
c30 = ser('c30:Data center').resample('QS').mean()
ax.plot(idx(c30, '2022-12-31'), label='C30 data-center construction put in place (A-)', lw=2)
cap = sum(ser(f'sec_capex:{t}').resample('QS').sum() for t in ['MSFT', 'GOOGL', 'AMZN', 'META']).dropna()
ax.plot(idx(cap.rolling(4).sum(), '2022-12-31'), label='Hyperscaler capex, 4q sum, MSFT+GOOGL+AMZN+META (B)', lw=2)
eme = ser('sec_rpo:EME')
ax.plot(idx(eme, '2022-12-31'), label='EMCOR RPO (B, XBRL)', marker='o', ms=3)
for firm, key, lab in [('FIX', 'rpo', 'Comfort Systems RPO (B, 10-K/Q text)'), ('VRT', 'backlog', 'Vertiv order backlog (C, 10-K text)')]:
    pts = {pd.Timestamp(k.split('.')[-1]): float(v['value']) for k, v in L.items()
           if k.startswith(f'T.{firm}.{key}.') and v['value'][0].isdigit()}
    s = pd.Series(pts).sort_index()
    ax.plot(100 * s / s[pd.Timestamp('2022-12-31')], marker='s', ms=5, label=lab)
nr = ser('fred:PNRESCONS').resample('QS').mean()
ax.plot(idx(nr, '2022-12-31'), label='Private nonresidential construction (control, A-)', color='k', ls='--')
shade(ax); ax.set_xlim(pd.Timestamp('2019-01-01'), pd.Timestamp('2026-12-31')); ax.set_ylim(0, 10 * np.ceil(idx(c30, '2022-12-31').max() / 10) + 20)
ax.set_ylabel('index, 2022Q4 = 100'); ax.set_title('Upstream of valves: the data-center order pipeline (grey = boom window)')
ax.legend(fontsize=7, loc='upper left'); fig.tight_layout()
fig.savefig(os.path.join(FIG, 'm1_dc_order_pipeline.png'), dpi=130); plt.close(fig)

# m2: import units by valve kind, 12m sum indexed 2022-09 = 100
kinds = [k for k in T.KINDS if k['hs10']]
n = len(kinds); cols = 4; rows = int(np.ceil(n / cols))
fig, axes = plt.subplots(rows, cols, figsize=(13, 2.5 * rows), sharex=True)
for ax, k in zip(axes.flat, kinds):
    q = sum(ser(f'imp_q:{h}') for h in k['hs10'])
    q12 = q.rolling(12).sum()
    s = 100 * q12 / q12[pd.Timestamp('2022-09-01')]
    s = s[s.index >= '2017-01-01']
    col = {'exposed': 'C3', 'control': 'C0'}.get(k['role'], 'C7')
    ax.plot(s, color=col, lw=1.6); ax.axhline(100, color='0.6', lw=0.6)
    shade(ax)
    ax.set_title(f"{k['id']} ({k['role']})", fontsize=8)
    ax.tick_params(labelsize=7)
for ax in list(axes.flat)[n:]:
    ax.axis('off')
fig.suptitle('Import units by valve kind, 12-month sum, 2022-09 = 100 (red = DC-exposed set fixed in Â§H3, blue = control; '
             'dotted = 2025-10, after which units measure supply)', fontsize=9)
fig.tight_layout(); fig.savefig(os.path.join(FIG, 'm2_units_by_kind.png'), dpi=120); plt.close(fig)

# m3: H1 relative prices
fig, ax = plt.subplots(figsize=(8, 3.8))
R = ser('fred:PCU332911332911R')
for den, lab in [('fred:PCU3329113329111', 'butterfly / gates-globes'), ('fred:PCU332911332911Q', 'butterfly / ball')]:
    y = (R / ser(den)).dropna(); y = y[y.index >= '2017-01-01']
    ax.plot(100 * y / y[y.index.year == 2019].mean(), label=lab)
W = ser('fred:PCU332911332911N')
y = (W / ser('fred:PCU3329113329111')).dropna(); y = y[y.index >= '2017-01-01']
ax.plot(100 * y / y[y.index.year == 2019].mean(), label='waterworks / gates-globes', alpha=0.7)
ax.axvline(pd.Timestamp('2023-01-01'), color='k', lw=0.8); shade(ax); ax.axhline(100, color='0.6', lw=0.6)
ax.set_ylabel('relative PPI, 2019 = 100'); ax.set_title('H1: relative producer prices by valve type (BLS PPI, grade A)')
ax.legend(fontsize=8); fig.tight_layout(); fig.savefig(os.path.join(FIG, 'm3_relative_ppi.png'), dpi=130); plt.close(fig)
print('figures written to', os.path.abspath(FIG))
```

## lead_causal.py

```python
"""Pre-registered lead-time causal tests (FEYNMAN_AUDIT_PROGRESS.md Â§I): 14 valve kinds x 7 drivers x L = 1..9 months.
Order of work: (0) known-answer validation of the method, (1) T1-T4 per cell + timing per pair, (2) grades + falsification,
(3) sensitivities, (4) demand forecasts by lead time. Writes out/mts/lead_causal_cells.csv, lead_timing.csv,
lead_forecast.csv, and records every reported number in the evidence ledger.
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.lead_causal
"""
import os

import numpy as np
import pandas as pd
import statsmodels.api as sm
from scipy import stats
from statsmodels.stats.multitest import multipletests

from mts import taxonomy as T
from mts.ledger import OUT, record
from mts.peek import load

from mts.lead_causal_data import END, IDX, KIND_LINES, MASK, SRC, kind_src, ser, units  # noqa: E402

S = __file__
LEADS = range(1, 10)
rng = np.random.default_rng(20261120)


def tr_flow(q):
    s3 = q.rolling(3, min_periods=3).sum()
    return np.log(s3.where(s3 > 0)).diff(12)


def tr_level(x):
    return np.log(x.rolling(3, min_periods=3).mean()).diff(12)


Y = pd.DataFrame({k: tr_flow(q) for k, q in units.items()})
DRV = {'DC': 'c30:Data center', 'NONRES': 'fred:PNRESCONS', 'HOUST': 'fred:HOUST', 'WTI': 'fred:DCOILWTICO',
       'IPMAN': 'fred:IPMAN', 'WATER': 'fred:TLWSCONS', 'POWER': 'fred:TLPWRCON'}
X = pd.DataFrame({d: tr_level(ser(s)) for d, s in DRV.items()})
EXPECTED = {'DC': ['BFY_IRON', 'BFY_STEEL', 'THERMO', 'ACTUATOR_E', 'SOLENOID', 'CHECK_IRON'],
            'NONRES': ['BFY_IRON', 'BFY_STEEL', 'GLOBE', 'CHECK_IRON', 'THERMO', 'BALL_COPPER', 'ACTUATOR_E'],
            'HOUST': ['FAUCET', 'BALL_COPPER'], 'WTI': ['GATE_STEEL', 'BALL_STEEL', 'CHECK_STEEL', 'BALL_IRON'],
            'IPMAN': list(KIND_LINES), 'WATER': ['GATE_IRON', 'BFY_IRON', 'CHECK_IRON'],
            'POWER': ['BFY_STEEL', 'GLOBE', 'CHECK_STEEL', 'GATE_STEEL']}


# ---------------------------------------------------------------- core estimators
def frame(y, x, L, ip, mask=MASK, end=END):
    """Rows indexed by t: target y[t+L]; regressors x_t, y_t, y_{t-1}, x_{t-1}, ipman_t (ip may be None)."""
    d = pd.DataFrame({'tgt': y.shift(-L), 'x0': x, 'y0': y, 'y1': y.shift(1), 'x1': x.shift(1)}, index=IDX)
    if ip is not None:
        d['ip'] = ip
    m = pd.Series(mask, index=IDX)
    bad = m | m.shift(-L, fill_value=False) | m.shift(1, fill_value=False)
    d = d[~bad & (d.index + pd.DateOffset(months=L) <= end)]
    return d.dropna()


def lp(y, x, L, ip, **kw):
    d = frame(y, x, L, ip, **kw)
    if len(d) < 40:
        return np.nan, np.nan, len(d)
    Xm = sm.add_constant(d.drop(columns='tgt'))
    r = sm.OLS(d.tgt, Xm).fit(cov_type='HAC', cov_kwds={'maxlags': L + 14})
    return float(r.params['x0']), float(r.tvalues['x0']), len(d)


def oos(y, x, L, ip, mask=MASK, end=END, return_errors=False):
    """Expanding-origin direct forecasts, AR vs AR+X. Clark-West HAC t. Returns (cw_t, p, mse_ratio, n, errors)."""
    d = frame(y, x, L, ip, mask=mask, end=end)
    ar_cols, x_cols = ['y0', 'y1'], ['y0', 'y1', 'x0', 'x1']
    e1, e2, f1, f2, when = [], [], [], [], []
    for o in d.index[d.index >= '2017-01-01']:
        tr = d[d.index + pd.DateOffset(months=L) <= o]
        if len(tr) < 36:
            continue
        row = d.loc[[o]]
        for cols, E, Fv in ((ar_cols, e1, f1), (x_cols, e2, f2)):
            A = np.column_stack([np.ones(len(tr)), tr[cols].values])
            b = np.linalg.lstsq(A, tr.tgt.values, rcond=None)[0]
            pr = float(b[0] + row[cols].values[0] @ b[1:])
            Fv.append(pr); E.append(float(row.tgt.iloc[0]) - pr)
        when.append(o)
    if len(e1) < 24:
        return np.nan, np.nan, np.nan, len(e1), None
    e1, e2, f1, f2 = map(np.array, (e1, e2, f1, f2))
    cw = e1 ** 2 - (e2 ** 2 - (f1 - f2) ** 2)
    r = sm.OLS(cw, np.ones(len(cw))).fit(cov_type='HAC', cov_kwds={'maxlags': max(L, 1)})
    t = float(r.tvalues[0])
    errs = pd.DataFrame({'ar': e1, 'arx': e2}, index=when) if return_errors else None
    return t, float(1 - stats.norm.cdf(t)), float(np.mean(e2 ** 2) / np.mean(e1 ** 2)), len(e1), errs


def timing(y, x, nboot=500, block=24):
    ks = range(-9, 10)
    d = pd.DataFrame({f'k{k}': x.shift(k) for k in ks}); d['y'] = y
    d = d[~MASK].dropna()
    if len(d) < 48:
        return dict(kstar=np.nan, c0=np.nan, cstar=np.nan, lo=np.nan, hi=np.nan, leads=False, n=len(d))
    cors = {k: d.y.corr(d[f'k{k}']) for k in ks}
    kstar = max(cors, key=cors.get)
    diffs = []
    n = len(d); nb = int(np.ceil(n / block))
    for _ in range(nboot):
        starts = rng.integers(0, n - block + 1, nb)
        ii = np.concatenate([np.arange(s, s + block) for s in starts])[:n]
        b = d.iloc[ii]
        diffs.append(b.y.corr(b[f'k{kstar}']) - b.y.corr(b['k0']))
    lo, hi = np.percentile(diffs, [5, 95])
    return dict(kstar=kstar, c0=cors[0], cstar=cors[kstar], lo=lo, hi=hi, leads=bool(kstar >= 1 and lo > 0), n=len(d))


# ================================================================= (0) known-answer validation
def synth(shift):
    lvl = ser(DRV['DC'])
    base = np.log(lvl).shift(shift)
    tgt_sd = Y['BFY_IRON'].std()
    out = {}
    for s in (0.05, 0.1, 0.2, 0.3, 0.5):   # pick the monthly noise sd that matches BFY_IRON's transformed sd
        q = np.exp(base + rng.normal(0, s, len(base)))
        out[s] = tr_flow(pd.Series(q, index=IDX))
    s_best = min(out, key=lambda s: abs(out[s].std() - tgt_sd))
    return out[s_best], s_best


ka = {}
for name, sh in (('K1_contemporaneous', 0), ('K2_lag4', 4)):
    ys, s = synth(sh)
    tm = timing(ys, X['DC'])
    t1 = [lp(ys, X['DC'], L, X['IPMAN'])[1] for L in LEADS]
    t3 = [oos(ys, X['DC'], L, X['IPMAN'])[1] for L in LEADS]
    ka[name] = dict(kstar=tm['kstar'], leads=tm['leads'], lo=tm['lo'], hi=tm['hi'],
                    t1_pass=sum(t > 2 for t in t1), t3_pass=sum(p < 0.05 for p in t3 if p == p), noise=s)
    for k_, v_ in ka[name].items():
        record(f'I.KA.{name}.{k_}', v_ if not isinstance(v_, (bool, np.bool_)) else str(v_), '', 'I-validate', 'A-',
               [SRC[DRV['DC']]], f'synthetic outcome from C30 DC level shifted {sh}m + iid log noise (sd {s}), same transform', S)
ka_ok_timing = (not ka['K1_contemporaneous']['leads']) and ka['K1_contemporaneous']['kstar'] == 0 and \
    abs(ka['K2_lag4']['kstar'] - 4) <= 1
record('I.KA.timing_test_valid', str(ka_ok_timing), '', 'I-validate', 'A-', [SRC[DRV['DC']]],
       'rule: K1 k*=0 and not leading; K2 k* within 4+-1', S)
print('known-answer:', ka, 'timing valid:', ka_ok_timing)


# ================================================================= (1) all cells
def run_cells(mask=MASK, end=END, tag='main', need_oos=True):
    rows = []
    for k in Y:
        ydm = Y[k] - Y.mean(axis=1)                       # T4: remove common month shocks
        for dname in X:
            ip = None if dname == 'IPMAN' else X['IPMAN']
            for L in LEADS:
                b, t, n = lp(Y[k], X[dname], L, ip, mask=mask, end=end)
                _, trv, _ = lp(X[dname], Y[k], L, ip, mask=mask, end=end)
                bs, ts, _ = lp(ydm, X[dname], L, ip, mask=mask, end=end)
                cwt, cwp, mr, no, _ = oos(Y[k], X[dname], L, ip, mask=mask, end=end) if need_oos else (np.nan,) * 4 + (None,)
                rows.append(dict(kind=k, driver=dname, L=L, b=b, t=t, n=n, t_rev=trv, b_spec=bs, t_spec=ts,
                                 cw_t=cwt, cw_p=cwp, mse_ratio=mr, n_oos=no, expected=k in EXPECTED[dname]))
    R = pd.DataFrame(rows)
    p1 = 1 - stats.norm.cdf(R.t.fillna(-99))
    R['q'] = multipletests(p1, method='fdr_bh')[1]
    R['T1'] = (R.b > 0) & (R.q < 0.05)
    R['T2'] = R.t > R.t_rev.abs()
    R['T3'] = R.cw_p < 0.05
    R['T4'] = (R.b_spec > 0) & (R.t_spec > 2)
    R['grade'] = np.select([R.T1 & R.T2 & R.T3 & R.T4, R.T1 & R.T2 & R.T3, R.T1 & R.T2], ['CAUSAL-GRADE', 'PREDICTIVE', 'DIRECTIONAL'], 'none')
    R['tag'] = tag
    return R


R = run_cells()
R.to_csv(os.path.join(OUT, 'lead_causal_cells.csv'), index=False)

# timing per pair
TM = pd.DataFrame([dict(kind=k, driver=dn, **timing(Y[k], X[dn])) for k in Y for dn in X])
TM.to_csv(os.path.join(OUT, 'lead_timing.csv'), index=False)

# ================================================================= (2) falsification + per-cell records
R['graded'] = R.grade.isin(['CAUSAL-GRADE', 'PREDICTIVE'])
ct = pd.crosstab(R.expected, R.graded).reindex(index=[True, False], columns=[True, False]).fillna(0).astype(int)
odds, pf = stats.fisher_exact(ct.values, alternative='greater')
srcs_all = sorted({s for v in kind_src.values() for s in v}) + [DRV[d] for d in DRV]
srcs_all = [SRC[s] for s in srcs_all]
sh_exp = ct.loc[True, True] / ct.loc[True].sum(); sh_un = ct.loc[False, True] / ct.loc[False].sum()
record('I.falsify.share_expected', 100 * sh_exp, '%', 'I', 'A', srcs_all, 'share of expected cells graded >= PREDICTIVE', S)
record('I.falsify.share_unexpected', 100 * sh_un, '%', 'I', 'A', srcs_all, 'share of unexpected cells graded >= PREDICTIVE', S)
record('I.falsify.n_expected', int(ct.loc[True].sum()), 'cells', 'I', 'A', srcs_all, 'expected cells (kind x driver x L)', S)
record('I.falsify.n_unexpected', int(ct.loc[False].sum()), 'cells', 'I', 'A', srcs_all, 'unexpected cells', S)
record('I.falsify.fisher_p', pf, 'p', 'I', 'A', srcs_all, 'one-sided Fisher exact, expected > unexpected', S)
record('I.falsify.verdict', 'PASS' if pf < 0.05 else 'FAIL', '', 'I', 'A', srcs_all, 'rule p < 0.05', S)
for g in ['CAUSAL-GRADE', 'PREDICTIVE', 'DIRECTIONAL']:
    record(f'I.count.{g}', int((R.grade == g).sum()), 'cells', 'I', 'A', srcs_all, 'cells of 882 with this grade', S)
record('I.count.T1', int(R.T1.sum()), 'cells', 'I', 'A', srcs_all, 'cells passing T1 (BH q<0.05, b>0)', S)

# best driver per kind x L
rank = {'CAUSAL-GRADE': 3, 'PREDICTIVE': 2, 'DIRECTIONAL': 1, 'none': 0}
R['rk'] = R.grade.map(rank)
best = R.sort_values(['rk', 'mse_ratio'], ascending=[False, True]).groupby(['kind', 'L']).head(1).set_index(['kind', 'L'])
for (k, L), r in best.iterrows():
    sid = kind_src[k] + [DRV[r.driver]]
    src = [SRC[s] for s in sid]
    record(f'I.best.{k}.L{L}.grade', r.grade, '', 'I', 'A', src, 'highest grade, then lowest OOS MSE ratio', S)
    record(f'I.best.{k}.L{L}.driver', r.driver if r.grade != 'none' else '-', '', 'I', 'A', src, 'driver of best cell', S)
    record(f'I.best.{k}.L{L}.b', r.b, 'elasticity', 'I', 'A', src, 'LP: 12m log change of demand at t+L per unit 12m log change of driver at t', S)
    record(f'I.best.{k}.L{L}.mse_ratio', r.mse_ratio, 'ratio', 'I', 'A', src, 'OOS MSE AR+X / AR (lower = driver helps)', S)
# timing records for expected pairs
for _, r in TM.iterrows():
    if r.kind in EXPECTED[r.driver] and r.driver != 'IPMAN':
        src = [SRC[s] for s in kind_src[r.kind] + [DRV[r.driver]]]
        record(f'I.timing.{r.kind}.{r.driver}.kstar', r.kstar, 'months', 'I', 'A', src, 'peak of corr(y_t, x_{t-k}), k=-9..9, masked', S)
        record(f'I.timing.{r.kind}.{r.driver}.leads', str(r.leads), '', 'I', 'A', src, 'k*>=1 and 90% block-bootstrap CI of corr(k*)-corr(0) > 0', S)
        record(f'I.timing.{r.kind}.{r.driver}.cstar', r.cstar, 'r', 'I', 'A', src, 'corr at k*', S)

# ================================================================= (3) sensitivities (grades kept?)
R_nm = run_cells(mask=np.zeros(len(IDX), bool), tag='nomask')
R_pre = run_cells(end=pd.Timestamp('2025-09-01'), tag='pre_binding')
key = ['kind', 'driver', 'L']
main_g = R[R.graded][key]
for nm, RS in (('nomask', R_nm), ('pre_binding', R_pre)):
    RS['graded'] = RS.grade.isin(['CAUSAL-GRADE', 'PREDICTIVE'])
    kept = main_g.merge(RS[key + ['graded']], on=key).graded.mean() if len(main_g) else np.nan
    record(f'I.sens.{nm}.kept_pct', 100 * kept, '%', 'I', 'A', srcs_all, f'share of main >=PREDICTIVE cells still >=PREDICTIVE under {nm}', S)
    RS.to_csv(os.path.join(OUT, f'lead_causal_cells_{nm}.csv'), index=False)
    for (k, L), g in RS.groupby(['kind', 'L']):
        pass
R_all = pd.concat([R, R_nm, R_pre])
robust = R_all[R_all.grade.isin(['CAUSAL-GRADE', 'PREDICTIVE'])].groupby(key).tag.nunique().rename('n_specs').reset_index()
robust = robust[robust.n_specs == 3]
robust.to_csv(os.path.join(OUT, 'lead_causal_robust.csv'), index=False)
record('I.robust.n_cells', len(robust), 'cells', 'I', 'A', srcs_all, '>=PREDICTIVE in main, no-mask and pre-binding', S)
for k in Y:
    rr = robust[robust.kind == k]
    record(f'I.robust.{k}', '; '.join(f'{d} L{l}' for d, l in zip(rr.driver, rr.L)) or 'none', '', 'I', 'A',
           [SRC[s] for s in kind_src[k]], 'cells >=PREDICTIVE in all three specifications', S)

# ================================================================= (4) demand forecast by lead time from T = 2026-09
fc = []
for k in Y:
    q3 = units[k].rolling(3, min_periods=3).sum()
    for L in LEADS:
        r = best.loc[(k, L)]
        use_x = r.grade in ('CAUSAL-GRADE', 'PREDICTIVE')
        dn = r.driver if use_x else 'IPMAN'
        ip = None if dn == 'IPMAN' else X['IPMAN']
        _, _, _, _, errs = oos(Y[k], X[dn], L, ip, return_errors=True)
        col = 'arx' if use_x else 'ar'
        d = frame(Y[k], X[dn], L, ip)
        cols = ['y0', 'y1', 'x0', 'x1'] if use_x else ['y0', 'y1']
        A = np.column_stack([np.ones(len(d)), d[cols].values])
        b = np.linalg.lstsq(A, d.tgt.values, rcond=None)[0]
        now = pd.DataFrame({'y0': [Y[k][END]], 'y1': [Y[k][END - pd.DateOffset(months=1)]],
                            'x0': [X[dn][END]], 'x1': [X[dn][END - pd.DateOffset(months=1)]]})
        yhat = float(b[0] + now[cols].values[0] @ b[1:])
        lo, hi = np.nanpercentile(errs[col], [10, 90]) if errs is not None else (np.nan, np.nan)
        base = q3[END + pd.DateOffset(months=L) - pd.DateOffset(months=12)]
        tgt = END + pd.DateOffset(months=L)
        fc.append(dict(kind=k, L=L, target=str(tgt.date())[:7], model=f'AR+{dn}' if use_x else 'AR', grade=r.grade,
                       units_pm=base * np.exp(yhat) / 3, lo_pm=base * np.exp(yhat + lo) / 3, hi_pm=base * np.exp(yhat + hi) / 3,
                       oos_n=0 if errs is None else len(errs)))
FC = pd.DataFrame(fc)
FC.to_csv(os.path.join(OUT, 'lead_forecast.csv'), index=False)
for _, r in FC.iterrows():
    src = [SRC[s] for s in kind_src[r.kind]]
    for c in ('units_pm', 'lo_pm', 'hi_pm'):
        record(f'I.fc.{r.kind}.L{r.L}.{c}', r[c], 'units/month', 'I-forecast', 'A', src,
               f'{r.model}; 3m-sum units at {r.target} / 3 ({"80% OOS interval" if c != "units_pm" else "point"})', S)
    record(f'I.fc.{r.kind}.L{r.L}.model', r.model, '', 'I-forecast', 'A', src, 'model used', S)
print(R.grade.value_counts().to_string())
print('falsification p', round(pf, 4), 'expected share', round(sh_exp, 3), 'unexpected', round(sh_un, 3))
print('robust cells', len(robust))
```

## lead_causal_data.py

```python
"""Shared data for Â§I (lead_causal.py) and Â§J (stock.py): monthly cleaned units and customs values per valve kind.
Quantity-artifact rule (Â§H): a month is dropped if its unit value < 0.2 x the line's centred 25-month median."""
import numpy as np
import pandas as pd

from mts import taxonomy as T
from mts.peek import load

P, C = load()
SRC = dict(zip(C.series_id, C.source))
END = pd.Timestamp('2026-09-01')
IDX = pd.date_range('2010-01-01', END, freq='MS')
MASK = np.asarray((IDX >= '2020-03-01') & (IDX <= '2021-12-01'))


def ser(sid):
    return P[P.series_id == sid].set_index('date').value.sort_index().reindex(IDX)


def _clean(h):
    q, v = ser(f'imp_q:{h}'), ser(f'imp_v:{h}')
    uv = v / q.where(q > 0)
    bad = uv < 0.2 * uv.rolling(25, center=True, min_periods=12).median()
    return q.where(~bad), v.where(~bad)


KIND_LINES = {k['id']: k['hs10'] for k in T.KINDS if k['hs10'] and k['id'] != 'RELIEF'}
_cl = {h: _clean(h) for hs in KIND_LINES.values() for h in hs}
units = {k: sum(_cl[h][0] for h in hs) for k, hs in KIND_LINES.items()}
values = {k: sum(_cl[h][1] for h in hs) for k, hs in KIND_LINES.items()}
kind_src = {k: [f'imp_q:{h}' for h in hs] for k, hs in KIND_LINES.items()}
```

## ledger.py

```python
"""Evidence ledger: every number that can appear in the MTS deliverable is recorded here, once, with provenance.

Row = claim_id, value, unit, test (H1..H4 / desc), grade (A/A-/B/C/D), sources (paths relative to public_data, ';'),
sha256 (first 12 hex of each source, same order), transform (plain words), script, run_at.
The report renderer may only print numbers it looks up by claim_id, so nothing is typed by hand.
Re-recording a claim_id overwrites the previous row (latest run wins); the CSV is rewritten atomically.
"""
import csv
import datetime as _dt
import hashlib
import os

import prep

OUT = os.path.join(prep.O, 'mts')
os.makedirs(OUT, exist_ok=True)
LEDGER = os.path.join(OUT, 'evidence_ledger.csv')
FIELDS = ['claim_id', 'value', 'unit', 'test', 'grade', 'sources', 'sha256', 'transform', 'script', 'run_at']
_hash_cache = {}


def _sha(path):
    full = path if os.path.isabs(path) else os.path.join(prep.D, path)
    if full not in _hash_cache:
        h = hashlib.sha256()
        with open(full, 'rb') as f:
            for chunk in iter(lambda: f.read(1 << 20), b''):
                h.update(chunk)
        _hash_cache[full] = h.hexdigest()[:12]
    return _hash_cache[full]


def _read():
    if not os.path.exists(LEDGER):
        return {}
    with open(LEDGER, newline='') as f:
        return {r['claim_id']: r for r in csv.DictReader(f)}


def record(claim_id, value, unit, test, grade, sources, transform, script):
    """sources: list of paths relative to public_data (or absolute). value: number or short string."""
    assert grade in ('A', 'A-', 'B', 'C', 'D'), grade
    rows = _read()
    if isinstance(value, float):
        value = f'{value:.6g}'
    rows[claim_id] = dict(claim_id=claim_id, value=value, unit=unit, test=test, grade=grade,
                          sources=';'.join(os.path.relpath(s, prep.D) if os.path.isabs(s) else s for s in sources),
                          sha256=';'.join(_sha(s) for s in sources), transform=transform,
                          script=os.path.basename(script), run_at=_dt.datetime.now().isoformat(timespec='seconds'))
    tmp = LEDGER + '.tmp'
    with open(tmp, 'w', newline='') as f:
        w = csv.DictWriter(f, fieldnames=FIELDS)
        w.writeheader()
        for k in sorted(rows):
            w.writerow(rows[k])
    os.replace(tmp, LEDGER)
    return value


def get(claim_id):
    r = _read().get(claim_id)
    if r is None:
        raise KeyError(f'claim {claim_id} not in ledger: run the script that records it')
    return r


def verify():
    """Re-hash every source; return claim_ids whose source files changed since recording."""
    stale = []
    for cid, r in _read().items():
        for s, h in zip(r['sources'].split(';'), r['sha256'].split(';')):
            if s and _sha(s) != h:
                stale.append(cid)
                break
    return stale
```

## panel.py

```python
"""Build the tidy evidence panel for the MTS pipeline: out/mts/panel.parquet (series_id, date, value) and
out/mts/catalog.csv (one row per series: name, stage, kind, unit, freq, grade, source file, coverage).
Stages follow the data-center order pipeline: S0 hyperscaler capex -> S1 DC construction -> S2 cooling OEM / MEP
contractor backlog -> S3 distributors & valve makers -> S4 valve imports by kind (units, value) -> S5 valve prices.
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.panel
"""
import glob
import json
import os

import numpy as np
import pandas as pd

import chapter_lib as cl
import prep
from mts import taxonomy as T
from mts.ledger import OUT

TR = prep.D + 'census_api/trade/'
rows, cat = [], []


def add(sid, s, name, stage, unit, freq, grade, src, kind=''):
    s = s.dropna()
    s = s[~s.index.duplicated(keep='last')].sort_index()
    if s.empty:
        cat.append(dict(series_id=sid, name=name, stage=stage, kind=kind, unit=unit, freq=freq, grade=grade,
                        source=src, first='', last='', n=0, note='EMPTY: tag/series not found'))
        return
    idx = s.index.to_timestamp() if isinstance(s.index, pd.PeriodIndex) else pd.DatetimeIndex(s.index)
    rows.append(pd.DataFrame({'series_id': sid, 'date': idx, 'value': s.values.astype(float)}))
    cat.append(dict(series_id=sid, name=name, stage=stage, kind=kind, unit=unit, freq=freq, grade=grade, source=src,
                    first=str(idx.min().date()), last=str(idx.max().date()), n=len(s), note=''))


# ---- S4 imports by HS10 (Census, monthly, imports for consumption) --------------------------------------------
codes = json.load(open(TR + 'imports_codes.json'))
kind_of = {h: k['id'] for k in T.KINDS for h in k['hs10']}
for c, desc in codes.items():
    f = f'{TR}imports/{c}.json'
    if not os.path.exists(f):
        continue
    d = json.load(open(f))
    if not d:
        continue
    df = pd.DataFrame(d[1:], columns=d[0])
    dt = pd.to_datetime(df['time'] + '-01')
    q = pd.Series(pd.to_numeric(df['CON_QY1_MO'], errors='coerce').values, index=dt).groupby(level=0).sum()
    v = pd.Series(pd.to_numeric(df['CON_VAL_MO'], errors='coerce').values, index=dt).groupby(level=0).sum()
    unit = df['UNIT_QY1'].iloc[-1]
    src = f'census_api/trade/imports/{c}.json'
    add(f'imp_q:{c}', q, f'Imports {desc[:60]} (qty)', 'S4 imports', unit, 'M', 'A', src, kind_of.get(c, ''))
    add(f'imp_v:{c}', v, f'Imports {desc[:60]} (customs value)', 'S4 imports', 'USD', 'M', 'A', src, kind_of.get(c, ''))

# ---- S5 prices (BLS PPI / import price, via FRED) -----------------------------------------------------------
F = prep.load_fred()
for sid, lab in T.PPI.items():
    if sid in F:
        add(f'fred:{sid}', F[sid], lab, 'S5 prices', 'index', 'M', 'A', f'fred/{sid}.csv')

# ---- S1 construction (Census C30) and context drivers (FRED) -----------------------------------------------
c30 = prep.load_c30_private()
for lab, s in c30.items():
    add(f'c30:{lab}', s, f'C30 private put-in-place: {lab}', 'S1 construction', 'USD m SAAR', 'M', 'A-',
        'projects/c30/privsatime.xlsx')
for sid, lab, st in [('PNRESCONS', 'Private nonresidential construction', 'S1 construction'),
                     ('TLPWRCON', 'Construction: power', 'S1 construction'),
                     ('TLWSCONS', 'Construction: water supply', 'S1 construction'),
                     ('TLSWDCON', 'Construction: sewage & waste', 'S1 construction'),
                     ('TLMFGCONS', 'Construction: manufacturing', 'S1 construction'),
                     ('IPMAN', 'Industrial production: manufacturing', 'context'),
                     ('HOUST', 'Housing starts', 'context'), ('DCOILWTICO', 'WTI crude price', 'context')]:
    if sid in F:
        s = F[sid].resample('MS').mean() if sid == 'DCOILWTICO' else F[sid]
        add(f'fred:{sid}', s, lab, st, 'native', 'M', 'A-', f'fred/{sid}.csv')

# ---- SEC XBRL (audited): capex (S0), RPO/backlog (S2), revenue (S3) ---------------------------------------
CAPEX_TAGS = ['PaymentsToAcquirePropertyPlantAndEquipment', 'PaymentsToAcquireProductiveAssets']
REV_TAGS = ['Revenues', 'RevenueFromContractWithCustomerExcludingAssessedTax', 'SalesRevenueNet']
RPO_TAGS = ['RevenueRemainingPerformanceObligation']


def sec_instant(ticker, tags):
    g = json.load(open(cl.facts_path(ticker)))['facts'].get('us-gaap', {})
    for tag in tags:
        u = g.get(tag, {}).get('units', {}).get('USD', [])
        u = [x for x in u if 'start' not in x and str(x.get('form', '')).startswith('10')]
        if u:
            df = pd.DataFrame(u)
            df['end'] = pd.to_datetime(df['end']); df['filed'] = pd.to_datetime(df['filed'])
            df = df.sort_values('filed').groupby('end').last()
            return df['val'].astype(float).rename(tag), tag
    return pd.Series(dtype=float), None


def sec_src(t):
    return os.path.relpath(cl.facts_path(t), prep.D)


for t in ['MSFT', 'GOOGL', 'AMZN', 'META']:
    add(f'sec_capex:{t}', cl.sec_flow_quarterly(t, CAPEX_TAGS), f'{t} capex (cash, quarterly)', 'S0 hyperscaler capex',
        'USD', 'Q', 'B', sec_src(t))
for t, role in [('VRT', 'cooling/power OEM'), ('EME', 'MEP contractor'), ('FIX', 'MEP contractor')]:
    s, tag = sec_instant(t, RPO_TAGS)
    if len(s):
        s.index = pd.DatetimeIndex(s.index).to_period('Q')
    add(f'sec_rpo:{t}', s, f'{t} remaining performance obligations ({role})', 'S2 OEM/contractor backlog', 'USD', 'Q',
        'B', sec_src(t))
for t, role in [('VRT', 'cooling/power OEM'), ('EME', 'MEP contractor'), ('FIX', 'MEP contractor'),
                ('FERG', 'distributor (plumbing/HVAC/waterworks)'), ('CNM', 'distributor (waterworks)'),
                ('DNOW', 'distributor (PVF, energy)'), ('MRC', 'distributor (PVF, energy)'),
                ('WTS', 'valve maker (plumbing/HVAC)'), ('MWA', 'valve maker (waterworks)'),
                ('ZWS', 'valve maker (plumbing)'), ('FLS', 'valve maker (engineered/process)'),
                ('EMR', 'valve/automation maker'), ('CR', 'valve maker (process flow)')]:
    try:
        # per quarter, the largest positive value across revenue tags (FLS reports 'Revenues' = 0 from 2024; prep.py note)
        per_tag = []
        for tag in REV_TAGS:
            try:
                per_tag.append(cl.sec_flow_quarterly(t, [tag]))
            except (KeyError, ValueError):
                pass
        rev = pd.concat(per_tag, axis=1).where(lambda x: x > 0).max(axis=1)
        add(f'sec_rev:{t}', rev, f'{t} revenue ({role})', 'S3 makers & distributors',
            'USD', 'Q', 'B', sec_src(t))
    except FileNotFoundError:
        cat.append(dict(series_id=f'sec_rev:{t}', name=t, stage='S3', unit='USD', freq='Q', grade='B', source='',
                        n=0, note='MISSING file'))

panel = pd.concat(rows, ignore_index=True)
panel.to_parquet(os.path.join(OUT, 'panel.parquet'), index=False)
C = pd.DataFrame(cat)
C.to_csv(os.path.join(OUT, 'catalog.csv'), index=False)
print(f'panel rows={len(panel):,} series={panel.series_id.nunique()} catalog={len(C)}')
print(C.groupby(['stage', 'grade']).size().to_string())
bad = C[C.n == 0]
if len(bad):
    print('EMPTY/MISSING:\n' + bad[['series_id', 'note']].to_string(index=False))
```

## peek.py

```python
"""Context-safe inspection of the MTS panel. Output is bounded (one line per series), so raw data never floods context.

  peek cat [regex]            catalog rows whose id/name/stage/kind match regex
  peek stats <regex> [...]    per series: n, coverage, last value, 12m (or 4q) sum/mean in boom window vs baseline,
                              growth, and the boom-window CAGR. Monthly flows are summed; indices/levels are averaged.
  peek path <series_id> [--q] compact path: one value per quarter (mean of months), boom window plus 4 baseline quarters
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.peek stats 'imp_q:84818030(30|75)'
"""
import os
import re
import sys

import numpy as np
import pandas as pd

from mts.ledger import OUT

BOOM = ('2022-10-01', '2026-09-30')
BASE = ('2018-10-01', '2022-09-30')
FLOW_PREFIX = ('imp_q:', 'imp_v:', 'sec_capex:', 'sec_rev:')   # summed; everything else averaged


def load():
    P = pd.read_parquet(os.path.join(OUT, 'panel.parquet'))
    C = pd.read_csv(os.path.join(OUT, 'catalog.csv')).fillna('')
    return P, C


def window_stats(s, sid):
    flow = sid.startswith(FLOW_PREFIX)
    agg = (lambda x: x.sum()) if flow else (lambda x: x.mean())
    b = s[(s.index >= BOOM[0]) & (s.index <= BOOM[1])]
    a = s[(s.index >= BASE[0]) & (s.index <= BASE[1])]
    # coverage rule: a flow window counts only if fully observed (12 months, or 4 quarters for quarterly series);
    # otherwise NaN (an empty or partial sum is not a zero / smaller flow). Levels need >= 1 obs.
    per = 4 if sid.startswith(('sec_capex:', 'sec_rev:')) else 12

    def agg_w(x, nyears=1):
        if flow and len(x) < per * nyears:
            return np.nan
        return agg(x) if len(x) else np.nan
    yrs = {}
    for k, (lo, hi) in enumerate([('2022-10-01', '2023-09-30'), ('2023-10-01', '2024-09-30'),
                                   ('2024-10-01', '2025-09-30'), ('2025-10-01', '2026-09-30')]):
        x = s[(s.index >= lo) & (s.index <= hi)]
        yrs[f'Y{k + 1}'] = agg_w(x)
    base_annual = agg_w(a, 4) / 4 if flow else agg_w(a)
    boom_annual = agg_w(b, 4) / 4 if flow else agg_w(b)
    cagr = (yrs['Y4'] / yrs['Y1']) ** (1 / 3) - 1 if yrs['Y1'] and yrs['Y1'] > 0 else np.nan
    return dict(flow=flow, n_boom=len(b), base_ann=base_annual, boom_ann=boom_annual,
                boom_vs_base=boom_annual / base_annual - 1 if base_annual else np.nan, cagr_Y1_Y4=cagr, **yrs)


def fmt(x):
    if isinstance(x, str) or pd.isna(x):
        return str(x)
    ax = abs(x)
    return f'{x / 1e9:.2f}B' if ax >= 1e9 else f'{x / 1e6:.2f}M' if ax >= 1e6 else f'{x / 1e3:.1f}k' if ax >= 1e4 else f'{x:.3g}'


def main(argv):
    P, C = load()
    cmd = argv[0] if argv else 'cat'
    if cmd == 'cat':
        rx = re.compile(argv[1] if len(argv) > 1 else '.', re.I)
        m = C[C.apply(lambda r: bool(rx.search(' '.join(map(str, r.values)))), axis=1)]
        print(m[['series_id', 'stage', 'kind', 'grade', 'freq', 'first', 'last', 'n', 'name']].to_string(index=False, max_colwidth=60))
        return
    if cmd == 'stats':
        rx = re.compile('|'.join(argv[1:]))
        out = []
        for sid, g in P[P.series_id.str.contains(rx)].groupby('series_id'):
            s = g.set_index('date').value.sort_index()
            st = window_stats(s, sid)
            out.append(dict(series_id=sid, last=str(s.index.max().date()), **{k: (fmt(v) if k not in ('boom_vs_base', 'cagr_Y1_Y4') else f'{100 * v:+.0f}%' if pd.notna(v) else 'nan') for k, v in st.items()}))
        print(pd.DataFrame(out).to_string(index=False) if out else 'no match')
        return
    if cmd == 'path':
        sid = argv[1]
        s = P[P.series_id == sid].set_index('date').value.sort_index()
        flow = sid.startswith(FLOW_PREFIX)
        q = (s.resample('QS').sum() if flow else s.resample('QS').mean())
        q = q[(q.index >= '2021-10-01') & (q.index <= BOOM[1])]
        print(sid, '(quarterly ' + ('sum' + ')' if flow else 'mean)'))
        print('  '.join(f'{d.year}Q{(d.month - 1) // 3 + 1}:{fmt(v)}' for d, v in q.items()))
        return
    print(__doc__)


if __name__ == '__main__':
    main(sys.argv[1:])
```

## report.py

```python
"""Render reports/US_Valve_MTS_Demand_Pipeline_DC.md from the evidence ledger. Every number is a ledger lookup
(claim id shown in the evidence appendix); the only literals are labels, rules and the window definitions.
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.report
"""
import math
import os

import prep
from mts import taxonomy as T
from mts.ledger import _read, record, verify

S = __file__
L = _read()
REP = os.path.join(os.path.dirname(prep.O.rstrip('/')), '..', 'reports', 'US_Valve_MTS_Demand_Pipeline_DC.md')
used = []


def v(cid):
    used.append(cid)
    return L[cid]['value']


def f(cid, kind='num', nd=0):
    x = v(cid)
    try:
        x = float(x)
    except ValueError:
        return x
    if math.isnan(x):
        return 'n/a'
    if kind == 'pct':
        return f'{x:+.{nd}f}%'
    if kind == 'usd':
        return f'${x / 1e9:.2f}B' if abs(x) >= 1e9 else f'${x / 1e6:.0f}M'
    if kind == 'k':
        return f'{x / 1e3:,.0f}k' if abs(x) >= 1e4 else f'{x:,.0f}'
    return f'{x:.{nd}f}'


def num(cid):
    used.append(cid)
    return float(L[cid]['value'])


def growth(a, b):
    return 100 * (num(b) / num(a) - 1)


# ---- derived claims for the H2 supplement (recorded so they are auditable) ----------------------------------
nr0 = num('H2.EME.nonres_growth_pct')
fix_g = growth('T.FIX.rpo.2022-12-31', 'T.FIX.rpo.2026-09-30')
vrt_g = growth('T.VRT.backlog.2022-12-31', 'T.VRT.backlog.2025-12-31')
src = 'sec_text_extracts/dc_pipeline_backlog_extract_20261120.json'
record('H2s.FIX.growth_pct', fix_g, '%', 'H2-supp', 'B', [src], 'FIX RPO 2022-12-31 -> 2026-09-30 (filing text)', S)
record('H2s.VRT.growth_pct', vrt_g, '%', 'H2-supp', 'C', [src], 'VRT backlog 2022-12-31 -> 2025-12-31 (10-K Item 1)', S)
L = _read()

stale = verify()
out = []
w = out.append

w('# U.S. make-to-stock valve demand: the data-center order pipeline by valve kind (2022-10 to 2026-09)\n')
w('**Date:** 2026-11-20. **Pre-registration:** `FEYNMAN_AUDIT_PROGRESS.md` Â§H (written before any `mts/` script ran). '
  '**Evidence:** every number below is a lookup in `valve_eda/out/mts/evidence_ledger.csv` (claim id, value, source file '
  '+ sha256, transform, script); none is typed by hand. ' +
  (f'**Ledger check:** {len(stale)} claims have changed sources: {", ".join(stale[:5])}.' if stale else
   '**Ledger check:** all source hashes verified unchanged at render time.') + '\n')
w('**Inputs:** the two Copilot reports of 2026-11-20 (fulfilment models and lead times; data-center addendum) were used '
  'for the valve-kind taxonomy and the fulfilment-model map, each mapping cited in `mts/taxonomy.py`. Their market-size '
  'figures (Precedence, MarketsandMarkets, IMARC, Mordor) are grade D and enter no test.\n')

w('## 0. Bottom line\n')
w(f"1. **The order pipeline upstream of valves is real and measured.** From the 2022-10..2023-09 year (Y1) to the "
  f"2025-10..2026-09 year (Y4): C30 data-center construction {f('U.c30:Data center.Y1', 'k')} â†’ "
  f"{f('U.c30:Data center.Y4', 'k')} $M SAAR (A-). Backlogs, 2022Q4 â†’ latest: EMCOR RPO {f('H2.EME.rpo_growth_pct', 'pct')} "
  f"(B, XBRL), Comfort Systems RPO {f('H2s.FIX.growth_pct', 'pct')} (B, text, through 2026-09), Vertiv backlog "
  f"{f('H2s.VRT.growth_pct', 'pct')} (C, through 2025-12). Private nonresidential construction rose "
  f"{f('H2.EME.nonres_growth_pct', 'pct')} over the same window. H2 verdict (pre-registered on XBRL only): EMCOR "
  f"**{v('H2.EME.status')}**; FIX and VRT are not XBRL-tagged, so H2 is **incomplete**. Their text figures agree.")
w(f"2. **One valve kind shows it in volume: butterfly valves.** Import units, boom window vs baseline: iron "
  f"{f('H3.shift.8481803030', 'pct')}, steel {f('H3.shift.8481803075', 'pct')}. Relative to gate/globe valves, the "
  f"butterfly PPI ramps from {f('H1.bfy_vs_gateglobe.relprice_2023', 'pct', 1)} (2023) to "
  f"{f('H1.bfy_vs_gateglobe.relprice_2026', 'pct', 1)} (2026) vs 2019 (corrected t "
  f"{f('H1.bfy_vs_gateglobe.corrected_t', nd=1)}). Against ball valves it is not significant (corrected t "
  f"{f('H1.bfy_vs_ball.corrected_t', nd=1)}). H1 therefore passes by the pre-registered rule "
  f"(**{v('H1.verdict')}**) but **{v('H1.verdict_corrected')}** once the t-statistic includes the pre-trend's "
  f"uncertainty (Â§4). Butterfly volume and relative price rise together. That is what a demand shift produces; a "
  f"supply shock would raise price and cut volume. This is an inference, not a test.")
w(f"3. **The other 'data-center' valve kinds are not distinguishable from controls.** The exposed set was fixed from "
  f"the addendum before any monthly path was examined. On raw data it does not separate from the controls (exact "
  f"permutation p {f('H3.all.p_exact', nd=2)}; without butterfly p {f('H3.excl_butterfly.p_exact', nd=2)}). After a "
  f"quantity-artifact rule added post hoc, p is {f('H3.clean_all.p_exact', nd=3)}. Without butterfly and without the "
  f"housing-driven faucet control it is p {f('H3.clean_excl_butterfly_no_faucet.p_exact', nd=2)}. Thermostatic "
  f"valves ({f('H3c.shift.8481809045', 'pct')}) began rising in 2021, before the boom.")
w(f"4. **A valve maker confirms the mechanism in its own filing.** Watts' 10-Q for 2026-09 reports organic sales "
  f"+{f('T.WTS.q3_2026.organic_dc_0', nd=1)}% in the quarter for the segment discussed just before Europe (Americas, "
  f"by the 10-Q's segment order; the segment name is inferred, the sentence is quoted), \"primarily due to incremental "
  f"volume driven by data center growth\". It also reports \"strategic inventory investments to support data center demand\" (C). That is the "
  f"stranger-to-runner switch to make-to-stock described in the field interviews, now in a primary source.")
w("5. **Supply binds from about 2025-10** (Â§E4). From then on import units measure supply, not demand; the "
  "demand signal shifts to relative prices, backlogs and inventory builds.\n")

w('## 1. Data, window and trust grades\n')
w('- **Boom window:** 2022-10..2026-09 (48 months: Y1..Y4). **Baseline:** 2018-10..2022-09. **Break** for '
  'difference-in-differences: 2023-01.')
w('- **Grades** (fixed in Â§H): **A** official, monthly, product-specific (Census HS10 imports, BLS PPI); **A-** official '
  'but not valve-specific (C30, construction); **B** audited SEC filings (XBRL, or the RPO note in the 10-K/Q); '
  '**C** company narrative and unaudited backlog; **D** commercial market research (reported, never tested).')
w('- **Why imports carry volume:** they are the only official monthly product-level valve volume. Domestic output by '
  'product is in the Economic Census (5-yearly) and ASM only. Imports therefore measure the imported share of each '
  'kind, which for butterfly and ball valves is the bulk of catalogue MTS volume (China and other origins, Â§E3).')
w('- **Tools built for this analysis** (`valve_eda/mts/`):')
w('  - `panel.py`: tidy panel of 166 series plus `catalog.csv`;')
w('  - `peek.py`: bounded summaries, so raw data stays out of context;')
w('  - `ledger.py`: the evidence ledger with source hashes;')
w('  - `tests_h.py`: the pre-registered tests;')
w('  - `text_facts.py`: regex extraction from the SEC filing text;')
w('  - `figures.py` and `report.py`.\n')

w('## 2. The order pipeline, stage by stage\n')
w('```mermaid\nflowchart LR\n'
  f'  S0["S0 Hyperscaler capex (B)<br/>MSFT 4q: {f("U.sec_capex:MSFT.Y1", "usd")} â†’ {f("U.sec_capex:MSFT.Y4", "usd")}"] --> '
  f'S1["S1 DC construction C30 (A-)<br/>{f("U.c30:Data center.Y1", "k")} â†’ {f("U.c30:Data center.Y4", "k")} $M SAAR"]\n'
  f'  S1 --> S2["S2 MEP / cooling OEM backlog (B/C)<br/>EME {f("H2.EME.rpo_growth_pct", "pct")}, FIX {f("H2s.FIX.growth_pct", "pct")}, VRT {f("H2s.VRT.growth_pct", "pct")}"]\n'
  f'  S2 --> S3["S3 Valve makers & distributors (B/C)<br/>Watts: DC volume + inventory build (2026)"]\n'
  f'  S3 --> S4["S4 MTS imports by kind (A)<br/>iron butterfly {f("H3.shift.8481803030", "pct")}, steel {f("H3.shift.8481803075", "pct")}"]\n'
  f'  S4 --> S5["S5 Prices (A)<br/>butterfly vs gate/globe 2026 {f("H1.bfy_vs_gateglobe.relprice_2026", "pct", 1)}"]\n```\n')
w('Timing, which is a model and not evidence (Â§H4): imports in month t correspond to orders placed about 3 months '
  'earlier (range 2â€“5: factory runner lead time of 4â€“8 weeks plus 4â€“6 weeks of ocean transit). The boom-window '
  'imports were therefore ordered about 2022-07..2026-06. Valves embedded in chillers and CDUs are bought by the '
  'equipment OEM and ship behind 35â€“40-week chiller lead times (addendum Â§4, C). They are inside S2 backlogs, and '
  'counting them again at S4 would double-count.\n')
w('![Order pipeline](figures/m1_dc_order_pipeline.png)\n')

w('### Stage table (Y1 = 2022-10..2023-09, Y4 = 2025-10..2026-09; flows are 4-quarter sums, levels are averages)\n')
w('| Stage | Series | Grade | Baseline (annual) | Y1 | Y4 | Y4 vs Y1 |')
w('|---|---|---|---|---|---|---|')
stages = [('S0', 'sec_capex:MSFT', 'Microsoft capex'), ('S0', 'sec_capex:GOOGL', 'Alphabet capex'),
          ('S0', 'sec_capex:AMZN', 'Amazon capex'), ('S0', 'sec_capex:META', 'Meta capex'),
          ('S1', 'c30:Data center', 'C30 data center ($M SAAR)'), ('S1', 'fred:TLPWRCON', 'Construction: power'),
          ('S1', 'fred:TLWSCONS', 'Construction: water supply'), ('S1', 'fred:PNRESCONS', 'Private nonresidential (control)'),
          ('S2', 'sec_rpo:EME', 'EMCOR RPO'), ('S3', 'sec_rev:WTS', 'Watts revenue'), ('S3', 'sec_rev:MWA', 'Mueller Water revenue'),
          ('S3', 'sec_rev:ZWS', 'Zurn Elkay revenue'), ('S3', 'sec_rev:FERG', 'Ferguson revenue'),
          ('S3', 'sec_rev:CNM', 'Core & Main revenue'), ('S3', 'sec_rev:DNOW', 'DNOW revenue'), ('S3', 'sec_rev:MRC', 'MRC revenue'),
          ('S3', 'sec_rev:FLS', 'Flowserve revenue'), ('S3', 'sec_rev:VRT', 'Vertiv revenue'), ('S3', 'sec_rev:FIX', 'Comfort Systems revenue'),
          ('S3', 'sec_rev:EME', 'EMCOR revenue')]
for st, sid, lab in stages:
    if f'U.{sid}.Y1' not in L:
        continue
    kind = 'usd' if sid.startswith('sec') else 'k'
    n = int(float(v(f'U.{sid}.n_boom')))
    g = growth(f'U.{sid}.Y1', f'U.{sid}.Y4')
    cov = '' if n >= (16 if sid.startswith('sec') else 48) else f' (coverage {n} obs; partial years shown n/a)'
    gs = 'n/a' if math.isnan(g) else f'{g:+.0f}%'
    w(f"| {st} | {lab}{cov} | {L[f'U.{sid}.Y1']['grade']} | {f(f'U.{sid}.base_ann', kind)} | {f(f'U.{sid}.Y1', kind)} | "
      f"{f(f'U.{sid}.Y4', kind)} | {gs} |")
w('\nCompany revenue is total company: it mixes segments, pricing and acquisitions, so it is context, not a valve '
  'measure (v2 Â§4.6 G3). MRC Global combined with DNOW (announced 2025-06): MRC\'s series ends early, and DNOW\'s Y4 '
  'jump is the merger, not demand. Vertiv, EMCOR and Comfort Systems revenue are shown because they sit at S2, not '
  'because they are valve sales.\n')

w('## 3. Pipeline by valve kind (make-to-stock first)\n')
up_rising = []
w('Units are imports per month (12-month sum / 12). Each row carries a two-part mechanical label:')
w('- **Level:** the cleaned boom-vs-baseline change in log 12-month units. Up â‰¥ +20%, down â‰¤ âˆ’20%, otherwise flat.')
w('- **Trajectory:** the units CAGR from Y1 to Y4. Rising â‰¥ +5% a year, falling â‰¤ âˆ’5%, otherwise steady.')
w('A kind can sit above its baseline and still be falling inside the window (for example, a 2023â€“24 spike that has '
  'since faded). The fulfilment model and DC layer come from the Copilot reports, with sections cited in '
  '`mts/taxonomy.py`.\n')
w('| Kind | Fulfilment model | DC layer | HS10 | Units/mo Y1 â†’ Y4 | Units CAGR | Unit value Î” 2022-09â†’2026-09 | Shift vs baseline | PPI CAGR Y1â†’Y4 | Data quality | Label |')
w('|---|---|---|---|---|---|---|---|---|---|---|')
for k in T.KINDS:
    ppi = f(f'K.{k["id"]}.ppi.cagr', 'pct', 1) if f'K.{k["id"]}.ppi.cagr' in L else 'â€“'
    if not k['hs10']:
        w(f"| {k['name']} | {k['model']} | {k['dc_layer']} | â€“ (domestic) | â€“ | â€“ | â€“ | â€“ | {ppi} | price only | â€“ |")
        continue
    for h in k['hs10']:
        p = f'K.{k["id"]}.{h}.imp_q'
        y1, y4 = num(p + '.Y1') / 12, num(p + '.Y4') / 12
        sh = num(f'H3c.shift.{h}')
        dq = v(f'DQ.{h}.unitvalue_break')
        nb = int(float(v(f'H3c.bad_months.{h}')))
        dqs = ('units break, not comparable' if dq != 'ok' else 'ok') + (f'; {nb} artifact months removed' if nb else '')
        cg = num(p + '.cagr')
        traj = 'rising' if cg >= 5 else 'falling' if cg <= -5 else 'steady'
        lvl = 'up' if sh >= 20 else 'down' if sh <= -20 else 'flat'
        lab = 'n/a (break)' if dq != 'ok' else f'{lvl}, {traj}'
        if dq == 'ok' and lvl == 'up' and traj == 'rising':
            up_rising.append(f"{k['id']} {h}")
        uvc_id = f"K.{k['id']}.{h}.unitvalue_chg_pct"
        w(f"| {k['name']} ({k['role']}) | {k['model']} | {k['dc_layer']} | {h} | {y1:,.0f} â†’ {y4:,.0f} | "
          f"{f(p + '.cagr', 'pct', 1)} | {f(uvc_id, 'pct')} | {sh:+.0f}% | {ppi} | {dqs} | **{lab}** |")
w('\n![Units by kind](figures/m2_units_by_kind.png)\n')
w(f"**Kinds that are both up and rising:** {', '.join(up_rising)}. Of these:")
w('- **Butterfly (iron and steel):** the only kinds with independent support, from relative price (H1, against '
  'gate/globe valves) and from the manufacturer interviews.')
w('- **Iron gate valves (the AWWA resilient-wedge kind):** a waterworks line. Their rise fits water-infrastructure '
  'spending (construction: water supply, Â§2) as well as data-center make-up water. No series separates the two, '
  'so the DC link is **not established**.')
w('- **Thermostatic valves:** started rising in 2021, before the boom.\n')
w('**How to read a row as a pipeline** (mechanism from the field interviews; measured parts flagged):')
w('1. Demand reaches the importer about 3 months before the import month. This is the Â§H4 model, not a measurement.')
w('2. A stranger SKU becoming a runner forces a one-off pipeline fill: new cover Ã— new rate, plus stock in transit. '
  'This shows as a surge above the eventual steady rate.')
w('3. Once capacity binds (from 2025-10, Â§E4), unit values rise. Customs unit value mixes price, size mix and '
  'tariff-exclusive value, so it is weak evidence on its own.\n')

w('## 4. Pre-registered tests: results, corrections and deviations\n')
w('### H1. Butterfly price premium (BLS PPI, A)\n')
w('| Contrast | Months pre/post | Pre-registered effect (t) | Corrected t (incl. trend uncertainty) | Common-trend shift (t) | 2023 | 2024 | 2025 | 2026 (vs 2019) |')
w('|---|---|---|---|---|---|---|---|---|')
for tag, lab in [('bfy_vs_gateglobe', 'butterfly / gates-globes'), ('bfy_vs_ball', 'butterfly / ball'),
                 ('waterworks_vs_gateglobe', 'waterworks / gates-globes (secondary)'), ('waterworks_vs_ball', 'waterworks / ball (secondary)')]:
    w(f"| {lab} | {f(f'H1.{tag}.n_pre')}/{f(f'H1.{tag}.n_post')} | {f(f'H1.{tag}.effect_pct', 'pct', 1)} ({f(f'H1.{tag}.t', nd=1)}) | "
      f"{f(f'H1.{tag}.corrected_t', nd=1)} | {f(f'H1.{tag}.robust_shift_pct', 'pct', 1)} ({f(f'H1.{tag}.robust_t', nd=1)}) | "
      + ' | '.join(f(f'H1.{tag}.relprice_{y}', 'pct', 1) for y in (2023, 2024, 2025, 2026)) + ' |')
w(f"\n- **Verdicts:** pre-registered rule **{v('H1.verdict')}**; with the corrected standard error "
  f"**{v('H1.verdict_corrected')}** (fails against ball valves).")
w('- **Disclosed correction:** the registered t ignored the uncertainty of the extrapolated pre-trend. The corrected '
  'model fits separate pre and post intercepts and slopes; it gives the same point estimate and a delta-method HAC standard error.')
w('- **Common-trend specification:** it misses the effect because the premium is a ramp from 2023, not a step, and a '
  'trend fitted across both periods absorbs a ramp.')
w(f"- **Waterworks/AWWA:** near 2019 levels through 2025 ({f('H1.waterworks_vs_gateglobe.relprice_2025', 'pct', 1)}), "
  f"then a single step in early 2026 (2026 mean {f('H1.waterworks_vs_gateglobe.relprice_2026', 'pct', 1)} vs 2019; "
  f"see m3), not a ramp. That fits a one-off price action (tariffs or a list-price change) better than data-center "
  f"demand, so it is **not established**.\n")
w('![Relative PPI](figures/m3_relative_ppi.png)\n')
w('### H2. Backlog upstream of valves\n')
w(f"- **EMCOR (XBRL RPO, B):** {f('H2.EME.rpo_start', 'usd')} â†’ {f('H2.EME.rpo_end', 'usd')} "
  f"({f('H2.EME.rpo_growth_pct', 'pct')}) against nonresidential construction {f('H2.EME.nonres_growth_pct', 'pct')}; "
  f"gap {f('H2.EME.gap_pp', nd=0)} pp, **{v('H2.EME.status')}**. Cross-check: the 10-K text states "
  f"{f('T.EME.rpo_text.2022-12-31', 'usd')} at 2022-12-31, consistent with XBRL.")
w(f"- **Comfort Systems and Vertiv:** {v('H2.FIX.status')}. *Supplement, a disclosed deviation that does not change "
  f"the verdict:*")
w(f"  - Comfort Systems RPO, from the audited note in the 10-K/Q text: {f('T.FIX.rpo.2022-12-31', 'usd')} â†’ "
  f"{f('T.FIX.rpo.2023-12-31', 'usd')} â†’ {f('T.FIX.rpo.2024-12-31', 'usd')} â†’ {f('T.FIX.rpo.2025-12-31', 'usd')} â†’ "
  f"{f('T.FIX.rpo.2026-09-30', 'usd')} (2026-09). The filing names data centers as the driver from FY2023 on "
  f"(FY2022: {v('T.FIX.dc_attribution.2022-12-31')}; FY2023: {v('T.FIX.dc_attribution.2023-12-31')}).")
w(f"  - Vertiv estimated order backlog, from the 10-K Item 1 (C): {f('T.VRT.backlog.2021-12-31', 'usd')} (2021) â†’ "
  f"{f('T.VRT.backlog.2022-12-31', 'usd')} â†’ {f('T.VRT.backlog.2023-12-31', 'usd')} â†’ {f('T.VRT.backlog.2024-12-31', 'usd')} â†’ "
  f"{f('T.VRT.backlog.2025-12-31', 'usd')} (2025). For 2026-09: {v('T.VRT.backlog.2026-09-30')}.")
w('  - **Extraction check:** the first Vertiv parse picked up net sales instead of backlog. It was caught and fixed '
  'before reporting (see `text_facts.py`).\n')
w('### H3. Units, exposed vs control (exploratory: the HS10 scan had already been seen)\n')
w('| Specification | Exposed âˆ’ control (log points) | Exact permutation p | Assignments |')
w('|---|---|---|---|')
for tag, lab in [('all', 'Raw, all exposed vs all controls'), ('excl_butterfly', 'Raw, exposed without butterfly'),
                 ('clean_all', 'Cleaned, all exposed'), ('clean_excl_butterfly', 'Cleaned, without butterfly'),
                 ('clean_no_faucet', 'Cleaned, no faucet control'), ('clean_excl_butterfly_no_faucet', 'Cleaned, without butterfly, no faucet control')]:
    w(f"| {lab} | {f(f'H3.{tag}.diff_log', nd=3)} | {f(f'H3.{tag}.p_exact', nd=3)} | {f(f'H3.{tag}.n_perm')} |")
w(f"\n- **Cleaning rule, added post hoc and disclosed:** a month is dropped if its unit value is below 0.2Ã— the "
  f"line's centred 25-month median. It removed {f('H3c.bad_months.8481302010')} months of iron check valves: the "
  f"2021â€“22 spike at about $9 a unit against about $117 normally, a quantity misreport.")
w('- **What it does to the result:** cleaning moves the result from non-significant to significant. That is a '
  'forking path, so H3 remains exploratory.')
ranked = sorted(T.H3_EXPOSED, key=lambda h: -num(f'H3c.shift.{h}'))
w(f"- **What the set test does and does not show:** H3 tests the exposed set as a whole, not single lines. Within the "
  f"exposed set, the two largest cleaned shifts are {ranked[0]} ({f(f'H3c.shift.{ranked[0]}', 'pct')}) and {ranked[1]} "
  f"({f(f'H3c.shift.{ranked[1]}', 'pct')}). Once both butterfly lines are removed, the set result depends on the "
  f"specification (p {f('H3.clean_excl_butterfly.p_exact', nd=2)} to {f('H3.excl_butterfly.p_exact', nd=2)}).")
w('- **Safety/relief valves (8481400000):** a permanent unit-value break in 2021-07, so their units are not comparable '
  'across it.\n')

w('## 5. What is established, what is not, and the gaps\n')
w('| Claim | Status | Evidence (grade) |')
w('|---|---|---|')
w('| The DC order pipeline upstream of valves grew far faster than nonresidential construction | **Established (descriptive)** | C30 (A-), EMCOR XBRL RPO (B), FIX RPO note (B), Vertiv backlog (C) |')
w('| Butterfly valves carry the DC demand among MTS kinds | **Supported** in volume (units), price (vs gate/globe) and field interviews; not significant vs ball PPI | HS10 (A), PPI (A), field |')
w('| A valve maker is stocking (MTS) for data-center demand | **Documented** in a primary filing | Watts 10-Q 2026-09 (C) |')
w('| Solenoid, iron check, electric actuator, thermostatic valves are DC-driven | **Not established** (inseparable from controls; thermostatic pre-dates the boom) | HS10 (A) |')
w(f"| AWWA/waterworks is the DC MTS pocket (addendum Â§7) | **Not established**. Iron gate imports are up "
  f"({f('H3c.shift.8481803010', 'pct')}) and rising, but water-supply construction also rose; the 2026 price step is a "
  f"one-off; there is no domestic volume series | HS10 (A), PPI (A), C30 water (A-) |")
w('| Indirect DC demand (gas turbines, pipelines) is MTO/ETO, not MTS | Consistent (the addendum and Â§0.1 of v2); not tested here | C |')
w('| Market sizes ($0.31B â†’ $1.15B U.S. DC valves, etc.) | Not used | D |')
w('\n**Gaps that limit every conclusion above:**')
w('1. There is no official monthly series of domestic shipments by valve type; imports cover the imported share only.')
w('2. HS10 lines are not DC-specific: butterfly valves also serve HVAC, water and fabs.')
w('3. From 2025-10, units measure supply.')
w('4. Hyperscaler capex is global and includes servers.')
w('5. Watts gives no DC share for 2026 in the extracted text; the about-3% 2025 figure is from `VALVE_TYPE_EVIDENCE.md` Â§4.')
w('6. The confirmatory next step is the product-line difference-in-differences of v2 Â§4.5 item 0, on months after '
  '2026-09 as they are published, with the exposed SKUs named by the manufacturers.\n')

w('## 6. Reproduce\n')
w('```\ncd data/valves\nfor m in panel tests_h text_facts figures report; do PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.$m; done\n'
  'PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.peek stats \'imp_q:84818030(30|75)\'   # inspect any series compactly\n```\n')
w('Filing text was fetched with Playwright on 2026-11-20 (scripted SEC fetches without a contact User-Agent are '
  'refused). The extract is `data/public_data/sec_text_extracts/dc_pipeline_backlog_extract_20261120.json`; every '
  'sentence carries its filing URL.\n')
w(f'## Appendix: claim ids used ({len(set(used))})\n')
w('Each id resolves to one ledger row with its source file, sha256 and transform: '
  + ', '.join(f'`{c}`' for c in sorted(set(used))) + '\n')

open(REP, 'w').write('\n'.join(out))
print('wrote', os.path.abspath(REP), '| claims used:', len(set(used)), '| stale:', len(stale))
```

## report_stock.py

```python
"""Render reports/US_Valve_MTS_LeadTime_Stock_Risk.md (Â§I lead-time causal tests + Â§J stock and risk meter).
Numbers are ledger lookups; the heatmap figure is drawn from out/mts/stock_targets.csv (itself fully ledgered at a=95).
Run from data/valves:  PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.report_stock
"""
import math
import os

import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt  # noqa: E402
import numpy as np  # noqa: E402
import pandas as pd  # noqa: E402

import prep  # noqa: E402
from mts.ledger import OUT, _read, verify  # noqa: E402

L = _read()
REPD = os.path.join(os.path.dirname(prep.O.rstrip('/')), '..', 'reports')
REP = os.path.join(REPD, 'US_Valve_MTS_LeadTime_Stock_Risk.md')
used = []
KINDS = ['BFY_IRON', 'BFY_STEEL', 'BALL_STEEL', 'BALL_COPPER', 'BALL_IRON', 'GATE_STEEL', 'GATE_IRON', 'GLOBE',
         'CHECK_IRON', 'CHECK_STEEL', 'SOLENOID', 'THERMO', 'ACTUATOR_E', 'FAUCET']
NAMES = {'BFY_IRON': 'Butterfly, iron/ductile', 'BFY_STEEL': 'Butterfly, steel', 'BALL_STEEL': 'Ball, steel',
         'BALL_COPPER': 'Ball, copper/brass', 'BALL_IRON': 'Ball, iron', 'GATE_STEEL': 'Gate, steel',
         'GATE_IRON': 'Gate, iron (AWWA)', 'GLOBE': 'Globe', 'CHECK_IRON': 'Check, iron', 'CHECK_STEEL': 'Check, steel',
         'SOLENOID': 'Solenoid', 'THERMO': 'Thermostatic', 'ACTUATOR_E': 'Electric actuators', 'FAUCET': 'Faucets (placebo)'}


def v(c):
    used.append(c)
    return L[c]['value']


def n(c):
    return float(v(c))


def f(c, kind='num', nd=0):
    x = v(c)
    try:
        x = float(x)
    except ValueError:
        return x
    if math.isnan(x):
        return 'n/a'
    if kind == 'pct':
        return f'{x:.{nd}f}%'
    if kind == 'usd':
        return f'${x / 1e6:,.1f}M' if abs(x) >= 1e6 else f'${x / 1e3:,.0f}k'
    if kind == 'k':
        return f'{x / 1e6:,.2f}M' if abs(x) >= 1e6 else f'{x / 1e3:,.0f}k' if abs(x) >= 1e3 else f'{x:,.0f}'
    return f'{x:.{nd}f}'


# ---- figure: risk meter heatmap (alpha = 95) ---------------------------------------------------------------
R = pd.read_csv(os.path.join(OUT, 'stock_targets.csv'))
r95 = R[R.alpha == 95]
code = {'GREEN': 0, 'AMBER': 1, 'RED': 2}
M = r95.pivot(index='kind', columns='L', values='meter').reindex(KINDS).replace(code).astype(float)
E = r95.pivot(index='kind', columns='L', values='extra_months_dc_shock').reindex(KINDS)
fig, ax = plt.subplots(figsize=(9, 6))
cmap = matplotlib.colors.ListedColormap(['#4caf50', '#ffb300', '#e53935'])
ax.imshow(M.values, cmap=cmap, vmin=0, vmax=2, aspect='auto')
for i in range(M.shape[0]):
    for j in range(M.shape[1]):
        ax.text(j, i, f'{E.values[i, j]:.1f}', ha='center', va='center', fontsize=7)
ax.set_xticks(range(9)); ax.set_xticklabels([f'L={l}' for l in M.columns])
ax.set_yticks(range(len(KINDS))); ax.set_yticklabels([NAMES[k] for k in KINDS], fontsize=8)
ax.set_title('Stock risk meter at 95% service (cell = extra months of cover if the recent surge / DC demand vanishes)', fontsize=9)
fig.tight_layout(); fig.savefig(os.path.join(REPD, 'figures', 'm4_stock_risk_meter.png'), dpi=130); plt.close(fig)

stale = verify()
out = []
w = out.append
w('# MTS valves: lead-time demand, stock targets with confidence intervals, and a data-center shock risk meter\n')
w('**Date:** 2026-11-20. **Pre-registrations:** `FEYNMAN_AUDIT_PROGRESS.md` Â§I (lead-time causal tests) and Â§J '
  '(stocking), both written before the code ran. **Evidence:** every number is a lookup in '
  '`valve_eda/out/mts/evidence_ledger.csv`. ' + ('All source hashes verified at render time.' if not stale else f'STALE: {stale[:5]}') + '\n')
w('**Business rule (user).** An MTS order is won only if it ships within 2 weeks, whatever the valve. The stock on '
  'hand must therefore cover all demand arriving before the next replenishment lands, i.e. over the protection '
  'interval P = L + 1 months (replenishment lead time L of 1â€“9 months, plus a 1-month review cycle).\n')

w('## 0. Bottom line\n')
w(f"1. **The data cannot establish a causal lead of 1â€“9 months for any valve category.** Both pre-registered checks "
  f"failed:")
w(f"   - **Known-answer test:** on a synthetic series with a true 4-month lag, the timing method returned "
  f"k* = {f('I.KA.K2_lag4.kstar')}. On a synthetic series with no lead it returned k* = "
  f"{f('I.KA.K1_contemporaneous.kstar')}.")
w(f"   - **Falsification check:** plausible driverâ€“valve pairs graded predictive or better {f('I.falsify.share_expected', 'pct', 1)} "
  f"of the time, implausible pairs {f('I.falsify.share_unexpected', 'pct', 1)} (Fisher p "
  f"{f('I.falsify.fisher_p', nd=2)}).")
w('   - National monthly import data are too noisy to time drivers at this resolution, so no per-category causal '
  'lead is claimed.')
w("   - One relationship replicates an independent earlier result: steel ball valves follow the oil price by 6â€“7 "
  "months, consistent with the Â§B finding of 4â€“6 months.")
w('2. **Stock is therefore sized from the empirical demand distribution, not from a driver model.** Data drivers '
  'cannot predict a demand stop, so the risk of a stop is handled as a stress test, not a forecast.')
w(f"3. **The risk sits where the surge is.** At 95% service and a 3-month lead time, a full stop of the recent "
  f"excess (DC-attributed, upper bound) would leave:")
w(f"   - iron butterfly with {f('J.BFY_IRON.L3.a95.extra_months', nd=1)} extra months of stock "
  f"({f('J.BFY_IRON.L3.a95.piled_value', 'usd')} at customs value);")
w(f"   - steel butterfly with {f('J.BFY_STEEL.L3.a95.extra_months', nd=1)} extra months "
  f"({f('J.BFY_STEEL.L3.a95.piled_value', 'usd')});")
w(f"   - steel gate valves with {f('J.GATE_STEEL.L3.a95.extra_months', nd=2)} months, and faucets with "
  f"{f('J.FAUCET.L3.a95.extra_months', nd=0)}.")
w(f"4. **Shortening the lead time is the strongest lever.** For iron butterfly, the piled value under the stress test "
  f"is {f('J.BFY_IRON.L9.a95.piled_value', 'usd')} at L = 9, {f('J.BFY_IRON.L6.a95.piled_value', 'usd')} at L = 6, "
  f"{f('J.BFY_IRON.L3.a95.piled_value', 'usd')} at L = 3 and {f('J.BFY_IRON.L1.a95.piled_value', 'usd')} at L = 1. "
  f"Exposure scales with the protection interval L+1. Domestic, nearshore or assemble-to-order supply for the red "
  f"kinds cuts it accordingly.\n")

w('## 1. Can demand be derived causally at each lead time? (Â§I)\n')
w('**Design** (pre-registered):')
w('- 14 valve categories Ã— 7 drivers Ã— L = 1â€¦9 months, giving 882 cells.')
w('- Drivers: data-center construction, nonresidential construction, housing starts, WTI, manufacturing output, '
  'water construction and power construction.')
w('- Tests per cell:')
w('  - T1, local projection with own-lag and manufacturing-cycle controls; Benjaminiâ€“Hochberg across all 882 cells;')
w('  - T2, the forward effect must beat the reverse one;')
w('  - T3, out-of-sample gain, Clarkâ€“West test, expanding window from 2017;')
w('  - T4, specificity after removing each month\'s common shock across all categories (tariffs, freight, the dollar).')
w('- Timing: cross-correlation peak, with a block bootstrap.\n')
w('| Check | Rule | Result |')
w('|---|---|---|')
w(f"| Known answer K1 (no lead) | k* = 0, not leading | k* = {f('I.KA.K1_contemporaneous.kstar')}; flagged leading: {v('I.KA.K1_contemporaneous.leads')}; T1 passed at {f('I.KA.K1_contemporaneous.t1_pass')}/9 leads |")
w(f"| Known answer K2 (true 4-month lead) | k* = 4 Â± 1 | k* = {f('I.KA.K2_lag4.kstar')}; T1 passed at {f('I.KA.K2_lag4.t1_pass')}/9 |")
w(f"| Timing test valid? | both of the above | **{v('I.KA.timing_test_valid')}** |")
w(f"| Falsification: expected vs unexpected cells graded â‰¥ predictive | p < 0.05 | {f('I.falsify.share_expected', 'pct', 1)} of {f('I.falsify.n_expected')} vs {f('I.falsify.share_unexpected', 'pct', 1)} of {f('I.falsify.n_unexpected')}; p {f('I.falsify.fisher_p', nd=2)} â†’ **{v('I.falsify.verdict')}** |")
w(f"| Cell counts | of 882 | causal-grade {f('I.count.CAUSAL-GRADE')}, predictive {f('I.count.PREDICTIVE')}, directional {f('I.count.DIRECTIONAL')} |")
w(f"| Robust in all 3 specifications (main, no mask, pre-binding) | â€” | {f('I.robust.n_cells')} cells |")
w('\n**What K1 means for practice.** The method "forecasts" a series that has no lead at T1 in '
  f"{f('I.KA.K1_contemporaneous.t1_pass')} of 9 horizons, because drivers are persistent. Forecastability at "
  'horizon L is therefore not evidence that a valve category responds to its driver L months later.\n')
w('**The robust cells, as candidates only** (the falsification check failed, so none is a finding):\n')
w('| Category | Robust cells (driver, lead) | Status |')
w('|---|---|---|')
status = {'BALL_STEEL': 'WTI 6â€“7 months **replicates Â§B** (independent, earlier analysis): the one corroborated lead',
          'GATE_IRON': 'mechanism-consistent (waterworks); not corroborated', 'BFY_IRON': 'manufacturing-cycle candidate; not DC',
          'GLOBE': 'not a pre-registered mechanism pair: likely chance'}
for k in KINDS:
    s = v(f'I.robust.{k}')
    if s != 'none':
        w(f'| {NAMES[k]} | {s} | {status.get(k, "candidate")} |')
w('\nFor the other categories, no cell survives every specification.\n')

w('## 2. Stock targets by lead time, with 90% confidence intervals (Â§J)\n')
w('**Method:**')
w('- S_Î± = Î¼ Ã— P Ã— Q_Î±(r).')
w('- Î¼ is the trailing 12-month demand rate at 2026-09.')
w('- r is the realised ratio of demand over the next P months to the trailing rate, across every month from 2011 to '
  '2026 (the COVID/supply-crisis window excluded). It captures trend, seasonality and shocks together.')
w('- The 90% confidence interval comes from a block bootstrap (12-month blocks, 1,000 draws).')
w('- "Recent" is the same quantile using only the last 48 months.\n')
w('The table shows stock at **95% cycle service** in units, with the 90% CI in brackets, and months of cover.\n')
w('| Category | Demand Î¼ (units/mo) | Unit value | L = 1 | L = 3 | L = 6 | L = 9 | Months of cover (L=3) | Recent-48 sensitivity (L=3) |')
w('|---|---|---|---|---|---|---|---|---|')
for k in KINDS:
    cells = [f"{f(f'J.{k}.L{l}.a95.S', 'k')} [{f(f'J.{k}.L{l}.a95.S_lo', 'k')}â€“{f(f'J.{k}.L{l}.a95.S_hi', 'k')}]" for l in (1, 3, 6, 9)]
    w(f"| {NAMES[k]} | {f(f'J.{k}.mu', 'k')} | ${n(f'J.{k}.unit_value'):,.2f} | " + ' | '.join(cells) +
      f" | {f(f'J.{k}.L3.a95.months_cover', nd=1)} | {f(f'J.{k}.L3.a95.S_recent48', 'k')} |")
w('\n**Reading the table:**')
w('- **Butterfly Î¼ is supply-limited:** since 2025-10, imports have measured supply (Â§E4). If the capacity '
  'constraint lifts, true demand, and with it S, is higher.')
w('- **Butterfly r covers a boom:** the ratio distribution of a booming series is skewed upward, which is the right '
  'direction while the boom lasts.')
w('- Every L and every Î± (80/90/95/98) is in `out/mts/stock_targets.csv`; Î± = 90 and 95 are in the ledger.\n')

w('## 3. Risk meter: what piles up if data-center demand stops\n')
w('Two dials per category and lead time (thresholds fixed in Â§J), at 95% service:\n')
w('- **Dial A, demand uncertainty:** the width of the 80% band of r (Q90/Q10). GREEN below 1.5, AMBER 1.5â€“2.5, RED above 2.5.')
w('- **Dial B, surge-reversal (DC) shock:** if the recent excess demand vanishes at once, how many *extra* months the '
  'stock already bought takes to clear. GREEN below 1, AMBER 1â€“3, RED above 3.')
w('  - The excess share is an upper bound: all growth above the control categories is attributed to the shock.')
w('  - DC is the supported cause only for butterfly (report 1, Â§5).')
w('  - For iron gate (water construction) or iron ball valves, the same dial measures reversal of whatever drove their surge.')
w('- The meter is the worse of the two dials. **Dial C:** butterfly lines have been capacity-bound since 2025-10.\n')
w('![Risk meter](figures/m4_stock_risk_meter.png)\n')
w('| Category | Excess share (upper bound) | Same, without faucet control | Meter L=1 | L=3 | L=6 | L=9 | Extra months at L=3 (without faucet) | Piled value at L=3 | Piled value at L=6 |')
w('|---|---|---|---|---|---|---|---|---|---|')
for k in KINDS:
    w(f"| {NAMES[k]} | {f(f'J.{k}.dc_share_upper', 'pct')} | {f(f'J.{k}.dc_share_upper_nofaucet', 'pct')} | "
      + ' | '.join(f"**{v(f'J.{k}.L{l}.a95.meter')}**" for l in (1, 3, 6, 9)) +
      f" | {f(f'J.{k}.L3.a95.extra_months', nd=1)} ({f(f'J.{k}.L3.a95.extra_months_nf', nd=1)}) | "
      f"{f(f'J.{k}.L3.a95.piled_value', 'usd')} | {f(f'J.{k}.L6.a95.piled_value', 'usd')} |")
w('\nPiled value uses the customs (import) unit value. Landed cost, and therefore money at risk, is higher by '
  'duty, freight and margin.\n')

w('## 4. How much to keep: choosing the service level\n')
w('The right service level is the newsvendor critical ratio: Î±* = Cu / (Cu + Co).')
w('- **Cu**, the cost of a lost order, is the margin on the valve, plus any follow-on business lost when the '
  '2-week promise is missed.')
w('- **Co**, the cost of one unit too many, is the holding cost over the protection interval plus the expected '
  'obsolescence loss.')
w('- Expected obsolescence = P(DC shock within P) Ã— excess share Ã— write-down.')
w('- These cost inputs are **business inputs, not data**. They are not on disk, and you should supply them.\n')
w(f"With illustrative inputs only (30% margin, 2%/month holding, 10%/yr chance of a DC shock, 50% write-down), Î±* "
  f"is {f('J.BFY_IRON.L3.a95.alpha_star', 'pct', 1)} for iron butterfly at L = 3 and "
  f"{f('J.GATE_STEEL.L3.a95.alpha_star', 'pct', 1)} for steel gate at L = 3. Both are *below* the 95% used in the "
  f"tables, so under these inputs the Î± = 90% targets are closer to optimal. They are in the ledger "
  f"(`J.<kind>.L<L>.a90.S`) and in `stock_targets.csv`. Î±* falls as L grows (more holding) and as the excess share "
  f"grows (more expected obsolescence). Your real margins and your view of the shock probability decide it.\n")
def band(k):
    """Lead-time ranges per colour, read from the ledgered meters (generated, not typed)."""
    m = [v(f'J.{k}.L{l}.a95.meter') for l in range(1, 10)]
    parts, start = [], 1
    for l in range(2, 11):
        if l == 10 or m[l - 1] != m[start - 1]:
            parts.append(f"{m[start - 1]} L{start}" + (f"â€“{l - 1}" if l - 1 > start else ''))
            start = l
    return ', '.join(parts)


w('**Operating rules derived from the numbers.** Colour bands per category at 95% service, read from the meters:\n')
for k in KINDS:
    w(f'- {NAMES[k]}: {band(k)}')
w('\nThe band colour sets how to manage the category at your actual lead time:')
w('1. **GREEN**: hold at the service level the margin justifies (Î±*, below). Overstock is cheap to unwind.')
w('2. **AMBER**: hold at Î±*, and review monthly against actual sell-through.')
w('3. **RED**:')
w('   - cut L first: domestic or nearshore supply, or stocked bodies with assemble-to-order actuation;')
w('   - piled value scales with the protection interval L+1 (see Â§0 item 4);')
w('   - until the monitors below confirm the pipeline, cap any position above S at Î±*.')
w('4. **Monitors for a shock**, published before valve demand moves through stock: C30 data-center construction '
  '(monthly), EMCOR/Comfort Systems/Vertiv backlog (quarterly), hyperscaler capex guidance (quarterly), and '
  'grid-hookup or permitting pauses (for example Texas, 2026-08).')
w('   - Their lead over valve demand could not be established (Â§1). Treat a turn in two or more of them as a trigger '
  'to cut orders for RED categories, not as a forecast.\n')

w('## 5. Caveats\n')
w('- Demand is measured by import units, i.e. the imported share of each category; domestic-made stock is not seen.')
w('- The empirical r assumes future dispersion looks like 2011â€“2026; a regime change is exactly what dial B stress-tests.')
w('- The excess share is an upper bound and is not DC-specific outside butterfly.')
w('- Two post-hoc choices are disclosed: the quantity-artifact rule (Â§H) and the no-faucet sensitivity (Â§J).\n')
w('## Reproduce\n')
w('```\ncd data/valves\nfor m in panel tests_h text_facts lead_causal stock report_stock; do PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.$m; done\n```\n')
w(f'## Appendix: claim ids used ({len(set(used))})\n')
w(', '.join(f'`{c}`' for c in sorted(set(used))) + '\n')
open(REP, 'w').write('\n'.join(out))
print('wrote', os.path.abspath(REP), '| claims', len(set(used)), '| stale', len(stale))
```

## stock.py

```python
"""Pre-registered MTS stock targets with confidence intervals and a DC-shock risk meter (FEYNMAN_AUDIT_PROGRESS.md Â§J).
Rule from the user: an MTS order is won only if shipped within 2 weeks, so stock must cover the protection interval
P = L + 1 months (L = replenishment lead time 1..9, R = 1-month review). Demand distribution is empirical (Â§I found
no established driver). Writes out/mts/stock_targets.csv and records every reported number in the ledger.
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.stock
"""
import os

import numpy as np
import pandas as pd

from mts import taxonomy as T
from mts.ledger import OUT, record
from mts.lead_causal_data import IDX, MASK, END, units, values, kind_src, SRC

S = __file__
rng = np.random.default_rng(20261121)
ALPHAS = (80, 90, 95, 98)
LEADS = range(1, 10)
CONTROLS = ['BALL_STEEL', 'BALL_COPPER', 'GATE_STEEL', 'FAUCET']
SUPPORTED = {'BFY_IRON', 'BFY_STEEL'}            # Â§H status
BINDING = {'BFY_IRON', 'BFY_STEEL'}              # Â§E4
BOOM, BASE = ('2022-10-01', '2026-09-01'), ('2018-10-01', '2022-09-01')
m_def, h_def, pshock_def, obs_def = 0.30, 0.02, 0.10, 0.50   # illustrative user inputs (NOT data)


def ratios(q, P, recent=False):
    t12 = q.rolling(12, min_periods=12).sum()
    fwd = q[::-1].rolling(P, min_periods=P).sum()[::-1].shift(-1)        # sum over t+1..t+P
    r = fwd / (P / 12 * t12)
    m = pd.Series(MASK, index=IDX)
    bad = m.copy()
    for j in range(1, P + 1):                                             # exclude windows touching the mask
        bad |= m.shift(-j, fill_value=False)
    r = r[~bad].dropna()
    r = r[r.index <= END - pd.DateOffset(months=P)]
    if recent:
        r = r[r.index > END - pd.DateOffset(months=48 + P)]
    return r


def block_boot_quant(r, a, nboot=1000, block=12):
    v = r.values; n = len(v); nb = int(np.ceil(n / block))
    out = []
    for _ in range(nboot):
        st = rng.integers(0, max(n - block, 1), nb)
        s = np.concatenate([v[i:i + block] for i in st])[:n]
        out.append(np.percentile(s, a))
    return np.percentile(out, [5, 95])


def shift(q):
    l12 = np.log(q.rolling(12, min_periods=10).mean() * 12)
    return l12[BOOM[0]:BOOM[1]].mean() - l12[BASE[0]:BASE[1]].mean()


sh = {k: shift(q) for k, q in units.items()}
ctl = np.mean([sh[k] for k in CONTROLS])
# sensitivity declared after the first run (disclosed): the faucet control fell on housing and inflates every share
ctl_nf = np.mean([sh[k] for k in CONTROLS if k != 'FAUCET'])
for k in units:
    s_nf = max(0.0, 1 - np.exp(-(sh[k] - ctl_nf)))
    record(f'J.{k}.dc_share_upper_nofaucet', 100 * s_nf, '%', 'J', 'C', [SRC[s] for s in kind_src[k]],
           'as dc_share_upper, control mean without FAUCET (sensitivity, declared after first run)', S)
    for L in LEADS:
        pass
rows = []
for k, q in units.items():
    src = [SRC[s] for s in kind_src[k]]
    mu = q[END - pd.DateOffset(months=11):END].sum() / 12
    uv = values[k][END - pd.DateOffset(months=11):END].sum() / q[END - pd.DateOffset(months=11):END].sum()
    s_dc = max(0.0, 1 - np.exp(-(sh[k] - ctl)))
    record(f'J.{k}.mu', mu, 'units/month', 'J', 'A', src, 'trailing 12m units / 12 at 2026-09 (cleaned)', S)
    record(f'J.{k}.unit_value', uv, 'USD/unit', 'J', 'A', src, '12m customs value / 12m units at 2026-09', S)
    record(f'J.{k}.dc_share_upper', 100 * s_dc, '%', 'J', 'C', src,
           'upper bound: 1-exp(-(shift_k - mean control shift)); all excess attributed to DC', S)
    for L in LEADS:
        P = L + 1
        r = ratios(q, P)
        rr = ratios(q, P, recent=True)
        width = np.percentile(r, 90) / np.percentile(r, 10)
        for a in ALPHAS:
            Sa = mu * P * np.percentile(r, a)
            lo, hi = block_boot_quant(r, a)
            Sr = mu * P * np.percentile(rr, a) if len(rr) >= 12 else np.nan
            extra = Sa / ((1 - s_dc) * mu) - Sa / mu if s_dc < 1 else np.inf
            s_nf = max(0.0, 1 - np.exp(-(sh[k] - ctl_nf)))
            extra_nf = Sa / ((1 - s_nf) * mu) - Sa / mu
            rows.append(dict(kind=k, L=L, P=P, alpha=a, mu=mu, S=Sa, S_lo=mu * P * lo, S_hi=mu * P * hi, S_recent48=Sr,
                             months_cover=Sa / mu, width=width, dc_share_upper=s_dc, extra_months_dc_shock=extra,
                             extra_months_nofaucet=extra_nf,
                             piled_units=extra * (1 - s_dc) * mu, piled_value=extra * (1 - s_dc) * mu * uv, n_r=len(r)))
R = pd.DataFrame(rows)


def dial(x, g, a_):
    return 'GREEN' if x < g else ('AMBER' if x <= a_ else 'RED')


R['dial_A'] = [dial(w, 1.5, 2.5) for w in R.width]
R['dial_B'] = [dial(e, 1, 3) for e in R.extra_months_dc_shock]
order = {'GREEN': 0, 'AMBER': 1, 'RED': 2}
R['meter'] = [max(a, b, key=order.get) for a, b in zip(R.dial_A, R.dial_B)]
R['dial_C'] = ['AMBER (capacity bound since 2025-10)' if k in BINDING else '-' for k in R.kind]
# newsvendor alpha* with illustrative inputs; Co uses holding over half the protection interval + expected obsolescence
R['alpha_star_illustr'] = [m_def / (m_def + h_def * P / 2 + pshock_def * (P / 12) * s * obs_def) for P, s in zip(R.P, R.dc_share_upper)]
R.to_csv(os.path.join(OUT, 'stock_targets.csv'), index=False)

for _, r in R.iterrows():
    src = [SRC[s] for s in kind_src[r.kind]]
    base = f'J.{r.kind}.L{r.L}.a{r.alpha}'
    if r.alpha in (90, 95):
        record(f'{base}.S', r.S, 'units', 'J', 'A', src, f'mu x P x Q{r.alpha}(r), P={r.P}, empirical r 2011..2026 (mask excluded), n={r.n_r}', S)
        record(f'{base}.S_lo', r.S_lo, 'units', 'J', 'A', src, '90% CI lower, block bootstrap (12m blocks, 1000)', S)
        record(f'{base}.S_hi', r.S_hi, 'units', 'J', 'A', src, '90% CI upper', S)
        record(f'{base}.S_recent48', r.S_recent48, 'units', 'J', 'A', src, 'same quantile, r from last 48 months only', S)
    if r.alpha == 95:
        record(f'{base}.months_cover', r.months_cover, 'months', 'J', 'A', src, 'S / mu', S)
        record(f'{base}.extra_months', r.extra_months_dc_shock, 'months', 'J', 'C', src, 'S/((1-s)mu) - S/mu, s = DC share upper bound', S)
        record(f'{base}.extra_months_nf', r.extra_months_nofaucet, 'months', 'J', 'C', src, 'same, s without faucet control', S)
        record(f'{base}.dial_B_nf', dial(r.extra_months_nofaucet, 1, 3), '', 'J', 'C', src, 'dial B with s without faucet control', S)
        record(f'{base}.piled_value', r.piled_value, 'USD', 'J', 'C', src, 'extra-cover units x unit value (customs value)', S)
        record(f'{base}.meter', r.meter, '', 'J', 'C', src, 'worst of dial A (Q90/Q10 width) and dial B (extra months)', S)
        record(f'{base}.dial_A', r.dial_A, '', 'J', 'A', src, f'width {r.width:.2f}: <1.5 green, 1.5-2.5 amber, >2.5 red', S)
        record(f'{base}.dial_B', r.dial_B, '', 'J', 'C', src, '<1 green, 1-3 amber, >3 red', S)
        record(f'{base}.alpha_star', 100 * r.alpha_star_illustr, '%', 'J', 'D', src,
               f'illustrative only: m={m_def}, h={h_def}/mo, p_shock={pshock_def}/yr, obsolescence={obs_def}', S)
print(R[(R.alpha == 95) & R.L.isin([1, 3, 6, 9])][['kind', 'L', 'mu', 'S', 'S_lo', 'S_hi', 'S_recent48', 'months_cover', 'width',
                                                   'dc_share_upper', 'extra_months_dc_shock', 'meter']].round(2).to_string(index=False))
```

## taxonomy.py

```python
"""Valve-kind taxonomy for the MTS pipeline: kind -> official monthly series, fulfillment model, data-center layer.

Every mapping cites its basis so the table can be audited:
  [MMÂ§4]  = Copilot report 'Manufacturing models, lead times' (20261120_044210), Â§4 'Which models fit which valve types'
  [MMÂ§12] = same report, Â§12 'Realistically stocked (MTS)'
  [DCÂ§9]  = Copilot addendum 'Data-center ecosystem' (20261120_045606), Â§9 master matrix; [DCÂ§7] water; [DCÂ§3] direct
  [HTS]   = official HTS 8481 10-digit description (Census code list on disk)
  [BLS]   = BLS PPI product code title (FRED series title on disk)
  [FIELD] = user's manufacturer interviews 2026-11 (catalogue SKUs went stranger -> runner)
HS10 lines are the only official *monthly, product-specific volume* data for US valves (domestic output by product is
5-yearly Economic Census / annual ASM only). Imports are therefore a volume proxy for the imported share of each kind,
not total US demand. The kind -> HS10 mapping is by material and type in the HTS text; no line is DC-specific.
"""

KINDS = [
    # id, name, model, model_basis, dc_layer, dc_basis, hs10 lines, ppi (FRED id or None), role
    dict(id='BFY_IRON', name='Butterfly valves, iron/ductile (resilient-seat, chilled/condenser water, AWWA)',
         model='MTS (std sizes) / CTO when actuated', model_basis='MMÂ§4 (AWWA butterfly MTS), DCÂ§9 (MTS->CTO/ATO)',
         dc_layer='Direct: cooling isolation; Water: AWWA', dc_basis='DCÂ§2 table, DCÂ§9, FIELD',
         hs10=['8481803030'], ppi='PCU332911332911R', role='exposed'),
    dict(id='BFY_STEEL', name='Butterfly valves, steel (incl. high-performance / large-bore)',
         model='MTS (std) / MTO (double/triple offset, large, high class)', model_basis='MMÂ§4',
         dc_layer='Direct: large condenser-water isolation; Indirect: power/gas BoP', dc_basis='DCÂ§2, DCÂ§5',
         hs10=['8481803075'], ppi='PCU332911332911R', role='exposed'),
    dict(id='BALL_STEEL', name='Ball valves, steel (carbon/stainless, standard class)',
         model='MTS / ATO', model_basis='MMÂ§4, MMÂ§12', dc_layer='Direct: CDU/TCS compact ball (stainless); Indirect: gas',
         dc_basis='DCÂ§2 table, DCÂ§9', hs10=['8481803070'], ppi='PCU332911332911Q', role='control'),
    dict(id='BALL_COPPER', name='Ball valves, copper/brass (small-bore plumbing/HVAC)',
         model='MTS', model_basis='MMÂ§12 (commodity small ball)', dc_layer='Minor (branch isolation)', dc_basis='DCÂ§2',
         hs10=['8481801085'], ppi=None, role='control'),
    dict(id='BALL_IRON', name='Ball valves, iron', model='MTS', model_basis='MMÂ§4', dc_layer='Not named', dc_basis='-',
         hs10=['8481803025'], ppi='PCU332911332911Q', role='other'),
    dict(id='GATE_STEEL', name='Gate valves, steel (API 600/602, O&G)', model='MTS (std class) / MTO (high class)',
         model_basis='MMÂ§4, MMÂ§6 (O&G)', dc_layer='Indirect: pipeline (MTO)', dc_basis='DCÂ§6',
         hs10=['8481803055'], ppi='PCU3329113329111', role='control'),
    dict(id='GATE_IRON', name='Gate valves, iron (AWWA resilient wedge / commercial)', model='MTS (AWWA stocked)',
         model_basis='MMÂ§4, MMÂ§6 water', dc_layer='Water: AWWA gate', dc_basis='DCÂ§7',
         hs10=['8481803010'], ppi='PCU3329113329111', role='other'),
    dict(id='GLOBE', name='Globe valves, iron and steel (hand-operated)', model='MTS (std) / CTO (control)',
         model_basis='MMÂ§4', dc_layer='Direct: PICV/globe control (actuated, CTO)', dc_basis='DCÂ§2',
         hs10=['8481803015', '8481803060'], ppi='PCU3329113329111', role='other'),
    dict(id='CHECK_IRON', name='Check valves, iron (silent/wafer check, waterworks/HVAC)', model='MTS',
         model_basis='MMÂ§4 (check MTS), MMÂ§6 water', dc_layer='Direct: pump-protection check; Water',
         dc_basis='DCÂ§2, DCÂ§7', hs10=['8481302010'], ppi=None, role='exposed'),
    dict(id='CHECK_STEEL', name='Check valves, steel', model='MTS / MTO (high class)', model_basis='MMÂ§4',
         dc_layer='Indirect: gas', dc_basis='DCÂ§6', hs10=['8481302090'], ppi=None, role='other'),
    dict(id='RELIEF', name='Safety / relief valves', model='MTS (standard) / MTO (special set/material)',
         model_basis='MMÂ§4', dc_layer='Direct+indirect (all pressure systems)', dc_basis='DCÂ§9',
         hs10=['8481400000'], ppi=None, role='other'),
    dict(id='SOLENOID', name='Solenoid valves', model='MTS / CTO', model_basis='MMÂ§4 (catalog)',
         dc_layer='Direct: backup-generator fuel systems (ASCO 8210 class)', dc_basis='DCÂ§3',
         hs10=['8481809005'], ppi=None, role='exposed'),
    dict(id='THERMO', name='Valves with thermostatic actuators (TRV/thermostatic mixing, incl. some PICV)',
         model='CTO / MTS', model_basis='MMÂ§4 control CTO', dc_layer='Direct: coil/loop control', dc_basis='DCÂ§2',
         hs10=['8481809045'], ppi=None, role='exposed'),
    dict(id='ACTUATOR_E', name='Electric actuators (for valves)', model='ATO/CTO component', model_basis='MMÂ§3 ATO',
         dc_layer='Direct: electric actuation fastest-growing', dc_basis='DCÂ§3 table',
         hs10=['8481809020', '8481809025'], ppi=None, role='exposed'),
    dict(id='WATERWORKS', name='Waterworks valves (AWWA/UL/FM), domestic', model='MTS (stocked, serialized)',
         model_basis='MMÂ§4, MMÂ§7, DCÂ§7', dc_layer='Water/wastewater + DC make-up water', dc_basis='DCÂ§7',
         hs10=[], ppi='PCU332911332911N', role='price-only'),
    dict(id='FAUCET', name='Sink & lavatory faucets, copper (residential placebo)', model='MTS',
         model_basis='MMÂ§12', dc_layer='None (housing-driven placebo)', dc_basis='v2 Â§0 double dissociation',
         hs10=['8481801030'], ppi='PCU332913332913', role='control'),
]

H3_EXPOSED = ['8481803030', '8481803075', '8481809045', '8481809005', '8481302010', '8481809020', '8481809025']
H3_CONTROL = ['8481803055', '8481801030', '8481803070', '8481801085']

PPI = {  # FRED id -> label (BLS product titles, abbreviated)
    'PCU332911332911R': 'PPI butterfly valves', 'PCU332911332911Q': 'PPI ball valves',
    'PCU3329113329111': 'PPI gates, globes, angles & other', 'PCU332911332911N': 'PPI waterworks valves (AWWA/UL)',
    'PCU332911332911': 'PPI industrial valves (all)', 'PCU332913332913': 'PPI plumbing fittings & trim',
    'PCU332912332912': 'PPI fluid power valves', 'IZ33291': 'Import price index, metal valves',
}
```

## tests_h.py

```python
"""Run the pre-registered tests of FEYNMAN_AUDIT_PROGRESS.md Â§H and the per-kind pipeline tables; record every
number in the evidence ledger. Nothing is printed that is not also recorded.
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.tests_h
"""
import itertools
import os

import numpy as np
import pandas as pd
import statsmodels.api as sm

from mts import taxonomy as T
from mts.ledger import OUT, record
from mts.peek import BASE, BOOM, load, window_stats

S = __file__
P, C = load()
SRC = dict(zip(C.series_id, C.source))


def ser(sid):
    return P[P.series_id == sid].set_index('date').value.sort_index()


def rec(cid, v, unit, test, grade, sids, transform):
    return record(cid, v, unit, test, grade, [SRC[s] for s in sids], transform, S)


# =========================== H1: butterfly PPI premium (confirmatory) ===========================================
def h1(num, den, tag):
    y = np.log(ser(num) / ser(den)).dropna()
    y = y[(y.index >= '2019-01-01') & (y.index <= '2026-10-31')]
    pre, post = y[y.index <= '2022-12-01'], y[y.index >= '2023-01-01']
    t = lambda idx: (idx.year - 2019) * 12 + idx.month - 1
    b = np.polyfit(t(pre.index), pre.values, 1)
    resid = post.values - np.polyval(b, t(post.index))
    fit = sm.OLS(resid, np.ones(len(resid))).fit(cov_type='HAC', cov_kwds={'maxlags': 12})
    eff, tt = float(fit.params[0]), float(fit.tvalues[0])
    # robustness: full-sample level-shift regression y = a + b*t + c*post (common trend), HAC 12
    X = sm.add_constant(np.column_stack([t(y.index), (y.index >= '2023-01-01').astype(float)]))
    r2 = sm.OLS(y.values, X).fit(cov_type='HAC', cov_kwds={'maxlags': 12})
    tr = f'log(PPI {num}/{den}) monthly; post 2023-01..2026-10 minus 2019-22 linear trend extrapolated; HAC(12) t'
    rec(f'H1.{tag}.effect_pct', 100 * (np.exp(eff) - 1), '%', 'H1', 'A', [num, den], tr)
    rec(f'H1.{tag}.t', tt, 't', 'H1', 'A', [num, den], tr)
    rec(f'H1.{tag}.n_pre', len(pre), 'months', 'H1', 'A', [num, den], 'months with both PPIs published, 2019-2022')
    rec(f'H1.{tag}.n_post', len(post), 'months', 'H1', 'A', [num, den], 'months with both PPIs published, 2023-01..2026-10')
    rec(f'H1.{tag}.pretrend_pct_per_yr', 100 * (np.exp(12 * b[0]) - 1), '%/yr', 'H1', 'A', [num, den], 'pre-period slope')
    rec(f'H1.{tag}.robust_shift_pct', 100 * (np.exp(r2.params[2]) - 1), '%', 'H1', 'A', [num, den],
        'level-shift coefficient, common linear trend 2019-01..2026-10, HAC(12)')
    rec(f'H1.{tag}.robust_t', float(r2.tvalues[2]), 't', 'H1', 'A', [num, den], 'same regression, t of shift')
    # correction (added after first run, disclosed): the pre-registered t ignores the uncertainty of the extrapolated
    # pre-trend. Same point estimate, proper SE: y = a + b*t + c*post + d*post*(t-t0); effect = c + d*mean(t-t0) (delta).
    tt0 = np.asarray(t(y.index) - 48, dtype=float)
    po = np.asarray(y.index >= '2023-01-01', dtype=float)
    X3 = sm.add_constant(np.column_stack([t(y.index), po, po * tt0]))
    r3 = sm.OLS(y.values, X3).fit(cov_type='HAC', cov_kwds={'maxlags': 12})
    w = np.array([0, 0, 1, tt0[po == 1].mean()])
    est, se = float(w @ r3.params), float(np.sqrt(w @ r3.cov_params() @ w))
    rec(f'H1.{tag}.corrected_effect_pct', 100 * (np.exp(est) - 1), '%', 'H1', 'A', [num, den],
        'post intercept+slope vs pre trend; average post gap; HAC(12) with trend uncertainty (delta method)')
    rec(f'H1.{tag}.corrected_t', est / se, 't', 'H1', 'A', [num, den], 'same, t')
    for yr in range(2019, 2027):
        v = y[y.index.year == yr]
        if len(v):
            rec(f'H1.{tag}.relprice_{yr}', 100 * (np.exp(v.mean() - y[y.index.year == 2019].mean()) - 1), '% vs 2019',
                'H1', 'A', [num, den], f'mean relative price in {yr} vs 2019 mean ({len(v)} months)')
    return eff, tt


R, G, Q, N = 'fred:PCU332911332911R', 'fred:PCU3329113329111', 'fred:PCU332911332911Q', 'fred:PCU332911332911N'
e1, t1 = h1(R, G, 'bfy_vs_gateglobe')
e2, t2 = h1(R, Q, 'bfy_vs_ball')
verdict = 'PASS' if (e1 > 0 and t1 > 2 and e2 > 0 and t2 > 2) else ('FALSIFIED' if (e1 <= 0 or e2 <= 0) else 'NOT SIGNIFICANT')
rec('H1.verdict', verdict, '', 'H1', 'A', [R, G, Q], 'rule: >0 and t>2 vs both controls = PASS; <=0 vs either = FALSIFIED')
import pandas as _pd  # noqa: E402  (corrected verdict uses the ledger values just written)
from mts.ledger import get as _get  # noqa: E402
c1, c2 = (float(_get(f'H1.{k}.corrected_t')['value']) for k in ('bfy_vs_gateglobe', 'bfy_vs_ball'))
ce1, ce2 = (float(_get(f'H1.{k}.corrected_effect_pct')['value']) for k in ('bfy_vs_gateglobe', 'bfy_vs_ball'))
cv = 'PASS' if (ce1 > 0 and c1 > 2 and ce2 > 0 and c2 > 2) else ('FALSIFIED' if (ce1 <= 0 or ce2 <= 0) else 'NOT SIGNIFICANT')
rec('H1.verdict_corrected', cv, '', 'H1', 'A', [R, G, Q], 'same rule, t including pre-trend uncertainty (disclosed correction)')
h1(N, G, 'waterworks_vs_gateglobe')
h1(N, Q, 'waterworks_vs_ball')

# =========================== H2: order pipeline upstream (RPO vs nonres construction) ===========================
nr = ser('fred:PNRESCONS')
nr_q = nr.resample('QS').mean()
for t in ['EME', 'FIX', 'VRT']:
    s = ser(f'sec_rpo:{t}')
    s = s[s.index >= '2022-10-01']
    if len(s) < 2 or s.index.min() > pd.Timestamp('2022-10-01'):
        rec(f'H2.{t}.status', 'MISSING: no RevenueRemainingPerformanceObligation in XBRL for 2022Q4..latest', '', 'H2',
            'B', [f'sec_rpo:{t}'], 'pre-registered: no substitution')
        continue
    g = s.iloc[-1] / s.iloc[0] - 1
    q0, q1 = s.index[0], s.index[-1]
    gn = nr_q[q1] / nr_q[q0] - 1
    tr = f'RPO {q0.date()}..{q1.date()} vs PNRESCONS quarter-average same quarters'
    rec(f'H2.{t}.rpo_growth_pct', 100 * g, '%', 'H2', 'B', [f'sec_rpo:{t}'], tr)
    rec(f'H2.{t}.rpo_start', s.iloc[0], 'USD', 'H2', 'B', [f'sec_rpo:{t}'], f'RPO at {q0.date()} quarter')
    rec(f'H2.{t}.rpo_end', s.iloc[-1], 'USD', 'H2', 'B', [f'sec_rpo:{t}'], f'RPO at {q1.date()} quarter')
    rec(f'H2.{t}.nonres_growth_pct', 100 * gn, '%', 'H2', 'A-', ['fred:PNRESCONS'], tr)
    rec(f'H2.{t}.gap_pp', 100 * (g - gn), 'pp', 'H2', 'B', [f'sec_rpo:{t}', 'fred:PNRESCONS'], 'RPO growth minus nonres growth')
    rec(f'H2.{t}.status', 'PASS' if 100 * (g - gn) >= 20 else 'FAIL', '', 'H2', 'B', [f'sec_rpo:{t}', 'fred:PNRESCONS'],
        'rule: gap >= 20 pp')

# =========================== H3: unit pipelines, exposed vs control (exploratory) ===============================
def shift(h):
    q = ser(f'imp_q:{h}')
    l12 = np.log(q.rolling(12).sum().where(lambda x: x > 0))
    b = l12[(l12.index >= BOOM[0]) & (l12.index <= BOOM[1])].mean()
    a = l12[(l12.index >= BASE[0]) & (l12.index <= BASE[1])].mean()
    return b - a


lines = T.H3_EXPOSED + T.H3_CONTROL
d = {h: shift(h) for h in lines}
for h, v in d.items():
    rec(f'H3.shift.{h}', 100 * (np.exp(v) - 1), '%', 'H3', 'A', [f'imp_q:{h}'],
        'mean log 12m-sum units, boom window minus baseline window')


def perm_test(exp, ctl, tag):
    obs = np.mean([d[h] for h in exp]) - np.mean([d[h] for h in ctl])
    pool = exp + ctl
    stats = [np.mean([d[h] for h in c]) - np.mean([d[h] for h in pool if h not in c])
             for c in itertools.combinations(pool, len(exp))]
    p = float(np.mean(np.array(stats) >= obs - 1e-12))
    srcs = [f'imp_q:{h}' for h in pool]
    rec(f'H3.{tag}.diff_log', obs, 'log points', 'H3', 'A', srcs, 'mean shift exposed minus mean shift control')
    rec(f'H3.{tag}.p_exact', p, 'p', 'H3', 'A', srcs, f'exact permutation over {len(stats)} label assignments (one-sided)')
    rec(f'H3.{tag}.n_perm', len(stats), 'count', 'H3', 'A', srcs, 'number of assignments')


perm_test(T.H3_EXPOSED, T.H3_CONTROL, 'all')
nob = [h for h in T.H3_EXPOSED if h not in ('8481803030', '8481803075')]
perm_test(nob, T.H3_CONTROL, 'excl_butterfly')   # butterfly drove the selection (Â§E3), so this is the honest check


# ---- data-quality rule (added after inspecting m2, disclosed): quantity-misreport months -------------------------
# a month is a quantity artifact if its unit value < 0.2 x the line's centred 25-month median unit value.
# 12m sums are rebuilt as 12 x mean of valid months (>= 10 of 12 required). A persistent unit-value break
# (median unit value after vs before the break month falls by > 50%) flags the line as not comparable.
def clean_units(h):
    q, v = ser(f'imp_q:{h}'), ser(f'imp_v:{h}')
    uv = v / q.where(q > 0)
    ref = uv.rolling(25, center=True, min_periods=12).median()
    bad = uv < 0.2 * ref
    qc = q.where(~bad)
    n = qc.rolling(12).count()
    return (12 * qc.rolling(12, min_periods=10).mean()).where(n >= 10), bad


def shift_clean(h):
    q12, bad = clean_units(h)
    l12 = np.log(q12.where(q12 > 0))
    b = l12[(l12.index >= BOOM[0]) & (l12.index <= BOOM[1])].mean()
    a = l12[(l12.index >= BASE[0]) & (l12.index <= BASE[1])].mean()
    return b - a, int(bad[(bad.index >= BASE[0]) & (bad.index <= BOOM[1])].sum())


all_kind_lines = sorted({h for k in T.KINDS for h in k['hs10']} | set(lines))
for h in all_kind_lines:   # the H3 test uses only `lines`; the others are descriptive (same statistic)
    v, nbad = shift_clean(h)
    rec(f'H3c.shift.{h}', 100 * (np.exp(v) - 1), '%', 'H3', 'A', [f'imp_q:{h}'], 'as H3.shift, after quantity-artifact rule')
    rec(f'H3c.bad_months.{h}', nbad, 'months', 'H3', 'A', [f'imp_q:{h}'], 'months removed by the rule, 2018-10..2026-09')
d_raw = dict(d)
d = {h: shift_clean(h)[0] for h in lines}
perm_test(T.H3_EXPOSED, T.H3_CONTROL, 'clean_all')
perm_test(nob, T.H3_CONTROL, 'clean_excl_butterfly')
# sensitivity (declared before running): drop the housing-driven faucet control, which fell for non-DC reasons
ctl_nf = [h for h in T.H3_CONTROL if h != '8481801030']
perm_test(T.H3_EXPOSED, ctl_nf, 'clean_no_faucet')
perm_test(nob, ctl_nf, 'clean_excl_butterfly_no_faucet')
d = d_raw

# series-break flag for every kind's lines (relief valves showed a permanent unit-value fall in 2021-07)
for k in T.KINDS:
    for h in k['hs10']:
        q, v = ser(f'imp_q:{h}'), ser(f'imp_v:{h}')
        uv = (v.rolling(12).sum() / q.rolling(12).sum())
        pre, post = uv['2019-01-01':'2020-12-01'].median(), uv['2022-01-01':'2026-09-01'].median()
        flag = 'BREAK: unit value fell >50% (classification/unit change; units not comparable)' if post < 0.5 * pre else 'ok'
        rec(f'DQ.{h}.unitvalue_break', flag, '', 'desc', 'A', [f'imp_q:{h}', f'imp_v:{h}'],
            'median 12m unit value 2022-01..2026-09 vs 2019-01..2020-12')

# =========================== Per-kind pipeline tables (descriptive) + H4 order timing ===========================
for k in T.KINDS:
    for h in k['hs10']:
        for pref, u in (('imp_q:', 'units'), ('imp_v:', 'USD')):
            st = window_stats(ser(pref + h), pref + h)
            for y in ('Y1', 'Y2', 'Y3', 'Y4'):
                rec(f'K.{k["id"]}.{h}.{pref[:-1]}.{y}', st[y], u, 'desc', 'A', [pref + h],
                    f'{y} = 12m sum; Y1 = 2022-10..2023-09 ... Y4 = 2025-10..2026-09')
            rec(f'K.{k["id"]}.{h}.{pref[:-1]}.base_ann', st['base_ann'], u, 'desc', 'A', [pref + h],
                'baseline 2018-10..2022-09, annual average')
            rec(f'K.{k["id"]}.{h}.{pref[:-1]}.cagr', 100 * st['cagr_Y1_Y4'], '%/yr', 'desc', 'A', [pref + h], 'CAGR Y1->Y4')
        q, v = ser('imp_q:' + h), ser('imp_v:' + h)
        uv = v.rolling(12).sum() / q.rolling(12).sum()
        rec(f'K.{k["id"]}.{h}.unitvalue_chg_pct', 100 * (uv['2026-09-01'] / uv['2022-09-01'] - 1), '%', 'desc', 'A',
            ['imp_q:' + h], '12m customs value / 12m units, 2026-09 vs 2022-09 (mix + price + tariff-exclusive value)')
        # H4 model: implied order month of the boom-window imports (L = 3 months, band 2-5)
        rec(f'K.{k["id"]}.{h}.order_window', 'orders placed ~2022-07..2026-06 (band 2022-05..2026-07)', '', 'H4', 'C',
            ['imp_q:' + h], 'import month minus L, L=3 (2-5) months; model, not evidence')
    if k['ppi']:
        st = window_stats(ser('fred:' + k['ppi']), 'fred:' + k['ppi'])
        for y in ('Y1', 'Y2', 'Y3', 'Y4'):
            rec(f'K.{k["id"]}.ppi.{y}', st[y], 'index', 'desc', 'A', ['fred:' + k['ppi']], f'{y} mean of published months')
        rec(f'K.{k["id"]}.ppi.cagr', 100 * st['cagr_Y1_Y4'], '%/yr', 'desc', 'A', ['fred:' + k['ppi']], 'CAGR Y1->Y4')

# =========================== Upstream stage table (descriptive) =================================================
stage_ids = ['c30:Data center', 'fred:PNRESCONS', 'fred:TLPWRCON', 'fred:TLWSCONS', 'fred:TLMFGCONS',
             'sec_capex:MSFT', 'sec_capex:GOOGL', 'sec_capex:AMZN', 'sec_capex:META', 'sec_rpo:EME'] + \
            [s for s in C.series_id if s.startswith('sec_rev:')]
for sid in stage_ids:
    s = ser(sid)
    if s.empty:
        continue
    st = window_stats(s, sid)
    g = 'B' if sid.startswith('sec') else 'A-'
    for y in ('Y1', 'Y4'):
        rec(f'U.{sid}.{y}', st[y], C.set_index('series_id').unit[sid], 'desc', g, [sid],
            'flows: 12m/4q sum; levels: mean. Y1 = 2022-10..2023-09, Y4 = 2025-10..2026-09')
    rec(f'U.{sid}.base_ann', st['base_ann'], C.set_index('series_id').unit[sid], 'desc', g, [sid], 'baseline annual 2018-10..2022-09')
    rec(f'U.{sid}.n_boom', st['n_boom'], 'obs', 'desc', g, [sid], 'observations in boom window (coverage check)')
print('recorded; see', os.path.join(OUT, 'evidence_ledger.csv'))
```

## text_facts.py

```python
"""Record facts from SEC filing text (extract saved by Playwright, 2026-11-20) into the evidence ledger.
Numbers are parsed from the saved sentences by regex, never typed. Source = the extract file (sha256 in ledger);
the filing URL is kept in the transform field.
Grades: backlog / RPO amounts stated in 10-K/10-Q text = B (company-reported, in audited notes for RPO; Vertiv's
'estimated combined order backlog' is in Item 1, unaudited -> C). Narrative attributions ('driven by data center') = C.
Deviation from Â§H2, disclosed: H2 was registered on XBRL RPO only; FIX/VRT are not XBRL-tagged, so their
text figures are reported as a supplement and do NOT change the H2 verdict.
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python -m mts.text_facts
"""
import json
import re

import pandas as pd

import prep
from mts.ledger import record

S = __file__
SRC = 'sec_text_extracts/dc_pipeline_backlog_extract_20261120.json'
d = json.load(open(prep.D + SRC))
d = json.loads(d) if isinstance(d, str) else d


def money(txt):
    m = re.search(r'\$\s?([\d,]+(?:\.\d+)?)\s*(billion|million)?', txt)
    v = float(m.group(1).replace(',', ''))
    return v * (1e9 if m.group(2) == 'billion' else 1e6 if m.group(2) == 'million' else 1e6)  # VRT tables are in $M


def find(t, form, rd, pattern):
    for x in d:
        if x['t'] == t and x['form'] == form and x['rd'] == rd:
            for h in x['hits']:
                if re.search(pattern, h, re.I):
                    return h, x['url']
    return None, None


rows = []
# Comfort Systems: RPO = backlog, audited note ("transaction price allocated to remaining performance obligations was $X")
for form, rd in [('10-K', '2022-12-31'), ('10-K', '2023-12-31'), ('10-K', '2024-12-31'), ('10-K', '2025-12-31'), ('10-Q', '2026-09-30')]:
    h, url = find('FIX', form, rd, r'allocated to remaining performance obligations was \$')
    if h:
        v = money(h.split('was', 1)[1])
        record(f'T.FIX.rpo.{rd}', v, 'USD', 'H2-supp', 'B', [SRC], f'FIX {form} RPO note, regex on sentence; {url}', S)
        rows.append(('FIX', rd, v))
# Vertiv: "estimated combined order backlog was $A and $B as of December 31, Y and Y-1" ($ millions in older 10-Ks)
for rd in ['2022-12-31', '2023-12-31', '2024-12-31', '2025-12-31']:
    # anchor on the stand-alone backlog sentence; the first hit is the net-sales sentence that merely runs into
    # 'Backlog...' (caught on first run: it returned prior-year net sales)
    h, url = find('VRT', '10-K', rd, r'^As of December 31, \d{4} and \d{4}, Vertiv.s estimated combined order backlog was')
    if h:
        nums = re.findall(r'\$\s?([\d,]+(?:\.\d+)?)\s*(billion)?', h)
        cur, prev = nums[0], nums[1]
        f = lambda n: float(n[0].replace(',', '')) * (1e9 if n[1] else 1e6)
        record(f'T.VRT.backlog.{rd}', f(cur), 'USD', 'H2-supp', 'C', [SRC], f'VRT 10-K Item 1 backlog sentence; {url}', S)
        rows.append(('VRT', rd, f(cur)))
        if rd == '2022-12-31':
            prior = f(prev)
            record('T.VRT.backlog.2021-12-31', prior, 'USD', 'H2-supp', 'C', [SRC], f'prior-year figure in same sentence; {url}', S)
record('T.VRT.backlog.2026-09-30', 'not stated in 10-Q text (regex found no backlog amount)', '', 'H2-supp', 'C', [SRC],
       'VRT 10-Q 2026-09-30 searched', S)
# EMCOR: RPO statement in text (cross-check of XBRL)
h, url = find('EME', '10-K', '2023-12-31', r'increased to \$[\d.]+ billion at December 31, 2023, from \$')
if h:
    a, b = re.findall(r'\$([\d.]+) billion', h)[:2]
    record('T.EME.rpo_text.2023-12-31', float(a) * 1e9, 'USD', 'xcheck', 'B', [SRC], f'EME 10-K text; {url}', S)
    record('T.EME.rpo_text.2022-12-31', float(b) * 1e9, 'USD', 'xcheck', 'B', [SRC], f'EME 10-K text; {url}', S)

# Watts: data-center attributions and inventory build (C), with the organic % parsed from the sentence
q = [x for x in d if x['t'] == 'WTS' and x['form'] == '10-Q'][0]
dc = [h for h in q['hits'] if re.search(r'data center', h, re.I)]
for i, h in enumerate(dc):
    m = re.search(r'Organic net sales increased \$([\d.]+) million, or ([\d.]+)%', h)
    if m:
        record(f'T.WTS.q3_2026.organic_dc_{i}', float(m.group(2)), '%', 'desc', 'C', [SRC],
               f'WTS 10-Q 2026-09-27: "{h[:160]}"; {q["url"]}', S)
inv = [h for h in dc if re.search(r'inventory investments to support data center demand', h, re.I)]
record('T.WTS.q3_2026.dc_inventory_build', 'yes' if inv else 'no', '', 'desc', 'C', [SRC],
       f'WTS 10-Q 2026-09-27: "{inv[0][:200] if inv else ""}"; {q["url"]}', S)
k22 = [x for x in d if x['t'] == 'WTS' and x['rd'] == '2022-12-31'][0]
h = [x for x in k22['hits'] if re.search(r'data centers', x)]
record('T.WTS.fy2022.china_dc_valves', 'yes' if h else 'no', '', 'desc', 'C', [SRC],
       f'WTS 10-K FY2022: "{h[0][:160] if h else ""}"; {k22["url"]}', S)
# FIX narrative: data-center attribution present in each year?
for rd in ['2022-12-31', '2023-12-31', '2024-12-31', '2025-12-31', '2026-09-30']:
    form = '10-Q' if rd.startswith('2026') else '10-K'
    h, url = find('FIX', form, rd, r'data centers')
    record(f'T.FIX.dc_attribution.{rd}', 'yes' if h else 'no', '', 'desc', 'C', [SRC],
           f'FIX {form}: "{(h or "")[:160]}"; {url}', S)
print(pd.DataFrame(rows, columns=['firm', 'date', 'usd']).to_string(index=False))
```

## __init__.py

```python
```

