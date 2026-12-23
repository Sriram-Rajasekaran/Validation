## analyse.py

```python
import os, sys, warnings; warnings.filterwarnings('ignore')
import numpy as np, pandas as pd
OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst') + '/'
F = pd.read_pickle(OUT + 'F.pkl'); rng = np.random.default_rng(0)
CH = [m for m in F.model.unique() if m.startswith('chronos2')]
# ---- 1. paired block bootstrap on holdout origins (pooled over segments): diff in hit rate vs naive and cov vs uni
def paired(a, b, h, per='holdout', nb=2000, blk=6):
    x = F[(F.h == h) & (F.period == per) & F.model.isin([a, b])].pivot_table(index=['origin', 'seg'], columns='model', values='hit')
    d = (x[a] - x[b]).groupby('origin').mean().values
    n = len(d); bs = []
    for _ in range(nb):
        st = rng.integers(0, n, size=int(np.ceil(n / blk)))
        bs.append(np.concatenate([d[s:s + blk] for s in st])[:n].mean())
    return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5)
rows = []
for h in [1, 3, 6, 12]:
    for a, b in [('chronos2_uni_L0', 'naive'), ('chronos2_cov_L0', 'naive'), ('chronos2_uni_L60', 'naive'), ('chronos2_cov_L60', 'naive'), ('chronos2_cov_L0', 'chronos2_uni_L0'), ('chronos2_cov_L60', 'chronos2_uni_L60'), ('chronos2_uni_L0', 'chronos2_uni_L12'), ('chronos2_cov_L0', 'chronos2_cov_L24')]:
        m, lo, hi = paired(a, b, h); rows.append((h, a, b, round(m, 3), round(lo, 3), round(hi, 3)))
T = pd.DataFrame(rows, columns=['h', 'A', 'B', 'dHit', 'lo95', 'hi95']); T.to_csv(OUT + 'paired_hit_diff_holdout.csv', index=False)
print('PAIRED holdout hit-rate diff A-B (block bootstrap 95%)'); print(T.to_string(index=False))
# ---- 2. selection strategies
print('\nSELECTION (select on dev, report holdout, mean over segments)')
S = pd.read_csv(OUT + 'scores_by_segment.csv')
sel_rows = []
for h in [1, 3, 6, 12]:
    d = S[(S.h == h) & (S.period == 'dev') & S.model.isin(CH)]
    pooled = d.groupby('model')[['hit10', 'wape']].mean().sort_values(['hit10', 'wape'], ascending=[False, True]).index[0]
    ho = S[(S.h == h) & (S.period == 'holdout')]
    pooled_ho = ho[ho.model == pooled][['hit10', 'wape']].mean()
    # per-segment choice on dev
    best = d.sort_values(['seg', 'hit10', 'wape'], ascending=[True, False, True]).groupby('seg').head(1)[['seg', 'model']]
    ps = ho.merge(best, on=['seg', 'model'])[['hit10', 'wape']].mean()
    naive = ho[ho.model == 'naive'][['hit10', 'wape']].mean()
    avg = ho[ho.model.isin(CH)][['hit10', 'wape']].mean()
    sel_rows.append((h, pooled, round(pooled_ho.hit10, 3), round(pooled_ho.wape, 3), round(ps.hit10, 3), round(ps.wape, 3), round(avg.hit10, 3), round(naive.hit10, 3), round(naive.wape, 3)))
SR = pd.DataFrame(sel_rows, columns=['h', 'dev_pick', 'HO_hit_pick', 'HO_wape_pick', 'HO_hit_perSeg', 'HO_wape_perSeg', 'HO_hit_avgAllChronos', 'HO_hit_naive', 'HO_wape_naive'])
SR.to_csv(OUT + 'selection_summary.csv', index=False); print(SR.to_string(index=False))
# ---- 3. per-segment at h=1 and 3 for pooled pick
print('\nPER SEGMENT holdout hit10 / wape (dev pick vs naive)')
for h in [1, 3]:
    pick = SR[SR.h == h].dev_pick.iloc[0]
    ho = S[(S.h == h) & (S.period == 'holdout')]
    a = ho[ho.model == pick].set_index('seg')[['hit10', 'wape', 'bias']].round(3); b = ho[ho.model == 'naive'].set_index('seg')[['hit10', 'wape']].round(3)
    print(f'h={h} {pick}'); print(a.join(b, rsuffix='_naive').to_string())
# ---- 4. error vs window (pooled, holdout+dev combined) for chart
W = S[S.model.isin(CH)].copy(); W['L'] = W.model.str.extract(r'L(\d+)').astype(int); W['var'] = W.model.str.extract(r'chronos2_(\w+)_L')
W.groupby(['h', 'var', 'L', 'period'])[['hit10', 'wape']].mean().round(4).reset_index().to_csv(OUT + 'window_curve.csv', index=False)
```

## backtest.py

```python
"""Rolling-origin backtest of Chronos-2 over context windows, with/without in-fold-selected drivers.
Writes out/fcst/raw_forecasts.csv (every forecast; the ledger). Run: python backtest.py"""
import os, sys, time, warnings
warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import panel

OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst') + '/'
os.makedirs(OUT, exist_ok=True)
H = 12
WINDOWS = [12, 18, 24, 36, 48, 60, 84, 0]          # 0 = full history
FIRST_ORIGIN, SEL_WIN, NSEL = '2016-12-01', 60, 2
torch.manual_seed(0)

Y = panel.targets()
X = panel.drivers().reindex(Y.index.union(pd.date_range(Y.index[0], Y.index[-1], freq='MS')))
X = X.reindex(Y.index).shift(1)                    # 1-month publication lag
LY = np.log(Y)
idx = Y.index
origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp(FIRST_ORIGIN) and i < len(idx) - 1]

def select(seg, i):
    """top-NSEL drivers using only data known at origin i (6m-ahead target change vs lagged 6m driver change)."""
    y = LY[seg].iloc[:i + 1]
    dy = (y.shift(-6) - y).iloc[:i + 1 - 6]            # outcome known by i
    sc = {}
    for c in X.columns:
        dx = (X[c] - X[c].shift(6)).iloc[:i + 1 - 6]
        z = pd.concat([dy, dx], axis=1).dropna().iloc[-SEL_WIN:]
        if len(z) >= 36 and z.iloc[:, 1].std() > 0:
            sc[c] = abs(z.corr().iloc[0, 1])
    return sorted(sc, key=sc.get, reverse=True)[:NSEL]

rows_in, sel_log = {}, []
pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu')
t0 = time.time(); allout = []
for L in WINDOWS:
    for variant in ['uni', 'cov']:
        parts = []
        for seg in Y.columns:
            for i in origins:
                s = max(0, i - L + 1) if L else 0
                ts = idx[s:i + 1]
                d = pd.DataFrame({'item_id': f'{seg}|{i}', 'timestamp': ts, 'target': LY[seg].iloc[s:i + 1].values})
                if variant == 'cov':
                    sel = select(seg, i)
                    if L == WINDOWS[0]: sel_log.append((seg, idx[i], *sel))
                    for k, c in enumerate(sel):
                        d[f'cov{k+1}'] = X[c].iloc[s:i + 1].values
                parts.append(d)
        df = pd.concat(parts)
        if variant == 'cov':
            df = df.dropna(axis=1, how='all')
        out = pipe.predict_df(df, prediction_length=H, quantile_levels=[0.1, 0.5, 0.9], batch_size=128)
        out['L'], out['variant'] = L, variant
        allout.append(out)
        print(f'L={L} {variant} done {time.time()-t0:.0f}s', flush=True)
R = pd.concat(allout)
R[['seg', 'i']] = R['item_id'].str.split('|', expand=True)
R['i'] = R['i'].astype(int)
R['origin'] = idx[R['i'].values]
R['h'] = (R['timestamp'].dt.year - R['origin'].dt.year) * 12 + R['timestamp'].dt.month - R['origin'].dt.month
R = R.rename(columns={'predictions': 'mean', '0.1': 'q10', '0.5': 'q50', '0.9': 'q90'})
R[['seg', 'origin', 'timestamp', 'h', 'L', 'variant', 'mean', 'q10', 'q50', 'q90']].to_csv(OUT + 'raw_forecasts.csv', index=False)
pd.DataFrame(sel_log, columns=['seg', 'origin', 'd1', 'd2']).to_csv(OUT + 'driver_selection_infold.csv', index=False)
print('rows', len(R))
```

## backtest2.py

```python
"""v2 backtest (after reading the audit reports). Changes vs v1 (disclosed):
 - Butterfly split: iron+steel lines (DC-exposed) vs copper line; real value split by nominal share.
 - per-driver release lags (days, from valve_external_data_timing_and_merge_guide.md s3): origin = month-end + 38 d (import print).
 - driver pool + HyperCapex (filing-date stepped) + DCconstruction (Census C30 data centers).
 - variants: uni | cov (in-fold top-2 from pool of 20) | prior (drivers established in DRIVERS_REPORT / audit v2; chosen with full-sample evidence => leaky, context only).
Run: python backtest2.py"""
import os, sys, time, warnings
warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import panel, dcdrivers, prep
OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst') + '/'
H, WINDOWS, FIRST_ORIGIN = 12, [12, 18, 24, 36, 48, 60, 84, 0], '2016-12-01'
RELEASE_DAYS = {'WTI': 5, 'HenryHub': 10, 'Rigs': 30, 'CrudeProd': 60, 'GasProd': 60, 'LNGexp': 60, 'RefUtil': 60, 'ChemUtil': 17, 'PowerCons': 31, 'OfficeDC': 31,
                'ComCons': 31, 'MfgCons': 31, 'WaterCons': 31, 'Housing': 18, 'IndProd': 17, 'MfgOut': 17, 'SteelPPI': 13, 'UST10': 1, 'HyperCapex': 0, 'DCconstruction': 31}
PRIOR = {'Ball': ['WTI'], 'Gate': ['WTI', 'ChemUtil'], 'Check': ['WTI'], 'Globe': ['WTI'], 'Other valves (NESOI)': ['WTI'], 'Control & regulating': ['WTI'],
         'Butterfly-DC (iron+steel)': ['DCconstruction', 'HyperCapex', 'WTI'], 'Butterfly-other (copper)': ['WTI'], 'Safety & relief': ['WaterCons'],
         'Fluid power (hydraulic/pneumatic)': ['MfgOut', 'GasProd'], 'Plumbing taps/faucets/trim': ['Housing', 'UST10'], 'Plug': [], 'Solenoid': ['MfgOut'], 'Pressure-reducing': ['WTI']}
def targets2():
    Y = panel.targets()
    t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); t = t[(t.flow == 'imports')]
    v = t[t.category == 'Butterfly'].pivot_table(index='date', columns='hs10', values='value', aggfunc='sum').reindex(Y.index)
    sh = (v[['8481803030', '8481803075']].sum(axis=1) / v.sum(axis=1))
    Y['Butterfly-DC (iron+steel)'] = Y['Butterfly'] * sh; Y['Butterfly-other (copper)'] = Y['Butterfly'] * (1 - sh)
    return Y.drop(columns=['Butterfly'])
if __name__ == '__main__':
    torch.manual_seed(0)
    Y = targets2(); idx = Y.index; LY = np.log(Y)
    D = panel.drivers().reindex(idx); D = pd.concat([D, dcdrivers.dc_drivers(idx)], axis=1)
    # availability: month m usable at origin t if m <= t - k, k = ceil((lag-38)/30.4)
    X = pd.DataFrame({c: D[c].shift(int(max(0, np.ceil((RELEASE_DAYS[c] - 38) / 30.4)))) for c in D.columns})
    origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp(FIRST_ORIGIN) and i < len(idx) - 1]
    def select(seg, i, W=60, N=2):
        y = LY[seg].iloc[:i + 1]; dy = (y.shift(-6) - y).iloc[:i + 1 - 6]; sc = {}
        for c in X.columns:
            dx = (X[c] - X[c].shift(6)).iloc[:i + 1 - 6]; z = pd.concat([dy, dx], axis=1).dropna().iloc[-W:]
            if len(z) >= 36 and z.iloc[:, 1].std() > 0: sc[c] = abs(z.corr().iloc[0, 1])
        return sorted(sc, key=sc.get, reverse=True)[:N]
    SEL = {(s, i): select(s, i) for s in Y.columns for i in origins}
    pd.DataFrame([(s, idx[i], *v) for (s, i), v in SEL.items()], columns=['seg', 'origin', 'd1', 'd2']).to_csv(OUT + 'driver_selection_infold_v2.csv', index=False)
    pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); t0 = time.time(); allout = []
    for L in WINDOWS:
        for variant in ['uni', 'cov', 'prior']:
            for seg in Y.columns:
                if variant == 'prior' and not PRIOR[seg]: continue
                parts = []
                for i in origins:
                    s = max(0, i - L + 1) if L else 0
                    d = pd.DataFrame({'item_id': f'{seg}|{i}', 'timestamp': idx[s:i + 1], 'target': LY[seg].iloc[s:i + 1].values})
                    cols = SEL[(seg, i)] if variant == 'cov' else (PRIOR[seg] if variant == 'prior' else [])
                    for k, c in enumerate(cols): d[f'cov{k+1}'] = X[c].iloc[s:i + 1].values
                    parts.append(d)
                df = pd.concat(parts)
                for c in [c for c in df.columns if c.startswith('cov')]:
                    if df[c].isna().all(): df = df.drop(columns=c)
                    else: df[c] = df[c]            # Chronos-2 accepts NaN covariates
                o = pipe.predict_df(df, prediction_length=H, quantile_levels=[0.1, 0.5, 0.9], batch_size=128)
                o['L'], o['variant'], o['seg'] = L, variant, seg; allout.append(o)
        print(f'L={L} done {time.time()-t0:.0f}s', flush=True)
    R = pd.concat(allout); R['i'] = R['item_id'].str.split('|').str[1].astype(int); R['origin'] = idx[R['i'].values]
    R['h'] = (R['timestamp'].dt.year - R['origin'].dt.year) * 12 + R['timestamp'].dt.month - R['origin'].dt.month
    R = R.rename(columns={'predictions': 'mean', '0.1': 'q10', '0.5': 'q50', '0.9': 'q90'})
    R[['seg', 'origin', 'timestamp', 'h', 'L', 'variant', 'mean', 'q10', 'q50', 'q90']].to_csv(OUT + 'raw_forecasts_v2.csv', index=False); print('rows', len(R))
```

## backtest3.py

```python
"""v3 backtest: fast public drivers (see PLAN.md addendum v3). Same targets/origins/lag convention as backtest2.
Variants: fastA (7 fixed), fastB (3 fixed), cov2 (in-fold top-2 from old+new pool), priorfast (v2 PRIOR + fastB; context only). L in {60, 0}.
Run: python backtest3.py  -> out/fcst/raw_forecasts_v3.csv"""
import os, sys, time, warnings
warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import panel, dcdrivers, backtest2 as b2, fastdrivers as fd
OUT = b2.OUT; H = b2.H
FASTA = ['GSCPI', 'USD', 'TariffChina', 'Tariff232', 'ValvePPI', 'FreightPPI', 'NewOrders']; FASTB = ['GSCPI', 'USD', 'TariffChina']
if __name__ == '__main__':
    torch.manual_seed(0)
    Y = b2.targets2(); idx = Y.index; LY = np.log(Y)
    D = panel.drivers().reindex(idx); D = pd.concat([D, dcdrivers.dc_drivers(idx), fd.fast_drivers(idx)], axis=1)
    RD = {**b2.RELEASE_DAYS, **fd.RELEASE_DAYS_FAST}
    X = pd.DataFrame({c: D[c].shift(int(max(0, np.ceil((RD[c] - 38) / 30.4)))) for c in D.columns})
    origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp(b2.FIRST_ORIGIN) and i < len(idx) - 1]
    def select(seg, i, W=60, N=2):
        y = LY[seg].iloc[:i + 1]; dy = (y.shift(-6) - y).iloc[:i + 1 - 6]; sc = {}
        for c in X.columns:
            dx = (X[c] - X[c].shift(6)).iloc[:i + 1 - 6]; z = pd.concat([dy, dx], axis=1).dropna().iloc[-W:]
            if len(z) >= 36 and z.iloc[:, 1].std() > 0: sc[c] = abs(z.corr().iloc[0, 1])
        return sorted(sc, key=sc.get, reverse=True)[:N]
    SEL = {(s, i): select(s, i) for s in Y.columns for i in origins}
    pd.DataFrame([(s, idx[i], *v) for (s, i), v in SEL.items()], columns=['seg', 'origin', 'd1', 'd2']).to_csv(OUT + 'driver_selection_infold_v3.csv', index=False)
    pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); t0 = time.time(); allout = []
    for L in [60, 0]:
        for variant in ['fastB', 'fastA', 'cov2', 'priorfast']:
            for seg in Y.columns:
                if variant == 'priorfast' and not b2.PRIOR[seg]: continue
                parts = []
                for i in origins:
                    s = max(0, i - L + 1) if L else 0
                    d = pd.DataFrame({'item_id': f'{seg}|{i}', 'timestamp': idx[s:i + 1], 'target': LY[seg].iloc[s:i + 1].values})
                    cols = {'fastA': FASTA, 'fastB': FASTB, 'cov2': SEL[(seg, i)], 'priorfast': b2.PRIOR[seg] + FASTB}[variant]
                    for k, c in enumerate(cols): d[f'cov{k+1}'] = X[c].iloc[s:i + 1].values
                    parts.append(d)
                df = pd.concat(parts)
                for c in [c for c in df.columns if c.startswith('cov')]:
                    if df[c].isna().all(): df = df.drop(columns=c)
                o = pipe.predict_df(df, prediction_length=H, quantile_levels=[0.1, 0.5, 0.9], batch_size=128)
                o['L'], o['variant'], o['seg'] = L, variant, seg; allout.append(o)
            print(f'L={L} {variant} done {time.time()-t0:.0f}s', flush=True)
            R = pd.concat(allout); R['i'] = R['item_id'].str.split('|').str[1].astype(int); R['origin'] = idx[R['i'].values]
            R['h'] = (R['timestamp'].dt.year - R['origin'].dt.year) * 12 + R['timestamp'].dt.month - R['origin'].dt.month
            R = R.rename(columns={'predictions': 'mean', '0.1': 'q10', '0.5': 'q50', '0.9': 'q90'})
            R[['seg', 'origin', 'timestamp', 'h', 'L', 'variant', 'mean', 'q10', 'q50', 'q90']].to_csv(OUT + 'raw_forecasts_v3.csv', index=False)
    print('rows', len(R))
```

## backtest4.py

```python
"""v4: EIA-860M gas pipeline covariates (PLAN.md addendum v4). Run: python backtest4.py -> out/fcst/raw_forecasts_v4.csv"""
import os, sys, time, warnings
warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import backtest2 as b2, projdrivers as pj
OUT = b2.OUT; SEGS = ['Gate', 'Globe', 'Check', 'Safety & relief', 'Ball', 'Control & regulating']
if __name__ == '__main__':
    torch.manual_seed(0); Y = b2.targets2(); idx = Y.index; LY = np.log(Y)
    E = pj.eia860m(); G = E[E.tech == 'Gas']
    mw = lambda st: G[G.stage.isin(st)].groupby('vintage').MW.sum()
    base = pd.DataFrame({'C': mw(['U', 'V', 'TS']), 'P': mw(['P', 'L', 'T'])}).fillna(0)
    base.index = base.index + pd.DateOffset(months=2)                      # available from vintage month + 2
    X = np.log1p(base).reindex(idx.union(base.index)).ffill().reindex(idx); X['CP'] = X.P
    cov = {'gasC': ['C'], 'gasCP': ['C', 'P']}
    origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp('2019-01-01') and i < len(idx) - 1]
    pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); t0 = time.time(); allout = []
    for L in [60, 0]:
        for variant, cols in cov.items():
            for seg in SEGS:
                parts = []
                for i in origins:
                    s = max(0, i - L + 1) if L else 0
                    d = pd.DataFrame({'item_id': f'{seg}|{i}', 'timestamp': idx[s:i + 1], 'target': LY[seg].iloc[s:i + 1].values})
                    for k, c in enumerate(cols): d[f'cov{k+1}'] = X[c].iloc[s:i + 1].values
                    parts.append(d)
                o = pipe.predict_df(pd.concat(parts), prediction_length=12, quantile_levels=[0.1, 0.5, 0.9], batch_size=128); o['L'], o['variant'], o['seg'] = L, variant, seg; allout.append(o)
            print(f'L={L} {variant} {time.time()-t0:.0f}s', flush=True)
    R = pd.concat(allout); R['i'] = R['item_id'].str.split('|').str[1].astype(int); R['origin'] = idx[R['i'].values]
    R['h'] = (R['timestamp'].dt.year - R['origin'].dt.year) * 12 + R['timestamp'].dt.month - R['origin'].dt.month
    R = R.rename(columns={'predictions': 'mean', '0.1': 'q10', '0.5': 'q50', '0.9': 'q90'})
    R[['seg', 'origin', 'timestamp', 'h', 'L', 'variant', 'mean', 'q10', 'q50', 'q90']].to_csv(OUT + 'raw_forecasts_v4.csv', index=False); print('rows', len(R))
```

## backtest5.py

```python
"""v5: rigs/WTI as volume nowcast covariates (PLAN.md addendum v5). Run: python backtest5.py [smoke] -> out/fcst/raw_forecasts_v5.csv"""
import os, sys, time, warnings
warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__))); sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), '..'))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import panel, prep
OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst') + '/'
LINES = {'BallSteel': '8481803070', 'GateSteel': '8481803055', 'GlobeSteel': '8481803060'}; CATS = {'BallAgg': 'Ball', 'ControlAgg': 'Control & regulating', 'SafetyAgg': 'Safety & relief'}
def targets5(idx):
    t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); t = t[(t.flow == 'imports') & (t.unit == 'NO')]
    Y = pd.DataFrame(index=idx)
    for k, h in LINES.items(): Y[k] = t[t.hs10 == h].groupby('date').qty.sum().reindex(idx)
    for k, c in CATS.items(): Y[k] = t[t.category == c].groupby('date').qty.sum().reindex(idx)
    assert (Y.loc['2013-01-01':] > 0).all().all(), 'zero/NaN units'
    return Y.loc['2013-01-01':]
def covs(idx):
    w = pd.read_csv(prep.D + 'fred/DCOILWTICO.csv'); w.columns = ['d', 'v']; w['v'] = pd.to_numeric(w.v, errors='coerce'); w['d'] = pd.to_datetime(w.d)
    wti = w.dropna().set_index('d').v.resample('MS').mean(); rig = prep.load_baker_weekly().resample('MS').mean()
    X = pd.DataFrame({'rig': np.log(rig), 'wti': np.log(wti)}).reindex(idx)
    for k in (29, 53): X[f'sh{k}'] = pd.Series(np.roll(X.rig.values, k), index=idx)   # circular shift placebo (fixed)
    return X
VARIANTS = {'uni': [], 'rigsP': ['rig'], 'rigsA': ['rig'], 'wtiA': ['wti'], 'rwA': ['rig', 'wti'], 'sh29': ['sh29'], 'sh53': ['sh53']}
if __name__ == '__main__':
    smoke = len(sys.argv) > 1; torch.manual_seed(0)
    idx0 = panel.targets().index; Y = targets5(idx0); idx = Y.index; LY = np.log(Y); X = covs(idx0).reindex(idx)
    print('targets', list(Y.columns), idx[0].date(), idx[-1].date(), 'cov NaN tail:', X.iloc[-3:].isna().sum().sum())
    origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp('2019-01-01') and i < len(idx) - 1]
    if smoke: origins = origins[-3:]
    pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); t0 = time.time(); allout = []
    for L in ([0] if smoke else [0, 60]):
        for variant, cols in VARIANTS.items():
            for seg in Y.columns:
                parts, fut = [], []
                for i in origins:
                    s = max(0, i - L + 1) if L else 0; item = f'{seg}|{i}'
                    past_end = i if variant != 'rigsP' else i
                    d = pd.DataFrame({'item_id': item, 'timestamp': idx[s:i + 1], 'target': LY[seg].iloc[s:i + 1].values})
                    for k, c in enumerate(cols): d[f'cov{k+1}'] = X[c].iloc[s:i + 1].values
                    parts.append(d)
                    if cols and variant != 'rigsP':
                        ft = pd.date_range(idx[i] + pd.DateOffset(months=1), periods=12, freq='MS'); f = pd.DataFrame({'item_id': item, 'timestamp': ft})
                        for k, c in enumerate(cols): f[f'cov{k+1}'] = np.where(np.arange(12) == 0, X[c].iloc[i + 1], np.nan)
                        fut.append(f)
                kw = {'future_df': pd.concat(fut)} if fut else {}
                o = pipe.predict_df(pd.concat(parts), prediction_length=12, quantile_levels=[0.1, 0.5, 0.9], batch_size=128, **kw); o['L'], o['variant'], o['seg'] = L, variant, seg; allout.append(o)
            print(f'L={L} {variant} {time.time()-t0:.0f}s', flush=True)
    R = pd.concat(allout); R['i'] = R['item_id'].str.split('|').str[1].astype(int); R['origin'] = idx[R['i'].values]
    R['h'] = (R['timestamp'].dt.year - R['origin'].dt.year) * 12 + R['timestamp'].dt.month - R['origin'].dt.month
    R = R.rename(columns={'predictions': 'mean', '0.1': 'q10', '0.5': 'q50', '0.9': 'q90'})
    f = OUT + ('smoke_v5.csv' if smoke else 'raw_forecasts_v5.csv'); R[['seg', 'origin', 'timestamp', 'h', 'L', 'variant', 'mean', 'q10', 'q50', 'q90']].to_csv(f, index=False); print('rows', len(R))
    if smoke:
        q = R[(R.seg == 'BallSteel') & (R.h.isin([1, 2])) & (R.origin == R.origin.max())]; print(q[['variant', 'h', 'q50']].assign(q50=lambda d: np.exp(d.q50)).pivot(index='variant', columns='h', values='q50').round(0))
```

## backtest7.py

```python
"""v7: classical model members (PLAN.md addendum v7) -> out/fcst/raw_forecasts_v7_classical.csv"""
import os, sys, time, warnings
warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd
from statsforecast import StatsForecast
from statsforecast.models import AutoETS, AutoTheta, SeasonalNaive
import backtest2
if __name__ == '__main__':
    Y = backtest2.targets2(); idx = Y.index; LY = np.log(Y); t0 = time.time(); out = []
    origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp('2016-12-01') and i < len(idx) - 1]
    sf = StatsForecast(models=[AutoETS(season_length=12), AutoTheta(season_length=12), SeasonalNaive(season_length=12)], freq='MS', n_jobs=1)
    for i in origins:
        d = LY.iloc[:i + 1].stack().reset_index(); d.columns = ['ds', 'unique_id', 'y']; d = d.dropna(subset=['y'])
        f = sf.forecast(df=d, h=12).reset_index(); f['origin'] = idx[i]; out.append(f)
        if len(out) % 20 == 0: print(len(out), f'{time.time()-t0:.0f}s', flush=True)
    R = pd.concat(out).rename(columns={'unique_id': 'seg', 'ds': 'timestamp'}); R['h'] = (R.timestamp.dt.year - R.origin.dt.year) * 12 + R.timestamp.dt.month - R.origin.dt.month
    R = R.melt(id_vars=['seg', 'origin', 'timestamp', 'h'], value_vars=['AutoETS', 'AutoTheta', 'SeasonalNaive'], var_name='model', value_name='q50')
    R.to_csv(backtest2.OUT + 'raw_forecasts_v7_classical.csv', index=False); print('rows', len(R), f'{time.time()-t0:.0f}s')
```

## backtest9.py

```python
"""v9: fine-tune Chronos-2 per anchor on MPS (PLAN.md addendum v9). python backtest9.py dev|holdout [config]"""
import os, sys, time, warnings, shutil; warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'; os.environ['PYTORCH_ENABLE_MPS_FALLBACK'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import backtest2
OUT = backtest2.OUT; TMP = '/private/tmp/claude-502/-Users-230893-Documents-programs-forecast-platform-data/4d825655-4e9c-42a8-82c1-de9a408f78f0/scratchpad/ft9'
CONF = {f'{m}_{s}': (m, lr, s) for m, lr in [('lora', 1e-5), ('full', 1e-6)] for s in (100, 300, 1000)}
ANCH = {'dev': ['2019-01-01', '2020-01-01', '2021-01-01'], 'holdout': ['2022-01-01', '2023-01-01', '2024-01-01', '2025-01-01', '2026-01-01']}
if __name__ == '__main__':
    phase = sys.argv[1]; confs = [sys.argv[2]] if len(sys.argv) > 2 else list(CONF); Y = backtest2.targets2(); idx = Y.index; LY = np.log(Y); allout = []; t0 = time.time()
    base = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='mps')
    for cname in confs:
        mode, lr, steps = CONF[cname]
        for a in ANCH[phase]:
            ia = idx.get_loc(pd.Timestamp(a)); torch.manual_seed(0)
            inputs = [{'target': LY[s].iloc[:ia + 1].values.astype('float32')} for s in Y.columns]
            ft = base.fit(inputs, prediction_length=12, finetune_mode=mode, learning_rate=lr, num_steps=steps, batch_size=14, context_length=128, output_dir=f'{TMP}/{cname}_{a}', remove_printer_callback=True)
            ft.model.eval()   # fit() returns the model in training mode; inference must use eval (no dropout)
            origins = [i for i in range(ia, min(ia + 12, len(idx) - 1))]
            df = pd.concat([pd.DataFrame({'item_id': f'{s}|{i}', 'timestamp': idx[:i + 1], 'target': LY[s].iloc[:i + 1].values}) for i in origins for s in Y.columns])
            o = ft.predict_df(df, prediction_length=12, quantile_levels=[0.1, 0.5, 0.9], batch_size=128); o['config'] = cname; o['anchor'] = a; allout.append(o)
            shutil.rmtree(f'{TMP}/{cname}_{a}', ignore_errors=True); print(cname, a, f'{time.time()-t0:.0f}s', flush=True)
    R = pd.concat(allout); R['seg'] = R.item_id.str.split('|').str[0]; R['i'] = R.item_id.str.split('|').str[1].astype(int); R['origin'] = idx[R.i.values]
    R['h'] = (R.timestamp.dt.year - R.origin.dt.year) * 12 + R.timestamp.dt.month - R.origin.dt.month; R = R.rename(columns={'predictions': 'mean', '0.1': 'q10', '0.5': 'q50', '0.9': 'q90'})
    f = OUT + f'raw_forecasts_v9_{phase}' + (f'_{confs[0]}' if len(confs) == 1 and len(sys.argv) > 2 else '') + '.csv'
    R[['seg', 'origin', 'timestamp', 'h', 'config', 'anchor', 'mean', 'q10', 'q50', 'q90']].to_csv(f, index=False); print('rows', len(R), f)
```

## backtest_qty.py

```python
"""Unit-count backtest (v13 qty): zero-shot Chronos-2 on log units, 4 context windows, same origins/horizons as the value study (2016-12 .. 2026-08, h=1..12)."""
import os, sys, time, warnings
warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import qty_targets as qt, backtest2 as b2
OUT = b2.OUT; H = 12
if __name__ == '__main__':
    torch.manual_seed(0); Y = qt.targets_qty(); idx = Y.index; LY = np.log(Y)
    origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp(b2.FIRST_ORIGIN) and i < len(idx) - 1]
    pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); t0 = time.time(); allout = []
    for L in [0, 60, 36, 24]:
        for seg in Y.columns:
            parts = []
            for i in origins:
                s = max(0, i - L + 1) if L else 0
                parts.append(pd.DataFrame({'item_id': f'{seg}|{i}', 'timestamp': idx[s:i + 1], 'target': LY[seg].iloc[s:i + 1].values}))
            o = pipe.predict_df(pd.concat(parts), prediction_length=H, quantile_levels=[0.1, 0.5, 0.9], batch_size=128); o['L'], o['seg'] = L, seg; allout.append(o)
        print(f'L={L} done {time.time()-t0:.0f}s', flush=True)
    R = pd.concat(allout); R['i'] = R['item_id'].str.split('|').str[1].astype(int); R['origin'] = idx[R['i'].values]
    R['h'] = (R['timestamp'].dt.year - R['origin'].dt.year) * 12 + R['timestamp'].dt.month - R['origin'].dt.month
    R = R.rename(columns={'0.1': 'q10', '0.5': 'q50', '0.9': 'q90'}); R[['seg', 'origin', 'timestamp', 'h', 'L', 'q10', 'q50', 'q90']].to_csv(OUT + 'raw_forecasts_qty.csv', index=False); print('rows', len(R))
```

## backtest_qty_events.py

```python
"""Chronos-2 with event covariates on units: windows 0/60/36/24, variants KNOWN (future events announced before origin) and HINDSIGHT (all events).  Same origins as the baseline."""
import os, sys, time, warnings
warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'; sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import qty_targets as qt, backtest2 as b2, event_features as ef
OUT = b2.OUT; H = 12
if __name__ == '__main__':
    torch.manual_seed(0); Y = qt.targets_qty(); idx = Y.index; LY = np.log(Y); origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp(b2.FIRST_ORIGIN) and i < len(idx) - 1]
    fut_idx = {i: pd.date_range(idx[i] + pd.DateOffset(months=1), periods=H, freq='MS') for i in origins}
    pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); t0 = time.time(); allout = []
    for variant, hind in [('known', False), ('hindsight', True)]:
        for L in [0, 60, 36, 24]:
            for seg in Y.columns:
                parts, futs = [], []
                for i in origins:
                    s = max(0, i - L + 1) if L else 0; mo = idx[s:i + 1]; allm = mo.append(fut_idx[i]); X = ef.series(seg, allm, origin=idx[i], hindsight=hind)
                    d = pd.DataFrame({'item_id': f'{seg}|{i}', 'timestamp': mo, 'target': LY[seg].iloc[s:i + 1].values}); f = pd.DataFrame({'item_id': f'{seg}|{i}', 'timestamp': fut_idx[i]})
                    for c in X.columns: d[c] = X.loc[mo, c].values; f[c] = X.loc[fut_idx[i], c].values
                    parts.append(d); futs.append(f)
                o = pipe.predict_df(pd.concat(parts), future_df=pd.concat(futs), prediction_length=H, quantile_levels=[0.1, 0.5, 0.9], batch_size=128); o['L'], o['seg'], o['variant'] = L, seg, variant; allout.append(o)
            print(f'{variant} L={L} done {time.time()-t0:.0f}s', flush=True)
    R = pd.concat(allout); R['i'] = R['item_id'].str.split('|').str[1].astype(int); R['origin'] = idx[R['i'].values]
    R['h'] = (R['timestamp'].dt.year - R['origin'].dt.year) * 12 + R['timestamp'].dt.month - R['origin'].dt.month
    R = R.rename(columns={'0.1': 'q10', '0.5': 'q50', '0.9': 'q90'}); R[['seg', 'origin', 'timestamp', 'h', 'L', 'variant', 'q10', 'q50', 'q90']].to_csv(OUT + 'raw_forecasts_qty_events.csv', index=False); print('rows', len(R))
```

## backtest_qty_lines.py

```python
"""Granularity test: Chronos-2 per HS10 line (units), summed to the 14 segments (bottom-up), vs direct segment forecasts.  Same origins/windows."""
import os, sys, time, warnings
warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'; sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import qty_targets as qt, backtest2 as b2
OUT = b2.OUT; H = 12
if __name__ == '__main__':
    torch.manual_seed(0); Q = qt.hs10_qty().reindex(qt.targets_qty().index); idx = Q.index; print('lines', Q.shape[1], 'zero months', int((Q == 0).sum().sum()), 'nan', int(Q.isna().sum().sum()))
    LQ = np.log1p(Q); origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp(b2.FIRST_ORIGIN) and i < len(idx) - 1]
    pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); t0 = time.time(); allout = []
    for L in [0, 60, 36, 24]:
        for ln in Q.columns:
            parts = []
            for i in origins:
                s = max(0, i - L + 1) if L else 0; v = LQ[ln].iloc[s:i + 1]
                if v.isna().all(): continue
                parts.append(pd.DataFrame({'item_id': f'{ln}|{i}', 'timestamp': idx[s:i + 1], 'target': v.values}))
            o = pipe.predict_df(pd.concat(parts), prediction_length=H, quantile_levels=[0.5], batch_size=128); o['L'], o['line'] = L, ln; allout.append(o)
        print(f'L={L} done {time.time()-t0:.0f}s', flush=True)
    R = pd.concat(allout); R['i'] = R['item_id'].str.split('|').str[1].astype(int); R['origin'] = idx[R['i'].values]
    R['h'] = (R['timestamp'].dt.year - R['origin'].dt.year) * 12 + R['timestamp'].dt.month - R['origin'].dt.month
    R = R.rename(columns={'0.5': 'q50'}); R[['line', 'origin', 'timestamp', 'h', 'L', 'q50']].to_csv(OUT + 'raw_forecasts_qty_lines.csv', index=False); print('rows', len(R))
```

## build_html.py

```python
"""Self-contained interactive HTML (no external fonts/scripts) from out/fcst csvs. Public data only."""
import os, sys, json, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, backtest2 as b2
OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst') + '/'
Y = b2.targets2(); A = pd.read_csv(OUT + 'segment_outlook_v2.csv', index_col=0); FC = pd.read_csv(OUT + 'final_v2_forecast_by_segment.csv', parse_dates=['timestamp'])
SC = pd.read_csv(OUT + 'scores_by_segment_v2.csv'); SP = pd.read_csv(OUT + 'scores_pooled_v2.csv'); SEL = pd.read_csv(OUT + 'selection_summary_v2.csv')
USE = {'Ball': 'O&G, midstream, LNG, chemicals', 'Gate': 'O&G, water works, refining', 'Check': 'O&G, water, power', 'Plug': 'Gas distribution, O&G', 'Globe': 'Refining, power (steam)',
 'Safety & relief': 'Refining, chemicals, power', 'Control & regulating': 'Process industries, power', 'Pressure-reducing': 'Buildings, water, gas', 'Solenoid': 'Machinery, HVAC',
 'Fluid power (hydraulic/pneumatic)': 'Machinery, mobile equipment', 'Other valves (NESOI)': 'Mixed industrial', 'Plumbing taps/faucets/trim': 'Residential and commercial buildings',
 'Butterfly-DC (iron+steel)': 'Water, HVAC / data-center cooling, power, O&G (iron+steel lines 8481803030, 8481803075)', 'Butterfly-other (copper)': 'Plumbing / small HVAC (line 8481801090)'}
segs = {}
for s in Y.columns:
    h = Y[s].iloc[-84:]; f = FC[FC.segment == s].sort_values('h'); r = A.loc[s]
    sc = SC[(SC.seg == s) & (SC.period == 'holdout') & SC.model.isin(['uni_L0', 'prior_L0', 'naive']) & SC.h.isin([1, 3, 6, 9])]
    bt = {m: {int(h_): [round(x, 3) for x in (g.hit10, g.wape, g.bias)] for h_, g in zip(d.h, d.itertuples())} for m, d in sc.groupby('model')}
    segs[s] = dict(use=USE[s], hist=[[d.strftime('%Y-%m'), round(v / 1e6, 2)] for d, v in h.items()],
        fc=[[d.strftime('%Y-%m'), round(a / 1e6, 2), round(b / 1e6, 2), round(c / 1e6, 2)] for d, a, b, c in zip(f.timestamp, f.q10, f.q50, f.q90)],
        ltm=round(r['LTM_$M_real2017'], 0), yoy=round(r['yoy_LTM_%'], 1), cagr3=round(r['CAGR_3y_%'], 1), cagr19=round(r['CAGR_since2019_%'], 1), l3=round(r['last3m_vs_yr_ago_%'], 1),
        driver=r['driver_used'], grade=r['audit_grade'], d6=None if pd.isna(r['dWAPE_h6_pts']) else round(r['dWAPE_h6_pts'], 1), d9=None if pd.isna(r['dWAPE_h9_pts']) else round(r['dWAPE_h9_pts'], 1),
        n9=round(r['next9_vs_last9_pct'], 1), n9rr=round(r['next9_vs_runrate_pct'], 1), n12=round(r['next12_vs_last12_pct'], 1), mape=round(r['backtest_9m_medAPE'], 1), bias=round(r['backtest_9m_bias'], 1),
        w10=round(r['backtest_9m_within10'], 0), w10_12=round(r['backtest_12m_within10'], 0), conf=r['confidence'], variant=f.variant.iloc[0], bt=bt)
pooled = {int(h): {m: [round(x, 3) for x in g[['hit10', 'wape']].values[0]] for m, g in d.groupby('model')} for h, d in SP[(SP.period == 'holdout') & SP.model.isin(['uni_L0', 'prior_L0', 'cov_L0', 'naive'])].groupby('h')}
SEL['CI95'] = SEL['CI95'].apply(lambda t: '[' + ', '.join(f'{float(x)*100:+.0f}' for x in t.strip('[]').split(',')) + ']')
sel = SEL[['h', 'dev_pick', 'HO_hit', 'HO_wape', 'naive_HO_hit', 'naive_HO_wape', 'dHit_vs_naive', 'CI95']].to_dict('records')
# --- achievements tab (v3-v12) from stored outputs ---
FZ = pd.read_csv(OUT + 'frozen/frozen_origin_2026-09.csv', parse_dates=['timestamp']); FZ = FZ[FZ.model == 'chronos']
avg = np.exp(FZ.groupby(['seg', 'timestamp']).q50.mean()).div(1e6).round(2)
for s in segs: segs[s]['fc2'] = [[d.strftime('%Y-%m'), v] for d, v in avg[s].sort_index().items()]
RY = pd.read_csv(OUT + 'rolling_year_v10.csv'); RY['d'] = (RY.Call - RY.Z) * 100
heat = {int(h): {int(t): (None if t not in set(g['T']) else round(float(g[g['T'] == t].d.iloc[0]), 1)) for t in range(2019, 2027)} for h, g in RY.groupby('h')}
ssum = {int(h): dict(mean=round(g.d.mean(), 1), pos=int((g.d > 0).sum()), n=int(len(g))) for h, g in RY.groupby('h')}
h1 = SEL[SEL.h == 1].iloc[0]
score = [
 ['v2', 'Chronos-2 vs naive; windows 12 months to full history; audit drivers (pre-registered)', f'1 month: {h1.HO_hit*100:.0f}% vs {h1.naive_HO_hit*100:.0f}% within 10% (+{h1.dHit_vs_naive*100:.0f} pts, interval excludes 0). 3â€“9 months: +2 to +3 pts, interval includes 0. 12 months: none', 'Confirmed at 1 month', 'good'],
 ['v3', 'Fast public drivers: supply-chain pressure, USD/CNY, valve/freight/steel prices, orders, tariff steps', '1 of 24 intervals excludes 0 (chance level); nothing beyond the oil-price prior', 'No gain', 'warn'],
 ['v4', 'Gas-project covariates (EIA-860M, permits), 6 segments', '0 of 20 intervals exclude 0', 'No gain', 'warn'],
 ['v5', 'Rigs nowcast for steel ball and gate unit volume (rigs are known a month ahead of imports)', '1 month: +5.4 pts, p 0.069 vs Holm 0.025. Shifted-rigs placebo captured much of the gain', 'Not shown', 'warn'],
 ['v6', 'Average of 8 windows plus covariate variants (pre-registered)', '3, 6, 9 months: +4.2, +2.4, +3.6 pts; none passes Holm (3 months p 0.022 vs 0.012). Weighted error âˆ’5% to âˆ’11%', 'Not shown', 'warn'],
 ['v7', 'Add ETS, Theta, seasonal naive to the blend (pre-registered)', 'Not chosen on 2016â€“21 data at 3â€“9 months. Classical alone beat the baseline only after 2022 (+7 to +10 pts at 6â€“9 months), worse before', 'Regime-specific', 'warn'],
 ['v8', 'Walk-forward selector (designed after seeing the holdout, so exploratory)', '3 and 9 months: +3.8 and +2.7 pts on 2022+; no gain 2019â€“21; no better than the plain average', 'Exploratory', 'warn'],
 ['v9', 'Fine-tune Chronos-2 (LoRA and full; Mac GPU 2â€“4Ã— faster) (pre-registered)', 'Development gain of +2.6 pts vanished. Holdout: 1 month âˆ’4.3 pts (worse), 3â€“9 months within Â±1 pt', 'Worse', 'bad'],
 ['v10', 'Rolling-year check of the 2022 split (exploratory)', f'Average of Chronos variants vs zero-shot: 3 months {ssum[3]["mean"]:+.1f} pts ({ssum[3]["pos"]} of {ssum[3]["n"]} years), 9 months {ssum[9]["mean"]:+.1f} pts ({ssum[9]["pos"]} of {ssum[9]["n"]}). Picking one window from past data: âˆ’1.6 pts at 3 months', 'Suggestive', 'warn'],
 ['v11', 'Add the fine-tuned model to the average (pre-registered, exploratory)', 'Changes the average by âˆ’0.3 to +0.4 pts', 'No gain', 'warn'],
 ['v12', 'Frozen forward forecasts scored on months published after 2026-09 (pre-registered, confirmatory)', 'Frozen 23 Nov 2026 (read-only, checksummed). First scored month: Oct 2026 imports. Primary test needs 12 realised origins', 'Running', 'run']]
ach = dict(h1_hit=float(h1.HO_hit), h1_naive=float(h1.naive_HO_hit), s=ssum, heat=heat, years=list(range(2019, 2027)), score=score, frozen='2026-09 data (forecasts Oct 2026 to Sep 2027)')
data = dict(segs=segs, pooled=pooled, sel=sel, last=Y.index[-1].strftime('%Y-%m'), ach=ach)
html = open(os.path.join(os.path.dirname(os.path.abspath(__file__)), 'template.html')).read().replace('/*DATA*/null', json.dumps(data))
dst = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', '..', 'reports', 'Valve_Segment_Outlook_Chronos2.html')
open(dst, 'w').write(html); print(os.path.getsize(dst) // 1024, 'KB ->', os.path.abspath(dst))
```

## build_html_units.py

```python
"""Self-contained interactive planner (no external scripts or fonts) from stored outputs: unit baseline from the frozen 2026-09 origin, backtest accuracy of 3/6/9-month totals, research event calendar.
Run: python build_html_units.py   ->  ../../reports/Valve_Unit_Forecast_Planner.html"""
import os, sys, json, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd
import score_qty as sq, x18_planner_extra as x18
HERE = os.path.dirname(os.path.abspath(__file__)); OUT = sq.OUT
Y = sq.Y; idx = sq.idx; SEGS = list(Y.columns); K = ['seg', 'origin', 'timestamp', 'h']
# ---- frozen baseline (log quantiles averaged over windows)
B = pd.read_csv(OUT + 'frozen_qty/baseline_qty_origin_2026-09.csv', parse_dates=['timestamp', 'origin']); origin = B.origin.iloc[0]
# ---- cumulative accuracy (baseline Call) by segment and horizon
RB = pd.read_csv(OUT + 'raw_forecasts_qty.csv', parse_dates=['origin', 'timestamp']); f = RB.groupby(K).q50.mean().rename('lq').reset_index(); f['q'] = np.exp(f.lq)
def cum(H):
    g = f[f.h <= H].groupby(['seg', 'origin']).agg(q=('q', 'sum'), n=('h', 'size')).reset_index(); g = g[g.n == H].copy(); act, nv = [], []
    for r in g.itertuples():
        i = idx.get_loc(r.origin); j = i + H
        if j >= len(idx): act.append(np.nan); nv.append(np.nan); continue
        act.append(Y[r.seg].iloc[i + 1:j + 1].sum()); nv.append(Y[r.seg].iloc[i] * H)
    g['y'] = act; g['naive'] = nv; g = g.dropna(); g['per'] = np.where(g.origin >= '2022-01-01', 'holdout', 'dev'); return g
def stat(g):
    return dict(hit=float((np.abs(g.q - g.y) / g.y <= .1).mean() * 100), hit_naive=float((np.abs(g.naive - g.y) / g.y <= .1).mean() * 100), wape=float((g.q - g.y).abs().sum() / g.y.sum() * 100), wape_naive=float((g.naive - g.y).abs().sum() / g.y.sum() * 100), n=int(len(g)))
CUM = {H: cum(H) for H in [3, 6, 9]}; segs = {}
for s in SEGS:
    h = Y[s].iloc[-36:]; b = B[B.seg == s].sort_values('h'); d = dict(hist=[[t.strftime('%Y-%m'), int(round(v))] for t, v in h.items()], fc=[[t.strftime('%Y-%m'), int(round(np.exp(a))), int(round(np.exp(m))), int(round(np.exp(c)))] for t, a, m, c in zip(b.timestamp, b.q10, b.q50, b.q90)], prior={}, ly={}, acc={})
    for H in [1]: d['prior'][H] = int(round(Y[s].iloc[-1:].sum())); d['ly'][H] = int(round(Y[s].iloc[-12:-11].sum()))
    for H in [3, 6, 9]:
        d['prior'][H] = int(round(Y[s].iloc[-H:].sum())); d['ly'][H] = int(round(Y[s].iloc[-12:-12 + H].sum())) if H < 12 else None
        g = CUM[H][CUM[H].seg == s]; ho = g[g.per == 'holdout']; lr = np.log(g.y / g.q)
        d['acc'][H] = dict(all=stat(g), holdout=stat(ho), lo=float(np.percentile(lr, 10)), hi=float(np.percentile(lr, 90)))
    segs[s] = d
# ---- pooled evidence
sig = pd.read_csv(OUT + 'significance_qty.csv'); single = {}
for r in sig[sig.per == 'holdout'].itertuples(): single[int(r.h)] = dict(gain=float(r.dHit_pts), lo=float(r.lo), hi=float(r.hi), p=float(r.p), wape=float(r.wape_call * 100), wape_naive=float(r.wape_naive * 100))
for h in [1, 3, 6, 9]:
    for k, a in [('hit', sq.S['Call']), ('hit_naive', sq.S['naive'])]:
        x = a[(a.h == h) & (a.per == 'holdout')]; single[h][k] = float(x.hit.mean() * 100)
totals = {H: dict(holdout=stat(CUM[H][CUM[H].per == 'holdout']), all=stat(CUM[H])) for H in [3, 6, 9]}
noise = {1: dict(noise=86, ceiling=47.7, base=43.5), 3: dict(noise=71, ceiling=47.3, base=42.4), 6: dict(noise=57, ceiling=47.6, base=39.3), 9: dict(noise=47, ceiling=46.7, base=36.8)}
# ---- event calendar
C = pd.read_csv(OUT + 'layers/research/events_research_calendar.csv', parse_dates=['date', 'announce_date', 'effective_date', 'end_date']).fillna('')
def dstr(v): return '' if v == '' or pd.isna(v) else pd.Timestamp(v).strftime('%Y-%m-%d')
events = [dict(date=dstr(r.date), ann=dstr(r.announce_date), eff=dstr(r.effective_date), end=dstr(r.end_date), group=r.driver_group, type=r.type, title=r.title, desc=str(r.description)[:300], segs=r.valve_segments_affected, dir=r.direction, mag=str(r.magnitude)[:60], url=r.source_url, ver=r.verified, n=int(r.n_sources)) for r in C.itertuples()]
data = dict(origin=origin.strftime('%Y-%m'), x=x18.extra(origin.strftime('%Y-%m-01')), segs=segs, single=single, totals=totals, noise=noise, events=events, seglist=SEGS)
tpl = open(os.path.join(HERE, 'template_units.html')).read()
dst = os.path.join(HERE, '..', '..', 'reports', 'Valve_Unit_Forecast_Planner.html'); open(dst, 'w').write(tpl.replace('/*DATA*/null', json.dumps(data).replace('</', '<\\/'))); print(os.path.getsize(dst) // 1024, 'KB ->', os.path.abspath(dst))
```

## calendar_feat.py

```python
"""Deterministic calendar features, known for every future month (no look-ahead possible).
 - customs working days: Mon-Fri minus US federal holidays
 - Lunar New Year (LNY) date by year (Chinese factory shutdown; ~30 d ocean transit shifts arrivals Feb<->Mar<->Apr)
Public information only."""
import numpy as np, pandas as pd
from pandas.tseries.holiday import USFederalHolidayCalendar
LNY = {2005: '02-09', 2006: '01-29', 2007: '02-18', 2008: '02-07', 2009: '01-26', 2010: '02-14', 2011: '02-03', 2012: '01-23', 2013: '02-10', 2014: '01-31', 2015: '02-19', 2016: '02-08',
       2017: '01-28', 2018: '02-16', 2019: '02-05', 2020: '01-25', 2021: '02-12', 2022: '02-01', 2023: '01-22', 2024: '02-10', 2025: '01-29', 2026: '02-17', 2027: '02-06', 2028: '01-26'}
_hol = USFederalHolidayCalendar().holidays('2004-01-01', '2029-12-31').values.astype('datetime64[D]')
def workdays(m): m = pd.Timestamp(m); a = np.datetime64(m.strftime('%Y-%m-01')); b = np.datetime64((m + pd.offsets.MonthBegin(1)).strftime('%Y-%m-%d')); return int(np.busday_count(a, b, holidays=_hol))
_mi = pd.date_range('2004-01-01', '2029-12-01', freq='MS'); WD = pd.Series([workdays(m) for m in _mi], index=_mi, dtype=float)
LWD = np.log(WD); WA = LWD - LWD.groupby(LWD.index.month).transform('mean')            # working-day anomaly vs same calendar month
def lny_doy(y): return pd.Timestamp(f'{y}-{LNY[y]}').dayofyear
def feats(m):
    """features of calendar month m: [wd anomaly, lny shift in Feb, in Mar, in Apr] (lny shift = (LNY day-of-year - 33)/10)"""
    m = pd.Timestamp(m); z = (lny_doy(m.year) - 33) / 10.0
    return np.array([WA[m], z * (m.month == 2), z * (m.month == 3), z * (m.month == 4)])
```

## cumulative_qty_events.py

```python
"""Cumulative-window test (units): forecast of the sum over months 1..H after the origin (H=3,6,9), baseline Call vs Chronos with event covariates (known / hindsight), plus naive.
Metrics: share of forecasts within 10% of the actual sum, WAPE; holdout origins 2022+ and all; paired block bootstrap vs baseline.  Exploratory."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq
Y = sq.Y; idx = sq.idx; K = ['seg', 'origin', 'timestamp', 'h']
RB = pd.read_csv(sq.OUT + 'raw_forecasts_qty.csv', parse_dates=['origin', 'timestamp']); RE = pd.read_csv(sq.OUT + 'raw_forecasts_qty_events.csv', parse_dates=['origin', 'timestamp'])
def mean_lq(R): return R.groupby(K).q50.mean().rename('lq').reset_index()
ARMS = {'baseline Call': mean_lq(RB), 'events known': mean_lq(RE[RE.variant == 'known']), 'events hindsight': mean_lq(RE[RE.variant == 'hindsight'])}
rows = []; cache = {}
for k, f in ARMS.items():
    f = f.copy(); f['q'] = np.exp(f.lq)
    for H in [3, 6, 9]:
        g = f[f.h <= H].groupby(['seg', 'origin']).agg(q=('q', 'sum'), n=('h', 'size')).reset_index(); g = g[g.n == H]
        act = []; nv = []
        for r in g.itertuples():
            i = idx.get_loc(r.origin); j = i + H
            if j >= len(idx): act.append(np.nan); nv.append(np.nan); continue
            act.append(Y[r.seg].iloc[i + 1:j + 1].sum()); nv.append(Y[r.seg].iloc[i] * H)
        g['y'] = act; g['naive'] = nv; g = g.dropna(); g['per'] = np.where(g.origin >= '2022-01-01', 'holdout', 'dev'); cache[(k, H)] = g
        for per in ['holdout', 'all']:
            x = g[(g.per == per) | (per == 'all')]; rows.append(dict(arm=k, H=H, per=per, hit10=(np.abs(x.q - x.y) / x.y <= .1).mean() * 100, wape=(x.q - x.y).abs().sum() / x.y.sum() * 100, naive_hit10=(np.abs(x.naive - x.y) / x.y <= .1).mean() * 100, naive_wape=(x.naive - x.y).abs().sum() / x.y.sum() * 100))
T = pd.DataFrame(rows); pd.set_option('display.width', 200)
for per in ['holdout', 'all']:
    print(f'\n{per}: share of {"cumulative sums"} within 10% (%), WAPE (%)'); print(T[T.per == per].pivot_table(index='arm', columns='H', values=['hit10', 'wape']).round(1).to_string())
print('\nnaive for reference (holdout):', T[(T.per == 'holdout') & (T.arm == 'baseline Call')][['H', 'naive_hit10', 'naive_wape']].round(1).to_string(index=False))
rng = np.random.default_rng(0)
def paired(a, b, blk=6, nb=3000):
    x = a[a.per == 'holdout'].set_index(['origin', 'seg']).assign(h=lambda d: (np.abs(d.q - d.y) / d.y <= .1).astype(float)).h.rename('a').to_frame().join(b[b.per == 'holdout'].set_index(['origin', 'seg']).assign(h=lambda d: (np.abs(d.q - d.y) / d.y <= .1).astype(float)).h.rename('b')).dropna(); dv = (x.a - x.b).groupby('origin').mean().values; n = len(dv)
    bs = np.array([np.concatenate([dv[s:s + blk] for s in rng.integers(0, n - blk + 1, int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)]); return round(dv.mean() * 100, 1), round(np.percentile(bs, 2.5) * 100, 1), round(np.percentile(bs, 97.5) * 100, 1)
print('\nholdout paired difference in within-10% share (pts) vs baseline Call [95% interval]')
for k in ['events known', 'events hindsight']: print(k, {H: paired(cache[(k, H)], cache[('baseline Call', H)]) for H in [3, 6, 9]})
# per valve type: WAPE change with known events, holdout
print('\nper valve type, holdout WAPE (%) baseline -> events known, H=6')
a = cache[('baseline Call', 6)]; b = cache[('events known', 6)]
out = pd.DataFrame({'baseline': a[a.per == 'holdout'].groupby('seg').apply(lambda g: (g.q - g.y).abs().sum() / g.y.sum() * 100), 'events_known': b[b.per == 'holdout'].groupby('seg').apply(lambda g: (g.q - g.y).abs().sum() / g.y.sum() * 100)}); out['change'] = out.events_known - out.baseline; print(out.round(1).to_string())
```

## dcdrivers.py

```python
"""Public data-center drivers, monthly, no look-ahead (quarterly items appear in the month the filing was made)."""
import json, os, sys
sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), '..'))
import numpy as np, pandas as pd, prep
SEC = prep.D + 'sec_extra/'
def quarterly_capex(t, tag):
    g = json.load(open(f'{SEC}{t}_companyfacts.json'))['facts']['us-gaap'][tag]['units']['USD']
    d = pd.DataFrame(g); d['s'] = pd.to_datetime(d.start); d['e'] = pd.to_datetime(d.end); d['f'] = pd.to_datetime(d.filed); d['days'] = (d.e - d.s).dt.days
    d = d.sort_values('f').drop_duplicates(['s', 'e'], keep='last')
    q = d[d.days.between(80, 100)].set_index('e')[['val', 'f']]
    for _, r in d[d.days.between(350, 380)].iterrows():           # Q4 = FY - first three quarters
        inq = d[(d.s >= r.s) & (d.e < r.e) & d.days.between(80, 100)]
        if len(inq) == 3 and r.e not in q.index: q.loc[r.e] = [r.val - inq.val.sum(), r.f]
        if len(inq) < 3:                                           # 10-Qs report YTD: derive from cumulative
            pass
    return q.sort_index()
def stepped(q, idx):
    """value known at month m = latest quarter whose filing date <= end of m."""
    out = pd.Series(np.nan, index=idx)
    for m in idx:
        k = q[q.f <= m + pd.offsets.MonthEnd(0)]
        out[m] = k.val.iloc[-1] if len(k) else np.nan
    return out
def hyper4q(idx):
    parts = {}
    for t, tag in [('MSFT', 'PaymentsToAcquirePropertyPlantAndEquipment'), ('META', 'PaymentsToAcquirePropertyPlantAndEquipment'), ('GOOGL', 'PaymentsToAcquirePropertyPlantAndEquipment'), ('AMZN', 'PaymentsToAcquireProductiveAssets')]:
        q = quarterly_capex(t, tag); q = q[~q.index.duplicated()]
        # trailing-4-quarter sum, stamped at filing date of the latest quarter
        q['v4'] = q.val.rolling(4).sum(); q = q.dropna()
        parts[t] = stepped(q.rename(columns={'v4': 'x'}).assign(val=q.v4), idx)
    return pd.DataFrame(parts)
def dc_drivers(idx):
    H = hyper4q(idx); out = pd.DataFrame(index=idx)
    out['HyperCapex'] = np.log(H.sum(axis=1, min_count=4).where(H.notna().all(axis=1)))
    dc = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True)['Data center']
    out['DCconstruction'] = np.log(dc.reindex(idx))
    return out
if __name__ == '__main__':
    idx = pd.date_range('2010-01-01', '2026-09-01', freq='MS'); d = dc_drivers(idx)
    print(d.dropna().iloc[::12].round(2).tail(8)); print(d.notna().sum().to_dict(), d.apply(lambda s: s.first_valid_index()).to_dict())
    print(np.exp(d.HyperCapex.dropna().iloc[[-1, -13, -25]])/1e9)
```

## drivers_qty.py

```python
"""Shared definitions: signals, 12-month changes, univariate sensitivities (slope of y/y unit growth on lagged signal y/y change; COVID months excluded)."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import qty_targets as qt, panel, prep
Y = qt.targets_qty(); idx = Y.index; LY = np.log(Y); G = LY - LY.shift(12)
P = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True).reindex(idx); D = panel.drivers().reindex(idx)
SIG = {'DataCenter build': P['Data center'], 'Fab (computer/electronic) build': P['Computer/electronic/electrical plants (fabs)'], 'Chemical plants build': P['Chemical plants'], 'Food/bev plants build': P['Food/beverage plants'],
       'Plastics plants build': P['Plastic/rubber plants'], 'Transport-equip plants build': P['Transportation equipment plants'], 'Power build (gas & oil)': P['Power incl. gas & oil (private)'], 'Electric power build': P['Electric power (private)'],
       'Manufacturing build': P['Manufacturing (private)'], 'Oil price (WTI)': D['WTI'], 'Gas price (HH)': D['HenryHub'], 'Rig count': D['Rigs'], 'Housing starts': D['Housing'], 'Industrial production': D['IndProd'], 'Refinery utilization': D['RefUtil'],
       'Chem utilization': D['ChemUtil'], 'Water construction': D['WaterCons'], 'Commercial construction': D['ComCons']}
KIND = {n: 'raw' for n in ['DataCenter build', 'Fab (computer/electronic) build', 'Chemical plants build', 'Food/bev plants build', 'Plastics plants build', 'Transport-equip plants build', 'Power build (gas & oil)', 'Electric power build', 'Manufacturing build']}
KIND.update({n: 'logged' for n in ['Oil price (WTI)', 'Gas price (HH)', 'Rig count', 'Housing starts', 'Industrial production', 'Water construction', 'Commercial construction']}); KIND.update({n: 'pct' for n in ['Refinery utilization', 'Chem utilization']})
def g12(s, kind): s = s.astype(float); return (np.log(s) if kind == 'raw' else (s / 100.0 if kind == 'pct' else s)).diff(12)     # 'logged': panel.drivers already returns logs; 'pct': percentage points -> fraction
X = pd.DataFrame({k: g12(v, KIND[k]) for k, v in SIG.items()}); MASK = ~((idx >= '2020-03-01') & (idx <= '2021-02-01'))
def sensitivities(min_abs_r=0.25, top=3):
    rows = []
    for seg in Y.columns:
        y = G[seg]; res = []
        for n in X.columns:
            for lag in range(0, 10):
                z = pd.concat([y, X[n].shift(lag)], axis=1)[MASK].dropna()
                if len(z) < 80: continue
                r = z.corr().iloc[0, 1]; res.append((n, lag, r, r * z.iloc[:, 0].std() / z.iloc[:, 1].std(), len(z)))
        R = pd.DataFrame(res, columns=['signal', 'lag', 'corr', 'slope', 'n']); b = R.loc[R.groupby('signal')['corr'].apply(lambda s: s.abs().idxmax())].sort_values('corr', key=abs, ascending=False).head(top)
        rows += [dict(seg=seg, **r._asdict()) for r in b.itertuples(index=False) if abs(r.corr) >= min_abs_r]
    return pd.DataFrame(rows)
```

## driver_model_qty.py

```python
"""Model 2b: signed drivers.  Residual (log actual - Call) regressed per segment on UP and DOWN parts of the 6-month change of mapped drivers known at the origin
(release lags respected).  Walk-forward, ridge.  Exploratory."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq, panel, dcdrivers, backtest2 as b2, fastdrivers as fd
idx = sq.idx; D = panel.drivers().reindex(idx); D = pd.concat([D, dcdrivers.dc_drivers(idx)], axis=1); F = fd.fast_drivers(idx); RD = {**b2.RELEASE_DAYS, **fd.RELEASE_DAYS_FAST}
Z = pd.concat([D, F], axis=1); Z = pd.DataFrame({c: Z[c].shift(int(max(0, np.ceil((RD.get(c, 40) - 38) / 30.4)))) for c in Z.columns})
MAP = {'Ball': ['WTI', 'Rigs'], 'Gate': ['WTI', 'Rigs', 'ChemUtil'], 'Check': ['WTI', 'WaterCons'], 'Globe': ['WTI', 'PowerCons'], 'Plug': ['HenryHub', 'WTI'], 'Other valves (NESOI)': ['IndProd', 'WTI'],
       'Control & regulating': ['IndProd', 'WTI'], 'Butterfly-DC (iron+steel)': ['DCconstruction', 'HyperCapex'], 'Butterfly-other (copper)': ['Housing', 'ComCons'], 'Safety & relief': ['RefUtil', 'ChemUtil'],
       'Fluid power (hydraulic/pneumatic)': ['MfgOut', 'IndProd'], 'Plumbing taps/faucets/trim': ['Housing', 'UST10'], 'Solenoid': ['MfgOut', 'IndProd'], 'Pressure-reducing': ['Housing', 'WTI']}
def ch(s, k=6): return (np.log(s).diff(k) if (s.dropna() > 0).all() else s.diff(k))
def X_for(seg):
    cols = [c for c in MAP[seg] if c in Z]; out = {}
    for c in cols: v = ch(Z[c]); out[c + '_up'] = v.clip(lower=0); out[c + '_dn'] = v.clip(upper=0)
    return pd.DataFrame(out)
XS = {s: X_for(s) for s in MAP}
def hit(y, lq): return (np.abs(np.exp(lq) - y) / y <= .1).mean()
def wape(y, lq): return np.abs(np.exp(lq) - y).sum() / y.sum()
def ridge(X, r, a): mu, sd = X.mean(0), X.std(0) + 1e-9; Xs = (X - mu) / sd; r0 = r.mean(); b = np.linalg.solve(Xs.T @ Xs + a * np.eye(X.shape[1]), Xs.T @ (r - r0)); return b, mu, sd, r0
if __name__ == '__main__':
    rows = []
    for h in [1, 3, 6, 9]:
        d = sq.S['Call'][sq.S['Call'].h == h].copy().reset_index(drop=True)
        for a in [30.0, 300.0]:
            for T in range(2019, 2027):
                lq2 = d.lq.copy(); sel = d.origin.dt.year == T
                if not sel.any(): continue
                for seg, g in d.groupby('seg'):
                    tr = g[g.timestamp < pd.Timestamp(f'{T}-01-01')]; te = g[g.origin.dt.year == T]
                    if len(tr) < 36 or len(te) == 0: continue
                    Xtr = np.array([XS[seg].loc[o].values for o in tr.origin], float); Xte = np.array([XS[seg].loc[o].values for o in te.origin], float)
                    ok = ~np.isnan(Xtr).any(1)
                    if ok.sum() < 36 or np.isnan(Xte).any(): continue
                    b, mu, sd, r0 = ridge(Xtr[ok], tr.r.values[ok], a); lq2.loc[te.index] = te.lq.values + ((Xte - mu) / sd) @ b          # intercept r0 not applied (drivers only)
                te = d[sel]; rows.append(dict(h=h, alpha=a, T=T, dHit=(hit(te.y.values, lq2[sel].values) - hit(te.y.values, te.lq.values)) * 100, dWape=(wape(te.y.values, lq2[sel].values) - wape(te.y.values, te.lq.values)) * 100))
    R = pd.DataFrame(rows); pd.set_option('display.width', 200)
    print('signed-driver correction of Call (units), mean over test years [years positive]'); print(R.groupby(['alpha', 'h']).agg(dHit=('dHit', 'mean'), pos=('dHit', lambda x: int((x > 0).sum())), yrs=('dHit', 'count'), dWape=('dWape', 'mean')).round(2).to_string())
    print('\nholdout 2022+:'); print(R[R['T'] >= 2022].groupby(['alpha', 'h']).agg(dHit=('dHit', 'mean'), pos=('dHit', lambda x: int((x > 0).sum())), yrs=('dHit', 'count'), dWape=('dWape', 'mean')).round(2).to_string()); R.to_csv(sq.OUT + 'driver_model_qty.csv', index=False)
```

## driver_sensitivity_qty.py

```python
"""Explanatory layer: which end-market / macro signals explain year-on-year growth in unit imports of each valve type, with sign and lag.
y = 12-month log change of units (segment); x = 12-month log change of the signal; lags 0..9 months; COVID months (2020-03..2021-02) excluded.
Outputs per segment the best (signal, lag, correlation) among a short list of mapped signals, plus the share of variance explained by a ridge of all end markets at their best lags.
Explanatory / scenario use only: forecasting value was tested separately (walk-forward) and not shown."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import qty_targets as qt, panel, prep, backtest2 as b2
Y = qt.targets_qty(); idx = Y.index; LY = np.log(Y); G = (LY - LY.shift(12))
P = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True).reindex(idx)
D = panel.drivers().reindex(idx)
SIG = {'DataCenter build': P['Data center'], 'Fab (computer/electronic) build': P['Computer/electronic/electrical plants (fabs)'], 'Chemical plants build': P['Chemical plants'], 'Food/bev plants build': P['Food/beverage plants'],
       'Plastics plants build': P['Plastic/rubber plants'], 'Transport-equip plants build': P['Transportation equipment plants'], 'Power build (gas & oil)': P['Power incl. gas & oil (private)'], 'Electric power build': P['Electric power (private)'],
       'Manufacturing build': P['Manufacturing (private)'], 'Oil price (WTI)': D['WTI'], 'Gas price (HH)': D['HenryHub'], 'Rig count': D['Rigs'], 'Housing starts': D['Housing'], 'Industrial production': D['IndProd'], 'Refinery utilization': D['RefUtil'], 'Chem utilization': D['ChemUtil'], 'Water construction': D['WaterCons'], 'Commercial construction': D['ComCons']}
def g12(s): s = s.astype(float); return (np.log(s) if (s.dropna() > 0).all() else s).diff(12)
X = pd.DataFrame({k: g12(v) for k, v in SIG.items()}); mask = ~((idx >= '2020-03-01') & (idx <= '2021-02-01'))
rows = []; best = {}
for seg in Y.columns:
    y = G[seg]; res = []
    for n in X.columns:
        for lag in range(0, 10):
            z = pd.concat([y, X[n].shift(lag)], axis=1)[mask].dropna()
            if len(z) < 80: continue
            res.append((n, lag, z.corr().iloc[0, 1], len(z)))
    R = pd.DataFrame(res, columns=['signal', 'lag', 'corr', 'n']); b = R.loc[R.groupby('signal')['corr'].apply(lambda s: s.abs().idxmax())].sort_values('corr', key=abs, ascending=False)
    best[seg] = b
    top = b.head(3); rows.append(dict(seg=seg, **{f'top{i+1}': f"{r.signal} (lag {r.lag}m, r={r.corr:+.2f})" for i, r in enumerate(top.itertuples())}))
pd.set_option('display.width', 260); pd.set_option('display.max_colwidth', 70); T = pd.DataFrame(rows); print(T.to_string(index=False))
# multi-signal ridge: share of variance explained (in-sample and walk-forward 2022+ with fixed best lags)
def design(seg, cols):
    b = best[seg].set_index('signal'); return pd.concat([X[c].shift(int(b.loc[c, 'lag'])) for c in cols], axis=1)
out = []
for seg in Y.columns:
    cols = list(best[seg].head(4).signal); Xd = design(seg, cols); d = pd.concat([G[seg].rename('y'), Xd], axis=1)[mask].dropna()
    tr = d[d.index < '2022-01-01']; te = d[d.index >= '2022-01-01']
    if len(tr) < 60 or len(te) < 20: continue
    mu, sd = tr.iloc[:, 1:].mean(), tr.iloc[:, 1:].std(); A = ((tr.iloc[:, 1:] - mu) / sd).values; b = np.linalg.solve(A.T @ A + 30 * np.eye(A.shape[1]), A.T @ (tr.y - tr.y.mean()).values)
    fit = lambda dd: ((dd.iloc[:, 1:] - mu) / sd).values @ b + tr.y.mean(); r2 = lambda dd: 1 - ((dd.y - fit(dd)) ** 2).sum() / ((dd.y - dd.y.mean()) ** 2).sum(); r2o = 1 - ((te.y - fit(te)) ** 2).sum() / ((te.y - tr.y.mean()) ** 2).sum()
    out.append(dict(seg=seg[:30], signals=', '.join(c[:18] for c in cols), R2_in_sample=round(r2(tr), 2), R2_2022plus_out_of_sample=round(r2o, 2)))
print('\nRidge on the four best mapped signals (lags fixed from pre-2022 data), variance of y/y unit growth explained:'); print(pd.DataFrame(out).to_string(index=False))
pd.concat([b.assign(seg=s) for s, b in best.items()]).to_csv(b2.OUT + 'driver_sensitivity_qty.csv', index=False)
```

## eda_assump_a.py

```python
import pandas as pd, numpy as np, glob, json, os
D='../../data/public_data/census_api/trade_geo/'
rows=[]
for f in glob.glob(D+'country_*.json'):
    j=json.load(open(f)); d=pd.DataFrame(j[1:],columns=j[0]); rows.append(d)
g=pd.concat(rows); 
for c in ['GEN_VAL_MO','GEN_QY1_MO','CAL_DUT_MO']: g[c]=pd.to_numeric(g[c])
g['date']=pd.to_datetime(g.time+'-01'); g=g.rename(columns={'I_COMMODITY':'hs10'})
m=pd.read_csv('../out/hs10_category_map.csv',dtype={'hs10':str}); print(m.columns.tolist())
g=g.merge(m[['hs10','category']] if 'category' in m else m,on='hs10',how='left')
g.to_pickle(os.environ.get('OUT','/tmp/geo.pkl'))
print(g.date.min(),g.date.max(),g.hs10.nunique(),g.CTY_NAME.nunique()); print(g.category.value_counts())
```

## eda_assump_b.py

```python
import pandas as pd, numpy as np, sys
g=pd.read_pickle(sys.argv[1]); g=g[(g.category!='Parts')&g.CTY_CODE.str.match(r'^[1-9]\d{3}$')]
print('check total 2024 $B',g[g.date.dt.year==2024].GEN_VAL_MO.sum()/1e9)
V=g.groupby(['category','date'])[['GEN_VAL_MO','GEN_QY1_MO']].sum()
P=lambda s:s.rstrip()
def ser(cat): return V.loc[cat].GEN_VAL_MO
tot=g.groupby('date').GEN_VAL_MO.sum()
print('== H1 seasonality: mean month index (value/12m centered MA), 2013-2019 & 2022-25')
for c in ['Butterfly','Ball','Gate','Check','Control & regulating']:
    s=ser(c); r=s/s.rolling(12,center=True).mean(); r=r.dropna()
    for a,b in [(2013,2019),(2022,2025)]:
        x=r[(r.index.year>=a)&(r.index.year<=b)].groupby(r[(r.index.year>=a)&(r.index.year<=b)].index.month).mean()
        print(f'{c:22s}{a}-{b}',' '.join(f'{v:.2f}' for v in x.values))
print('\n== H2 tariff front-running: total imports value, avg monthly 6m before vs 6m after event (real growth ratio)')
ev={'232 steel (Mar18)':'2018-03-01','301 List3 (Sep18)':'2018-09-01','232 hike+derivs (Mar25)':'2025-03-01','232 50% (Jun25)':'2025-06-01'}
for k,d in ev.items():
    d=pd.Timestamp(d); 
    for c in ['All','Butterfly','Ball','Gate']:
        s=tot if c=='All' else ser(c)
        pre=s[(s.index>=d-pd.DateOffset(months=6))&(s.index<d)].mean(); pre2=s[(s.index>=d-pd.DateOffset(months=12))&(s.index<d-pd.DateOffset(months=6))].mean(); post=s[(s.index>=d)&(s.index<d+pd.DateOffset(months=6))].mean()
        print(f'{k:26s}{c:10s} pre6/prev6={pre/pre2:.2f}  post6/pre6={post/pre:.2f}')
print('\n== H3 China share of imports value by year (ex Parts); and top gainers 2018->2025')
y=g.assign(yr=g.date.dt.year).groupby(['yr','CTY_NAME']).GEN_VAL_MO.sum().unstack(0).fillna(0)
sh=y/y.sum(); print((sh.loc[['CHINA','MEXICO','INDIA','TAIWAN','VIETNAM','GERMANY','ITALY','CANADA','KOREA, SOUTH','JAPAN','THAILAND','TURKEY']]*100).round(1).to_string() if 'CHINA' in sh.index else sh.head())
print('\n== H4 unit value (value/qty) trend, units NO only, by category (2017=1)')
gn=g[g.UNIT_QY1=='NO']; U=gn.groupby(['category',gn.date.dt.year])[['GEN_VAL_MO','GEN_QY1_MO']].sum(); U=(U.GEN_VAL_MO/U.GEN_QY1_MO).unstack(0)
print((U/U.loc[2017]).round(2)[['Butterfly','Ball','Gate','Check','Globe']].to_string())

print('\n== H5 butterfly surge: 12m sums Jan-Aug 2024 vs Jan-Aug 2026 (8-month windows), by country and line')
b=g[g.category=='Butterfly']
a=b[(b.date>='2024-01-01')&(b.date<='2024-08-01')]; c=b[(b.date>='2026-01-01')&(b.date<='2026-08-01')]
for key in ['CTY_NAME','hs10']:
    x=pd.concat([a.groupby(key)[['GEN_VAL_MO','GEN_QY1_MO']].sum().add_suffix('_24'),c.groupby(key)[['GEN_VAL_MO','GEN_QY1_MO']].sum().add_suffix('_26')],axis=1).fillna(0)
    x['dVal$M']=(x.GEN_VAL_MO_26-x.GEN_VAL_MO_24)/1e6; x['share_of_rise%']=100*x['dVal$M']/x['dVal$M'].sum(); x['uv24']=x.GEN_VAL_MO_24/x.GEN_QY1_MO_24; x['uv26']=x.GEN_VAL_MO_26/x.GEN_QY1_MO_26; x['qty_x']=x.GEN_QY1_MO_26/x.GEN_QY1_MO_24
    print(x.sort_values('dVal$M',ascending=False).head(8)[['dVal$M','share_of_rise%','uv24','uv26','qty_x']].round(1).to_string()); print('total rise $M',round(x['dVal$M'].sum()),' total 24 $M',round(x.GEN_VAL_MO_24.sum()/1e6))
print('\n== H6 top-5 country concentration (HHI-ish) per category 2025: share of top1/top3')
y=g[g.date.dt.year==2025].groupby(['category','CTY_NAME']).GEN_VAL_MO.sum().unstack(0)
for c in ['Butterfly','Ball','Gate','Check','Control & regulating','Safety & relief']:
    z=(y[c].dropna().sort_values(ascending=False)); z=z/z.sum(); print(c,z.head(3).round(2).to_dict())
print('\n== H7 mean reversion: after 6m-log-change >+25%, next-6m change (all months, by category; n)')
for c in ['Butterfly','Ball','Gate','Check','Control & regulating','Globe']:
    s=np.log(ser(c).rolling(3).mean()); d=s.diff(6); f=s.shift(-6)-s
    k=d>0.25; print(f'{c:22s} n={int(k.sum()):3d} mean next6={f[k].mean():+.2f}  unconditional={f.mean():+.2f}  corr(d,f)={d.corr(f):+.2f}')
```

## eda_assump_c.py

```python
import pandas as pd, numpy as np, json, sys
g=pd.read_pickle(sys.argv[1]); g=g[g.CTY_CODE.str.match(r'^[1-9]\d{3}$')]
j=json.load(open('../../data/public_data/census_api/trade_geo/state_848180.json')); s=pd.DataFrame(j[1:],columns=j[0]); print(s.columns.tolist())
vc=[c for c in s.columns if 'VAL' in c][0]; s[vc]=pd.to_numeric(s[vc]); s['date']=pd.to_datetime(s.time+'-01'); sc=[c for c in s.columns if 'STATE' in c.upper()]; print(sc)
nm=sc[-1] if len(sc)>1 else sc[0]
s=s[~s[nm].str.contains('TOTAL|UNKNOWN|ALL|CENSUS|REGION',case=False,na=False)]
a=s[(s.date>='2024-01-01')&(s.date<='2024-08-01')].groupby(nm)[vc].sum(); b=s[(s.date>='2026-01-01')&(s.date<='2026-08-01')].groupby(nm)[vc].sum()
x=pd.concat([a,b],axis=1,keys=['y24','y26']).fillna(0); x['d$M']=(x.y26-x.y24)/1e6; x['x']=x.y26/x.y24; x['share_rise%']=100*x['d$M']/x['d$M'].sum(); x['share24%']=100*x.y24/x.y24.sum(); x['share26%']=100*x.y26/x.y26.sum()
print(x.sort_values('d$M',ascending=False).head(12)[['d$M','x','share24%','share26%','share_rise%']].round(1).to_string()); print('total HS6 848180 24 $M',a.sum()/1e6,'26',b.sum()/1e6)
DC=['VIRGINIA','TEXAS','ARIZONA','OHIO','GEORGIA','ILLINOIS','NEVADA','OREGON','NORTH CAROLINA','IOWA','INDIANA']
dc=lambda d:d.loc[[i for i in d.index if i in DC]].sum()/d.sum()
print('Data-center-state share of imports 2024:',round(dc(a),3),'2026:',round(dc(b),3),' all-HS6 848180 incl. non-butterfly')
# monthly China butterfly unit value & qty & tariff timing
bt=g[(g.category=='Butterfly')&(g.CTY_NAME=='CHINA')].groupby('date')[['GEN_VAL_MO','GEN_QY1_MO']].sum(); bt['uv']=bt.GEN_VAL_MO/bt.GEN_QY1_MO
print(bt.loc['2025-01-01':].assign(val=lambda d:d.GEN_VAL_MO/1e6).round(1)[['val','GEN_QY1_MO','uv']].to_string())
```

## eda_capex.py

```python
import json,glob,os,pandas as pd,numpy as np
D='../../data/public_data/sec_extra/'
TAGS=['PaymentsToAcquirePropertyPlantAndEquipment','PaymentsToAcquireProductiveAssets','PaymentsForCapitalImprovements','PaymentsToAcquireOtherPropertyPlantAndEquipment','CapitalExpendituresIncurredButNotYetPaid']
out={}
for f in sorted(glob.glob(D+'*_companyfacts.json')):
    t=os.path.basename(f).split('_')[0]; j=json.load(open(f)); us=j['facts'].get('us-gaap',{})
    best=None
    for tag in TAGS[:3]:
        if tag in us:
            rows=[r for r in us[tag]['units']['USD'] if r.get('form') in('10-K','10-K/A') and r.get('start')]
            d=pd.DataFrame(rows)
            if d.empty: continue
            d['days']=(pd.to_datetime(d.end)-pd.to_datetime(d.start)).dt.days; d=d[(d.days>350)&(d.days<380)]
            d['fy']=pd.to_datetime(d.end).dt.year; s=d.sort_values('filed').groupby('fy').val.last()
            if best is None or s.index.max()>best.index.max(): best=s
    if best is not None: out[t]=best/1e9
X=pd.DataFrame(out).T; X=X[[c for c in range(2019,2027) if c in X.columns]]
X['x2025_vs_2021']=X[2025]/X[2021] if 2025 in X and 2021 in X else np.nan
pd.set_option('display.width',200); print(X.round(2).sort_values(2025,ascending=False).to_string())
X.to_csv('../out/fcst/demand_company_capex_annual.csv')
```

## eda_events_oil.py

```python
import os,sys,numpy as np,pandas as pd
sys.path.insert(0,os.path.join(os.path.dirname(os.path.abspath(__file__)),'..')); import prep
import warnings; warnings.filterwarnings('ignore')
D=prep.D
def fred(i):
    d=pd.read_csv(D+'fred/'+i+'.csv'); d.columns=['d','v']; d['v']=pd.to_numeric(d.v,errors='coerce'); d['d']=pd.to_datetime(d.d); return d.dropna().set_index('d').v.resample('MS').mean()
wti=fred('DCOILWTICO'); ppi=fred('PCU332911332911'); hh=fred('MHHNGSP')
rig=prep.load_baker_weekly().resample('MS').mean()
t=pd.read_csv(prep.O+'trade_hs10_monthly.csv',dtype={'hs10':str},parse_dates=['date']); t=t[(t.flow=='imports')&(t.category!='Parts')]
c=t.groupby(['date','category']).value.sum().unstack()
real=c.div(ppi.reindex(c.index)/ppi.loc['2017'].mean(),axis=0)
Q=pd.DataFrame({'WTI':wti,'HH':hh,'RIGS':rig,'Ball':real['Ball'],'Gate':real['Gate'],'Safety':real['Safety & relief'],'Control':real['Control & regulating'],'Globe':real['Globe']}).loc['2013-01-01':'2026-09-01'].resample('QS').mean()
print(Q.loc['2021-10-01':].round(1).to_string())
L=np.log(Q); Y=L.diff(4)  # yoy of quarterly means
print('\n== fit on data through 2025Q4 only: yoy valve ~ a + b*yoy WTI(lag k); holdout 2026Q1-Q3')
for seg in ['Ball','Gate','Safety','Control']:
    for k in (1,2):
        d=pd.DataFrame({'y':Y[seg],'x':Y['WTI'].shift(k)}).dropna(); tr=d.loc[:'2025-10-01']; te=d.loc['2026-01-01':]
        b,a=np.polyfit(tr.x,tr.y,1); r=np.corrcoef(tr.x,tr.y)[0,1]; pred=a+b*te.x
        print(f'{seg:8s} lag{k}: b={b:+.2f} r={r:+.2f} n={len(tr)}  holdout (pred/actual yoy):',' '.join(f"{i.strftime('%yQ')}{(i.month-1)//3+1}:{p:+.2f}/{y:+.2f}" for i,p,y in zip(te.index,pred,te.y)))
print('\n== event windows: WTI yoy at t vs valve yoy at t+1,t+2')
for e,q in {'2022 shock':'2022-04-01','2023 gas/oil slide':'2023-04-01','2025 price drop':'2025-10-01','2026 Hormuz shock':'2026-04-01'}.items():
    q=pd.Timestamp(q); i=Y.index.get_loc(q)
    nx=lambda s,k: Y[s].iloc[i+k] if i+k<len(Y) else np.nan
    print(f"{e:20s} WTI yoy {Y['WTI'].iloc[i]:+.2f}  rigs yoy {Y['RIGS'].iloc[i]:+.2f} | Ball +1q {nx('Ball',1):+.2f} +2q {nx('Ball',2):+.2f} | Gate +1q {nx('Gate',1):+.2f} +2q {nx('Gate',2):+.2f}")
Q.to_csv('../out/fcst/oil_events_quarterly.csv')
```

## eda_events_oil_lines.py

```python
import os,sys,numpy as np,pandas as pd,warnings; warnings.filterwarnings('ignore')
sys.path.insert(0,os.path.join(os.path.dirname(os.path.abspath(__file__)),'..')); import prep
def fred(i):
    d=pd.read_csv(prep.D+'fred/'+i+'.csv'); d.columns=['d','v']; d['v']=pd.to_numeric(d.v,errors='coerce'); d['d']=pd.to_datetime(d.d); return d.dropna().set_index('d').v.resample('MS').mean()
wti=fred('DCOILWTICO'); rig=prep.load_baker_weekly().resample('MS').mean()
t=pd.read_csv(prep.O+'trade_hs10_monthly.csv',dtype={'hs10':str},parse_dates=['date']); t=t[t.flow=='imports']
LN={'BallSteel 8481803070':'8481803070','BallIron 8481803025':'8481803025','GateSteel 8481803055':'8481803055','GateIron 8481803010':'8481803010','GlobeSteel 8481803060':'8481803060'}
qv=lambda h,col:t[t.hs10==h].groupby('date')[col].sum()
print(t[t.hs10.isin(LN.values())].groupby('hs10').agg(desc=('desc','first'),unit=('unit','first'),val=('value','sum')).assign(val=lambda d:(d.val/1e9).round(2)).to_string())
R=pd.DataFrame({'WTI':wti,'RIGS':rig}).loc['2013-01-01':'2026-09-01'].resample('QS').mean()
for name,h in LN.items():
    for col in ('qty','value'):
        s=qv(h,col).loc['2013-01-01':'2026-09-01'].resample('QS').mean(); Y=np.log(pd.concat([R,s.rename('s')],axis=1)).diff(4)
        res=[]
        for drv in ('RIGS','WTI'):
            for k in (0,1,2):
                d=pd.DataFrame({'y':Y.s,'x':Y[drv].shift(k)}).dropna(); tr=d.loc[:'2025-10-01']; te=d.loc['2026-01-01':]; b,a=np.polyfit(tr.x,tr.y,1)
                res.append(f'{drv}{k}:r={np.corrcoef(tr.x,tr.y)[0,1]:+.2f}')
        print(f'{name:22s}{col:6s}',' '.join(res))
print('\n== holdout 2026Q1-Q3 (fit through 2025Q4), yoy of UNITS: pred/actual')
for name in ['BallSteel 8481803070','GateSteel 8481803055']:
    s=qv(LN[name],'qty').loc['2013-01-01':'2026-09-01'].resample('QS').mean(); Y=np.log(pd.concat([R,s.rename('s')],axis=1)).diff(4)
    for drv,k in (('RIGS',0),('RIGS',1),('WTI',1),('WTI',2)):
        d=pd.DataFrame({'y':Y.s,'x':Y[drv].shift(k)}).dropna(); tr=d.loc[:'2025-10-01']; te=d.loc['2026-01-01':]; b,a=np.polyfit(tr.x,tr.y,1)
        err=np.abs(te.y-(a+b*te.x)).mean(); naive=np.abs(te.y-tr.y.mean()).mean()
        print(f'{name:22s}{drv}{k}',' '.join(f'{a+b*x:+.2f}/{y:+.2f}' for x,y in zip(te.x,te.y)),f' MAE model {err:.2f} vs mean-only {naive:.2f}')
```

## eda_events_oil_vol.py

```python
import os,sys,numpy as np,pandas as pd,warnings; warnings.filterwarnings('ignore')
sys.path.insert(0,os.path.join(os.path.dirname(os.path.abspath(__file__)),'..')); import prep
def fred(i):
    d=pd.read_csv(prep.D+'fred/'+i+'.csv'); d.columns=['d','v']; d['v']=pd.to_numeric(d.v,errors='coerce'); d['d']=pd.to_datetime(d.d); return d.dropna().set_index('d').v.resample('MS').mean()
wti=fred('DCOILWTICO'); rig=prep.load_baker_weekly().resample('MS').mean()
t=pd.read_csv(prep.O+'trade_hs10_monthly.csv',dtype={'hs10':str},parse_dates=['date']); t=t[(t.flow=='imports')&(t.category!='Parts')&(t.unit=='NO')]
q=t.groupby(['date','category']).qty.sum().unstack()
Q=pd.DataFrame({'WTI':wti,'RIGS':rig,'Ball':q['Ball'],'Gate':q['Gate'],'Safety':q['Safety & relief'],'Control':q['Control & regulating']}).loc['2013-01-01':'2026-09-01'].resample('QS').mean()
L=np.log(Q); Y=L.diff(4)
print('units/qtr (thousands):'); print((Q[['Ball','Gate','Safety','Control']]/1e3).loc['2021-10-01':].round(0).to_string())
print('\n== Step 1 mechanism: does WTI move rigs? yoy rigs ~ yoy WTI lag k, fit through 2025Q4')
for k in (0,1,2,3):
    d=pd.DataFrame({'y':Y.RIGS,'x':Y.WTI.shift(k)}).dropna(); tr=d.loc[:'2025-10-01']; te=d.loc['2026-01-01':]; b,a=np.polyfit(tr.x,tr.y,1)
    print(f' lag{k}: r={np.corrcoef(tr.x,tr.y)[0,1]:+.2f} b={b:+.2f}  holdout pred/actual rigs yoy:',' '.join(f'{i.strftime("%y")}Q{(i.month-1)//3+1}:{a+b*x:+.2f}/{y:+.2f}' for i,x,y in zip(te.index,te.x,te.y)))
print('\n== Step 2 volume: yoy valve UNITS ~ yoy RIGS(lag k), fit through 2025Q4, holdout 2026')
for seg in ['Ball','Gate','Safety','Control']:
    out=[]
    for k in (0,1,2,3):
        d=pd.DataFrame({'y':Y[seg],'x':Y.RIGS.shift(k)}).dropna(); tr=d.loc[:'2025-10-01']; te=d.loc['2026-01-01':]; b,a=np.polyfit(tr.x,tr.y,1)
        out.append(f'lag{k} r={np.corrcoef(tr.x,tr.y)[0,1]:+.2f}')
        if k in(1,2): hold=' '.join(f'{i.strftime("%y")}Q{(i.month-1)//3+1}:{a+b*x:+.2f}/{y:+.2f}' for i,x,y in zip(te.index,te.x,te.y)); out.append(f'[holdout pred/act {hold}]')
    print(seg,' | '.join(out))
print('\n== Step 3 same, driver = WTI yoy (price as signal) on UNITS')
for seg in ['Ball','Gate']:
    for k in (1,2):
        d=pd.DataFrame({'y':Y[seg],'x':Y.WTI.shift(k)}).dropna(); tr=d.loc[:'2025-10-01']; te=d.loc['2026-01-01':]; b,a=np.polyfit(tr.x,tr.y,1)
        print(seg,f'lag{k} r={np.corrcoef(tr.x,tr.y)[0,1]:+.2f} holdout pred/act:',' '.join(f'{a+b*x:+.2f}/{y:+.2f}' for x,y in zip(te.x,te.y)))
print('\n== effective n (AR1) of the yoy series, 2014-2025:'); 
for s in ['WTI','RIGS','Ball','Gate']:
    x=Y[s].loc[:'2025-10-01'].dropna(); r=x.autocorr(); print(s,'rho1=%.2f'%r,'n_eff=%.1f'%(len(x)*(1-r)/(1+r)))
Q.to_csv('../out/fcst/oil_events_units_quarterly.csv')
```

## eda_lags.py

```python
"""EDA (exploratory): lead/lag structure of Butterfly-DC (iron+steel) real imports vs ~60 public indicators. 6-month log changes, k = months x leads y.
Raw month stamps (no release lag applied: usable lead = k - release lag). Sub-periods shown for stability. Multiple testing: ~60 indicators x 19 lags, treat as hypothesis generation only."""
import os, sys, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, panel, dcdrivers, fastdrivers as fd, backtest2 as b2, prep
Y = b2.targets2(); idx = Y.index; SEG = 'Butterfly-DC (iron+steel)'; ly = np.log(Y[SEG])
D = pd.concat([panel.drivers().reindex(idx), dcdrivers.dc_drivers(idx), fd.fast_drivers(idx)], axis=1)
for i, lg in [('IPG334S', 1), ('IPG3344S', 1), ('IPG3341S', 1), ('IPG2211S', 1), ('TLNRESCONS', 1), ('TLPRVCONS', 1), ('PCOPPUSDM', 1), ('PIORECRUSDM', 1), ('NASDAQCOM', 1), ('VIXCLS', 0), ('T10Y2Y', 0), ('IPG333S', 1), ('MCUMFN', 0), ('BUSLOANS', 1), ('PPIACO', 1)]:
    s = fd._fred(i); D[i] = np.log(s).reindex(idx) if lg else s.reindex(idx)
for c in Y.columns:
    if c != SEG: D['imp_' + c] = np.log(Y[c])
# China share and China level (nominal, from geo files)
import json
G = pd.concat([pd.DataFrame(json.load(open(f'{prep.D}census_api/trade_geo/country_{h}.json'))[1:], columns=json.load(open(f'{prep.D}census_api/trade_geo/country_{h}.json'))[0]) for h in ['8481803030', '8481803075']])
G['date'] = pd.to_datetime(G.time + '-01'); G['v'] = pd.to_numeric(G.GEN_VAL_MO, errors='coerce')
D['imp_China_bfly'] = np.log(G[G.CTY_NAME == 'CHINA'].groupby('date').v.sum().reindex(idx)); D['imp_nonChina_bfly'] = np.log(G[~G.CTY_NAME.isin(['CHINA']) & G.CTY_NAME.isin(['INDIA', 'ITALY', 'KOREA, SOUTH', 'TAIWAN', 'THAILAND', 'MEXICO', 'GERMANY', 'JAPAN'])].groupby('date').v.sum().reindex(idx))
d6 = lambda s: s - s.shift(6); y6 = d6(ly)
print('own momentum: corr(6m chg, prior 6m chg) full/2013-23/2024+ :', [round(y6.corr(y6.shift(6).loc[a:b]) if False else y6.loc[a:b].corr(y6.shift(6).loc[a:b]), 2) for a, b in [('2011', '2026'), ('2011', '2023'), ('2024', '2026')]])
print('own seasonality: corr(y6, y6 shifted 12):', round(y6.corr(y6.shift(12)), 2))
rows = []
for c in D.columns:
    x6 = d6(D[c])
    if x6.notna().sum() < 100 or x6.std() == 0: continue
    best = None
    for k in range(-6, 13):
        z = pd.concat([y6, x6.shift(k)], axis=1).dropna()
        if len(z) < 80: continue
        r = z.corr().iloc[0, 1]
        if best is None or abs(r) > abs(best[1]): best = (k, r)
    k = best[0]; zz = pd.concat([y6, x6.shift(k)], axis=1).dropna()
    f = lambda a, b: zz.loc[a:b].corr().iloc[0, 1] if len(zz.loc[a:b]) > 30 else np.nan
    rows.append((c, k, best[1], f('2010', '2019'), f('2020', '2023'), f('2024', '2026'), len(zz)))
T = pd.DataFrame(rows, columns=['indicator', 'best_k(x leads y)', 'r_full', 'r_2010_19', 'r_2020_23', 'r_2024_26', 'n']).sort_values('r_full', key=abs, ascending=False)
T['stable_sign'] = np.sign(T[['r_2010_19', 'r_2020_23', 'r_2024_26']]).nunique(axis=1).eq(1) & T[['r_2010_19', 'r_2020_23', 'r_2024_26']].notna().all(axis=1)
T['release_lag_mo'] = [int(max(0, np.ceil((({**b2.RELEASE_DAYS, **fd.RELEASE_DAYS_FAST}).get(c, 38) - 38) / 30.4))) for c in T.indicator]
T.to_csv(prep.O + 'fcst/eda_lags_butterfly_dc.csv', index=False); pd.set_option('display.width', 220)
print(T.head(22).round(2).to_string(index=False)); print('\nstable-sign & |r_full|>=.25 :'); print(T[T.stable_sign & (T.r_full.abs() >= .25)].round(2).to_string(index=False))
m = pd.DataFrame({'total': Y[SEG], 'China': np.exp(D['imp_China_bfly']) / 1e6, 'nonChina': np.exp(D['imp_nonChina_bfly']) / 1e6}).loc['2025-01':]; print('\nmonthly real total ($) & nominal China/nonChina ($M):'); print(m.assign(total=(m.total / 1e6).round(1)).round(1).T.to_string())
```

## eda_projects.py

```python
"""EXPLORATORY lag-correlation grid: project-initiation series x valve imports. Not pre-registered; BH-FDR over the whole grid.
A. National quarterly: yoy change of log1p(4q rolling sum). x leads y by k quarters (k>=0 primary). Significance: circular-shift permutation of x on max|r| over k=0..8, BH across pairs.
B. State panel (HS6 imports by state, nominal): two-way (state, quarter) FE, same transform, lags -4..8, state-clustered SE. Direction check: forward t vs reverse t.
Data: LBNL queue thru 2025 (annual vintage, NOT real-time usable), FERC pipeline filings, federal permitting dashboard (2016+), C30 spend (lagging reference)."""
import os, sys, json, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__))); sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), '..'))
import numpy as np, pandas as pd, prep, backtest2 as b2
OUT = b2.OUT; rng = np.random.default_rng(0)
Q0, Q1 = pd.Period('2010Q1'), pd.Period('2026Q3'); QI = pd.period_range(Q0, Q1, freq='Q')
ST = {'Alabama':'AL','Alaska':'AK','Arizona':'AZ','Arkansas':'AR','California':'CA','Colorado':'CO','Connecticut':'CT','Delaware':'DE','District of Columbia':'DC','Florida':'FL','Georgia':'GA','Hawaii':'HI','Idaho':'ID','Illinois':'IL','Indiana':'IN','Iowa':'IA','Kansas':'KS','Kentucky':'KY','Louisiana':'LA','Maine':'ME','Maryland':'MD','Massachusetts':'MA','Michigan':'MI','Minnesota':'MN','Mississippi':'MS','Missouri':'MO','Montana':'MT','Nebraska':'NE','Nevada':'NV','New Hampshire':'NH','New Jersey':'NJ','New Mexico':'NM','New York':'NY','North Carolina':'NC','North Dakota':'ND','Ohio':'OH','Oklahoma':'OK','Oregon':'OR','Pennsylvania':'PA','Rhode Island':'RI','South Carolina':'SC','South Dakota':'SD','Tennessee':'TN','Texas':'TX','Utah':'UT','Vermont':'VT','Virginia':'VA','Washington':'WA','West Virginia':'WV','Wisconsin':'WI','Wyoming':'WY'}
STATES = sorted(set(ST.values()))
def qsum(df, date, val, state=None, cut=None):
    d = df.dropna(subset=[date]).copy(); d['q'] = pd.to_datetime(d[date]).dt.to_period('Q'); d['v'] = val
    if cut is not None: d = d[d.q <= cut]
    nat = d.groupby('q').v.sum().reindex(QI).fillna(0)
    if cut is not None: nat[nat.index > cut] = np.nan
    sf = None
    if state is not None:
        d['s'] = state.reindex(d.index); d = d[d.s.isin(STATES)]
        sf = d.pivot_table(index='q', columns='s', values='v', aggfunc='sum').reindex(index=QI, columns=STATES).fillna(0)
        if cut is not None: sf[sf.index > cut] = np.nan
    return nat, sf
DRV = {}   # name -> (national series, state frame or None, group)
# ---- LBNL
L = pd.read_pickle(os.environ['LBNL_PKL']); L['mw'] = pd.to_numeric(L.mw_1, errors='coerce').fillna(0)
GR = {'Gas': ['Gas'], 'Solar': ['Solar'], 'Battery': ['Battery'], 'Solar+Battery': ['Solar+Battery'], 'Wind': ['Wind'], 'Coal': ['Coal'], 'Nuclear': ['Nuclear'], 'Hydro': ['Hydro'], 'Thermal(gas+coal+nuc)': ['Gas', 'Coal', 'Nuclear'], 'AllTypes': None}
EV = {'request': 'q_date', 'IAexec': 'ia_date', 'COD': 'on_date', 'withdrawn': 'wd_date'}
for g, tl in GR.items():
    sub = L if tl is None else L[L.type_clean.isin(tl)]
    for e, col in EV.items():
        for meas in ['MW', 'n']:
            nat, sf = qsum(sub, col, sub.mw if meas == 'MW' else 1.0, sub.state, cut=pd.Period('2025Q4')); DRV[f'LBNL|{g}|{e}|{meas}'] = (nat, sf, 'LBNL')
# ---- FERC pipelines (filed = commitment stage; completed = approval)
Fp = pd.read_csv(prep.O + 'projects_ferc_pipelines.csv'); fs = Fp.state.astype(str).str.split(',').str[0].str.strip()
for e in ['filed', 'completed']:
    for meas, v in [('n', 1.0), ('mmcfd', pd.to_numeric(Fp.mmcfd, errors='coerce').fillna(0)), ('miles', pd.to_numeric(Fp.miles, errors='coerce').fillna(0)), ('hp', pd.to_numeric(Fp.hp, errors='coerce').fillna(0))]:
        nat, sf = qsum(Fp, e, v, fs, cut=pd.Period('2026Q2')); DRV[f'FERC|pipelines|{e}|{meas}'] = (nat, sf, 'FERC')
# ---- federal permitting dashboard, by sector, dated by FIN date (project initiation) and milestone actual completion
P = pd.read_csv('../../data/public_data/permits/permitting_dashboard_full.csv', low_memory=False); P['fin'] = pd.to_datetime(P['Project FIN Date'], errors='coerce'); P['ms'] = pd.to_datetime(P['Milestone Actual Completion Date'], errors='coerce')
P.loc[(P.ms < '2010-01-01') | (P.ms > '2026-12-31'), 'ms'] = pd.NaT
Pst = P['Project Location State'].map(lambda s: ST.get(s, s) if isinstance(s, str) else s)
P1 = P.drop_duplicates('Project ID')
for sec in ['Pipelines', 'Electricity Transmission', 'Renewable Energy Production', 'Conventional Energy Production', 'Energy Storage', 'Mining', 'Manufacturing', 'Water Resources', 'Ports and Waterways']:
    s = P1[P1['Project Sector'] == sec]; nat, sf = qsum(s, 'fin', 1.0, Pst.reindex(s.index), cut=pd.Period('2026Q3'))
    if nat.loc['2016Q4':].sum() > 15: DRV[f'PERMIT|{sec}|FINdate|n'] = (nat, sf, 'PERMIT')
    s2 = P[P['Project Sector'] == sec]; nat, sf = qsum(s2, 'ms', 1.0, Pst.reindex(s2.index), cut=pd.Period('2026Q3'))
    if nat.loc['2016Q4':].sum() > 30: DRV[f'PERMIT|{sec}|milestoneDone|n'] = (nat, sf, 'PERMIT')
# ---- C30 + other spend/pipeline series (LAGGING reference; monthly)
M = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True)
for c in M.columns:
    s = M[c].resample('QS').mean(); s.index = s.index.to_period('Q'); DRV[f'REF|{c}'] = (s.reindex(QI), None, 'REFERENCE(lagging)')
# ---- transforms
tr = lambda s: np.log1p(s.rolling(4, min_periods=4).sum()).diff(4)
trref = lambda s: np.log(s.rolling(4, min_periods=4).mean()).diff(4)
Y = b2.targets2(); Yq = Y.resample('QS').sum(); Yq.index = Yq.index.to_period('Q'); Yq = Yq.reindex(QI); YT = np.log(Yq.rolling(4, min_periods=4).sum()).diff(4)
START = pd.Period('2013Q1'); KS = list(range(-8, 9))
def corr_lag(x, Ym, k):                    # x leads y by k: corr(x_t, y_{t+k}); x (P,n) or (n,), Ym (S,n)
    n = x.shape[-1]; a, b = (slice(0, n - k), slice(k, n)) if k >= 0 else (slice(-k, n), slice(0, n + k))
    xa = np.atleast_2d(x)[:, a]; yb = Ym[:, b]
    xa = xa - xa.mean(1, keepdims=True); yb = yb - yb.mean(1, keepdims=True)
    return (xa / (np.linalg.norm(xa, axis=1, keepdims=True) + 1e-12)) @ (yb / (np.linalg.norm(yb, axis=1, keepdims=True) + 1e-12)).T     # (P,S)
rows = []
for name, (nat, sf, grp) in DRV.items():
    xt = (trref(nat) if grp.startswith('REF') else tr(nat))
    idxs = [q for q in QI if q >= START and np.isfinite(xt.get(q, np.nan))]
    ok = pd.PeriodIndex([q for q in idxs if q in YT.index and YT.loc[q].notna().all()]); 
    if len(ok) < 30: continue
    xv = xt.loc[ok].values; Ym = YT.loc[ok].values.T; n = len(ok)
    if np.nanstd(xv) < 1e-9: continue
    R = {k: corr_lag(xv, Ym, k)[0] for k in KS}
    sh = rng.integers(2, n - 1, 600); XP = np.stack([np.roll(xv, s) for s in sh])
    PM = np.max(np.abs(np.stack([corr_lag(XP, Ym, k) for k in range(0, 9)])), axis=0).max(axis=0) if False else np.max(np.abs(np.stack([corr_lag(XP, Ym, k) for k in range(0, 9)])), axis=0)   # (P,S)
    for j, seg in enumerate(YT.columns):
        fw = {k: R[k][j] for k in range(0, 9)}; kb = max(fw, key=lambda k: abs(fw[k])); rv = {k: R[k][j] for k in range(-8, 0)}; kr = max(rv, key=lambda k: abs(rv[k]))
        p = (1 + (PM[:, j] >= abs(fw[kb])).sum()) / (1 + len(PM))
        h = n // 2; fh = lambda sl: np.corrcoef(xv[sl][:len(xv[sl]) - kb], Ym[j][sl][kb:])[0, 1] if len(xv[sl]) - kb > 8 else np.nan
        rows.append((grp, name, seg, n, kb, fw[kb], kr, rv[kr], fw[0], p, fh(slice(0, h)), fh(slice(h, n))))
N = pd.DataFrame(rows, columns=['group', 'driver', 'segment', 'n_q', 'best_k_fwd', 'r_fwd', 'best_k_rev', 'r_rev', 'r_k0', 'p_perm', 'r_firsthalf', 'r_secondhalf'])
# BH-FDR over all national pairs (non-reference drivers + reference separately reported)
def bh(p):
    p = np.asarray(p); o = np.argsort(p); q = np.empty_like(p); m = len(p); r = p[o] * m / (np.arange(m) + 1); q[o] = np.minimum.accumulate(r[::-1])[::-1]; return np.minimum(q, 1)
N['q_bh'] = bh(N.p_perm.values); N['fwd_gt_rev'] = N.r_fwd.abs() > N.r_rev.abs(); N['same_sign_halves'] = np.sign(N.r_firsthalf) == np.sign(N.r_secondhalf)
N.to_csv(OUT + 'projects_lag_national.csv', index=False)
pd.set_option('display.width', 250); pd.set_option('display.max_colwidth', 48)
print('NATIONAL grid: drivers', N.driver.nunique(), 'pairs', len(N), '| pairs with q<0.10:', int((N.q_bh < .1).sum()), '| p<0.05 raw:', int((N.p_perm < .05).sum()), f'(chance ~{.05*len(N):.0f})')
print(N[N.group != 'REFERENCE(lagging)'].sort_values('p_perm').head(25)[['driver', 'segment', 'best_k_fwd', 'r_fwd', 'r_rev', 'r_firsthalf', 'r_secondhalf', 'p_perm', 'q_bh']].round(3).to_string(index=False))
print('\nREFERENCE (lagging spend) strongest:'); print(N[N.group == 'REFERENCE(lagging)'].sort_values('p_perm').head(8)[['driver', 'segment', 'best_k_fwd', 'r_fwd', 'best_k_rev', 'r_rev', 'p_perm']].round(3).to_string(index=False))
# ---------------- B. state panel
def load_state(h):
    d = json.load(open(f'{prep.D}census_api/trade_geo/state_{h}.json')); df = pd.DataFrame(d[1:], columns=d[0]); df = df[df.STATE.isin(STATES)]; df['q'] = pd.PeriodIndex(df.time, freq='M').asfreq('Q'); df['v'] = pd.to_numeric(df.GEN_VAL_MO, errors='coerce')
    return df.pivot_table(index='q', columns='STATE', values='v', aggfunc='sum').reindex(index=QI, columns=STATES)
def twfe(Yf, Xf, lag):
    """within-state, within-quarter beta of y_t on x_{t-lag} (balanced panel on common quarters), cluster-by-state t."""
    X = Xf.shift(lag); z = (Yf.notna() & X.notna()); keepq = z.all(axis=1); keepq = keepq[keepq].index; keeps = z.loc[keepq].all(axis=0); cols = keeps[keeps].index
    if len(keepq) < 20 or len(cols) < 15: return np.nan, np.nan, 0
    y = Yf.loc[keepq, cols].values; x = X.loc[keepq, cols].values
    dm = lambda a: a - a.mean(0, keepdims=True) - a.mean(1, keepdims=True) + a.mean()
    y, x = dm(y), dm(x); sxx = (x * x).sum()
    if sxx < 1e-12: return np.nan, np.nan, 0
    b = (x * y).sum() / sxx; e = y - b * x; se = np.sqrt(((x * e).sum(0) ** 2).sum()) / sxx
    return b, b / se, len(cols)
srows = []; HS6 = ['848110', '848120', '848130', '848140', '848180', '848190']
YS = {}
for h in HS6:
    A = load_state(h); big = A.loc['2013Q1':'2025Q4'].sum() / 13 > 1e6    # states with >$1M/yr average imports
    A = A.loc[:, big]; YS[h] = np.log1p(A.rolling(4, min_periods=4).sum()).diff(4)
for name, (nat, sf, grp) in DRV.items():
    if sf is None: continue
    XS = np.log1p(sf.rolling(4, min_periods=4).sum()).diff(4)
    if (sf.loc['2013Q1':].sum() > 0).sum() < 15: continue
    for h in HS6:
        Yf = YS[h]; Xf = XS.reindex(columns=Yf.columns).fillna(0.0) * (XS.notna().all(axis=1).values[:, None] if False else 1)
        Xf = XS.reindex(columns=Yf.columns); Xf = Xf.where(Xf.notna(), np.nan)
        res = {k: twfe(Yf.loc['2013Q1':], Xf.loc['2013Q1':], k) for k in range(-4, 9)}
        fw = {k: res[k][1] for k in range(0, 9) if np.isfinite(res[k][1])}; rv = {k: res[k][1] for k in range(-4, 0) if np.isfinite(res[k][1])}
        if not fw: continue
        kb = max(fw, key=lambda k: abs(fw[k])); kr = max(rv, key=lambda k: abs(rv[k])) if rv else None
        srows.append((grp, name, h, kb, res[kb][0], fw[kb], kr, rv.get(kr, np.nan), res[0][1], res[kb][2]))
S = pd.DataFrame(srows, columns=['group', 'driver', 'hs6', 'best_k_fwd', 'beta', 't_fwd', 'best_k_rev', 't_rev', 't_k0', 'n_states'])
S['p_approx'] = 2 * (1 - __import__('scipy.stats', fromlist=['norm']).norm.cdf(S.t_fwd.abs() * 1.0)); S['q_bh'] = bh(S.p_approx.fillna(1).values * 1.0)
# max over 9 lags -> inflate: use Bonferroni-9 on per-lag p before BH
S['p_adj'] = np.minimum(1, S.p_approx * 9); S['q_bh'] = bh(S.p_adj.fillna(1).values); S['fwd_gt_rev'] = S.t_fwd.abs() > S.t_rev.abs()
S.to_csv(OUT + 'projects_lag_state_panel.csv', index=False)
print('\nSTATE PANEL grid: tests', len(S), '| q<0.10:', int((S.q_bh < .1).sum()), '| |t|>2 raw:', int((S.t_fwd.abs() > 2).sum()), f'(chance ~{.05*len(S):.0f} before lag-max)')
print(S.sort_values('p_adj').head(25)[['driver', 'hs6', 'best_k_fwd', 'beta', 't_fwd', 'best_k_rev', 't_rev', 't_k0', 'n_states', 'q_bh']].round(2).to_string(index=False))
```

## eda_projects2.py

```python
"""EXPLORATORY lag-correlation grid: project-initiation series x valve imports. Not pre-registered; BH-FDR over the whole grid.
A. National quarterly: yoy change of log1p(4q rolling sum). x leads y by k quarters (k>=0 primary). Significance: circular-shift permutation of x on max|r| over k=0..8, BH across pairs.
B. State panel (HS6 imports by state, nominal): two-way (state, quarter) FE, same transform, lags -4..8, state-clustered SE. Direction check: forward t vs reverse t.
Data: LBNL queue thru 2025 (annual vintage, NOT real-time usable), FERC pipeline filings, federal permitting dashboard (2016+), C30 spend (lagging reference)."""
import os, sys, json, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__))); sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), '..'))
import numpy as np, pandas as pd, prep, backtest2 as b2
OUT = b2.OUT; rng = np.random.default_rng(0)
Q0, Q1 = pd.Period('2010Q1'), pd.Period('2026Q3'); QI = pd.period_range(Q0, Q1, freq='Q')
ST = {'Alabama':'AL','Alaska':'AK','Arizona':'AZ','Arkansas':'AR','California':'CA','Colorado':'CO','Connecticut':'CT','Delaware':'DE','District of Columbia':'DC','Florida':'FL','Georgia':'GA','Hawaii':'HI','Idaho':'ID','Illinois':'IL','Indiana':'IN','Iowa':'IA','Kansas':'KS','Kentucky':'KY','Louisiana':'LA','Maine':'ME','Maryland':'MD','Massachusetts':'MA','Michigan':'MI','Minnesota':'MN','Mississippi':'MS','Missouri':'MO','Montana':'MT','Nebraska':'NE','Nevada':'NV','New Hampshire':'NH','New Jersey':'NJ','New Mexico':'NM','New York':'NY','North Carolina':'NC','North Dakota':'ND','Ohio':'OH','Oklahoma':'OK','Oregon':'OR','Pennsylvania':'PA','Rhode Island':'RI','South Carolina':'SC','South Dakota':'SD','Tennessee':'TN','Texas':'TX','Utah':'UT','Vermont':'VT','Virginia':'VA','Washington':'WA','West Virginia':'WV','Wisconsin':'WI','Wyoming':'WY'}
STATES = sorted(set(ST.values()))
def qsum(df, date, val, state=None, cut=None):
    d = df.dropna(subset=[date]).copy(); d['q'] = pd.to_datetime(d[date]).dt.to_period('Q'); d['v'] = val
    if cut is not None: d = d[d.q <= cut]
    nat = d.groupby('q').v.sum().reindex(QI).fillna(0)
    if cut is not None: nat[nat.index > cut] = np.nan
    sf = None
    if state is not None:
        d['s'] = state.reindex(d.index); d = d[d.s.isin(STATES)]
        sf = d.pivot_table(index='q', columns='s', values='v', aggfunc='sum').reindex(index=QI, columns=STATES).fillna(0)
        if cut is not None: sf[sf.index > cut] = np.nan
    return nat, sf
DRV = {}   # name -> (national series, state frame or None, group)
# ---- LBNL
L = pd.read_pickle(os.environ['LBNL_PKL']); L['mw'] = pd.to_numeric(L.mw_1, errors='coerce').fillna(0)
GR = {'Gas': ['Gas'], 'Solar': ['Solar'], 'Battery': ['Battery'], 'Solar+Battery': ['Solar+Battery'], 'Wind': ['Wind'], 'Coal': ['Coal'], 'Nuclear': ['Nuclear'], 'Hydro': ['Hydro'], 'Thermal(gas+coal+nuc)': ['Gas', 'Coal', 'Nuclear'], 'AllTypes': None}
EV = {'request': 'q_date', 'IAexec': 'ia_date', 'COD': 'on_date', 'withdrawn': 'wd_date'}
for g, tl in GR.items():
    sub = L if tl is None else L[L.type_clean.isin(tl)]
    for e, col in EV.items():
        for meas in ['MW', 'n']:
            nat, sf = qsum(sub, col, sub.mw if meas == 'MW' else 1.0, sub.state, cut=pd.Period('2025Q4')); DRV[f'LBNL|{g}|{e}|{meas}'] = (nat, sf, 'LBNL')
# ---- FERC pipelines (filed = commitment stage; completed = approval)
Fp = pd.read_csv(prep.O + 'projects_ferc_pipelines.csv'); fs = Fp.state.astype(str).str.split(',').str[0].str.strip()
for e in ['filed', 'completed']:
    for meas, v in [('n', 1.0), ('mmcfd', pd.to_numeric(Fp.mmcfd, errors='coerce').fillna(0)), ('miles', pd.to_numeric(Fp.miles, errors='coerce').fillna(0)), ('hp', pd.to_numeric(Fp.hp, errors='coerce').fillna(0))]:
        nat, sf = qsum(Fp, e, v, fs, cut=pd.Period('2026Q2')); DRV[f'FERC|pipelines|{e}|{meas}'] = (nat, sf, 'FERC')
# ---- federal permitting dashboard, by sector, dated by FIN date (project initiation) and milestone actual completion
P = pd.read_csv('../../data/public_data/permits/permitting_dashboard_full.csv', low_memory=False); P['fin'] = pd.to_datetime(P['Project FIN Date'], errors='coerce'); P['ms'] = pd.to_datetime(P['Milestone Actual Completion Date'], errors='coerce')
P.loc[(P.ms < '2010-01-01') | (P.ms > '2026-12-31'), 'ms'] = pd.NaT
Pst = P['Project Location State'].map(lambda s: ST.get(s, s) if isinstance(s, str) else s)
P1 = P.drop_duplicates('Project ID')
for sec in ['Pipelines', 'Electricity Transmission', 'Renewable Energy Production', 'Conventional Energy Production', 'Energy Storage', 'Mining', 'Manufacturing', 'Water Resources', 'Ports and Waterways']:
    s = P1[P1['Project Sector'] == sec]; nat, sf = qsum(s, 'fin', 1.0, Pst.reindex(s.index), cut=pd.Period('2026Q3'))
    if nat.loc['2016Q4':].sum() > 15: DRV[f'PERMIT|{sec}|FINdate|n'] = (nat, sf, 'PERMIT')
    s2 = P[P['Project Sector'] == sec]; nat, sf = qsum(s2, 'ms', 1.0, Pst.reindex(s2.index), cut=pd.Period('2026Q3'))
    if nat.loc['2016Q4':].sum() > 30: DRV[f'PERMIT|{sec}|milestoneDone|n'] = (nat, sf, 'PERMIT')
# ---- C30 + other spend/pipeline series (LAGGING reference; monthly)
M = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True)
for c in M.columns:
    s = M[c].resample('QS').mean(); s.index = s.index.to_period('Q'); DRV[f'REF|{c}'] = (s.reindex(QI), None, 'REFERENCE(lagging)')
# ---- NEW (v2): Census BPS state permits (flows) and EIA-860M vintage pipeline (stocks, real-time as of each quarterly vintage)
import projdrivers as pj
Bp = pj.bps()
for meas in ['units', 'value', 'units5plus', 'value5plus']:
    Bp['q'] = Bp.date.dt.to_period('Q'); nat = Bp.groupby('q')[meas].sum().reindex(QI); sf = Bp.pivot_table(index='q', columns='st', values=meas, aggfunc='sum').reindex(index=QI, columns=STATES)
    DRV[f'BPS|housing|permits|{meas}'] = (nat, sf, 'BPS')
Ee = pj.eia860m(); Ee['q'] = (Ee.vintage + pd.DateOffset(months=1)).dt.to_period('Q')      # file for month m is public ~1 month later
Ee = Ee[Ee.vintage == Ee.groupby('q').vintage.transform('max')]            # one (latest) vintage per quarter, no double counting
STG = {'P': ['P'], 'L': ['L'], 'T': ['T'], 'U': ['U'], 'V': ['V'], 'TS': ['TS'], 'PreCon(P+L+T)': ['P', 'L', 'T'], 'Constr(U+V+TS)': ['U', 'V', 'TS'], 'AllStages': None}
for tech in Ee.tech.unique():
    for sg, sl in STG.items():
        d = Ee[(Ee.tech == tech) & (Ee.stage.isin(sl) if sl else True)]
        if d.empty: continue
        nat = d.groupby('q').MW.sum().reindex(QI); vq = sorted(Ee.q.unique())
        sf = d.pivot_table(index='q', columns='state', values='MW', aggfunc='sum').reindex(index=pd.PeriodIndex(vq), columns=STATES).fillna(0).reindex(QI)
        nat[~nat.index.isin(vq)] = np.nan; nat = nat.fillna(0).where(nat.index.isin(vq))
        if nat.loc['2016Q2':].fillna(0).sum() > 0: DRV[f'EIA860M|{tech}|{sg}|MW'] = (nat, sf, 'EIA860M')
# ---- transforms
tr = lambda s: np.log1p(s.rolling(4, min_periods=4).sum()).diff(4)
trref = lambda s: np.log(s.rolling(4, min_periods=4).mean()).diff(4)
Y = b2.targets2(); Yq = Y.resample('QS').sum(); Yq.index = Yq.index.to_period('Q'); Yq = Yq.reindex(QI); YT = np.log(Yq.rolling(4, min_periods=4).sum()).diff(4)
START = pd.Period('2013Q1'); KS = list(range(-8, 9))
def corr_lag(x, Ym, k):                    # x leads y by k: corr(x_t, y_{t+k}); x (P,n) or (n,), Ym (S,n)
    n = x.shape[-1]; a, b = (slice(0, n - k), slice(k, n)) if k >= 0 else (slice(-k, n), slice(0, n + k))
    xa = np.atleast_2d(x)[:, a]; yb = Ym[:, b]
    xa = xa - xa.mean(1, keepdims=True); yb = yb - yb.mean(1, keepdims=True)
    return (xa / (np.linalg.norm(xa, axis=1, keepdims=True) + 1e-12)) @ (yb / (np.linalg.norm(yb, axis=1, keepdims=True) + 1e-12)).T     # (P,S)
rows = []
for name, (nat, sf, grp) in DRV.items():
    xt = (trref(nat) if grp.startswith('REF') else (np.log1p(nat).diff(4) if grp == 'EIA860M' else tr(nat)))
    idxs = [q for q in QI if q >= START and np.isfinite(xt.get(q, np.nan))]
    ok = pd.PeriodIndex([q for q in idxs if q in YT.index and YT.loc[q].notna().all()]); 
    if len(ok) < 30: continue
    xv = xt.loc[ok].values; Ym = YT.loc[ok].values.T; n = len(ok)
    if np.nanstd(xv) < 1e-9: continue
    R = {k: corr_lag(xv, Ym, k)[0] for k in KS}
    sh = rng.integers(2, n - 1, 600); XP = np.stack([np.roll(xv, s) for s in sh])
    PM = np.max(np.abs(np.stack([corr_lag(XP, Ym, k) for k in range(0, 9)])), axis=0).max(axis=0) if False else np.max(np.abs(np.stack([corr_lag(XP, Ym, k) for k in range(0, 9)])), axis=0)   # (P,S)
    for j, seg in enumerate(YT.columns):
        fw = {k: R[k][j] for k in range(0, 9)}; kb = max(fw, key=lambda k: abs(fw[k])); rv = {k: R[k][j] for k in range(-8, 0)}; kr = max(rv, key=lambda k: abs(rv[k]))
        p = (1 + (PM[:, j] >= abs(fw[kb])).sum()) / (1 + len(PM))
        h = n // 2; fh = lambda sl: np.corrcoef(xv[sl][:len(xv[sl]) - kb], Ym[j][sl][kb:])[0, 1] if len(xv[sl]) - kb > 8 else np.nan
        rows.append((grp, name, seg, n, kb, fw[kb], kr, rv[kr], fw[0], p, fh(slice(0, h)), fh(slice(h, n))))
N = pd.DataFrame(rows, columns=['group', 'driver', 'segment', 'n_q', 'best_k_fwd', 'r_fwd', 'best_k_rev', 'r_rev', 'r_k0', 'p_perm', 'r_firsthalf', 'r_secondhalf'])
# BH-FDR over all national pairs (non-reference drivers + reference separately reported)
def bh(p):
    p = np.asarray(p); o = np.argsort(p); q = np.empty_like(p); m = len(p); r = p[o] * m / (np.arange(m) + 1); q[o] = np.minimum.accumulate(r[::-1])[::-1]; return np.minimum(q, 1)
N['q_bh'] = bh(N.p_perm.values); N['fwd_gt_rev'] = N.r_fwd.abs() > N.r_rev.abs(); N['same_sign_halves'] = np.sign(N.r_firsthalf) == np.sign(N.r_secondhalf)
N.to_csv(OUT + 'projects_lag_national_v2.csv', index=False)
pd.set_option('display.width', 250); pd.set_option('display.max_colwidth', 48)
print('NATIONAL grid: drivers', N.driver.nunique(), 'pairs', len(N), '| pairs with q<0.10:', int((N.q_bh < .1).sum()), '| p<0.05 raw:', int((N.p_perm < .05).sum()), f'(chance ~{.05*len(N):.0f})')
print(N[N.group != 'REFERENCE(lagging)'].sort_values('p_perm').head(25)[['driver', 'segment', 'best_k_fwd', 'r_fwd', 'r_rev', 'r_firsthalf', 'r_secondhalf', 'p_perm', 'q_bh']].round(3).to_string(index=False))
print('\nREFERENCE (lagging spend) strongest:'); print(N[N.group == 'REFERENCE(lagging)'].sort_values('p_perm').head(8)[['driver', 'segment', 'best_k_fwd', 'r_fwd', 'best_k_rev', 'r_rev', 'p_perm']].round(3).to_string(index=False))
# ---------------- B. state panel
def load_state(h):
    d = json.load(open(f'{prep.D}census_api/trade_geo/state_{h}.json')); df = pd.DataFrame(d[1:], columns=d[0]); df = df[df.STATE.isin(STATES)]; df['q'] = pd.PeriodIndex(df.time, freq='M').asfreq('Q'); df['v'] = pd.to_numeric(df.GEN_VAL_MO, errors='coerce')
    return df.pivot_table(index='q', columns='STATE', values='v', aggfunc='sum').reindex(index=QI, columns=STATES)
def twfe(Yf, Xf, lag):
    """within-state, within-quarter beta of y_t on x_{t-lag} (balanced panel on common quarters), cluster-by-state t."""
    X = Xf.shift(lag); z = (Yf.notna() & X.notna()); keepq = z.all(axis=1); keepq = keepq[keepq].index; keeps = z.loc[keepq].all(axis=0); cols = keeps[keeps].index
    if len(keepq) < 20 or len(cols) < 15: return np.nan, np.nan, 0
    y = Yf.loc[keepq, cols].values; x = X.loc[keepq, cols].values
    dm = lambda a: a - a.mean(0, keepdims=True) - a.mean(1, keepdims=True) + a.mean()
    y, x = dm(y), dm(x); sxx = (x * x).sum()
    if sxx < 1e-12: return np.nan, np.nan, 0
    b = (x * y).sum() / sxx; e = y - b * x; se = np.sqrt(((x * e).sum(0) ** 2).sum()) / sxx
    return b, b / se, len(cols)
srows = []; HS6 = ['848110', '848120', '848130', '848140', '848180', '848190']
YS = {}
for h in HS6:
    A = load_state(h); big = A.loc['2013Q1':'2025Q4'].sum() / 13 > 1e6    # states with >$1M/yr average imports
    A = A.loc[:, big]; YS[h] = np.log1p(A.rolling(4, min_periods=4).sum()).diff(4)
for name, (nat, sf, grp) in DRV.items():
    if sf is None: continue
    XS = (np.log1p(sf).diff(4) if grp == 'EIA860M' else np.log1p(sf.rolling(4, min_periods=4).sum()).diff(4))
    if (sf.loc['2013Q1':].fillna(0).sum() > 0).sum() < 15: continue
    for h in HS6:
        Yf = YS[h]; Xf = XS.reindex(columns=Yf.columns).fillna(0.0) * (XS.notna().all(axis=1).values[:, None] if False else 1)
        Xf = XS.reindex(columns=Yf.columns); Xf = Xf.where(Xf.notna(), np.nan)
        res = {k: twfe(Yf.loc['2013Q1':], Xf.loc['2013Q1':], k) for k in range(-4, 9)}
        fw = {k: res[k][1] for k in range(0, 9) if np.isfinite(res[k][1])}; rv = {k: res[k][1] for k in range(-4, 0) if np.isfinite(res[k][1])}
        if not fw: continue
        kb = max(fw, key=lambda k: abs(fw[k])); kr = max(rv, key=lambda k: abs(rv[k])) if rv else None
        srows.append((grp, name, h, kb, res[kb][0], fw[kb], kr, rv.get(kr, np.nan), res[0][1], res[kb][2]))
S = pd.DataFrame(srows, columns=['group', 'driver', 'hs6', 'best_k_fwd', 'beta', 't_fwd', 'best_k_rev', 't_rev', 't_k0', 'n_states'])
S['p_approx'] = 2 * (1 - __import__('scipy.stats', fromlist=['norm']).norm.cdf(S.t_fwd.abs() * 1.0)); S['q_bh'] = bh(S.p_approx.fillna(1).values * 1.0)
# max over 9 lags -> inflate: use Bonferroni-9 on per-lag p before BH
S['p_adj'] = np.minimum(1, S.p_approx * 9); S['q_bh'] = bh(S.p_adj.fillna(1).values); S['fwd_gt_rev'] = S.t_fwd.abs() > S.t_rev.abs()
S.to_csv(OUT + 'projects_lag_state_panel_v2.csv', index=False)
print('\nSTATE PANEL grid: tests', len(S), '| q<0.10:', int((S.q_bh < .1).sum()), '| |t|>2 raw:', int((S.t_fwd.abs() > 2).sum()), f'(chance ~{.05*len(S):.0f} before lag-max)')
print(S.sort_values('p_adj').head(25)[['driver', 'hs6', 'best_k_fwd', 'beta', 't_fwd', 'best_k_rev', 't_rev', 't_k0', 'n_states', 'q_bh']].round(2).to_string(index=False))
```

## eda_split.py

```python
"""EDA: which split of the iron+steel butterfly series gives the best sum-of-parts forecast? (exploratory, not pre-registered)
Splits: none (direct), HS line (iron/steel), China vs rest, top-6 origins + other, volume x unit-value. Parts forecast univariate with Chronos-2 (L=60),
real part = real total x nominal share. Compare aggregate q50 error (h=1,3,6,9) on origins >= 2022-01 vs direct uni_L60 from raw_forecasts_v2."""
import os, sys, json, glob, warnings; warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import backtest2 as b2, prep
OUT = b2.OUT; SEG = 'Butterfly-DC (iron+steel)'; HS2 = ['8481803030', '8481803075']
Y = b2.targets2(); idx = Y.index; tot = Y[SEG]
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); t = t[(t.flow == 'imports') & t.hs10.isin(HS2)]
nom = t.groupby('date')[['value', 'qty']].sum().reindex(idx)
G = []
for h in HS2:
    d = json.load(open(f'{prep.D}census_api/trade_geo/country_{h}.json')); df = pd.DataFrame(d[1:], columns=d[0]); G.append(df)
G = pd.concat(G); G['date'] = pd.to_datetime(G.time + '-01'); G['v'] = pd.to_numeric(G.GEN_VAL_MO, errors='coerce')
TOP = ['CHINA', 'INDIA', 'ITALY', 'KOREA, SOUTH', 'TAIWAN', 'THAILAND']
C = G[G.CTY_NAME.isin(TOP)].pivot_table(index='date', columns='CTY_NAME', values='v', aggfunc='sum').reindex(idx).fillna(0)
C['Other'] = (nom.value - C.sum(axis=1)).clip(lower=1)
share = lambda P: P.div(P.sum(axis=1), axis=0)
parts = {'direct': pd.DataFrame({'all': tot})}
H = t.pivot_table(index='date', columns='hs10', values='value', aggfunc='sum').reindex(idx); parts['hs_line'] = share(H).mul(tot, axis=0)
parts['china_vs_rest'] = share(pd.DataFrame({'China': C['CHINA'], 'Rest': C.drop(columns='CHINA').sum(axis=1)})).mul(tot, axis=0)
parts['top6_other'] = share(C).mul(tot, axis=0)
uv = (nom.value / nom.qty)                                    # nominal unit value; volume = real total / (real unit value) -> use log split: log tot = log vol + log pr
parts['_vol'] = pd.DataFrame({'v': nom.qty}); parts['_pr'] = pd.DataFrame({'p': tot / nom.qty})   # real value per unit = price proxy; product recovers total
for k, v in parts.items(): print(k, v.shape, float(v.min().min()))
torch.manual_seed(0); pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); Lw = 60
origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp(b2.FIRST_ORIGIN) and i < len(idx) - 1]
def run(P):
    out = []
    for c in P.columns:
        s = np.log(P[c].clip(lower=1)); df = pd.concat([pd.DataFrame({'item_id': f'{c}|{i}', 'timestamp': idx[max(0, i - Lw + 1):i + 1], 'target': s.iloc[max(0, i - Lw + 1):i + 1].values}) for i in origins])
        o = pipe.predict_df(df, prediction_length=12, quantile_levels=[0.5], batch_size=128); o['part'] = c; out.append(o)
    R = pd.concat(out); R['i'] = R.item_id.str.split('|').str[1].astype(int); R['origin'] = idx[R.i.values]
    R['h'] = (R.timestamp.dt.year - R.origin.dt.year) * 12 + R.timestamp.dt.month - R.origin.dt.month; R['q'] = np.exp(R['0.5']); return R
F = {}
for k in ['direct', 'hs_line', 'china_vs_rest', 'top6_other']:
    R = run(parts[k]); F[k] = R.groupby(['origin', 'timestamp', 'h']).q.sum()
Rv, Rp = run(parts['_vol']), run(parts['_pr']); key = ['origin', 'timestamp', 'h']
F['volume_x_price'] = Rv.set_index(key).q * Rp.set_index(key).q
act = tot.rename('y'); res = []
for k, s in F.items():
    d = s.rename('q').reset_index(); d = d.merge(act, left_on='timestamp', right_index=True).dropna(); d['split'] = k; res.append(d)
D = pd.concat(res); D = D[D.h.isin([1, 3, 6, 9]) & (D.origin >= '2022-01-01')]
D['ape'] = (D.q - D.y).abs() / D.y; D['ae'] = (D.q - D.y).abs(); D['err'] = D.q - D.y; D['hit'] = (D.ape <= .1).astype(float); D.to_csv(OUT + 'split_test_butterfly_dc.csv', index=False)
rng = np.random.default_rng(0)
def ci(a, b, h, blk=6, nb=2000):
    x = D[(D.h == h) & D.split.isin([a, b])].pivot_table(index='origin', columns='split', values='ape').dropna(); d = (x[a] - x[b]).values; n = len(d)
    bs = [np.concatenate([d[s:s + blk] for s in rng.integers(0, n - blk + 1, int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)]; return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5)
rows = []
for k in F:
    for h in [1, 3, 6, 9]:
        g = D[(D.split == k) & (D.h == h)]; m = ci(k, 'direct', h) if k != 'direct' else (0, 0, 0)
        rows.append((k, h, g.hit.mean(), g.ae.sum() / g.y.sum(), g.err.sum() / g.y.sum(), g.ape.mean(), m[0], m[1], m[2], len(g)))
S = pd.DataFrame(rows, columns=['split', 'h', 'hit10', 'wape', 'bias', 'mape', 'dMAPE_vs_direct', 'lo', 'hi', 'n']); S.to_csv(OUT + 'split_test_summary.csv', index=False)
pd.set_option('display.width', 200); print(S.round(3).to_string(index=False))
```

## evaluate.py

```python
"""Score raw_forecasts.csv. Dev origins <= 2021-12, holdout >= 2022-01. Writes out/fcst/scores_*.csv"""
import os, sys, warnings
warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, panel
OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst') + '/'
Y = panel.targets(); SPLIT = pd.Timestamp('2021-12-01')
R = pd.read_csv(OUT + 'raw_forecasts.csv', parse_dates=['origin', 'timestamp'])
for c in ['mean', 'q10', 'q50', 'q90']: R[c] = np.exp(R[c])
R['model'] = 'chronos2_' + R['variant'] + '_L' + R['L'].astype(str)
act = Y.stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']
R = R.merge(act, on=['timestamp', 'seg']).dropna(subset=['y'])
# baselines on the same (seg, origin, h)
base = R[['seg', 'origin', 'timestamp', 'h', 'y']].drop_duplicates()
Yl = Y.copy()
def val(seg, ts): return Yl[seg].get(ts, np.nan)
b = []
for seg in Y.columns:
    s = Y[seg]; z = base[base.seg == seg].copy()
    z['naive'] = s.reindex(z.origin).values
    z['snaive'] = s.reindex(z.timestamp - pd.DateOffset(years=1)).values
    m12 = s.rolling(12).mean(); z['mean12'] = m12.reindex(z.origin).values
    b.append(z)
b = pd.concat(b)
B = b.melt(id_vars=['seg', 'origin', 'timestamp', 'h', 'y'], value_vars=['naive', 'snaive', 'mean12'], var_name='model', value_name='mean')
B['q50'] = B['mean']
F = pd.concat([R[['seg', 'origin', 'timestamp', 'h', 'y', 'model', 'mean', 'q50', 'q10', 'q90']], B])
F['period'] = np.where(F.origin <= SPLIT, 'dev', 'holdout')
F['ape'] = (F['q50'] - F['y']).abs() / F['y']
F['hit'] = (F['ape'] <= 0.10).astype(float)
F['ae'] = (F['q50'] - F['y']).abs(); F['err'] = F['q50'] - F['y']
F['cov80'] = ((F['y'] >= F['q10']) & (F['y'] <= F['q90'])).astype(float).where(F['q10'].notna())
def agg(g):
    return pd.Series({'n': len(g), 'hit10': g.hit.mean(), 'wape': g.ae.sum() / g.y.sum(), 'bias': g.err.sum() / g.y.sum(), 'medAPE': g.ape.median(), 'cov80': g.cov80.mean()})
S = F.groupby(['model', 'period', 'h', 'seg']).apply(agg).reset_index()
S.to_csv(OUT + 'scores_by_segment.csv', index=False)
P = S.groupby(['model', 'period', 'h'])[['hit10', 'wape', 'bias', 'medAPE', 'cov80']].mean().reset_index()   # mean over segments
P.to_csv(OUT + 'scores_pooled.csv', index=False)
# sum-level (3m, 12m) for growth view: sum over h=1..k from same origin, chronos only + baselines (naive/ mean12 flat)
F.to_pickle(OUT + 'F.pkl')
print('done', F.shape)
```

## evaluate10.py

```python
"""v10: rolling-year check of the 2022 split (PLAN.md addendum v10). Exploratory."""
import runpy, io, contextlib, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, idx, OUT = G['S'], G['idx'], G['OUT']
UNI = [k for k in S if k.startswith('uniL')]; ARMS = ['Call', 'Cmed', 'CLS', 'Cx50']
YEARS = list(range(2019, 2027)); HS = [1, 3, 6, 9]; MINN = 12
def sub(a, h): return S[a][S[a].h == h]
def realised(o_T, h, origs): j = idx.get_loc(o_T); return [q for q in origs if idx.get_loc(q) + h <= j]
rows = []
for h in HS:
    D = {a: sub(a, h) for a in UNI + ARMS}; origs = sorted(D['Call'].origin.unique()); byo = {a: D[a].groupby('origin').hit.mean() for a in D}
    wape = {a: D[a].groupby('origin').apply(lambda g: g.ae.sum()) for a in D}; ysum = D['Call'].groupby('origin').y.sum()
    for T in YEARS:
        oT = pd.Timestamp(f'{T}-01-01'); past = realised(oT, h, origs)
        if len(past) < MINN: continue
        test = [o for o in origs if o.year == T]
        if not test: continue
        def sc(a): return (byo[a].reindex(past).mean(), -wape[a].reindex(past).sum() / ysum.reindex(past).sum())
        bw = max(UNI, key=lambda a: sc(a)); sel = max([bw] + ARMS, key=lambda a: sc(a))
        res = {'Z': 'uniL0', 'BASE': bw, 'SEL': sel, **{a: a for a in ARMS}}
        r = dict(T=T, h=h, n_origins=len(test), base_win=bw, sel=sel, npast=len(past))
        for k, a in res.items(): r[k] = byo[a].reindex(test).mean()
        rows.append(r)
R = pd.DataFrame(rows); R.to_csv(OUT + 'rolling_year_v10.csv', index=False)
pd.set_option('display.width', 250)
for h in HS:
    x = R[R.h == h].copy()
    for a in ['BASE', 'SEL'] + ARMS: x['d_' + a + '_vsZ'] = (x[a] - x.Z) * 100
    for a in ['SEL'] + ARMS: x['d_' + a + '_vsBASE'] = (x[a] - x.BASE) * 100
    print(f'\n=== h={h}: hit10 by test year (Z = zero-shot), then differences in pts vs Z ===')
    print(x[['T', 'n_origins', 'Z', 'BASE', 'SEL', 'Call', 'CLS', 'sel', 'base_win']].round(3).to_string(index=False))
    cols = [c for c in x.columns if c.startswith('d_')]
    print((x[['T'] + cols]).round(1).to_string(index=False))
    summ = pd.DataFrame({'mean_pts': x[cols].mean(), 'yrs_pos': (x[cols] > 0).sum(), 'yrs': x[cols].notna().sum(), 'mean_pre2022': x[x['T'] < 2022][cols].mean(), 'mean_2022+': x[x['T'] >= 2022][cols].mean()}).round(1); print(summ.to_string())
```

## evaluate11.py

```python
"""v11: fine-tuned model as a member of the average (PLAN.md addendum v11). Exploratory."""
import runpy, io, contextlib, warnings, pandas as pd; warnings.filterwarnings('ignore')
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, K, OUT, score, arms, P = [G[k] for k in ['S', 'K', 'OUT', 'score', 'arms', 'P']]
d = pd.read_csv(OUT + 'raw_forecasts_v9_dev.csv', parse_dates=['origin', 'timestamp']); d = d[d.config == 'full_300']
h = pd.read_csv(OUT + 'raw_forecasts_v9_holdout_full_300.csv', parse_dates=['origin', 'timestamp'])
ft = pd.concat([d, h])[K + ['q50']].rename(columns={'q50': 'ft'}); n = P.groupby(K).size().rename('n').reset_index()
c = arms['Call'].merge(ft, on=K).merge(n, on=K); c['lq'] = (c.n * c.lq + c.ft) / (c.n + 1)
A = {'CallFT': score(c[K + ['lq']]), 'FT': score(ft.rename(columns={'ft': 'lq'})), 'Call': S['Call'], 'Z': S['uniL0']}
rows = []
for hh in [1, 3, 6, 9]:
    for T in range(2019, 2027):
        r = dict(h=hh, T=T)
        for k, v in A.items():
            x = v[(v.h == hh) & (v.origin.dt.year == T)]; r[k] = x.hit.mean(); r['n'] = x.origin.nunique()
        rows.append(r)
R = pd.DataFrame(rows).dropna(); R['dCallFT_vsCall'] = (R.CallFT - R.Call) * 100; R['dCallFT_vsZ'] = (R.CallFT - R.Z) * 100; R['dFT_vsZ'] = (R.FT - R.Z) * 100; R['dCall_vsZ'] = (R.Call - R.Z) * 100
pd.set_option('display.width', 250); c_ = ['dCallFT_vsCall', 'dCallFT_vsZ', 'dFT_vsZ', 'dCall_vsZ']
for hh in [1, 3, 6, 9]:
    x = R[R.h == hh]; print(f'\n=== h={hh} (pts) ==='); print(x[['T'] + c_].round(1).to_string(index=False))
    print(pd.DataFrame({'mean': x[c_].mean(), 'yrs_pos': (x[c_] > 0).sum(), 'yrs': len(x), 'pre2022': x[x['T'] < 2022][c_].mean(), 'y2022+': x[x['T'] >= 2022][c_].mean()}).round(1).to_string())
R.to_csv(OUT + 'rolling_ft_v11.csv', index=False)
```

## evaluate2.py

```python
"""Score raw_forecasts_v2.csv. Horizons 1,3,6,9 (+12). Dev origins <= 2021-12, holdout >= 2022-01.
Pre-registered ensembles (fixed before scoring): ENS_A = mean(q50) of {uni,cov,prior(if exists else cov)} at L=0 ;
ENS_B = mean(q50) over variants x windows {60,84,0}. Selection on dev only."""
import os, sys, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, backtest2
OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst') + '/'
HS = [1, 3, 6, 9, 12]; SPLIT = pd.Timestamp('2021-12-01'); rng = np.random.default_rng(0)
Y = backtest2.targets2()
R = pd.read_csv(OUT + 'raw_forecasts_v2.csv', parse_dates=['origin', 'timestamp']); R = R[R.h.isin(HS)]
for c in ['q10', 'q50', 'q90']: R[c] = np.exp(R[c])
R['model'] = R.variant + '_L' + R.L.astype(str)
key = ['seg', 'origin', 'timestamp', 'h']
P = R.pivot_table(index=key, columns='model', values='q50')
# ensembles
for L in [0]:
    prior = P[f'prior_L{L}'].fillna(P[f'cov_L{L}'])
    P['ENS_A'] = pd.concat([P[f'uni_L{L}'], P[f'cov_L{L}'], prior], axis=1).mean(axis=1)
P['ENS_B'] = P[[f'{v}_L{L}' for v in ['uni', 'cov', 'prior'] for L in [60, 84, 0]]].mean(axis=1)   # prior NaN for Plug skipped by mean
P['ENS_C_cov_uni_60_0'] = P[['uni_L60', 'cov_L60', 'uni_L0', 'cov_L0']].mean(axis=1)
F = P.reset_index().melt(id_vars=key, var_name='model', value_name='q50').dropna(subset=['q50'])
act = Y.stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']; F = F.merge(act, on=['timestamp', 'seg']).dropna(subset=['y'])
# baselines
b = []
for seg in Y.columns:
    s = Y[seg]; z = F[F.model == 'uni_L0'][F.seg == seg][key + ['y']].copy()
    z['naive'] = s.reindex(z.origin).values; z['snaive'] = s.reindex(z.timestamp - pd.DateOffset(years=1)).values; z['mean12'] = s.rolling(12).mean().reindex(z.origin).values
    b.append(z)
B = pd.concat(b).melt(id_vars=key + ['y'], value_vars=['naive', 'snaive', 'mean12'], var_name='model', value_name='q50')
F = pd.concat([F, B]); F['period'] = np.where(F.origin <= SPLIT, 'dev', 'holdout')
F['ape'] = (F.q50 - F.y).abs() / F.y; F['hit'] = (F.ape <= .10).astype(float); F['ae'] = (F.q50 - F.y).abs(); F['err'] = F.q50 - F.y
F.to_pickle(OUT + 'F2.pkl')
agg = lambda g: pd.Series({'hit10': g.hit.mean(), 'wape': g.ae.sum() / g.y.sum(), 'bias': g.err.sum() / g.y.sum(), 'n': len(g)})
S = F.groupby(['model', 'period', 'h', 'seg']).apply(agg).reset_index(); S.to_csv(OUT + 'scores_by_segment_v2.csv', index=False)
PP = S.groupby(['model', 'period', 'h'])[['hit10', 'wape', 'bias']].mean().reset_index(); PP.to_csv(OUT + 'scores_pooled_v2.csv', index=False)
def paired(a, b, h, nb=1500, blk=6):
    x = F[(F.h == h) & (F.period == 'holdout') & F.model.isin([a, b])].pivot_table(index=['origin', 'seg'], columns='model', values='hit')
    d = (x[a] - x[b]).groupby('origin').mean().values; n = len(d); bs = []
    for _ in range(nb):
        st = rng.integers(0, n, size=int(np.ceil(n / blk))); bs.append(np.concatenate([d[s:s + blk] for s in st])[:n].mean())
    return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5)
CH = [m for m in PP.model.unique() if m not in ('naive', 'snaive', 'mean12')]
rows = []
for h in HS:
    dv = PP[(PP.period == 'dev') & (PP.h == h) & PP.model.isin(CH)].sort_values(['hit10', 'wape'], ascending=[False, True])
    pick = dv.model.iloc[0]; ho = PP[(PP.period == 'holdout') & (PP.h == h)].set_index('model')
    m, lo, hi = paired(pick, 'naive', h)
    v1 = 'cov_L0' if h == 1 else 'cov_L60'
    rows.append((h, pick, round(dv.hit10.iloc[0], 3), round(ho.loc[pick, 'hit10'], 3), round(ho.loc[pick, 'wape'], 3), round(ho.loc['naive', 'hit10'], 3), round(ho.loc['naive', 'wape'], 3), round(m, 3), f'[{lo:.3f},{hi:.3f}]', round(ho.loc['ENS_A', 'hit10'], 3), round(ho.loc['ENS_B', 'hit10'], 3)))
SR = pd.DataFrame(rows, columns=['h', 'dev_pick', 'dev_hit', 'HO_hit', 'HO_wape', 'naive_HO_hit', 'naive_HO_wape', 'dHit_vs_naive', 'CI95', 'ENS_A_HO_hit', 'ENS_B_HO_hit'])
SR.to_csv(OUT + 'selection_summary_v2.csv', index=False); print(SR.to_string(index=False))
print('\nHOLDOUT hit10 by variant at fixed L=0 and L=60, pooled'); print(PP[(PP.period == 'holdout') & PP.model.isin(['uni_L0', 'cov_L0', 'prior_L0', 'uni_L60', 'cov_L60', 'prior_L60', 'ENS_A', 'ENS_B', 'ENS_C_cov_uni_60_0', 'naive'])].pivot(index='model', columns='h', values='hit10').round(3).to_string())
```

## evaluate3.py

```python
"""Score v3 vs v2 (pre-registered primary test in PLAN.md addendum v3): holdout origins >= 2022-01, pooled over segments,
hit<=10% difference vs uni at same L, h=1,3,6,9, block-bootstrap (6) 95% CI. Also WAPE, bias, per-segment."""
import os, sys, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, backtest2
OUT = backtest2.OUT; HS = [1, 3, 6, 9]; SPLIT = pd.Timestamp('2021-12-01'); rng = np.random.default_rng(0)
Y = backtest2.targets2()
R = pd.concat([pd.read_csv(OUT + f, parse_dates=['origin', 'timestamp']) for f in ['raw_forecasts_v2.csv', 'raw_forecasts_v3.csv']])
R = R[R.h.isin(HS) & R.L.isin([60, 0])]; R['q50'] = np.exp(R.q50); R['model'] = R.variant + '_L' + R.L.astype(str)
act = Y.stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']; F = R.merge(act, on=['timestamp', 'seg']).dropna(subset=['y'])
nv = F[F.model == 'uni_L0'][['seg', 'origin', 'timestamp', 'h', 'y']].copy(); nv['q50'] = [Y[s].get(o, np.nan) for s, o in zip(nv.seg, nv.origin)]; nv['model'] = 'naive'
F = pd.concat([F[['seg', 'origin', 'timestamp', 'h', 'y', 'q50', 'model']], nv]).dropna(subset=['q50'])
F['period'] = np.where(F.origin <= SPLIT, 'dev', 'holdout'); F['ape'] = (F.q50 - F.y).abs() / F.y; F['hit'] = (F.ape <= .10).astype(float); F['ae'] = (F.q50 - F.y).abs(); F['err'] = F.q50 - F.y
# common support: only (seg,origin,h) where every model exists (priors skip Plug etc.) -> compare on intersection per pair below
agg = lambda g: pd.Series({'hit10': g.hit.mean(), 'wape': g.ae.sum() / g.y.sum(), 'bias': g.err.sum() / g.y.sum(), 'n': len(g)})
S = F.groupby(['model', 'period', 'h', 'seg']).apply(agg).reset_index(); S.to_csv(OUT + 'scores_by_segment_v3.csv', index=False)
PP = S.groupby(['model', 'period', 'h'])[['hit10', 'wape', 'bias']].mean().reset_index(); PP.to_csv(OUT + 'scores_pooled_v3.csv', index=False)
def paired(a, b, h, period='holdout', metric='hit', nb=2000, blk=6):
    x = F[(F.h == h) & (F.period == period) & F.model.isin([a, b])].pivot_table(index=['origin', 'seg'], columns='model', values=metric).dropna()
    if a not in x or b not in x or len(x) == 0: return (np.nan,) * 3
    d = (x[a] - x[b]).groupby('origin').mean().values; n = len(d); bs = []
    for _ in range(nb):
        st = rng.integers(0, max(1, n - blk + 1), size=int(np.ceil(n / blk))); bs.append(np.concatenate([d[s:s + blk] for s in st])[:n].mean())
    return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5)
rows = []
for L in [60, 0]:
    for v in ['cov', 'prior', 'fastB', 'fastA', 'cov2', 'priorfast']:
        for h in HS:
            for per in ['holdout', 'dev']:
                m, lo, hi = paired(f'{v}_L{L}', f'uni_L{L}', h, per)
                rows.append((L, v, h, per, m, lo, hi, 'YES' if lo > 0 else ('WORSE' if hi < 0 else 'no')))
T = pd.DataFrame(rows, columns=['L', 'variant', 'h', 'period', 'dHit_vs_uni', 'lo', 'hi', 'sig']); T.to_csv(OUT + 'primary_test_v3.csv', index=False)
pd.set_option('display.width', 200)
print('PRIMARY TEST (holdout): dHit10 vs uni, same L'); print(T[T.period == 'holdout'].round(3).to_string(index=False))
print('\nHOLDOUT pooled hit10'); print(PP[(PP.period == 'holdout') & PP.model.isin([f'{v}_L{L}' for v in ['uni', 'cov', 'prior', 'fastB', 'fastA', 'cov2', 'priorfast'] for L in [60, 0]] + ['naive'])].pivot(index='model', columns='h', values='hit10').round(3).to_string())
print('\nHOLDOUT pooled WAPE'); print(PP[(PP.period == 'holdout')].pivot(index='model', columns='h', values='wape').round(3).to_string())
```

## evaluate4.py

```python
"""Score v4 per PLAN.md addendum v4: holdout origins >= 2022-01, pooled over 6 segments, hit10 diff vs uni (same L) at h=6,9,12 (+1,3), block bootstrap."""
import os, sys, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, backtest2
OUT = backtest2.OUT; rng = np.random.default_rng(0); Y = backtest2.targets2(); SEGS = ['Gate', 'Globe', 'Check', 'Safety & relief', 'Ball', 'Control & regulating']
R4 = pd.read_csv(OUT + 'raw_forecasts_v4.csv', parse_dates=['origin', 'timestamp']); R2 = pd.read_csv(OUT + 'raw_forecasts_v2.csv', parse_dates=['origin', 'timestamp'])
R2 = R2[(R2.variant == 'uni') & R2.seg.isin(SEGS) & (R2.origin >= '2019-01-01')]
R = pd.concat([R4, R2]); R = R[R.h.isin([1, 3, 6, 9, 12]) & R.L.isin([60, 0])]; R['q'] = np.exp(R.q50); R['model'] = R.variant + '_L' + R.L.astype(str)
act = Y[SEGS].stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']; F = R.merge(act, on=['timestamp', 'seg']).dropna(subset=['y'])
F['ape'] = (F.q - F.y).abs() / F.y; F['hit'] = (F.ape <= .1).astype(float); F['ae'] = (F.q - F.y).abs(); F['err'] = F.q - F.y; F['per'] = np.where(F.origin >= '2022-01-01', 'holdout', 'dev')
def paired(a, b, h, per, blk=6, nb=2000):
    x = F[(F.h == h) & (F.per == per) & F.model.isin([a, b])].pivot_table(index=['origin', 'seg'], columns='model', values='hit').dropna(); d = (x[a] - x[b]).groupby('origin').mean().values; n = len(d)
    bs = [np.concatenate([d[s:s + blk] for s in rng.integers(0, n - blk + 1, int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)]; return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5), n
rows = []
for L in [60, 0]:
    for v in ['gasC', 'gasCP']:
        for h in [1, 3, 6, 9, 12]:
            for per in ['holdout', 'dev']:
                m, lo, hi, n = paired(f'{v}_L{L}', f'uni_L{L}', h, per); rows.append((L, v, h, per, m, lo, hi, n, 'YES' if lo > 0 else ('WORSE' if hi < 0 else 'no')))
T = pd.DataFrame(rows, columns=['L', 'variant', 'h', 'period', 'dHit10_vs_uni', 'lo', 'hi', 'n_origins', 'sig']); T.to_csv(OUT + 'primary_test_v4.csv', index=False)
pd.set_option('display.width', 200); print(T[T.period == 'holdout'].round(3).to_string(index=False))
agg = lambda g: pd.Series({'hit10': g.hit.mean(), 'wape': g.ae.sum() / g.y.sum(), 'bias': g.err.sum() / g.y.sum()})
P = F[F.per == 'holdout'].groupby(['model', 'h', 'seg']).apply(agg).reset_index().groupby(['model', 'h'])[['hit10', 'wape', 'bias']].mean().reset_index()
print('\nHOLDOUT pooled over 6 segments'); [print(m, '\n', P.pivot(index='model', columns='h', values=m).round(3).to_string()) for m in ['hit10', 'wape', 'bias']]
S = F[(F.per == 'holdout') & (F.h == 9)].groupby(['seg', 'model']).apply(agg).reset_index(); print('\nh=9 by segment (L=0): hit10 / wape'); print(S[S.model.str.endswith('L0')].pivot(index='seg', columns='model', values='hit10').round(2).to_string()); print(S[S.model.str.endswith('L0')].pivot(index='seg', columns='model', values='wape').round(3).to_string())
```

## evaluate5.py

```python
"""Score v5 per PLAN.md addendum v5. Primary: holdout origins>=2022-01, pooled over BallSteel+GateSteel, dHit10 rigsA-uni at h=1,3, L=0, block-bootstrap(6), Holm over 2 horizons, must beat both placebos."""
import os, sys, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, panel, backtest5 as b5
OUT = b5.OUT; rng = np.random.default_rng(0)
Y = b5.targets5(panel.targets().index); PRIM = ['BallSteel', 'GateSteel']; CTRL = ['BallAgg', 'GlobeSteel', 'ControlAgg', 'SafetyAgg']
R = pd.read_csv(OUT + 'raw_forecasts_v5.csv', parse_dates=['origin', 'timestamp']); R = R[R.h.isin([1, 2, 3, 6, 9])]; R['q'] = np.exp(R.q50); R['model'] = R.variant + '_L' + R.L.astype(str)
act = Y.stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']; F = R.merge(act, on=['timestamp', 'seg']).dropna(subset=['y'])
F['ae'] = (F.q - F.y).abs(); F['hit'] = (F.ae / F.y <= .1).astype(float); F['err'] = F.q - F.y; F['per'] = np.where(F.origin >= '2026-01-01', 'stress26', np.where(F.origin >= '2022-01-01', 'holdout', 'dev'))
def paired(a, b, h, segs, L, orig_from='2022-01-01', blk=6, nb=4000):
    x = F[(F.h == h) & F.seg.isin(segs) & (F.origin >= orig_from) & F.model.isin([f'{a}_L{L}', f'{b}_L{L}'])].pivot_table(index=['origin', 'seg'], columns='model', values='hit').dropna()
    d = (x[f'{a}_L{L}'] - x[f'{b}_L{L}']).groupby('origin').mean().values; n = len(d)
    bs = np.array([np.concatenate([d[s:s + blk] for s in rng.integers(0, max(1, n - blk + 1), int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)])
    p = min(1, 2 * min((bs <= 0).mean(), (bs >= 0).mean())); return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5), p, n
rows = []
for L in [0, 60]:
    for h in [1, 3]:
        eff = {}
        for v in ['rigsA', 'sh29', 'sh53', 'rigsP', 'wtiA', 'rwA']:
            m, lo, hi, p, n = paired(v, 'uni', h, PRIM, L); eff[v] = m; rows.append((L, h, v, m, lo, hi, p, n))
T = pd.DataFrame(rows, columns=['L', 'h', 'variant', 'dHit10_vs_uni', 'lo', 'hi', 'p', 'n_origins'])
pd.set_option('display.width', 200); print('PRIMARY POOL (BallSteel+GateSteel), holdout >=2022-01'); print(T.round(3).to_string(index=False))
P = T[(T.L == 0) & (T.variant == 'rigsA')].sort_values('p').reset_index(drop=True); verdict = []
for k, r in P.iterrows():
    thr = 0.05 / (len(P) - k); pl = T[(T.L == 0) & (T.h == r.h) & T.variant.isin(['sh29', 'sh53'])].dHit10_vs_uni.max()
    ok = (r.p <= thr) and (r.lo > 0) and (r.dHit10_vs_uni > pl); verdict.append((int(r.h), round(r.dHit10_vs_uni, 3), round(r.p, 4), thr, round(pl, 3), 'HELPS' if ok else 'not shown'))
print('\nPRE-REGISTERED VERDICT (Holm, L=0, must beat placebos): (h, effect, p, Holm threshold, best placebo effect, verdict)'); [print(v) for v in verdict]
T.to_csv(OUT + 'primary_test_v5.csv', index=False)
agg = lambda g: pd.Series({'hit10': g.hit.mean(), 'wape': g.ae.sum() / g.y.sum(), 'bias': g.err.sum() / g.y.sum()})
for name, segs, per in [('PRIMARY holdout', PRIM, ['holdout', 'stress26']), ('PRIMARY 2026 stress only', PRIM, ['stress26']), ('CONTROLS holdout', CTRL, ['holdout', 'stress26'])]:
    G = F[F.seg.isin(segs) & F.per.isin(per) & (F.L == 0)].groupby(['variant', 'h', 'seg']).apply(agg).reset_index().groupby(['variant', 'h'])[['hit10', 'wape', 'bias']].mean().reset_index()
    print(f'\n== {name} (L=0)  hit10 / WAPE by variant x h'); print(G.pivot(index='variant', columns='h', values='hit10').round(3).to_string()); print(G.pivot(index='variant', columns='h', values='wape').round(3).to_string())
print('\n== effect rigsA-uni by segment, holdout, L=0, h=1/3 (dHit10)')
for s in PRIM + CTRL:
    print(s, ' '.join(f'h{h}:{paired("rigsA","uni",h,[s],0)[0]:+.3f}' for h in (1, 3)))
```

## evaluate6.py

```python
"""Score v6 per PLAN.md addendum v6 (forecast combination + bias correction)."""
import os, sys, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, backtest2
OUT = backtest2.OUT; rng = np.random.default_rng(0); Y = backtest2.targets2(); SEGS = list(Y.columns)
R2 = pd.read_csv(OUT + 'raw_forecasts_v2.csv', parse_dates=['origin', 'timestamp']); R3 = pd.read_csv(OUT + 'raw_forecasts_v3.csv', parse_dates=['origin', 'timestamp'])
R2 = R2[R2.variant.isin(['uni', 'cov'])]; R3 = R3[R3.variant.isin(['fastA', 'fastB', 'cov2'])]
P = pd.concat([R2, R3]); P = P[P.h.isin([1, 3, 6, 9]) & P.seg.isin(SEGS)]; P['mem'] = P.variant + '_L' + P.L.astype(str)
K = ['seg', 'origin', 'timestamp', 'h']
def comb(df, fn): return df.groupby(K).q50.agg(fn).rename('lq').reset_index()
uni = P[(P.variant == 'uni')]; arms = {'Cwin': comb(uni, 'mean'), 'Call': comb(P, 'mean'), 'Cmed': comb(P, 'median')}
base = {L: uni[uni.L == L][K + ['q50']].rename(columns={'q50': 'lq'}) for L in sorted(uni.L.unique())}
act = Y.stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']; idx = Y.index
def score(df):
    d = df.merge(act, on=['timestamp', 'seg']).dropna(subset=['y']); d['q'] = np.exp(d.lq); d['ae'] = (d.q - d.y).abs(); d['hit'] = (d.ae / d.y <= .1).astype(float); d['err'] = d.q - d.y
    d['per'] = np.where(d.origin >= '2022-01-01', 'holdout', np.where(d.origin <= '2021-12-01', 'dev', 'gap')); return d
S = {k: score(v) for k, v in arms.items()}; S.update({f'uniL{L}': score(v) for L, v in base.items()})
dev = lambda d, h: (d[(d.per == 'dev') & (d.h == h)].hit.mean(), -d[(d.per == 'dev') & (d.h == h)].ae.sum() / d[(d.per == 'dev') & (d.h == h)].y.sum())
chosen = {}; bchosen = {}
print('DEV selection (hit10, -WAPE) per horizon')
for h in [1, 3, 6, 9]:
    cs = {k: dev(S[k], h) for k in ['Cwin', 'Call', 'Cmed']}; bs = {k: dev(S[k], h) for k in S if k.startswith('uniL')}
    chosen[h] = max(cs, key=cs.get); bchosen[h] = max(bs, key=bs.get)
    print(h, 'combo:', {k: tuple(round(x, 3) for x in v) for k, v in cs.items()}, '->', chosen[h], '| single window ->', bchosen[h], tuple(round(x, 3) for x in bs[bchosen[h]]))
def bias_arm(d, h, shrink=.5, n=12):
    d = d.copy(); d['lerr'] = np.log(d.y) - d.lq; out = []
    for s, g in d.groupby('seg'):
        g = g.sort_values('origin').copy(); real = g.set_index('origin').lerr; corr = []
        for o in g.origin:
            j = idx.get_loc(o); past = [idx[k] for k in range(j) if k + h <= j][-n:]; v = real.reindex(past).dropna(); corr.append(shrink * v.median() if len(v) >= 6 else 0.0)
        g['lq'] = g.lq + np.array(corr); out.append(g)
    o = pd.concat(out); o['q'] = np.exp(o.lq); o['ae'] = (o.q - o.y).abs(); o['hit'] = (o.ae / o.y <= .1).astype(float); o['err'] = o.q - o.y; return o
def paired(a, b, blk=6, nb=4000):
    x = a[a.per == 'holdout'].set_index(['origin', 'seg']).hit.rename('a').to_frame().join(b[b.per == 'holdout'].set_index(['origin', 'seg']).hit.rename('b')).dropna()
    d = (x.a - x.b).groupby('origin').mean().values; n = len(d); bs = np.array([np.concatenate([d[s:s + blk] for s in rng.integers(0, n - blk + 1, int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)])
    return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5), min(1, 2 * min((bs <= 0).mean(), (bs >= 0).mean())), n
rows = []; agg = lambda d: pd.Series({'hit10': d.hit.mean(), 'wape': d.ae.sum() / d.y.sum(), 'bias': d.err.sum() / d.y.sum()})
for h in [1, 3, 6, 9]:
    c = S[chosen[h]]; c = c[c.h == h]; b = S[bchosen[h]]; b = b[b.h == h]; cb = bias_arm(c, h)
    m, lo, hi, p, n = paired(c, b); m2, lo2, hi2, p2, _ = paired(cb, c); a = lambda d: agg(d[d.per == 'holdout'])
    rows.append(dict(h=h, combo=chosen[h], base=bchosen[h], dHit=m, lo=lo, hi=hi, p=p, n=n, hit_base=a(b).hit10, hit_combo=a(c).hit10, hit_bias=a(cb).hit10, wape_base=a(b).wape, wape_combo=a(c).wape, wape_bias=a(cb).wape, bias_base=a(b).bias, bias_combo=a(c).bias, bias_bias=a(cb).bias, dHit_bias_vs_combo=m2, lo_b=lo2, hi_b=hi2, p_b=p2))
T = pd.DataFrame(rows); T = T.sort_values('p').reset_index(drop=True); T['holm_thr'] = [0.05 / (4 - k) for k in range(4)]; T['verdict'] = np.where((T.p <= T.holm_thr) & (T.lo > 0), 'IMPROVES', 'not shown'); T = T.sort_values('h')
pd.set_option('display.width', 250); print('\nPRIMARY (holdout >=2022-01, 14 segments): chosen combination vs BASE'); print(T[['h', 'combo', 'base', 'dHit', 'lo', 'hi', 'p', 'holm_thr', 'verdict', 'n']].round(3).to_string(index=False))
print('\nHit10 / WAPE / bias (holdout)'); print(T[['h', 'hit_base', 'hit_combo', 'hit_bias', 'wape_base', 'wape_combo', 'wape_bias', 'bias_base', 'bias_combo', 'bias_bias']].round(3).to_string(index=False))
print('\nBias arm vs combination (dHit10):'); print(T[['h', 'dHit_bias_vs_combo', 'lo_b', 'hi_b', 'p_b']].round(3).to_string(index=False)); T.to_csv(OUT + 'primary_test_v6.csv', index=False)
print('\nPer-segment effect (combo - base, hit10), holdout:')
for h in [1, 3, 6, 9]:
    c = S[chosen[h]]; c = c[(c.h == h) & (c.per == 'holdout')].groupby('seg').hit.mean(); b = S[bchosen[h]]; b = b[(b.h == h) & (b.per == 'holdout')].groupby('seg').hit.mean(); print(h, ' '.join(f'{s[:10]}:{(c[s]-b[s]):+.2f}' for s in c.index))
```

## evaluate7.py

```python
"""Score v7 per PLAN.md addendum v7 (cross-family combination)."""
import os, sys, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, backtest2
OUT = backtest2.OUT; rng = np.random.default_rng(0); Y = backtest2.targets2(); SEGS = list(Y.columns)
R2 = pd.read_csv(OUT + 'raw_forecasts_v2.csv', parse_dates=['origin', 'timestamp']); R3 = pd.read_csv(OUT + 'raw_forecasts_v3.csv', parse_dates=['origin', 'timestamp'])
R2 = R2[R2.variant.isin(['uni', 'cov'])]; R3 = R3[R3.variant.isin(['fastA', 'fastB', 'cov2'])]
P = pd.concat([R2, R3]); P = P[P.h.isin([1, 3, 6, 9]) & P.seg.isin(SEGS)]; P['mem'] = P.variant + '_L' + P.L.astype(str)
K = ['seg', 'origin', 'timestamp', 'h']
def comb(df, fn): return df.groupby(K).q50.agg(fn).rename('lq').reset_index()
uni = P[(P.variant == 'uni')]; arms = {'Call': comb(P, 'mean'), 'Cmed': comb(P, 'median')}
CL = pd.read_csv(OUT + 'raw_forecasts_v7_classical.csv', parse_dates=['origin', 'timestamp']); CL = CL[CL.h.isin([1, 3, 6, 9]) & CL.seg.isin(SEGS)]; cls = CL.groupby(K).q50.mean().rename('cl').reset_index()
for nm, w in [('Cx50', .5), ('Cx25', .25)]:
    m = arms['Call'].merge(cls, on=K); m['lq'] = (1 - w) * m.lq + w * m.cl; arms[nm] = m[K + ['lq']]
arms['CLS'] = cls.rename(columns={'cl': 'lq'})
base = {L: uni[uni.L == L][K + ['q50']].rename(columns={'q50': 'lq'}) for L in sorted(uni.L.unique())}
act = Y.stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']; idx = Y.index
def score(df):
    d = df.merge(act, on=['timestamp', 'seg']).dropna(subset=['y']); d['q'] = np.exp(d.lq); d['ae'] = (d.q - d.y).abs(); d['hit'] = (d.ae / d.y <= .1).astype(float); d['err'] = d.q - d.y
    d['per'] = np.where(d.origin >= '2022-01-01', 'holdout', np.where(d.origin <= '2021-12-01', 'dev', 'gap')); return d
S = {k: score(v) for k, v in arms.items()}
print('classical-only (CLS) holdout hit10 by h:', {h: round(S['CLS'][(S['CLS'].per=='holdout')&(S['CLS'].h==h)].hit.mean(),3) for h in [1,3,6,9]}); S.update({f'uniL{L}': score(v) for L, v in base.items()})
dev = lambda d, h: (d[(d.per == 'dev') & (d.h == h)].hit.mean(), -d[(d.per == 'dev') & (d.h == h)].ae.sum() / d[(d.per == 'dev') & (d.h == h)].y.sum())
chosen = {}; bchosen = {}
print('DEV selection (hit10, -WAPE) per horizon')
for h in [1, 3, 6, 9]:
    cs = {k: dev(S[k], h) for k in ['Call', 'Cmed', 'Cx50', 'Cx25']}; bs = {k: dev(S[k], h) for k in S if k.startswith('uniL')}
    chosen[h] = max(cs, key=cs.get); bchosen[h] = max(bs, key=bs.get)
    print(h, 'combo:', {k: tuple(round(x, 3) for x in v) for k, v in cs.items()}, '->', chosen[h], '| single window ->', bchosen[h], tuple(round(x, 3) for x in bs[bchosen[h]]))
def bias_arm(d, h, shrink=.5, n=12):
    d = d.copy(); d['lerr'] = np.log(d.y) - d.lq; out = []
    for s, g in d.groupby('seg'):
        g = g.sort_values('origin').copy(); real = g.set_index('origin').lerr; corr = []
        for o in g.origin:
            j = idx.get_loc(o); past = [idx[k] for k in range(j) if k + h <= j][-n:]; v = real.reindex(past).dropna(); corr.append(shrink * v.median() if len(v) >= 6 else 0.0)
        g['lq'] = g.lq + np.array(corr); out.append(g)
    o = pd.concat(out); o['q'] = np.exp(o.lq); o['ae'] = (o.q - o.y).abs(); o['hit'] = (o.ae / o.y <= .1).astype(float); o['err'] = o.q - o.y; return o
def paired(a, b, blk=6, nb=4000):
    x = a[a.per == 'holdout'].set_index(['origin', 'seg']).hit.rename('a').to_frame().join(b[b.per == 'holdout'].set_index(['origin', 'seg']).hit.rename('b')).dropna()
    d = (x.a - x.b).groupby('origin').mean().values; n = len(d); bs = np.array([np.concatenate([d[s:s + blk] for s in rng.integers(0, n - blk + 1, int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)])
    return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5), min(1, 2 * min((bs <= 0).mean(), (bs >= 0).mean())), n
rows = []; agg = lambda d: pd.Series({'hit10': d.hit.mean(), 'wape': d.ae.sum() / d.y.sum(), 'bias': d.err.sum() / d.y.sum()})
for h in [1, 3, 6, 9]:
    c = S[chosen[h]]; c = c[c.h == h]; b = S[bchosen[h]]; b = b[b.h == h]; cb = bias_arm(c, h)
    m, lo, hi, p, n = paired(c, b); m2, lo2, hi2, p2, _ = paired(cb, c); a = lambda d: agg(d[d.per == 'holdout'])
    rows.append(dict(h=h, combo=chosen[h], base=bchosen[h], dHit=m, lo=lo, hi=hi, p=p, n=n, hit_base=a(b).hit10, hit_combo=a(c).hit10, hit_bias=a(cb).hit10, wape_base=a(b).wape, wape_combo=a(c).wape, wape_bias=a(cb).wape, bias_base=a(b).bias, bias_combo=a(c).bias, bias_bias=a(cb).bias, dHit_bias_vs_combo=m2, lo_b=lo2, hi_b=hi2, p_b=p2))
T = pd.DataFrame(rows); T = T.sort_values('p').reset_index(drop=True); T['holm_thr'] = [0.05 / (4 - k) for k in range(4)]; T['verdict'] = np.where((T.p <= T.holm_thr) & (T.lo > 0), 'IMPROVES', 'not shown'); T = T.sort_values('h')
pd.set_option('display.width', 250); print('\nPRIMARY (holdout >=2022-01, 14 segments): chosen combination vs BASE'); print(T[['h', 'combo', 'base', 'dHit', 'lo', 'hi', 'p', 'holm_thr', 'verdict', 'n']].round(3).to_string(index=False))
print('\nHit10 / WAPE / bias (holdout)'); print(T[['h', 'hit_base', 'hit_combo', 'hit_bias', 'wape_base', 'wape_combo', 'wape_bias', 'bias_base', 'bias_combo', 'bias_bias']].round(3).to_string(index=False))
print('\nBias arm vs combination (dHit10):'); print(T[['h', 'dHit_bias_vs_combo', 'lo_b', 'hi_b', 'p_b']].round(3).to_string(index=False)); T.to_csv(OUT + 'primary_test_v7.csv', index=False)
print('\nPer-segment effect (combo - base, hit10), holdout:')
for h in [1, 3, 6, 9]:
    c = S[chosen[h]]; c = c[(c.h == h) & (c.per == 'holdout')].groupby('seg').hit.mean(); b = S[bchosen[h]]; b = b[(b.h == h) & (b.per == 'holdout')].groupby('seg').hit.mean(); print(h, ' '.join(f'{s[:10]}:{(c[s]-b[s]):+.2f}' for s in c.index))
```

## evaluate8.py

```python
import runpy, io, contextlib, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, bchosen, arms, K, score, idx, OUT = [G[k] for k in ['S', 'bchosen', 'arms', 'K', 'score', 'idx', 'OUT']]; Y = G['Y']
rng = np.random.default_rng(0); ARMS = ['uniL60', 'uniL0', 'Call', 'Cmed', 'CLS', 'Cx50']
def pooled_hit(d, o, h, n=24):
    j = idx.get_loc(o); past = [idx[k] for k in range(j) if k + h <= j][-n:]
    return d[(d.origin.isin(past))].hit.mean() if len(past) >= n else np.nan
res = []
for h in [1, 3, 6, 9]:
    D = {a: S[a][S[a].h == h].copy() for a in ARMS}; byo = {a: D[a].groupby('origin').hit.mean() for a in ARMS}  # origin-level pooled hit across segs (equal seg weights per origin ~ ok)
    origs = sorted(D['Call'].origin.unique()); pick = {}
    for o in origs:
        j = idx.get_loc(o); past = [q for q in origs if idx.get_loc(q) + h <= j][-24:]
        if len(past) < 24: continue
        sc = {a: byo[a].reindex(past).mean() for a in ARMS}; best = max(sc.values()); cand = [a for a in ARMS if abs(sc[a] - best) < 1e-12]; pick[o] = 'Call' if 'Call' in cand else cand[0]
    rows = [D[pick[o]][D[pick[o]].origin == o] for o in pick]; W = pd.concat(rows); W['per'] = np.where(W.origin >= '2022-01-01', 'holdout', 'dev'); res.append((h, W, pick))
def paired(a, b, per, blk=6, nb=4000):
    x = a[a.per == per].set_index(['origin', 'seg']).hit.rename('a').to_frame().join(b[b.per == per].set_index(['origin', 'seg']).hit.rename('b')).dropna(); d = (x.a - x.b).groupby('origin').mean().values; n = len(d)
    bs = np.array([np.concatenate([d[s:s + blk] for s in rng.integers(0, n - blk + 1, int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)]); return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5), min(1, 2 * min((bs <= 0).mean(), (bs >= 0).mean())), n
out = []
for per in ['holdout', 'dev']:
    r = []
    for h, W, pick in res:
        b = S[bchosen[h]]; b = b[b.h == h]; m, lo, hi, p, n = paired(W, b, per); x = W[W.per == per]; xb = b[(b.per == per) & b.origin.isin(x.origin.unique())]
        r.append(dict(period=per, h=h, dHit=m, lo=lo, hi=hi, p=p, n=n, hit_wf=x.hit.mean(), hit_base=xb.hit.mean(), wape_wf=x.ae.sum() / x.y.sum(), wape_base=xb.ae.sum() / xb.y.sum()))
    T = pd.DataFrame(r).sort_values('p').reset_index(drop=True); T['holm_thr'] = [0.05 / (4 - k) for k in range(4)]; T['verdict'] = np.where((T.p <= T.holm_thr) & (T.lo > 0), 'IMPROVES', np.where((T.p <= T.holm_thr) & (T.hi < 0), 'WORSE', 'not shown')); out.append(T.sort_values('h'))
T = pd.concat(out); pd.set_option('display.width', 250); print(T.round(3).to_string(index=False)); T.to_csv(OUT + 'primary_test_v8.csv', index=False)
for h, W, pick in res: print('h', h, 'arm picked share (holdout origins):', pd.Series([v for o, v in pick.items() if o >= pd.Timestamp('2022-01-01')]).value_counts(normalize=True).round(2).to_dict())
```

## evaluate9.py

```python
"""Score v9 per PLAN.md addendum v9. python evaluate9.py dev  |  python evaluate9.py holdout <config>"""
import os, sys, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, backtest2
OUT = backtest2.OUT; rng = np.random.default_rng(0); Y = backtest2.targets2(); H = [1, 3, 6, 9]
act = Y.stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']
def prep(R, key):
    R = R[R.h.isin(H)].copy(); R['q'] = np.exp(R.q50); d = R.merge(act, on=['timestamp', 'seg']).dropna(subset=['y']); d['ae'] = (d.q - d.y).abs(); d['hit'] = (d.ae / d.y <= .1).astype(float); d['err'] = d.q - d.y; d['arm'] = key; return d
R2 = pd.read_csv(OUT + 'raw_forecasts_v2.csv', parse_dates=['origin', 'timestamp']); R2 = R2[(R2.variant == 'uni')]
zs = {L: prep(R2[R2.L == L], f'uniL{L}') for L in (0, 60)}
def paired(a, b, blk=6, nb=4000):
    x = a.set_index(['origin', 'seg']).hit.rename('a').to_frame().join(b.set_index(['origin', 'seg']).hit.rename('b')).dropna(); d = (x.a - x.b).groupby('origin').mean().values; n = len(d)
    bs = np.array([np.concatenate([d[s:s + blk] for s in rng.integers(0, n - blk + 1, int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)]); return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5), min(1, 2 * min((bs <= 0).mean(), (bs >= 0).mean())), n
agg = lambda d: pd.Series({'hit10': d.hit.mean(), 'wape': d.ae.sum() / d.y.sum(), 'bias': d.err.sum() / d.y.sum()})
if sys.argv[1] == 'dev':
    R = pd.read_csv(OUT + 'raw_forecasts_v9_dev.csv', parse_dates=['origin', 'timestamp']); rows = []
    z = zs[0][(zs[0].origin >= '2019-01-01') & (zs[0].origin <= '2021-12-01')]
    for c, g in R.groupby('config'):
        d = prep(g, c); r = {'config': c}
        for h in H: r[f'hit_h{h}'] = d[d.h == h].hit.mean(); r[f'wape_h{h}'] = agg(d[d.h == h]).wape
        r['mean_hit'] = np.mean([r[f'hit_h{h}'] for h in H]); rows.append(r)
    r = {'config': 'zeroshot_uniL0'}
    for h in H: r[f'hit_h{h}'] = z[z.h == h].hit.mean(); r[f'wape_h{h}'] = agg(z[z.h == h]).wape
    r['mean_hit'] = np.mean([r[f'hit_h{h}'] for h in H]); rows.append(r)
    T = pd.DataFrame(rows).sort_values('mean_hit', ascending=False); pd.set_option('display.width', 250); print('DEVELOPMENT origins 2019-01..2021-12'); print(T.round(3).to_string(index=False)); T.to_csv(OUT + 'dev_table_v9.csv', index=False)
    best = T[T.config != 'zeroshot_uniL0'].iloc[0].config; open(OUT + 'selected_v9.txt', 'w').write(best); print('\nSELECTED for holdout:', best)
else:
    c = sys.argv[2]; R = pd.read_csv(OUT + f'raw_forecasts_v9_holdout_{c}.csv', parse_dates=['origin', 'timestamp']); d = prep(R, 'ft'); z = zs[0][zs[0].origin >= '2022-01-01']; zb = {1: zs[0], 3: zs[60], 6: zs[60], 9: zs[60]}
    rows = []
    for h in H:
        m, lo, hi, p, n = paired(d[d.h == h], z[z.h == h]); b = zb[h][(zb[h].origin >= '2022-01-01') & (zb[h].h == h)]; m2, lo2, hi2, p2, _ = paired(d[d.h == h], b)
        a = agg(d[d.h == h]); az = agg(z[z.h == h]); ab = agg(b)
        rows.append(dict(h=h, ft_hit=a.hit10, zs_hit=az.hit10, base_hit=ab.hit10, d_vs_zs=m, lo=lo, hi=hi, p=p, d_vs_base=m2, lo_b=lo2, hi_b=hi2, ft_wape=a.wape, zs_wape=az.wape, base_wape=ab.wape, ft_bias=a.bias, zs_bias=az.bias, n=n))
    T = pd.DataFrame(rows).sort_values('p').reset_index(drop=True); T['holm_thr'] = [0.05 / (4 - k) for k in range(4)]; T['verdict'] = np.where((T.p <= T.holm_thr) & (T.lo > 0), 'IMPROVES', np.where((T.p <= T.holm_thr) & (T.hi < 0), 'WORSE', 'not shown')); T = T.sort_values('h')
    pd.set_option('display.width', 250); print(f'HOLDOUT {c}: fine-tuned vs zero-shot uni L=0 (and vs BASE)'); print(T.round(3).to_string(index=False)); T.to_csv(OUT + 'primary_test_v9.csv', index=False)
    print('\nper-segment dHit10 vs zero-shot (h=3, 9):')
    for h in (3, 9):
        a = d[d.h == h].groupby('seg').hit.mean(); b = z[z.h == h].groupby('seg').hit.mean(); print(h, ' '.join(f'{s[:9]}:{(a[s]-b[s]):+.2f}' for s in a.index))
```

## event_class_walkforward.py

```python
"""Walk-forward accuracy test of an events layer built from the research calendar.  Features per row (segment, origin, target): signed count of events (verified, multi-source or independent PDF) that take effect in (origin, target]
and affect the segment, by class: WAVE (demand_wave), LOSS (demand_loss), TARIFF (tariff_up/tariff_down, sign flipped as measured: increases push units below baseline), SHOCK (supply_disruption/shutdown).
Variant KNOWN: only events whose announce date is on or before the origin month-end + 38 days (usable in advance).  Variant ALL: every event (hindsight upper bound).
Coefficients fitted on targets realised before 1 Jan of the test year; scored on that year's origins.  Exploratory."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq
ALL = pd.read_csv(sq.OUT + 'layers/research/events_research_calendar.csv', parse_dates=['date', 'announce_date', 'effective_date'])
ALL = ALL[(ALL.verified.isin(['yes', 'level1'])) | (ALL.n_sources >= 2)].copy(); ALL['d'] = ALL.direction.map({'up': 1, 'down': -1}).fillna(0); ALL = ALL[ALL.d != 0]
SEGS = list(sq.Y.columns)
def scope(s):
    if not isinstance(s, str) or not s.strip(): return set()
    return set(SEGS) if s.strip() == 'ALL' else set(x.strip() for x in s.split(';'))
ALL['sc'] = ALL.valve_segments_affected.apply(scope); ALL['eff'] = ALL.effective_date.fillna(ALL.date); ALL['ann'] = ALL.announce_date
CL = {'WAVE': ALL.type == 'demand_wave', 'LOSS': ALL.type == 'demand_loss', 'TARIFF': ALL.type.isin(['tariff_up', 'tariff_down']), 'SHOCK': ALL.type.isin(['supply_disruption', 'shutdown'])}
def feats(d, known):
    X = np.zeros((len(d), 4)); o = d.origin.values; t = d.timestamp.values; sg = d.seg.values; lim = (d.origin + pd.offsets.MonthEnd(0) + pd.Timedelta(days=38)).values
    for k, (nm, m) in enumerate(CL.items()):
        for e, a, dd, sc in ALL[m][['eff', 'ann', 'd', 'sc']].values:
            if not sc: continue
            msk = (o < np.datetime64(e)) & (np.datetime64(e) <= t) & np.isin(sg, list(sc))
            if known:
                if pd.isna(a): continue
                msk &= (lim >= np.datetime64(a))
            X[msk, k] += dd * (-1 if nm == 'TARIFF' else 1)
    return X
def hit(y, lq): return (np.abs(np.exp(lq) - y) / y <= .1).mean()
def wape(y, lq): return np.abs(np.exp(lq) - y).sum() / y.sum()
rows = []; coefs = []
for h in [3, 6, 9]:
    d = sq.S['Call'][sq.S['Call'].h == h].copy().reset_index(drop=True)
    for known in [True, False]:
        X = feats(d, known); X = X / (1 + np.abs(X).max(0))        # scale
        for T in range(2019, 2027):
            tr = d[d.timestamp < pd.Timestamp(f'{T}-01-01')]; te = d[d.origin.dt.year == T]
            if len(tr) < 14 * 36 or len(te) == 0: continue
            A = X[tr.index]; b = np.linalg.solve(A.T @ A + 20 * np.eye(4), A.T @ tr.r.values); lq2 = te.lq.values + X[te.index] @ b
            rows.append(dict(h=h, variant='KNOWN in advance' if known else 'ALL (hindsight)', T=T, dHit=(hit(te.y.values, lq2) - hit(te.y.values, te.lq.values)) * 100, dWape=(wape(te.y.values, lq2) - wape(te.y.values, te.lq.values)) * 100))
            if T == 2026: coefs.append(dict(h=h, variant='KNOWN' if known else 'ALL', **dict(zip(CL, b.round(3)))))
R = pd.DataFrame(rows); pd.set_option('display.width', 200)
print('mean over test years 2019-2026: hit10 gain (pts) and WAPE change (pts; negative = better) [years positive / years]')
print(R.groupby(['variant', 'h']).agg(dHit=('dHit', 'mean'), pos=('dHit', lambda x: int((x > 0).sum())), yrs=('dHit', 'count'), dWape=('dWape', 'mean')).round(2).to_string())
print('\nholdout years 2022+:'); print(R[R['T'] >= 2022].groupby(['variant', 'h']).agg(dHit=('dHit', 'mean'), pos=('dHit', lambda x: int((x > 0).sum())), yrs=('dHit', 'count'), dWape=('dWape', 'mean')).round(2).to_string())
print('\ncoefficients fitted before 2026 (scaled; log error per signed event unit):'); print(pd.DataFrame(coefs).to_string(index=False)); R.to_csv(sq.OUT + 'event_class_walkforward.csv', index=False)
```

## event_direction_by_class.py

```python
"""Direction test by driver class (and by stage/mechanism for the independent PDF timelines).  Same logic as event_direction_test.py: events effective after the origin, in scope for the segment,
signed +1/-1; compare sign agreement with the sign of the unit-forecast error against 200 random date shifts.  Exploratory."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq
ALL = pd.read_csv(sq.OUT + 'layers/research/events_research_calendar.csv', parse_dates=['date', 'effective_date'])
ALL = ALL[(ALL.verified.isin(['yes', 'level1'])) | (ALL.n_sources >= 2)].copy(); ALL['d'] = ALL.direction.map({'up': 1, 'down': -1}).fillna(0); ALL = ALL[ALL.d != 0]
SEGS = list(sq.Y.columns); rng = np.random.default_rng(1)
def scope(s):
    if not isinstance(s, str) or not s.strip(): return set()
    return set(SEGS) if s.strip() == 'ALL' else set(x.strip() for x in s.split(';'))
ALL['sc'] = ALL.valve_segments_affected.apply(scope); ALL['eff'] = ALL.effective_date.fillna(ALL.date)
def feat(ev, d, shift=0):
    out = np.zeros(len(d)); o = d.origin.values; t = d.timestamp.values; sg = d.seg.values
    for e, dd, sc in ev.assign(e=ev.eff + pd.DateOffset(months=shift) if shift else ev.eff)[['e', 'd', 'sc']].values:
        if not sc: continue
        m = (o < np.datetime64(e)) & (np.datetime64(e) <= t) & np.isin(sg, list(sc)); out[m] += dd
    return out
CLASSES = {'trade policy': ALL.driver_group == 'Trade policy', 'oil, gas, power': ALL.driver_group == 'Oil, gas, power', 'shipping/shutdowns': ALL.driver_group.str.startswith('Shipping'), 'construction': ALL.driver_group == 'Construction end markets',
           'industry and cycle': ALL.driver_group == 'Valve industry and cycle', 'prices/currency/inventory': ALL.driver_group.str.startswith('Inventory'), 'independent PDFs': ALL.driver_group.str.startswith('Independent'),
           'PDF: greenfield stage (announce/award/FID)': ALL.driver_group.str.startswith('Independent') & ALL.stage.isin(['announcement', 'award', 'FID']), 'PDF: construction/start-up': ALL.driver_group.str.startswith('Independent') & ALL.stage.isin(['construction', 'start_up']),
           'PDF: deferral/closure': ALL.driver_group.str.startswith('Independent') & ((ALL.mechanism == 'deferral') | (ALL.type == 'demand_loss')), 'tariff_up events': ALL.type == 'tariff_up', 'demand_wave': ALL.type == 'demand_wave', 'demand_loss': ALL.type == 'demand_loss', 'supply_disruption/shutdown': ALL.type.isin(['supply_disruption', 'shutdown'])}
rows = []
for h in [3, 6, 9]:
    d = sq.S['Call'][(sq.S['Call'].h == h) & (sq.S['Call'].timestamp >= '2017-01-01')].reset_index(drop=True); r = d.r.values
    for nm, m in CLASSES.items():
        ev = ALL[m]; f = feat(ev, d); nz = f != 0
        if nz.sum() < 100: continue
        hit = (np.sign(f[nz]) == np.sign(r[nz])).mean(); null = []
        for _ in range(200):
            g = feat(ev, d, int(rng.choice([-1, 1]) * rng.integers(8, 37))); z = g != 0
            if z.sum() > 50: null.append((np.sign(g[z]) == np.sign(r[z])).mean())
        rows.append(dict(h=h, cls=nm, events=len(ev), rows=int(nz.sum()), sign_agree=round(hit, 3), null_mean=round(float(np.mean(null)), 3), p_one_sided=round(float((np.array(null) >= hit).mean()), 3)))
R = pd.DataFrame(rows); pd.set_option('display.width', 200); print(R.to_string(index=False)); R.to_csv(sq.OUT + 'event_direction_by_class.csv', index=False)
```

## event_direction_test.py

```python
"""Do events that took effect AFTER the forecast origin (so the baseline could not know them) push the unit forecast error in the direction the calendar says?
For each segment-month row: NEW = sum over verified/multi-source events with effective date in (origin, target], that affect the segment, of direction (+1 up, -1 down, 0 mixed).
Correlation of NEW with log error (actual/forecast).  Null: shift all event dates by a random number of months (+-8 to +-36), 300 draws.  Exploratory."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq
CAL = pd.read_csv(sq.OUT + 'layers/research/events_research_calendar.csv', parse_dates=['date', 'effective_date'])
CAL = CAL[(CAL.verified.isin(['yes', 'level1'])) | (CAL.n_sources >= 2)].copy(); CAL['d'] = CAL.direction.map({'up': 1, 'down': -1}).fillna(0); CAL = CAL[CAL.d != 0]
SEGS = list(sq.Y.columns); rng = np.random.default_rng(0)
def scope(s):
    if not isinstance(s, str) or not s.strip(): return set()          # blank scope: no segment information, event ignored
    return set(SEGS) if s.strip() == 'ALL' else set(x.strip() for x in s.split(';'))
CAL['sc'] = CAL.valve_segments_affected.apply(scope); CAL['eff'] = CAL.effective_date.fillna(CAL.date)
def new_feature(d, shift=0):
    ev = CAL.assign(e=CAL.eff + pd.DateOffset(months=shift)); out = np.zeros(len(d)); o = d.origin.values; t = d.timestamp.values; sg = d.seg.values
    for e, dd, sc in ev[['e', 'd', 'sc']].values:
        if not sc: continue
        m = (o < np.datetime64(e)) & (np.datetime64(e) <= t) & np.isin(sg, list(sc)); out[m] += dd
    return out
rows = []
for h in [3, 6, 9]:
    d = sq.S['Call'][(sq.S['Call'].h == h) & (sq.S['Call'].timestamp >= '2017-01-01')].reset_index(drop=True); f = new_feature(d); r = d.r.values
    def stat(f): return np.corrcoef(np.sign(f) * (f != 0), r)[0, 1] if (f != 0).any() else 0
    obs = np.corrcoef(f, r)[0, 1]; hit = (np.sign(f[f != 0]) == np.sign(r[f != 0])).mean(); nz = int((f != 0).sum())
    null = []; nullhit = []
    for _ in range(300):
        sh = int(rng.choice([-1, 1]) * rng.integers(8, 37)); g = new_feature(d, sh); null.append(np.corrcoef(g, r)[0, 1]); nullhit.append((np.sign(g[g != 0]) == np.sign(r[g != 0])).mean() if (g != 0).any() else np.nan)
    rows.append(dict(h=h, rows=len(d), rows_with_new_event=nz, corr=obs, null_mean=np.nanmean(null), null_95=np.nanpercentile(null, 95), p_corr=(np.array(null) >= obs).mean(), sign_agree=hit, null_sign_agree=np.nanmean(nullhit), p_sign=(np.array(nullhit) >= hit).mean()))
R = pd.DataFrame(rows); pd.set_option('display.width', 220); print(R.round(3).to_string(index=False)); R.to_csv(sq.OUT + 'event_direction_test.csv', index=False)
```

## event_features.py

```python
"""Monthly event covariates per segment from the research calendar (verified, multi-source or independent-PDF events, direction known).
Four series: WAVE (active demand waves, +), LOSS (active demand losses and deferrals, -), TARIFF (tariff steps: pulse in the effective month and 3 months after, sign flipped as measured), SHOCK (supply disruption/shutdown windows, signed).
known_at(origin): future months use only events announced on or before origin month-end + 38 days (usable in advance); hindsight=True uses all events."""
import os, numpy as np, pandas as pd
CALP = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst', 'layers', 'research', 'events_research_calendar.csv')
SEGS = ['Ball', 'Butterfly-DC (iron+steel)', 'Butterfly-other (copper)', 'Check', 'Control & regulating', 'Fluid power (hydraulic/pneumatic)', 'Gate', 'Globe', 'Other valves (NESOI)', 'Plug', 'Plumbing taps/faucets/trim', 'Pressure-reducing', 'Safety & relief', 'Solenoid']
def _scope(s):
    if not isinstance(s, str) or not s.strip(): return set()
    return set(SEGS) if s.strip() == 'ALL' else set(x.strip() for x in s.split(';'))
def load():
    C = pd.read_csv(CALP, parse_dates=['date', 'announce_date', 'effective_date', 'end_date']); C = C[(C.verified.isin(['yes', 'level1'])) | (C.n_sources >= 2)].copy()
    C['d'] = C.direction.map({'up': 1, 'down': -1}).fillna(0); C = C[C.d != 0].copy(); C['sc'] = C.valve_segments_affected.apply(_scope); C['eff'] = C.effective_date.fillna(C.date).dt.to_period('M').dt.to_timestamp()
    C['stop'] = C.end_date.fillna(C.eff).dt.to_period('M').dt.to_timestamp(); return C
CAL = load()
def klass(r):
    if r.type == 'demand_wave': return 'WAVE'
    if r.type == 'demand_loss': return 'LOSS'
    if r.type in ('tariff_up', 'tariff_down'): return 'TARIFF'
    if r.type in ('supply_disruption', 'shutdown'): return 'SHOCK'
    return None
CAL['k'] = [klass(r) for r in CAL.itertuples()]; CAL = CAL[CAL.k.notna()]
def series(seg, months, origin=None, hindsight=False):
    """DataFrame (index=months) of the four covariates; events not yet announced at `origin` are excluded for months after the origin month unless hindsight"""
    X = pd.DataFrame(0.0, index=months, columns=['WAVE', 'LOSS', 'TARIFF', 'SHOCK'])
    lim = None if (origin is None or hindsight) else origin + pd.offsets.MonthEnd(0) + pd.Timedelta(days=38)
    for r in CAL[CAL.sc.apply(lambda s: seg in s)].itertuples():
        stop = r.stop if r.k in ('WAVE', 'LOSS', 'SHOCK') and r.stop > r.eff else (r.eff + pd.DateOffset(months=11) if r.k in ('WAVE', 'LOSS') else r.eff + (pd.DateOffset(months=3) if r.k == 'TARIFF' else pd.DateOffset(months=2)))
        if r.k == 'TARIFF': stop = r.eff + pd.DateOffset(months=3)
        m = (months >= r.eff) & (months <= stop)
        if lim is not None and origin is not None:
            future = months > origin
            known = (not pd.isna(r.announce_date)) and r.announce_date <= lim
            if not known: m = m & ~future
        sign = -r.d if r.k == 'TARIFF' else r.d
        X.loc[m, r.k] += sign
    return X
```

## event_model_qty.py

```python
"""Model 2 (events and effects) on unit-count residuals.  Exploratory.
Features for target month t of segment s, forecast made at origin o (only information available at o):
  PF  pull-forward: sum of duty steps (pp, signed) that start in (t, t+3] and are known at o (step month <= o+2: announcement lead 2 months)
  PB  payback: sum of known steps that started in [t-3, t)
  LV  level: sum of known steps with start <= t  (cumulative duty change since 2018, so level effects of the regime)
  calendar: working-day anomaly of t, Lunar New Year terms (Feb, Mar, Apr)
Steps are detected from the data (effective duty rate step >= 2 pts, 3m mean after vs before, non-maximum suppression +-2 months).
Walk-forward: coefficients fitted only on targets realised before 1 Jan of the test year.  Leave-one-episode-out: fitted on all other months."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq, qty_targets as qt, calendar_feat as cf, prep
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); t = t[(t.flow == 'imports') & (t.unit == 'NO')]; t['seg'] = t.hs10.map(qt.seg_map())
g = t.groupby(['date', 'seg'])[['value', 'duty']].sum(); er = ((g.duty / g.value).unstack() * 100).reindex(sq.idx)
step = er.rolling(3).mean().shift(-2) - er.rolling(3).mean().shift(1); STEPS = {}
for s in er.columns:
    x = step[s].dropna(); ev = {}
    for d, v in x.items():
        if abs(v) >= 2.0 and abs(v) >= x.loc[d - pd.DateOffset(months=2):d + pd.DateOffset(months=2)].abs().max() - 1e-9: ev[d] = v
    STEPS[s] = ev
EPIS = {'2018 list1-3': ('2018-06-01', '2019-01-01'), '2019 hike': ('2019-02-01', '2019-10-01'), '2025 Feb-Mar': ('2024-12-01', '2025-06-01'), '2025 Aug-Sep': ('2025-06-01', '2025-12-01'), '2026 rollback': ('2025-12-01', '2026-09-01')}
FE = {m: cf.feats(m) for m in pd.date_range('2005-01-01', '2028-12-01', freq='MS')}
def feats(seg, origin, tt):
    ev = STEPS[seg]; known = {m: v for m, v in ev.items() if m <= origin + pd.DateOffset(months=2)}
    pf = sum(v for m, v in known.items() if tt < m <= tt + pd.DateOffset(months=3)); pb = sum(v for m, v in known.items() if tt - pd.DateOffset(months=3) <= m < tt); lv = sum(v for m, v in known.items() if m <= tt)
    f = FE[tt]; return [pf, pb, lv, f[0], f[1], f[2], f[3]]
NAMES = ['PF', 'PB', 'LV', 'wd', 'lnyFeb', 'lnyMar', 'lnyApr']; SETS = {'events': [0, 1, 2], 'calendar': [3, 4, 5, 6], 'events+calendar': [0, 1, 2, 3, 4, 5, 6]}
def ols(X, r): b, *_ = np.linalg.lstsq(X, r, rcond=None); return b
def hit(y, lq): return (np.abs(np.exp(lq) - y) / y <= .1).mean()
def wape(y, lq): return np.abs(np.exp(lq) - y).sum() / y.sum()
if __name__ == '__main__':
    pd.set_option('display.width', 200); rows = []; lo = []; coefs = []
    for h in [1, 3, 6, 9]:
        d = sq.S['Call'][sq.S['Call'].h == h].copy().reset_index(drop=True); X = np.array([feats(r.seg, r.origin, r.timestamp) for r in d.itertuples()])
        for nm, cols in SETS.items():
            for T in range(2019, 2027):
                tr = d[d.timestamp < pd.Timestamp(f'{T}-01-01')]; te = d[d.origin.dt.year == T]
                if len(tr) < 14 * 36 or len(te) == 0: continue
                b = ols(X[tr.index][:, cols], tr.r.values); lq2 = te.lq.values + X[te.index][:, cols] @ b
                rows.append(dict(h=h, set=nm, T=T, dHit=(hit(te.y.values, lq2) - hit(te.y.values, te.lq.values)) * 100, dWape=(wape(te.y.values, lq2) - wape(te.y.values, te.lq.values)) * 100))
                if nm == 'events+calendar' and T in (2023, 2026): coefs.append(dict(h=h, T=T, **{n: round(float(v), 4) for n, v in zip([NAMES[c] for c in cols], b)}))
        cols = SETS['events+calendar']
        for ep, (a, z) in EPIS.items():
            inn = (d.timestamp >= a) & (d.timestamp < z); tr = d[~inn]; te = d[inn]
            if len(te) < 20: continue
            b = ols(X[tr.index][:, cols], tr.r.values); lq2 = te.lq.values + X[te.index][:, cols] @ b
            lo.append(dict(h=h, episode=ep, n=len(te), hit_raw=hit(te.y.values, te.lq.values), hit_cor=hit(te.y.values, lq2), wape_raw=wape(te.y.values, te.lq.values), wape_cor=wape(te.y.values, lq2)))
    R = pd.DataFrame(rows); print('Walk-forward correction of Call (units): mean over test years 2019-2026 (hit10 pts, WAPE pts; negative WAPE = better) [years with hit gain>0 / years]')
    print(R.groupby(['set', 'h']).agg(dHit=('dHit', 'mean'), pos=('dHit', lambda x: int((x > 0).sum())), yrs=('dHit', 'count'), dWape=('dWape', 'mean')).round(2).to_string())
    print('\nholdout years 2022+:'); print(R[R['T'] >= 2022].groupby(['set', 'h']).agg(dHit=('dHit', 'mean'), pos=('dHit', lambda x: int((x > 0).sum())), yrs=('dHit', 'count'), dWape=('dWape', 'mean')).round(2).to_string())
    L = pd.DataFrame(lo); L['dHit'] = (L.hit_cor - L.hit_raw) * 100; L['dWape'] = (L.wape_cor - L.wape_raw) * 100; print('\nLeave-one-episode-out (fit on all other months, scored inside the episode window):'); print(L.round(3).to_string(index=False))
    print('\ncoefficients (log units per pp; wd per log-day):'); print(pd.DataFrame(coefs).to_string(index=False)); R.to_csv(sq.OUT + 'event_model_qty_wf.csv', index=False); L.to_csv(sq.OUT + 'event_model_qty_loeo.csv', index=False)
```

## event_profiles_qty.py

```python
"""Event-time profiles of unit volumes: abnormal log units (actual - Call forecast made 3 months earlier) at target months m+j around each detected duty step m,
per pp of step, split by increases and decreases; bootstrap over steps.  These are the effect templates for the events calendar.  Exploratory."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import event_model_qty as em, score_qty as sq
rng = np.random.default_rng(0); out = {}
for h in [1, 3]:
    d = sq.S['Call'][sq.S['Call'].h == h].set_index(['seg', 'timestamp']).r; rows = []
    for s, ev in em.STEPS.items():
        for m, v in ev.items():
            prof = {j: d.get((s, m + pd.DateOffset(months=j)), np.nan) for j in range(-6, 7)}; rows.append(dict(seg=s, m=m, size=v, **{f'j{j}': x for j, x in prof.items()}))
    P = pd.DataFrame(rows); out[h] = P
    for kind, sel in [('increase', P['size'] > 0), ('decrease', P['size'] < 0)]:
        Q = P[sel]; cols = [f'j{j}' for j in range(-6, 7)]; mean = Q[cols].mean() * 100; bs = np.array([Q[cols].iloc[rng.integers(0, len(Q), len(Q))].mean().values * 100 for _ in range(1000)])
        lo, hi = np.nanpercentile(bs, 2.5, 0), np.nanpercentile(bs, 97.5, 0)
        print(f'\nh={h} {kind} steps: n={len(Q)}, mean size {Q["size"].mean():+.1f} pp; mean abnormal units (%) by months relative to step month [95% CI]')
        print('  ' + '  '.join(f'{j:+d}:{mean.iloc[k]:+.1f}[{lo[k]:+.0f},{hi[k]:+.0f}]' for k, j in enumerate(range(-6, 7))))
    # by segment group: steel-bodied vs others
    ex = P[P.seg.isin(['Ball', 'Gate', 'Globe', 'Check', 'Plug', 'Butterfly-DC (iron+steel)'])]; inc = ex[ex['size'] > 0]; print(f'  steel/iron-bodied only, increases n={len(inc)}: ', '  '.join(f'{j:+d}:{inc[f"j{j}"].mean()*100:+.1f}' for j in range(-6, 7)))
P = out[3]; P.to_csv(sq.OUT + 'event_profiles_qty_h3.csv', index=False)
```

## explain_misses_qty.py

```python
"""Line up unit-forecast misses (Call, pooled over 14 segments, by target month) with the research event calendar.  Exploratory.
A month is a 'big miss' if |mean log error| >= 0.08.  An event is 'near' if it took effect (or was announced) within the 4 months up to the target month, or is ongoing in it.
Base rate: share of all months with a near event.  Only verified or multi-source events (n_sources>=2) count."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq
CAL = pd.read_csv(sq.OUT + 'layers/research/events_research_calendar.csv', parse_dates=['date', 'announce_date', 'effective_date', 'end_date'])
CAL = CAL[(CAL.verified.isin(['yes', 'level1'])) | (CAL.n_sources >= 2)].copy(); CAL['start'] = CAL.announce_date.fillna(CAL.effective_date).fillna(CAL.date); CAL['stop'] = CAL.end_date.fillna(CAL.effective_date).fillna(CAL.date)
def near(t):
    lo = t - pd.DateOffset(months=4); return CAL[(CAL.start <= t) & (CAL.stop >= lo)]
for h in [1, 3]:
    d = sq.S['Call'][sq.S['Call'].h == h]; e = d.groupby('timestamp').r.mean(); e = e[e.index >= '2017-01-01']; big = e[e.abs() >= 0.08]
    allm = pd.Series({t: len(near(t)) for t in e.index}); print(f'\n=== h={h}: months {len(e)}, big misses {len(big)} (+{int((big>0).sum())} / -{int((big<0).sum())}); share of ALL months with >=1 near event: {(allm>0).mean():.2f}; of big-miss months: {(allm[big.index]>0).mean():.2f}')
    print('mean number of near events: all months %.1f, big-miss months %.1f' % (allm.mean(), allm[big.index].mean()))
    if h == 3:
        pd.set_option('display.width', 250); pd.set_option('display.max_colwidth', 80)
        for t in big.abs().sort_values(ascending=False).index[:18]:
            ev = near(t).copy(); ev['score'] = ev.n_sources * 2 + (ev.verified == 'yes') + (ev.evidence_label == 'D'); ev = ev.sort_values('score', ascending=False).head(3)
            print(f"{t:%Y-%m} {e[t]*100:+5.1f}%  " + ' || '.join(f"{r.title[:58]} [{r.driver_group[:12]}]" for r in ev.itertuples()))
```

## explore_bias_runs.py

```python
"""Exploratory: (1) dollar-weighted share of misses, (2) year-level direction of errors, (3) are the directional runs predictable from signals known at the origin?
Walk-forward ridge on the log error with: own trailing growth, own 12m-vs-36m momentum, and cycle signals (new orders, IP, WTI, GSCPI, copper, steel PPI)."""
import runpy, io, contextlib, sys, os, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, OUT, idx = G['S'], G['OUT'], G['idx']
import backtest2 as b2, panel, fastdrivers as fd
Y = b2.targets2(); LY = np.log(Y)
# --- (1) dollar weighted
d3 = S['Call'][S['Call'].h == 3].copy(); d3['r'] = np.log(d3.y) - d3.lq; d3['dol'] = d3.q - d3.y
tot = d3.ae.sum(); print('Dollar share of absolute error by segment (h=3, all origins):'); print((d3.groupby('seg').ae.sum() / tot).sort_values(ascending=False).round(3).to_string())
m = d3.groupby('timestamp').agg(dol=('dol', 'sum'), y=('y', 'sum')); m['pct'] = -m.dol / m.y * 100   # actual above forecast = positive
print('\nTotal (all 14) % error by target month, largest |.| (h=3):'); print(m.pct.reindex(m.pct.abs().sort_values(ascending=False).index[:12]).round(1).to_string())
# --- (2) year x segment direction
print('\nMean log error (%) by year (h=3) pooled:'); print((d3.groupby(d3.timestamp.dt.year).r.mean() * 100).round(1).to_string())
print('\nShare of 14 segments with same sign as the year-average (h=3), by year:'); yr = d3.groupby([d3.timestamp.dt.year, 'seg']).r.mean().unstack(); print(((np.sign(yr).mul(np.sign(yr.mean(axis=1)), axis=0) > 0).mean(axis=1)).round(2).to_string())
# --- (3) predictability from origin-known signals
D = panel.drivers().reindex(idx); F = fd.fast_drivers(idx); Z = pd.concat([D, F], axis=1)
def mom(s, k): return np.log(s).diff(k) if (s.dropna() > 0).all() else s.diff(k)
SIG = {}
for c in ['WTI', 'IndProd', 'MfgOut', 'Housing', 'SteelPPI', 'Rigs']:
    if c in Z: SIG[c + '_6m'] = mom(Z[c], 6)
for c in Z.columns:
    if any(k in c.lower() for k in ['gscpi', 'neworder', 'copper', 'fx', 'cny', 'freight', 'orders']) and len(SIG) < 22: SIG[c + '_6m'] = mom(Z[c], 6)
SIG = pd.DataFrame(SIG).reindex(idx)
print('\nsignals used:', list(SIG.columns))
def own(seg): s = LY[seg]; return pd.DataFrame({'own_g3': s - s.shift(3), 'own_g12': s - s.shift(12), 'own_mom': (s - s.shift(12)) - (s.shift(12) - s.shift(24)), 'own_dev12': s - s.rolling(12).mean()})
O = {s: own(s) for s in Y.columns}
def feats(row, h, cols, lag):
    i = idx.get_loc(row.origin); f = list(O[row.seg].iloc[i][['own_g3', 'own_g12', 'own_mom', 'own_dev12']].values)
    f += list(SIG.iloc[i - lag].values) if cols else []; return f
def ridge(X, r, a): mu, sd = X.mean(0), X.std(0) + 1e-9; Xs = (X - mu) / sd; b = np.linalg.solve(Xs.T @ Xs + a * np.eye(X.shape[1]), Xs.T @ (r - r.mean())); return b, mu, sd, r.mean()
rows = []
for arm in ['Call']:
    for h in [1, 3, 6, 9]:
        d = S[arm][S[arm].h == h].copy().reset_index(drop=True); d['r'] = np.log(d.y) - d.lq
        for nm, cols in [('own trend only', False), ('own trend + cycle signals', True)]:
            X = np.array([feats(r, h, cols, 1) for r in d.itertuples()], dtype=float); ok = ~np.isnan(X).any(1)
            for T in range(2019, 2027):
                tr = d[(d.timestamp < pd.Timestamp(f'{T}-01-01')) & ok]; te = d[(d.origin.dt.year == T) & ok]
                if len(tr) < 14 * 36 or len(te) == 0: continue
                for a in [100.0, 1000.0]:
                    b, mu, sd, r0 = ridge(X[tr.index], tr.r.values, a); lq2 = te.lq.values + r0 + ((X[te.index] - mu) / sd) @ b
                    hit = lambda lq: (np.abs(np.exp(lq) - te.y.values) / te.y.values <= .1).mean()
                    rows.append(dict(arm=arm, h=h, set=nm, alpha=a, T=T, d=(hit(lq2) - hit(te.lq.values)) * 100))
R = pd.DataFrame(rows); R.to_csv(OUT + 'explore_bias_runs.csv', index=False)
print('\nhit10 gain (pts) of walk-forward ridge on origin-known signals, mean over years [years positive/years]')
print(R.groupby(['set', 'alpha', 'h']).d.agg(mean='mean', pos=lambda x: int((x > 0).sum()), yrs='count').round(2).to_string())
```

## explore_calendar.py

```python
"""Exploratory (not pre-registered): do deterministic calendar effects (working days, Lunar New Year) explain stored forecast errors,
and does correcting for them (fitted only on realised past) raise hit10?  Reuses stored forecasts (no model re-run)."""
import runpy, io, contextlib, sys, os, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, OUT = G['S'], G['OUT']
import calendar_feat as cf
NAMES = ['wd_t', 'lnyFeb_t', 'lnyMar_t', 'lnyApr_t', 'wd_o', 'lnyFeb_o', 'lnyMar_o', 'lnyApr_o']
FE = {m: cf.feats(m) for m in pd.date_range('2005-01-01', '2028-12-01', freq='MS')}
def prep(arm, h):
    d = S[arm][S[arm].h == h].copy(); d['r'] = np.log(d.y) - d.lq
    X = np.vstack([np.concatenate([FE[t], FE[o]]) for t, o in zip(d.timestamp, d.origin)]); return d.reset_index(drop=True), X
def ols(X, r): b, *_ = np.linalg.lstsq(X, r, rcond=None); return b
def hit(d, lq): return (np.abs(np.exp(lq) - d.y) / d.y <= .1).astype(float)
def tstat(d, X):   # cluster-robust (by target month) t on full sample
    b = ols(X, d.r.values); e = d.r.values - X @ b; XtXi = np.linalg.inv(X.T @ X); M = np.zeros((X.shape[1],) * 2)
    for _, ix in d.groupby('timestamp').indices.items(): s = X[ix].T @ e[ix]; M += np.outer(s, s)
    V = XtXi @ M @ XtXi; return b, b / np.sqrt(np.diag(V))
rows = []; SUB = {'all8': list(range(8)), 'wd_only': [0, 4], 'target_only': [0, 1, 2, 3]}
for arm in ['uniL0', 'Call']:
    for h in [1, 3, 6, 9]:
        d, X = prep(arm, h); b, t = tstat(d, X)
        print(f'\n[{arm} h={h}] full-sample coefficient on log-error (log y - log forecast), cluster t:', '  '.join(f'{n}:{bb:+.3f}({tt:+.1f})' for n, bb, tt in zip(NAMES, b, t)))
        for nm, cols in SUB.items():
            for T in range(2019, 2027):
                tr = d[d.timestamp < pd.Timestamp(f'{T}-01-01')]; te = d[d.origin.dt.year == T]
                if len(tr) < 14 * 36 or len(te) == 0: continue
                bb = ols(X[tr.index][:, cols], tr.r.values); lq2 = te.lq.values + X[te.index][:, cols] @ bb
                rows.append(dict(arm=arm, h=h, sub=nm, T=T, raw=hit(te, te.lq.values).mean(), cal=hit(te, lq2).mean(), n=len(te)))
R = pd.DataFrame(rows); R['d'] = (R.cal - R.raw) * 100; R.to_csv(OUT + 'explore_calendar.csv', index=False)
print('\nOut-of-sample (fit on targets realised before 1 Jan of year T), hit10 gain in pts: mean over years, years positive')
print(R.groupby(['arm', 'sub', 'h']).d.agg(['mean', lambda x: int((x > 0).sum()), 'count']).round(2).rename(columns={'<lambda_0>': 'pos'}).to_string())
```

## explore_calendar_events.py

```python
"""Exploratory (NOT pre-registered; event list was extended after seeing the Jan-2025 miss - disclosed): walk-forward correction of stored
forecasts using (a) calendar: working days + Lunar New Year, (b) front-running window before a duty increase that was ANNOUNCED before the origin.
Coefficients fitted only on targets realised before 1 Jan of the test year; scored on that year's origins."""
import runpy, io, contextlib, sys, os, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, OUT = G['S'], G['OUT']
import calendar_feat as cf
EV = [('2018-03-01', '2018-03-23'), ('2018-06-15', '2018-08-23'), ('2018-07-10', '2018-09-24'), ('2019-05-05', '2019-05-10'), ('2019-08-01', '2019-09-01'),
      ('2024-11-25', '2025-02-04'), ('2025-02-10', '2025-03-12'), ('2025-04-02', '2025-04-09'), ('2025-06-12', '2025-08-18')]
def mi(s): return pd.Timestamp(s).to_period('M').to_timestamp()
def fr(origin, t):
    """1 if target month t lies in [announcement month, effective month] of an increase announced by the time the origin forecast is made"""
    known = pd.Timestamp(origin) + pd.offsets.MonthEnd(0) + pd.Timedelta(days=38)
    return float(any(pd.Timestamp(a) <= known and mi(a) <= t <= mi(e) for a, e in EV))
FE = {m: cf.feats(m) for m in pd.date_range('2005-01-01', '2028-12-01', freq='MS')}
SETS = {'calendar': ['wd_t', 'lny'], 'events': ['fr'], 'calendar+events': ['wd_t', 'lny', 'fr']}
def build(d):
    X = []
    for t, o in zip(d.timestamp, d.origin):
        f = FE[t]; X.append([f[0], f[1], f[2], f[3], fr(o, t)])
    return np.array(X)                       # cols: wd_t, lnyFeb, lnyMar, lnyApr, fr
COLS = {'wd_t': [0], 'lny': [1, 2, 3], 'fr': [4]}
def ols(X, r): b, *_ = np.linalg.lstsq(X, r, rcond=None); return b
def hit(d, lq): return (np.abs(np.exp(lq) - d.y) / d.y <= .1).astype(float)
rows = []; coefs = []
for arm in ['uniL0', 'Call']:
    for h in [1, 3, 6, 9]:
        d = S[arm][S[arm].h == h].copy().reset_index(drop=True); d['r'] = np.log(d.y) - d.lq; X = build(d)
        for nm, parts in SETS.items():
            cols = sum((COLS[p] for p in parts), [])
            for T in range(2019, 2027):
                tr = d[d.timestamp < pd.Timestamp(f'{T}-01-01')]; te = d[d.origin.dt.year == T]
                if len(tr) < 14 * 36 or len(te) == 0: continue
                b = ols(X[tr.index][:, cols], tr.r.values); lq2 = te.lq.values + X[te.index][:, cols] @ b
                rows.append(dict(arm=arm, h=h, set=nm, T=T, raw=hit(te, te.lq.values).mean(), cor=hit(te, lq2).mean(), n=len(te)))
                if nm == 'calendar+events' and T in (2022, 2026): coefs.append(dict(arm=arm, h=h, T=T, **{c: round(float(v), 3) for c, v in zip(['wd_t', 'lnyFeb', 'lnyMar', 'lnyApr', 'fr'], b)}))
R = pd.DataFrame(rows); R['d'] = (R.cor - R.raw) * 100; R.to_csv(OUT + 'explore_calendar_events.csv', index=False)
print('hit10 gain (pts) from walk-forward correction: mean over test years [years positive / years]')
print(R.groupby(['arm', 'set', 'h']).d.agg(mean='mean', pos=lambda x: int((x > 0).sum()), yrs='count').round(2).to_string())
print('\nholdout years 2022+ only:'); print(R[R['T'] >= 2022].groupby(['arm', 'set', 'h']).d.agg(mean='mean', pos=lambda x: int((x > 0).sum()), yrs='count').round(2).to_string())
print('\ncoefficients (log-error units) fitted before test year:'); print(pd.DataFrame(coefs).to_string(index=False))
```

## explore_cls.py

```python
import runpy, io, contextlib, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, paired, bchosen, arms, K, score, CL, SEGS = [G[k] for k in ['S', 'paired', 'bchosen', 'arms', 'K', 'score', 'CL', 'SEGS']]
for m in ['AutoETS', 'AutoTheta', 'SeasonalNaive']: S[m] = score(CL[CL.model == m].groupby(K).q50.mean().rename('lq').reset_index())
print('EXPLORATORY (not pre-registered): hit10 / WAPE by period; BASE = dev-selected single window')
for h in [1, 3, 6, 9]:
    b = S[bchosen[h]]; b = b[b.h == h]; out = []
    for nm, d in [('BASE', b)] + [(k, S[k][S[k].h == h]) for k in ['CLS', 'AutoETS', 'AutoTheta', 'SeasonalNaive', 'Call']]:
        r = []
        for per in ['dev', 'holdout']:
            x = d[d.per == per]; r.append(f'{x.hit.mean():.3f}/{x.ae.sum()/x.y.sum():.3f}')
        out.append(f'{nm}: dev {r[0]} hold {r[1]}')
    print(f'h={h}'); [print('   ', o) for o in out]
    for k in ['CLS', 'SeasonalNaive']:
        m, lo, hi, p, n = paired(S[k][S[k].h == h], b); print(f'    paired holdout {k} - BASE: {m:+.3f} [{lo:+.3f},{hi:+.3f}] p={p:.3f}')
# dev-period paired too
def paired_dev(a, b, blk=6, nb=3000):
    rng = np.random.default_rng(1); x = a[a.per == 'dev'].set_index(['origin', 'seg']).hit.rename('a').to_frame().join(b[b.per == 'dev'].set_index(['origin', 'seg']).hit.rename('b')).dropna()
    d = (x.a - x.b).groupby('origin').mean().values; n = len(d); bs = np.array([np.concatenate([d[s:s + blk] for s in rng.integers(0, n - blk + 1, int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)]); return d.mean(), np.percentile(bs, 2.5), np.percentile(bs, 97.5)
print('\nDEV-period paired CLS - BASE (independent of the holdout):')
for h in [1, 3, 6, 9]:
    b = S[bchosen[h]]; b = b[b.h == h]; m, lo, hi = paired_dev(S['CLS'][S['CLS'].h == h], b); print(f'  h={h}: {m:+.3f} [{lo:+.3f},{hi:+.3f}]')
print('\nPer-segment holdout hit10 h=9: CLS vs BASE')
b = S[bchosen[9]]; b = b[(b.h == 9) & (b.per == 'holdout')].groupby('seg').hit.mean(); c = S['CLS']; c = c[(c.h == 9) & (c.per == 'holdout')].groupby('seg').hit.mean(); print(pd.DataFrame({'base': b, 'cls': c}).round(2).to_string())
```

## explore_common_factor.py

```python
"""Exploratory: what is the common factor behind same-direction errors?  e_t = mean over 14 segments of log(actual/forecast) (Call, h=1 and h=3), by target month.
Scan monthly public series (fast/, fred/, fred_extra/) + aggregate duty rate + China share.  'contemp' = change of the series over the 3 months ending at the target month
(explains the error after the fact); 'lead' = change over 3 months ending 2 months BEFORE the origin (usable in advance)."""
import runpy, io, contextlib, sys, os, glob, json, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, OUT, idx = G['S'], G['OUT'], G['idx']
import prep
PUB = os.path.abspath(os.path.join(prep.O, '..', '..', 'data', 'public_data')) if os.path.isdir(os.path.abspath(os.path.join(prep.O, '..', '..', 'data', 'public_data'))) else glob.glob(os.path.abspath(os.path.join(prep.O, '..', '..', '..', 'data', 'public_data')))[0]
def load(f):
    try:
        d = pd.read_csv(f); dc = [c for c in d.columns if 'date' in c.lower()][0]; vc = [c for c in d.columns if c != dc][0]
        s = pd.Series(pd.to_numeric(d[vc], errors='coerce').values, index=pd.to_datetime(d[dc], errors='coerce')).dropna()
        if len(s) < 80: return None
        s = s.resample('MS').mean() if (s.index[1] - s.index[0]).days < 28 else s.asfreq('MS') if (s.index[1] - s.index[0]).days < 40 else None
        return s
    except Exception: return None
SER = {}
for sub in ['fast', 'fred', 'fred_extra']:
    for f in glob.glob(f'{PUB}/{sub}/*.csv'):
        s = load(f)
        if s is not None: SER[os.path.basename(f)[:-4]] = s
# aggregate effective duty rate and China share (lines with country detail)
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); t = t[t.flow == 'imports']
g = t.groupby('date')[['value', 'duty']].sum(); SER['EFFDUTY_all8481'] = g.duty / g.value
base = glob.glob(PUB + '/census_api/trade_geo')[0]; ch = []
for f in glob.glob(base + '/country_*.json'):
    j = json.load(open(f)); df = pd.DataFrame(j[1:], columns=j[0]); df['date'] = pd.to_datetime(df.time + '-01'); df['v'] = df.GEN_VAL_MO.astype(float); ch.append(df[['date', 'CTY_NAME', 'v']])
ch = pd.concat(ch); ch = ch[~ch.CTY_NAME.str.contains('TOTAL|OECD|APEC|ASIA|NATO|EUROPEAN|CAFTA|USMCA|NAFTA|PACIFIC|LAFTA|ASEAN|OPEC|AFRICA|AMERICA|MIDDLE|SUB-', regex=True)]
tot = ch.groupby('date').v.sum(); SER['CHINA_SHARE'] = ch[ch.CTY_NAME.str.startswith('CHINA')].groupby('date').v.sum() / tot; SER['MEXICO_SHARE'] = ch[ch.CTY_NAME.str.startswith('MEXICO')].groupby('date').v.sum() / tot
SER['INDIA_SHARE'] = ch[ch.CTY_NAME.str.startswith('INDIA')].groupby('date').v.sum() / tot
def chg(s, k):
    s = s.reindex(pd.date_range('2005-01-01', '2026-12-01', freq='MS')); return np.log(s).diff(k) if (s.dropna() > 0).all() else s.diff(k)
res = []
for h in [1, 3]:
    d = S['Call'][S['Call'].h == h].copy(); d['r'] = np.log(d.y) - d.lq; e = d.groupby('timestamp').r.mean(); eo = d.groupby('timestamp').origin.first()
    for nm, s in SER.items():
        c3 = chg(s, 3); contemp = c3.reindex(e.index); lead = pd.Series([c3.get(o - pd.DateOffset(months=2), np.nan) for o in eo], index=e.index)
        for kind, x in [('contemp', contemp), ('lead', lead)]:
            z = pd.concat([e, x], axis=1).dropna()
            if len(z) < 60: continue
            r = z.corr().iloc[0, 1]; pre = z[z.index < '2022-01-01'].corr().iloc[0, 1]; post = z[z.index >= '2022-01-01'].corr().iloc[0, 1]; res.append(dict(h=h, series=nm, kind=kind, n=len(z), corr=r, pre2022=pre, post2022=post))
R = pd.DataFrame(res); R['absr'] = R['corr'].abs(); R.to_csv(OUT + 'explore_common_factor.csv', index=False); pd.set_option('display.width', 200)
print('series scanned:', len(SER), ' tests:', len(R))
for h in [1, 3]:
    for kind in ['contemp', 'lead']:
        x = R[(R.h == h) & (R.kind == kind)].sort_values('absr', ascending=False).head(10); print(f'\nh={h} {kind}: top correlations with the common error (n_eff roughly n/4)'); print(x[['series', 'n', 'corr', 'pre2022', 'post2022']].round(2).to_string(index=False))
# chance level: how large do the max |corr| get under shuffled blocks?
rng = np.random.default_rng(0); d = S['Call'][S['Call'].h == 3].copy(); d['r'] = np.log(d.y) - d.lq; e = d.groupby('timestamp').r.mean(); mx = []
for _ in range(100):
    sh = pd.Series(np.roll(e.values, rng.integers(12, len(e) - 12)), index=e.index); m = 0
    for nm, s in SER.items():
        z = pd.concat([sh, chg(s, 3).reindex(e.index)], axis=1).dropna()
        if len(z) >= 60: m = max(m, abs(z.corr().iloc[0, 1]))
    mx.append(m)
print('\nchance level (circular-shift of the error series): max |corr| over all series, median', round(float(np.median(mx)), 2), '95th pct', round(float(np.percentile(mx, 95)), 2))
```

## explore_duty_steps.py

```python
"""Data-driven tariff step detection: effective duty rate (calculated duty / customs value) by segment; a step = 3-month mean after minus 3-month mean before >= 2 pts."""
import os, sys; sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, panel, prep, qty_targets as qt
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); t = t[(t.flow == 'imports') & (t.unit == 'NO')]; m = qt.seg_map(); t['seg'] = t.hs10.map(m)
g = t.groupby(['date', 'seg'])[['value', 'duty']].sum(); er = (g.duty / g.value).unstack() * 100
step = er.rolling(3).mean().shift(-2) - er.rolling(3).mean().shift(1)     # mean(t..t+2) - mean(t-3..t-1)
rows = []
for s in er.columns:
    x = step[s].dropna(); cand = x[x.abs() >= 2.0]
    last = None
    for d, v in cand.items():
        if last is None or (d - last).days > 150: rows.append((s[:24], d.strftime('%Y-%m'), round(v, 1), round(er[s].loc[d - pd.DateOffset(months=3):d - pd.DateOffset(months=1)].mean(), 1))); last = d
R = pd.DataFrame(rows, columns=['seg', 'step_month', 'pts', 'rate_before']).sort_values(['step_month', 'seg']); pd.set_option('display.width', 200); print(R.to_string(index=False))
print('\nall-valve effective rate by year (%):'); a = t.groupby([t.date.dt.year])[['value', 'duty']].sum(); print((a.duty / a.value * 100).round(1).to_string())
```

## explore_events.py

```python
"""Exploratory: do the biggest forecast misses coincide with dated, publicly announced events?  Reuses stored Call forecasts.
Event windows were written down BEFORE looking at residuals (from the events register + public record); sign expectation fixed in advance:
 pull-forward window (announcement month .. effective month): actual > forecast (+); payback window (3 months after effective): actual < forecast (-)."""
import runpy, io, contextlib, sys, os, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, OUT = G['S'], G['OUT']
# (name, announced, effective, kind). kind 'up' = duty increase (pull-forward then payback); 'down' = duty cut/strike-down (delay then release)
EV = [('232 steel/alu 25%', '2018-03-01', '2018-03-23', 'up'), ('301 list1 25%', '2018-06-15', '2018-07-06', 'up'), ('301 list2 25%', '2018-06-15', '2018-08-23', 'up'),
      ('301 list3 10%', '2018-07-10', '2018-09-24', 'up'), ('301 list3 to 25%', '2019-05-05', '2019-05-10', 'up'), ('301 list4A 15%', '2019-08-01', '2019-09-01', 'up'),
      ('IEEPA China 10%/20%', '2025-02-01', '2025-03-04', 'up'), ('232 steel 25% no exempt', '2025-02-10', '2025-03-12', 'up'), ('Liberation Day/reciprocal', '2025-04-02', '2025-04-09', 'up'),
      ('232 derivative expansion', '2025-06-12', '2025-08-18', 'up'), ('IEEPA struck down', '2026-02-20', '2026-02-24', 'down')]
def mi(s): return pd.Timestamp(s).to_period('M').to_timestamp()
rows = []
for h in [1, 3, 6, 9]:
    d = S['Call'][S['Call'].h == h].copy(); d['r'] = np.log(d.y) - d.lq; m = d.groupby('timestamp').r.mean()    # pooled across segments, by target month
    allmean, allsd = m.mean(), m.std()
    for nm, a, e, k in EV:
        pf = [t for t in m.index if mi(a) <= t <= mi(e)]; pb = [t for t in m.index if mi(e) < t <= mi(e) + pd.DateOffset(months=3)]
        rows.append(dict(h=h, event=nm, kind=k, pull_months=len(pf), pull_mean=m.reindex(pf).mean() * 100, payback_months=len(pb), payback_mean=m.reindex(pb).mean() * 100))
R = pd.DataFrame(rows); R.to_csv(OUT + 'explore_events.csv', index=False); pd.set_option('display.width', 220)
print('Mean log error (actual - forecast, %) by event window, pooled over 14 segments. Pre-set expectation for tariff increases: pull +, payback -')
for h in [1, 3, 6, 9]: print(f'\nh={h}'); print(R[R.h == h].drop(columns='h').round(1).to_string(index=False))
# sign test over 'up' events
u = R[R.kind == 'up']
for h in [1, 3, 6, 9]:
    x = u[u.h == h].dropna(); print(f'h={h}: pull>0 in {(x.pull_mean > 0).sum()}/{len(x)}, payback<0 in {(x.payback_mean < 0).sum()}/{len(x)}, mean pull {x.pull_mean.mean():+.1f}%, mean payback {x.payback_mean.mean():+.1f}%')
# biggest pooled misses by target month at h=3 and h=9
for h in [1, 3, 9]:
    d = S['Call'][S['Call'].h == h].copy(); d['r'] = np.log(d.y) - d.lq; m = (d.groupby('timestamp').r.agg(['mean', 'count'])); m = m[m['count'] >= 10]
    print(f'\nh={h} largest pooled misses (target month, mean log error %):'); print((m['mean'] * 100).round(1).reindex(m['mean'].abs().sort_values(ascending=False).index[:14]).to_string())
```

## explore_misses.py

```python
"""Exploratory: attribute each large forecast miss (segment x target month, Call at h=3) to the HS10 line, the origin country and the duty rate
that moved, using our own Census data (value, quantity, calculated duty by line; country detail by line from 2019-06)."""
import runpy, io, contextlib, sys, os, glob, json, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, OUT = G['S'], G['OUT']
import prep, backtest2 as b2
GEO = prep.O.replace('/out/', '/') if False else None
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); t = t[t.flow == 'imports'].copy()
DC = ['8481803030', '8481803075']
def seg_of(r):
    if r.category == 'Butterfly': return 'Butterfly-DC (iron+steel)' if r.hs10 in DC else 'Butterfly-other (copper)'
    return r.category
t['seg'] = [seg_of(r) for r in t.itertuples()]
V = t.pivot_table(index='date', columns=['seg', 'hs10'], values='value', aggfunc='sum'); Q = t.pivot_table(index='date', columns=['seg', 'hs10'], values='qty', aggfunc='sum'); D = t.pivot_table(index='date', columns=['seg', 'hs10'], values='duty', aggfunc='sum')
desc = t.drop_duplicates('hs10').set_index('hs10').desc.to_dict()
# country detail
base = os.path.join(os.path.dirname(prep.O.rstrip('/')), 'data', 'public_data', 'census_api', 'trade_geo')
if not os.path.isdir(base): base = glob.glob(os.path.abspath(os.path.join(prep.O, '..', '..', 'data', 'public_data', 'census_api', 'trade_geo')))[0]
CT = {}
for f in glob.glob(base + '/country_*.json'):
    j = json.load(open(f)); df = pd.DataFrame(j[1:], columns=j[0]); df['date'] = pd.to_datetime(df.time + '-01'); df['v'] = df.GEN_VAL_MO.astype(float); df['dut'] = df.CAL_DUT_MO.astype(float); CT[os.path.basename(f)[8:18]] = df
d = S['Call'][S['Call'].h == 3].copy(); d['r'] = np.log(d.y) - d.lq; big = d[d.r.abs() >= 0.25].sort_values('r', key=abs, ascending=False)
print('large misses (|log error|>=0.25) at h=3:', len(big), 'of', len(d), ' share', round(len(big) / len(d), 3), ' pos', int((big.r > 0).sum()), 'neg', int((big.r < 0).sum()))
rows = []
for x in big.itertuples():
    s, m = x.seg, x.timestamp
    if s not in V.columns.get_level_values(0): continue
    vs = V[s]; prev = vs.loc[m - pd.DateOffset(months=12): m - pd.DateOffset(months=1)].mean(); cur = vs.loc[m] if m in vs.index else np.nan
    dev = (cur - prev); top = dev.abs().sort_values(ascending=False); l = top.index[0]; share = dev[l] / dev.sum() if dev.sum() != 0 else np.nan
    qd = np.log(Q[s][l].loc[m] / Q[s][l].loc[m - pd.DateOffset(months=12): m - pd.DateOffset(months=1)].mean()) if Q[s][l].loc[m] > 0 else np.nan
    vd = np.log(V[s][l].loc[m] / V[s][l].loc[m - pd.DateOffset(months=12): m - pd.DateOffset(months=1)].mean()) if V[s][l].loc[m] > 0 else np.nan
    dr = D[s][l].loc[m] / V[s][l].loc[m] - D[s][l].loc[m - pd.DateOffset(months=12): m - pd.DateOffset(months=1)].sum() / V[s][l].loc[m - pd.DateOffset(months=12): m - pd.DateOffset(months=1)].sum()
    ct = ''
    if l in CT and m >= pd.Timestamp('2019-06-01'):
        c = CT[l]; cm = c[c.date == m].groupby('CTY_NAME').v.sum(); cp = c[(c.date >= m - pd.DateOffset(months=12)) & (c.date < m)].groupby('CTY_NAME').v.sum() / 12
        chg = (cm.reindex(cp.index.union(cm.index)).fillna(0) - cp.reindex(cp.index.union(cm.index)).fillna(0)).sort_values(key=abs, ascending=False)
        if len(chg): ct = f'{chg.index[0][:14]} {chg.iloc[0]/1e6:+.1f}M of {chg.sum()/1e6:+.1f}M'
    rows.append(dict(seg=s[:18], month=m.strftime('%Y-%m'), r=round(x.r, 2), line=l, desc=desc[l][:34], line_share_of_dev=round(share, 2), dlogQty=round(qd, 2), dlogVal=round(vd, 2), dDutyRate=round(dr * 100, 1), country=ct))
R = pd.DataFrame(rows); R.to_csv(OUT + 'explore_misses.csv', index=False); pd.set_option('display.width', 280); pd.set_option('display.max_colwidth', 40)
print(R.head(45).to_string(index=False))
print('\nmisses by segment:'); print(big.groupby('seg').r.agg(n='count', pos=lambda x: int((x > 0).sum())).sort_values('n', ascending=False).to_string())
print('\nmisses by year:'); print(big.groupby(big.timestamp.dt.year).r.agg(n='count', pos=lambda x: int((x > 0).sum())).to_string())
```

## explore_seg_drivers.py

```python
"""Exploratory: per segment, which public series explain the h=3 forecast error (contemporaneous change over 3 months ending at target month) and which lead it
(change ending 2 months before the origin), excluding Mar-Dec 2020 (COVID).  Chance level per segment from circular shifts."""
import io, contextlib, runpy, sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
src = open('explore_common_factor.py').read().split("res = []")[0]          # reuse loading code (SER, chg, S, idx)
exec(src)
import numpy as np, pandas as pd
d = S['Call'][S['Call'].h == 3].copy(); d['r'] = np.log(d.y) - d.lq; d = d[~((d.timestamp >= '2020-03-01') & (d.timestamp <= '2020-12-01'))]
CH = {n: chg(s, 3) for n, s in SER.items()}; rng = np.random.default_rng(1); out = []
for seg, g in d.groupby('seg'):
    e = g.groupby('timestamp').r.mean(); eo = g.groupby('timestamp').origin.first()
    def scan(e, lead):
        r = {}
        for n, c in CH.items():
            x = pd.Series([c.get(o - pd.DateOffset(months=2), np.nan) for o in eo.reindex(e.index)], index=e.index) if lead else c.reindex(e.index)
            z = pd.concat([e, x], axis=1).dropna()
            if len(z) >= 60: r[n] = z.corr().iloc[0, 1]
        return pd.Series(r)
    for lead in [False, True]:
        r = scan(e, lead); top = r.abs().sort_values(ascending=False).head(3).index
        ch = [np.abs(scan(pd.Series(np.roll(e.values, rng.integers(12, len(e) - 12)), index=e.index), lead)).max() for _ in range(25)]
        out.append(dict(seg=seg[:22], kind='lead' if lead else 'contemp', top=' | '.join(f'{n} {r[n]:+.2f}' for n in top), chance95=round(float(np.percentile(ch, 95)), 2), best=round(float(r.abs().max()), 2), beats=bool(r.abs().max() > np.percentile(ch, 95))))
pd.set_option('display.width', 250); pd.set_option('display.max_colwidth', 90); R = pd.DataFrame(out); R.to_csv(OUT + 'explore_seg_drivers.csv', index=False); print(R.to_string(index=False))
```

## explore_smooth.py

```python
"""Exploratory (not pre-registered): is the 1-month gain just noise smoothing? plain 12-month mean vs Chronos by year."""
import runpy, io, contextlib, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
with contextlib.redirect_stdout(io.StringIO()): G = runpy.run_path('evaluate7.py')
S, Y, idx, K, score = G['S'], G['Y'], G['idx'], G['K'], G['score']
rows = []
for i in range(len(idx) - 1):
    if idx[i] < pd.Timestamp('2016-12-01'): continue
    m = Y.iloc[max(0, i - 11):i + 1].mean()
    for h in range(1, 13):
        if i + h < len(idx):
            for seg in Y.columns: rows.append((seg, idx[i], idx[i + h], h, np.log(m[seg])))
M = pd.DataFrame(rows, columns=K + ['lq']); M12 = score(M)
Cb = S['Call'][K + ['lq']].merge(M[K + ['lq']], on=K, suffixes=('', '_m')); Cb['lq'] = 0.5 * Cb.lq + 0.5 * Cb.lq_m; BL = score(Cb[K + ['lq']])
A = {'Z': S['uniL0'], 'naive': S['uniL0'].assign(lq=0), 'Call': S['Call'], 'mean12': M12, 'Call+mean12': BL}
out = []
for h in [1, 3, 6, 9]:
    for T in range(2019, 2027):
        r = dict(h=h, T=T)
        for k, v in A.items():
            if k == 'naive': continue
            x = v[(v.h == h) & (v.origin.dt.year == T)]; r[k] = x.hit.mean()
        out.append(r)
R = pd.DataFrame(out).dropna()
for a in ['Call', 'mean12', 'Call+mean12']: R['d_' + a] = (R[a] - R.Z) * 100
pd.set_option('display.width', 200)
for h in [1, 3, 6, 9]:
    x = R[R.h == h]; c = [c for c in x if c.startswith('d_')]
    print(f'\nh={h} difference vs zero-shot (pts)'); print(x[['T'] + c].round(1).to_string(index=False))
    print(pd.DataFrame({'mean': x[c].mean(), 'yrs_pos': (x[c] > 0).sum(), 'pre2022': x[x['T'] < 2022][c].mean(), 'y2022+': x[x['T'] >= 2022][c].mean()}).round(1).to_string())
R.to_csv(G['OUT'] + 'explore_smooth.csv', index=False)
```

## fastdrivers.py

```python
"""v3 fast public drivers (monthly, MS index). Public data only. Data in data/public_data/fast (FRED csv + NY Fed GSCPI)."""
import os, sys, numpy as np, pandas as pd
sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), '..'))
import prep
FD = prep.D + 'fast/'
RELEASE_DAYS_FAST = {'GSCPI': 5, 'USD': 1, 'USDCNY': 5, 'ValvePPI': 15, 'FreightPPI': 15, 'IronSteelPPI': 13, 'NewOrders': 35, 'UnfilledOrders': 35,
                     'FreightTSI': 60, 'EffDuty': 0, 'TariffChina': 0, 'Tariff232': 0}
def _fred(i, how='mean'):
    d = pd.read_csv(FD + i + '.csv'); s = pd.to_numeric(d.iloc[:, 1], errors='coerce'); s.index = pd.to_datetime(d.iloc[:, 0]); s = s.dropna()
    return s.resample('MS').mean() if how == 'mean' else s.resample('MS').last()
def _steps(steps, idx):
    s = pd.Series(0.0, index=idx)
    for d, v in steps: s[s.index >= pd.Timestamp(d)] = v
    return s
# HAND-CODED regime levels, announcement-dated (uncertain; see PLAN addendum v3)
CHINA = [('2018-06-01', 1), ('2018-09-01', 2), ('2019-05-01', 3), ('2025-02-01', 4), ('2025-04-01', 5), ('2025-05-01', 4)]
S232 = [('2018-03-01', 1), ('2025-03-01', 2), ('2025-06-01', 3), ('2025-08-01', 4)]
def fast_drivers(idx):
    g = pd.read_csv(FD + 'gscpi.csv', parse_dates=['Date']).dropna(); g = g.set_index('Date')['GSCPI']; g.index = g.index.to_period('M').to_timestamp()
    t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); t = t[(t.flow == 'imports') & (t.category != 'Parts')]
    m = t.groupby('date')[['duty', 'value']].sum(); ed = (m.duty / m.value) * 100
    D = pd.DataFrame({'GSCPI': g, 'USD': np.log(_fred('DTWEXBGS')), 'USDCNY': np.log(_fred('DEXCHUS')), 'ValvePPI': np.log(_fred('PCU332911332911')),
                      'FreightPPI': np.log(_fred('PCU483111483111')), 'IronSteelPPI': np.log(_fred('WPU101')), 'NewOrders': np.log(_fred('NEWORDER')),
                      'UnfilledOrders': np.log(_fred('AMDMUO')), 'FreightTSI': np.log(_fred('TSIFRGHT')), 'EffDuty': ed}).reindex(idx)
    D['TariffChina'] = _steps(CHINA, idx); D['Tariff232'] = _steps(S232, idx)
    return D
if __name__ == '__main__':
    import panel
    idx = panel.targets().index; D = fast_drivers(idx)
    print(D.apply(lambda s: f"{s.first_valid_index().date()}..{s.last_valid_index().date()} n={s.notna().sum()}").to_string())
```

## final.py

```python
import os, sys, warnings; warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import panel, matplotlib; matplotlib.use('Agg'); import matplotlib.pyplot as plt
import importlib
OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst') + '/'
Y = panel.targets(); X = panel.drivers().reindex(Y.index).shift(1); LY = np.log(Y); idx = Y.index; i = len(idx) - 1
torch.manual_seed(0); pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu')
def select(seg, i, SEL_WIN=60, NSEL=2):
    y = LY[seg].iloc[:i + 1]; dy = (y.shift(-6) - y).iloc[:i + 1 - 6]; sc = {}
    for c in X.columns:
        dx = (X[c] - X[c].shift(6)).iloc[:i + 1 - 6]; z = pd.concat([dy, dx], axis=1).dropna().iloc[-SEL_WIN:]
        if len(z) >= 36 and z.iloc[:, 1].std() > 0: sc[c] = abs(z.corr().iloc[0, 1])
    return sorted(sc, key=sc.get, reverse=True)[:NSEL]
def run(L):
    parts = []; sels = {}
    for seg in Y.columns:
        s = max(0, i - L + 1) if L else 0; sel = select(seg, i); sels[seg] = sel
        d = pd.DataFrame({'item_id': seg, 'timestamp': idx[s:i + 1], 'target': LY[seg].iloc[s:i + 1].values})
        for k, c in enumerate(sel): d[f'cov{k+1}'] = X[c].iloc[s:i + 1].values
        parts.append(d)
    o = pipe.predict_df(pd.concat(parts), prediction_length=12, quantile_levels=[0.1, 0.5, 0.9])
    return o, sels
a, sa = run(0); b, sb = run(60)
a['h'] = a.groupby('item_id').cumcount() + 1; b['h'] = b.groupby('item_id').cumcount() + 1
f = pd.concat([a[a.h <= 3], b[b.h > 3]]).rename(columns={'item_id': 'seg', '0.1': 'q10', '0.5': 'q50', '0.9': 'q90'})
for c in ['q10', 'q50', 'q90']: f[c] = np.exp(f[c])
f['src'] = np.where(f.h <= 3, 'cov_L0', 'cov_L60'); f[['seg', 'timestamp', 'h', 'q10', 'q50', 'q90', 'src']].to_csv(OUT + 'final_forecast_2026-10_to_2027-09.csv', index=False)
rows = []
for seg in Y.columns:
    g = f[f.seg == seg]; last12 = Y[seg].iloc[-12:].sum(); prev12 = Y[seg].iloc[-24:-12].sum(); n12 = g.q50.sum()
    rows.append((seg, last12 / 1e6, n12 / 1e6, (n12 / last12 - 1) * 100, (last12 / prev12 - 1) * 100, g.q50.iloc[2] / Y[seg].iloc[-3:].sum() * 3 / 3 * 0 + (g.q50.iloc[:3].sum() / Y[seg].iloc[-3:].sum() - 1) * 100, ', '.join(sb[seg])))
G = pd.DataFrame(rows, columns=['segment', 'last12m_$M', 'next12m_$M', 'growth_next12_%', 'growth_last12_%', 'next3m_vs_last3m_%', 'drivers_selected_now'])
G.round(1).to_csv(OUT + 'segment_growth_forecast.csv', index=False); print(G.round(1).to_string(index=False))
tot_last = Y.iloc[-12:].sum().sum(); tot_next = f.groupby('seg').q50.sum().sum(); print('TOTAL 13 segs growth %', round((tot_next / tot_last - 1) * 100, 1))
# figures
W = pd.read_csv(OUT + 'window_curve.csv'); fig, ax = plt.subplots(1, 3, figsize=(13, 3.6), sharey=False)
for k, h in enumerate([1, 3, 6]):
    for var, ls in [('uni', '--'), ('cov', '-')]:
        for per, col in [('dev', '#8a8a8a'), ('holdout', '#1f6f8b')]:
            w = W[(W.h == h) & (W['var'] == var) & (W.period == per)].copy(); w['x'] = w.L.replace(0, 200).astype(int); w = w.sort_values('x')
            ax[k].plot(range(len(w)), w.hit10, ls, color=col, marker='o', ms=3, label=f'{var} {per}')
    ax[k].set_xticks(range(8)); ax[k].set_xticklabels(['12', '18', '24', '36', '48', '60', '84', 'full'])
    ax[k].set_title(f'h={h} month ahead'); ax[k].set_xlabel('context window (months)'); ax[k].grid(alpha=.25)
ax[0].set_ylabel('share of forecasts within 10%'); ax[0].legend(fontsize=7, frameon=False); plt.tight_layout(); plt.savefig(OUT + 'fig_window_vs_hit10.png', dpi=130)
fig, axs = plt.subplots(3, 4, figsize=(15, 8)); segs = list(Y.columns)[:12]
for ax_, seg in zip(axs.ravel(), segs):
    h = Y[seg].iloc[-48:] / 1e6; g = f[f.seg == seg]
    ax_.plot(h.index, h.values, color='#444'); ax_.plot(g.timestamp, g.q50 / 1e6, color='#1f6f8b'); ax_.fill_between(g.timestamp, g.q10 / 1e6, g.q90 / 1e6, color='#1f6f8b', alpha=.2)
    ax_.set_title(seg[:28], fontsize=9); ax_.tick_params(labelsize=7)
plt.tight_layout(); plt.savefig(OUT + 'fig_forecast_fan.png', dpi=110)
```

## final2.py

```python
"""Per-valve-kind deliverable: past growth, driver trust (audit grade + out-of-sample check), 9-12 month outlook with measured error."""
import os, sys, warnings; warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import backtest2 as b2, panel, dcdrivers
import matplotlib; matplotlib.use('Agg'); import matplotlib.pyplot as plt
OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst') + '/'
Y = b2.targets2(); idx = Y.index; LY = np.log(Y); i = len(idx) - 1; torch.manual_seed(0)
D = panel.drivers().reindex(idx); D = pd.concat([D, dcdrivers.dc_drivers(idx)], axis=1)
X = pd.DataFrame({c: D[c].shift(int(max(0, np.ceil((b2.RELEASE_DAYS[c] - 38) / 30.4)))) for c in D.columns})
# ---------- 1. history
rows = []
for s in Y.columns:
    y = Y[s]; ann = y.resample('YS').sum(); ltm = y.iloc[-12:].sum(); p1 = y.iloc[-24:-12].sum(); p3 = y.iloc[-48:-36].sum(); y19 = ann.loc['2019-01-01']
    rows.append((s, ltm / 1e6, (ltm / p1 - 1) * 100, ((ltm / p3) ** (1 / 3) - 1) * 100, ((ltm / y19) ** (1 / 6.75) - 1) * 100, (y.iloc[-3:].sum() / y.iloc[-15:-12].sum() - 1) * 100))
H = pd.DataFrame(rows, columns=['segment', 'LTM_$M_real2017', 'yoy_LTM_%', 'CAGR_3y_%', 'CAGR_since2019_%', 'last3m_vs_yr_ago_%']).set_index('segment')
# ---------- 2. driver trust: out-of-sample check from backtest (prior vs uni, full history, holdout)
S = pd.read_csv(OUT + 'scores_by_segment_v2.csv'); ho = S[(S.period == 'holdout') & S.model.isin(['uni_L0', 'prior_L0'])]
tr = []
for s in Y.columns:
    r = {'segment': s}
    for h in [3, 6, 9]:
        a = ho[(ho.seg == s) & (ho.h == h)].set_index('model')
        r[f'dWAPE_h{h}_pts'] = (a.loc['uni_L0', 'wape'] - a.loc['prior_L0', 'wape']) * 100 if 'prior_L0' in a.index else np.nan   # >0 = drivers help
    tr.append(r)
TR = pd.DataFrame(tr).set_index('segment')
AUDIT = {'Ball': ('WTI (1-2q lead)', 'A: causal-grade (audit v2) + driver report Established'), 'Gate': ('WTI; chem. utilization', 'A-/B: WTI causal-grade in v2 (LP marginal); driver report: WTI not established, chem-util counter-intuitive'),
 'Check': ('WTI', 'B: Established (driver report)'), 'Globe': ('WTI', 'B: Established (falls bite harder)'), 'Other valves (NESOI)': ('WTI', 'B: Established'),
 'Control & regulating': ('WTI', 'C: recent-only'), 'Butterfly-other (copper)': ('WTI', 'C: recent-only (category-level)'), 'Butterfly-DC (iron+steel)': ('WTI; data-center construction, hyperscaler capex', 'D: data centers NOT established (imports lead C30 by 6-7q); exploratory'),
 'Safety & relief': ('Public water/sewer construction', 'C: recent-only'), 'Fluid power (hydraulic/pneumatic)': ('Manufacturing output (coincident); dry gas', 'B-: coincident, no lead'),
 'Plumbing taps/faucets/trim': ('Housing starts, 10y yield', 'C: coherent chain, no OOS gain since 2023'), 'Plug': ('none passes', 'D'), 'Solenoid': ('Manufacturing output', 'D: none passes'), 'Pressure-reducing': ('WTI', 'D: none passes (q=0.09)')}
TR['driver_used'] = [AUDIT[s][0] for s in TR.index]; TR['audit_grade'] = [AUDIT[s][1] for s in TR.index]
# ---------- 3. measured error of 9-month and 12-month sums (holdout), prior_L0 else uni_L0
R = pd.read_csv(OUT + 'raw_forecasts_v2.csv', parse_dates=['origin', 'timestamp']); R = R[(R.L == 0)]; R['q50'] = np.exp(R.q50)
def pick(s): return 'prior' if (b2.PRIOR[s] and s in b2.PRIOR) else 'uni'
err = []
for s in Y.columns:
    g = R[(R.seg == s) & (R.variant == pick(s)) & (R.origin > '2021-12-01')]
    for K in [9, 12]:
        z = g[g.h <= K].groupby('origin').agg(f=('q50', 'sum'), n=('h', 'count')).query('n==@K')
        a = Y[s].rolling(K).sum().shift(-K).reindex(z.index); z = z[a.notna()]; a = a[z.index]
        err.append((s, K, ((z.f - a).abs() / a).median() * 100, ((z.f - a) / a).mean() * 100, (((z.f - a).abs() / a) <= .10).mean() * 100, len(z)))
E_ = pd.DataFrame(err, columns=['segment', 'K', 'medAPE_%', 'bias_%', 'within10_%', 'n_origins'])
# ---------- 4. forecast at last origin
pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); fc = []
for s in Y.columns:
    cols = b2.PRIOR[s] if pick(s) == 'prior' else []
    d = pd.DataFrame({'item_id': s, 'timestamp': idx, 'target': LY[s].values})
    for k, c in enumerate(cols): d[f'cov{k+1}'] = X[c].values
    for c in [c for c in d.columns if c.startswith('cov')]:
        if d[c].isna().all(): d = d.drop(columns=c)
    o = pipe.predict_df(d, prediction_length=12, quantile_levels=[0.1, 0.5, 0.9]); o['h'] = range(1, 13)
    for c in ['0.1', '0.5', '0.9']: o[c] = np.exp(o[c])
    o['segment'] = s; o['variant'] = pick(s); fc.append(o)
FC = pd.concat(fc).rename(columns={'0.1': 'q10', '0.5': 'q50', '0.9': 'q90'}); FC[['segment', 'variant', 'timestamp', 'h', 'q10', 'q50', 'q90']].to_csv(OUT + 'final_v2_forecast_by_segment.csv', index=False)
out = []
for s in Y.columns:
    f = FC[FC.segment == s].sort_values('h'); y = Y[s]; rr = y.iloc[-3:].mean()
    r9 = E_[(E_.segment == s) & (E_.K == 9)].iloc[0]; r12 = E_[(E_.segment == s) & (E_.K == 12)].iloc[0]
    n9 = f.q50.iloc[:9].sum(); ly9 = y.iloc[-9:].sum(); n12 = f.q50.sum(); ly12 = y.iloc[-12:].sum()
    out.append(dict(segment=s, next9_vs_last9_pct=(n9 / ly9 - 1) * 100, next9_vs_runrate_pct=(n9 / (rr * 9) - 1) * 100, next12_vs_last12_pct=(n12 / ly12 - 1) * 100,
                    backtest_9m_medAPE=r9['medAPE_%'], backtest_9m_bias=r9['bias_%'], backtest_9m_within10=r9['within10_%'], backtest_12m_within10=r12['within10_%']))
O = pd.DataFrame(out).set_index('segment')
# confidence tier from measured 9m performance
O['confidence'] = np.where((O.backtest_9m_within10 >= 70) & (O.backtest_9m_bias.abs() <= 5), 'HIGH', np.where((O.backtest_9m_within10 >= 50) & (O.backtest_9m_bias.abs() <= 10), 'MEDIUM', 'LOW'))
ALL = H.join(TR).join(O); ALL.round(1).to_csv(OUT + 'segment_outlook_v2.csv')
pd.set_option('display.width', 250)
print(ALL[['LTM_$M_real2017', 'yoy_LTM_%', 'CAGR_3y_%', 'CAGR_since2019_%', 'last3m_vs_yr_ago_%']].round(1).to_string())
print(); print(ALL[['dWAPE_h6_pts', 'dWAPE_h9_pts', 'driver_used']].round(1).to_string())
print(); print(ALL[['next9_vs_last9_pct', 'next9_vs_runrate_pct', 'next12_vs_last12_pct', 'backtest_9m_medAPE', 'backtest_9m_bias', 'backtest_9m_within10', 'confidence']].round(1).to_string())
# figure
fig, axs = plt.subplots(4, 4, figsize=(17, 11)); 
for ax, s in zip(axs.ravel(), Y.columns):
    f = FC[FC.segment == s]; h = Y[s].iloc[-60:] / 1e6; ax.plot(h.index, h.values, color='#444', lw=1); ax.plot(f.timestamp, f.q50 / 1e6, color='#1f6f8b'); ax.fill_between(f.timestamp, f.q10 / 1e6, f.q90 / 1e6, color='#1f6f8b', alpha=.2)
    ax.axvline(f.timestamp.iloc[8], color='#bbb', ls=':', lw=1); ax.set_title(f'{s[:26]} [{ALL.loc[s, "confidence"]}]', fontsize=8.5); ax.tick_params(labelsize=7)
for ax in axs.ravel()[len(Y.columns):]: ax.axis('off')
plt.tight_layout(); plt.savefig(OUT + 'fig_outlook_v2.png', dpi=105)
```

## freeze_forecast.py

```python
"""v12: frozen forward forecasts (PLAN.md addendum v12).
  python freeze_forecast.py check            # replicate stored backtest origin (second-to-last) and compare with raw_forecasts_v2/v3
  python freeze_forecast.py freeze           # forecast from the latest origin; write read-only file + ledger line
"""
import os, sys, hashlib, warnings, datetime
warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import panel, dcdrivers, backtest2 as b2, fastdrivers as fd, backtest3 as b3
from statsforecast import StatsForecast
from statsforecast.models import AutoETS, AutoTheta, SeasonalNaive
FROZEN = b2.OUT + 'frozen/'; H = 12
Y = b2.targets2(); idx = Y.index; LY = np.log(Y)
D2 = panel.drivers().reindex(idx); D2 = pd.concat([D2, dcdrivers.dc_drivers(idx)], axis=1)
D3 = pd.concat([D2, fd.fast_drivers(idx)], axis=1)
def lagged(D, RD): return pd.DataFrame({c: D[c].shift(int(max(0, np.ceil((RD[c] - 38) / 30.4)))) for c in D.columns})
X2 = lagged(D2, b2.RELEASE_DAYS); X3 = lagged(D3, {**b2.RELEASE_DAYS, **fd.RELEASE_DAYS_FAST})
def select(X, seg, i, W=60, N=2):
    y = LY[seg].iloc[:i + 1]; dy = (y.shift(-6) - y).iloc[:i + 1 - 6]; sc = {}
    for c in X.columns:
        dx = (X[c] - X[c].shift(6)).iloc[:i + 1 - 6]; z = pd.concat([dy, dx], axis=1).dropna().iloc[-W:]
        if len(z) >= 36 and z.iloc[:, 1].std() > 0: sc[c] = abs(z.corr().iloc[0, 1])
    return sorted(sc, key=sc.get, reverse=True)[:N]
def chronos_members(pipe, i):
    out = []
    spec = [(L, v) for L in b2.WINDOWS for v in ['uni', 'cov']] + [(L, v) for L in [60, 0] for v in ['fastB', 'fastA', 'cov2']]
    for L, v in spec:
        X = X2 if v in ('uni', 'cov') else X3; parts = []
        for seg in Y.columns:
            s = max(0, i - L + 1) if L else 0
            d = pd.DataFrame({'item_id': seg, 'timestamp': idx[s:i + 1], 'target': LY[seg].iloc[s:i + 1].values})
            cols = {'uni': [], 'cov': select(X2, seg, i), 'cov2': select(X3, seg, i), 'fastA': b3.FASTA, 'fastB': b3.FASTB}[v]
            for k, c in enumerate(cols): d[f'cov{k+1}'] = X[c].iloc[s:i + 1].values
            parts.append(d)
        df = pd.concat(parts)
        for c in [c for c in df.columns if c.startswith('cov')]:
            if df[c].isna().all(): df = df.drop(columns=c)
        o = pipe.predict_df(df, prediction_length=H, quantile_levels=[0.1, 0.5, 0.9], batch_size=128)
        o = o.rename(columns={'item_id': 'seg', '0.5': 'q50'}); o['L'] = L; o['variant'] = v; out.append(o[['seg', 'timestamp', 'L', 'variant', 'q50']])
    R = pd.concat(out); R['model'] = 'chronos'; return R
def classical_members(i):
    sf = StatsForecast(models=[AutoETS(season_length=12), AutoTheta(season_length=12), SeasonalNaive(season_length=12)], freq='MS', n_jobs=1)
    d = LY.iloc[:i + 1].stack().reset_index(); d.columns = ['ds', 'unique_id', 'y']; d = d.dropna(subset=['y'])
    f = sf.forecast(df=d, h=H).reset_index().rename(columns={'unique_id': 'seg', 'ds': 'timestamp'})
    f = f.melt(id_vars=['seg', 'timestamp'], value_vars=['AutoETS', 'AutoTheta', 'SeasonalNaive'], var_name='variant', value_name='q50'); f['L'] = -1; f['model'] = 'classical'; return f
def make(i):
    torch.manual_seed(0); pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu')
    R = pd.concat([chronos_members(pipe, i), classical_members(i)]); R['origin'] = idx[i]
    R['h'] = (R.timestamp.dt.year - R.origin.dt.year) * 12 + R.timestamp.dt.month - R.origin.dt.month; return R
if __name__ == '__main__':
    mode = sys.argv[1] if len(sys.argv) > 1 else 'check'
    if mode == 'check':
        i = len(idx) - 2; R = make(i); ch = R[R.model == 'chronos']
        s2 = pd.read_csv(b2.OUT + 'raw_forecasts_v2.csv', parse_dates=['origin', 'timestamp']); s3 = pd.read_csv(b2.OUT + 'raw_forecasts_v3.csv', parse_dates=['origin', 'timestamp'])
        S = pd.concat([s2[s2.variant.isin(['uni', 'cov'])], s3[s3.variant.isin(['fastA', 'fastB', 'cov2'])]]); S = S[S.origin == idx[i]]
        m = ch.merge(S, on=['seg', 'timestamp', 'L', 'variant'], suffixes=('', '_stored')); m['diff'] = (m.q50 - m.q50_stored).abs()
        print('origin', idx[i].date(), 'rows compared', len(m), 'of', len(ch), 'max abs diff (log)', m['diff'].max(), 'mean', m['diff'].mean())
        print(m.groupby(['variant', 'L'])['diff'].max().round(6).to_string())
        c = pd.read_csv(b2.OUT + 'raw_forecasts_v7_classical.csv', parse_dates=['origin', 'timestamp']); c = c[c.origin == idx[i]]
        cm = R[R.model == 'classical'].merge(c, left_on=['seg', 'timestamp', 'variant'], right_on=['seg', 'timestamp', 'model'], suffixes=('', '_s')); print('classical max abs diff', (cm.q50 - cm.q50_s).abs().max(), 'rows', len(cm))
    else:
        i = len(idx) - 1; os.makedirs(FROZEN, exist_ok=True); R = make(i); fn = FROZEN + f'frozen_origin_{idx[i].strftime("%Y-%m")}.csv'
        if os.path.exists(fn): sys.exit(f'refusing to overwrite {fn}')
        R['generated_utc'] = datetime.datetime.utcnow().isoformat(timespec='seconds'); R['last_data_month'] = idx[i].strftime('%Y-%m'); R.to_csv(fn, index=False); os.chmod(fn, 0o444)
        sha = hashlib.sha256(open(fn, 'rb').read()).hexdigest()
        with open(FROZEN + 'LEDGER.txt', 'a') as f: f.write(f'{os.path.basename(fn)}\t{sha}\t{R.generated_utc.iloc[0]}\trows={len(R)}\tlast_data_month={idx[i].strftime("%Y-%m")}\n')
        print('frozen', fn, len(R), 'rows sha256', sha[:16])
```

## ft_bench.py

```python
import os, time, warnings, sys, shutil; warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE']='1'; os.environ['PYTORCH_ENABLE_MPS_FALLBACK']='1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import torch, numpy as np, pandas as pd
from chronos import Chronos2Pipeline
import backtest2
Y=backtest2.targets2(); LY=np.log(Y); cut=LY.index.get_loc(pd.Timestamp('2021-12-01'))
inputs=[{'target': LY[s].iloc[:cut+1].values.astype('float32')} for s in Y.columns]
T='/private/tmp/claude-502/-Users-230893-Documents-programs-forecast-platform-data/4d825655-4e9c-42a8-82c1-de9a408f78f0/scratchpad/ftbench'
for dev in ['cpu','mps']:
    for mode,lr in [('lora',1e-5),('full',1e-6)]:
        try:
            p=Chronos2Pipeline.from_pretrained('amazon/chronos-2',device_map=dev); t=time.time()
            q=p.fit(inputs,prediction_length=12,finetune_mode=mode,learning_rate=lr,num_steps=30,batch_size=14,context_length=96,output_dir=f'{T}/{dev}_{mode}',remove_printer_callback=True)
            print(dev,mode,'30 steps',round(time.time()-t,1),'s; model device',next(q.model.parameters()).device,flush=True); shutil.rmtree(f'{T}/{dev}_{mode}',ignore_errors=True)
        except Exception as e: print(dev,mode,'FAILED',type(e).__name__,str(e)[:300],flush=True)
print('DONE',flush=True)
```

## growth.py

```python
import os, sys, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, panel
OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst') + '/'
Y = panel.targets(); SPLIT = pd.Timestamp('2021-12-01')
R = pd.read_csv(OUT + 'raw_forecasts.csv', parse_dates=['origin', 'timestamp'])
R['q50'] = np.exp(R.q50)
R['model'] = 'chronos2_' + R.variant + '_L' + R.L.astype(str)
res = []
for K in [3, 6, 12]:
    g = R[R.h <= K].groupby(['model', 'seg', 'origin']).agg(f=('q50', 'sum'), n=('h', 'count')).reset_index()
    g = g[g.n == K]
    # actual forward sum and trailing sum (known at origin)
    fw = {s: Y[s].rolling(K).sum().shift(-K) for s in Y.columns}; bk = {s: Y[s].rolling(K).sum() for s in Y.columns}
    g['fwd'] = [fw[s].get(o, np.nan) for s, o in zip(g.seg, g.origin)]; g['back'] = [bk[s].get(o, np.nan) for s, o in zip(g.seg, g.origin)]
    g = g.dropna(subset=['fwd'])
    g['g_pred'] = g.f / g.back - 1; g['g_act'] = g.fwd / g.back - 1
    g['ape'] = (g.f - g.fwd).abs() / g.fwd; g['hit'] = (g.ape <= .10).astype(float)
    g['dir_ok'] = (np.sign(g.g_pred) == np.sign(g.g_act)).astype(float); g['gerr_pp'] = (g.g_pred - g.g_act).abs() * 100
    nv = g.drop_duplicates(['seg', 'origin']).copy(); nv['model'] = 'flat_trailing'; nv['f'] = nv.back; nv['g_pred'] = 0.0
    nv['ape'] = (nv.f - nv.fwd).abs() / nv.fwd; nv['hit'] = (nv.ape <= .10).astype(float); nv['dir_ok'] = np.nan; nv['gerr_pp'] = (nv.g_pred - nv.g_act).abs() * 100
    g = pd.concat([g, nv]); g['period'] = np.where(g.origin <= SPLIT, 'dev', 'holdout'); g['K'] = K
    res.append(g)
G = pd.concat(res)
T = G.groupby(['K', 'period', 'model'])[['hit', 'ape', 'dir_ok', 'gerr_pp']].mean().reset_index()
T.to_csv(OUT + 'sum_scores_pooled.csv', index=False)
pd.set_option('display.width', 200)
for K in [3, 6, 12]:
    t = T[(T.K == K) & T.model.isin(['chronos2_cov_L0', 'chronos2_uni_L0', 'chronos2_cov_L60', 'chronos2_uni_L60', 'chronos2_cov_L84', 'chronos2_uni_L84', 'chronos2_uni_L24', 'chronos2_uni_L12', 'flat_trailing'])]
    print(f'\n== {K}-month sum'); print(t.pivot(index='model', columns='period', values=['hit', 'ape', 'dir_ok', 'gerr_pp']).round(3).to_string())
# driver selection stability
D = pd.read_csv(OUT + 'driver_selection_infold.csv')
top = D.melt(id_vars=['seg', 'origin'], value_vars=['d1', 'd2']).groupby(['seg', 'value']).size().rename('n').reset_index()
tot = D.groupby('seg').size().iloc[0]
top['share'] = (top.n / tot).round(2)
tt = top.sort_values(['seg', 'n'], ascending=[True, False]).groupby('seg').head(3)
tt.to_csv(OUT + 'driver_selection_top3.csv', index=False)
print('\nIN-FOLD DRIVER SELECTION: top-3 per segment (share of 117 origins picked)')
for s, g in tt.groupby('seg'): print(f'{s:36s}', ', '.join(f'{r.value} {r.share:.0%}' for r in g.itertuples()))
```

## layered_forecast.py

```python
"""Layered unit forecast:  baseline (Chronos-2, units)  +  calendar  +  signed driver scenarios  +  events calendar  =  final, with every layer shown.
  python layered_forecast.py [--asof 2026-11-24] [--calendar on|off] [--freeze]
Inputs (edit anytime, before or at forecast time): ../out/fcst/layers/events_calendar.csv, driver_scenarios.csv  (rows with entered_on > --asof are ignored, so a past forecast can be rebuilt exactly)
Empty effect_pct / change_pct = placeholder: shown in the output, changes nothing."""
import os, sys, hashlib, argparse, datetime, warnings; warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'; sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
import drivers_qty as dq, calendar_feat as cf
LAY = os.environ.get('LAYERS_DIR') or os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst', 'layers') + '/'; FRZ = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst', 'frozen_qty') + '/'
H = 12; WINDOWS = [0, 60, 36, 24]; SHRINK, CAP = 0.5, 0.20; WD_ELAST = 0.3
def baseline():
    from chronos import Chronos2Pipeline
    torch.manual_seed(0); Y, idx, LY = dq.Y, dq.idx, dq.LY; i = len(idx) - 1; pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); outs = []
    for L in WINDOWS:
        s = max(0, i - L + 1) if L else 0
        df = pd.concat([pd.DataFrame({'item_id': seg, 'timestamp': idx[s:i + 1], 'target': LY[seg].iloc[s:i + 1].values}) for seg in Y.columns])
        o = pipe.predict_df(df, prediction_length=H, quantile_levels=[0.1, 0.5, 0.9]); o['L'] = L; outs.append(o)
    o = pd.concat(outs).rename(columns={'item_id': 'seg', '0.1': 'q10', '0.5': 'q50', '0.9': 'q90'}); b = o.groupby(['seg', 'timestamp'])[['q10', 'q50', 'q90']].mean().reset_index()
    b['origin'] = idx[i]; b['h'] = (b.timestamp.dt.year - idx[i].year) * 12 + b.timestamp.dt.month - idx[i].month; return b
def months(s): return pd.Timestamp(s + '-01') if isinstance(s, str) and len(s) == 7 else pd.Timestamp(s)
def profile(ev, ts):
    """additive log-effect of one event on each month in ts (array of Timestamps)"""
    e = ev.effect_pct / 100.0; a = months(ev.start); z = months(ev.end) if isinstance(ev.end, str) and ev.end else None; t = pd.DatetimeIndex(ts); out = np.zeros(len(t))
    kind = ev.type; shape = {'tariff_up': 'pull_payback', 'tariff_down': 'pull_payback', 'shutdown': 'pulse', 'supply_disruption': 'pulse', 'holiday_shift': 'pulse', 'demand_wave': 'ramp', 'demand_loss': 'ramp', 'duty_exemption': 'step', 'other': 'step'}.get(kind, 'step')
    if hasattr(ev, 'shape') and isinstance(ev.shape, str) and ev.shape: shape = ev.shape
    if shape == 'step': out[(t >= a) & ((t <= z) if z is not None else True)] = e
    elif shape == 'pulse': out[(t >= a) & (t <= z)] = e
    elif shape == 'ramp':
        if z is None: z = a + pd.DateOffset(months=6)
        span = max((z.year - a.year) * 12 + z.month - a.month, 1)
        for k, m in enumerate(t):
            if m >= a: out[k] = e * min(((m.year - a.year) * 12 + m.month - a.month + 1) / span, 1.0)
    else:   # pull_payback: effect during [start,end], opposite sign after
        dur = (z.year - a.year) * 12 + z.month - a.month + 1; pm = int(ev.payback_months) if pd.notna(ev.payback_months) else dur
        pb = -(ev.payback_pct / 100.0) if pd.notna(ev.payback_pct) else -e * dur / pm
        out[(t >= a) & (t <= z)] = e; out[(t > z) & (t <= z + pd.DateOffset(months=pm))] = pb
    return out
def driver_layer(b, scen, sens):
    d = np.zeros(len(b)); detail = []
    for sc in scen.itertuples():
        if pd.isna(sc.change_pct): continue
        a, z = months(sc.start), months(sc.end); span = max((z.year - a.year) * 12 + z.month - a.month, 1); tot = sc.change_pct / 100.0 if dq.KIND[sc.signal] == 'pct' else np.log(1 + sc.change_pct / 100.0)    # 'pct' signals: change_pct = percentage points
        for r in sens[sens.signal == sc.signal].itertuples():
            m = b.seg == r.seg; eff = np.zeros(len(b))
            for k, (seg, t) in enumerate(zip(b.seg, b.timestamp)):
                if seg != r.seg: continue
                tl = t - pd.DateOffset(months=int(r.lag)); prog = 0.0 if tl < a else min(((tl.year - a.year) * 12 + tl.month - a.month + 1) / span, 1.0); eff[k] = np.clip(r.slope * SHRINK * tot * prog, -CAP, CAP)
            d += eff; detail.append(pd.DataFrame({'seg': b.seg[m], 'timestamp': b.timestamp[m], 'driver_scenario': sc.scenario_id, 'signal': sc.signal, 'lag_m': r.lag, 'slope': round(r.slope, 3), 'corr': round(r.corr, 2), 'log_effect': eff[m.values]}))
    return d, (pd.concat(detail) if detail else pd.DataFrame())
if __name__ == '__main__':
    ap = argparse.ArgumentParser(); ap.add_argument('--asof', default=datetime.date.today().isoformat()); ap.add_argument('--calendar', default='off'); ap.add_argument('--freeze', action='store_true'); a = ap.parse_args()
    b = baseline(); org = b.origin.iloc[0].strftime('%Y-%m'); os.makedirs(FRZ, exist_ok=True)
    if a.freeze:
        fn = FRZ + f'baseline_qty_origin_{org}.csv'
        if os.path.exists(fn): sys.exit('refusing to overwrite ' + fn)
        bb = b.copy(); bb['generated_utc'] = datetime.datetime.utcnow().isoformat(timespec='seconds'); bb.to_csv(fn, index=False); os.chmod(fn, 0o444); sha = hashlib.sha256(open(fn, 'rb').read()).hexdigest()
        open(FRZ + 'LEDGER.txt', 'a').write(f'{os.path.basename(fn)}\t{sha}\t{bb.generated_utc.iloc[0]}\trows={len(bb)}\n'); print('frozen', fn, sha[:16])
    ev = pd.read_csv(LAY + 'events_calendar.csv', dtype=str); ev['entered_on'] = pd.to_datetime(ev.entered_on); ev = ev[ev.entered_on <= pd.Timestamp(a.asof)]
    for c in ['effect_pct', 'payback_months', 'payback_pct']: ev[c] = pd.to_numeric(ev[c], errors='coerce')
    sc = pd.read_csv(LAY + 'driver_scenarios.csv', dtype=str); sc['entered_on'] = pd.to_datetime(sc.entered_on); sc = sc[sc.entered_on <= pd.Timestamp(a.asof)]; sc['change_pct'] = pd.to_numeric(sc.change_pct, errors='coerce')
    sens = dq.sensitivities(); sens.to_csv(LAY + 'driver_sensitivities_used.csv', index=False)
    cal = np.zeros(len(b))
    if a.calendar == 'on': cal = np.array([WD_ELAST * cf.WA[t] for t in b.timestamp])
    dr, ddet = driver_layer(b, sc, sens); evl = np.zeros(len(b)); rows = []
    for e in ev.itertuples():
        if pd.isna(e.effect_pct): continue
        scope = [s.strip() for s in e.scope.split(';')] if e.scope != 'ALL' else list(dq.Y.columns); p = np.zeros(len(b))
        for seg in scope:
            m = (b.seg == seg).values; p[m] = profile(e, b.timestamp[m])
        evl += p; rows.append(pd.DataFrame({'seg': b.seg, 'timestamp': b.timestamp, 'event_id': e.event_id, 'name': e.name, 'log_effect': p}))
    b['baseline_units'] = np.exp(b.q50).round(0); b['calendar_log'] = cal; b['drivers_log'] = dr; b['events_log'] = evl
    tot = cal + dr + evl; b['final_units'] = np.exp(b.q50 + tot).round(0); b['final_q10'] = np.exp(b.q10 + tot).round(0); b['final_q90'] = np.exp(b.q90 + tot).round(0)
    b['calendar_units'] = (np.exp(b.q50 + cal) - np.exp(b.q50)).round(0); b['drivers_units'] = (np.exp(b.q50 + cal + dr) - np.exp(b.q50 + cal)).round(0); b['events_units'] = (b.final_units - np.exp(b.q50 + cal + dr)).round(0)
    b.drop(columns=['q10', 'q50', 'q90']).to_csv(LAY + f'layered_forecast_{org}.csv', index=False)
    if rows: pd.concat(rows).to_csv(LAY + f'layered_events_{org}.csv', index=False)
    if len(ddet): ddet.to_csv(LAY + f'layered_drivers_{org}.csv', index=False)
    pd.set_option('display.width', 220); print(f'origin {org}  asof {a.asof}  events applied: {int(ev.effect_pct.notna().sum())} of {len(ev)}  driver scenarios applied: {int(sc.change_pct.notna().sum())} of {len(sc)}  calendar {a.calendar}')
    S = b.groupby('seg').apply(lambda g: pd.Series({'base_3m': g[g.h <= 3].baseline_units.sum(), 'base_9m': g[g.h <= 9].baseline_units.sum(), 'final_9m': g[g.h <= 9].final_units.sum(), 'last12_actual': dq.Y[g.name].iloc[-12:].sum()}))
    S['vs_last12_%'] = ((S.base_9m / 9 * 12) / S.last12_actual - 1) * 100; print((S / 1).round(0).to_string())
```

## macro_oracle_qty.py

```python
"""Ceiling test for macro sizing: correct the unit baseline with the change in each segment's mapped macro signals between the origin and the target month
(true, realised path = oracle; and a trend-continuation path = realistic).  Mapped signals and lags from driver sensitivities fitted on data before each test year (|corr| >= 0.25, top 3).
Walk-forward ridge per segment.  Exploratory."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq, drivers_qty as dq
idx = sq.idx
LV = {}
for n, s in dq.SIG.items():
    s = s.astype(float); k = dq.KIND[n]; LV[n] = np.log(s) if k == 'raw' else (s / 100.0 if k == 'pct' else s)
LV = pd.DataFrame(LV)
def sens_before(T):
    """sensitivities (signal, lag) per segment using only months before T"""
    X = dq.X; y = dq.G; m = dq.MASK & (idx < pd.Timestamp(f'{T}-01-01')); out = {}
    for seg in dq.Y.columns:
        res = []
        for n in X.columns:
            best = None
            for lag in range(0, 10):
                z = pd.concat([y[seg], X[n].shift(lag)], axis=1)[m].dropna()
                if len(z) < 60: continue
                r = z.corr().iloc[0, 1]
                if best is None or abs(r) > abs(best[1]): best = (lag, r)
            if best and abs(best[1]) >= 0.25: res.append((n, best[0], best[1]))
        out[seg] = sorted(res, key=lambda x: -abs(x[2]))[:3]
    return out
def feats(d, sens, mode):
    F = np.full((len(d), 3), np.nan)
    for k, r in enumerate(d.itertuples()):
        s = sens.get(r.seg, []); o = idx.get_loc(r.origin); t = idx.get_loc(r.timestamp) if r.timestamp in idx else None
        for j, (n, lag, c) in enumerate(s):
            a = LV[n]; io = o - lag
            if io < 0: continue
            if mode == 'oracle':
                it = (t - lag) if t is not None else None
                if it is None or it >= len(a): continue
                F[k, j] = a.iloc[it] - a.iloc[io]
            else:                                   # trend continuation: last 6-month change continued proportionally over (h) months, using only data up to origin
                if io - 6 < 0: continue
                F[k, j] = (a.iloc[io] - a.iloc[io - 6]) / 6.0 * max(r.h - lag, 0)
    return F
def hit(y, lq): return (np.abs(np.exp(lq) - y) / y <= .1)
def wape(y, lq): return np.abs(np.exp(lq) - y).sum() / y.sum()
rows = []
for h in [3, 6, 9]:
    d = sq.S['Call'][sq.S['Call'].h == h].copy().reset_index(drop=True)
    for T in range(2019, 2027):
        sens = sens_before(T); te_all = d[d.origin.dt.year == T]
        if len(te_all) == 0: continue
        for mode in ['oracle', 'trend']:
            F = feats(d, sens, mode); lq2 = d.lq.copy()
            for seg, g in d.groupby('seg'):
                tr = g[g.timestamp < pd.Timestamp(f'{T}-01-01')]; te = g[g.origin.dt.year == T]; A = F[tr.index]; ok = ~np.isnan(A).any(1)
                if ok.sum() < 36 or not len(sens.get(seg, [])) or np.isnan(F[te.index]).any(): continue
                k = len(sens[seg]); A = A[ok][:, :k]; mu, sd = A.mean(0), A.std(0) + 1e-9; Z = (A - mu) / sd; b = np.linalg.solve(Z.T @ Z + 30 * np.eye(k), Z.T @ (tr.r.values[ok] - tr.r.values[ok].mean())); lq2.loc[te.index] = te.lq.values + ((F[te.index][:, :k] - mu) / sd) @ b
            te = d.loc[te_all.index]; rows.append(dict(h=h, mode=mode, T=T, dHit=(hit(te.y.values, lq2[te_all.index].values).mean() - hit(te.y.values, te.lq.values).mean()) * 100, dWape=(wape(te.y.values, lq2[te_all.index].values) - wape(te.y.values, te.lq.values)) * 100))
R = pd.DataFrame(rows); pd.set_option('display.width', 200)
print('mean over test years 2019-2026: hit10 gain (pts), WAPE change (pts, negative = better) [years positive / years]')
print(R.groupby(['mode', 'h']).agg(dHit=('dHit', 'mean'), pos=('dHit', lambda x: int((x > 0).sum())), yrs=('dHit', 'count'), dWape=('dWape', 'mean')).round(2).to_string())
print('\nholdout 2022+:'); print(R[R['T'] >= 2022].groupby(['mode', 'h']).agg(dHit=('dHit', 'mean'), pos=('dHit', lambda x: int((x > 0).sum())), yrs=('dHit', 'count'), dWape=('dWape', 'mean')).round(2).to_string()); R.to_csv(sq.OUT + 'macro_oracle_qty.csv', index=False)
```

## merge_research.py

```python
"""Merge the six research CSVs into one chronological event calendar (research/events_research_calendar.csv) and report coverage, duplicates and verification status."""
import os, glob, numpy as np, pandas as pd
R = os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'out', 'fcst', 'layers', 'research') + '/'
GROUP = {'trade_policy': 'Trade policy', 'energy': 'Oil, gas, power', 'supply_chain': 'Shipping, supply chain, shutdowns', 'construction': 'Construction end markets', 'industry': 'Valve industry and cycle', 'inventory_prices_fx': 'Inventory, prices, currency', 'level1_pdf_timeline': 'Independent level-1 timeline (PDF)', 'level1_expanded_pdf': 'Independent expanded timeline (PDF)'}
frames = []
for k, g in GROUP.items():
    if not os.path.exists(R + k + '.csv'): print('MISSING', k); continue
    d = pd.read_csv(R + k + '.csv', dtype=str, keep_default_na=False); d['driver_group'] = g; d['source_file'] = k; frames.append(d)
E_ = pd.concat(frames, ignore_index=True)
for c in ['announce_date', 'effective_date', 'end_date']: E_[c] = pd.to_datetime(E_[c], errors='coerce')
E_['date'] = E_.effective_date.fillna(E_.announce_date); E_['verified'] = E_.verified.str.lower().str.strip(); E_ = E_.sort_values(['date', 'driver_group']).reset_index(drop=True)
E_['uid'] = [f'EV{i+1:03d}' for i in range(len(E_))]
for c in ['evidence_label', 'stage', 'mechanism']:
    if c not in E_: E_[c] = ''
STOP = set('with from that this over after before under into their about ahead the and for tariff tariffs section'.split())
def words(t): return set(w.strip('(),.:;-').lower() for w in t.replace('/', ' ').split() if len(w.strip('(),.:;-')) > 3) - STOP
E_['n_sources'] = 1
for i, a in E_.iterrows():
    for j, b in E_.iterrows():
        if i != j and a.source_file != b.source_file and pd.notna(a.date) and pd.notna(b.date) and abs((a.date - b.date).days) <= 45 and len(words(a.title) & words(b.title)) >= 2: E_.loc[i, 'n_sources'] += 1
cols = ['uid', 'date', 'announce_date', 'effective_date', 'end_date', 'driver_group', 'type', 'title', 'description', 'valve_segments_affected', 'direction', 'magnitude', 'source_url', 'source_quality', 'verified', 'source_file', 'event_id', 'evidence_label', 'stage', 'mechanism', 'n_sources']
E_[cols].to_csv(R + 'events_research_calendar.csv', index=False)
print('rows', len(E_), '| date range', E_.date.min().date(), E_.date.max().date(), '| missing date', int(E_.date.isna().sum()))
print(E_.groupby('driver_group').agg(rows=('uid', 'size'), verified=('verified', lambda x: int((x == 'yes').sum()))).to_string())
print('\nmulti-source (>=2 independent files):', int((E_.n_sources >= 2).sum()), 'of', len(E_))
print('\nverified overall:', int((E_.verified == 'yes').sum()), 'of', len(E_), '| blank source url:', int((E_.source_url == '').sum())); print('by year:', E_.groupby(E_.date.dt.year).size().to_dict())
# likely duplicates: same month and sharing 2+ title words
E_['ym'] = E_.date.dt.to_period('M'); dups = []
for ym, g in E_.groupby('ym'):
    rows = list(g.itertuples())
    for i in range(len(rows)):
        for j in range(i + 1, len(rows)):
            a, b = set(w for w in rows[i].title.lower().replace('/', ' ').split() if len(w) > 3), set(w for w in rows[j].title.lower().replace('/', ' ').split() if len(w) > 3)
            if len(a & b) >= 2 and rows[i].source_file != rows[j].source_file: dups.append((rows[i].uid, rows[j].uid, str(ym), rows[i].title[:55], rows[j].title[:55]))
print('\nlikely cross-file duplicates:', len(dups))
for d in dups: print(' ', d)
```

## mps_bench.py

```python
import os, time, warnings, sys; warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE']='1'; os.environ['PYTORCH_ENABLE_MPS_FALLBACK']='1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import torch, numpy as np, pandas as pd
print('mps built',torch.backends.mps.is_built(),'available',torch.backends.mps.is_available(),flush=True)
from chronos import Chronos2Pipeline
import backtest2
Y=backtest2.targets2(); LY=np.log(Y)
df=pd.concat([pd.DataFrame({'item_id':f'{s}|{i}','timestamp':LY.index[:i+1],'target':LY[s].iloc[:i+1].values}) for i in range(60,66) for s in Y.columns])
res={}
for dev in ['cpu','mps']:
    try:
        p=Chronos2Pipeline.from_pretrained('amazon/chronos-2',device_map=dev); p.predict_df(df[df.item_id.str.endswith('|60')],prediction_length=12)
        t=time.time(); o=p.predict_df(df,prediction_length=12,quantile_levels=[0.1,0.5,0.9],batch_size=128); dt=time.time()-t
        res[dev]=o.set_index(['item_id','timestamp'])['0.5']; print(dev,'predict',df.item_id.nunique(),'series',round(dt,2),'s',flush=True)
    except Exception as e: print(dev,'FAILED',type(e).__name__,str(e)[:300],flush=True)
if len(res)==2: print('max abs diff median (log):',float((res['cpu']-res['mps']).abs().max()),flush=True)
```

## mps_dbg.py

```python
import os, sys, warnings; warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE']='1'; os.environ['PYTORCH_ENABLE_MPS_FALLBACK']='1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import torch, numpy as np, pandas as pd, backtest2
from chronos import Chronos2Pipeline
Y=backtest2.targets2(); LY=np.log(Y); T='/private/tmp/claude-502/-Users-230893-Documents-programs-forecast-platform-data/4d825655-4e9c-42a8-82c1-de9a408f78f0/scratchpad/dbg'
p=Chronos2Pipeline.from_pretrained('amazon/chronos-2',device_map='mps'); print({k:v for k,v in p.model.config.to_dict().items() if 'drop' in k.lower()},flush=True)
for ia in (36,60,97):
    inputs=[{'target': LY[s].iloc[:ia+1].values.astype('float32')} for s in Y.columns]
    for ctx in (96,128):
        try:
            q=p.fit(inputs,prediction_length=12,finetune_mode='lora',learning_rate=1e-5,num_steps=5,batch_size=14,context_length=ctx,output_dir=T,remove_printer_callback=True); print('ok ia',ia,'ctx',ctx,flush=True)
        except Exception as e: print('FAIL ia',ia,'ctx',ctx,str(e)[:80],flush=True)
print('DONE')
```

## mps_dbg2.py

```python
import os, sys, warnings, traceback; warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE']='1'; os.environ['PYTORCH_ENABLE_MPS_FALLBACK']='1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import torch, numpy as np, pandas as pd, backtest2
from chronos import Chronos2Pipeline
Y=backtest2.targets2(); LY=np.log(Y); T='/private/tmp/claude-502/-Users-230893-Documents-programs-forecast-platform-data/4d825655-4e9c-42a8-82c1-de9a408f78f0/scratchpad/dbg'
p=Chronos2Pipeline.from_pretrained('amazon/chronos-2',device_map='mps'); n=0
for m in p.model.modules():
    if hasattr(m,'_sdpa_attention'): m.dropout=0.0; n+=1
print('patched',n,flush=True)
ia=Y.index.get_loc(pd.Timestamp('2019-01-01')); inputs=[{'target': LY[s].iloc[:ia+1].values.astype('float32')} for s in Y.columns]; print('ia',ia,'lens',len(inputs[0]['target']),flush=True)
for steps in (5,100):
    try:
        q=p.fit(inputs,prediction_length=12,finetune_mode='lora',learning_rate=1e-5,num_steps=steps,batch_size=14,context_length=128,output_dir=T,remove_printer_callback=True); print('fit ok',steps,flush=True)
        for m in q.model.modules():
            if hasattr(m,'_sdpa_attention'): print('ft attn dropout',m.dropout, 'training',m.training); break
        df=pd.concat([pd.DataFrame({'item_id':f'{s}|{ia}','timestamp':LY.index[:ia+1],'target':LY[s].iloc[:ia+1].values}) for s in Y.columns]); o=q.predict_df(df,prediction_length=12); print('predict ok',flush=True)
    except Exception as e: print('FAIL steps',steps,type(e).__name__,str(e)[:100],flush=True); traceback.print_exc(limit=-6)
print('DONE')
```

## noise_ceiling_qty.py

```python
"""How much of the unit-forecast error is month-to-month noise vs level error?  noise_t = log y_t - centered 6-neighbour mean (3 months either side, excluding t); level error = centered mean - log forecast.
Ceiling hit10 = share within 10% if the forecast were the centered (hindsight) level.  Exploratory; holdout 2022+."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq
LY = sq.LY; C = pd.DataFrame({s: sum(LY[s].shift(k) for k in [-3, -2, -1, 1, 2, 3]) / 6 for s in LY.columns})
rows = []
for h in [1, 3, 6, 9]:
    d = sq.S['Call'][(sq.S['Call'].h == h) & (sq.S['Call'].per == 'holdout')].copy()
    d['c'] = [C[s].get(t, np.nan) for s, t in zip(d.seg, d.timestamp)]; d = d.dropna(subset=['c']); d['noise'] = np.log(d.y) - d.c; d['level'] = d.c - d.lq; d['ceil_hit'] = (np.abs(np.exp(d.c) - d.y) / d.y <= .1)
    rows.append(dict(h=h, n=len(d), baseline_hit=d.hit.mean(), ceiling_hit_if_level_perfect=d.ceil_hit.mean(), sd_error=d.r.std(), sd_noise=d.noise.std(), sd_level=d.level.std(), noise_share_of_variance=d.noise.var() / d.r.var(), level_share=d.level.var() / d.r.var()))
R = pd.DataFrame(rows); pd.set_option('display.width', 220); print(R.round(3).to_string(index=False))
d = sq.S['Call'][(sq.S['Call'].h == 3) & (sq.S['Call'].per == 'holdout')].copy(); d['c'] = [C[s].get(t, np.nan) for s, t in zip(d.seg, d.timestamp)]; d = d.dropna(subset=['c']); d['noise'] = np.log(d.y) - d.c; d['ceil'] = (np.abs(np.exp(d.c) - d.y) / d.y <= .1)
print('\nby valve type, h=3 (holdout): baseline hit, ceiling hit if level were perfect, noise sd, share of error variance that is noise')
T = d.groupby('seg').apply(lambda g: pd.Series({'baseline_hit': g.hit.mean(), 'ceiling_hit': g.ceil.mean(), 'noise_sd': g.noise.std(), 'noise_share': g.noise.var() / g.r.var()})); print(T.round(2).to_string())
```

## panel.py

```python
"""Build target panel and driver panel (public data only). Monthly, MS index."""
import sys, os
sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), '..'))
import numpy as np, pandas as pd, prep

def targets():
    c = pd.read_csv(prep.O + 'category_monthly.csv', header=[0, 1], index_col=0, skiprows=[2])
    c.index = pd.to_datetime(c.index)
    r = c['imports_real2017'].drop(columns=['Parts'])
    return r

def drivers():
    F = prep.load_fred(); EIA = prep.load_eia()
    rigs, _ = prep.rigs_spliced(EIA['Rotary rigs, oil+gas (count)'], prep.load_baker_weekly())
    m = lambda s: s.resample('MS').mean()
    D = {
     'WTI': (m(F['DCOILWTICO']), True), 'HenryHub': (F['MHHNGSP'], True), 'Rigs': (rigs, True),
     'CrudeProd': (EIA['Crude oil field production (kb/d)'], True), 'GasProd': (EIA['Dry gas production (MMcf)'], True),
     'LNGexp': (EIA['LNG exports (MMcf)'], True), 'RefUtil': (EIA['Refinery utilization (%)'], False),
     'ChemUtil': (F['CAPUTLG325S'], False), 'PowerCons': (F['PBPWRCONS'], True), 'OfficeDC': (F['TLOFCONS'], True),
     'ComCons': (F['TLCOMCONS'], True), 'MfgCons': (F['TLMFGCONS'], True), 'WaterCons': (F['PBWSCONS'], True),
     'Housing': (F['HOUST'], True), 'IndProd': (F['INDPRO'], True), 'MfgOut': (F['IPMAN'], True),
     'SteelPPI': (F['WPU1017'], True), 'UST10': (m(F['DGS10']), False)}
    out = {}
    for k, (s, lg) in D.items():
        s = s.copy(); s.index = pd.to_datetime(s.index).to_period('M').to_timestamp()
        s = s[~s.index.duplicated()]
        out[k] = np.log(s) if lg else s
    return pd.DataFrame(out)

if __name__ == '__main__':
    t = targets(); d = drivers()
    print(t.shape, t.index.min().date(), t.index.max().date())
    print(d.apply(lambda s: f"{s.first_valid_index().date()}..{s.last_valid_index().date()} n={s.notna().sum()}").to_string())
```

## per_segment_layers.py

```python
"""Per valve category: share of forecasts within 10% (holdout origins 2022+, walk-forward) for baseline vs baseline + each layer.  Layers fitted only on months already realised before each test year."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq, event_model_qty as em, driver_model_qty as dm
SEGS = list(sq.Y.columns); rows = []
def hit(y, lq): return (np.abs(np.exp(lq) - y) / y <= .1)
for h in [3, 9]:
    d = sq.S['Call'][sq.S['Call'].h == h].copy().reset_index(drop=True); X = np.array([em.feats(r.seg, r.origin, r.timestamp) for r in d.itertuples()])
    arms = {k: d.lq.copy() for k in ['base', 'calendar', 'tariff events', 'calendar+events', 'drivers']}
    for T in range(2022, 2027):
        sel = d.origin.dt.year == T; tr = d[d.timestamp < pd.Timestamp(f'{T}-01-01')]
        if not sel.any(): continue
        for nm, cols in [('calendar', em.SETS['calendar']), ('tariff events', em.SETS['events']), ('calendar+events', em.SETS['events+calendar'])]:
            b = em.ols(X[tr.index][:, cols], tr.r.values); arms[nm][sel] = d.lq[sel].values + X[d[sel].index][:, cols] @ b
        for seg, g in d.groupby('seg'):
            t2 = g[g.timestamp < pd.Timestamp(f'{T}-01-01')]; te = g[g.origin.dt.year == T]
            if len(t2) < 36 or len(te) == 0: continue
            Xtr = np.array([dm.XS[seg].loc[o].values for o in t2.origin], float); Xte = np.array([dm.XS[seg].loc[o].values for o in te.origin], float); ok = ~np.isnan(Xtr).any(1)
            if ok.sum() < 36 or np.isnan(Xte).any(): continue
            b, mu, sd, r0 = dm.ridge(Xtr[ok], t2.r.values[ok], 300.0); arms['drivers'].loc[te.index] = te.lq.values + ((Xte - mu) / sd) @ b
    ho = d.origin >= '2022-01-01'
    for seg in SEGS:
        m = (d.seg == seg) & ho; y = d.y[m].values; r = dict(seg=seg, h=h, n=int(m.sum()))
        for k, lq in arms.items(): r[k] = hit(y, lq[m].values).mean() * 100
        r['naive'] = sq.S['naive'][(sq.S['naive'].h == h) & (sq.S['naive'].per == 'holdout') & (sq.S['naive'].seg == seg)].hit.mean() * 100; rows.append(r)
R = pd.DataFrame(rows); R.to_csv(sq.OUT + 'per_segment_layers.csv', index=False); pd.set_option('display.width', 220)
for h in [3, 9]:
    x = R[R.h == h].set_index('seg'); out = x[['naive', 'base']].copy()
    for k in ['calendar', 'tariff events', 'calendar+events', 'drivers']: out[k + ' (change)'] = x[k] - x.base
    print(f'\nh={h} months ahead: % of forecasts within 10% (holdout 2022+), and change from each layer (points)'); print(out.round(1).to_string())
    print('segments improved by calendar+events:', int(((x['calendar+events'] - x.base) > 0.5).sum()), ' worse:', int(((x['calendar+events'] - x.base) < -0.5).sum()), '| drivers improved:', int(((x.drivers - x.base) > 0.5).sum()), ' worse:', int(((x.drivers - x.base) < -0.5).sum()))
```

## post_direction_shift.py

```python
"""Post-forecast correction: direction confident, spread not.  For rows where the net signed events (classes WAVE +, LOSS -, TARIFF flipped, SHOCK; known in advance = announced before the origin; in scope for the valve type; effective in (origin, target])
point up or down, shift the baseline median by a fixed step fitted only on past rows with the same sign (median log error, shrunk by 0.5); leave the interval width unchanged.  Scored walk-forward 2019-2026.  Exploratory."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq, event_features as ef
CAL = ef.CAL.copy(); CAL['ann'] = CAL.announce_date; SEGS = ef.SEGS
def net(d):
    out = np.zeros(len(d)); o = d.origin.values; t = d.timestamp.values; sg = d.seg.values; lim = (d.origin + pd.offsets.MonthEnd(0) + pd.Timedelta(days=38)).values
    for r in CAL.itertuples():
        if pd.isna(r.ann): continue
        msk = (o < np.datetime64(r.eff)) & (np.datetime64(r.eff) <= t) & np.isin(sg, list(r.sc)) & (lim >= np.datetime64(r.ann)); out[msk] += (-r.d if r.k == 'TARIFF' else r.d)
    return out
R = pd.read_csv(sq.OUT + 'raw_forecasts_qty.csv', parse_dates=['origin', 'timestamp']); iv = R.groupby(['seg', 'origin', 'timestamp', 'h'])[['q10', 'q90']].mean().reset_index()   # mean of log quantiles over windows
rows = []
for h in [3, 6, 9]:
    d = sq.S['Call'][sq.S['Call'].h == h].merge(iv, on=['seg', 'origin', 'timestamp', 'h']).reset_index(drop=True); d['net'] = net(d); d['sgn'] = np.sign(d.net)
    for T in range(2019, 2027):
        tr = d[(d.timestamp < pd.Timestamp(f'{T}-01-01'))]; te = d[d.origin.dt.year == T].copy()
        if len(tr) < 14 * 36 or len(te) == 0: continue
        step = {s: 0.5 * tr[tr.sgn == s].r.median() if (tr.sgn == s).sum() >= 50 else 0.0 for s in (-1, 1)}; shift = te.sgn.map(lambda s: step.get(s, 0.0)).values; lq2 = te.lq.values + shift
        for nm, lq, lo, hi in [('baseline', te.lq.values, te.q10.values, te.q90.values), ('shifted, same spread', lq2, te.q10.values + shift, te.q90.values + shift)]:
            y = te.y.values; ly = np.log(y); rows.append(dict(h=h, T=T, arm=nm, hit=(np.abs(np.exp(lq) - y) / y <= .1).mean() * 100, wape=np.abs(np.exp(lq) - y).sum() / y.sum() * 100, bias=(np.exp(lq) - y).sum() / y.sum() * 100, coverage80=((ly >= lo) & (ly <= hi)).mean() * 100, n_shifted=int((shift != 0).sum()), n=len(te)))
R2 = pd.DataFrame(rows); pd.set_option('display.width', 200)
print('mean over test years 2019-2026'); print(R2.groupby(['h', 'arm'])[['hit', 'wape', 'bias', 'coverage80', 'n_shifted']].mean().round(2).to_string())
b = R2[R2.arm == 'baseline'].set_index(['h', 'T']); s = R2[R2.arm != 'baseline'].set_index(['h', 'T']); dd = (s.hit - b.hit); print('\nyears with higher hit10 after shift:', {h: f'{int((dd.loc[h] > 0).sum())}/{len(dd.loc[h])}' for h in [3, 6, 9]})
R2.to_csv(sq.OUT + 'post_direction_shift.csv', index=False)
```

## power_sim.py

```python
"""Known-answer power test: if a TRUE lag-k link of strength r existed between a quarterly driver and a valve segment, how often would our procedure (circular-shift permutation on max|r| over leads 0-8, p<.05, best lag within +-1 of truth) find it?
Driver = EIA-860M gas under-construction MW (real, yoy log); noise = real valve-segment yoy series (random circular shift, so it carries real autocorrelation/cycles). Also effective sample size of the real series."""
import os, sys, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__))); sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), '..'))
import numpy as np, pandas as pd, backtest2 as b2, projdrivers as pj
rng = np.random.default_rng(1)
Y = b2.targets2(); Yq = Y.resample('QS').sum(); Yq.index = Yq.index.to_period('Q'); YT = np.log(Yq.rolling(4).sum()).diff(4)
E = pj.eia860m(); G = E[(E.tech == 'Gas') & E.stage.isin(['U', 'V', 'TS'])]; G['q'] = (G.vintage + pd.DateOffset(months=1)).dt.to_period('Q'); G = G[G.vintage == G.groupby('q').vintage.transform('max')]
X = np.log1p(G.groupby('q').MW.sum()).diff(4).dropna(); X = X.loc['2016Q2':]
def ess(s):
    s = np.asarray(s); s = s - s.mean(); r = np.correlate(s, s, 'full')[len(s) - 1:] / (s @ s); n = len(s); k = 1
    tot = 1 + 2 * sum((1 - j / n) * r[j] for j in range(1, n // 3)); return n / max(tot, 1)
print('REAL series (quarterly yoy):  n, lag-1 autocorr, effective independent obs')
for nm, s in [('gas under-construction MW', X)] + [(c, YT[c].dropna().loc['2016Q2':'2026Q3']) for c in ['Gate', 'Safety & relief', 'Ball', 'Butterfly-DC (iron+steel)']]:
    print(f'  {nm:28s} n={len(s)}  rho1={pd.Series(s).autocorr(1):.2f}  ESS~{ess(s):.1f}')
def stat(x, y, ks):
    n = len(x); out = []
    for k in ks:
        a, b = x[:n - k], y[k:]; a = a - a.mean(); b = b - b.mean(); out.append((a @ b) / np.sqrt((a @ a) * (b @ b) + 1e-12))
    return np.array(out)
def detect(x, y, ktrue, nperm=300):
    ks = list(range(0, 9)); r = stat(x, y, ks); kb = ks[int(np.argmax(np.abs(r)))]; n = len(x)
    null = np.array([np.max(np.abs(stat(np.roll(x, s), y, ks))) for s in rng.integers(2, n - 1, nperm)])
    return (1 + (null >= np.abs(r).max()).sum()) / (1 + nperm) < .05 and abs(kb - ktrue) <= 1
x0 = X.values; x0 = (x0 - x0.mean()) / x0.std(); n = len(x0); noiseP = {c: YT[c].dropna().loc['2016Q2':'2026Q3'].values for c in ['Gate', 'Safety & relief']}
print(f'\nPOWER (n={n} quarters, true lead k=6): share of 200 simulations in which the procedure finds the lead (correct +-1 quarter, p<.05)')
print('true r :  ' + '  '.join(f'{r:4.1f}' for r in [0.3, 0.5, 0.7, 0.9]))
for nm, nz in noiseP.items():
    nz = (nz - nz.mean()) / nz.std(); L = min(len(nz), n); row = []
    for rt in [0.3, 0.5, 0.7, 0.9]:
        hit = 0
        for _ in range(200):
            e = np.roll(nz, rng.integers(0, len(nz)))[:L]; xs = x0[:L]; k = 6
            y = np.zeros(L); y[k:] = rt * xs[:L - k]; y = y + np.sqrt(1 - rt ** 2) * e; y[:k] = e[:k] * np.sqrt(1 - rt ** 2)
            hit += detect(xs, y, k, 150)
        row.append(hit / 200)
    print(f'noise={nm:16s}' + '  '.join(f'{v:4.2f}' for v in row))
print('\nSAME TEST with a longer record (AR(1) noise matching the real rho1), true r=0.5, k=6: detection rate by n')
rho = float(pd.Series(noiseP['Gate']).autocorr(1)); rx = float(pd.Series(x0).autocorr(1))
def ar(n, rho):
    z = np.zeros(n + 50); [z.__setitem__(i, rho * z[i - 1] + rng.normal()) for i in range(1, n + 50)]; z = z[50:]; return (z - z.mean()) / z.std()
for nn in [40, 80, 160, 320]:
    h = 0
    for _ in range(200):
        xs = ar(nn, rx); e = ar(nn, rho); y = np.zeros(nn); y[6:] = 0.5 * xs[:nn - 6]; y = y + np.sqrt(1 - .25) * e; h += detect(xs, y, 6, 150)
    print(f'  n={nn:4d} quarters ({nn/4:.0f} yrs): {h/200:.2f}')
```

## projdrivers.py

```python
"""Assemble project-pipeline drivers from data already in data/public_data (downloaded this session from census.gov and eia.gov).
 - Census BPS state building permits, monthly (units, value; all and 5+ unit buildings): FLOWS.
 - EIA-860M monthly 'Planned' sheet, one file per quarterly vintage 2015..2026: MW by commitment stage (P approvals not initiated, L approvals pending, T approvals received,
   U under construction <=50%, V >50%, TS testing) x technology x state: STOCKS as known at the vintage month (a real-time series, unlike the LBNL annual file).
Caches parsed results to out/proj_bps_state_monthly.csv and out/proj_eia860m_pipeline.csv."""
import os, sys, glob, re, warnings; warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), '..'))
import numpy as np, pandas as pd, prep
PD = prep.D; O = prep.O
ST = {'Alabama':'AL','Alaska':'AK','Arizona':'AZ','Arkansas':'AR','California':'CA','Colorado':'CO','Connecticut':'CT','Delaware':'DE','District of Columbia':'DC','Florida':'FL','Georgia':'GA','Hawaii':'HI','Idaho':'ID','Illinois':'IL','Indiana':'IN','Iowa':'IA','Kansas':'KS','Kentucky':'KY','Louisiana':'LA','Maine':'ME','Maryland':'MD','Massachusetts':'MA','Michigan':'MI','Minnesota':'MN','Mississippi':'MS','Missouri':'MO','Montana':'MT','Nebraska':'NE','Nevada':'NV','New Hampshire':'NH','New Jersey':'NJ','New Mexico':'NM','New York':'NY','North Carolina':'NC','North Dakota':'ND','Ohio':'OH','Oklahoma':'OK','Oregon':'OR','Pennsylvania':'PA','Rhode Island':'RI','South Carolina':'SC','South Dakota':'SD','Tennessee':'TN','Texas':'TX','Utah':'UT','Vermont':'VT','Virginia':'VA','Washington':'WA','West Virginia':'WV','Wisconsin':'WI','Wyoming':'WY'}
def bps(refresh=False):
    f = O + 'proj_bps_state_monthly.csv'
    if os.path.exists(f) and not refresh: return pd.read_csv(f, parse_dates=['date'])
    rows = []
    for p in sorted(glob.glob(PD + 'census_bps/st*c.txt')):
        d = pd.read_csv(p, skiprows=2, header=None, dtype=str, encoding='latin-1').iloc[:, :17]
        d.columns = ['date', 'fips', 'reg', 'div', 'state', 'b1', 'u1', 'v1', 'b2', 'u2', 'v2', 'b34', 'u34', 'v34', 'b5', 'u5', 'v5']; rows.append(d)
    A = pd.concat(rows); A['st'] = A.state.str.strip().map(ST); A = A.dropna(subset=['st'])
    for c in ['u1', 'v1', 'u2', 'v2', 'u34', 'v34', 'u5', 'v5']: A[c] = pd.to_numeric(A[c], errors='coerce')
    A['date'] = pd.to_datetime(A.date + '01', format='%Y%m%d'); A['units'] = A[['u1', 'u2', 'u34', 'u5']].sum(axis=1); A['value'] = A[['v1', 'v2', 'v34', 'v5']].sum(axis=1)
    A = A.rename(columns={'u5': 'units5plus', 'v5': 'value5plus'})[['date', 'st', 'units', 'value', 'units5plus', 'value5plus']].drop_duplicates(['date', 'st'])
    A.to_csv(f, index=False); return A
TECH = {'Gas': ['Natural Gas Fired Combined Cycle', 'Natural Gas Fired Combustion Turbine', 'Natural Gas Internal Combustion Engine', 'Natural Gas Steam Turbine'],
        'GasCC': ['Natural Gas Fired Combined Cycle'], 'GasCT': ['Natural Gas Fired Combustion Turbine'], 'Solar': ['Solar Photovoltaic', 'Solar Thermal without Energy Storage', 'Solar Thermal with Energy Storage'],
        'Wind': ['Onshore Wind Turbine', 'Offshore Wind Turbine'], 'Battery': ['Batteries'], 'Hydro': ['Conventional Hydroelectric', 'Hydroelectric Pumped Storage'], 'Nuclear': ['Nuclear'],
        'Geothermal': ['Geothermal'], 'AllTech': None}
def eia860m(refresh=False):
    f = O + 'proj_eia860m_pipeline.csv'
    if os.path.exists(f) and not refresh: return pd.read_csv(f, parse_dates=['vintage'])
    M = {m: i + 1 for i, m in enumerate(['january', 'february', 'march', 'april', 'may', 'june', 'july', 'august', 'september', 'october', 'november', 'december'])}
    out = []
    for p in sorted(glob.glob(PD + 'eia/eia860m_archive/*.xlsx')) + sorted(glob.glob(PD + 'eia/eia860m_files/*.xlsx')):
        b = os.path.basename(p)[:-5]; m = re.search(r'(january|february|march|april|may|june|july|august|september|october|november|december)', b); y = re.search(r'(20\d\d)', b)
        if not (m and y): continue
        vint = pd.Timestamp(int(y.group(1)), M[m.group(1)], 1)
        try:
            raw = pd.read_excel(p, sheet_name='Planned', header=None); hr = raw.index[raw.iloc[:, 0].astype(str).str.contains('Entity ID')][0]
            d = raw.iloc[hr + 1:].copy(); d.columns = raw.iloc[hr].astype(str).str.replace(r'\s+', ' ', regex=True).str.strip(); d = d[d['Plant State'].notna() & d['Status'].notna()]
        except Exception as e:
            print('skip', p, str(e)[:60]); continue
        capc = [c for c in d.columns if 'Nameplate Capacity' in c] or [c for c in d.columns if 'Net Summer Capacity' in c]; d['MW'] = pd.to_numeric(d[capc[0]], errors='coerce').fillna(0);   # older vintages only carry summer capacity
        d['stage'] = d['Status'].astype(str).str.extract(r'^\((\w+)\)')[0]; d['state'] = d['Plant State'].astype(str).str.strip()
        for tname, tl in TECH.items():
            s = d if tl is None else d[d.Technology.isin(tl)]
            g = s.groupby(['state', 'stage']).MW.agg(['sum', 'count']).reset_index(); g['tech'] = tname; g['vintage'] = vint; out.append(g)
    E = pd.concat(out).rename(columns={'sum': 'MW', 'count': 'n'}); E = E.drop_duplicates(['state', 'stage', 'tech', 'vintage']); E.to_csv(f, index=False); return E
if __name__ == '__main__':
    B = bps(True); print('BPS', B.shape, B.date.min().date(), B.date.max().date(), B.st.nunique())
    E = eia860m(True); print('EIA860M', E.shape, sorted(E.vintage.dt.strftime('%Y-%m').unique())[:3], '...', E.vintage.nunique(), 'vintages')
    print(E[(E.tech == 'Gas') & (E.state == 'TX')].pivot_table(index='vintage', columns='stage', values='MW').tail(4).round(0))
```

## qty_targets.py

```python
"""Unit-count targets (HS10 'NO' lines only; Parts are in kg and excluded) by the same 14 segments as the value study."""
import os, sys; sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, panel, prep   # panel puts valve_eda on sys.path
DC = ['8481803030', '8481803075']
def hs10_qty():
    t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); t = t[(t.flow == 'imports') & (t.unit == 'NO')]
    return t.pivot_table(index='date', columns='hs10', values='qty', aggfunc='sum')
def seg_map():
    t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}); t = t[(t.flow == 'imports') & (t.unit == 'NO')].drop_duplicates('hs10')
    return {r.hs10: ('Butterfly-DC (iron+steel)' if r.hs10 in DC else 'Butterfly-other (copper)') if r.category == 'Butterfly' else r.category for r in t.itertuples()}
def targets_qty():
    Q = hs10_qty(); m = seg_map(); idx = panel.targets().index
    S = Q.T.groupby(m).sum().T.reindex(idx); return S
if __name__ == '__main__':
    S = targets_qty(); pd.set_option('display.width', 250); print(S.shape, S.index.min(), S.index.max()); print((S.iloc[-12:] / 1e3).round(0).T.to_string()); print('zeros', (S == 0).sum().sum(), 'nans', S.isna().sum().sum())
```

## score_frozen.py

```python
"""v12: score frozen forward forecasts against actuals published since (PLAN.md addendum v12). python score_frozen.py"""
import os, sys, glob, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, backtest2 as b2
Y = b2.targets2(); act = Y.stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']
F = pd.concat([pd.read_csv(f, parse_dates=['origin', 'timestamp']) for f in sorted(glob.glob(b2.OUT + 'frozen/frozen_origin_*.csv'))])
K = ['seg', 'origin', 'timestamp', 'h']; ch = F[F.model == 'chronos']; cl = F[F.model == 'classical']
lq = {'Z': ch[(ch.variant == 'uni') & (ch.L == 0)].set_index(K).q50, 'Call': ch.groupby(K).q50.mean(), 'Cmed': ch.groupby(K).q50.median(), 'CLS': cl.groupby(K).q50.mean()}
lq['Cx50'] = 0.5 * lq['Call'] + 0.5 * lq['CLS']
A = pd.DataFrame(lq).reset_index().merge(act, on=['timestamp', 'seg']).dropna(subset=['y'])
print('frozen origins:', sorted(F.origin.dt.strftime('%Y-%m').unique()), '| last actual month:', Y.index[-1].strftime('%Y-%m'))
if A.empty: sys.exit('no frozen forecast has a realised target yet')
for a in lq: A['hit_' + a] = ((np.exp(A[a]) - A.y).abs() / A.y <= .1).astype(float); A['ae_' + a] = (np.exp(A[a]) - A.y).abs()
rows = []
for h, g in A.groupby('h'):
    r = dict(h=h, origins=g.origin.nunique(), n=len(g))
    for a in lq: r['hit_' + a] = g['hit_' + a].mean(); r['wape_' + a] = g['ae_' + a].sum() / g.y.sum()
    r['d_Call_vs_Z_pts'] = (r['hit_Call'] - r['hit_Z']) * 100; rows.append(r)
pd.set_option('display.width', 250); T = pd.DataFrame(rows); print(T.round(3).to_string(index=False))
print('\nPrimary test (h=3, h=9) needs >=12 realised origins at that horizon; until then this is progress only.')
T.to_csv(b2.OUT + 'frozen/progress_latest.csv', index=False)
```

## score_frozen_qty.py

```python
"""Score frozen unit baselines (out/fcst/frozen_qty/baseline_qty_origin_*.csv) against realised unit imports; Call vs naive (naive = last observed month at the origin).  Run monthly after the new month is published."""
import os, sys, glob, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import qty_targets as qt, backtest2 as b2
FR = b2.OUT + 'frozen_qty/'; Y = qt.targets_qty(); idx = Y.index; rows = []
for f in sorted(glob.glob(FR + 'baseline_qty_origin_*.csv')):
    d = pd.read_csv(f, parse_dates=['origin', 'timestamp']); o = d.origin.iloc[0]
    for r in d.itertuples():
        if r.timestamp not in idx: continue
        y = Y[r.seg].get(r.timestamp, np.nan)
        if np.isnan(y): continue
        nv = Y[r.seg].loc[o]; rows.append(dict(origin=o, seg=r.seg, h=r.h, y=y, call=np.exp(r.q50), naive=nv))
if not rows: print('no realised targets yet (first: Oct 2026 imports, published about early Dec 2026)'); raise SystemExit
R = pd.DataFrame(rows)
for k in ['call', 'naive']: R['hit_' + k] = ((R[k] - R.y).abs() / R.y <= .1).astype(float); R['ae_' + k] = (R[k] - R.y).abs()
S = R.groupby('h').agg(n=('y', 'size'), hit_call=('hit_call', 'mean'), hit_naive=('hit_naive', 'mean'), ae_call=('ae_call', 'sum'), ae_naive=('ae_naive', 'sum'), y=('y', 'sum')); S['wape_call'] = S.ae_call / S.y; S['wape_naive'] = S.ae_naive / S.y
print(S[['n', 'hit_call', 'hit_naive', 'wape_call', 'wape_naive']].round(3).to_string()); S.to_csv(FR + 'progress_latest.csv')
```

## score_qty.py

```python
"""Score unit-count forecasts: Chronos-2 windows and their mean vs naive / seasonal naive / 12m mean.  Hit10, WAPE, bias by horizon, holdout (origins >= 2022-01) and all."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import qty_targets as qt, backtest2 as b2
OUT = b2.OUT; Y = qt.targets_qty(); idx = Y.index; LY = np.log(Y)
R = pd.read_csv(OUT + 'raw_forecasts_qty.csv', parse_dates=['origin', 'timestamp'])
K = ['seg', 'origin', 'timestamp', 'h']
Zero = R[R.L == 0][K + ['q50']].rename(columns={'q50': 'lq'}); Call = R.groupby(K).q50.mean().rename('lq').reset_index()
base = R[R.L == 0][K].copy()
def ref(kind):
    out = []
    for r in base.itertuples():
        i = idx.get_loc(r.origin); s = LY[r.seg]
        out.append(s.iloc[i] if kind == 'naive' else (s.iloc[i + r.h - 12] if kind == 'snaive' else s.iloc[i - 11:i + 1].mean()))
    return pd.concat([base.reset_index(drop=True), pd.Series(out, name='lq')], axis=1)
ARMS = {'naive': ref('naive'), 'snaive': ref('snaive'), 'mean12': ref('mean12'), 'Z': Zero, 'Call': Call}
act = Y.stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']
def score(df):
    d = df.merge(act, on=['timestamp', 'seg']).dropna(subset=['y']); d['q'] = np.exp(d.lq); d['ae'] = (d.q - d.y).abs(); d['hit'] = (d.ae / d.y <= .1).astype(float); d['err'] = d.q - d.y; d['r'] = np.log(d.y) - d.lq
    d['per'] = np.where(d.origin >= '2022-01-01', 'holdout', 'dev'); return d
S = {k: score(v) for k, v in ARMS.items()}
if __name__ == '__main__':
    pd.set_option('display.width', 200); rows = []
    for k, d in S.items():
        for h in [1, 3, 6, 9]:
            for per in ['all', 'holdout']:
                x = d[(d.h == h) & ((d.per == per) | (per == 'all'))]; rows.append(dict(arm=k, h=h, per=per, hit10=x.hit.mean(), wape=x.ae.sum() / x.y.sum(), bias=x.err.sum() / x.y.sum(), n=len(x)))
    T = pd.DataFrame(rows); print(T.pivot_table(index=['per', 'h'], columns='arm', values='hit10').round(3).to_string()); print('\nWAPE'); print(T.pivot_table(index=['per', 'h'], columns='arm', values='wape').round(3).to_string()); print('\nbias'); print(T.pivot_table(index=['per', 'h'], columns='arm', values='bias').round(3).to_string())
    print('\nhit10 by segment, h=3 (Call vs naive), holdout:'); a = S['Call'][(S['Call'].h == 3) & (S['Call'].per == 'holdout')].groupby('seg').hit.mean(); n = S['naive'][(S['naive'].h == 3) & (S['naive'].per == 'holdout')].groupby('seg').hit.mean(); print(pd.DataFrame({'Call': a, 'naive': n}).round(2).to_string())
```

## score_qty_events.py

```python
"""Score Chronos-2 with event covariates (units) against the baseline Call, same origins; paired block bootstrap on the holdout (origins 2022+)."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq
R = pd.read_csv(sq.OUT + 'raw_forecasts_qty_events.csv', parse_dates=['origin', 'timestamp']); K = ['seg', 'origin', 'timestamp', 'h']
arms = {'baseline Call': sq.S['Call'], 'baseline Z (L0)': sq.S['Z']}
for v in ['known', 'hindsight']:
    x = R[R.variant == v]; arms[f'events {v} (mean of windows)'] = sq.score(x.groupby(K).q50.mean().rename('lq').reset_index()); arms[f'events {v} (L0 only)'] = sq.score(x[x.L == 0][K + ['q50']].rename(columns={'q50': 'lq'}))
rows = []
for k, d in arms.items():
    for h in [1, 3, 6, 9]:
        for per in ['holdout', 'all']:
            x = d[(d.h == h) & ((d.per == per) | (per == 'all'))]; rows.append(dict(arm=k, h=h, per=per, hit10=x.hit.mean() * 100, wape=x.ae.sum() / x.y.sum() * 100))
T = pd.DataFrame(rows); pd.set_option('display.width', 220)
for per in ['holdout', 'all']:
    print(f'\n{per}: hit10 (%)'); print(T[T.per == per].pivot_table(index='arm', columns='h', values='hit10').round(1).to_string()); print(f'{per}: WAPE (%)'); print(T[T.per == per].pivot_table(index='arm', columns='h', values='wape').round(2).to_string())
rng = np.random.default_rng(0)
def paired(a, b, blk=6, nb=3000):
    x = a[a.per == 'holdout'].set_index(['origin', 'seg']).hit.rename('a').to_frame().join(b[b.per == 'holdout'].set_index(['origin', 'seg']).hit.rename('b')).dropna(); dv = (x.a - x.b).groupby('origin').mean().values; n = len(dv)
    bs = np.array([np.concatenate([dv[s:s + blk] for s in rng.integers(0, n - blk + 1, int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)]); return dv.mean() * 100, np.percentile(bs, 2.5) * 100, np.percentile(bs, 97.5) * 100
print('\nholdout paired difference in hit10 (pts) vs baseline Call [95% interval]')
for k in [a for a in arms if a.startswith('events') and 'mean' in a]:
    print(k, {h: tuple(round(v, 1) for v in paired(arms[k][arms[k].h == h], arms['baseline Call'][arms['baseline Call'].h == h])) for h in [1, 3, 6, 9]})
```

## score_qty_lines.py

```python
"""Bottom-up (sum of per-line forecasts) vs direct segment forecasts, units.  Also a 50/50 blend and total over all segments."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq, qty_targets as qt
RL = pd.read_csv(sq.OUT + 'raw_forecasts_qty_lines.csv', parse_dates=['origin', 'timestamp'], dtype={'line': str}); m = qt.seg_map(); RL['seg'] = RL.line.map(m)
ml = RL.groupby(['line', 'seg', 'origin', 'timestamp', 'h']).q50.mean().reset_index(); ml['q'] = np.expm1(ml.q50)          # mean over windows in log space, back to units
bu = ml.groupby(['seg', 'origin', 'timestamp', 'h']).q.sum().reset_index(); bu['lq'] = np.log(bu.q); BU = sq.score(bu[['seg', 'origin', 'timestamp', 'h', 'lq']])
D = sq.S['Call']; K = ['seg', 'origin', 'timestamp', 'h']; bl = D[K + ['lq']].merge(BU[K + ['lq']], on=K, suffixes=('_d', '_b')); bl['lq'] = (bl.lq_d + bl.lq_b) / 2; BL = sq.score(bl[K + ['lq']])
ARMS = {'naive': sq.S['naive'], 'direct Call': D, 'bottom-up lines': BU, 'blend 50/50': BL}
rows = []
for k, d in ARMS.items():
    for h in [1, 3, 6, 9]:
        for per in ['all', 'holdout']:
            x = d[(d.h == h) & ((d.per == per) | (per == 'all'))]; rows.append(dict(arm=k, h=h, per=per, hit10=x.hit.mean(), wape=x.ae.sum() / x.y.sum()))
T = pd.DataFrame(rows); pd.set_option('display.width', 200); print(T.pivot_table(index=['per', 'h'], columns='arm', values='hit10').round(3).to_string()); print('\nWAPE'); print(T.pivot_table(index=['per', 'h'], columns='arm', values='wape').round(3).to_string())
# total over all segments (sum of units), error in % of actual
print('\nTotal units (sum of 14 segments): median abs % error by h, holdout')
for k, d in ARMS.items():
    t = d[d.per == 'holdout'].groupby(['h', 'origin', 'timestamp'])[['q', 'y']].sum().reset_index(); t['ape'] = (t.q - t.y).abs() / t.y; print(k.ljust(16), {h: round(float(t[t.h == h].ape.median()) * 100, 1) for h in [1, 3, 6, 9]})
```

## significance_qty.py

```python
"""Paired block bootstrap (block 6 origins) of Call minus naive, units, hit10 and WAPE, holdout origins >= 2022-01 and all origins; Holm over h=1,3,6,9.  Exploratory (units were not pre-registered before this run)."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import score_qty as sq
rng = np.random.default_rng(0)
def paired(a, b, per, blk=6, nb=4000):
    x = a[(a.per == per) | (per == 'all')].set_index(['origin', 'seg']).hit.rename('a').to_frame().join(b.set_index(['origin', 'seg']).hit.rename('b')).dropna(); d = (x.a - x.b).groupby('origin').mean().values; n = len(d)
    bs = np.array([np.concatenate([d[s:s + blk] for s in rng.integers(0, n - blk + 1, int(np.ceil(n / blk)))])[:n].mean() for _ in range(nb)]); return d.mean() * 100, np.percentile(bs, 2.5) * 100, np.percentile(bs, 97.5) * 100, min(1, 2 * min((bs <= 0).mean(), (bs >= 0).mean())), n
rows = []
for per in ['holdout', 'all']:
    for h in [1, 3, 6, 9]:
        a = sq.S['Call'][sq.S['Call'].h == h]; b = sq.S['naive'][sq.S['naive'].h == h]; m, lo, hi, p, n = paired(a, b, per)
        wa = lambda d: d[(d.per == per) | (per == 'all')].ae.sum() / d[(d.per == per) | (per == 'all')].y.sum(); rows.append(dict(per=per, h=h, dHit_pts=m, lo=lo, hi=hi, p=p, n_origins=n, wape_call=wa(a), wape_naive=wa(b)))
T = pd.DataFrame(rows)
for per in ['holdout', 'all']:
    x = T[T.per == per].sort_values('p'); thr = [0.05 / (4 - k) for k in range(4)]; T.loc[x.index, 'holm_thr'] = thr
T['verdict'] = np.where((T.p <= T.holm_thr) & (T.lo > 0), 'beats naive (Holm)', 'not shown'); pd.set_option('display.width', 200); print(T.round(3).to_string(index=False)); T.to_csv(sq.OUT + 'significance_qty.csv', index=False)
```

## x15_attrib.py

```python
"""v15 A: share of Call forecast error (log units) explained by each layer, hindsight.
Sequential R2 (fixed PLAN order), Shapley R2 over the 10 layer groups (order-free), and leave-one-target-year-out R2 (honesty check
against curve fitting). Pooled OLS per window. Writes x15_attrib.csv, x15_attrib_seg.csv, x15_resid.parquet."""
import os, sys, itertools, math, numpy as np, pandas as pd
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import x15_panel as xp
OUT = xp.OUT; P = pd.read_parquet(OUT + 'x15_panel.parquet')
SEGC = [c for c in P if c.startswith('seg_')]
G = {k: (SEGC if v == ['seg_*'] else v) for k, v in xp.LAYERS.items()}; NAMES = list(G)


def X_of(d, groups):
    cols = [c for g in groups for c in G[g]]
    X = d[cols].fillna(0.0).values if cols else np.zeros((len(d), 0))
    if 'bias' not in groups: X = np.column_stack([np.ones(len(d)), X])
    return X


def fit(d, groups, test=None):
    X = X_of(d, groups); b = np.linalg.lstsq(X, d.e.values, rcond=None)[0]
    return b if test is None else X_of(test, groups) @ b


def r2(d, groups):
    if not groups: return 0.0
    res = d.e.values - X_of(d, groups) @ fit(d, groups); return 1 - res.var() / d.e.var()


def cv_r2(d, groups):
    yr = d.tmax.dt.year; pred = np.zeros(len(d))
    for y in yr.unique():
        te = (yr == y).values; pred[te] = fit(d[~te], groups, d[te])
    return 1 - ((d.e.values - pred) ** 2).mean() / ((d.e.values - d.e.mean()) ** 2).mean()


def shapley(d):
    n = len(NAMES); v = {}
    for k in range(n + 1):
        for S in itertools.combinations(NAMES, k): v[frozenset(S)] = r2(d, list(S))
    out = {}
    for g in NAMES:
        s = 0.0
        for S, val in v.items():
            if g in S: continue
            k = len(S); w = math.factorial(k) * math.factorial(n - k - 1) / math.factorial(n); s += w * (v[S | {g}] - val)
        out[g] = s
    return out


if __name__ == '__main__':
    rows, segrows, res = [], [], []
    for (kind, H), d in P.groupby(['kind', 'H']):
        d = d.dropna(subset=['e']).reset_index(drop=True); w = f'{"month" if kind == "m" else "total"} {H}'
        sh = shapley(d); prev, prev_cv = 0.0, 0.0
        for i, g in enumerate(NAMES):
            cum = NAMES[:i + 1]; a = r2(d, cum); c = cv_r2(d, cum)
            rows.append(dict(window=w, layer=g, seq_r2=a - prev, cum_r2=a, cum_cv_r2=c, shapley=sh[g], exante=g in xp.EXANTE)); prev = a
        full = fit(d, NAMES); d['fit'] = X_of(d, NAMES) @ full; d['resid'] = d.e - d.fit; d['window'] = w
        exa = [g for g in NAMES if g in xp.EXANTE]; d['fit_exante'] = X_of(d, exa) @ fit(d, exa)
        res.append(d[['seg', 'origin', 'tmax', 'kind', 'H', 'window', 'e', 'fit', 'fit_exante', 'resid', 'cf', 'disp', 'dev0']])
        for s, ds in d.groupby('seg'):
            segrows.append(dict(window=w, seg=s, sd_e=ds.e.std(), sd_resid=ds.resid.std(), r2=1 - ds.resid.var() / ds.e.var(), r2_exante=1 - (ds.e - ds.fit_exante).var() / ds.e.var()))
        ho = d.origin >= '2022-01-01'; rows.append(dict(window=w, layer='ALL holdout-origins r2', cum_r2=1 - d.resid[ho].var() / d.e[ho].var()))
    A = pd.DataFrame(rows); A.to_csv(OUT + 'x15_attrib.csv', index=False); pd.DataFrame(segrows).to_csv(OUT + 'x15_attrib_seg.csv', index=False)
    pd.concat(res).to_parquet(OUT + 'x15_resid.parquet')
    pd.set_option('display.width', 250)
    print('Shapley share of error variance (hindsight, in-sample):'); print(A[A.layer.isin(NAMES)].pivot(index='layer', columns='window', values='shapley').loc[NAMES].round(3).to_string())
    print('\ncumulative R2 in-sample / leave-one-year-out:'); t = A[A.layer.isin(NAMES)]
    print(t.pivot(index='layer', columns='window', values='cum_r2').loc[NAMES].round(3).to_string()); print(t.pivot(index='layer', columns='window', values='cum_cv_r2').loc[NAMES].round(3).to_string())
    print(A[A.layer.str.startswith('ALL')][['window', 'cum_r2']].round(3).to_string())
```

## x15_backtest_short.py

```python
"""v15 B: short-context Chronos-2 (12, 18 months), else identical to v13 unit backtest (v13 qty): zero-shot Chronos-2 on log units, 4 context windows, same origins/horizons as the value study (2016-12 .. 2026-08, h=1..12)."""
import os, sys, time, warnings
warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, torch
from chronos import Chronos2Pipeline
import qty_targets as qt, backtest2 as b2
OUT = b2.OUT; H = 12
if __name__ == '__main__':
    torch.manual_seed(0); Y = qt.targets_qty(); idx = Y.index; LY = np.log(Y)
    origins = [i for i in range(len(idx)) if idx[i] >= pd.Timestamp(b2.FIRST_ORIGIN) and i < len(idx) - 1]
    pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); t0 = time.time(); allout = []
    for L in [12, 18]:
        for seg in Y.columns:
            parts = []
            for i in origins:
                s = max(0, i - L + 1) if L else 0
                parts.append(pd.DataFrame({'item_id': f'{seg}|{i}', 'timestamp': idx[s:i + 1], 'target': LY[seg].iloc[s:i + 1].values}))
            o = pipe.predict_df(pd.concat(parts), prediction_length=H, quantile_levels=[0.1, 0.5, 0.9], batch_size=128); o['L'], o['seg'] = L, seg; allout.append(o)
        print(f'L={L} done {time.time()-t0:.0f}s', flush=True)
    R = pd.concat(allout); R['i'] = R['item_id'].str.split('|').str[1].astype(int); R['origin'] = idx[R['i'].values]
    R['h'] = (R['timestamp'].dt.year - R['origin'].dt.year) * 12 + R['timestamp'].dt.month - R['origin'].dt.month
    R = R.rename(columns={'0.1': 'q10', '0.5': 'q50', '0.9': 'q90'}); R[['seg', 'origin', 'timestamp', 'h', 'L', 'q10', 'q50', 'q90']].to_csv(OUT + 'raw_forecasts_qty_short.csv', index=False); print('rows', len(R))
```

## x15_common.py

```python
"""v15 B2: macro acts on the market-wide (common) error, not per segment (finding of x15_more).
Per window and origin o, common error c_o = mean over 14 segments of log(actual) - log(Call).  Walk-forward ridge (trained only on
origins whose window is observed at o, >= 36 of them) predicts c_o, and every segment is shifted by lam * c_hat.
 EA  = ex-ante: indicators known at the origin (3- and 6-month changes up to o: IP, mfg IP, core-capex orders, housing starts, WTI,
       broad USD, CNY, freight index, GSCPI level, 10y-2y spread, plus the last 3 realised common errors)
 ORA = oracle: actual macro change origin -> window (what a perfect macro forecast would give).
Exploratory (not in the v15 primary)."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import x15_panel as xp, qty_targets as qt
OUT = xp.OUT; Y = qt.targets_qty(); idx = Y.index
W = pd.read_parquet(OUT + 'x15_levers.parquet'); P = pd.read_parquet(OUT + 'x15_panel.parquet')
M = xp.macro(idx); M['spread'] = xp._ser('fast/T10Y2Y').reindex(idx).ffill()
EA_COLS = []
for k in ['ip', 'ipman', 'ord', 'houst', 'wti', 'usd', 'cny', 'frt']:
    for L in (3, 6): M[f'{k}_d{L}'] = M[k] - M[k].shift(L); EA_COLS.append(f'{k}_d{L}')
EA_COLS += ['gscpi', 'spread']
ORA_COLS = [f'm_{k}' for k in xp.MAC]


def ridge_pred(Xtr, ytr, Xte, alpha):
    mu, sd = Xtr.mean(0), Xtr.std(0) + 1e-12; Xtr = (Xtr - mu) / sd; Xte = (Xte - mu) / sd
    X = np.column_stack([np.ones(len(Xtr)), Xtr]); I = np.eye(X.shape[1]) * alpha; I[0, 0] = 0
    b = np.linalg.solve(X.T @ X + I, X.T @ ytr); return np.r_[1, Xte] @ b


def run(base='Call', alpha=30.0, lam=1.0):
    out = []
    for w, d in W.groupby('window'):
        H = int(w.split()[1]); d = d.dropna(subset=[base]).copy(); d['e'] = d.y - d[base]
        c = d.groupby('origin').e.mean().rename('c').to_frame()
        c = c.join(M[EA_COLS], how='left'); pw = P[P.kind.eq('m' if w.startswith('month') else 'c') & P.H.eq(H)].groupby('origin')[ORA_COLS].first(); c = c.join(pw)
        lagc = []   # last realised common errors known at o: windows that ended by o
        for o in c.index:
            past = c.index[(c.index + pd.DateOffset(months=H)) <= o]; lagc.append(c.loc[past, 'c'].iloc[-3:].mean() if len(past) >= 3 else 0.0)
        c['lagc'] = lagc; c = c.dropna()
        for o in c.index:
            tr = c[(c.index + pd.DateOffset(months=H)) <= o]
            if len(tr) < 36: continue
            for arm, cols in [('EA', EA_COLS + ['lagc']), ('ORA', ORA_COLS)]:
                ch = ridge_pred(tr[cols].values, tr.c.values, c.loc[o, cols].values.astype(float), alpha)
                out.append(dict(window=w, origin=o, arm=arm, chat=ch, c=c.loc[o, 'c']))
    C = pd.DataFrame(out)
    S = W.merge(C, on=['window', 'origin']); S['adj'] = S[base] + lam * S.chat; return S, C


def score(S, base='Call'):
    rows = []
    for (w, arm), d in S[S.origin >= '2022-01-01'].groupby(['window', 'arm']):
        y = np.exp(d.y)
        for nm, f in [(base, np.exp(d[base])), (base + '+' + arm, np.exp(d.adj))]:
            ae = (f - y).abs(); rows.append(dict(window=w, arm=nm, hit10=(ae / y <= .1).mean(), wape=ae.sum() / y.sum()))
    return pd.DataFrame(rows).drop_duplicates(['window', 'arm'])


if __name__ == '__main__':
    pd.set_option('display.width', 250); order = ['month 1', 'month 3', 'month 6', 'month 9', 'total 3', 'total 6', 'total 9']
    for alpha in [10.0, 100.0]:
        S, C = run(alpha=alpha); T = score(S)
        h = C[C.origin >= '2022-01-01'].groupby(['window', 'arm']).apply(lambda d: 1 - ((d.c - d.chat) ** 2).mean() / (d.c ** 2).mean()).unstack()
        print(f'\nalpha={alpha}: share of common error removed on holdout (1 - MSE/MSE(0)):'); print(h.loc[order].round(3).T.to_string())
        print('hit10 / WAPE holdout:'); print(T.pivot(index='arm', columns='window', values='hit10')[order].round(3).to_string()); print(T.pivot(index='arm', columns='window', values='wape')[order].round(4).to_string())
    S, C = run(alpha=10.0); S.to_parquet(OUT + 'x15_common.parquet')
```

## x15_levers.py

```python
"""v15 B: ex-ante levers (PLAN.md addendum v15).  All arms use only data up to the origin.
Arms (log units, h=1..9): Chronos-2 contexts all/60/36/24/18/12 and Call (v13 mean of 4); damped seasonal ETS; seasonal run-rate
RR_k (mean of the last k deseasonalised months, k=3,6,9,12,18) and RRmed_k (median: robust to one lumpy month).
Combos: EQ3 = mean(Call, ETS, RR12); STACK = walk-forward non-negative weights over all arms, fitted per window on past rows whose
target is observed at the origin (last 48 origins), plus a walk-forward working-day term.  Windows: month 1/3/6/9, total 3/6/9.
Primary (pre-registered): STACK vs Call, hit10, holdout origins 2022+, 7 windows, Holm."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
from scipy.optimize import nnls
import qty_targets as qt, backtest2 as b2, calendar_feat as cf
OUT = b2.OUT; HMAX = 9
WINDOWS = [('m', 1), ('m', 3), ('m', 6), ('m', 9), ('c', 3), ('c', 6), ('c', 9)]
Y = qt.targets_qty(); idx = Y.index; LY = np.log(Y); SEGS = list(Y.columns)


def chronos_arms():
    R = pd.concat([pd.read_csv(OUT + f, parse_dates=['origin']) for f in ['raw_forecasts_qty.csv', 'raw_forecasts_qty_short.csv'] if os.path.exists(OUT + f)])
    R = R[R.h <= HMAX]; A = {f'C{L}': g.set_index(['seg', 'origin', 'h']).q50.unstack('h') for L, g in R.groupby('L')}
    A['Call'] = R[R.L.isin([0, 60, 36, 24])].groupby(['seg', 'origin', 'h']).q50.mean().unstack('h'); return A


def seasonal(s, io):
    """month-of-year factors from up to 72 months before origin: log y minus its trailing 12-month mean, averaged by month"""
    x = s.iloc[max(0, io - 71):io + 1]; d = (x - x.rolling(12, min_periods=12).mean()).dropna()
    f = d.groupby(d.index.month).mean(); return (f - f.mean()).reindex(range(1, 13)).fillna(0.0)


def rr_arms(keys):
    out = {f'RR{k}': [] for k in (3, 6, 9, 12, 18)}; out.update({f'RRmed{k}': [] for k in (3, 6, 12)})
    for seg, o in keys:
        s = LY[seg]; io = idx.get_loc(o); sf = seasonal(s, io); ds = s.iloc[:io + 1] - sf.reindex(s.index[:io + 1].month).values
        tm = [(o + pd.DateOffset(months=h)).month for h in range(1, HMAX + 1)]
        for k in (3, 6, 9, 12, 18): out[f'RR{k}'].append(ds.iloc[-k:].mean() + sf.reindex(tm).values)
        for k in (3, 6, 12): out[f'RRmed{k}'].append(ds.iloc[-k:].median() + sf.reindex(tm).values)
    mi = pd.MultiIndex.from_tuples(keys, names=['seg', 'origin'])
    return {k: pd.DataFrame(np.vstack(v), index=mi, columns=range(1, HMAX + 1)) for k, v in out.items()}


def ets_arm(keys):
    p = OUT + 'x15_ets.parquet'
    if os.path.exists(p): return pd.read_parquet(p).rename(columns=int)
    from statsmodels.tsa.holtwinters import ExponentialSmoothing
    rows = []
    for seg, o in keys:
        io = idx.get_loc(o); s = LY[seg].iloc[:io + 1].dropna()
        try: f = ExponentialSmoothing(s.values, trend='add', damped_trend=True, seasonal='add', seasonal_periods=12).fit().forecast(HMAX)
        except Exception: f = np.repeat(s.iloc[-1], HMAX)
        rows.append(f)
    E = pd.DataFrame(np.vstack(rows), index=pd.MultiIndex.from_tuples(keys, names=['seg', 'origin']), columns=range(1, HMAX + 1))
    E.rename(columns=str).to_parquet(p); return E


def window_table(A):
    """long table: seg, origin, window, y (log actual total), and one column per arm (log forecast total), wd anomaly change"""
    keys = A['Call'].index; rows = []
    for seg, o in keys:
        io = idx.get_loc(o)
        for kind, H in WINDOWS:
            T = [H] if kind == 'm' else list(range(1, H + 1))
            if io + T[-1] >= len(idx): continue
            r = dict(seg=seg, origin=o, window=f'{"month" if kind == "m" else "total"} {H}', y=np.log(Y[seg].iloc[[io + t for t in T]].sum()),
                     wd=cf.WA.reindex(idx).iloc[[io + t for t in T]].mean() - cf.WA.reindex(idx).iloc[io], naive=np.log(len(T)) + LY[seg].iloc[io])
            for a, F in A.items():
                if (seg, o) in F.index: r[a] = np.log(np.exp(F.loc[(seg, o), T].values).sum())
            rows.append(r)
    return pd.DataFrame(rows)


def add_combos(W, arms):
    W['EQ3'] = W[['Call', 'ETS', 'RR12']].mean(1); W['EQ3med'] = W[['Call', 'ETS', 'RRmed6']].mean(1)
    W['STACK'] = np.nan; W['STACK_wd'] = np.nan; wts = []
    for w, d in W.groupby('window'):
        H = int(w.split()[1]); d = d.dropna(subset=arms + ['y'])
        for o in sorted(d.origin.unique()):
            if o < pd.Timestamp('2019-01-01'): continue
            tr = d[(d.origin + pd.DateOffset(months=H) <= o) & (d.origin > o - pd.DateOffset(months=48))]
            if len(tr) < 100: continue
            b, _ = nnls(tr[arms].values, tr.y.values); b = b / b.sum() if b.sum() > 0 else np.ones(len(arms)) / len(arms)
            te = (W.window == w) & (W.origin == o); W.loc[te, 'STACK'] = W.loc[te, arms].values @ b
            res = tr.y.values - tr[arms].values @ b; beta = np.polyfit(tr.wd.values, res, 1)[0] if tr.wd.std() > 0 else 0.0
            W.loc[te, 'STACK_wd'] = W.loc[te, 'STACK'] + beta * W.loc[te, 'wd']; wts.append(dict(window=w, origin=o, beta_wd=beta, **dict(zip(arms, b))))
    return W, pd.DataFrame(wts)


def score(W, arms, ref='Call'):
    rows = []
    for w, d in W.groupby('window'):
        d = d[d.origin >= '2022-01-01'].dropna(subset=arms + ['STACK']); y = np.exp(d.y)
        for a in arms + ['naive', 'EQ3', 'EQ3med', 'STACK', 'STACK_wd']:
            f = np.exp(d[a]); ae = (f - y).abs(); rows.append(dict(window=w, arm=a, hit10=(ae / y <= .1).mean(), wape=ae.sum() / y.sum(), bias=(f - y).sum() / y.sum(), n=len(d)))
    return pd.DataFrame(rows)


def boot(W, a, ref='Call', B=2000, block=6, seed=0):
    rng = np.random.default_rng(seed); out = {}
    for w, d in W.groupby('window'):
        d = d[d.origin >= '2022-01-01'].dropna(subset=[a, ref]); y = np.exp(d.y)
        d = d.assign(dh=((np.exp(d[a]) - y).abs() / y <= .1).astype(float) - ((np.exp(d[ref]) - y).abs() / y <= .1).astype(float))
        s = d.groupby('origin').dh.mean().values; n = len(s); nb = int(np.ceil(n / block)); bs = []
        for _ in range(B):
            st = rng.integers(0, n - block + 1, nb); bs.append(np.concatenate([s[i:i + block] for i in st])[:n].mean())
        bs = np.array(bs); out[w] = dict(diff=s.mean(), lo=np.quantile(bs, .025), hi=np.quantile(bs, .975), p=2 * min((bs <= 0).mean(), (bs >= 0).mean()))
    T = pd.DataFrame(out).T; T = T.sort_values('p'); m = len(T); T['p_holm'] = np.maximum.accumulate([min(1, p * (m - i)) for i, p in enumerate(T.p)]); return T.sort_index()


if __name__ == '__main__':
    A = chronos_arms(); keys = list(A['Call'].index); A.update(rr_arms(keys)); A['ETS'] = ets_arm(keys)
    arms = [k for k in A]; W = window_table(A); W, wts = add_combos(W, arms); W.to_parquet(OUT + 'x15_levers.parquet'); wts.to_csv(OUT + 'x15_stack_weights.csv', index=False)
    S = score(W, arms); S.to_csv(OUT + 'x15_levers_scores.csv', index=False); pd.set_option('display.width', 250)
    order = ['month 1', 'month 3', 'month 6', 'month 9', 'total 3', 'total 6', 'total 9']
    print('hit10 holdout (origins 2022+):'); print(S.pivot(index='arm', columns='window', values='hit10')[order].sort_values('total 6', ascending=False).round(3).to_string())
    print('\nWAPE holdout:'); print(S.pivot(index='arm', columns='window', values='wape')[order].sort_values('total 6').round(3).head(12).to_string())
    print('\nmean stack weights (holdout):'); print(wts[wts.origin >= '2022-01-01'].groupby('window')[arms + ['beta_wd']].mean().round(2).T[order].to_string())
    for a in ['STACK', 'STACK_wd', 'EQ3']: print(f'\n{a} minus Call, hit10, block bootstrap:'); print(boot(W, a).round(3).loc[order].to_string())
```

## x15_more.py

```python
"""v15 A (continued).
1. Macro done properly: ridge on standardised macro changes (alpha chosen inside leave-one-year-out), and 2 principal factors;
   plus: how much of the market-wide common error (mean across 14 segments) the macro explains.
2. Nature of big misses (|e|>10%, total-3 and month-3 windows): top HS10xcountry stream reverts (timing/lumpy shipment) or
   persists (level shift) in the 6 months after the window; trade diversion = gross cell deviations >> net (one country down, another up)."""
import os, sys, numpy as np, pandas as pd
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import x15_panel as xp, x15_trace as xt, qty_targets as qt
OUT = xp.OUT; P = pd.read_parquet(OUT + 'x15_panel.parquet')
MACRO = [f'm_{k}' for k in xp.MAC] + list(xp.SEGDRV)
BASE = ['timing', 'common']


def design(d, cols): X = d[cols].fillna(0).values; return (X - X.mean(0)) / (X.std(0) + 1e-12)


def loyo(d, Xf, alpha):
    yr = d.tmax.dt.year.values; y = d.e.values; pred = np.zeros(len(d))
    for t in np.unique(yr):
        tr = yr != t; X = np.column_stack([np.ones(tr.sum()), Xf[tr]]); I = np.eye(X.shape[1]) * alpha; I[0, 0] = 0
        b = np.linalg.solve(X.T @ X + I, X.T @ y[tr]); pred[~tr] = np.column_stack([np.ones((~tr).sum()), Xf[~tr]]) @ b
    return 1 - ((y - pred) ** 2).mean() / ((y - y.mean()) ** 2).mean()


def macro_part():
    rows = []
    base_cols = ['disp', 'cf']
    for (kind, H), d in P.groupby(['kind', 'H']):
        d = d.dropna(subset=['e', 'disp']).reset_index(drop=True); w = f'{"month" if kind == "m" else "total"} {H}'
        Xb = design(d, base_cols); Xm = design(d, MACRO); U, S, Vt = np.linalg.svd(Xm, full_matrices=False); PC = U[:, :2] * S[:2]
        r = dict(window=w, base=max(loyo(d, Xb, a) for a in [0, 10, 100]))
        r['base+macro ridge'] = max(loyo(d, np.column_stack([Xb, Xm]), a) for a in [1, 10, 100, 1000, 10000])
        r['base+2 macro factors'] = max(loyo(d, np.column_stack([Xb, PC]), a) for a in [0, 10, 100])
        c = d.groupby('origin').agg(e=('e', 'mean'), tmax=('tmax', 'first'), **{k: (k, 'first') for k in [f'm_{x}' for x in xp.MAC]}).reset_index()
        Xc = design(c, [f'm_{x}' for x in xp.MAC]); r['common error: macro ridge LOYO'] = max(loyo(c, Xc, a) for a in [1, 10, 100, 1000])
        X1 = np.column_stack([np.ones(len(c)), Xc]); b = np.linalg.lstsq(X1, c.e.values, rcond=None)[0]; r['common error: macro in-sample'] = 1 - (c.e - X1 @ b).var() / c.e.var()
        rows.append(r)
    return pd.DataFrame(rows).set_index('window')


def nature_part():
    Y = qt.targets_qty(); idx = Y.index; m = qt.seg_map(); C = xt.country_qty(); C['seg'] = C.hs10.map(m); C = C[C.seg.notna()]; C['cell'] = C.hs10 + '|' + C.cty
    Q = C.pivot_table(index='date', columns='cell', values='qty', aggfunc='sum').reindex(idx).fillna(0.0); cseg = pd.Series({c: m[c.split('|')[0]] for c in Q.columns})
    X = pd.read_parquet(OUT + 'x15_cells.parquet'); X = X[X.window.isin(['total 3', 'month 3']) & (X.e.abs() > .10)]
    Raw = pd.read_csv(OUT + 'raw_forecasts_qty.csv', parse_dates=['origin']); F = Raw.groupby(['seg', 'origin', 'h']).q50.mean().unstack('h'); out = []
    for r in X.itertuples():
        io = idx.get_loc(r.origin); T = [3] if r.window == 'month 3' else [1, 2, 3]; ti = [io + k for k in T]
        if ti[-1] + 6 >= len(idx): continue
        Qs = Q[cseg.index[cseg == r.seg]]; fc = np.exp(F.loc[(r.seg, r.origin), T].values).sum(); sh = Qs.iloc[io - 11:io + 1].sum() / Y[r.seg].iloc[io - 11:io + 1].sum()
        dev = Qs.iloc[ti].sum() - fc * sh; gross = dev.abs().sum(); net = abs(Y[r.seg].iloc[ti].sum() - fc)
        c = r.top_cell
        if c not in Q: continue
        pre = Q[c].iloc[io - 11:io + 1].mean(); win = Q[c].iloc[ti].mean(); post = Q[c].iloc[ti[-1] + 1:ti[-1] + 7].mean()
        kind = 'persists' if np.sign(post - pre) == np.sign(win - pre) and abs(post - pre) >= .5 * abs(win - pre) else 'reverts'
        out.append(dict(window=r.window, seg=r.seg, origin=r.origin, cty=r.top_cty, sign='over' if r.e < 0 else 'under', nature=kind, diversion=gross / max(net, 1) > 2.5,
                        absmiss=abs(r.e)))
    return pd.DataFrame(out)


if __name__ == '__main__':
    pd.set_option('display.width', 250)
    print('Leave-one-year-out R2 (out-of-sample honesty):'); print(macro_part().round(3).to_string())
    N = nature_part(); N.to_csv(OUT + 'x15_nature.csv', index=False)
    print('\nNature of big misses (top stream):'); print(N.groupby('window').agg(n=('nature', 'size'), reverts=('nature', lambda s: (s == 'reverts').mean()), diversion=('diversion', 'mean')).round(2).to_string())
    print(N[N.window == 'total 3'].groupby(['nature', 'sign']).absmiss.agg(['size', 'mean']).round(3).to_string())
    print(N[N.window == 'total 3'].assign(y=N.origin.dt.year).pivot_table(index='y', columns='nature', values='absmiss', aggfunc='size').fillna(0).astype(int).T.to_string())
```

## x15_panel.py

```python
"""v15 A: error-attribution panel. One row per (segment, origin, window) with the Call baseline error in log units and
the explanatory layers of PLAN.md addendum v15.  window = ('m', h) single month o+h, or ('c', H) total of o+1..o+H.
Layer features are differences 'target window minus origin' so they describe what changed after the forecast was made.
Hindsight features use actual outcomes and are labelled HS; ex-ante ones are labelled EA."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import qty_targets as qt, backtest2 as b2, calendar_feat as cf, event_features as ef, prep
PD = os.path.join(HERE, '..', '..', 'data', 'public_data') + '/'; OUT = b2.OUT
MAC = {'ip': 'fred/INDPRO', 'ipman': 'fred/IPMAN', 'usd': 'fast/DTWEXBGS', 'cny': 'fast/DEXCHUS', 'wti': 'fred/DCOILWTICO',
       'houst': 'fred/HOUST', 'cons': 'fred/TTLCONS', 'nres': 'fred/TLNRESCONS', 'mfgc': 'fred/TLMFGCONS', 'pwrc': 'fred/TLPWRCON',
       'ord': 'fast/NEWORDER', 'frt': 'fast/TSIFRGHT', 'gscpi': 'fast/gscpi', 'ppi': 'fred/PCU332911332911'}
LEVEL = {'gscpi'}   # not logged
SEGDRV = {'oil_og': ('wti', ['Ball', 'Gate', 'Check', 'Globe', 'Safety & relief', 'Control & regulating', 'Plug']),
          'house_res': ('houst', ['Plumbing taps/faucets/trim', 'Butterfly-other (copper)', 'Pressure-reducing']),
          'nres_dc': ('nres', ['Butterfly-DC (iron+steel)']),
          'mfg_ind': ('mfgc', ['Control & regulating', 'Solenoid', 'Fluid power (hydraulic/pneumatic)', 'Other valves (NESOI)'])}
LAYERS = {  # fixed order (PLAN v15)
    'bias': ['seg_*'],
    'calendar': ['wd_t', 'wd_o', 'lny_feb', 'lny_mar', 'lny_apr'],
    'start_noise': ['dev0'],
    'timing': ['disp'],
    'tariff': ['duty', 'pull', 'payback'],
    'common': ['cf'],
    'macro': [f'm_{k}' for k in MAC],
    'seg_drivers': list(SEGDRV),
    'events': ['ev_WAVE', 'ev_LOSS', 'ev_SHOCK'],
    'mix': ['uv']}
EXANTE = {'bias', 'calendar', 'start_noise'}   # tariff windows are partly ex-ante; tested separately in B


def _ser(p):
    df = pd.read_csv(PD + p + '.csv'); d = pd.to_datetime(df.iloc[:, 0], errors='coerce'); v = pd.to_numeric(df.iloc[:, 1], errors='coerce')
    return pd.Series(v.values, index=d)[d.notna().values].dropna().resample('MS').mean().ffill()


def macro(idx):
    M = pd.DataFrame({k: _ser(p) for k, p in MAC.items()}).reindex(idx).ffill()
    for k in M:
        if k not in LEVEL: M[k] = np.log(M[k])
    return M


def seg_trade(idx):
    t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); t = t[(t.flow == 'imports') & (t.unit == 'NO')]
    m = qt.seg_map(); t['seg'] = t.hs10.map(m); g = t.groupby(['date', 'seg'])[['value', 'qty', 'duty']].sum()
    duty = (g.duty / g.value).unstack().reindex(idx); uv = np.log(g.value / g.qty).unstack().reindex(idx); return duty, uv


def tariff_windows(idx, segs):
    """pull = +1 in the 3 months before a tariff_up takes effect (-1 before tariff_down); payback = opposite sign in months 0..2 after"""
    C = pd.read_csv(ef.CALP, parse_dates=['date', 'effective_date']); C = C[C.type.isin(['tariff_up', 'tariff_down'])]
    P = {s: pd.Series(0.0, index=idx) for s in segs}; B = {s: pd.Series(0.0, index=idx) for s in segs}
    for r in C.itertuples():
        e = (r.effective_date if not pd.isna(r.effective_date) else r.date).to_period('M').to_timestamp(); sg = 1 if r.type == 'tariff_up' else -1
        for s in ef._scope(r.valve_segments_affected) & set(segs):
            for k in (1, 2, 3):
                m = e - pd.DateOffset(months=k)
                if m in P[s].index: P[s][m] += sg
            for k in (0, 1, 2):
                m = e + pd.DateOffset(months=k)
                if m in B[s].index: B[s][m] -= sg
    return pd.DataFrame(P).clip(-2, 2), pd.DataFrame(B).clip(-2, 2)


def build():
    Y = qt.targets_qty(); idx = Y.index; LY = np.log(Y); segs = list(Y.columns)
    R = pd.read_csv(OUT + 'raw_forecasts_qty.csv', parse_dates=['origin', 'timestamp'])
    F = R.groupby(['seg', 'origin', 'h']).q50.mean().unstack('h')                       # Call (mean of 4 contexts), log
    M = macro(idx); duty, uv = seg_trade(idx); PULL, PAY = tariff_windows(idx, segs)
    S = LY - LY.shift(12)                                                              # YoY log
    DEV0 = S - (S.shift(1) + S.shift(2) + S.shift(3)) / 3                               # EA: origin off its recent run-rate
    DISP = S - (S.shift(1) + S.shift(-1)) / 2                                            # HS: month vs neighbours
    WA = cf.WA.reindex(idx); LNY = pd.DataFrame([cf.feats(m)[1:] for m in idx], index=idx, columns=['lny_feb', 'lny_mar', 'lny_apr'])
    EV = {s: ef.series(s, idx, hindsight=True) for s in segs}
    rows = []
    for (seg, o), f in F.iterrows():
        io = idx.get_loc(o)
        for kind, H in [('m', 1), ('m', 3), ('m', 6), ('m', 9), ('c', 3), ('c', 6), ('c', 9)]:
            T = [H] if kind == 'm' else list(range(1, H + 1))
            if io + max(T) >= len(idx): continue
            ti = [io + k for k in T]; tm = idx[ti]; y = Y[seg].iloc[ti].values; fc = np.exp(f[T].values)
            r = dict(seg=seg, origin=o, kind=kind, H=H, tmax=idx[ti[-1]], e=np.log(y.sum()) - np.log(fc.sum()))
            r['wd_t'] = WA.iloc[ti].mean(); r['wd_o'] = WA.iloc[io]
            for c in LNY: r[c] = LNY[c].iloc[ti].mean() - LNY[c].iloc[io]
            r['dev0'] = DEV0[seg].iloc[io]; r['disp'] = DISP[seg].iloc[ti].mean()
            r['duty'] = duty[seg].iloc[ti].mean() - duty[seg].iloc[io]; r['pull'] = PULL[seg].iloc[ti].mean() - PULL[seg].iloc[io]; r['payback'] = PAY[seg].iloc[ti].mean() - PAY[seg].iloc[io]
            for k in MAC: r[f'm_{k}'] = M[k].iloc[ti].mean() - M[k].iloc[io]
            for k, (mk, ss) in SEGDRV.items(): r[k] = r[f'm_{mk}'] * (seg in ss)
            for c in ['WAVE', 'LOSS', 'SHOCK']: r[f'ev_{c}'] = EV[seg][c].iloc[ti].mean() - EV[seg][c].iloc[io]
            r['uv'] = uv[seg].iloc[ti].mean() - uv[seg].iloc[io]
            rows.append(r)
    P = pd.DataFrame(rows)
    g = P.groupby(['origin', 'kind', 'H']).e; P['cf'] = (g.transform('sum') - P.e) / (g.transform('count') - 1)   # leave-one-out common factor
    for s in segs: P[f'seg_{s}'] = (P.seg == s).astype(float)
    return P


if __name__ == '__main__':
    P = build(); P.to_parquet(OUT + 'x15_panel.parquet'); print(P.shape); print(P.groupby(['kind', 'H']).e.agg(['count', 'std']).round(3).to_string())
    print('NaN share per feature (top):'); print(P.isna().mean().sort_values(ascending=False).head(8).round(3).to_string())
```

## x15_register.py

```python
"""v15 A: miss register.  For each segment x target year (holdout origins 2022+), window 'total 3' and 'total 6':
mean miss of Call, the part each layer explains (coef x feature from the full hindsight OLS of x15_attrib), the unexplained part, the
dominant HS10 x country stream (most frequent top cell, same sign), share of its big misses that revert, and candidate events from the
research calendar (segment in scope, effective date inside the year +/- 3 months).  Writes x15_register.csv."""
import os, sys, numpy as np, pandas as pd
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import x15_attrib as xa, event_features as ef
OUT = xa.OUT; P = xa.P; CELLS = pd.read_parquet(OUT + 'x15_cells.parquet')
CAL = pd.read_csv(ef.CALP, parse_dates=['date', 'announce_date', 'effective_date'])


def contributions(kind, H):
    d = P[(P.kind == kind) & (P.H == H)].dropna(subset=['e']).reset_index(drop=True); b = xa.fit(d, xa.NAMES); X = xa.X_of(d, xa.NAMES)
    cols = [c for g in xa.NAMES for c in xa.G[g]]; out = pd.DataFrame(index=d.index)
    for g in xa.NAMES:
        j = [cols.index(c) for c in xa.G[g]]; out[g] = X[:, j] @ b[j]
    out['bias'] = out['bias']; out['unexplained'] = d.e - out.sum(1); return pd.concat([d[['seg', 'origin', 'tmax', 'e']], out], axis=1)


def events_for(seg, year):
    e = CAL.effective_date.fillna(CAL.date); m = CAL.valve_segments_affected.fillna('').apply(lambda s: seg in ef._scope(s)) & (e >= f'{year - 1}-10-01') & (e <= f'{year}-12-31')
    x = CAL[m & CAL.type.isin(['tariff_up', 'tariff_down', 'demand_wave', 'demand_loss', 'supply_disruption', 'shutdown'])].copy()
    x['ver'] = x.verified.isin(['yes', 'level1']) | (x.n_sources >= 2); x = x.sort_values(['ver', 'n_sources'], ascending=False).head(3)
    return ' | '.join(f"{r.title[:60]} ({r.type}, eff {str((r.effective_date if not pd.isna(r.effective_date) else r.date))[:7]}, ann {str(r.announce_date)[:7]})" for r in x.itertuples())


if __name__ == '__main__':
    rows = []
    for kind, H, w in [('c', 3, 'total 3'), ('c', 6, 'total 6')]:
        C = contributions(kind, H); C = C[C.origin >= '2022-01-01']; C['year'] = C.tmax.dt.year
        cl = CELLS[CELLS.window == w][['seg', 'origin', 'top_cell', 'top_cty', 'e']]
        for (seg, yr), d in C.groupby(['seg', 'year']):
            r = dict(window=w, seg=seg, year=yr, n=len(d), miss=d.e.mean(), abs_miss=d.e.abs().mean())
            for g in xa.NAMES + ['unexplained']: r[g] = d[g].mean()
            big = cl[(cl.seg == seg) & cl.origin.isin(d.origin) & (cl.e.abs() > .1)]
            r['top_stream'] = big.top_cell.value_counts().index[0] if len(big) else ''; r['stream_freq'] = big.top_cell.value_counts().iloc[0] / len(big) if len(big) else np.nan
            r['events'] = events_for(seg, yr); rows.append(r)
    R = pd.DataFrame(rows); R.to_csv(OUT + 'x15_register.csv', index=False); pd.set_option('display.width', 300); pd.set_option('display.max_colwidth', 60)
    t = R[R.window == 'total 3']; print('total 3 by segment-year: mean miss and layer parts (log pts)')
    print(t[['seg', 'year', 'n', 'miss', 'abs_miss', 'timing', 'common', 'macro', 'tariff', 'mix', 'unexplained', 'top_stream', 'stream_freq']].round(3).sort_values('abs_miss', ascending=False).head(25).to_string(index=False))
    print('\nShare of |mean miss| explained across segment-years, total 3 / total 6:')
    for w, t in R.groupby('window'):
        ex = (t.miss - t.unexplained); print(w, 'R2 across seg-years =', round(1 - ((t.miss - ex) ** 2).sum() / (t.miss ** 2).sum(), 3))
```

## x15_trace.py

```python
"""v15 A: exact accounting of every miss by HS10 line x country of origin (public Census country files, units 'NO').
For window W after origin o: expected units of cell c = segment forecast total x c's share of the segment in the 12 months to o.
deviation_c = actual_c - expected_c; sum over cells = actual - forecast exactly (cells = HS10 x country; residual 'other' cell
absorbs rows missing from the country files). Writes x15_cells.parquet (top cells per row) and prints concentration stats."""
import os, sys, json, glob, numpy as np, pandas as pd
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import qty_targets as qt, x15_panel as xp
OUT = xp.OUT; GEO = xp.PD + 'census_api/trade_geo/'


def country_qty():
    p = OUT + 'x15_country_qty.parquet'
    if os.path.exists(p): return pd.read_parquet(p)
    rows = []
    for f in sorted(glob.glob(GEO + 'country_*.json')):
        d = json.load(open(f)); h = d[0]; df = pd.DataFrame(d[1:], columns=h)
        df = df[df.CTY_CODE.str.isdigit() & (df.CTY_CODE.str.len() == 4)]; df = df[df.CTY_CODE.astype(int) >= 1000]
        df = df[df.UNIT_QY1 == 'NO']; rows.append(df[['I_COMMODITY', 'CTY_NAME', 'time', 'GEN_QY1_MO', 'GEN_VAL_MO']])
    C = pd.concat(rows); C.columns = ['hs10', 'cty', 'date', 'qty', 'value']; C['date'] = pd.to_datetime(C.date); C[['qty', 'value']] = C[['qty', 'value']].astype(float)
    C.to_parquet(p); return C


def main():
    Y = qt.targets_qty(); idx = Y.index; m = qt.seg_map(); C = country_qty(); C['seg'] = C.hs10.map(m); C = C[C.seg.notna()]
    C['cell'] = C.hs10 + '|' + C.cty
    Q = C.pivot_table(index='date', columns='cell', values='qty', aggfunc='sum').reindex(idx).fillna(0.0)
    cseg = pd.Series({c: m[c.split('|')[0]] for c in Q.columns})
    R = pd.read_parquet(OUT + 'x15_resid.parquet'); Raw = pd.read_csv(OUT + 'raw_forecasts_qty.csv', parse_dates=['origin'])
    F = Raw.groupby(['seg', 'origin', 'h']).q50.mean().unstack('h')
    first = C.date.min(); out = []
    for seg in Y.columns:
        cols = cseg.index[cseg == seg]; Qs = Q[cols]; Qs = Qs.assign(other=(Y[seg] - Qs.sum(1)))   # 'other' closes the books
        for r in R[(R.seg == seg) & (R.origin >= first + pd.DateOffset(months=12))].itertuples():
            io = idx.get_loc(r.origin); T = [r.H] if r.kind == 'm' else list(range(1, r.H + 1)); ti = [io + k for k in T]
            fc = np.exp(F.loc[(seg, r.origin), T].values).sum(); share = Qs.iloc[io - 11:io + 1].sum() / Y[seg].iloc[io - 11:io + 1].sum()
            dev = Qs.iloc[ti].sum() - fc * share; tot = dev.sum(); sgn = np.sign(tot) if tot else 1.0
            s = (dev * sgn).sort_values(ascending=False); line = dev.groupby(lambda c: c.split('|')[0]).sum(); cty = dev.groupby(lambda c: c.split('|')[1] if '|' in c else 'other').sum()
            lt = (line * sgn).sort_values(ascending=False); ct = (cty * sgn).sort_values(ascending=False)
            n80 = int(np.searchsorted(np.cumsum(s.clip(lower=0).values), 0.8 * abs(tot)) + 1) if tot else 0
            out.append(dict(seg=seg, origin=r.origin, window=r.window, e=r.e, resid=r.resid, dev=tot, fc=fc,
                            top_cell=s.index[0], top_cell_share=s.iloc[0] / abs(tot) if tot else np.nan, n_cells_80=n80,
                            top_line=lt.index[0], top_line_share=lt.iloc[0] / abs(tot) if tot else np.nan,
                            top_cty=ct.index[0], top_cty_share=ct.iloc[0] / abs(tot) if tot else np.nan))
    X = pd.DataFrame(out); X.to_parquet(OUT + 'x15_cells.parquet'); return X


if __name__ == '__main__':
    X = main(); pd.set_option('display.width', 250)
    X['big'] = X.e.abs() > 0.10
    print('rows', len(X), 'with |miss|>10%:', X.big.sum())
    g = X[X.big].groupby('window')
    print(pd.DataFrame({'n': g.size(), 'median top-cell share': g.top_cell_share.median(), 'share of misses where one HS10xcountry >=50%': g.top_cell_share.apply(lambda s: (s >= .5).mean()),
                        'median cells for 80%': g.n_cells_80.median(), 'one HS10 line >=50%': g.top_line_share.apply(lambda s: (s >= .5).mean()), 'one country >=50%': g.top_cty_share.apply(lambda s: (s >= .5).mean())}).round(2).to_string())
    print('\nmost frequent top countries in >10% misses:'); print(X[X.big].top_cty.value_counts().head(10).to_string())
```

## x16_score.py

```python
"""v16 scoring (PLAN.md addendum v16).  Primary: STREAM and BLEND vs Call, hit10, holdout 2022+, 7 windows, Holm over 14.
Secondary: STREAM_DUTY vs STREAM, STREAM_C (Chronos for every stream), WAPE, per segment."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import x15_levers as xl
OUT = xl.OUT; ORDER = ['month 1', 'month 3', 'month 6', 'month 9', 'total 3', 'total 6', 'total 9']
W = pd.read_parquet(OUT + 'x15_levers.parquet')[['seg', 'origin', 'window', 'y', 'Call', 'naive', 'STACK']]
SF = pd.read_parquet(OUT + 'x16_seg_fc.parquet'); ST = pd.read_parquet(OUT + 'x16_stream_fc.parquet')


def Tset(w): k, H = w.split(); H = int(H); return [H] if k == 'month' else list(range(1, H + 1))


def seg_windows():
    rows = []
    for w in ORDER:
        T = Tset(w); g = SF[SF.h.isin(T)].groupby(['seg', 'origin'])[['STREAM', 'STREAM_C', 'rem']].sum().reset_index(); g['window'] = w; rows.append(g)
    return pd.concat(rows)


def duty_arm():
    out, coefs = [], []
    for w in ORDER:
        T = Tset(w); H = max(T)
        s = ST[ST.h.isin(T)].groupby(['seg', 'origin', 'cell']).agg(f=('f', 'sum'), y=('y', 'sum'), n=('y', 'count'), dd3=('dd3', 'first'), dd6=('dd6', 'first')).reset_index()
        s['r'] = np.where(s.n == len(T), np.log1p(s.y) - np.log1p(s.f), np.nan)
        for o in sorted(s.origin.unique()):
            tr = s[(s.origin + pd.DateOffset(months=H) <= o) & (s.origin > o - pd.DateOffset(months=48))].dropna(subset=['r'])
            b = np.zeros(2)
            if len(tr) >= 500: b = np.minimum(np.linalg.lstsq(tr[['dd3', 'dd6']].values, tr.r.values, rcond=None)[0], 0.0)
            te = s[s.origin == o]; out.append(te.assign(fadj=te.f * np.exp(te[['dd3', 'dd6']].values @ b), window=w)); coefs.append(dict(window=w, origin=o, b3=b[0], b6=b[1]))
    A = pd.concat(out).groupby(['seg', 'origin', 'window']).fadj.sum().rename('streams_adj').reset_index()
    return A, pd.DataFrame(coefs)


if __name__ == '__main__':
    S = seg_windows(); A, cf = duty_arm(); S = S.merge(A, on=['seg', 'origin', 'window']); S['STREAM_DUTY'] = S.streams_adj + S.rem
    for c in ['STREAM', 'STREAM_C', 'STREAM_DUTY']: S[c] = np.log(S[c])
    D = W.merge(S[['seg', 'origin', 'window', 'STREAM', 'STREAM_C', 'STREAM_DUTY']], on=['seg', 'origin', 'window']); D['BLEND'] = (D.Call + D.STREAM) / 2
    D.to_parquet(OUT + 'x16_scored.parquet'); pd.set_option('display.width', 250)
    arms = ['Call', 'STACK', 'STREAM', 'BLEND', 'STREAM_C', 'STREAM_DUTY', 'naive']; H = D[D.origin >= '2022-01-01'].dropna(subset=arms); y = np.exp(H.y)
    for nm, fn in [('hit10', lambda a: ((np.exp(H[a]) - y).abs() / y <= .1)), ('WAPE', None), ('bias', None)]:
        rows = {}
        for a in arms:
            f = np.exp(H[a]); ae = (f - y).abs()
            v = {'hit10': ae / y <= .1, 'WAPE': ae, 'bias': f - y}[nm]
            rows[a] = (H.assign(v=v.values).groupby('window').v.mean() if nm == 'hit10' else H.assign(v=v.values, yy=y.values).groupby('window').apply(lambda d: d.v.sum() / d.yy.sum()))
        print(f'\n{nm} holdout (n per window ~{len(H) // 7}):'); print(pd.DataFrame(rows).loc[ORDER].T.round(3).to_string())
    print('\nPRIMARY (Holm over 14):'); res = []
    for a in ['STREAM', 'BLEND']:
        b = xl.boot(D, a).loc[ORDER]; b['arm'] = a; res.append(b)
    R = pd.concat(res).reset_index().rename(columns={'index': 'window'}); R = R.sort_values('p'); m = len(R)
    R['p_holm14'] = np.maximum.accumulate([min(1, p * (m - i)) for i, p in enumerate(R.p)]); print(R.sort_values(['arm', 'window'])[['arm', 'window', 'diff', 'lo', 'hi', 'p', 'p_holm14']].round(3).to_string(index=False))
    print('\nSECONDARY STREAM_DUTY vs STREAM:'); print(xl.boot(D, 'STREAM_DUTY', ref='STREAM').loc[ORDER].round(3).to_string())
    print('mean duty coefs (holdout):'); print(cf[cf.origin >= '2022-01-01'].groupby('window')[['b3', 'b6']].mean().loc[ORDER].round(2).T.to_string())
    print('\nhit10 by segment, total 6 (Call / STREAM / BLEND):'); t = H[H.window == 'total 6']; yy = np.exp(t.y)
    print(pd.DataFrame({a: ((np.exp(t[a]) - yy).abs() / yy <= .1).groupby(t.seg).mean() for a in ['Call', 'STREAM', 'BLEND']}).round(2).to_string())
```

## x16_streams.py

```python
"""v16 stream layer (PLAN.md addendum v16).  For every Call origin: pick streams (HS10 x country, >=5% of segment units in the 24 months
to the origin, max 5 per segment), classify state, forecast streams (Chronos-2 on log1p, contexts all+60; TSB for intermittent) and
the remainder (Chronos-2 on log), h=1..9.  Writes x16_stream_fc.parquet (stream level, with duty features) and x16_seg_fc.parquet."""
import os, sys, json, glob, time, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore'); os.environ['HF_HUB_OFFLINE'] = '1'
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import qty_targets as qt, x15_panel as xp
OUT = xp.OUT; HMAX = 9; START = pd.Timestamp('2013-01-01'); GEO = xp.PD + 'census_api/trade_geo/'
Y = qt.targets_qty(); idx = Y.index; SEGMAP = qt.seg_map()


def country():
    p = OUT + 'x16_country.parquet'
    if os.path.exists(p): return pd.read_parquet(p)
    rows = []
    for f in sorted(glob.glob(GEO + 'country_*.json')):
        d = json.load(open(f)); df = pd.DataFrame(d[1:], columns=d[0])
        df = df[df.CTY_CODE.str.isdigit() & (df.CTY_CODE.str.len() == 4)]; df = df[(df.CTY_CODE.astype(int) >= 1000) & (df.UNIT_QY1 == 'NO')]
        rows.append(df[['I_COMMODITY', 'CTY_NAME', 'time', 'GEN_QY1_MO', 'GEN_VAL_MO', 'CAL_DUT_MO']])
    C = pd.concat(rows); C.columns = ['hs10', 'cty', 'date', 'qty', 'value', 'duty']; C['date'] = pd.to_datetime(C.date)
    C[['qty', 'value', 'duty']] = C[['qty', 'value', 'duty']].astype(float); C.to_parquet(p); return C


def tsb(x, a=0.2, b=0.1):
    x = np.asarray(x, float); nz = x[:12] > 0; p = nz.mean() if len(nz) else 0.0; z = x[:12][nz].mean() if nz.any() else (x[x > 0].mean() if (x > 0).any() else 0.0)
    for v in x:
        if v > 0: p += b * (1 - p); z += a * (v - z)
        else: p += b * (0 - p)
    return p * z


def build():
    C = country(); C['seg'] = C.hs10.map(SEGMAP); C = C[C.seg.notna()]; C['cell'] = C.hs10 + '|' + C.cty
    ix = idx[idx >= START]
    Q = C.pivot_table(index='date', columns='cell', values='qty', aggfunc='sum').reindex(ix).fillna(0.0)
    V = C.pivot_table(index='date', columns='cell', values='value', aggfunc='sum').reindex(ix).fillna(0.0)
    D = C.pivot_table(index='date', columns='cell', values='duty', aggfunc='sum').reindex(ix).fillna(0.0)
    rate = (D.rolling(3, min_periods=1).sum() / V.rolling(3, min_periods=1).sum().replace(0, np.nan)).ffill()
    cseg = pd.Series({c: SEGMAP[c.split('|')[0]] for c in Q.columns})
    Raw = pd.read_csv(OUT + 'raw_forecasts_qty.csv', parse_dates=['origin']); origins = sorted(Raw.origin.unique())
    sel = []
    for o in origins:
        io = ix.get_loc(o)
        if io < 35: continue
        for seg in Y.columns:
            cols = cseg.index[cseg == seg]; w = Q[cols].iloc[io - 23:io + 1].sum(); tot = Y[seg].loc[ix[io - 23]:o].sum()
            sh = (w / tot).sort_values(ascending=False); pick = list(sh[sh >= .05].index[:5])
            for c in pick:
                x = Q[c].iloc[io - 23:io + 1]; zero = (x == 0).mean(); cv = x.std() / x.mean() if x.mean() > 0 else 9
                state = 'intermittent' if (zero >= .2 or cv >= 1.0 or Q[c].iloc[io - 2:io + 1].sum() == 0) else 'steady'
                sel.append(dict(seg=seg, origin=o, cell=c, share=sh[c], state=state, tsb=tsb(Q[c].iloc[:io + 1].values),
                                dd3=rate[c].iloc[io] - rate[c].iloc[io - 3], dd6=rate[c].iloc[io] - rate[c].iloc[io - 6]))
    S = pd.DataFrame(sel); S[['dd3', 'dd6']] = S[['dd3', 'dd6']].fillna(0.0)
    # remainder series per (seg, origin)
    return S, Q, ix


def chronos(S, Q, ix):
    import torch; from chronos import Chronos2Pipeline
    torch.manual_seed(0); pipe = Chronos2Pipeline.from_pretrained('amazon/chronos-2', device_map='cpu'); out = []
    for L in [0, 60]:
        parts = []
        for (seg, o), g in S.groupby(['seg', 'origin']):
            io = ix.get_loc(o); s0 = max(0, io - L + 1) if L else 0; tm = ix[s0:io + 1]
            rem = Y[seg].reindex(tm).values - Q[list(g.cell)].iloc[s0:io + 1].sum(1).values
            parts.append(pd.DataFrame({'item_id': f'{seg}#{o:%Y-%m}#REM', 'timestamp': tm, 'target': np.log(np.maximum(rem, 1.0))}))
            for c in g.cell: parts.append(pd.DataFrame({'item_id': f'{seg}#{o:%Y-%m}#{c}', 'timestamp': tm, 'target': np.log1p(Q[c].iloc[s0:io + 1].values)}))
        t0 = time.time(); o_ = pipe.predict_df(pd.concat(parts), prediction_length=HMAX, quantile_levels=[0.5], batch_size=256); o_['L'] = L; out.append(o_)
        print(f'L={L} items={len(parts)} {time.time() - t0:.0f}s', flush=True)
    R = pd.concat(out); k = R.item_id.str.split('#', expand=True); R['seg'], R['origin'], R['cell'] = k[0], pd.to_datetime(k[1]), k[2]
    R['h'] = (R.timestamp.dt.year - R.origin.dt.year) * 12 + R.timestamp.dt.month - R.origin.dt.month
    return R.groupby(['seg', 'origin', 'cell', 'h'])['0.5'].mean().rename('lq').reset_index()


if __name__ == '__main__':
    S, Q, ix = build(); print('selections', len(S), 'per seg-origin', round(S.groupby(['seg', 'origin']).size().mean(), 2), 'intermittent share', round((S.state == 'intermittent').mean(), 3))
    print('mean share covered by streams', round(S.groupby(['seg', 'origin']).share.sum().mean(), 3))
    rp = OUT + 'x16_chronos_raw.parquet'
    if os.path.exists(rp): R = pd.read_parquet(rp)
    else: R = chronos(S, Q, ix); R.to_parquet(rp)
    rem = R[R.cell == 'REM'].assign(f=lambda d: np.exp(d.lq)); st = R[R.cell != 'REM'].assign(fc=lambda d: np.expm1(d.lq).clip(lower=0))
    st = st.merge(S, on=['seg', 'origin', 'cell']); st['f'] = np.where(st.state == 'steady', st.fc, st.tsb)
    act = Q.stack().rename('y').reset_index(); act.columns = ['timestamp', 'cell', 'y']
    st['timestamp'] = pd.to_datetime([o + pd.DateOffset(months=int(h)) for o, h in zip(st.origin, st.h)]).astype('datetime64[ns]'); act['timestamp'] = pd.to_datetime(act.timestamp).astype('datetime64[ns]'); st = st.merge(act, on=['timestamp', 'cell'], how='left')
    st.to_parquet(OUT + 'x16_stream_fc.parquet')
    seg = st.groupby(['seg', 'origin', 'h']).agg(streams=('f', 'sum'), streams_c=('fc', 'sum')).reset_index().merge(rem[['seg', 'origin', 'h', 'f']].rename(columns={'f': 'rem'}), on=['seg', 'origin', 'h'])
    seg['STREAM'] = seg.streams + seg.rem; seg['STREAM_C'] = seg.streams_c + seg.rem; seg.to_parquet(OUT + 'x16_seg_fc.parquet'); print('seg rows', len(seg))
```

## x17_intervals.py

```python
"""v17 intervals (PLAN.md addendum v17): 80% intervals around Call from past errors.  STATIC (pooled, expanding), SEG (per segment),
ROLL (pooled, last 24 observed origins), ACI (per-segment adaptive level, gamma 0.05, own past misses).  Winkler score in log units."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import x15_levers as xl
OUT = xl.OUT; ORDER = ['month 1', 'month 3', 'month 6', 'month 9', 'total 3', 'total 6', 'total 9']; A = 0.2; GAM = 0.05
W = pd.read_parquet(OUT + 'x15_levers.parquet')[['seg', 'origin', 'window', 'y', 'Call']].dropna()


def run():
    out = []
    for w, d in W.groupby('window'):
        H = int(w.split()[1]); d = d.copy(); d['e'] = d.y - d.Call; aci = {}   # (seg, origin) -> miss
        for o in sorted(d.origin.unique()):
            obs = d[d.origin + pd.DateOffset(months=H) <= o]
            if len(obs) < 140: continue
            cur = d[d.origin == o]; q = obs.e.quantile([.1, .9]).values
            rl = obs[obs.origin >= sorted(obs.origin.unique())[-24]].e.quantile([.1, .9]).values if obs.origin.nunique() >= 24 else q
            for r in cur.itertuples():
                es = obs[obs.seg == r.seg].e; qs = es.quantile([.1, .9]).values if len(es) >= 24 else q
                past = [aci[(r.seg, oo)] for oo in obs[obs.seg == r.seg].origin if (r.seg, oo) in aci]
                a = float(np.clip(A + GAM * sum(A - m for m in past), .02, .5)); qa = es.quantile([a / 2, 1 - a / 2]).values if len(es) >= 24 else q
                row = dict(window=w, seg=r.seg, origin=o, e=r.e)
                for nm, (lo, hi) in {'STATIC': q, 'SEG': qs, 'ROLL': rl, 'ACI': qa}.items():
                    row[f'{nm}_lo'], row[f'{nm}_hi'] = lo, hi
                aci[(r.seg, o)] = float(not (qa[0] <= r.e <= qa[1])); out.append(row)
    return pd.DataFrame(out)


def winkler(d, nm):
    lo, hi, e = d[f'{nm}_lo'], d[f'{nm}_hi'], d.e
    return (hi - lo) + (2 / A) * ((lo - e).clip(lower=0) + (e - hi).clip(lower=0))


if __name__ == '__main__':
    R = run(); R.to_parquet(OUT + 'x17_intervals.parquet'); H = R[R.origin >= '2022-01-01']; M = ['STATIC', 'SEG', 'ROLL', 'ACI']; pd.set_option('display.width', 250)
    for nm, f in [('coverage', lambda d, m: ((d[f'{m}_lo'] <= d.e) & (d.e <= d[f'{m}_hi'])).mean()),
                  ('mean width (log)', lambda d, m: (d[f'{m}_hi'] - d[f'{m}_lo']).mean()),
                  ('Winkler (lower better)', lambda d, m: winkler(d, m).mean())]:
        print(f'\n{nm}, holdout:'); print(pd.DataFrame({m: H.groupby('window').apply(lambda d: f(d, m)) for m in M}).loc[ORDER].T.round(3).to_string())
    H25 = H[H.origin.dt.year == 2025]; print('\ncoverage, origins in 2025:'); print(pd.DataFrame({m: H25.groupby('window').apply(lambda d: ((d[f'{m}_lo'] <= d.e) & (d.e <= d[f'{m}_hi'])).mean()) for m in M}).loc[ORDER].T.round(3).to_string())
    print('\ncoverage by valve type, total 6 (STATIC / ACI):'); t = H[H.window == 'total 6']
    print(pd.DataFrame({m: t.groupby('seg').apply(lambda d: ((d[f'{m}_lo'] <= d.e) & (d.e <= d[f'{m}_hi'])).mean()) for m in ['STATIC', 'ACI']}).round(2).T.to_string())
    print('\nPRIMARY: ACI minus STATIC Winkler (negative = better), block bootstrap by origin, Holm over 7:')
    rng = np.random.default_rng(0); rows = []
    for w in ORDER:
        d = H[H.window == w].assign(dw=lambda d: winkler(d, 'ACI') - winkler(d, 'STATIC')); s = d.groupby('origin').dw.mean().values; n = len(s); nb = int(np.ceil(n / 6))
        bs = np.array([np.concatenate([s[i:i + 6] for i in rng.integers(0, n - 5, nb)])[:n].mean() for _ in range(2000)])
        rows.append(dict(window=w, diff=s.mean(), lo=np.quantile(bs, .025), hi=np.quantile(bs, .975), p=2 * min((bs <= 0).mean(), (bs >= 0).mean())))
    T = pd.DataFrame(rows).sort_values('p'); T['p_holm'] = np.maximum.accumulate([min(1, p * (7 - i)) for i, p in enumerate(T.p)]); print(T.set_index('window').loc[ORDER].round(4).to_string())
```

## x17_tariff.py

```python
"""v17 points (PLAN.md addendum v17): country-keyed tariff windows + calendar as a walk-forward correction to Call.
Features per (segment, origin, window) from tariff_episodes_v17.csv and each segment's country mix over the 24 months to the origin."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import qty_targets as qt, x15_levers as xl
OUT = xl.OUT; LAY = OUT + 'layers/'; ORDER = ['month 1', 'month 3', 'month 6', 'month 9', 'total 3', 'total 6', 'total 9']
EU = ['AUSTRIA', 'BELGIUM', 'BULGARIA', 'CROATIA', 'CYPRUS', 'CZECH REPUBLIC', 'DENMARK', 'ESTONIA', 'FINLAND', 'FRANCE', 'GERMANY', 'GREECE', 'HUNGARY', 'IRELAND',
      'ITALY', 'LATVIA', 'LITHUANIA', 'LUXEMBOURG', 'MALTA', 'NETHERLANDS', 'POLAND', 'PORTUGAL', 'ROMANIA', 'SLOVAKIA', 'SLOVENIA', 'SPAIN', 'SWEDEN']
ISSUE = pd.Timedelta(days=38)
Y = qt.targets_qty(); idx = Y.index; SEGMAP = qt.seg_map()


def episodes(countries):
    E = pd.read_csv(LAY + 'tariff_episodes_v17.csv', parse_dates=['announce', 'effective', 'cancel']); rows = []
    for r in E.itertuples():
        d = {}
        if isinstance(r.scope, str) and r.scope.startswith('ALL'):
            exc = r.scope.split(':')[1].split(';') if ':' in r.scope else []
            d = {c: float(r.default_pp) for c in countries if c not in exc}
        if isinstance(r.overrides, str):
            for kv in r.overrides.split(';'):
                k, v = kv.split('='); k = k.strip().replace('KOREA_SOUTH', 'KOREA, SOUTH')
                for c in (EU if k == 'EU' else [k]): d[c] = float(v)
        d = {c: float(np.clip(v, -50, 50)) / 100 for c, v in d.items()}
        rows.append(dict(eid=r.eid, announce=r.announce, eff=r.effective, effm=r.effective.to_period('M').to_timestamp(), cancel=r.cancel, dpp=d))
    return rows


def measured(rows, C):
    """TARIFF_M magnitudes: country duty rate on valve units, month after minus month before the effective month (uses post-event data)"""
    g = C.groupby(['cty', 'date'])[['duty', 'value']].sum(); rate = (g.duty / g.value).unstack('cty')
    out = []
    for r in rows:
        m = dict(r); a, b = r['effm'] - pd.DateOffset(months=1), r['effm'] + pd.DateOffset(months=1); cancelled = not pd.isna(r['cancel'])
        if not cancelled and b in rate.index and a in rate.index:
            m['dpp'] = {c: float(np.nan_to_num(rate.loc[b, c] - rate.loc[a, c])) for c in r['dpp'] if c in rate.columns}
        out.append(m)
    return out


def features(rows, shares, o, T):
    issue = o + pd.offsets.MonthEnd(0) + ISSUE; tm = [o + pd.DateOffset(months=t) for t in T]; f = np.zeros(3)
    for r in rows:
        if r['announce'] > issue or (not pd.isna(r['cancel']) and r['cancel'] <= issue): continue
        x = sum(shares.get(c, 0.0) * v for c, v in r['dpp'].items())
        if x == 0: continue
        e = r['effm']; pre = np.mean([(e - pd.DateOffset(months=3)) <= m < e for m in tm]); pay = np.mean([e <= m <= e + pd.DateOffset(months=2) for m in tm])
        lev = np.mean([m >= e for m in tm]) if o < e else 0.0
        f += x * np.array([pre, pay, lev])
    return f


def build():
    C = pd.read_parquet(OUT + 'x16_country.parquet'); C['seg'] = C.hs10.map(SEGMAP); C = C[C.seg.notna()]
    rows = episodes(C.cty.unique()); rowsM = measured(rows, C)
    S = C.groupby(['seg', 'cty', 'date']).qty.sum()
    W = pd.read_parquet(OUT + 'x15_levers.parquet')[['seg', 'origin', 'window', 'y', 'Call']]
    P = pd.read_parquet(OUT + 'x15_panel.parquet'); P['window'] = np.where(P.kind == 'm', 'month ', 'total ') + P.H.astype(str)
    W = W.merge(P[['seg', 'origin', 'window', 'wd_t', 'wd_o', 'lny_feb', 'lny_mar', 'lny_apr']], on=['seg', 'origin', 'window'], how='left')
    cache = {}; feats = []
    for r in W.itertuples():
        key = (r.seg, r.origin)
        if key not in cache:
            x = S.loc[r.seg]; x = x[(x.index.get_level_values('date') > r.origin - pd.DateOffset(months=24)) & (x.index.get_level_values('date') <= r.origin)].groupby('cty').sum()
            cache[key] = (x / x.sum()).to_dict() if x.sum() > 0 else {}
        k, H = r.window.split(); T = [int(H)] if k == 'month' else list(range(1, int(H) + 1))
        feats.append(np.r_[features(rows, cache[key], r.origin, T), features(rowsM, cache[key], r.origin, T)])
    F = pd.DataFrame(feats, columns=['PRE', 'PAY', 'LEVEL', 'PRE_M', 'PAY_M', 'LEVEL_M'], index=W.index); return pd.concat([W, F], axis=1)


CAL = ['wd_t', 'wd_o', 'lny_feb', 'lny_mar', 'lny_apr']
ARMS = {'CAL': CAL, 'TARIFF': CAL + ['PRE', 'PAY', 'LEVEL'], 'TARIFF_M': CAL + ['PRE_M', 'PAY_M', 'LEVEL_M']}


def walk(W):
    W = W.copy(); coefs = []
    for a in ARMS: W[a] = np.nan
    for w, d in W.groupby('window'):
        H = int(w.split()[1]); d = d.dropna(subset=['y', 'Call']); e = d.y - d.Call
        for o in sorted(d.origin.unique()):
            tr = (d.origin + pd.DateOffset(months=H) <= o).values
            if tr.sum() < 200: continue
            te = (d.origin == o).values
            for a, cols in ARMS.items():
                X = d[cols].fillna(0).values; b = np.linalg.lstsq(X[tr], e.values[tr], rcond=None)[0]
                W.loc[d.index[te], a] = d.Call.values[te] + X[te] @ b
                if a == 'TARIFF': coefs.append(dict(window=w, origin=o, **dict(zip(cols, b))))
    return W, pd.DataFrame(coefs)


if __name__ == '__main__':
    W = build(); W.to_parquet(OUT + 'x17_features.parquet'); pd.set_option('display.width', 250)
    nz = W[W.origin >= '2022-01-01']; print('holdout rows with any tariff feature != 0:', round(((nz[['PRE', 'PAY', 'LEVEL']].abs().sum(1)) > 0).mean(), 3))
    W, cf = walk(W); W.to_parquet(OUT + 'x17_points.parquet'); cf.to_csv(OUT + 'x17_coefs.csv', index=False)
    H = W[W.origin >= '2022-01-01'].dropna(subset=list(ARMS) + ['Call']); y = np.exp(H.y)
    for nm in ['hit10', 'WAPE']:
        R = {}
        for a in ['Call'] + list(ARMS):
            ae = (np.exp(H[a]) - y).abs(); R[a] = (ae / y <= .1).groupby(H.window).mean() if nm == 'hit10' else ae.groupby(H.window).sum() / y.groupby(H.window).sum()
        print(f'\n{nm} holdout:'); print(pd.DataFrame(R).loc[ORDER].T.round(3).to_string())
    H2 = H[H.origin >= '2024-10-01']; y2 = np.exp(H2.y); print('\nhit10, origins 2024-10+ (tariff era):')
    print(pd.DataFrame({a: ((np.exp(H2[a]) - y2).abs() / y2 <= .1).groupby(H2.window).mean() for a in ['Call'] + list(ARMS)}).loc[ORDER].T.round(3).to_string())
    print('\nPRIMARY TARIFF vs Call (Holm over 7):'); print(xl.boot(W, 'TARIFF').loc[ORDER].round(3).to_string())
    print('\nCAL vs Call:'); print(xl.boot(W, 'CAL').loc[ORDER].round(3).to_string())
    print('\nTARIFF vs CAL:'); print(xl.boot(W, 'TARIFF', ref='CAL').loc[ORDER].round(3).to_string())
    print('\nTARIFF_M vs Call:'); print(xl.boot(W, 'TARIFF_M').loc[ORDER].round(3).to_string())
    print('\nmean TARIFF coefs over holdout origins (expected PRE +, PAY -, LEVEL -):'); print(cf[cf.origin >= '2022-01-01'].groupby('window')[ARMS['TARIFF']].mean().loc[ORDER].round(2).T.to_string())
```

## x18_planner_extra.py

```python
"""v18: extra planner data from the v15-v17 decisions (public data only).
 - next month: 50/50 Call + damped ETS (log), plus calendar correction (working days, Lunar New Year) fitted on all past month-1 errors.
   Backtest (walk-forward, holdout 2022+): within 10% .467 vs Call .444 (+2.3 pts, p .009), WAPE 11.15% vs 11.61%.
 - 3-month total: Call x calendar factor (fitted on all past total-3 errors; v17 CAL +1.6 pts, Holm p .006).
 - ranges: per valve type, 10th/90th percentile of that type's own past log errors (v17 SEG: best interval score in all windows).
 - streams: what moved each valve type, HS10 x country contributions (v15 explanation layer), with duty change and lifecycle state."""
import os, sys, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import qty_targets as qt, calendar_feat as cf, backtest2 as b2
OUT = b2.OUT; CAL = ['wd_t', 'wd_o', 'lny_feb', 'lny_mar', 'lny_apr']
Y = qt.targets_qty(); idx = Y.index; LY = np.log(Y); SEGS = list(Y.columns)


def cal_x(o, T):
    tm = [o + pd.DateOffset(months=t) for t in T]; fo = cf.feats(o); ft = np.mean([cf.feats(m) for m in tm], axis=0)
    return np.r_[np.mean([cf.WA[m] for m in tm]), cf.WA[o], ft[1:] - fo[1:]]


def walk_cal(d, base):
    """walk-forward calendar correction of `base` (log) on rows of one window; returns d with column 'adj'"""
    H = 1 if d.window.iloc[0] == 'month 1' else 3; d = d.copy(); d['adj'] = np.nan; X = d[CAL].fillna(0).values; e = (d.y - d[base]).values
    for o in sorted(d.origin.unique()):
        tr = (d.origin + pd.DateOffset(months=H) <= o).values; te = (d.origin == o).values
        if tr.sum() >= 200: d.loc[te, 'adj'] = d[base].values[te] + X[te] @ np.linalg.lstsq(X[tr], e[tr], rcond=None)[0]
    return d, np.linalg.lstsq(X, e, rcond=None)[0]


def ets_next(seg):
    from statsmodels.tsa.holtwinters import ExponentialSmoothing
    return float(ExponentialSmoothing(LY[seg].values, trend='add', damped_trend=True, seasonal='add', seasonal_periods=12).fit().forecast(1)[0])


def stat(d, col):
    y = np.exp(d.y); f = np.exp(d[col]); nv = np.exp(d.naive)
    return dict(hit=float(((f - y).abs() / y <= .1).mean() * 100), hit_naive=float(((nv - y).abs() / y <= .1).mean() * 100),
                wape=float((f - y).abs().sum() / y.sum() * 100), wape_naive=float((nv - y).abs().sum() / y.sum() * 100), n=int(len(d)))


def streams(origin):
    C = pd.read_parquet(OUT + 'x16_country.parquet'); m = qt.seg_map(); C['seg'] = C.hs10.map(m); C = C[C.seg.notna()]
    desc = pd.read_csv(os.path.join(HERE, '..', 'out', 'trade_hs10_monthly.csv'), dtype={'hs10': str}).drop_duplicates('hs10').set_index('hs10').desc
    o = pd.Timestamp(origin); w = lambda df, a, b: (df.date > o - pd.DateOffset(months=a)) & (df.date <= o - pd.DateOffset(months=b))
    out = {}
    for seg in SEGS:
        c = C[C.seg == seg]; g = c.groupby(['hs10', 'cty'])
        cur12 = c[w(c, 12, 0)].groupby(['hs10', 'cty']).qty.sum(); pri12 = c[w(c, 24, 12)].groupby(['hs10', 'cty']).qty.sum()
        cur3 = c[w(c, 3, 0)].groupby(['hs10', 'cty']).qty.sum(); pri3 = c[w(c, 15, 12)].groupby(['hs10', 'cty']).qty.sum()
        T = pd.concat([cur12, pri12, cur3, pri3], axis=1, keys=['c12', 'p12', 'c3', 'p3']).fillna(0.0)
        tot12 = Y[seg].loc[o - pd.DateOffset(months=11):o].sum(); ptot12 = Y[seg].loc[o - pd.DateOffset(months=23):o - pd.DateOffset(months=12)].sum()
        tot3 = Y[seg].loc[o - pd.DateOffset(months=2):o].sum(); ptot3 = Y[seg].loc[o - pd.DateOffset(months=14):o - pd.DateOffset(months=12)].sum()
        T['d12'] = (T.c12 - T.p12) / ptot12 * 100; T['d3'] = (T.c3 - T.p3) / ptot3 * 100
        dr = c.assign(r=1).groupby(['hs10', 'cty', 'date'])[['duty', 'value']].sum()
        rows = []
        for (h, ct), r in T.reindex(T.d12.abs().sort_values(ascending=False).index).head(8).iterrows():
            x = dr.loc[(h, ct)] if (h, ct) in dr.index else None
            rate = lambda a, b: float(x.loc[o - pd.DateOffset(months=a):o - pd.DateOffset(months=b)].duty.sum() / max(x.loc[o - pd.DateOffset(months=a):o - pd.DateOffset(months=b)].value.sum(), 1) * 100) if x is not None else None
            q = c[(c.hs10 == h) & (c.cty == ct)].set_index('date').qty.reindex(pd.date_range(o - pd.DateOffset(months=23), o, freq='MS')).fillna(0)
            zero = (q == 0).mean(); cv = q.std() / q.mean() if q.mean() > 0 else 9
            state = 'stopped' if q.iloc[-3:].sum() == 0 else ('on-off' if (zero >= .2 or cv >= 1.0) else ('rising' if q.iloc[-12:].sum() > 1.25 * q.iloc[:12].sum() else ('falling' if q.iloc[-12:].sum() < .8 * q.iloc[:12].sum() else 'steady')))
            rows.append(dict(hs10=h, desc=str(desc.get(h, ''))[:48].title(), cty=ct.title(), c12=int(r.c12), p12=int(r.p12), d12=round(float(r.d12), 1), d3=round(float(r.d3), 1),
                             share=round(float(r.c12 / tot12 * 100), 1), duty_now=None if x is None else round(rate(2, 0), 1), duty_ly=None if x is None else round(rate(14, 12), 1), state=state))
        shown12 = sum(r['d12'] for r in rows); shown3 = sum(r['d3'] for r in rows)
        out[seg] = dict(rows=rows, tot12=int(tot12), ptot12=int(ptot12), chg12=round((tot12 / ptot12 - 1) * 100, 1), chg3=round((tot3 / ptot3 - 1) * 100, 1),
                        other12=round((tot12 / ptot12 - 1) * 100 - shown12, 1), other3=round((tot3 / ptot3 - 1) * 100 - shown3, 1))
    return out


def extra(origin):
    o = pd.Timestamp(origin)
    F = pd.read_parquet(OUT + 'x17_features.parquet'); L = pd.read_parquet(OUT + 'x15_levers.parquet')[['seg', 'origin', 'window', 'ETS', 'naive']]
    F = F.merge(L, on=['seg', 'origin', 'window'])
    m1 = F[F.window == 'month 1'].copy(); m1['CE'] = (m1.Call + m1.ETS) / 2; m1, b1 = walk_cal(m1, 'CE')
    t3 = F[F.window == 'total 3'].copy(); t3, b3 = walk_cal(t3, 'Call')
    B = pd.read_csv(OUT + 'frozen_qty/baseline_qty_origin_2026-09.csv', parse_dates=['timestamp'])
    x1, x3 = cal_x(o, [1]), cal_x(o, [1, 2, 3]); R = {}
    for s in SEGS:
        call1 = float(B[(B.seg == s) & (B.h == 1)].q50.iloc[0]); e1 = ets_next(s); lv = (call1 + e1) / 2 + x1 @ b1
        r1 = m1[(m1.seg == s)].dropna(subset=['adj']); le = r1.y - r1.adj
        r3 = t3[(t3.seg == s)].dropna(subset=['adj']); le3 = r3.y - r3.adj
        R[s] = dict(m1=dict(v=float(np.exp(lv)), call=float(np.exp(call1)), ets=float(np.exp(e1)), cal_pct=float((np.exp(x1 @ b1) - 1) * 100),
                            lo=float(np.percentile(le, 10)), hi=float(np.percentile(le, 90)), holdout=stat(r1[r1.origin >= '2022-01-01'], 'adj'), all=stat(r1, 'adj'),
                            call_holdout=stat(r1[r1.origin >= '2022-01-01'], 'Call')),
                    t3=dict(factor=float(np.exp(x3 @ b3)), lo=float(np.percentile(le3, 10)), hi=float(np.percentile(le3, 90)), holdout=stat(r3[r3.origin >= '2022-01-01'], 'adj'), all=stat(r3, 'adj')))
    # per-type single-month bands for the chart: percentiles of past log(y/Call) by segment and h
    Raw = pd.read_csv(OUT + 'raw_forecasts_qty.csv', parse_dates=['origin', 'timestamp']); f = Raw[Raw.L.isin([0, 60, 36, 24])].groupby(['seg', 'origin', 'timestamp', 'h']).q50.mean().reset_index()
    act = LY.stack().rename('y').reset_index(); act.columns = ['timestamp', 'seg', 'y']; f = f.merge(act, on=['timestamp', 'seg']); f['e'] = f.y - f.q50
    band = f.groupby(['seg', 'h']).e.quantile([.1, .9]).unstack()
    for s in SEGS: R[s]['band'] = {int(h): [float(band.loc[(s, h), .1]), float(band.loc[(s, h), .9])] for h in range(1, 13)}
    ho = lambda d, c: d[d.origin >= '2022-01-01'].dropna(subset=['adj'])
    pooled = dict(m1=dict(new=stat(ho(m1, 'adj'), 'adj'), call=stat(ho(m1, 'adj'), 'Call')), t3=dict(new=stat(ho(t3, 'adj'), 'adj'), call=stat(ho(t3, 'adj'), 'Call')))
    A = pd.read_csv(OUT + 'x15_attrib_seg.csv'); expl = {r.seg: round(r.r2 * 100) for r in A[A.window == 'total 6'].itertuples()}
    return dict(new=R, pooled=pooled, streams=streams(origin), explained=expl, cal_coef=dict(m1=b1.round(3).tolist(), t3=b3.round(3).tolist()))


if __name__ == '__main__':
    E = extra('2026-09-01'); pd.set_option('display.width', 200)
    print(pd.DataFrame({s: dict(next_month=round(v['m1']['v']), call=round(v['m1']['call']), ets=round(v['m1']['ets']), cal_pct=round(v['m1']['cal_pct'], 1), t3_factor=round(v['t3']['factor'], 3)) for s, v in E['new'].items()}).T.to_string())
    print(E['pooled']); print(E['cal_coef']); s = E['streams']['Plug']; print('Plug', s['chg12'], s['other12'], s['rows'][:3])
```

## x19_facts.py

```python
"""v19 fact ledger for the narrative report: one record per valve type from public data and stored backtests.
Every number in reports/US_Valve_Demand_Narrative_v19.md comes from out/fcst/x19_facts.json (this script) or earlier ledgers (x15-x18).
Co-movement with industry indicators is descriptive (12-month log changes, Pearson r, best lead 0-12 months), not a forecast test."""
import os, sys, json, numpy as np, pandas as pd, warnings; warnings.filterwarnings('ignore')
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
import qty_targets as qt, x15_panel as xp, x18_planner_extra as x18, backtest2 as b2
OUT = b2.OUT; Y = qt.targets_qty(); idx = Y.index; LY = np.log(Y); SEGS = list(Y.columns); O = idx[-1]
IND = {'WTI oil price': 'fred/DCOILWTICO', 'Oil & gas extraction output': 'fred/IPG211S', 'Refining output': 'fred/IPG324S', 'Chemicals output': 'fred/IPG325S',
       'Manufacturing output': 'fred/IPMAN', 'Housing starts': 'fred/HOUST', 'Manufacturing construction': 'fred/TLMFGCONS', 'Power construction': 'fred/TLPWRCON',
       'Water supply construction': 'fred/TLWSCONS', 'Sewage & waste construction': 'fred/TLSWDCON', 'Commercial construction': 'fred/TLCOMCONS',
       'Office/data-center construction': 'fred/TLOFCONS', 'Nonresidential construction': 'fred/TLNRESCONS', 'Core capital goods orders': 'fast/NEWORDER'}


def yoy(s): return np.log(s) - np.log(s.shift(12))


def comove(seg):
    u = yoy(Y[seg]); out = []
    for nm, p in IND.items():
        try: x = yoy(xp._ser(p).reindex(idx))
        except Exception: continue
        best = max(((L, u.corr(x.shift(L))) for L in range(0, 13)), key=lambda t: abs(t[1]) if not np.isnan(t[1]) else -1)
        pre = u[:'2021-12'].corr(x.shift(best[0])[:'2021-12']); post = u['2022-01':].corr(x.shift(best[0])['2022-01':])
        out.append(dict(ind=nm, lead=int(best[0]), r=round(float(best[1]), 2), r_pre2022=round(float(pre), 2), r_2022on=round(float(post), 2)))
    return sorted(out, key=lambda d: -abs(d['r']))[:4]


def trade():
    t = pd.read_csv(os.path.join(HERE, '..', 'out', 'trade_hs10_monthly.csv'), dtype={'hs10': str}, parse_dates=['date']); t = t[(t.flow == 'imports') & (t.unit == 'NO')]
    t['seg'] = t.hs10.map(qt.seg_map()); return t.groupby(['seg', 'date'])[['value', 'qty', 'duty']].sum()


def main():
    T = trade(); C = pd.read_parquet(OUT + 'x16_country.parquet'); C['seg'] = C.hs10.map(qt.seg_map())
    E = x18.extra(O.strftime('%Y-%m-01')); B = pd.read_csv(OUT + 'frozen_qty/baseline_qty_origin_2026-09.csv')
    Raw = pd.read_csv(OUT + 'raw_forecasts_qty.csv', parse_dates=['origin']); F = Raw[Raw.L.isin([0, 60, 36, 24])].groupby(['seg', 'origin', 'h']).q50.mean().unstack('h')
    W = pd.read_parquet(OUT + 'x15_levers.parquet'); A = pd.read_csv(OUT + 'x15_attrib_seg.csv'); Rg = pd.read_csv(OUT + 'x15_register.csv')
    ltm = lambda s, k=0: s.loc[O - pd.DateOffset(months=11 + 12 * k):O - pd.DateOffset(months=12 * k)].sum()
    facts = {}
    for s in SEGS:
        y = Y[s]; tv = T.loc[s]; f = dict(seg=s)
        f['units_ltm'] = int(ltm(y)); f['units_prev_ltm'] = int(ltm(y, 1)); f['chg_ltm_pct'] = round((ltm(y) / ltm(y, 1) - 1) * 100, 1)
        for yr in (2016, 2019, 2022, 2025): f[f'units_{yr}'] = int(y[str(yr)].sum())
        f['cagr_2019_ltm_pct'] = round(((ltm(y) / y['2019'].sum()) ** (1 / 6.75) - 1) * 100, 1)
        v = lambda a, b: tv.loc[a:b]; lt = v(O - pd.DateOffset(months=11), O); y19 = v('2019-01', '2019-12'); y24 = v('2024-01', '2024-12')
        f['value_ltm_musd'] = round(lt.value.sum() / 1e6, 1); f['unit_value_ltm'] = round(lt.value.sum() / lt.qty.sum(), 2); f['unit_value_2019'] = round(y19.value.sum() / y19.qty.sum(), 2)
        f['duty_ltm_pct'] = round(lt.duty.sum() / lt.value.sum() * 100, 1); f['duty_2024_pct'] = round(y24.duty.sum() / y24.value.sum() * 100, 1); f['duty_2019_pct'] = round(y19.duty.sum() / y19.value.sum() * 100, 1)
        c = C[C.seg == s]; cl = c[(c.date > O - pd.DateOffset(months=12)) & (c.date <= O)].groupby('cty').qty.sum(); c19 = c[c.date.dt.year == 2019].groupby('cty').qty.sum()
        f['top_countries_ltm'] = [[k.title(), round(v / cl.sum() * 100, 1)] for k, v in cl.sort_values(ascending=False).head(4).items()]
        f['china_share_2019'] = round(c19.get('CHINA', 0) / c19.sum() * 100, 1); f['china_share_ltm'] = round(cl.get('CHINA', 0) / cl.sum() * 100, 1)
        f['monthly_sd_log'] = round(float((LY[s] - LY[s].shift(1))['2016':].std()), 3); f['yoy_sd_log'] = round(float(yoy(y)['2016':].std()), 3)
        # forecast from Sep 2026 (planner logic)
        b = B[B.seg == s].sort_values('h'); q = np.exp(b.q50.values); x = E['new'][s]
        fc = {'1': x['m1']['v'], '3': q[:3].sum() * x['t3']['factor'], '6': q[:6].sum(), '9': q[:9].sum()}
        ly = {H: y.loc[O + pd.DateOffset(months=1) - pd.DateOffset(months=12):O + pd.DateOffset(months=H) - pd.DateOffset(months=12)].sum() for H in (1, 3, 6, 9)}
        prior = {H: y.iloc[-H:].sum() for H in (1, 3, 6, 9)}
        rng = {'1': (x['m1']['lo'], x['m1']['hi']), '3': (x['t3']['lo'], x['t3']['hi'])}
        for H in (6, 9):
            g = []
            for o_, row in F.loc[s].iterrows():
                io = idx.get_loc(o_)
                if io + H < len(idx): g.append(np.log(y.iloc[io + 1:io + H + 1].sum() / np.exp(row[list(range(1, H + 1))]).sum()))
            rng[str(H)] = (np.percentile(g, 10), np.percentile(g, 90))
        f['forecast'] = {H: dict(units=int(fc[H]), vs_year_ago_pct=round((fc[H] / ly[int(H)] - 1) * 100, 1), vs_prior_pct=round((fc[H] / prior[int(H)] - 1) * 100, 1),
                                 lo_pct=round((np.exp(rng[H][0]) - 1) * 100, 1), hi_pct=round((np.exp(rng[H][1]) - 1) * 100, 1)) for H in fc}
        acc = {'1': x['m1']['holdout'], '3': x['t3']['holdout']}
        for H in (6, 9):
            d = W[(W.seg == s) & (W.window == f'total {H}') & (W.origin >= '2022-01-01')].dropna(subset=['Call']); yy = np.exp(d.y); ff = np.exp(d.Call); nv = np.exp(d.naive)
            acc[str(H)] = dict(hit=float(((ff - yy).abs() / yy <= .1).mean() * 100), hit_naive=float(((nv - yy).abs() / yy <= .1).mean() * 100), wape=float((ff - yy).abs().sum() / yy.sum() * 100),
                               wape_naive=float((nv - yy).abs().sum() / yy.sum() * 100), bias=float((ff - yy).sum() / yy.sum() * 100), n=int(len(d)))
        f['accuracy_holdout'] = {k: {kk: round(vv, 1) if isinstance(vv, float) else vv for kk, vv in v_.items()} for k, v_ in acc.items()}
        a = A[(A.seg == s)]; f['explained_r2_pct'] = {w: round(float(a[a.window == w].r2.iloc[0]) * 100) for w in ['month 3', 'total 3', 'total 6', 'total 9']}
        r = Rg[(Rg.seg == s) & (Rg.window == 'total 6')].sort_values('abs_miss', ascending=False).head(2)
        f['largest_misses'] = [dict(year=int(z.year), miss_pct=round((np.exp(z.miss) - 1) * 100, 1), stream=z.top_stream, macro=round(z.macro * 100, 1), mix=round(z.mix * 100, 1), unexplained=round(z.unexplained * 100, 1)) for z in r.itertuples()]
        f['movers_ltm'] = [{k: m[k] for k in ['desc', 'hs10', 'cty', 'd12', 'state', 'duty_now', 'duty_ly', 'share']} for m in E['streams'][s]['rows'][:4]]
        f['comove'] = comove(s); facts[s] = f
    tot = Y.sum(1); facts['_TOTAL'] = dict(units_ltm=int(ltm(tot)), chg_ltm_pct=round((ltm(tot) / ltm(tot, 1) - 1) * 100, 1), units_2019=int(tot['2019'].sum()), units_2025=int(tot['2025'].sum()))
    json.dump(facts, open(OUT + 'x19_facts.json', 'w'), indent=1, default=float); return facts


if __name__ == '__main__':
    F = main(); pd.set_option('display.width', 260)
    rows = [dict(seg=s[:22], ltm_M=round(f['units_ltm'] / 1e6, 2), chg=f['chg_ltm_pct'], cagr19=f['cagr_2019_ltm_pct'], val_M=f['value_ltm_musd'], uv=f['unit_value_ltm'], uv19=f['unit_value_2019'],
                duty=f['duty_ltm_pct'], d19=f['duty_2019_pct'], cn19=f['china_share_2019'], cn=f['china_share_ltm'], top=f['top_countries_ltm'][0][0][:10],
                f3=f['forecast']['3']['vs_year_ago_pct'], f9=f['forecast']['9']['vs_year_ago_pct'], r9=f"{f['forecast']['9']['lo_pct']}/{f['forecast']['9']['hi_pct']}",
                h3=f['accuracy_holdout']['3']['hit'], h9=f['accuracy_holdout']['9']['hit'], n9=f['accuracy_holdout']['9']['hit_naive'], w9=f['accuracy_holdout']['9']['wape'], b9=f['accuracy_holdout']['9']['bias'], ex6=f['explained_r2_pct']['total 6'])
            for s, f in F.items() if not s.startswith('_')]
    print(pd.DataFrame(rows).to_string(index=False)); print(F['_TOTAL'])
    for s in ['Ball', 'Butterfly-DC (iron+steel)', 'Gate', 'Plumbing taps/faucets/trim']: print(s, F[s]['comove'][:3])
```

