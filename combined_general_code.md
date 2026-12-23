## build_html.py

```python
"""Render valve_eda/out/report_data.json + findings.json into one self-contained interactive HTML file."""
import html
import json
import os

B = os.path.dirname(os.path.abspath(__file__))
data = json.load(open(f'{B}/out/report_data.json'))
findings = json.load(open(f'{B}/findings.json')) if os.path.exists(f'{B}/findings.json') else {}
plotly = open(f'{B}/vendor/plotly-2.35.2.min.js').read()

SECTIONS = [
    ('summary', 'Summary'),
    ('trade', '1. Demand by valve category (trade)'),
    ('domestic', '2. Domestic production and apparent consumption'),
    ('prices', '3. Prices'),
    ('companies', '4. Public companies and federal purchasing'),
    ('projects', '5. Projects and expansions (LNG, pipelines, fabs, data centers, water)'),
    ('drivers', '6. Demand drivers'),
    ('horizons', '7. Short / medium / long-term direction'),
    ('timing', '8. Data freshness and release timing'),
    ('verify', '9. Web verification of claims'),
    ('methods', '10. Methods, caveats, data'),
]

css = """
:root{--bg:#f7f7f5;--card:#fff;--ink:#1d1d1f;--muted:#5f6368;--line:#e2e2de;--accent:#2f5d8a;--up:#1e7d3a;--down:#b3261e;--flat:#7a7a7a;--grid:#e9e9e6}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){--bg:#141518;--card:#1d1f23;--ink:#e8e8e6;--muted:#a3a7ad;--line:#2e3137;--accent:#7fb0e0;--up:#5cc27a;--down:#ff7a70;--flat:#9a9a9a;--grid:#2a2d33}}
:root[data-theme="dark"]{--bg:#141518;--card:#1d1f23;--ink:#e8e8e6;--muted:#a3a7ad;--line:#2e3137;--accent:#7fb0e0;--up:#5cc27a;--down:#ff7a70;--flat:#9a9a9a;--grid:#2a2d33}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.55 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
header{padding:28px 16px 12px;max-width:1240px;margin:auto}h1{margin:0 0 6px;font-size:26px}h2{margin:36px 0 10px;font-size:21px;border-bottom:2px solid var(--line);padding-bottom:6px}
h3{font-size:16px;margin:18px 0 6px}.sub{color:var(--muted)}main{max-width:1240px;margin:auto;padding:0 16px 60px}
nav{position:sticky;top:0;background:var(--bg);border-bottom:1px solid var(--line);z-index:5;overflow-x:auto;white-space:nowrap;padding:8px 16px}
nav a{color:var(--accent);text-decoration:none;margin-right:16px;font-size:14px}.card{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:14px;margin:14px 0}
.note{color:var(--muted);font-size:13px;margin-top:6px}.plot{width:100%;min-height:440px}
table{border-collapse:collapse;width:100%;font-size:13px}th,td{border-bottom:1px solid var(--line);padding:5px 7px;text-align:left;vertical-align:top}th{position:sticky;top:38px;background:var(--card)}
td.num{text-align:right;font-variant-numeric:tabular-nums}.tw{overflow-x:auto;max-height:620px;overflow-y:auto}
.up{color:var(--up);font-weight:600}.down{color:var(--down);font-weight:600}.flat{color:var(--flat)}
.kf li{margin:6px 0}select{font:inherit;padding:4px 6px;background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:6px}
.badge{display:inline-block;font-size:11px;padding:1px 6px;border-radius:9px;border:1px solid var(--line);color:var(--muted)}
button.theme{float:right;font:inherit;font-size:13px;background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:6px;padding:3px 8px;cursor:pointer}
"""

js = r"""
const DATA = __DATA__; const F = __FINDINGS__;
const css = n => getComputedStyle(document.documentElement).getPropertyValue(n).trim();
const fmt = (v, d=1) => (v===null||v===undefined||Number.isNaN(v)) ? 'â€“' : Number(v).toLocaleString(undefined,{maximumFractionDigits:d,minimumFractionDigits:d});
const dirc = d => !d ? '' : d.startsWith('up') ? 'up' : d.startsWith('down') ? 'down' : 'flat';
const arrow = d => !d ? '' : d.startsWith('up') ? 'â–² ' : d.startsWith('down') ? 'â–¼ ' : 'â–¬ ';
function baseLayout(l){ const ink=css('--ink'), grid=css('--grid');
  const L = Object.assign({}, l, {paper_bgcolor:'rgba(0,0,0,0)', plot_bgcolor:'rgba(0,0,0,0)', font:{color:ink, size:12},
    legend:Object.assign({orientation:'h', y:-0.18}, l.legend||{}), margin:Object.assign({t:50,l:60,r:30,b:60}, l.margin||{})});
  ['xaxis','yaxis','yaxis2'].forEach(a=>{ if(L[a]||a!=='yaxis2'){ L[a]=Object.assign({gridcolor:grid, zerolinecolor:grid}, L[a]||{}); }});
  if(L.title) L.title = Object.assign({font:{size:14}}, L.title); return L; }
const COLORS = ['#2f5d8a','#d9822b','#3a9e5f','#c0392b','#7d5ba6','#8c6d31','#d16ba5','#5f6b73','#b5b83a','#1fa2b3','#e0a400','#6b8e23','#a0522d','#4b0082','#008b8b'];
function draw(el, f){ Plotly.react(el, f.data, Object.assign(baseLayout(f.layout), {colorway:COLORS}), {responsive:true, displaylogo:false}); }
const plots = [];
function addFig(container, f){ const c=document.createElement('div'); c.className='card';
  c.innerHTML = `<div class="plot" id="p_${f.id}"></div>` + (f.note?`<div class="note">${f.note}</div>`:'');
  container.appendChild(c); plots.push([`p_${f.id}`, f]); }
function table(container, cols, rows, opts={}){ const w=document.createElement('div'); w.className='card';
  let h = (opts.title?`<h3>${opts.title}</h3>`:'') + '<div class="tw"><table><thead><tr>' + cols.map(c=>`<th>${c[0]}</th>`).join('') + '</tr></thead><tbody>';
  rows.forEach(r=>{ h += '<tr>' + cols.map(c=>{ const v=c[1](r); return `<td class="${c[2]||''}">${v}</td>`; }).join('') + '</tr>'; });
  h += '</tbody></table></div>' + (opts.note?`<div class="note">${opts.note}</div>`:''); w.innerHTML=h; container.appendChild(w); }
function sec(id){ return document.getElementById('s_'+id); }

// summary
(function(){ const s=sec('summary'); const m=DATA.meta;
  s.innerHTML += `<p class="sub">Trade data through <b>${m.last_trade_month.slice(0,7)}</b> Â· ${m.n_hs_import} import and ${m.n_hs_export} export 10-digit lines Â· ${m.n_tests.toLocaleString()} driver tests Â· built ${m.built}</p>`;
  if(F.summary){ s.innerHTML += '<div class="card"><h3>Key findings</h3><ul class="kf">' + F.summary.map(x=>`<li>${x}</li>`).join('') + '</ul></div>'; }
  if(F.caveat_top){ s.innerHTML += `<div class="card note">${F.caveat_top}</div>`; }
})();

DATA.figs.forEach(f => addFig(sec(f.section) || sec('methods'), f));

// domestic tables
table(sec('domestic'), [['Series',r=>r.series],['Latest year',r=>r.last,'num'],['Latest $bn',r=>fmt(r.last_value_bn,2),'num'],['YoY %',r=>fmt(r.yoy),'num'],['CAGR % (nominal)',r=>fmt(r.cagr),'num'],['CAGR % (real, PPI-deflated)',r=>fmt(r.cagr_real),'num'],['Deflator',r=>r.deflator],['Span',r=>r.span]],
  DATA.tables.domestic_h, {title:'Domestic shipments: growth', note:'Real CAGR deflates each industry by its own BLS industry PPI (column Deflator).'});
table(sec('domestic'), [['Year',r=>r.year],['Domestic shipments $bn',r=>fmt(r.domestic_shipments/1e9,2),'num'],['Imports $bn',r=>fmt(r.imports/1e9,2),'num'],['Exports $bn',r=>fmt(r.exports/1e9,2),'num'],['Apparent consumption $bn',r=>fmt(r.apparent_consumption/1e9,2),'num'],['Real (2017 $) $bn',r=>fmt(r.real_ac_2017/1e9,2),'num'],['Import penetration %',r=>fmt(r.import_penetration_pct),'num']],
  DATA.tables.ac, {title:'Apparent consumption (total)'});
table(sec('domestic'), [['Category group',r=>r.group],['Year',r=>r.year],['Domestic product shipments $bn',r=>fmt(r.domestic/1e9,2),'num'],['Imports $bn',r=>fmt(r.imports/1e9,2),'num'],['Exports $bn',r=>fmt(r.exports/1e9,2),'num'],['Apparent consumption $bn',r=>fmt(r.apparent/1e9,2),'num'],['Status',r=>r.status]],
  DATA.tables.benchmark, {title:'Category benchmark: Economic Census years 2017 and 2022', note:'Mapping between Census product classes (NAPCS) and HTS lines is approximate: e.g. the HTS "Control & regulating" group also takes pressure-reducing valves; domestic "Gate/globe/check" includes stop-check and 3/4-way valves; safety/relief valves have no separate domestic product line (inside "all other miscellaneous industrial valves"). Exports are total exports (incl. re-exports of foreign goods). Where exports exceed domestic shipments the HS and Census product scopes clearly differ, so apparent consumption is not computed. Treat as a benchmark, not an exact category balance.'});

// project tables
table(sec('projects'), [['Project',r=>r.name],['Sector',r=>r.sector],['Status',r=>r.status],['State',r=>r.state||''],['Est. cost $M',r=>fmt(r.cost_m,0),'num'],['Sponsor',r=>r.sponsor||'']],
  DATA.tables.permits_top, {title:'Federal Permitting Dashboard: largest in-progress energy, pipeline and water projects'});
table(sec('companies'), [['Posted',r=>r.posted],['Type',r=>r.Type],['Agency',r=>r.agency],['PSC',r=>r.ClassificationCode],['Title',r=>r.Title]],
  DATA.tables.sam_top, {title:'Latest valve solicitations on SAM.gov (40 most recent)'});
table(sec('projects'), [['Project',r=>r.project],['Train',r=>r.train],['Bcf/d',r=>fmt(r.bcfd,2),'num'],['Status',r=>r.status],['In service',r=>r.in_service||'']],
  DATA.tables.lng_latest, {title:'U.S. LNG trains, latest EIA vintage'});
table(sec('projects'), [['Project',r=>r.project],['Location',r=>r.location],['Award $M',r=>fmt(r.amount_m,0),'num']],
  DATA.tables.chips_sites, {title:'CHIPS incentive awards by project (GAO, July 2025)'});

table(sec('projects'), [['Demand series',r=>r.demand],['Project driver',r=>r.driver],['Lag of best positive r (m)',r=>r.lag,'num'],['r',r=>fmt(r.r,2),'num'],['q (BH)',r=>Number(r.q).toExponential(1),'num'],['Timing',r=>r.timing]],
  DATA.tables.proj_timing, {title:'Project drivers: best-lag correlations (descriptive; not procurement timing)', note:'Negative lag = imports move before construction spending in smoothed data; a prewhitened re-test does not confirm any consistent lead. Separate BH family over 17 demand series Ã— 10 project drivers Ã— 37 lags.'});

// lead-lag selector
(function(){ const s=sec('drivers'); const c=document.createElement('div'); c.className='card';
  const P=DATA.tables.leadlag_profiles; const keys=Object.keys(P);
  c.innerHTML = `<h3>Lead-lag profile</h3><label>Demand series: <select id="llsel">${keys.map(k=>`<option>${k}</option>`).join('')}</select></label><div class="plot" id="p_ll"></div><div class="note">Correlation of 12-month changes at each lead of the driver (0 = same month, 12 = driver leads by a year). Shows the 8 drivers with the largest |r| at their best lead. Peaks away from 0 indicate leading indicators.</div>`;
  s.appendChild(c);
  const render=()=>{ const k=document.getElementById('llsel').value; draw('p_ll',{data:P[k], layout:{title:{text:k}, xaxis:{title:'driver lead (months)'}, yaxis:{title:'r', range:[-1,1]}, hovermode:'closest'}}); };
  document.addEventListener('DOMContentLoaded', ()=>{ document.getElementById('llsel').onchange=render; render(); });
})();
table(sec('drivers'), [['Demand series',r=>r.demand],['Driver',r=>r.driver],['Class',r=>r.link_class],['Group',r=>r.group],['Best lead (m)',r=>r.lag,'num'],['r',r=>fmt(r.r,2),'num'],['q (BH)',r=>Number(r.q).toExponential(1),'num'],['partial r vs mfg cycle',r=>fmt(r.partial_r,2),'num'],['r 2011-18',r=>fmt(r.r_pre,2),'num'],['r 2019+',r=>fmt(r.r_post,2),'num'],['r ex-COVID',r=>fmt(r.r_exCOVID,2),'num']],
  DATA.tables.robust, {title:'Robust driver relationships', note:'Robust = q < 0.05 after Benjamini-Hochberg across all tests, |r| â‰¥ 0.3, same sign in both subsamples, and |r| â‰¥ 0.3 with the COVID window removed. Class: <b>specific</b> = expected sign and |partial r| â‰¥ 0.3 after removing the manufacturing cycle; <b>cyclical</b> = mostly the shared business cycle; <b>counter-intuitive sign</b> = negative link with an activity driver, typically two cycles offset by half a period â€” reported, not interpreted. Correlation of growth rates, not proof of causation. A low partial r means the link mostly reflects the shared business cycle.'});
table(sec('drivers'), [['Company',r=>r.demand],['Driver',r=>r.driver],['Lead (quarters)',r=>r.lag_q,'num'],['r',r=>fmt(r.r,2),'num'],['q (BH)',r=>Number(r.q).toExponential(1),'num'],['n quarters',r=>r.n,'num']],
  DATA.tables.qbest, {title:'Company revenue vs drivers (quarterly, 4-quarter log change)', note:'Best lead 0-4 quarters; only pairs with q < 0.05 shown. Company revenue includes M&A and non-valve segments.'});

// timing
(function(){ const s=sec('timing'); const st=x=>x.startsWith('STALE')?'down':x.startsWith('behind')?'flat':x==='current'?'up':'';
  table(s, [['Series',r=>r.series],['Source',r=>r.source],['Event measured',r=>r.event],['Release lag (days)',r=>r.release_lag_d,'num'],['Last reference period',r=>r.last],['Expected by now',r=>r.expected],['Status',r=>`<span class="${st(r.status)}">${r.status}</span>`],['Note',r=>r.note]],
    DATA.tables.freshness, {title:'How current is each input?', note:'Expected = latest monthly period that should be public today given the release lag. Quarterly and daily series have no expected period here; their notes say what is excluded.'});
  table(s, [['Date',r=>r.date],['Source',r=>r.source],['Release',r=>r.release],['Action for this pipeline',r=>r.action]], DATA.tables.releases, {title:'Upcoming releases and revisions', note:'Dates marked [estimate] are inferred from last year. Revision events mean history changes, so the series should be re-pulled, not appended.'});
})();

// horizons
(function(){ const s=sec('horizons'); const H=DATA.tables.horizons;
  const groups=[['Demand (valve trade and domestic output)',h=>h.kind==='demand'],['Company revenue',h=>h.kind==='company'],['Prices',h=>h.kind==='price'],['Drivers',h=>h.kind.startsWith('driver')]];
  groups.forEach(([t,fn])=>{ table(s, [['Series',r=>r.series+(r.kind.startsWith('driver')?` <span class="badge">${r.kind.slice(7)}</span>`:'')],['Data to',r=>r.last],
     ['Short: latest 3m vs yr ago',r=>`<span class="${dirc(r.dir_short)}">${arrow(r.dir_short)}${fmt(r.short)} ${r.unit}</span>`,'num'],
     ['Medium: last 12m vs prior 12m',r=>`<span class="${dirc(r.dir_medium)}">${arrow(r.dir_medium)}${fmt(r.medium)} ${r.unit}</span>`,'num'],
     ['Long: 10-yr trend / yr (95% CI)',r=>`<span class="${dirc(r.dir_long)}">${arrow(r.dir_long)}${fmt(r.long)} [${fmt(r.long_lo)}, ${fmt(r.long_hi)}]</span>`,'num'],['Trend span',r=>r.long_span||'']],
     DATA.tables.horizons.filter(fn), {title:t}); });
  const S=DATA.tables.signals;
  table(s, [['Demand series',r=>r.demand],['Leading-indicator signal',r=>`<span class="${dirc(r.net)}">${arrow(r.net)}${r.net}</span>`],['Votes (driver: lead, r, latest driver change â†’ implied)',r=>r.votes.map(v=>`${v.driver}: ${v.lag}m lead (${fmt(v.usable_lead)}m usable after ${v.release_lag_d||0}d release lag), r=${fmt(v.r,2)}, ${fmt(v.driver_now)} as of ${v.asof.slice(0,7)} â†’ ${v.implied}`).join('<br>')]],
     S, {title:'Near-term (3-12 months) leading-indicator signal', note:'Uses only robust drivers that lead by â‰¥3 months and still give â‰¥1 month of warning after their release lag. Signal = |r|-weighted vote; "up"/"down" only when one side outweighs the other by 1.5Ã—. This is a directional indication from historical co-movement, not a forecast.'});
  if(F.horizon_notes){ const c=document.createElement('div'); c.className='card'; c.innerHTML='<h3>Interpretation</h3><ul class="kf">'+F.horizon_notes.map(x=>`<li>${x}</li>`).join('')+'</ul>'; s.appendChild(c); }
})();

// verification
(function(){ const s=sec('verify'); const V=F.verification||[];
  table(s, [['Claim in this report',r=>r.claim],['Independent source checked',r=>r.source],['Result',r=>`<b>${r.result}</b>`],['Note',r=>r.note||'']], V,
     {note:'Each claim was checked against a published source independent of the computation (official release pages or reputable reporting).'}); })();

// methods
(function(){ const s=sec('methods'); const c=document.createElement('div'); c.className='card'; c.innerHTML = F.methods_html||''; s.appendChild(c);
  table(s, [['Flow',r=>r.flow],['HS10',r=>r.hs10],['Description (Census short)',r=>r.desc],['Category',r=>r.category],['From',r=>r.first],['To',r=>r.last],['Total value 2010+ $bn',r=>fmt(r.total_value/1e9,2),'num']],
    DATA.tables.hsmap, {title:'HS 10-digit line â†’ valve category mapping'});
})();

function renderAll(){ plots.forEach(([id,f])=>draw(id,f)); }
document.addEventListener('DOMContentLoaded', renderAll);
document.getElementById('themebtn').onclick=()=>{ const r=document.documentElement; const cur=r.getAttribute('data-theme');
  const dark = cur ? cur==='dark' : matchMedia('(prefers-color-scheme: dark)').matches; r.setAttribute('data-theme', dark?'light':'dark'); renderAll();
  const ll=document.getElementById('llsel'); if(ll) ll.onchange(); };
"""

body = ['<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">',
        '<title>U.S. Valve Demand EDA</title>', f'<style>{css}</style>', f'<script>{plotly}</script></head><body>',
        '<header><button class="theme" id="themebtn">Light/dark</button><h1>U.S. valve demand by category: data, drivers and direction</h1>',
        '<div class="sub">Public data only: Census trade (HS 8481), Census AIES/ASM/Economic Census, BLS prices (via FRED), Federal Reserve, EIA (incl. LNG and pipeline project trackers), Census construction spending by plant type, CHIPS awards (GAO/CRS), EPA WIFIA, SEC XBRL, USAspending, Baker Hughes rigs, EIA-860M planned generators, County Business Patterns, SAM.gov notices, Federal Permitting Dashboard.</div></header>',
        '<nav>' + ''.join(f'<a href="#s_{k}">{html.escape(v)}</a>' for k, v in SECTIONS) + '</nav><main>']
for k, v in SECTIONS:
    intro = findings.get('intro', {}).get(k, '')
    body.append(f'<section id="s_{k}"><h2>{html.escape(v)}</h2>' + (f'<p>{intro}</p>' if intro else '') + '</section>')
body.append('</main><script>' + js.replace('__DATA__', json.dumps(data)).replace('__FINDINGS__', json.dumps(findings)) + '</script></body></html>')
out = f'{B}/valve_demand_eda.html'
open(out, 'w').write('\n'.join(body))
print(out, round(os.path.getsize(out) / 1e6, 2), 'MB')
```

## causal_build_html.py

```python
"""Builds causal_chapter.html from out/causal/causal_data.json (run causal_tests.py first)."""
import json
import os

import chapter_lib as cl
from chapter_lib import badge, esc, table

HERE = os.path.dirname(os.path.abspath(__file__))
D = json.load(open(os.path.join(HERE, 'out', 'causal', 'causal_data.json')))
GK = {'Design-based': 'ok', 'Robust lead': 'ok', 'Fragile lead': 'warn', 'Not supported': 'none', 'Not testable': 'none',
      'Confirmed': 'ok', 'Not confirmed': 'none', 'Partly confirmed': 'warn', 'Descriptive': 'fix'}


def g(x):
    return badge(GK.get(x, 'none'), x)


def f(v, nd=2):
    return 'â€“' if v is None else f'{v:.{nd}f}'


def ck(v):
    return '<span class="y">âœ“</span>' if v else '<span class="n">âœ—</span>'


lp = {r['id']: r for r in D['lp']}
m1, m2, its, p1, q1, q2, g1, f1, r3 = D['M1'], D['M2'], D['ITS'], D['P1'], D['Q1'], D['Q2'], D['G1'], D['F1'], D['R3']
q1a = [r for r in q1['rows'] if r['tech'] == 'All'][0]
q2a = [r for r in q2['rows'] if r['tg'] == 'All'][0]
p1r = {r['offset_m']: r for r in p1['rows']}

# ----------------------------------------------------------------------------- verdict table
V = []
for k in ('S1', 'S2', 'U1', 'U2', 'U3', 'R1', 'R2', 'W1', 'D1', 'D2'):
    r = lp[k]
    V.append((k, esc(r['link']), g(r['grade']), f"Î²={f(r['beta'])} at h={r['h']}{'m' if r['freq'] == 'M' else 'q'}, q={f(r['q'], 3)}"))
V.insert(2, ('S3', 'Section 232 derivatives tariff (Aug 2025) â†’ lower real valve imports', g(its['E3']['grade']),
             f"{its['E3']['effect_pct']:+.1f}% vs trend; {its['E3']['placebo_share_as_extreme'] * 100:.0f}% of placebo dates as extreme"))
V.insert(3, ('E2', 'IEEPA tariffs struck down (Feb 2026) â†’ higher real valve imports', g(its['E2']['grade']),
             f"{its['E2']['effect_pct']:+.1f}% vs trend over {its['E2']['post_months']} months; {its['E2']['placebo_share_as_extreme'] * 100:.0f}% of placebos as extreme"))
V += [
    ('R3', 'Interest rates confound housing â†’ plumbing (audit)', g('Confirmed' if r3['confirmed'] else 'Not confirmed'),
     f"Î² moves {-r3['shrink'] * 100:+.0f}% when rates are added (rule: falls â‰¥25%)"),
    ('M1', 'Peak-of-lag-scan overstates evidence (audit)', g('Partly confirmed'),
     f"false-positive rate {m1['naive_unadj'] * 100:.0f}% (naive) / {m1['pw_unadj'] * 100:.0f}% (prewhitened, unadjusted) / {m1['pw_bh'] * 100:.1f}% (prewhitened + BH)"),
    ('M2', 'Orders amplify shipments: bullwhip (audit)', g('Confirmed' if m2['confirmed'] else 'Not confirmed'),
     f"sd ratio {m2['orders_vs_shipments']['ratio']:.2f} (90% CI {m2['orders_vs_shipments']['lo']:.2f}â€“{m2['orders_vs_shipments']['hi']:.2f})"),
    ('P1', 'Pipeline valve demand follows construction year, not in-service year', g('Partly confirmed' if p1['confirmed'] else 'Not confirmed'),
     f"r = {p1r[0]['r']:+.2f} at in-service, {p1r[12]['r']:+.2f} at +12 m, {p1r[24]['r']:+.2f} at +24 m (none significant)"),
    ('Q1', 'Interconnection queues are inflated; signed IA is the commitment', g('Confirmed' if q1['confirmed'] else 'Not confirmed'),
     f"{q1a['completion_all'] * 100:.0f}% of resolved GW reached operation; {q1a['completion_ia'] * 100:.0f}% with a signed IA"),
    ('Q2', 'Planned dates slip across EIA-860M vintages', g('Confirmed' if q2['confirmed'] else 'Not confirmed'),
     f"{q2a['later'] * 100:.0f}% of units moved later, {q2a['earlier'] * 100:.0f}% earlier (Jan â†’ latest 2026 file)"),
    ('G1', 'PHMSA: replacement flow, not stock, tracks valve demand', g('Descriptive'),
     f"n={g1['n']}: flow Ï={g1['flow'][0]:+.2f} (p={g1['flow'][1]:.2f}); stock Ï={g1['stock'][0]:+.2f} (p={g1['stock'][1]:.2f})"),
    ('F1', 'SAM notices are survivor-biased', g('Confirmed' if f1['confirmed'] else 'Not confirmed'),
     f"notices Ã—{f1['sam_ratio_last_first']:.0f} from {f1['first']} to {f1['last']}; obligations Ã—{f1['obligations_ratio_last_first']:.1f}"),
]
s_verdict = '''<p>Each claim from the two external documents was given a test, a lag window and a pass rule <b>before</b> any estimate was run
(<code>CAUSAL_TEST_PLAN.md</code>). Grades: <b>Design-based</b> = a dated exogenous event beats placebo dates;
<b>Robust lead</b> = local-projection lead that survives controls, a reverse-direction test and a holdout. This is causal only under the stated
assumption. <b>Fragile lead</b> = the main test passes, but a robustness check fails. No claim reached Design-based.</p>''' + table(
    ['ID', 'Claim', 'Grade', 'Key number'], V)

# ----------------------------------------------------------------------------- LP section
rows = []
for k, r in lp.items():
    rows.append((k, esc(r['link']), f"{r['h']}{'m' if r['freq'] == 'M' else 'q'}", r['n'], f(r['beta'], 3), f(r['q'], 3),
                 f(r['beta_noctrl'], 3), f"{f(r['rev_t'], 1)} / {f(r['t'], 1)}", f"{f(r['early_beta'], 2)} / {f(r['late_beta'], 2)} <span class=n>({r['split']})</span>",
                 ''.join(ck(r[c]) for c in ('c1_sign_strength', 'c2_controls', 'c3_direction', 'c4_holdout')), g(r['grade'])))
s_lp = '''<p>Spec: y(t+h) âˆ’ y(tâˆ’1) on Î”x(t), plus 12 monthly (or 4 quarterly) lags of both changes, the per-arrow controls, and calendar dummies,
with Neweyâ€“West errors. Î² is the cumulative % response of y to a 1% move in x. Four checks, in order:
(1) sign, with BH q &lt; 0.05 across the 10 primary tests;
(2) Î² keeps at least half its size once the controls are in;
(3) the reverse direction is not stronger;
(4) the same sign in the early and the late sample.</p>''' + table(
    ['ID', 'Link', 'h', 'n', 'Î²', 'BH q', 'Î² no controls', 'reverse |t| / forward t', 'Î² early / late (split)', 'checks 1â€“4', 'Grade'], rows, 'grid') + '''
<div class="ctl"><label>Response path <select id="irfsel"></select></label></div><div id="irf" class="fig"></div>
<ul class="kf">
<li><b>Metal costs â†’ valve prices (S1, S2) are the only robust links.</b> Steel mill product prices lead the industrial valve PPI. At 6 months, about 0.15% of each 1% move has passed through. Copper/brass passes about 0.05% into plumbing-fixture prices. The reverse arrow (valve PPI â†’ metal) is not significant, which fits valves being a price-taker in metals. Pass-through is smaller after 2021 for steel (0.05) and larger for brass (0.12).</li>
<li><b>Oil â†’ rigs (U1) is robust at one quarter:</b> 0.54% more rigs within 3 months per 1% WTI move. It survives recession and industrial-production controls.</li>
<li><b>Rigs â†’ oilfield machinery orders (U2) fails.</b> Before 2020 the sign is right. After 2021 it is wrong, and machinery orders predict rigs better than rigs predict orders (reverse p = 0.001). The pipelines file treats this arrow as a validated stage, but the data do not support it.</li>
<li><b>Housing starts â†’ plumbing (R1, R2), WIFIA â†’ water construction (W1), hyperscaler capex â†’ construction (D1, D2): not supported.</b> The quarterly links have 30â€“60 observations, so these are low-power nulls, not evidence of no effect. In the capex links, Î² turns negative in the post-2021 half, which fits the audit's point that capex is an expectation signal, not a construction driver.</li>
<li><b>Dallas Fed capex (U3)</b> responds to oil within a quarter, but the survey only starts in 2016. The reverse direction is also significant, and the holdout cannot be estimated, so it stays Fragile.</li>
</ul>'''

# ----------------------------------------------------------------------------- method claims
s_m = f'''<h3>M1. Does "scan 0â€“24 lags and keep the peak" overstate evidence?</h3>
<p>For {m1['n_pairs']} real driverâ€“target pairs, each driver was replaced {m1['n_surrogates']} times by a phase-randomised surrogate. The surrogate keeps the driver's
autocorrelation but has no link to the target. Then the lag scan was rerun.</p>''' + table(
    ['Scan', 'Share of surrogates with a "significant" best lag (should be 5%)'],
    [('12-month changes, best of 25 lags, no adjustment (pipelines file, step 4)', f"<b>{m1['naive_unadj'] * 100:.0f}%</b>"),
     ('Prewhitened changes, best of 25 lags, no adjustment', f"{m1['pw_unadj'] * 100:.0f}%"),
     ('Prewhitened + BH across the 25 lags (the chapters\' method)', f"{m1['pw_bh'] * 100:.1f}%")]) + '''
<p class="note">The audit is right about the pipelines recipe: a peak picked from a scan of 12-month changes is "significant" almost every time, even when no link exists.
The prewhitening + BH used in the O&amp;G and PG chapters brings this down to about 8%. That is close to, but above, the pre-set 7% bar, so the chapters' lag tables
are slightly optimistic. Pre-set horizons (as in the LP section) remove the problem.</p>
<h3>M2. Bullwhip: are orders more volatile than shipments?</h3>''' + table(
    ['Pair (sd of 12-month log change)', 'Ratio', '90% block-bootstrap CI', 'n months'],
    [('Mining/oilfield machinery new orders Ã· shipments (A33DNO / A33DVS)', f"{m2['orders_vs_shipments']['ratio']:.2f}",
      f"{m2['orders_vs_shipments']['lo']:.2f}â€“{m2['orders_vs_shipments']['hi']:.2f}", m2['orders_vs_shipments']['n']),
     ('Real valve imports Ã· domestic valve output (IPG3329S)', f"{m2['imports_vs_domestic_output']['ratio']:.2f}",
      f"{m2['imports_vs_domestic_output']['lo']:.2f}â€“{m2['imports_vs_domestic_output']['hi']:.2f}", m2['imports_vs_domestic_output']['n'])]) + '''
<p class="note">Confirmed. Orders swing about 1.6Ã— as much as shipments, and imports about 2.3Ã— as much as domestic output. Order-stage and import series overstate
end-demand volatility, so a 10% move in them is not a 10% move in installed valves.</p>'''

# ----------------------------------------------------------------------------- tariff events
s_its = f'''<p>The audit asks for a difference-in-differences against an exempt origin. The trade download has no country split, so this is an
interrupted time series instead. A trend plus month effects is fitted to log real valve imports over the 36 months before each date, and the 12 months after
are compared with the projection. The same is done at {its['E3']['n_placebo']} placebo dates (2016-08 to 2024-01), which shows how large a "gap" pure noise produces.</p>''' + table(
    ['Event', 'Predicted', 'Gap vs trend', 'Months after', 'Placebos at least as extreme', 'Grade'],
    [(f"{k} ({v['date'][:7]})", 'âˆ’' if v['sign'] < 0 else '+', f"{v['effect_pct']:+.1f}%", v['post_months'],
      f"{v['placebo_share_as_extreme'] * 100:.0f}%", g(v['grade'])) for k, v in its.items()]) + '''
<div id="plac" class="fig"></div>
<p class="note">Neither event shows an effect. In the middle 90% of placebo dates the 12-month gap runs from about âˆ’27 to +25 log points, so this design cannot
detect a tariff effect smaller than roughly 25%. The E3 pre-window also contains the 2025 tariff front-running, and E2 coincides with the Hormuz shock (E1).
What this needs: imports by country of origin (Census API, the <code>CTY_CODE</code> dimension) to run the exempt-origin DiD.</p>'''

# ----------------------------------------------------------------------------- commitments & timing
s_c = '''<h3>P1. Construction year vs in-service year (pipelines)</h3>''' + table(
    ['Driver timing (gas pipeline miles entering serviceâ€¦)', 'HAC r with 12-m change in real ball+gate+check imports', 'p', 'n'],
    [(f"{'in the next 12 m (in-service year)' if k == 0 else f'{k}â€“{k + 12} m ahead (construction year)'}", f"{r['r']:+.2f}", f"{r['p']:.2f}", r['n'])
     for k, r in p1r.items()]) + '''
<p class="note">The sign moves the way the construction-year hypothesis predicts: negative at in-service, positive two years ahead. None of the three is
significant, so the rule passes only formally. Grade: partly confirmed. Sum project demand by expected construction year, but do not lean on the timing.</p>
<h3>Q1. Interconnection queue: how much becomes real?</h3>''' + table(
    ['Technology', 'Resolved GW', 'Share of GW that became operational', 'â€¦of those with a signed IA', 'Requests', 'With IA'],
    [(r['tech'], f"{r['gw_resolved']:,.0f}", f"{r['completion_all'] * 100:.0f}%", f"{r['completion_ia'] * 100:.0f}%", f"{r['n']:,}", f"{r['n_ia']:,}")
     for r in q1['rows']]) + '''
<p class="note">Confirmed. Only about 11% of resolved queue capacity was ever built, against about half for requests with a signed interconnection agreement.
Gas is 19% vs 58%. Use IA-stage GW, not queue entries, as the power commitment signal. (Resolved = operational or withdrawn; active requests are left out.)</p>
<h3>Q2. Slippage across EIA-860M vintages</h3>''' + table(
    ['Technology', 'Moved later', 'Unchanged', 'Moved earlier', 'Units in both files', 'Mean slip if later (months)'],
    [(r['tg'], f"{r['later'] * 100:.0f}%", f"{r['same'] * 100:.0f}%", f"{r['earlier'] * 100:.0f}%", int(r['n']),
      f(r['mean_slip_months_if_later'], 1)) for r in q2['rows']]) + f'''
<p class="note">Confirmed between {esc(q2['first'])} and {esc(q2['last'])}. Gas units slip least (21% later), but when they slip it is by about a year.
Planned dates in any one vintage are optimistic.</p>'''

s_o = f'''<h3>G1. PHMSA gas distribution: at-risk main stock vs replacement flow</h3>
<p>At-risk main = cast/wrought iron (including reconditioned) plus bare steel miles, summed over all operators, {g1['years']}.
The flow is the year-on-year decline. It is compared with annual real plug + ball valve imports.</p>''' + table(
    ['Year', 'At-risk miles', 'Decline (flow)', 'Total main miles', 'Real plug+ball imports ($m, 2017)'],
    [(r['year'], f"{r['at_risk_miles']:,.0f}", f(r['flow_decline'], 0), f"{r['total_miles']:,.0f}",
      'â€“' if r['plug_ball_real_imports'] is None else f"{r['plug_ball_real_imports'] / 1e6:,.0f}") for r in g1['table']]) + f'''
<p class="note">With n = {g1['n']}, neither series is evidence of anything. The flow correlation is Ï = {g1['flow'][0]:+.2f} (p = {g1['flow'][1]:.2f}).
The stock correlation is Ï = {g1['stock'][0]:+.2f} (p = {g1['stock'][1]:.2f}), but that is two trends moving in opposite directions, the very trap the
audit warns about. Keep the flow as the activity measure; a test needs utility-level or state-level panels.</p>
<h3>F1. SAM notices vs USAspending obligations</h3>''' + table(
    ['Year', 'SAM valve notices in the extract', 'Federal valve obligations ($m)'],
    [(r['year'], 'â€“' if r['sam_notices'] is None else int(r['sam_notices']), f(r['obligations_m'], 0)) for r in f1['rows']]) + '''
<p class="note">Confirmed. The SAM extract holds 775 valve notices posted in 2026 and only 1â€“3 a year for 2021â€“23, while obligations stay steady. Notices are a
current-pipeline snapshot, not a time series. Obligations remain the federal activity series. (2026 obligations cover a part year.)</p>'''

s_nt = '''<ul>
<li><b>Refinery deferred-utilization / turnaround non-linearity:</b> there is no maintenance-valve outcome and no turnaround calendar.</li>
<li><b>Imports â†” domestic output as an equilibrium (IV):</b> apparent consumption is annual to 2024 (n â‰ˆ 17).</li>
<li><b>CHIPS award â†’ construction window:</b> one cross-section of about 30 sites, with no site-level construction data.</li>
<li><b>GEV GW turbine backlog:</b> not tagged in XBRL.</li>
<li><b>Tariff DiD with an exempt origin:</b> needs country-level HS10 imports (not downloaded; Census API can supply it).</li>
<li><b>Inventory collider:</b> a design rule, not a data test. No regression here conditions on inventories.</li>
</ul>
<h3>Deviations from the plan</h3><p class="note">These are listed in <code>CAUSAL_TEST_PLAN.md</code>:
(D1) quarterly holdouts could not be estimated and count as failed;
(D2) the last placebo date is 2024-01;
(D3) M1 uses 35 named pairs;
(D4) the tariff outcome is all 14 real-import categories.</p>'''

s_ref = '''<p>What the tests imply for the EDA and the pipeline map. Each point is tied to a result above.</p>
<ol>
<li><b>Retire "validated = leads + survives macro control".</b> M1 shows that a lag-scan peak is "significant" about 95% of the time under no link. Use pre-set horizons with local projections, as here, and keep the chapter lag tables as screening only.</li>
<li><b>Keep the cost spine as one-way:</b> steel â†’ industrial valve PPI and brass â†’ plumbing PPI (S1, S2), at a 6-month horizon. These are the only robust links.</li>
<li><b>Upstream: stop at rigs.</b> Oil â†’ rigs is robust (U1). Rigs â†’ machinery orders is not (U2), and its direction flipped after 2021. Do not chain rigs â†’ A33DNO â†’ valves.</li>
<li><b>Read order and import series as amplified signals</b> (M2: 1.6Ã— and 2.3Ã—). Compare them in volatility-scaled units, not raw percent.</li>
<li><b>Power:</b> use signed-IA GW (Q1), and age planned dates by observed slippage (Q2), not raw queue or 860M planned months.</li>
<li><b>Data centers:</b> drop hyperscaler capex as a construction driver (D1, D2 fail and flip sign). Treat it as context.</li>
<li><b>Tariffs:</b> no detectable effect with this design (S3, E2). The next step is country-of-origin imports for a real exempt-origin DiD.</li>
<li><b>Defense:</b> obligations, not SAM notices (F1).</li>
<li><b>Most quarterly links are underpowered</b> (30â€“60 quarters). A null there means "not tested well", not "no effect".</li>
</ol>'''

DR = json.load(open(os.path.join(HERE, 'out', 'drivers', 'drivers_data.json')))
_dr = [r for r in DR['rows'] if r['grade'] != 'Not established']
s_dr = '''<p>Pre-registered (plan Part 2): 18 drivers Ã— 15 demand series. Local projection at 6 months, window 2021-07 to latest, BH across all tests.
Established = significant now, same sign in 2013â€“19, and the reverse direction is not stronger. Full write-up: <code>DRIVERS_REPORT.md</code>.</p>''' + table(
    ['Demand series', 'Driver', 'Grade', 'Î² (6 m)', 'BH q', '2013â€“19 Î²', 'Î² on rises / falls', 'Push now'],
    [(esc(r['target']), esc(r['driver']), g('Robust lead' if r['grade'] == 'Established' else 'Fragile lead').replace('Robust lead', 'Established').replace('Fragile lead', 'Recent only'),
      f(r['beta']), f(r['q'], 3), f(r['beta_2013_19']), f"{f(r['beta_up'])} / {f(r['beta_down'])}", 'up' if r['push_6m_pct'] > 0 else 'down') for r in _dr]) + \
    f"<p class='note'>{DR['n_est']} established and {DR['n_recent'] - DR['n_est']} recent-only out of {DR['n_tests']} tests. The oil price is the one driver that survives every check (ball, check, globe, NESOI). Lower chemical utilization predicts more gate/check imports, which reads as turnaround timing.</p>"

SECTIONS = [('verdict', '1. Verdicts', s_verdict), ('refine', '2. What changes in the EDA', s_ref), ('drivers', '2b. Demand drivers by category, 2021â€“26', s_dr), ('lp', '3. Lead tests (local projections)', s_lp),
            ('method', '4. Method claims', s_m), ('tariff', '5. Tariff events', s_its), ('commit', '6. Commitment and timing', s_c),
            ('other', '7. PHMSA and SAM', s_o), ('nt', '8. Not testable and deviations', s_nt)]
data = dict(irf={k: dict(v, label=lp[k]['link'], freq=lp[k]['freq']) for k, v in D['irf'].items()}, plac=D['ITS_placebo'],
            its={k: dict(eff=v['effect_logpts'], date=v['date']) for k, v in its.items()})
JS = r'''
const sel=document.getElementById('irfsel');
for(const k in DATA.irf){const o=document.createElement('option');o.value=k;o.textContent=k+' Â· '+DATA.irf[k].label;sel.appendChild(o);}
function irf(){const d=DATA.irf[sel.value];const up=d.b.map((b,i)=>b==null?null:b+1.645*d.se[i]),lo=d.b.map((b,i)=>b==null?null:b-1.645*d.se[i]);
 draw('irf',[{x:d.h,y:up,line:{width:0},showlegend:false,hoverinfo:'skip'},{x:d.h,y:lo,fill:'tonexty',fillcolor:'rgba(42,120,214,.15)',line:{width:0},name:'90% band'},
  {x:d.h,y:d.b,mode:'lines+markers',line:{color:css('--s1'),width:2},name:'Î²(h)'}],
  {title:{text:'Cumulative response of y (%) to a 1% move in x',font:{size:13}},xaxis:{title:'horizon ('+(d.freq=='M'?'months':'quarters')+')'},hovermode:'closest'});}
sel.onchange=irf;irf();
draw('plac',[{x:DATA.plac.y,type:'histogram',nbinsx:30,marker:{color:css('--line')},name:'placebo dates'}],
 {title:{text:'12-month gap vs trend at placebo dates (log points), with E3 and E2',font:{size:13}},hovermode:'closest',showlegend:false,
  shapes:Object.entries(DATA.its).map(([k,v],i)=>({type:'line',x0:v.eff,x1:v.eff,yref:'paper',y0:0,y1:1,line:{color:i?css('--s2'):css('--s1'),width:2}})),
  annotations:Object.entries(DATA.its).map(([k,v],i)=>({x:v.eff,yref:'paper',y:1-0.08*i,text:k,showarrow:false,xanchor:'left'}))});
'''
n = cl.page('Valve causal tests', 'U.S. valve demand Â· causal audit', 'Which causal links survive pre-registered tests?',
            'Tests of the claims in US_Valve_Causal_Pipelines.md and the external causal audit (docx), run on the downloaded public data. '
            'Rules fixed in CAUSAL_TEST_PLAN.md before estimation.', SECTIONS, data, JS, os.path.join(HERE, 'causal_chapter.html'))
print('causal_chapter.html', n, 'bytes')
```

## causal_tests.py

```python
"""Pre-registered causal tests of the two external frameworks (see CAUSAL_TEST_PLAN.md; rules are fixed there).

Writes out/causal/*.csv and out/causal/causal_data.json. Page: causal_build_html.py -> causal_chapter.html.
Run: .venv/bin/python valve_eda/causal_tests.py   (about 1-2 minutes; PHMSA and EIA-860M workbooks dominate)
"""
import glob
import json
import os
import zipfile

import numpy as np
import pandas as pd
import statsmodels.api as sm
from statsmodels.stats.multitest import multipletests

import chapter_lib as cl
import eda
import prep

OUT = prep.O + 'causal/'
os.makedirs(OUT, exist_ok=True)
RNG = np.random.default_rng(20261118)
R = {}

F = prep.load_fred()
EIA = prep.load_eia()


def monthly(s):
    return s.resample('MS').mean()


def lg(s):
    return np.log(s.where(s > 0)) * 100


# ----------------------------------------------------------------------------- series
cat = pd.read_csv(prep.O + 'category_monthly.csv', header=[0, 1], index_col=0, skiprows=[2])
cat.index = pd.to_datetime(cat.index)
real = cat['imports_real2017']
real_total = real.sum(axis=1, min_count=1)
wti_m = monthly(F['DCOILWTICO'])
rigs, _ = prep.rigs_spliced(EIA['Rotary rigs, oil+gas (count)'], prep.load_baker_weekly())
dgs10_m = monthly(F['DGS10'])
indpro = F['INDPRO']
usrec = F['USREC']


def qmean(s):
    return s.resample('QS').mean()


def per_to_ts(s):
    s = s.copy()
    s.index = s.index.to_timestamp()
    return s


hyper = pd.read_csv(prep.O + 'pg/hyperscaler_capex_quarterly.csv', index_col=0)
hyper.index = pd.PeriodIndex(hyper.index, freq='Q').to_timestamp()
capex4 = hyper.sum(axis=1, min_count=4) / 1e9
wts = per_to_ts(cl.sec_revenue('WTS'))
wts_real = wts / qmean(F['PCU332913332913']).reindex(wts.index) * 100
wif = prep.load_wifia_closed().dropna(subset=['close', 'loan_m'])
wifia_q = wif.groupby(wif.close.dt.to_period('Q')).loan_m.sum() / 1000
wifia_q = per_to_ts(wifia_q).reindex(pd.date_range('2017-01-01', qmean(F['PBWSCONS']).index.max(), freq='QS'), fill_value=0.0)


def controls_m(names):
    c = {}
    if 'indpro' in names:
        d = lg(indpro).diff()
        for j in range(4):
            c[f'dIP_l{j}'] = d.shift(j)
    if 'usrec' in names:
        c['USREC'] = usrec
    if 'rates' in names:
        c['dDGS10'] = dgs10_m.diff()
        c['dDGS10_l1'] = dgs10_m.diff().shift(1)
    return pd.DataFrame(c)


def controls_q(names):
    c = {}
    if 'usrec' in names:
        c['USREC'] = qmean(usrec)
    if 'rates' in names:
        r = qmean(dgs10_m).diff()
        c['dDGS10'], c['dDGS10_l1'] = r, r.shift(1)
    if 'indpro' in names:
        d = lg(qmean(indpro)).diff()
        for j in range(2):
            c[f'dIP_l{j}'] = d.shift(j)
    return pd.DataFrame(c)


# ----------------------------------------------------------------------------- local projection
def lp(y, x, h, p, ctrl=None, freq='M', shock='diff', ylog=True, xlog=True, span=None, start=None):
    """y(t+h)-y(t-1) on shock(t) + p lags of dy, dx + controls + calendar dummies; HAC(h+1). Returns beta, se, p, n."""
    yy = lg(y) if ylog else y
    xx = lg(x) if xlog else x
    Y = yy.shift(-h) - yy.shift(1)
    dy, dx = yy.diff(), xx.diff()
    cols = {'shock': dx if shock == 'diff' else xx}
    for j in range(1, p + 1):
        cols[f'dy{j}'] = dy.shift(j)
        cols[f'dx{j}'] = dx.shift(j)
    X = pd.DataFrame(cols)
    if ctrl is not None and len(ctrl.columns):
        X = X.join(ctrl, how='left')
    key = X.index.month if freq == 'M' else X.index.quarter
    X = X.join(pd.get_dummies(key, prefix='c', drop_first=True, dtype=float).set_index(X.index))
    d = pd.concat([Y.rename('Y'), X], axis=1).dropna()
    if start:
        d = d[d.index >= start]
    if span:
        d = d[(d.index >= span[0]) & (d.index <= span[1])]
    if len(d) < 12 + 2 * p:
        return dict(beta=np.nan, se=np.nan, p=np.nan, n=len(d))
    d = d.loc[:, d.std() > 0].assign(const=1.0) if True else d
    m = sm.OLS(d.Y, d.drop(columns='Y')).fit(cov_type='HAC', cov_kwds={'maxlags': h + 1})
    return dict(beta=float(m.params['shock']), se=float(m.bse['shock']), p=float(m.pvalues['shock']), n=int(len(d)))


EARLY, LATE = ('1900-01-01', '2019-12-31'), ('2021-01-01', '2100-01-01')

LINKS = [  # id, label, x, y, freq, primary h, max h, ctrl names, sign, kwargs
    ('S1', 'Steel mill products PPI â†’ industrial valve PPI', F['WPU1017'], F['PCU332911332911'], 'M', 6, 12, ['indpro', 'usrec'], 1, {}),
    ('S2', 'Copper/brass mill shapes PPI â†’ plumbing fixture fittings PPI', F['WPU102502'], F['PCU332913332913'], 'M', 6, 12, ['indpro', 'usrec'], 1, {}),
    ('U1', 'WTI oil price â†’ U.S. rig count', wti_m, rigs, 'M', 3, 12, ['usrec', 'indpro'], 1, {}),
    ('U2', 'Rig count â†’ mining/oil & gas machinery new orders (A33DNO)', rigs, F['A33DNO'], 'M', 3, 12, ['indpro', 'usrec'], 1, {}),
    ('U3', 'WTI (quarterly) â†’ Dallas Fed energy capex index', qmean(wti_m), F['DALENGINDEXQQ01'], 'Q', 1, 4, ['usrec'], 1, dict(ylog=False)),
    ('R1', 'Housing starts â†’ real plumbing tap/faucet imports', F['HOUST'], real['Plumbing taps/faucets/trim'], 'M', 6, 12, ['rates', 'usrec'], 1, {}),
    ('R2', 'Housing starts â†’ Watts Water real revenue', qmean(F['HOUST']), wts_real, 'Q', 3, 6, ['rates', 'usrec'], 1, {}),
    ('W1', 'WIFIA loans closed ($bn/qtr) â†’ public water & sewer construction', wifia_q, qmean(F['PBWSCONS']), 'Q', 4, 6, ['usrec'], 1,
     dict(shock='level', xlog=False)),
    ('D1', 'Hyperscaler capex (4 firms) â†’ office construction incl. data centers', capex4, qmean(F['TLOFCONS']), 'Q', 2, 6, ['rates', 'usrec'], 1, {}),
    ('D2', 'Hyperscaler capex (4 firms) â†’ power construction', capex4, qmean(F['PBPWRCONS']), 'Q', 2, 6, ['rates', 'usrec'], 1, {}),
]

rows, irf = [], {}
for lid, lab, x, y, fq, h0, hmax, cn, sign, kw in LINKS:
    p = 12 if fq == 'M' else 4
    ctrl = controls_m(cn) if fq == 'M' else controls_q(cn)
    st = '1990-01-01' if fq == 'M' else None
    main = lp(y, x, h0, p, ctrl, fq, start=st, **kw)
    noc = lp(y, x, h0, p, None, fq, start=st, **kw)
    kw_rev = dict(kw)
    kw_rev['ylog'], kw_rev['xlog'] = kw.get('xlog', True), kw.get('ylog', True)
    if kw.get('shock') == 'level':
        kw_rev.pop('shock')
    rev = lp(x, y, h0, p, ctrl, fq, start=st, **kw_rev)
    sp_e, sp_l = EARLY, LATE
    if main['n'] and (lp(y, x, h0, p, ctrl, fq, span=EARLY, start=st, **kw)['n'] < 12 + 2 * p):
        # deviation D1 (plan): series starting after ~2010 have no usable pre-2020 span -> split the sample at its median date
        dates = (lg(y).shift(-h0) - lg(y).shift(1)).dropna().index if kw.get('ylog', True) else y.dropna().index
        dates = dates[(dates.year != 2020) & dates.isin(x.dropna().index)]
        mid = dates[len(dates) // 2]
        sp_e, sp_l = ('1900-01-01', str(mid.date())), (str((mid + pd.DateOffset(days=1)).date()), '2100-01-01')
    early = lp(y, x, h0, p, ctrl, fq, span=sp_e, start=st, **kw)
    late = lp(y, x, h0, p, ctrl, fq, span=sp_l, start=st, **kw)
    path = [lp(y, x, h, p, ctrl, fq, start=st, **kw) for h in range(hmax + 1)]
    irf[lid] = dict(h=list(range(hmax + 1)), b=[r['beta'] for r in path], se=[r['se'] for r in path])
    rows.append(dict(id=lid, link=lab, freq=fq, h=h0, sign=sign, beta=main['beta'], se=main['se'], p=main['p'], n=main['n'],
                     beta_noctrl=noc['beta'], p_noctrl=noc['p'], rev_beta=rev['beta'], rev_t=rev['beta'] / rev['se'] if rev['se'] else np.nan,
                     rev_p=rev['p'], early_beta=early['beta'], early_n=early['n'], split=sp_e[1][:7], late_beta=late['beta'], late_n=late['n'], controls='+'.join(cn)))
L = pd.DataFrame(rows)
L['q'] = multipletests(L.p, method='fdr_bh')[1]
L['t'] = L.beta / L.se
L['c1_sign_strength'] = (np.sign(L.beta) == L.sign) & (L.q < 0.05)
L['c2_controls'] = (np.sign(L.beta) == np.sign(L.beta_noctrl)) & (L.beta.abs() >= 0.5 * L.beta_noctrl.abs())
L['c3_direction'] = (L.rev_t.abs() < L.t.abs()) | (L.rev_p >= 0.05)
L['c4_holdout'] = (np.sign(L.early_beta) == L.sign) & (np.sign(L.late_beta) == L.sign)


def grade(r):
    if not r.c1_sign_strength:
        return 'Not supported'
    return 'Robust lead' if (r.c2_controls and r.c3_direction and r.c4_holdout) else 'Fragile lead'


L['grade'] = L.apply(grade, axis=1)
# S1/S2 falsification: reverse arrow (valve PPI -> metal PPI) must fail check 1
for lid in ('S1', 'S2'):
    r = L[L.id == lid].iloc[0]
    L.loc[L.id == lid, 'falsification_reverse_passes_c1'] = bool((np.sign(r.rev_beta) == 1) and r.rev_p < 0.05)
    if (np.sign(r.rev_beta) == 1) and r.rev_p < 0.05 and r.grade == 'Robust lead':
        L.loc[L.id == lid, 'grade'] = 'Fragile lead'
L.to_csv(OUT + 'lp_links.csv', index=False)
R['lp'] = json.loads(L.to_json(orient='records'))
R['irf'] = irf

# R3: rates confound R1?
r1 = L[L.id == 'R1'].iloc[0]
r1_norates = lp(real['Plumbing taps/faucets/trim'], F['HOUST'], 6, 12, controls_m(['usrec']), 'M', start='1990-01-01')
R['R3'] = dict(beta_with_rates=r1.beta, beta_without_rates=r1_norates['beta'],
               shrink=1 - r1.beta / r1_norates['beta'] if r1_norates['beta'] else np.nan)
R['R3']['confirmed'] = bool(R['R3']['shrink'] >= 0.25)
print(L[['id', 'beta', 'q', 'beta_noctrl', 'rev_p', 'early_beta', 'late_beta', 'grade']].round(3).to_string())

# ----------------------------------------------------------------------------- M1 lag mining
print('M1 surrogates ...')


def seas_dlog(s):
    d = np.log(s.where(s > 0)).diff()
    return d - d.groupby(d.index.month).transform('mean')


def phase_surrogate(v):
    f = np.fft.rfft(v)
    ph = RNG.uniform(0, 2 * np.pi, len(f))
    ph[0] = 0
    if len(v) % 2 == 0:
        ph[-1] = 0
    return np.fft.irfft(np.abs(f) * np.exp(1j * ph), n=len(v))


def lag_pvals(y, x, lags=range(25)):
    out = []
    n0 = len(y)
    for k in lags:
        a, b = y[k:], x[:n0 - k]
        ok = ~(np.isnan(a) | np.isnan(b))
        a, b = a[ok], b[ok]
        r = np.corrcoef(a, b)[0, 1]
        out.append(2 * (1 - __import__('scipy').stats.norm.cdf(abs(r) * np.sqrt(len(a)))))
    return np.array(out)


M1_DRIVERS = {'WTI': wti_m, 'Housing starts': F['HOUST'], 'Office construction': F['TLOFCONS'], 'Machinery orders A33DNO': F['A33DNO'],
              'Power construction': F['PBPWRCONS'], 'Henry Hub': F['MHHNGSP'], 'Rigs': rigs}
M1_TARGETS = ['Ball', 'Gate', 'Plumbing taps/faucets/trim', 'Butterfly', 'Control & regulating']
NSUR = 200
fp = dict(naive_unadj=0, pw_unadj=0, pw_bh=0)
tot = 0
for dn, ds in M1_DRIVERS.items():
    for tn in M1_TARGETS:
        z = pd.concat([monthly(ds) if dn == 'WTI' else ds.asfreq('MS'), real[tn]], axis=1, keys=['x', 'y'])['2013-01-01':].dropna()
        dx, dy = seas_dlog(z.x).dropna(), seas_dlog(z.y).dropna()
        idx = dx.index.intersection(dy.index)
        dx, dy = dx[idx].values, dy[idx].values
        p, phi = cl.ar_filter(pd.Series(dx), 12)
        ey = cl.apply_filter(pd.Series(dy), phi).values
        y12 = pd.Series(np.cumsum(dy)).diff(12).values
        for _ in range(NSUR):
            sx = phase_surrogate(dx - dx.mean())
            ex = cl.apply_filter(pd.Series(sx), phi).values
            pw = lag_pvals(ey, ex)
            pv_naive = lag_pvals(y12, pd.Series(np.cumsum(sx)).diff(12).values)
            fp['naive_unadj'] += pv_naive.min() < 0.05
            fp['pw_unadj'] += pw.min() < 0.05
            fp['pw_bh'] += multipletests(pw, method='fdr_bh')[0].any()
            tot += 1
M1 = {k: v / tot for k, v in fp.items()}
M1.update(n_pairs=len(M1_DRIVERS) * len(M1_TARGETS), n_surrogates=NSUR,
          confirmed=bool(M1['pw_unadj'] > 0.10 and M1['pw_bh'] <= 0.07))
R['M1'] = M1
print('M1', M1)

# ----------------------------------------------------------------------------- M2 bullwhip


def sd_ratio_boot(a, b, block=12, B=2000):
    z = pd.concat([a, b], axis=1).dropna().values
    n = len(z)
    est = z[:, 0].std() / z[:, 1].std()
    nb = int(np.ceil(n / block))
    bs = []
    for _ in range(B):
        st = RNG.integers(0, n - block, nb)
        s = np.concatenate([z[i:i + block] for i in st])[:n]
        bs.append(s[:, 0].std() / s[:, 1].std())
    return dict(ratio=float(est), lo=float(np.percentile(bs, 5)), hi=float(np.percentile(bs, 95)), n=int(n))


y12 = lambda s: lg(s.asfreq('MS')).diff(12)
M2 = dict(orders_vs_shipments=sd_ratio_boot(y12(F['A33DNO']), y12(F['A33DVS'])),
          imports_vs_domestic_output=sd_ratio_boot(y12(real_total)['2014-01-01':], y12(F['IPG3329S'])['2014-01-01':]))
M2['confirmed'] = bool(M2['orders_vs_shipments']['lo'] > 1)
R['M2'] = M2
print('M2', M2)

# ----------------------------------------------------------------------------- S3 / E2 interrupted time series with placebo dates
ly = lg(real_total).dropna()


def its(event, pre=36, post=12):
    ev = pd.Timestamp(event)
    pre_d = ly[(ly.index >= ev - pd.DateOffset(months=pre)) & (ly.index < ev)]
    post_d = ly[(ly.index > ev) & (ly.index <= ev + pd.DateOffset(months=post))]
    if len(pre_d) < pre - 2 or len(post_d) == 0:
        return np.nan, 0, None

    def X(ix):
        t = (ix.year - ev.year) * 12 + (ix.month - ev.month)
        m = pd.get_dummies(pd.Categorical(ix.month, categories=range(1, 13)), prefix='m', drop_first=True, dtype=float)
        m.index = ix
        return m.assign(t=t.values, const=1.0)
    fit = sm.OLS(pre_d, X(pre_d.index)).fit()
    proj = fit.predict(X(post_d.index))
    gap = post_d - proj
    return float(gap.mean()), int(len(post_d)), gap


placebo_dates = pd.date_range('2016-08-01', '2024-01-01', freq='MS')  # 12-month post window ends by 2025-01
plac = pd.Series({d: its(d)[0] for d in placebo_dates}).dropna()
ITS = {}
for eid, date, sign in (('E3', '2025-08-01', -1), ('E2', '2026-02-01', 1)):
    eff, n, gap = its(date)
    pct_more_extreme = float((plac * sign >= eff * sign).mean())  # share of placebos at least as extreme in the predicted direction
    ITS[eid] = dict(date=date, effect_logpts=eff, effect_pct=float((np.exp(eff / 100) - 1) * 100), post_months=n, sign=sign,
                    placebo_share_as_extreme=pct_more_extreme, n_placebo=int(len(plac)),
                    gap=cl.ser(gap, 2) if gap is not None else None)
    ok = (np.sign(eff) == sign) and pct_more_extreme <= 0.05
    ITS[eid]['grade'] = ('Design-based' if ok and eid == 'E3' else 'Fragile lead' if ok else 'Not supported')
R['ITS'] = ITS
R['ITS_placebo'] = dict(x=[d.strftime('%Y-%m') for d in plac.index], y=[round(float(v), 2) for v in plac.values])
pd.Series(plac).to_csv(OUT + 'its_placebo_effects.csv')
print('placebo quantiles', plac.quantile([.05, .25, .5, .75, .95]).round(1).to_dict())
print('ITS', {k: {kk: v[kk] for kk in ('effect_pct', 'post_months', 'placebo_share_as_extreme', 'grade')} for k, v in ITS.items()})

# ----------------------------------------------------------------------------- P1 construction-year timing
pdv = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True)
miles = pdv['Gas pipeline miles entering service next 12m']
og_real = real[['Ball', 'Gate', 'Check']].sum(axis=1, min_count=3)
yv = lg(og_real).diff(12)
xv = (np.log1p(miles) * 100).diff(12)
P1 = []
for k in (0, 12, 24):
    r, pv, n = eda.hac_corr(yv, xv.shift(-k))
    P1.append(dict(offset_m=k, r=r, p=pv, n=n))
P1 = pd.DataFrame(P1)
P1.to_csv(OUT + 'p1_pipeline_timing.csv', index=False)
r0 = P1.r[P1.offset_m == 0].iloc[0]
best = P1[P1.offset_m > 0].r.max()
R['P1'] = dict(rows=json.loads(P1.to_json(orient='records')), confirmed=bool(best > 0 and best > r0))
print(P1)

# ----------------------------------------------------------------------------- Q1 queue attrition
q = pd.read_excel(prep.D + 'interconnection/LBNL_Ix_Queue_Data_File_thru2025.xlsx', '03. Complete Queue Data', header=1)
q['mw'] = pd.to_numeric(q.mw_1, errors='coerce')
q['ia'] = pd.to_datetime(q.ia_date, errors='coerce').notna()
q['tg'] = q.type_clean.astype(str).map(lambda t: 'Gas' if t.startswith('Gas') else 'Solar' if t.startswith('Solar') else
                                       'Wind' if 'Wind' in t else 'Battery' if t == 'Battery' else 'Nuclear' if t == 'Nuclear' else 'Other')
res = q[q.q_status.isin(['operational', 'withdrawn'])]
Q1 = []
for tg, g in list(res.groupby('tg')) + [('All', res)]:
    op = lambda d: float(d[d.q_status == 'operational'].mw.sum() / d.mw.sum()) if d.mw.sum() else np.nan
    Q1.append(dict(tech=tg, gw_resolved=float(g.mw.sum() / 1000), completion_all=op(g), completion_ia=op(g[g.ia]),
                   n=int(len(g)), n_ia=int(g.ia.sum())))
Q1 = pd.DataFrame(Q1)
Q1.to_csv(OUT + 'q1_queue_completion.csv', index=False)
a = Q1[Q1.tech == 'All'].iloc[0]
R['Q1'] = dict(rows=json.loads(Q1.to_json(orient='records')), confirmed=bool(a.completion_all < 0.30 and a.completion_ia >= 2 * a.completion_all))
print(Q1.round(3))

# ----------------------------------------------------------------------------- Q2 860M slippage
print('860M ...')
mon = ['january', 'february', 'march', 'april', 'may', 'june', 'july', 'august', 'september', 'october', 'november', 'december']
files = sorted(glob.glob(prep.D + 'eia/eia860m_files/*_generator2026.xlsx'), key=lambda f: mon.index(os.path.basename(f).split('_')[0]))


def planned(f):
    x = pd.read_excel(f, 'Planned', header=2)
    x = x[x['Plant ID'].notna() & x['Generator ID'].notna()]
    x['key'] = x['Plant ID'].astype(str).str.replace(r'\.0$', '', regex=True) + '|' + x['Generator ID'].astype(str)
    x['pm'] = pd.to_numeric(x['Planned Operation Year'], errors='coerce') * 12 + pd.to_numeric(x['Planned Operation Month'], errors='coerce')
    return x.set_index('key')[['pm', 'Technology', 'Nameplate Capacity (MW)']]


a0, a1 = planned(files[0]), planned(files[-1])
j = a0.join(a1[['pm']], rsuffix='_last', how='inner').dropna(subset=['pm', 'pm_last'])
j['tg'] = j.Technology.astype(str).map(lambda t: 'Gas' if t.startswith('Natural Gas') else 'Solar' if 'Solar' in t else 'Wind' if 'Wind' in t
                                       else 'Battery' if 'Batter' in t else 'Nuclear' if 'Nuclear' in t else 'Other')
j['move'] = np.sign(j.pm_last - j.pm)
Q2 = j.groupby('tg').move.value_counts(normalize=True).unstack(fill_value=0).rename(columns={-1: 'earlier', 0: 'same', 1: 'later'})
Q2['n'] = j.groupby('tg').size()
allr = j.move.value_counts(normalize=True)
Q2.loc['All'] = [allr.get(-1, 0), allr.get(0, 0), allr.get(1, 0), len(j)]
Q2['mean_slip_months_if_later'] = j[j.move > 0].groupby('tg').apply(lambda d: (d.pm_last - d.pm).mean())
Q2.loc['All', 'mean_slip_months_if_later'] = (j[j.move > 0].pm_last - j[j.move > 0].pm).mean()
Q2.to_csv(OUT + 'q2_860m_slippage.csv')
R['Q2'] = dict(first=os.path.basename(files[0]), last=os.path.basename(files[-1]), rows=json.loads(Q2.reset_index().to_json(orient='records')),
               confirmed=bool(Q2.loc['All', 'later'] > Q2.loc['All', 'earlier']))
print(Q2.round(3))

# ----------------------------------------------------------------------------- G1 PHMSA stock vs flow
print('PHMSA ...')
G = []
with zipfile.ZipFile(prep.D + 'phmsa/annual_gas_distribution_2010_present.zip') as zf:
    for n in sorted(x for x in zf.namelist() if x.endswith('.xlsx')):
        yr = int(n[-9:-5])
        with zf.open(n) as fh:
            d = pd.read_excel(fh, header=2)
        cols = [c for c in ('MMILES_CI', 'MMILES_RCI', 'MMILES_STEEL_UNP_BARE', 'MMILES_STEEL_CP_BARE') if c in d.columns]
        G.append(dict(year=yr, at_risk_miles=float(d[cols].apply(pd.to_numeric, errors='coerce').sum().sum()),
                      total_miles=float(pd.to_numeric(d.MMILES_TOTAL, errors='coerce').sum())))
G = pd.DataFrame(G).set_index('year')
G['flow_decline'] = -G.at_risk_miles.diff()
pb = real[['Plug', 'Ball']].sum(axis=1, min_count=2)
pb_a = pb.groupby(pb.index.year).sum(min_count=12)
G['plug_ball_real_imports'] = pb_a
G.to_csv(OUT + 'g1_phmsa_at_risk.csv')
gz = G.dropna()
from scipy import stats as _st


def perm_spearman(a, b, B=5000):
    r = _st.spearmanr(a, b).correlation
    rs = [_st.spearmanr(a, RNG.permutation(b)).correlation for _ in range(B)]
    return float(r), float(np.mean(np.abs(rs) >= abs(r)))


R['G1'] = dict(n=int(len(gz)), years=f'{gz.index.min()}-{gz.index.max()}', flow=perm_spearman(gz.flow_decline.values, gz.plug_ball_real_imports.values),
               stock=perm_spearman(gz.at_risk_miles.values, gz.plug_ball_real_imports.values),
               table=json.loads(G.reset_index().to_json(orient='records')))
print('G1', {k: R['G1'][k] for k in ('n', 'flow', 'stock')})

# ----------------------------------------------------------------------------- F1 SAM survivor bias
sam, _n = prep.load_sam_valve()
sam_y = sam.groupby(sam.posted.dt.year).size()
sam_y.index = sam_y.index.astype(int)
ob = prep.load_usaspending()
ob_y = ob.groupby(ob.cq.map(lambda c: c.year)).obligations.sum() / 1e6
ob_y.index = ob_y.index.astype(int)
F1 = pd.concat([sam_y.rename('sam_notices'), ob_y.rename('obligations_m')], axis=1).sort_index().loc[2015:]
F1.to_csv(OUT + 'f1_sam_vs_obligations.csv')
f = F1.dropna()
last, early = f.index.max(), f.index.min()
ratio_sam = float(f.sam_notices.iloc[-1] / max(f.sam_notices.iloc[0], 1))
ratio_ob = float(f.obligations_m.iloc[-1] / f.obligations_m.iloc[0])
R['F1'] = dict(rows=json.loads(F1.reset_index().rename(columns={'index': 'year'}).to_json(orient='records')),
               sam_ratio_last_first=ratio_sam, obligations_ratio_last_first=ratio_ob, first=int(early), last=int(last),
               confirmed=bool(ratio_sam > 3 * ratio_ob))
print('F1', ratio_sam, ratio_ob)

def clean(o):
    if isinstance(o, dict):
        return {str(k): clean(v) for k, v in o.items()}
    if isinstance(o, (list, tuple)):
        return [clean(v) for v in o]
    if isinstance(o, (np.floating, float)):
        return None if not np.isfinite(o) else float(o)
    if isinstance(o, (np.integer,)):
        return int(o)
    if isinstance(o, np.bool_):
        return bool(o)
    return o


json.dump(clean(R), open(OUT + 'causal_data.json', 'w'), indent=1)
print('wrote', OUT)
```

## chain_report.py

```python
"""Write CHAIN_TEST_REPORT.md: every pre-registered chain test (DRIVER_ID_PLAN Steps 3a-3g) with its numbers and parameters.

Imports chain_tests (runs the tests, ~15 s) so the report and out/chains/chain_tests.csv come from the same run.
Run: PYTHONPATH=valve_eda .venv/bin/python valve_eda/chain_report.py
"""
import os

import numpy as np

import chain_tests as ct

R = ct.R.copy()
START = {s: st for s, _, st in ct.STEPS}


def period(drv, out, step):
    """Quarters where the outcome is observed inside the step window (the driver is always longer)."""
    y = ct.S[out].dropna()
    y = y[(y.index >= START[step]) & (y.index <= ct.QIX[-1])]
    x = ct.S[drv].dropna()
    y = y[y.index >= x.index.min()]
    if not len(y):
        return '-'
    q = lambda t: f'{t.year}Q{(t.month - 1) // 3 + 1}'
    return f'{q(y.index.min())}â€“{q(y.index.max())}'


R['period'] = [period(d, o, s) for d, o, s in zip(R.driver, R.outcome, R.step)]
f = lambda v, k=2: '' if v != v else f'{v:.{k}f}'
STEP_TITLE = {
    '3a': 'Core chains (oil & gas, housing, chemicals, water, LNG)',
    '3b': 'Backlogs, distributors, MRO, restocking',
    '3c': 'Engineered (MTO) chain on 2008+ history: FERC pipeline approvals, Flowserve bookings',
    '3d': 'Order books along the supply chain (EPC awards, valve makers, water pumps)',
    '3e': 'Housing / plumbing and MRO on 2010+ history',
    '3f': 'Customer cash capex â†’ distributor / valve-maker sales',
    '3g': 'Industry capex as the outcome of its market driver',
    '3h': 'Valve-only distributor links (MRC valve line)',
}
VERD = {'Established': '**Established**', 'Not established': 'Not established', 'placebo fails (good)': 'placebo fails (good)',
        'PLACEBO PASSES (specificity fails)': '**Placebo passes (bad)**', 'Cycle-confounded': 'Cycle-confounded', 'Established (needs 2020)': 'Established only with 2020â€“21'}

L = ['# Chain test report: valve demand drivers', '',
     'Generated by `valve_eda/chain_report.py` from the same run as `out/chains/chain_tests.csv`. '
     'Each step was pre-registered in `DRIVER_ID_PLAN.md` before it was run. The short summary is in `CHAIN_FINDINGS.md`.', '',
     '## Method (same for every test)', '',
     '| Parameter | Value |', '|---|---|',
     '| Frequency | Quarterly (monthly data averaged or summed to calendar quarters) |',
     '| Transform, flows (sales, revenue, orders, imports, capex) | year-on-year log change of 4-quarter sums, Ã—100 |',
     '| Transform, levels (prices, rigs, backlog, construction) | year-on-year log change of the quarterly level, Ã—100 |',
     '| Transform, rates (utilisation) | 4-quarter difference |',
     '| Deflation | dollar series Ã· PPI: industrial valves (PCU332911332911) for industrial series, plumbing fittings (PCU332913332913) for plumbing series |',
     '| Statistic | best-lag Pearson r over the pre-registered lag window (driver leads the outcome by L quarters) |',
     f'| Null distribution | {ct.NS} phase-randomised surrogates of the driver (keeps its autocorrelation), best lag searched in each, so the lag search is paid for |',
     '| p | one-sided: share of surrogates whose best r â‰¥ observed best r |',
     '| Multiple testing | Benjaminiâ€“Hochberg q over **all primary links of all steps as one family** (Step 3h; within-step q_step kept for reference) |',
     '| Common-cycle control (Step 3h) | driver and outcome each regressed on same-quarter yoy of manufacturing output and rig count (rig count dropped when it is the driver/outcome); residuals re-tested with the same surrogate test â†’ r_partial, p_partial |',
     '| Direction check | forward r must exceed the best reverse r (outcome leading the driver, same lags) |',
     '| Robustness | p recomputed with 2020Q2â€“2021Q2 removed |',
     '| Specificity | placebo pairs (unrelated driver â†’ outcome) count as passing (bad) only if p < 0.05 and forward r > reverse r, the same rule as primary links |',
     '| **Established** | global q < 0.05, r > 0, direction ok, p < 0.05 without 2020â€“21, and p_partial < 0.05 with direction ok after the cycle control |',
     '| Cycle-confounded | passes everything except the cycle-controlled test |',
     '| Minimum overlap | 12 quarters at a lag, otherwise that lag is skipped |',
     '| Seed | 20261118 |', '',
     '## Results by step', '']
for step, title in STEP_TITLE.items():
    d = R[R.step == step]
    if not len(d):
        continue
    L += [f'### Step {step}: {title}', '', f'Window starts {START[step][:7]}; the period column shows the quarters with outcome data.', '',
          '| id | driver â†’ outcome | lags tested | best lag | r | reverse r | n | period | p | q (global) | q (step) | p w/o 2020â€“21 | r partial | p partial | verdict |',
          '|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|']
    for _, r in d.iterrows():
        L.append(f'| {r.id} | {r.driver} â†’ {r.outcome} | {r.window} | {r.lag_q} | {f(r.r)} | {f(r.r_reverse)} | {r.n} | {r.period} | '
                 f'{f(r.p, 3)} | {f(r.q, 3)} | {f(r.q_step, 3)} | {f(r.p_nocovid, 3)} | {f(r.r_partial)} | {f(r.p_partial, 3)} | {VERD.get(r.verdict, r.verdict)} |')
    L.append('')

E = R[R.verdict == 'Established']
L += ['## What worked', '', '| id | link | lead (quarters) | r | n | period | p | q |', '|---|---|---|---|---|---|---|---|']
L += [f'| {r.id} | {r.driver} â†’ {r.outcome} | {r.lag_q} | {f(r.r)} | {r.n} | {r.period} | {f(r.p, 3)} | {f(r.q, 3)} |' for _, r in E.iterrows()]
L += ['', 'Chains these links form:',
      '- **Oil & gas, stock valves (MTS):** WTI â†’(1q) rigs â†’(1q) steel ball valve imports, â†’(2q) MRC upstream sales, â†’(2q) DXP revenue. '
      'Rigs â†’ MRC valve-line sales (V1, valve-only) passes everything except the run without 2020â€“21 (p 0.062).',
      '- **Oil & gas, engineered valves (MTO):** rigs â†’(1q) Flowserve bookings. Bookings â†’ revenue (M4) no longer passes (global q 0.053; cycle-controlled p 0.16).',
      '- **Housing:** permits â†’(0q) starts â†’(3q) plumbing wholesaler sales (2010+ window; on the 2014+ window F2 fails, so this link is window-sensitive).', '',
      '### Changes from the Step 3aâ€“3g rules (Step 3h, after the external audit)', '',
      '- One BH family: steel gate (A4, q 0.053) and check valve imports (A5, q 0.061) and Flowserve bookings â†’ revenue (M4, q 0.053) drop out.',
      '- All 7 remaining links survive the common-cycle control (p_partial â‰¤ 0.008).',
      '- Small p differences from earlier runs (e.g. A2 0.001 â†’ 0.006) are surrogate noise: adding tests changes the random draws; 1,000 surrogates give p to about Â±0.005.', '']
P = R[R.primary & (R.verdict != 'Established')].copy()
P['why'] = np.select([P.r <= 0, ~P.direction_ok, P.q >= 0.05, P.p_nocovid >= 0.05],
                     ['no positive correlation', 'reverse correlation larger (outcome leads driver)', 'not significant after global BH', 'fails without 2020â€“21'],
                     'fails the common-cycle control')
L += ['## What did not work', '', '| id | link | best r | reverse r | n | p | q | main reason |', '|---|---|---|---|---|---|---|---|']
L += [f'| {r.id} | {r.driver} â†’ {r.outcome} | {f(r.r)} | {f(r.r_reverse)} | {r.n} | {f(r.p, 3)} | {f(r.q, 3)} | {r.why} |' for _, r in P.iterrows()]
B = R[R.verdict.str.startswith('PLACEBO PASSES') | (R.placebo_old_rule == 'passes')]
L += ['', '## Placebos that passed (specificity warnings)', '']
L += [f'- **{r.id}** {r.driver} â†’ {r.outcome}: r {f(r.r)} at lag {r.lag_q}, p {f(r.p, 3)}.' for _, r in B.iterrows()]
L += ['- PB1 (rigs â†’ gas-utility capex) still passes after the cycle control. Leave-one-out shows it is one firm: Southwest Gas alone gives r 0.66, p 0.029; '
      'the panel without it gives r 0.30, p 0.215 (n 46). Southwest Gas owned Centuri, a utility-pipeline construction contractor, so its consolidated capex likely includes '
      'contractor equipment tied to the drilling cycle. This is a panel-composition artefact, not evidence of general cycle confounding; '
      'links that use this panel (H1) are not established anyway.',
      '- PE1 (rigs â†’ Watts revenue) passed under the old placebo rule (p 0.030) but has reverse r 0.55 > forward 0.53, so under the rule applied to primary links it fails.', '',
      '## Notes and limits', '',
      '- The effective-sample concern (overlapping yoy windows) is priced in: the surrogates are built from the transformed driver, so they carry the same overlap autocorrelation.',
      '- The original STOCK_ORDER_REPORT used an intersection of exceedances as its "joint" p, which made the test too easy to pass. With the '
      'correct intersection-union p (max of recent and full window), 0 of 346 links survive (min q 0.425).',
      '- Customer cash capex lags purchases (Steps 3b, 3f: reverse r larger). Capex guidance would lead, but filings state it too rarely '
      '(10-K and 8-K EX-99 searches: at most 8 years per firm).',
      '- Rotork (actuators) publishes no orders by industry; its revenue by end market starts in 2020 (about 12 half-years).',
      '- Phillips 66 reports capex under a company-specific XBRL tag, so refining capex is Marathon + Valero.',
      '- MRC 2024Q4 sector values understate Q4 (the FY2024 10-K excludes the divested Canada business).',
      '- Correlation with lead, direction and placebo checks supports a causal reading; it does not prove it. '
      'The established links also match the domain mechanism (rigs consume wellhead and gathering valves; starts consume plumbing).', '']
open(os.path.join(ct.prep.O, '..', 'CHAIN_TEST_REPORT.md'), 'w').write('\n'.join(L))
print('wrote CHAIN_TEST_REPORT.md;', len(R), 'tests,', len(E), 'established')
```

## chain_tests.py

```python
"""DRIVER_ID_PLAN Step 3a: chain tests (pre-registered). Quarterly yoy, surrogate-calibrated best-lag correlation, direction check,
BH over primary links, cross-chain placebos, robustness without 2020Q2-2021Q2.

Inputs: out/distributors/mrc_books.csv (python3 distributor_books.py), Census MWTS json, trade_hs10_monthly.csv, FRED, EIA, SEC facts.
Writes out/chains/chain_tests.csv.  Run: PYTHONPATH=valve_eda .venv/bin/python valve_eda/chain_tests.py  (~1 min)
"""
import json
import os
import warnings

import numpy as np
import pandas as pd
from statsmodels.stats.multitest import multipletests

import chapter_lib as cl
import prep

warnings.filterwarnings('ignore')
OUT = prep.O + 'chains/'
os.makedirs(OUT, exist_ok=True)
F = prep.load_fred()
EIA = prep.load_eia()
RNG = np.random.default_rng(20261118)
NS = 1000


def qs(s, how):
    s = s.dropna()
    s.index = pd.DatetimeIndex(s.index)
    r = s.resample('QS')
    return r.sum(min_count=3) if how == 'sum' else r.mean()


def yoy_flow(q):  # quarterly flow -> yoy of 4-quarter sums
    s = q.rolling(4, min_periods=4).sum()
    return (np.log(s) - np.log(s.shift(4))) * 100


def yoy_level(q):
    q = q.where(q > 0)
    return (np.log(q) - np.log(q.shift(4))) * 100


def p2ts(s):  # PeriodIndex quarterly -> QS timestamps
    s = s.copy()
    s.index = s.index.to_timestamp()
    return s


def deflate(q, ppi):
    return q / qs(F[ppi], 'mean').reindex(q.index) * 100


# ----------------------------------------------------------------------------- series
rigs, _ = prep.rigs_spliced(EIA['Rotary rigs, oil+gas (count)'], prep.load_baker_weekly())
mrc = pd.read_csv(prep.O + 'distributors/mrc_books.csv')
mrc.index = pd.PeriodIndex(mrc.quarter, freq='Q').to_timestamp()
up = mrc['sales_Upstream'].combine_first(mrc['sales_PTI'])  # Upstream to 2019, PTI from 2020; yoy never spans the switch (2020 has no 2019 PTI)
up_y = yoy_flow(deflate(up, 'PCU332911332911'))
up_y[(up_y.index >= '2020-01-01') & (up_y.index < '2021-01-01')] = np.nan
gu_y = yoy_flow(deflate(mrc['sales_Gas Utilities'], 'PCU332911332911'))
dn = mrc['sales_Downstream'].combine_first(mrc['sales_Downstream and other industrials']).combine_first(mrc['sales_DIET'])
dn_y = yoy_flow(deflate(dn, 'PCU332911332911'))
dn_y[(dn_y.index >= '2020-01-01') & (dn_y.index < '2021-01-01')] = np.nan  # taxonomy switch

t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date'])
imp = t[t.flow == 'imports']


def units(h):
    return yoy_flow(qs(imp[imp.hs10 == h].set_index('date').qty, 'sum'))


j = json.load(open(prep.D + 'census_api/mwts_4237.json'))
mw = pd.DataFrame(j[1:]).iloc[:, [0, 1, 3, 6]]
mw.columns = ['v', 'dt', 'sa', 'time']
mw = mw[(mw.dt == 'SM') & (mw.sa == 'yes')]
plumb = pd.Series(pd.to_numeric(mw.v, errors='coerce').values, index=pd.to_datetime(mw.time)).sort_index()
plumb_y = yoy_flow(deflate(qs(plumb, 'sum'), 'PCU332913332913'))

lng = prep.lng_under_construction(prep.load_lng_vintages())
fls_rpo = p2ts(cl.sec_rpo('FLS'))
fls_rev = p2ts(cl.sec_revenue('FLS'))
mwa_rev = p2ts(cl.sec_revenue('MWA'))

def ytd_quarters(ticker, tags):
    """Single-quarter values from year-to-date cash-flow facts (3/6/9/12-month durations sharing a fiscal-year start).
    Quarter label = calendar quarter of the period end."""
    g = json.load(open(cl.facts_path(ticker)))['facts']['us-gaap']
    rows = []
    for pri, tag in enumerate(tags):  # firms switch tags over time: merge, earlier tag in the list wins for a period
        for u in g.get(tag, {}).get('units', {}).get('USD', []):
            if 'start' in u and str(u.get('form', '')).startswith('10'):
                rows.append(dict(start=pd.Timestamp(u['start']), end=pd.Timestamp(u['end']), val=float(u['val']),
                                 filed=pd.Timestamp(u['filed']), pri=pri))
    d = pd.DataFrame(rows).sort_values(['pri', 'filed'], ascending=[False, True]).groupby(['start', 'end']).val.last().reset_index()
    d['days'] = (d.end - d.start).dt.days
    d = d[d.days.between(80, 380)]
    out = {}
    for st, gg in d.groupby('start'):
        gg = gg.sort_values('end')
        prev = 0.0
        prev_end = st - pd.Timedelta(days=1)
        for _, r in gg.iterrows():
            if (r.end - prev_end).days > 100:  # a missing quarter in between: cannot difference
                break
            out[r.end.to_period('Q')] = r.val - prev
            prev, prev_end = r.val, r.end
    s = pd.Series(out).sort_index()
    s.index = s.index.to_timestamp()
    return s


def pooled(tickers, fn):
    parts = [fn(t) for t in tickers]
    df = pd.concat(parts, axis=1, keys=tickers)
    return df.dropna().sum(axis=1)  # only quarters where every firm reports (constant panel)


S = {
    'WTI': yoy_level(qs(F['DCOILWTICO'], 'mean')),
    'Rig count': yoy_level(qs(rigs, 'mean')),
    'Housing starts': yoy_level(qs(F['HOUST'], 'mean')),
    'Building permits': yoy_level(qs(F['PERMIT'], 'mean')),
    'Chemical utilisation (4q diff)': qs(F['CAPUTLG325S'], 'mean').diff(4),
    'LNG capacity under construction (4q diff)': p2ts(lng).diff(4),
    'Public water & sewer construction': yoy_level(qs(F['PBWSCONS'], 'mean')),
    'MRC upstream sales (real)': up_y,
    'MRC gas-utility sales (real)': gu_y,
    'MRC downstream sales (real)': dn_y,
    'Steel ball valve imports (units)': units('8481803070'),
    'Steel gate valve imports (units)': units('8481803055'),
    'Steel check valve imports (units)': units('8481302090'),
    'Faucet imports, sink & lavatory (units)': units('8481801030'),
    'Plumbing wholesaler sales (real)': plumb_y,
    'Flowserve backlog (RPO, real)': yoy_level(deflate(fls_rpo, 'PCU332911332911')),
    'Flowserve revenue (real)': yoy_flow(deflate(fls_rev, 'PCU332911332911')),
    'Mueller revenue (real)': yoy_flow(deflate(mwa_rev, 'PCU332911332911')),
}
# ----------------------------------------------------------------------------- Step 3b series
CONTR, VMAK = ['MTZ', 'PWR', 'PRIM', 'FLR', 'KBR'], ['FLS', 'CW', 'EMR', 'GTLS']
UTIL = {'SR': ['PaymentsToAcquirePropertyPlantAndEquipment'], 'NI': ['PaymentsToAcquirePropertyPlantAndEquipment'],
        'OGS': ['PaymentsToAcquirePropertyPlantAndEquipment'], 'SWX': ['PaymentsToAcquirePropertyPlantAndEquipment'],
        'ATO': ['PaymentsToAcquireProductiveAssets']}
rpo = lambda t: p2ts(cl.sec_rpo(t))
def rev(t):
    """Quarterly revenue: shared helper; falls back to year-to-date differencing (Emerson's facts don't fit the helper)."""
    try:
        return p2ts(cl.sec_revenue(t))
    except AttributeError:
        return ytd_quarters(t, ['RevenueFromContractWithCustomerExcludingAssessedTax', 'Revenues', 'SalesRevenueNet'])
mrc_vs = mrc['valve_sales'].copy()
mrc_vi = mrc['valve_inventory'].copy()
S.update({
    'Contractor backlog (real)': yoy_level(deflate(pooled(CONTR, rpo), 'PCU332911332911')),
    'Valve-maker backlog (real)': yoy_level(deflate(pooled(VMAK, rpo), 'PCU332911332911')),
    'Valve-maker revenue (real)': yoy_flow(deflate(pooled(VMAK, rev), 'PCU332911332911')),
    'Gas-utility capex (real)': yoy_flow(deflate(pooled(list(UTIL), lambda t: ytd_quarters(t, UTIL[t])), 'PCU332911332911')),
    'American Water capex (real)': yoy_flow(deflate(ytd_quarters('AWK', ['PaymentsToAcquirePropertyPlantAndEquipment']), 'PCU332911332911')),
    'Applied Industrial revenue (real)': yoy_flow(deflate(rev('AIT'), 'PCU332911332911')),
    'DXP revenue (real)': yoy_flow(deflate(rev('DXPE'), 'PCU332911332911')),
    'Manufacturing output': yoy_level(qs(F['IPMAN'], 'mean')),
    'MRC valve sales (real)': yoy_flow(deflate(mrc_vs, 'PCU332911332911')),
    'MRC valve inventory (real)': yoy_level(deflate(mrc_vi, 'PCU332911332911')),
})
# ----------------------------------------------------------------------------- Step 3c series
fb = pd.read_csv(prep.O + 'orders/FLS_bookings.csv')
fb = pd.Series(fb.bookings.values, index=pd.PeriodIndex(fb.quarter, freq='Q').to_timestamp())
fp = pd.read_csv(prep.O + 'projects_ferc_pipelines.csv', parse_dates=['issued', 'filed'])
fp['approved'] = fp.issued.fillna(fp.filed + pd.Timedelta(days=295))  # 2021+: filing + median filing->approval (stated proxy)
fq = fp.dropna(subset=['approved']).set_index('approved').sort_index()[['miles', 'hp']].fillna(0).resample('QS').sum()
fq = fq.reindex(pd.date_range('1997-01-01', '2026-07-01', freq='QS'), fill_value=0)


def yoy_lumpy(q):  # yoy of 4-quarter sums, log(x+1) because single quarters can be zero
    s = q.rolling(4, min_periods=4).sum()
    return (np.log(s + 1) - np.log(s.shift(4) + 1)) * 100


S.update({
    'Flowserve bookings (real)': yoy_flow(deflate(fb, 'PCU332911332911')),
    'FERC approved compression HP': yoy_lumpy(fq.hp),
    'FERC approved pipeline miles': yoy_lumpy(fq.miles),
})
LINKS = [  # id, chain, driver, outcome, lags, primary?
    ('A1', 'Upstream O&G', 'WTI', 'Rig count', range(0, 4), True),
    ('A2', 'Upstream O&G (MTS)', 'Rig count', 'MRC upstream sales (real)', range(0, 4), True),
    ('A3', 'Upstream O&G (MTS)', 'Rig count', 'Steel ball valve imports (units)', range(0, 4), True),
    ('A4', 'Upstream O&G (MTS)', 'Rig count', 'Steel gate valve imports (units)', range(0, 4), True),
    ('A5', 'Upstream O&G (MTS)', 'Rig count', 'Steel check valve imports (units)', range(0, 4), True),
    ('B1', 'Gas utilities (MTS)', 'Housing starts', 'MRC gas-utility sales (real)', range(1, 5), True),
    ('C1', 'Downstream / chemicals', 'Chemical utilisation (4q diff)', 'MRC downstream sales (real)', range(0, 4), True),
    ('D1', 'Engineered (MTO)', 'LNG capacity under construction (4q diff)', 'Flowserve backlog (RPO, real)', range(0, 5), True),
    ('D2', 'Engineered (MTO)', 'Flowserve backlog (RPO, real)', 'Flowserve revenue (real)', range(1, 7), True),
    ('E1', 'Water', 'Public water & sewer construction', 'Mueller revenue (real)', range(0, 4), True),
    ('F1', 'Housing (MTS)', 'Building permits', 'Housing starts', range(0, 3), True),
    ('F2', 'Housing (MTS)', 'Housing starts', 'Plumbing wholesaler sales (real)', range(1, 5), True),
    ('F3', 'Housing (MTS)', 'Housing starts', 'Faucet imports, sink & lavatory (units)', range(1, 7), True),
    ('P1', 'placebo', 'Rig count', 'MRC gas-utility sales (real)', range(0, 4), False),
    ('P2', 'placebo', 'Rig count', 'Plumbing wholesaler sales (real)', range(0, 4), False),
    ('P3', 'placebo', 'Housing starts', 'MRC upstream sales (real)', range(1, 5), False),
    ('P4', 'placebo', 'Housing starts', 'Flowserve backlog (RPO, real)', range(1, 5), False),
    ('P5', 'placebo', 'WTI', 'Faucet imports, sink & lavatory (units)', range(1, 7), False),
]
LINKS_B = [
    ('G1', 'MTO commitment â†’ contractor', 'LNG capacity under construction (4q diff)', 'Contractor backlog (real)', range(0, 5), True),
    ('G2', 'MTO contractor â†’ valve maker', 'Contractor backlog (real)', 'Valve-maker backlog (real)', range(0, 5), True),
    ('G3', 'MTO valve maker', 'Valve-maker backlog (real)', 'Valve-maker revenue (real)', range(1, 7), True),
    ('H1', 'Gas utility budget â†’ distributor', 'Gas-utility capex (real)', 'MRC gas-utility sales (real)', range(0, 4), True),
    ('J1', 'Industrial MTS', 'Manufacturing output', 'Applied Industrial revenue (real)', range(0, 3), True),
    ('J2', 'O&G MTS', 'Rig count', 'DXP revenue (real)', range(0, 4), True),
    ('K1', 'Distributor restocking', 'MRC valve sales (real)', 'MRC valve inventory (real)', range(0, 4), True),
    ('K2', 'Restocking â†’ imports', 'MRC valve inventory (real)', 'Steel ball valve imports (units)', range(0, 3), True),
    ('W1', 'Water budget â†’ valves', 'American Water capex (real)', 'Mueller revenue (real)', range(0, 4), True),
    ('PB1', 'placebo', 'Rig count', 'Gas-utility capex (real)', range(0, 4), False),
    ('PB2', 'placebo', 'Housing starts', 'Valve-maker backlog (real)', range(0, 5), False),
    ('PB3', 'placebo', 'Manufacturing output', 'Contractor backlog (real)', range(0, 5), False),
    ('PB4', 'placebo', 'Housing starts', 'DXP revenue (real)', range(0, 4), False),
]
LINKS_C = [
    ('M1', 'MTO pipeline commitment â†’ valve maker', 'FERC approved compression HP', 'Flowserve bookings (real)', range(0, 7), True),
    ('M2', 'MTO pipeline commitment â†’ valve maker', 'FERC approved pipeline miles', 'Flowserve bookings (real)', range(0, 7), True),
    ('M3', 'MTO O&G activity â†’ valve maker', 'Rig count', 'Flowserve bookings (real)', range(0, 5), True),
    ('M4', 'MTO orders â†’ shipments', 'Flowserve bookings (real)', 'Flowserve revenue (real)', range(1, 7), True),
    ('M5', 'Pipeline commitment â†’ imports', 'FERC approved pipeline miles', 'Steel ball valve imports (units)', range(1, 9), True),
    ('PC1', 'placebo', 'Housing starts', 'Flowserve bookings (real)', range(0, 5), False),
    ('PC2', 'placebo', 'FERC approved pipeline miles', 'Faucet imports, sink & lavatory (units)', range(1, 9), False),
]
def orders_csv(tk, col):
    d = pd.read_csv(prep.O + f'orders/{tk}_{col}.csv')
    return pd.Series(d[col].values, index=pd.PeriodIndex(d.quarter, freq='Q').to_timestamp())


S.update({
    'Fluor new awards (real)': yoy_flow(deflate(orders_csv('FLR', 'new_awards'), 'PCU332911332911')),
    'Curtiss-Wright orders (real)': yoy_flow(deflate(orders_csv('CW', 'orders'), 'PCU332911332911')),
    'Xylem orders (real)': yoy_flow(deflate(orders_csv('XYL', 'orders'), 'PCU332911332911')),
})
LINKS_D = [
    ('N1', 'EPC awards (energy & chemicals)', 'WTI', 'Fluor new awards (real)', range(0, 7), True),
    ('N2', 'EPC awards â†’ valve-maker orders', 'Fluor new awards (real)', 'Flowserve bookings (real)', range(0, 5), True),
    ('N3', 'EPC awards â†’ imports', 'Fluor new awards (real)', 'Steel gate valve imports (units)', range(1, 9), True),
    ('N4', 'Water budget â†’ pump/treatment orders', 'Public water & sewer construction', 'Xylem orders (real)', range(0, 4), True),
    ('PD1', 'placebo', 'Rig count', 'Curtiss-Wright orders (real)', range(0, 5), False),
    ('PD2', 'placebo', 'Housing starts', 'Fluor new awards (real)', range(0, 7), False),
]
S.update({
    'Watts revenue (real)': yoy_flow(deflate(rev('WTS'), 'PCU332913332913')),
    'Mueller Industries revenue (real)': yoy_flow(deflate(rev('MLI'), 'WPU102502')),
    'Fastenal revenue (real)': yoy_flow(deflate(rev('FAST'), 'PPIACO')),
})
LINKS_E = [
    ('R1', 'Housing â†’ plumbing maker', 'Housing starts', 'Watts revenue (real)', range(1, 5), True),
    ('R2', 'Housing â†’ piping/brass valves', 'Housing starts', 'Mueller Industries revenue (real)', range(1, 5), True),
    ('R3', 'Industrial MRO', 'Manufacturing output', 'Fastenal revenue (real)', range(0, 3), True),
    ('R4', 'Housing â†’ plumbing wholesale (2010+)', 'Housing starts', 'Plumbing wholesaler sales (real)', range(1, 5), True),
    ('PE1', 'placebo', 'Rig count', 'Watts revenue (real)', range(1, 5), False),
    ('PE2', 'placebo', 'WTI', 'Mueller Industries revenue (real)', range(1, 5), False),
]
CAPEX_TAGS = ['PaymentsToAcquirePropertyPlantAndEquipment', 'PaymentsToAcquireProductiveAssets']
capex = lambda t: ytd_quarters(t, CAPEX_TAGS)
gasnet = mrc['sales_Midstream'].combine_first(mrc['sales_Gas Utilities'] + mrc['sales_Midstream pipeline'])
gasnet = gasnet[gasnet.index < '2023-01-01']  # 2023+: pipeline merged into PTI, not separable
S.update({
    'Chemical capex (real)': yoy_flow(deflate(pooled(['LYB', 'WLK', 'EMN', 'CE'], capex), 'PCU332911332911')),
    'Refining capex (real)': yoy_flow(deflate(capex('MPC'), 'PCU332911332911')),
    'Gas-utility capex, long panel (real)': yoy_flow(deflate(pooled(['SR', 'NI', 'ATO'], capex), 'PCU332911332911')),
    'Water-utility capex (real)': yoy_flow(deflate(pooled(['AWK', 'AWR'], capex), 'PCU332911332911')),
    'MRC gas-network sales (real)': yoy_flow(deflate(gasnet, 'PCU332911332911')),
    'MRC downstream sales, continuous (real)': yoy_flow(deflate(dn, 'PCU332911332911')),
})
LINKS_F = [
    ('S1', 'Chemical budget â†’ distributor', 'Chemical capex (real)', 'MRC downstream sales, continuous (real)', range(0, 4), True),
    ('S2', 'Refining budget â†’ distributor', 'Refining capex (real)', 'MRC downstream sales, continuous (real)', range(0, 4), True),
    ('S3', 'Gas-utility budget â†’ distributor', 'Gas-utility capex, long panel (real)', 'MRC gas-network sales (real)', range(0, 4), True),
    ('S4', 'Chemical budget â†’ valve maker', 'Chemical capex (real)', 'Flowserve bookings (real)', range(0, 4), True),
    ('S5', 'Water budget â†’ valve maker', 'Water-utility capex (real)', 'Mueller revenue (real)', range(0, 4), True),
    ('PF1', 'placebo', 'Housing starts', 'MRC downstream sales, continuous (real)', range(0, 4), False),
    ('PF2', 'placebo', 'Chemical capex (real)', 'MRC upstream sales (real)', range(0, 4), False),
]
# Step 3g: industry capex as the outcome of its driver (DRIVER_ID_PLAN Step 3g)
_ppi_ref = pd.read_csv(prep.D + 'fred_extra/PCU324110324110.csv', index_col=0, parse_dates=True).iloc[:, 0]
S.update({
    'Chemical utilisation (4q diff), G': qs(F['CAPUTLG325S'], 'mean').diff(4),
    'Henry Hub gas price, negated': -yoy_level(qs(F['MHHNGSP'], 'mean')),
    'Refining margin proxy (PPI refineries / WTI)': yoy_level(qs(_ppi_ref, 'mean') / qs(F['DCOILWTICO'], 'mean')),
    'Refinery utilisation (4q diff)': qs(EIA['Refinery utilization (%)'], 'mean').diff(4),
    'Refining capex, MPC+VLO (real)': yoy_flow(deflate(pooled(['MPC', 'VLO'], capex), 'PCU332911332911')),
})
LINKS_G = [
    ('X1', 'Chemical budget', 'Chemical utilisation (4q diff), G', 'Chemical capex (real)', range(1, 7), True),
    ('X2', 'Chemical budget', 'Henry Hub gas price, negated', 'Chemical capex (real)', range(1, 7), True),
    ('X3', 'Refining budget', 'Refining margin proxy (PPI refineries / WTI)', 'Refining capex, MPC+VLO (real)', range(1, 7), True),
    ('X4', 'Refining budget', 'Refinery utilisation (4q diff)', 'Refining capex, MPC+VLO (real)', range(1, 7), True),
    ('X5', 'Water budget', 'Public water & sewer construction', 'Water-utility capex (real)', range(0, 5), True),
    ('X6', 'Gas-utility budget', 'Henry Hub gas price, negated', 'Gas-utility capex, long panel (real)', range(1, 7), True),
    ('PX1', 'placebo', 'Rig count', 'Water-utility capex (real)', range(1, 7), False),
    ('PX2', 'placebo', 'Building permits', 'Refining capex, MPC+VLO (real)', range(1, 7), False),
]
LINKS_H = [
    ('V1', 'Upstream O&G (MTS), valve-only', 'Rig count', 'MRC valve sales (real)', range(0, 4), True),
    ('V2', 'Upstream O&G (MTS), valve-only', 'Rig count', 'MRC valve inventory (real)', range(0, 4), True),
    ('PV1', 'placebo', 'Housing starts', 'MRC valve sales (real)', range(0, 4), False),
]
STEPS = [('3a', LINKS, '2014-01-01'), ('3b', LINKS_B, '2014-01-01'), ('3c', LINKS_C, '2009-01-01'), ('3d', LINKS_D, '2009-01-01'),
         ('3e', LINKS_E, '2010-01-01'), ('3f', LINKS_F, '2011-01-01'), ('3g', LINKS_G, '2011-01-01'), ('3h', LINKS_H, '2014-01-01')]
QIX = pd.date_range('2000-01-01', '2026-12-01', freq='QS')


def surrogate(v):
    m = v.mean()
    f = np.fft.rfft(v - m)
    ph = RNG.uniform(0, 2 * np.pi, len(f))
    ph[0] = 0
    if len(v) % 2 == 0:
        ph[-1] = 0
    return np.fft.irfft(np.abs(f) * np.exp(1j * ph), n=len(v)) + m


def corr_at(y, X, L):
    """corr of y(t) with each column of X at t-L (L>0: X leads)."""
    Xs = np.roll(X, L, axis=0)
    if L > 0:
        Xs[:L] = np.nan
    elif L < 0:
        Xs[L:] = np.nan
    m = ~np.isnan(Xs) & ~np.isnan(y)[:, None]
    n = m.sum(0)
    yy = np.where(m, y[:, None], 0.0)
    xx = np.where(m, Xs, 0.0)
    my, mx = yy.sum(0) / np.maximum(n, 1), xx.sum(0) / np.maximum(n, 1)
    dy, dx = np.where(m, y[:, None] - my, 0), np.where(m, Xs - mx, 0)
    r = (dy * dx).sum(0) / np.sqrt((dy ** 2).sum(0) * (dx ** 2).sum(0))
    return np.where(n >= 12, r, np.nan), n


CYCLE = ['Manufacturing output', 'Rig count']  # Step 3h common-cycle controls


def resid(name, ctrl):
    """Series minus its same-quarter OLS fit on the control series (Step 3h partial test)."""
    s = S[name].dropna()
    if not ctrl:
        return s
    C = pd.concat([S[c] for c in ctrl], axis=1).reindex(s.index)
    ok = C.notna().all(axis=1)
    X = np.column_stack([np.ones(ok.sum()), C[ok].values])
    b = np.linalg.lstsq(X, s[ok].values, rcond=None)[0]
    return (s[ok] - X @ b).rename(name)


def test(drv, out, lags, mask, ctrl=()):
    ctrl = [c for c in ctrl if c not in (drv, out)]
    x = resid(drv, ctrl)
    y = resid(out, ctrl).reindex(QIX).where(mask).values
    X = np.full((len(QIX), NS + 1), np.nan)
    pos = QIX.get_indexer(x.index)
    ok = pos >= 0
    X[pos[ok], 0] = x.values[ok]
    for k in range(1, NS + 1):
        X[pos[ok], k] = surrogate(x.values)[ok]
    best = np.full(NS + 1, -np.inf)
    bestL = np.zeros(NS + 1, int)
    nobs = 0
    for L in lags:
        r, n = corr_at(y, X, L)
        r = np.nan_to_num(r, nan=-np.inf)
        u = r > best
        best[u], bestL[u] = r[u], L
        if bestL[0] == L:
            nobs = int(n[0])
    rev = max(np.nan_to_num(corr_at(y, X[:, :1], -L)[0][0], nan=-np.inf) for L in range(max(1, min(lags)), max(lags) + 1))
    p = (np.sum(best[1:] >= best[0]) + 1) / (NS + 1)
    return dict(lag_q=int(bestL[0]), r=best[0], r_reverse=rev, n=nobs, p=p)


rows = []
covid = (QIX >= '2020-04-01') & (QIX < '2021-07-01')
for step, links, start in STEPS:
    base = QIX >= start
    nocovid = base & ~covid
    for lid, chain, drv, out, lags, prim in links:
        a = test(drv, out, list(lags), base)
        b = test(drv, out, list(lags), nocovid)
        c = test(drv, out, list(lags), base, CYCLE)
        rows.append(dict(step=step, id=lid, chain=chain, driver=drv, outcome=out, window=f'{min(lags)}..{max(lags)}', primary=prim, **a,
                         p_nocovid=b['p'], r_nocovid=b['r'], lag_nocovid=b['lag_q'],
                         r_partial=c['r'], r_reverse_partial=c['r_reverse'], p_partial=c['p'], lag_partial=c['lag_q']))
R = pd.DataFrame(rows)
for step in R.step.unique():  # within-step BH (Steps 3a-3g rule; kept for reference)
    k = R.primary & (R.step == step)
    R.loc[k, 'q_step'] = multipletests(R.loc[k, 'p'], method='fdr_bh')[1]
R.loc[R.primary, 'q'] = multipletests(R.loc[R.primary, 'p'], method='fdr_bh')[1]  # Step 3h: one family over all primary links
R['direction_ok'] = R.r > R.r_reverse
R['direction_ok_partial'] = R.r_partial > R.r_reverse_partial
core = (R.q < 0.05) & (R.r > 0) & R.direction_ok & (R.p_nocovid < 0.05)
R['verdict'] = np.where(~R.primary, np.where((R.p < 0.05) & R.direction_ok, 'PLACEBO PASSES (specificity fails)', 'placebo fails (good)'),
                        np.where(core & (R.p_partial < 0.05) & R.direction_ok_partial, 'Established',
                                 np.where(core, 'Cycle-confounded', np.where((R.q < 0.05) & (R.r > 0) & R.direction_ok, 'Established (needs 2020)', 'Not established'))))
R['placebo_old_rule'] = np.where(~R.primary, np.where(R.p < 0.05, 'passes', 'fails'), '')
R.to_csv(OUT + 'chain_tests.csv', index=False)
pd.set_option('display.width', 250)
print(R[['id', 'driver', 'outcome', 'lag_q', 'r', 'r_reverse', 'n', 'p', 'q_step', 'q', 'p_nocovid', 'r_partial', 'p_partial', 'verdict']].round(3).to_string(index=False))
```

## chapter_lib.py

```python
"""Shared helpers for the industry chapters (power & data centers onward).

Transforms, the two lead tests (main-report smoothed method and prewhitened cross-correlation), SEC quarterly flows,
and the page shell (light theme). The oil & gas chapter (og_chapter.py) predates this module and keeps its own copies.
"""
import glob
import json
import os

import numpy as np
import pandas as pd
from scipy import stats
from statsmodels.stats.multitest import multipletests
from statsmodels.tsa.ar_model import AutoReg, ar_select_order

import eda
import prep

TODAY = pd.Timestamp('2026-11-18')
WINDOWS = {  # sensitivity windows (analyst dating)
    'COVID': ('2020-03-01', '2021-12-01'),
    'Tariffs 2018-19 (Sec. 232 steel, Sec. 301 China)': ('2018-03-01', '2019-06-01'),
    'Tariffs 2025': ('2025-02-01', '2025-12-01'),
}


# ----------------------------------------------------------------------------- small helpers
def ser(s, nd=4):
    s = s.dropna()
    return dict(x=[d.strftime('%Y-%m-%d') for d in s.index], y=[round(float(v), nd) for v in s.values])


def yoy3(s, kind='log'):
    return eda.yoy_transform(s, kind) * (100 if kind == 'log' else 1)


def yoy4q(q, kind='log'):
    """Quarterly series: 4-quarter sum vs a year earlier (%), or difference of 4-quarter means."""
    if kind == 'log':
        s4 = q.rolling(4, min_periods=4).sum()
        return (s4 / s4.shift(4) - 1) * 100
    return q.rolling(4, min_periods=4).mean().diff(4)


def in_windows(idx):
    m = np.zeros(len(idx), dtype=bool)
    for a, b in WINDOWS.values():
        m |= (idx >= a) & (idx <= b)
    return m


def last_yoy(s, kind='log'):
    y = yoy3(s, kind).dropna()
    return dict(month=y.index[-1].strftime('%Y-%m'), value=round(float(y.iloc[-1]), 1))


# ----------------------------------------------------------------------------- prewhitening
def change(s, kind, start, period):
    """Log change (or difference) per period, seasonal means (month or quarter) removed."""
    d = np.log(s.where(s > 0)).diff() if kind == 'log' else s.diff()
    d = d[start:]
    key = d.index.month if period == 'M' else d.index.quarter
    return d - d.groupby(key).transform('mean')


def ar_filter(x, maxp):
    xs = x.dropna()
    sel = ar_select_order(xs.values, maxlag=maxp, ic='aic', trend='c')
    p = max(sel.ar_lags) if sel.ar_lags else 0
    phi = AutoReg(xs.values, lags=p, trend='c').fit().params[1:] if p else np.array([])
    return p, phi


def apply_filter(s, phi):
    out = s.copy()
    for i, ph in enumerate(phi, 1):
        out = out - ph * s.shift(i)
    return out


def corr_at(ey, ex, k, mask=False, nmin=24):
    z = pd.concat([ey, ex.shift(k)], axis=1).dropna()
    if mask:
        z = z[~in_windows(z.index)]
    n = len(z)
    if n < nmin:
        return np.nan, np.nan, n
    r = float(np.corrcoef(z.iloc[:, 0], z.iloc[:, 1])[0, 1])
    p = float(2 * (1 - stats.norm.cdf(abs(r) * np.sqrt(n))))
    return r, p, n


def to_quarterly(s, how):
    s = s.asfreq('MS')
    return s.resample('QS').sum(min_count=3) if how == 'sum' else s.resample('QS').mean()


def run_tests(drivers, targets, rm_targets, start, lags_m, lags_q):
    """drivers: key -> dict(s=series, kind, freq 'M'|'Q', label, stage, lag_d)
    targets: name -> monthly series (summed to quarters).
    Returns dict(A=smoothed monthly, B=prewhitened monthly, Q=prewhitened quarterly) DataFrames with BH q-values."""
    rows_a, rows_b, rows_q = [], [], []
    for k, d in drivers.items():
        if d['freq'] == 'M':
            ex_raw = change(d['s'].asfreq('MS'), d['kind'], start, 'M')
            p, phi = ar_filter(ex_raw, 12)
            ex = apply_filter(ex_raw, phi)
            xa = yoy3(d['s'], d['kind'])
            for t, ts in targets.items():
                ey = apply_filter(change(ts.asfreq('MS'), 'log', start, 'M'), phi)
                ya = yoy3(ts)[start:]
                for lag in lags_m:
                    r, pv, n = corr_at(ey, ex, lag)
                    rx, px, nx = corr_at(ey, ex, lag, mask=True)
                    rows_b.append(dict(driver=k, target=t, lag=lag, r=r, p=pv, n=n, r_ex=rx, p_ex=px, ar_p=int(p)))
                    if t in rm_targets:
                        ra, pa, na = eda.hac_corr(ya, xa.shift(lag))
                        rows_a.append(dict(driver=k, target=t, lag=lag, r=ra, p=pa, n=na))
        # quarterly (every driver)
        xq = d['s'] if d['freq'] == 'Q' else to_quarterly(d['s'], d.get('qhow', 'mean'))
        exq_raw = change(xq, d['kind'], start, 'Q')
        p, phi = ar_filter(exq_raw, 4)
        exq = apply_filter(exq_raw, phi)
        for t, ts in targets.items():
            eyq = apply_filter(change(to_quarterly(ts, 'sum'), 'log', start, 'Q'), phi)
            for lag in lags_q:
                r, pv, n = corr_at(eyq, exq, lag, nmin=16)
                rows_q.append(dict(driver=k, target=t, lag=lag, r=r, p=pv, n=n, ar_p=int(p)))
    out = {}
    for name, rows in (('A', rows_a), ('B', rows_b), ('Q', rows_q)):
        df = pd.DataFrame(rows)
        if df.empty:
            out[name] = df
            continue
        ok = df.p.notna()
        df.loc[ok, 'q'] = multipletests(df.loc[ok, 'p'], method='fdr_bh')[1]
        if 'p_ex' in df:
            okx = df.p_ex.notna()
            df.loc[okx, 'q_ex'] = multipletests(df.loc[okx, 'p_ex'], method='fdr_bh')[1]
        out[name] = df
    return out


def summarise(T, drivers, targets, rm_targets):
    A, B, Q = T['A'], T['B'], T['Q']
    rows = []
    for k, d in drivers.items():
        for t in targets:
            row = dict(driver=k, label=d['label'], stage=d['stage'], target=t, freq=d['freq'], release_lag_d=d['lag_d'])
            if d['freq'] == 'M':
                b = B[(B.driver == k) & (B.target == t)]
                bp = b[b.lag >= 0].dropna(subset=['r'])
                best = bp.loc[bp.r.abs().idxmax()]
                row.update(pw_best_lag=int(best.lag), pw_best_r=round(float(best.r), 3), pw_best_q=round(float(best.q), 4),
                           pw_sig_lags=[int(x) for x in b[(b.q < 0.05) & (b.lag >= 0)].lag],
                           pw_sig_r=[round(float(x), 2) for x in b[(b.q < 0.05) & (b.lag >= 0)].r],
                           pw_sig_neg_lags=[int(x) for x in b[(b.q < 0.05) & (b.lag < 0)].lag],
                           pw_sig_lags_ex=[int(x) for x in b[(b.q_ex < 0.05) & (b.lag >= 0)].lag])
                if t in rm_targets:
                    a = A[(A.driver == k) & (A.target == t)].dropna(subset=['r'])
                    ap, an = a[a.lag >= 0], a[a.lag < 0]
                    ba, bn = ap.loc[ap.r.abs().idxmax()], an.loc[an.r.abs().idxmax()]
                    row.update(rm_best_lag=int(ba.lag), rm_best_r=round(float(ba.r), 3), rm_best_q=round(float(ba.q), 4),
                               rm_best_neg_lag=int(bn.lag), rm_best_neg_r=round(float(bn.r), 3), rm_r0=round(float(a[a.lag == 0].r.iloc[0]), 3))
            g = Q[(Q.driver == k) & (Q.target == t)].dropna(subset=['r'])
            if len(g):
                gp = g[g.lag >= 0]
                bq = gp.loc[gp.r.abs().idxmax()]
                row.update(q_best_lag=int(bq.lag), q_best_r=round(float(bq.r), 3), q_best_q=round(float(bq.q), 4), q_n=int(bq.n),
                           q_sig_lags=[int(x) for x in g[(g.q < 0.05) & (g.lag >= 0)].lag],
                           q_sig_neg_lags=[int(x) for x in g[(g.q < 0.05) & (g.lag < 0)].lag])
            rows.append(row)
    return pd.DataFrame(rows)


# ----------------------------------------------------------------------------- SEC
def facts_path(ticker):
    """Companyfacts JSON: sec_extra/ (chapter-only downloads, kept out of the main report's sec/ folder) first, then sec/."""
    for folder in ('sec_extra', 'sec'):
        p = prep.D + f'{folder}/{ticker}_companyfacts.json'
        if os.path.exists(p):
            return p
    raise FileNotFoundError(ticker)


def sec_flow_quarterly(ticker, tags):
    """Quarterly flow (e.g. capex) from XBRL duration facts. 10-Q cash-flow facts are year-to-date, so single quarters
    are derived as YTD(n) - YTD(n-1) within each fiscal year; 3-month facts are used directly when filed.
    The first tag with data for a period wins. Index = calendar quarter of the period end."""
    g = json.load(open(facts_path(ticker)))['facts']['us-gaap']
    rows = []
    for pr, tag in enumerate(tags):
        for u in g.get(tag, {}).get('units', {}).get('USD', []):
            if 'start' not in u or not str(u.get('form', '')).startswith('10'):
                continue
            rows.append(dict(tag=tag, prio=pr, start=pd.Timestamp(u['start']), end=pd.Timestamp(u['end']), val=float(u['val']),
                             filed=pd.Timestamp(u['filed'])))
    df = pd.DataFrame(rows)
    df = df.sort_values('filed').groupby(['prio', 'start', 'end'], as_index=False).last()
    df['days'] = (df.end - df.start).dt.days
    q = {}
    for pr in sorted(df.prio.unique(), reverse=True):  # lower prio number overwrites
        d = df[df.prio == pr]
        direct = d[(d.days >= 80) & (d.days <= 100)]
        vals = {e: v for e, v in zip(direct.end, direct.val)}
        for s, gg in d.groupby('start'):
            gg = gg.sort_values('end')
            prev_end, prev_val = None, 0.0
            for _, r in gg.iterrows():
                if r.days < 80:
                    continue
                k = round(r.days / 91.3)
                if prev_end is None and k == 1:
                    vals.setdefault(r.end, r.val)
                elif prev_end is not None and 80 <= (r.end - prev_end).days <= 100:
                    vals.setdefault(r.end, r.val - prev_val)
                prev_end, prev_val = r.end, r.val
        for e, v in vals.items():
            q[e.to_period('Q')] = v
    s = pd.Series(q).sort_index()
    return s[~s.index.duplicated(keep='last')]


def sec_rpo(ticker):
    g = json.load(open(facts_path(ticker)))['facts']['us-gaap']
    rows = [dict(end=pd.Timestamp(u['end']), val=float(u['val']), filed=pd.Timestamp(u['filed']))
            for u in g.get('RevenueRemainingPerformanceObligation', {}).get('units', {}).get('USD', [])
            if 'start' not in u and str(u.get('form', '')).startswith('10')]
    if not rows:
        return pd.Series(dtype=float)
    df = pd.DataFrame(rows).sort_values('filed').groupby('end').last()
    s = df.val.copy()
    s.index = s.index.to_period('Q')
    return s[~s.index.duplicated(keep='last')].sort_index()


REV_TAGS = ['Revenues', 'RevenueFromContractWithCustomerExcludingAssessedTax', 'SalesRevenueNet',
            'RevenueFromContractWithCustomerIncludingAssessedTax', 'SalesRevenueGoodsNet']


def sec_revenue(ticker):
    """Single-quarter revenue, same rules as prep.load_sec_quarterly (latest filing per period, largest value across revenue
    tags, Q4 = FY - Q1..Q3), for one ticker from facts_path()."""
    g = json.load(open(facts_path(ticker)))['facts'].get('us-gaap', {})
    rows = []
    for tag in REV_TAGS:
        for u in g.get(tag, {}).get('units', {}).get('USD', []):
            if 'start' not in u or u.get('form') not in ('10-Q', '10-K', '10-Q/A', '10-K/A'):
                continue
            rows.append(dict(tag=tag, start=pd.Timestamp(u['start']), end=pd.Timestamp(u['end']), val=u['val'], filed=pd.Timestamp(u['filed'])))
    df = pd.DataFrame(rows)
    df['days'] = (df.end - df.start).dt.days
    df = df[df.val > 0].sort_values('filed', ascending=False).groupby(['start', 'end', 'tag'], as_index=False).first()
    best = df.sort_values('val', ascending=False).groupby(['start', 'end'], as_index=False).first()
    q = best[(best.days >= 80) & (best.days <= 100)].copy()
    a = best[(best.days >= 350) & (best.days <= 380)]
    add = []
    for _, r in a.iterrows():
        qq = q[(q.start >= r.start - pd.Timedelta(days=5)) & (q.end <= r.end + pd.Timedelta(days=5))]
        if len(qq) == 3 and not (qq.end > r.end - pd.Timedelta(days=20)).any() and r.val - qq.val.sum() > 0:
            add.append(dict(start=qq.end.max() + pd.Timedelta(days=1), end=r.end, val=r.val - qq.val.sum()))
    q = pd.concat([q[['start', 'end', 'val']], pd.DataFrame(add, columns=['start', 'end', 'val'])], ignore_index=True)
    q['cq'] = (q.start + (q.end - q.start) / 2).dt.to_period('Q')
    s = q.sort_values('end').drop_duplicates('cq', keep='last').set_index('cq').val.sort_index()
    return s.astype(float)


# ----------------------------------------------------------------------------- page shell (light theme)
CSS = '''
:root{--bg:#fcfcfb;--panel:#ffffff;--ink:#0b0b0b;--ink2:#52514e;--ink3:#8a8984;--line:#e4e3df;--accent:#2a78d6;
--s1:#2a78d6;--s2:#eb6834;--s3:#1baf7a;--s4:#eda100;--s5:#e87ba4;--s6:#008300;--ok:#0a7d3b;--okbg:#e5f4ea;--warn:#8a5a00;--warnbg:#fdf1d8;
--fix:#1c5cab;--fixbg:#e3eefb;--none:#6b6a66;--nonebg:#efeeea;color-scheme:light}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.6 -apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif}
main{max-width:1120px;margin:0 auto;padding:24px 16px 80px}
header{border-bottom:1px solid var(--line);padding-bottom:16px;margin-bottom:8px}
.kicker{font-size:12px;letter-spacing:.08em;text-transform:uppercase;color:var(--ink3)}
h1{font-size:28px;line-height:1.25;margin:6px 0 8px}h2{font-size:21px;margin:44px 0 10px;padding-top:8px;border-top:1px solid var(--line)}
h3{font-size:16px;margin:24px 0 6px}.sub{color:var(--ink2);margin:0}
nav{display:flex;flex-wrap:wrap;gap:6px 14px;margin:14px 0 0;font-size:13px}nav a{color:var(--ink2);text-decoration:none}nav a:hover{color:var(--accent)}
.kf li{margin-bottom:10px}
.tw{overflow-x:auto;margin:10px 0 14px;border:1px solid var(--line);border-radius:8px;background:var(--panel)}
table{border-collapse:collapse;width:100%;font-size:13px}th,td{padding:7px 10px;text-align:left;vertical-align:top;border-bottom:1px solid var(--line)}
th{color:var(--ink2);font-weight:600;background:var(--bg)}tr:last-child td{border-bottom:none}
table.grid td{white-space:nowrap}.y{color:var(--ok)}.p{color:var(--warn)}.n{color:var(--ink3)}
.note{font-size:13px;color:var(--ink2)}code{font-size:12.5px;background:var(--nonebg);padding:1px 5px;border-radius:4px}
.src{font-size:12px;color:var(--ink3)}
.b{display:inline-block;font-size:12px;font-weight:600;padding:1px 8px;border-radius:999px;white-space:nowrap}
.b-ok{color:var(--ok);background:var(--okbg)}.b-warn{color:var(--warn);background:var(--warnbg)}.b-fix{color:var(--fix);background:var(--fixbg)}.b-none{color:var(--none);background:var(--nonebg)}
.chain{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:10px;margin:14px 0}
.card{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:12px}
.lv{font-size:12px;font-weight:700;color:var(--accent)}.st{font-weight:650;margin:2px 0 4px}.sr{font-size:13px}
.mt{display:flex;justify-content:space-between;gap:8px;font-size:12px;color:var(--ink3);margin:6px 0 4px}.ev{font-size:12.5px;color:var(--ink2)}
.fig{background:var(--panel);border:1px solid var(--line);border-radius:10px;margin:12px 0;min-height:340px}
.ctl{display:flex;flex-wrap:wrap;gap:12px;margin:10px 0}.ctl label{font-size:13px;color:var(--ink2);display:flex;gap:6px;align-items:center}
select{font:inherit;font-size:13px;color:var(--ink);background:var(--panel);border:1px solid var(--line);border-radius:6px;padding:4px 8px;max-width:100%}
'''

JS_BASE = r'''
const css = n => getComputedStyle(document.documentElement).getPropertyValue(n).trim();
function base(){ return {paper_bgcolor:'rgba(0,0,0,0)', plot_bgcolor:'rgba(0,0,0,0)', font:{color:css('--ink2'), size:12},
  margin:{l:56,r:16,t:40,b:48}, hovermode:'x unified', legend:{orientation:'h', y:-0.2},
  xaxis:{gridcolor:css('--line'), zerolinecolor:css('--line'), linecolor:css('--line')},
  yaxis:{gridcolor:css('--line'), zerolinecolor:css('--ink3'), linecolor:css('--line')}}; }
function deep(a,b){ for(const k in b){ if(b[k]&&typeof b[k]==='object'&&!Array.isArray(b[k])) a[k]=deep(a[k]||{},b[k]); else a[k]=b[k]; } return a; }
function draw(id, data, layout){ Plotly.react(id, data, deep(base(), layout||{}), {displayModeBar:false, responsive:true}); }
const z = a => { const v=a.filter(x=>x!=null); const m=v.reduce((s,x)=>s+x,0)/v.length; const sd=Math.sqrt(v.reduce((s,x)=>s+(x-m)**2,0)/v.length); return a.map(x=>(x-m)/sd); };
'''


def esc(x):
    import html
    return html.escape(str(x))


def table(cols, rows, cls=''):
    h = f'<div class="tw"><table class="{cls}"><thead><tr>' + ''.join(f'<th>{c}</th>' for c in cols) + '</tr></thead><tbody>'
    for r in rows:
        h += '<tr>' + ''.join(f'<td>{c}</td>' for c in r) + '</tr>'
    return h + '</tbody></table></div>'


def badge(kind, text):
    return f'<span class="b b-{kind}">{text}</span>'


def pct(v, nd=1):
    return ('+' if v > 0 else '') + f'{v:.{nd}f}%'


def page(title, kicker, h1, sub, sections, data, js, out_path):
    here = os.path.dirname(os.path.abspath(__file__))
    plotly = open(os.path.join(here, 'vendor', 'plotly-2.35.2.min.js'), encoding='utf-8').read()
    nav = ''.join(f'<a href="#{k}">{esc(t.split(". ", 1)[-1])}</a>' for k, t, _ in sections)
    body = ''.join(f'<section id="{k}"><h2>{t}</h2>{h}</section>' for k, t, h in sections)
    html_ = f'''<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>{esc(title)}</title><style>{CSS}</style><script>{plotly}</script></head><body><main>
<header><div class="kicker">{kicker}</div><h1>{h1}</h1><p class="sub">{sub}</p><nav>{nav}</nav></header>
{body}
</main><script>const DATA = {json.dumps(data, separators=(',', ':'))};</script><script>{JS_BASE}{js}</script></body></html>'''
    open(out_path, 'w', encoding='utf-8').write(html_)
    return len(html_)
```

## data_index.py

```python
"""Build DATA_INDEX.md: every downloaded file for the valve study, with period, frequency and size read from the files.

Run:  .venv/bin/python valve_eda/data_index.py   -> valve_eda/DATA_INDEX.md
Periods and frequencies are computed from the data where the file is machine-readable; documents are marked as such.
"""
import glob
import json
import os
import re
import sys
import zipfile
from datetime import date

import pandas as pd

HERE = os.path.dirname(os.path.abspath(__file__))
sys.path.insert(0, HERE)
import prep  # noqa: E402

D = prep.D
ROWS = {}  # section -> list of rows
NAMES = {}  # ticker -> company name


def size(p):
    b = sum(os.path.getsize(f) for f in glob.glob(p)) if any(c in p for c in '*?') else os.path.getsize(p)
    return f'{b / 1e6:,.1f} MB' if b >= 1e5 else f'{b / 1e3:,.0f} KB'


def freq_of(idx):
    idx = pd.DatetimeIndex(sorted(set(idx)))
    if len(idx) < 3:
        return 'Single snapshot' if len(idx) == 1 else 'Irregular'
    d = pd.Series(idx).diff().dt.days.median()
    return ('Daily' if d <= 1.5 else 'Weekly' if d <= 8 else 'Monthly' if d <= 32 else 'Quarterly' if d <= 95 else
            'Annual' if d <= 370 else '5-yearly' if d <= 1900 else 'Irregular')


def per(idx, f):
    idx = pd.DatetimeIndex(idx)
    a, b = idx.min(), idx.max()
    fmt = {'Annual': '%Y', '5-yearly': '%Y', 'Quarterly': None}.get(f, '%Y-%m' if f == 'Monthly' else '%Y-%m-%d')
    if f == 'Quarterly':
        return f'{a.to_period("Q")} to {b.to_period("Q")}'
    return f'{a.strftime(fmt)} to {b.strftime(fmt)}'


def add(sec, path, what, source, freq, period, n, used, note='', adj=''):
    ROWS.setdefault(sec, []).append([what, freq, period, adj, n, source, f'`{path}`', used, note])


def readable(t):
    """Official FRED title, lightly shortened for reading (meaning unchanged)."""
    for a, b in (('Producer Price Index by Industry: ', 'Producer price index: '), ('Producer Price Index by Commodity: ', 'Producer price index (commodity): '),
                 (' in the United States', ''), ('Total Construction Spending: ', 'Construction spending: '),
                 ('Total Public Construction Spending: ', 'Public construction spending: '),
                 ('Total Private Construction Spending: ', 'Private construction spending: ')):
        t = t.replace(a, b)
    return t


def rel(p):
    return os.path.relpath(p, D)


def safe(fn, *a):
    try:
        return fn(*a)
    except Exception as e:  # keep the index going; report the problem in the row
        return ('?', '?', f'unreadable: {type(e).__name__}')


def gap_note(idx, fq):
    """Missing months inside a monthly series, as ranges (empty string if none)."""
    if fq != 'Monthly' or len(idx) < 24:
        return ''
    have = set(pd.DatetimeIndex(idx).to_period('M'))
    full = pd.period_range(min(have), max(have), freq='M')
    miss = [p for p in full if p not in have]
    if not miss:
        return ''
    runs, start, prev = [], miss[0], miss[0]
    for p in miss[1:] + [None]:
        if p is None or p != prev + 1:
            runs.append(f'{start}' if start == prev else f'{start} to {prev}')
            if p is not None:
                start = p
        if p is not None:
            prev = p
    more = f' (+{len(runs) - 4} more gaps)' if len(runs) > 4 else ''
    return f'{len(miss)} missing month{"s" if len(miss) > 1 else ""} inside the series: ' + ', '.join(runs[:4]) + more


def health(path):
    """'' if the file looks usable, else why it is not (empty file, HTTP error page, invalid JSON)."""
    try:
        if os.path.getsize(path) == 0:
            return 'EMPTY FILE (0 bytes)'
        if path.endswith(('.json', '.htm', '.html')) or '.' not in os.path.basename(path):
            head = open(path, errors='ignore').read(600)
            m = re.search(r'HTTP Status (\d+)|<title>(Access Denied|Just a moment[^<]*|[^<]*Not Found[^<]*)</title>', head, re.I)
            if m:
                return 'ERROR PAGE, no data: ' + (m.group(0)[:40])
            if path.endswith('.json'):
                json.loads(open(path).read())
    except json.JSONDecodeError:
        return 'NOT VALID JSON: ' + open(path, errors='ignore').read(60).strip().replace('|', '/')
    except Exception as e:
        return f'unreadable: {type(e).__name__}'
    return ''


def pdf_date(name):
    m = re.search(r'(\d{4}-\d\d-\d\d)', name)
    return m.group(1) if m else ''


# ----------------------------------------------------------------------------- FRED
SRC = {f: open(os.path.join(HERE, f)).read() for f in ('prep.py', 'eda.py', 'og_chapter.py', 'pg_chapter.py', 'chapter_lib.py', 'chain_tests.py', 'distributor_books.py',
                                                      'orders_text.py', 'ferc_pipelines.py')}


def used_by(token):
    """Scripts whose source mentions the series code. eda.py also loads every FRED file into a driver screen if listed there."""
    hits = [f for f, t in SRC.items() if re.search(r"['\"]" + re.escape(token) + r"['\"]", t)]
    return ', '.join(hits) if hits else 'downloaded, not referenced in code'


def fred_rows():
    tp = D + 'fred/_titles.json'  # official FRED titles and seasonal adjustment, fetched from each series page
    titles = json.load(open(tp)) if os.path.exists(tp) else {}
    dup = {}
    for k, v in titles.items():
        dup.setdefault(v['title'], []).append(k)
    ends = []
    for f in glob.glob(D + 'fred/*.csv'):  # newest monthly observation anywhere = "latest release" reference
        z = pd.read_csv(f)
        z = z[pd.to_numeric(z.iloc[:, 1], errors='coerce').notna()]
        if len(z) > 24 and freq_of(pd.to_datetime(z.iloc[:, 0])) == 'Monthly':
            ends.append(pd.to_datetime(z.iloc[:, 0]).max())
    ref = max(ends) if ends else None
    for f in sorted(glob.glob(D + 'fred/*.csv')):  # noqa
        sid = os.path.basename(f)[:-4]
        s = pd.read_csv(f)
        s.columns = ['date', 'v']
        s = s[pd.to_numeric(s.v, errors='coerce').notna()]
        idx = pd.to_datetime(s.date)
        fq = freq_of(idx)
        t = titles.get(sid, {})
        title = t.get('title', sid)
        note = ('Discontinued series' if 'DISCONTINUED' in title else '')
        if len(dup.get(title, [])) > 1:
            note = (note + '; ' if note else '') + 'FRED gives the same title to ' + ', '.join(c for c in dup[title] if c != sid) + ' (different variant)'
        g = gap_note(idx, fq)
        if g:
            note = (note + '; ' if note else '') + g
        if fq == 'Monthly' and ref is not None and idx.max() < ref - pd.DateOffset(months=6) and 'Discontinued' not in note:
            note = (note + '; ' if note else '') + f'Series ends {idx.max():%Y-%m} (newest monthly FRED series here runs to {ref:%Y-%m}); no later data'
        add('FRED series (`fred/`, one CSV per series, full history at native frequency)', f'fred/{sid}.csv',
            readable(title.replace(' (DISCONTINUED)', '')), f'FRED [{sid}](https://fred.stlouisfed.org/series/{sid})', fq, per(idx, fq),
            f'{len(s):,} obs', used_by(sid), note, t.get('sa', '').replace('Not Seasonally Adjusted', 'Not adjusted').replace('Seasonally Adjusted', 'Seasonally adjusted'))


# ----------------------------------------------------------------------------- Census trade
def trade_rows():
    for flow in ('imports', 'exports'):
        fs = sorted(glob.glob(D + f'census_api/trade/{flow}/*.json'))
        months = set()
        for f in fs:
            d = json.load(open(f))
            h = d[0]
            i = h.index('time') if 'time' in h else None
            if i is not None:
                months |= {r[i] for r in d[1:]}
        idx = pd.to_datetime(sorted(months))
        add('Census international trade (HS 8481, monthly, country total)', f'census_api/trade/{flow}/*.json',
            f'U.S. valve {flow} (HS 8481) by product line: value and quantity', 'Census International Trade API (key)', 'Monthly',
            per(idx, 'Monthly'), f'{len(fs)} HS10 lines; {size(D + f"census_api/trade/{flow}/*.json")}', 'eda.py, chapters')
        add('Census international trade (HS 8481, monthly, country total)', f'census_api/trade/{flow}_codes.json',
            f'List of valve trade codes (HS10) in use, {flow}', 'Census API', 'Semi-annual sample', '2010 to 2026', '', 'code list')


def census_api_rows():
    for f in sorted(x for x in glob.glob(D + 'census_api/*.json') if 'mwts_' not in x):  # MWTS listed under supply-chain sources
        b = os.path.basename(f)
        try:
            d = json.load(open(f))
            h = d[0] if isinstance(d, list) else []
            n = len(d) - 1 if isinstance(d, list) else ''
        except Exception:
            h, n = [], ''
        years = ''
        for c in ('YEAR', 'time'):
            if c in h:
                ys = sorted({str(r[h.index(c)]) for r in d[1:]})
                years = f'{ys[0]} to {ys[-1]}' if len(ys) > 1 else ys[0]
        if not years:
            m = re.search(r'(20\d\d)', b)
            years = m.group(1) if m else ''
        CEN = {'_catalog.json': 'Census API dataset catalog (list of endpoints)',
               'aies2023_3329.json': 'Annual Integrated Economic Survey 2023: valve and fittings industries (NAICS 3329x)',
               'aies2024_3329.json': 'Annual Integrated Economic Survey 2024: valve and fittings industries (NAICS 3329x)',
               'aies_hist_3329.json': 'Annual Integrated Economic Survey, historical bridged series: valve industries (receipts, employment, inventories)',
               'asm_area2017_3329.json': 'Annual Survey of Manufactures 2017 by state: valve and fittings industries',
               'asm_ind_shipments_test.json': 'Annual Survey of Manufactures: test pull (not used)',
               'asm_industry_3329.json': 'Annual Survey of Manufactures: industry statistics, valve and fittings industries',
               'asm_product_3329.json': 'Annual Survey of Manufactures: product shipments by valve product class',
               'ecn2017_lines.json': 'Economic Census 2017: list of product lines',
               'ecn2022_lines.json': 'Economic Census 2022: list of product lines',
               'ecn2017_napcs_3329.json': 'Economic Census 2017: product shipments of valve and fittings industries',
               'ecn2022_napcs_3329.json': 'Economic Census 2022: product shipments of valve and fittings industries',
               'ecn2017_prd_all.json': 'Economic Census 2017: valve product totals across all industries',
               'ecn2022_prd_all.json': 'Economic Census 2022: valve product totals across all industries'}
        what = CEN.get(b, b)
        fq = '5-yearly (single year)' if b.startswith('ecn') else 'Annual' if b.startswith(('aies', 'asm')) else ''
        bad = health(f)
        note = ''
        used = 'eda.py' if not b.startswith(('_', 'asm_ind_shipments_test')) else 'not used'
        if bad:
            note, used, years, n = bad + ' (download failed; file is not data)', 'not used (failed download)', '', ''
        elif b.startswith(('ecn', 'asm_product')) and isinstance(d, list) and len(d) > 1:
            z = sum(1 for r in d[1:] for v in r if v == '0')
            tot_cells = sum(len(r) for r in d[1:])
            if z:
                note = f'{z:,} of {tot_cells:,} cells are 0; Census reports withheld cells as 0, prep.py treats them as missing'
        add('Census domestic manufacturing (`census_api/`)', f'census_api/{b}', what, 'Census API (key)', fq, years,
            f'{n:,} rows' if n != '' else '', used, note)


# ----------------------------------------------------------------------------- EIA bulk
def eia_rows():
    want = {'PET.zip': 'Petroleum: rig count, crude production, refinery utilisation', 'NG.zip': 'Natural gas: production, LNG exports',
            'ELEC.zip': 'Electricity: retail sales, prices, generation by fuel', 'EBA.zip': 'Hourly electric grid monitor',
            'INTL.zip': 'International energy statistics', 'STEO.zip': 'Short-Term Energy Outlook'}
    used = {'PET.zip': 'eda.py, og_chapter.py', 'NG.zip': 'eda.py, og_chapter.py', 'ELEC.zip': 'pg_chapter.py'}
    try:
        eia = prep.load_eia()
    except Exception:
        eia = {}
    for z, what in want.items():
        p = D + 'eia/bulk/' + z
        if not os.path.exists(p):
            continue
        add('EIA', f'eia/bulk/{z}', what, f'EIA bulk download (opendata/bulk/{z})', 'Hourly' if z == 'EBA.zip' else 'Annual, quarterly and monthly series',
            'varies by series', size(p), used.get(z, 'not used'))
    eend = max([s.dropna().index.max() for s in eia.values()], default=None) if isinstance(eia, dict) else None
    for k, s in (eia.items() if isinstance(eia, dict) else []):
        s = s.dropna()
        fq = freq_of(s.index)
        stale = (f'Series ends {s.index.max():%Y-%m}; other EIA series here run to {eend:%Y-%m}'
                 if eend is not None and s.index.max() < eend - pd.DateOffset(months=3) else '')
        add('EIA series used (extracted from PET.zip / NG.zip by prep.load_eia)', '(from bulk zip)', k, 'EIA', fq, per(s.index, fq),
            f'{len(s):,} obs', 'eda.py, og_chapter.py', stale)
    fs = sorted(glob.glob(D + 'eia/eia860m_files/*.xlsx'))
    if fs:
        add('EIA', 'eia/eia860m_files/<month>_generator2026.xlsx', 'EIA-860M monthly generator inventory (operating, planned, retired)',
            '[EIA-860M](https://www.eia.gov/electricity/data/eia860m/)', 'Monthly vintages', f'{len(fs)} vintages, 2026-01 to 2026-09',
            size(D + 'eia/eia860m_files/*.xlsx'), 'pg_chapter.py', 'Each file is a snapshot; planned dates are as stated in that month')
    for z in sorted(glob.glob(D + 'eia/eia860_annual/eia860*.zip')):
        y = re.search(r'eia860(\d{4})', z).group(1)
        add('EIA', rel(z), f'EIA-860 annual {y}: generators (operable, proposed, retired)',
            '[EIA-860](https://www.eia.gov/electricity/data/eia860/)', 'Annual snapshot; operating month per unit',
            f'units from 1890s; snapshot end-{y}', size(z), 'pg_chapter.py' if y == '2025' else 'not used (older snapshot)',
            '' if y == '2025' else f'Superseded by the 2025 snapshot; kept for vintage comparison')
    for f, what in (('eia/refinery/refcap26.xlsx', 'EIA refinery capacity report 2026 (tables)'), ('eia/refinery/refcap26.pdf', 'EIA refinery capacity report 2026 (PDF)')):
        if os.path.exists(D + f):
            add('EIA', f, what, '[EIA](https://www.eia.gov/petroleum/refinerycapacity/)', 'Annual', '2026 report', size(D + f), 'not used')
    for f in ('eia/eia860m', 'eia/refinerycapacity', 'eia/data.php'):
        if os.path.exists(D + f):
            add('EIA', f, {'eia/eia860m': 'EIA-860M landing page (HTML, not the data)', 'eia/refinerycapacity': 'EIA refinery capacity report page (HTML)',
                       'eia/data.php': 'EIA data index page (HTML)'}[f], 'eia.gov', 'n/a', 'n/a', size(D + f), 'not used')


# ----------------------------------------------------------------------------- projects, power, queues
def project_rows():
    S = 'Projects and capacity (`projects/`, `interconnection/`)'
    v = safe(prep.load_lng_vintages)
    if isinstance(v, pd.DataFrame):
        vs = sorted(v.vintage.unique())
        add(S, 'projects/eia_lng/*.xlsx', 'EIA U.S. liquefaction capacity: LNG trains, status, stated in-service date',
            'EIA natural gas data page', 'Quarterly vintages (with gaps)', f'{vs[0]} to {vs[-1]} ({len(vs)} vintages)',
            size(D + 'projects/eia_lng/*.xlsx'), 'eda.py, og_chapter.py', 'Stated dates are mostly year-only')
    for f, what in (('www.eia.gov_naturalgas_pipelines_EIA-NaturalGasPipelineProjects.xlsx', 'EIA natural gas pipeline projects (current tracker + historical sheet)'),
                    ('EIA-NaturalGasPipelineProjects_Jan2026.xlsx', 'EIA natural gas pipeline projects, Jan 2026 snapshot')):
        p = D + 'projects/' + f
        if not os.path.exists(p):
            continue
        try:
            h = pd.read_excel(p, 'Historical Projects (1996-2024)', header=1)
            c = pd.read_excel(p, 'Natural Gas Pipeline Projects', header=1)
            per_ = f"completed {pd.to_datetime(h['Completed Date'], errors='coerce').dt.year.min():.0f} to " \
                   f"{pd.to_datetime(h['Completed Date'], errors='coerce').dt.year.max():.0f}; current list {len(c)} projects"
            n = f'{len(h):,} + {len(c)} projects'
        except Exception:
            per_, n = 'snapshot', ''
        add(S, 'projects/' + f, what, 'EIA', 'Snapshot (project dates inside)', per_, n,
            'eda.py, og_chapter.py' if f.startswith('www') else 'not used yet',
            'One project is dated 1903-11-05 in EIA\'s file; its in-service year is 2003 (source typo)' if '1903' in per_ else '')
    c30 = safe(prep.load_c30_private)
    if isinstance(c30, dict) and c30:  # prep.load_c30_private returns {label: Series}
        c30 = pd.DataFrame(c30)
    if isinstance(c30, pd.DataFrame):
        add(S, 'projects/c30/*.xlsx', 'Census construction put in place by type (private, public, total; SA and NSA)',
            'Census C30', 'Monthly', per(c30.dropna(how='all').index, 'Monthly'), f'{c30.shape[1]} private lines used',
            'eda.py, pg_chapter.py', 'Data centers from 2014; NOMINAL $, SAAR')
    for f, what, fq, used in (('www.everycrsreport.com_*R49031*', 'CRS R49031: CHIPS Act final awards (Table A-1)', 'Snapshot (Jul 2026)', 'eda.py'),
                              ('files.gao.gov_reports_GAO-26-107882_index.html', 'GAO-26-107882: CHIPS projects by site (Table 4)', 'Snapshot (Jul 2025)', 'eda.py'),
                              ('www.epa.gov_wifia_wifia-closed-loans', 'EPA WIFIA closed loans', 'Event dates (2018 to 2026)', 'eda.py'),
                              ('epa.gov_wifia_wifia-pending-loans', 'EPA WIFIA pending loans', 'Snapshot', 'reference'),
                              ('www.ferc.gov_*', 'FERC approved pipeline projects: HTTP 403 error page', 'n/a', 'not used (error page)'),
                              ('www.census.gov_*', 'Census landing pages (HTML)', 'n/a', 'reference'),
                              ('www.eia.gov_naturalgas_data.php', 'EIA natural gas data page (link source)', 'n/a', 'link list'),
                              ('doe_lng/*.pdf', 'DOE LNG export snapshot (Sep 2026) and application summary (Sep 2025)', 'Snapshot', 'reference')):
        g = glob.glob(D + 'projects/' + f)
        if g:
            add(S, 'projects/' + f, what, 'see README', fq, '', size(D + 'projects/' + f), used)
    p = D + 'projects/EIA_LiqPipProject.xlsx'
    if os.path.exists(p):
        try:
            lp = pd.read_excel(p, 'Pipeline_projects')
            yrs = pd.to_numeric(lp['Start Year'], errors='coerce').dropna()
            st = ', '.join(f'{v} {k.lower()}' for k, v in lp['Status'].value_counts().items())
            add(S, rel(p), 'EIA U.S. liquids pipeline projects (crude, NGL, refined products): status, start year, miles, added capacity',
                '[EIA](https://www.eia.gov/petroleum/data.php) (xls/EIA_LiqPipProject.xlsx)', 'Snapshot (project start years inside)', f'start years {yrs.min():.0f} to {yrs.max():.0f}',
                f'{len(lp)} projects ({st})', 'not used yet', 'Liquids counterpart of the natural-gas pipeline tracker')
        except Exception:
            add(S, rel(p), 'EIA U.S. liquids pipeline projects', 'EIA', 'Snapshot', '', size(p), 'not used yet')
    p = D + 'interconnection/LBNL_Ix_Queue_Data_File_thru2025.xlsx'
    if os.path.exists(p):
        q = pd.read_excel(p, '03. Complete Queue Data', header=1, usecols=['q_date', 'ia_date', 'on_date'])
        qd = pd.to_datetime(q.q_date, errors='coerce').dropna()
        add(S, rel(p), 'LBNL Queued Up: generator interconnection requests, agreement and operation dates (7 ISOs + 50 utilities)',
            '[LBNL](https://emp.lbl.gov/queues)', 'Annual snapshot; project dates inside', f'requests {qd.min():%Y} to {qd.max():%Y-%m}',
            f'{len(q):,} requests', 'pg_chapter.py', 'Generation only; no load requests')
    for f, what in (('CAISO_publicqueuereport.xlsx', 'CAISO generation interconnection queue'), ('NYISO-Interconnection-Queue.xlsx', 'NYISO interconnection queue')):
        if os.path.exists(D + 'interconnection/' + f):
            add(S, 'interconnection/' + f, what, 'ISO website', 'Snapshot (Nov 2026)', '', size(D + 'interconnection/' + f), 'not used yet')
    p = D + 'baker_hughes/'
    try:
        w = prep.load_baker_weekly()
        add(S, 'baker_hughes/NA_Rig_Count_*.xlsx', 'Baker Hughes North America rotary rig count, U.S. total by week (by basin, type also in file)',
            '[Baker Hughes](https://rigcount.bakerhughes.com/na-rig-count)', 'Weekly', per(w.index, 'Weekly'), f'{len(w):,} weeks',
            'og_chapter.py', 'Spliced with EIA monthly rigs before 2013')
    except Exception:
        pass


# ----------------------------------------------------------------------------- companies, procurement, other
def sec_rows():
    S = 'Company filings (SEC XBRL company facts)'
    for folder, used in (('sec', 'eda.py, og_chapter.py'), ('sec_extra', 'pg_chapter.py (hyperscalers, GEV, VRT); chain_tests.py (distributors, customers\' capex)')):
        for f in sorted(glob.glob(D + f'{folder}/*_companyfacts.json')):
            tk = os.path.basename(f).split('_')[0]
            j = json.load(open(f))
            ends, forms = [], 0
            for tag in j['facts'].get('us-gaap', {}).values():
                for u in tag.get('units', {}).get('USD', []):
                    if str(u.get('form', '')).startswith('10'):
                        ends.append(u['end'])
            e = pd.to_datetime(pd.Series(ends)) if ends else pd.Series([], dtype='datetime64[ns]')
            nm = j.get('entityName', tk)
            nm = nm.title() if nm.isupper() else nm
            NAMES[tk] = nm
            add(S, f'{folder}/{tk}_companyfacts.json', f'{nm}: reported financials (revenue, backlog, capex)', 'data.sec.gov companyfacts', 'Quarterly / annual (10-Q, 10-K)',
                f'{e.min():%Y-%m} to {e.max():%Y-%m}' if len(e) else '', size(f), used)
    for f in sorted(glob.glob(D + 'sec/*_submissions.json') + glob.glob(D + 'sec_extra/*_submissions.json')):
        tk = os.path.basename(f).split('_')[0]
        add(S, rel(f), f'{NAMES.get(tk, tk)}: list of filings', 'data.sec.gov submissions', 'Event (filings)', '', size(f), 'reference')
    if os.path.exists(D + 'sec/quarterly_revenue_extract.csv'):
        add(S, 'sec/quarterly_revenue_extract.csv', 'Derived: quarterly revenue per issuer', 'from company facts', 'Quarterly', '', '', 'derived')


def proc_rows():
    S = 'Procurement, permits, establishments'
    for f in sorted(glob.glob(D + 'usaspending/*.json')):
        d = json.load(open(f))
        r = d.get('results', [])
        ys = sorted({(x['time_period']['fiscal_year'], x['time_period'].get('quarter')) for x in r}) if r else []
        add(S, rel(f), f'Federal obligations, PSC {re.search(r"psc(\d+)", f).group(1)} (valves)', 'USAspending API spending_over_time', 'Fiscal quarterly',
            f'FY{ys[0][0]} Q{ys[0][1]} to FY{ys[-1][0]} Q{ys[-1][1]}' if ys else '', f'{len(r)} quarters', 'eda.py')
    p = D + 'sam/ContractOpportunitiesFullCSV.csv'
    if os.path.exists(p):
        s = pd.read_csv(p, encoding='latin1', usecols=['PostedDate', 'ClassificationCode'], low_memory=False)
        dt = pd.to_datetime(s.PostedDate.astype(str).str[:10], errors='coerce').dropna()
        nv = s.ClassificationCode.astype(str).str.strip().isin(['4810', '4820']).sum()
        add(S, rel(p), 'SAM.gov contract opportunities (all notices); valves = PSC 4810/4820', '[SAM.gov public extract](https://sam.gov/data-services)',
            'Event (posting date)', f'{dt.min():%Y-%m} to {dt.max():%Y-%m-%d}', f'{len(s):,} notices ({nv:,} valve)', 'eda.py',
            'Mostly active/recent notices: early months are survivor-biased')
    p = D + 'permits/permitting_dashboard_full.csv'
    if os.path.exists(p):
        s = pd.read_csv(p, usecols=['Project ID', 'Last Data Fetched'] if False else ['Project ID'], low_memory=False)
        add(S, rel(p), 'Federal Permitting Dashboard full dataset: projects x milestones (FAST-41 and others)',
            '[permits.performance.gov](https://data.permits.performance.gov/)', 'Snapshot; milestone dates inside', 'snapshot 2026-11',
            f'{len(s):,} rows, {s["Project ID"].nunique():,} projects', 'eda.py')
    for f in sorted(glob.glob(D + 'permits/*.prev_*.csv')):
        cur = D + 'permits/permitting_dashboard_full.csv'
        same = os.path.exists(cur) and os.path.getsize(cur) == os.path.getsize(f) and open(cur, 'rb').read() == open(f, 'rb').read()
        add(S, rel(f), 'Federal Permitting Dashboard: previous download (for change detection)', '[permits.performance.gov](https://data.permits.performance.gov/)',
            'Snapshot; milestone dates inside', 'snapshot ' + re.search(r'prev_(\d{4}-\d\d)', f).group(1), size(f), 'not used',
            'Byte-identical to the current file: no change between the two downloads' if same else 'Differs from the current file')
    for f in sorted(glob.glob(D + 'cbp/*.zip')):
        y = 2000 + int(re.search(r'cbp(\d\d)', f).group(1))
        add(S, rel(f), 'County Business Patterns: establishments, employment, payroll by county x NAICS', 'Census CBP', 'Annual', str(y), size(f), 'eda.py')
    for f in sorted(glob.glob(D + 'phmsa/*.zip')):
        z = zipfile.ZipFile(f)
        ys = sorted({int(m) for n in z.namelist() for m in re.findall(r'(20\d\d)', n)})
        stor = 'storage' in f
        ysx = [y for y in ys if 2005 <= y <= 2030]
        add(S, rel(f), 'PHMSA ' + ('underground natural gas storage facility annual reports (Form F7100.4-1)' if stor else
            'pipeline operator annual reports: ' + re.sub(r'_\d{4}_present', '', os.path.basename(f)[7:-4]).replace('_', ' ')), 'PHMSA', 'Annual',
            f'{min(ysx)} to {max(ysx)}' if ysx else '2010 on', size(f), 'not used yet',
            'Facility-level storage data, one workbook per year (plus field-definition PDF)' if stor else 'Mileage by material and install decade')


EVENTS = {
    'D1': 'EPA Lead and Copper Rule Improvements (rule page)', 'D2': 'EPA PFAS drinking-water rule implementation page',
    'D5': 'PHMSA proposed rule: pipeline repair criteria (Federal Register, 8 Jul 2026)',
    'D6': 'PHMSA advisory: distribution integrity management (Federal Register, 13 Jul 2026)',
    'D13': 'EIA Today in Energy: planned 2026 capacity additions', 'D14': 'EIA press release, Apr 2026: Strait of Hormuz shut-ins',
    'D16': 'CRS R45281: Iran conflict and the Strait of Hormuz', 'D18': 'NRC advanced reactor highlights 2026 (ACCESS DENIED page; not the content)',
    'D20': 'Executive Order 14302: Reinvigorating the Nuclear Industrial Base', 'D24': 'CRS LSB11398: Supreme Court ruling on IEEPA tariffs',
    'D25': 'CBP: IEEPA duty refunds (CAPE tool)', 'D26': 'CBP CSMS 65936570: Section 232 steel-derivative product list',
    'D27': 'CRS R47573: IIJA highway and transit funding', 'D33': 'USGS Mineral Commodity Summaries 2026: iron and steel',
    'D39': 'ITA anti-dumping order: malleable iron pipe fittings from China (Federal Register, Jun 2025)'}
REFS = {'priv.xls': 'Census construction spending: private, table (older xls)', 'tot.pdf': 'Census construction spending: total, time series (PDF)',
        'privsa.pdf': 'Census construction spending: private, seasonally adjusted (PDF)',
        'dec19prel.pdf': 'Census M3 manufacturers\' orders: Dec 2019 press release', 'release.pdf': 'Census construction spending: latest release (PDF)',
        'Guide_to_International_Trade_Datasets.pdf': 'Census guide to international trade datasets',
        'VolI2022.pdf': 'UN Comtrade International Trade Statistics Yearbook 2022, Vol. I',
        'dwinsa7.html': 'EPA 7th Drinking Water Infrastructure Needs Survey (page)'}


def doc_rows():
    S = 'Documents and reference pages (not machine-read)'
    for f in sorted(glob.glob(D + 'events/*')):
        add(S, rel(f), EVENTS.get(os.path.basename(f).split('.')[0], os.path.basename(f)), 'see US_Valve_Causal_Events_and_Data_Map.md',
            'Document', '', size(f), 'reference', 'NRC page (D18) is an access-denied page' if 'D18' in f else '')
    for f in sorted(glob.glob(D + 'census/*') + glob.glob(D + 'other/*') + glob.glob(D + 'water/*')):
        add(S, rel(f), REFS.get(os.path.basename(f), os.path.basename(f)), 'census.gov / UN / epa.gov', 'Document', '', size(f), 'reference')


# ----------------------------------------------------------------------------- other downloads not read by the analysis code
def extra_rows():
    S = 'Other downloads on disk (not read by the analysis code)'

    def zinfo(z):
        zi = zipfile.ZipFile(z).infolist()
        return [i for i in zi if not i.is_dir()], sum(i.file_size for i in zi) / 1e6

    p = D + 'qcew/2024_qtrly_by_industry.zip'
    if os.path.exists(p):
        fl, mb = zinfo(p)
        add(S, rel(p), 'BLS QCEW 2024 quarterly establishments, employment and wages by industry (one CSV per industry; all counties)',
            '[BLS QCEW](https://www.bls.gov/cew/downloadable-data-files.htm)', 'Quarterly', '2024Q1 to 2024Q4',
            f'{len(fl):,} CSVs; {size(p)} zipped, {mb / 1e3:,.1f} GB unzipped', 'not used', 'Covers NAICS 3329x valve industries; one year only')
    fs = sorted(glob.glob(D + 'sec_fsds/*.zip'))
    if fs:
        qs = [os.path.basename(f)[:-4] for f in fs]
        members = ', '.join(i.filename for i in zipfile.ZipFile(fs[0]).infolist())
        add(S, 'sec_fsds/*.zip', 'SEC Financial Statement Data Sets: every XBRL filing (sub, pre, num, tag tables) by quarter',
            '[SEC FSDS](https://www.sec.gov/data-research/sec-markets-data/financial-statement-data-sets)', 'Quarterly', f'{qs[0]} to {qs[-1]} ({len(fs)} quarters)',
            size(D + 'sec_fsds/*.zip'), 'not used', f'Each zip holds {members}; NOT_INCLUDED.md says these were not downloaded, but they are here')
    for f, what in (('echo_exporter.zip', 'EPA ECHO exporter: all regulated facilities (compliance and enforcement flags)'),
                    ('frs_downloads.zip', 'EPA Facility Registry Service: facilities, program links, SIC and NAICS codes'),
                    ('SDWA_latest_downloads.zip', 'EPA Safe Drinking Water Act: water systems, facilities, violations, lead and copper samples')):
        p = D + 'epa_echo/' + f
        if os.path.exists(p):
            fl, mb = zinfo(p)
            add(S, rel(p), what, '[EPA ECHO](https://echo.epa.gov/tools/data-downloads)', 'Snapshot (download date 2026-11-18)', 'as of download',
                f'{len(fl)} CSV(s): ' + ', '.join(i.filename for i in fl[:4]) + f'{"..." if len(fl) > 4 else ""}; {size(p)} zipped, {mb:,.0f} MB unzipped', 'not used',
                'NOT_INCLUDED.md lists ECHO bulk as not downloaded; it is here')
    ms = sorted(glob.glob(D + 'census_m3/*prel.pdf'), key=lambda x: os.path.basename(x)[3:5] + os.path.basename(x)[:3])
    if ms:
        mon = {m: i + 1 for i, m in enumerate(['jan', 'feb', 'mar', 'apr', 'may', 'jun', 'jul', 'aug', 'sep', 'oct', 'nov', 'dec'])}
        per_ = sorted((2000 + int(os.path.basename(x)[3:5]), mon[os.path.basename(x)[:3]]) for x in ms)
        add(S, 'census_m3/*prel.pdf', "Census M3 full report on manufacturers' shipments, inventories and orders: monthly preliminary releases",
            '[Census M3](https://www.census.gov/manufacturing/m3/index.html)', 'Monthly', f'{per_[0][0]}-{per_[0][1]:02d} to {per_[-1][0]}-{per_[-1][1]:02d}',
            f'{len(ms)} PDFs; {size(D + "census_m3/*prel.pdf")}', 'not used', 'Press-release PDFs; the same M3 series come from FRED (A33DNO, A33DVS etc.)')
    p = D + 'dla/NoQuote_Small_Business_Report_20261104.xlsx'
    if os.path.exists(p):
        try:
            x = pd.ExcelFile(p)
            n = v = 0
            lo, hi = [], []
            for sh in x.sheet_names:
                d = x.parse(sh)
                n += len(d)
                v += int(d['FSC'].astype(str).str.strip().isin(['4810', '4820']).sum())
                dt = pd.to_datetime(d['PR Date'], errors='coerce').dropna()
                lo.append(dt.min()); hi.append(dt.max())
            add(S, rel(p), 'DLA no-quote small-business report: open purchase requests by supply chain (' + ', '.join(s.title() for s in x.sheet_names) + ')',
                '[DLA small business](https://www.dla.mil/Small-Business/Vendor-Opportunities/)', 'Snapshot (2026-11-04); PR dates inside', f'PR dates {min(lo):%Y-%m} to {max(hi):%Y-%m}',
                f'{n:,} requests, {v:,} valve (FSC 4810/4820)', 'not used', 'Contains buyer names; keep out of shared outputs')
        except Exception as e:
            add(S, rel(p), 'DLA no-quote small-business report', 'DLA', 'Snapshot', '', size(p), 'not used', f'unreadable: {type(e).__name__}')
    for f, what, src in (('FERC_LNG_Export_Terminals_2026-11-17.pdf', 'FERC: U.S. LNG export terminals (existing, approved, not yet built, proposed)',
                          '[FERC](https://www.ferc.gov/media/us-lng-export-terminals-existing-approved-not-yet-built-and-proposed)'),
                         ('LNG_Snapshot_September_30_2026.pdf', 'DOE: LNG export snapshot, 30 Sep 2026', 'DOE (see README)'),
                         ('Summary_of_LNG_Export_Applications_9.24.25_0.pdf', 'DOE: summary of LNG export applications, 24 Sep 2025', 'DOE (see README)')):
        p = D + 'lng/' + f
        if os.path.exists(p):
            twin = [q for q in glob.glob(D + 'projects/doe_lng/*.pdf') if open(q, 'rb').read() == open(p, 'rb').read()]
            add(S, rel(p), what, src, 'Snapshot', pdf_date(f) or 'as titled', size(p), 'reference',
                f'Byte-identical duplicate of {rel(twin[0])}' if twin else
                ('Valid PDF; replaces the HTTP 403 page saved in projects/www.ferc.gov_* (that failed download is listed in the projects section)'
                 if 'FERC' in f else 'No duplicate in projects/doe_lng'))
    for f in sorted(glob.glob(D + 'baker_hughes/NA_Rotary_Rig_Count_2000-*.xlsb') + glob.glob(D + 'baker_hughes/Rigs_by_State_2000-*.xlsx')):
        add(S, rel(f), 'Baker Hughes ' + ('rotary rig count, North America, history' if 'Rotary' in f else 'rotary rig count by U.S. state, history'),
            '[Baker Hughes](https://rigcount.bakerhughes.com/na-rig-count)', 'Monthly/weekly history', '2000 to Mar 2024', size(f), 'not used',
            'Older history; prep.load_baker_weekly reads the 2013+ workbooks only')
    p = D + 'rotork_links.tsv'
    if os.path.exists(p):
        t = open(p).read()
        add(S, 'rotork_links.tsv', 'Rotork financial-reporting page: link text and document URLs (scrape output)', 'rotork.com (Playwright)', 'Snapshot',
            f'{date.fromtimestamp(os.path.getmtime(p)):%Y-%m-%d}', size(p), 'reference',
            f'{len(re.findall(r"[.]pdf", t))} PDF links (results, presentations, brochures); the rotork/ folder holds the {len(glob.glob(D + "rotork/*.pdf"))} downloaded. '
            'File is one line with literal \\n separators')


# ----------------------------------------------------------------------------- supply-chain sources added 2026-11-18/19
def chain_rows():
    S = 'Supply-chain sources for the chain tests (filing text, geography, wholesale, actuators)'
    USE = {'MRC': 'distributor_books.py', 'FLS': 'orders_text.py', 'CW': 'orders_text.py', 'FLR': 'orders_text.py',
           'GTLS': 'orders_text.py', 'BKR': 'orders_text.py', 'XYL': 'orders_text.py'}
    for d in sorted(glob.glob(D + 'sec_text/*/')):
        tk = os.path.basename(d.rstrip('/'))
        fs = sorted(glob.glob(d + '*.htm'))
        if fs:
            forms = sorted({os.path.basename(f)[11:-4] for f in fs})
            empty = [os.path.basename(f)[:-4] for f in fs if os.path.getsize(f) == 0]
            add(S, f'sec_text/{tk}/*.htm', f'{NAMES.get(tk, tk)}: 10-K/10-Q primary documents (HTML)', 'SEC EDGAR (download/sec_filing_text.py)',
                'Quarterly / annual filings', f'{os.path.basename(fs[0])[:7]} to {os.path.basename(fs[-1])[:7]}',
                f'{len(fs)} filings ({", ".join(forms)})' + (f'; {len(fs) - len(empty)} readable' if empty else ''),
                USE.get(tk, 'capex-guidance search (too sparse, not used)' if tk in ('ATO', 'SR', 'NI', 'OGS', 'LYB', 'WLK', 'EMN', 'CE') else 'downloaded, not parsed'),
                ('EMPTY FILE(S) (0 bytes), re-download: ' + ', '.join(empty)) if empty else '')
        ex = sorted(glob.glob(d + 'ex99/*.htm'))
        if ex:
            add(S, f'sec_text/{tk}/ex99/*.htm', f'{NAMES.get(tk, tk)}: 8-K EX-99 press releases filed Jan-Mar (Q4 results)', 'SEC EDGAR (download/sec_8k_ex99.py)',
                'Annual (Q4 release)', f'{os.path.basename(ex[0])[:4]} to {os.path.basename(ex[-1])[:4]}', f'{len(ex)} exhibits', 'capex-guidance search (too sparse, not used)')
    g = sorted(glob.glob(D + 'census_api/trade_geo/*.json'))
    if g:
        kinds = {}
        for f in g:
            kinds.setdefault(os.path.basename(f).split('_')[0], []).append(f)
        for k, fs in kinds.items():
            what = {'country': 'U.S. valve imports by partner country, HS10 (value, quantity)', 'state': 'U.S. valve imports by state of destination, HS6 (value, weight)',
                    'port': 'U.S. valve imports by port of entry, HS6 (value, weight)'}.get(k, k)
            add(S, f'census_api/trade_geo/{k}_*.json', what, 'Census International Trade API (key; download/census_geo_pull.py)', 'Monthly', '2013-01 to 2026-09',
                f'{len(fs)} files; {size(D + "census_api/trade_geo/" + k + "_*.json")}', 'downloaded, not used in tests yet')
    for code, nm in (('4237', 'hardware, plumbing and heating equipment'), ('4238', 'machinery, equipment and supplies')):
        f = D + f'census_api/mwts_{code}.json'
        if os.path.exists(f):
            add(S, rel(f), f'Monthly Wholesale Trade Survey, NAICS {code} ({nm}): sales and inventories', 'Census API (key)', 'Monthly', '1992 to 2026', size(f),
                'chain_tests.py' if code == '4237' else 'chain_tests.py (MRO check)')
    r = sorted(glob.glob(D + 'rotork/*.pdf'))
    if r:
        add(S, 'rotork/*.pdf (+ .txt)', 'Rotork plc results press releases (actuators; revenue by end-market division from 2020)', 'rotork.com financial reporting centre (Playwright)',
            'Half-yearly', f'{os.path.basename(r[0])[:4]} to {os.path.basename(r[-1])[:4]}', f'{len(r)} releases', 'checked; no orders by industry (dead end)')
    for f in sorted(glob.glob(D + 'fred_extra/*.csv')):
        sid = os.path.basename(f)[:-4]
        s = pd.read_csv(f, index_col=0, parse_dates=True).iloc[:, 0].dropna()
        add(S, rel(f), {'PCU324110324110': 'Producer price index: Petroleum refineries'}.get(sid, sid), f'FRED [{sid}](https://fred.stlouisfed.org/series/{sid})', 'Monthly',
            f'{s.index.min():%Y-%m} to {s.index.max():%Y-%m}', f'{len(s)} obs', 'chain_tests.py (refining margin proxy)')
    f = D + 'projects/ferc_approved_pipelines.tsv'
    if os.path.exists(f):
        add(S, rel(f), 'FERC approved major natural-gas pipeline projects (approval year, miles, MMcf/d, HP, filing/issued dates)', 'ferc.gov page tables (Playwright)',
            'Event (approval)', '1997 to 2026', '585 projects', 'ferc_pipelines.py -> chain_tests.py')


def new_rows():
    """Added 2026-11-23: fast supply-chain/macro series, project-pipeline data (BPS permits, EIA-860M vintages), probes that failed."""
    S1 = 'Fast supply-chain, FX, price and orders series (`fast/`, added 2026-11-23)'
    N = {'DTWEXBGS': 'Nominal Broad U.S. Dollar Index', 'DEXCHUS': 'China / U.S. foreign exchange rate (CNY per USD)', 'DEXINUS': 'India / U.S. foreign exchange rate',
         'DEXUSEU': 'U.S. / Euro foreign exchange rate', 'TSIFRGHT': 'Transportation Services Index: Freight', 'TSITTL': 'Transportation Services Index: Total',
         'PCU483111483111': 'PPI: Deep sea freight transportation', 'WPU101': 'PPI: Iron and steel', 'WPU10170301': 'PPI: Steel mill products (short series)',
         'WPU114902': 'PPI: Valves and fittings (excl. fluid power)', 'PCU332911332911': 'PPI: Industrial valve manufacturing', 'IR10': 'Import price index (all commodities)',
         'NEWORDER': 'Manufacturers New Orders: Nondefense Capital Goods ex Aircraft', 'AMTMNO': 'Manufacturers New Orders: Total Manufacturing', 'DGORDER': 'Manufacturers New Orders: Durable Goods',
         'CUSR0000SAC': 'CPI: Commodities', 'IPB50001N': 'Industrial Production: Total Index (NSA)', 'BOGMBASE': 'Monetary Base', 'WPSID61': 'PPI: Steel mill products',
         'PCUOMFGOMFG': 'PPI: Total manufacturing industries', 'RAILFRTCARLOADSD11': 'Rail freight carloads', 'FRGSHPUSM649NCIS': 'Cass Freight Index: Shipments',
         'IMPGS': 'Imports of Goods and Services (BEA, quarterly rate)', 'BOPGSTB': 'Trade Balance: Goods and Services', 'MANEMP': 'All Employees: Manufacturing', 'AMDMUO': 'Unfilled Orders: Durable Goods',
         'ANXAVS': 'Value of Shipments: Nondefense Capital Goods ex Aircraft', 'IPG334S': 'Industrial Production: Computer and electronic products', 'IPG3344S': 'Industrial Production: Semiconductors and electronic components',
         'IPG3341S': 'Industrial Production: Computers and peripheral equipment', 'IPG2211S': 'Industrial Production: Electric utilities', 'TLNRESCONS': 'Total Nonresidential Construction Spending',
         'TLPRVCONS': 'Total Private Construction Spending', 'PCOPPUSDM': 'Global price of Copper', 'PIORECRUSDM': 'Global price of Iron Ore', 'NASDAQCOM': 'NASDAQ Composite Index',
         'IPG333S': 'Industrial Production: Machinery', 'MCUMFN': 'Capacity Utilization: Manufacturing', 'BUSLOANS': 'Commercial and Industrial Loans', 'CPILFESL': 'CPI: Core (less food and energy)',
         'T10Y2Y': '10-Year minus 2-Year Treasury spread', 'VIXCLS': 'CBOE Volatility Index', 'PPIACO': 'PPI: All commodities', 'WPUSI012011': 'PPI: Steel mill products (alt)', 'WPU1017': 'PPI: Steel mill products (1017)',
         'DCOILWTICO': 'Crude Oil Prices: WTI (duplicate of fred/)'}
    used = {f: ', '.join(x for x in ('fcst/fastdrivers.py', 'fcst/eda_lags.py') if re.search(f, open(os.path.join(HERE, x)).read())) or 'downloaded, not used in tests' for f in N}
    for f in sorted(glob.glob(D + 'fast/*.csv')):
        sid = os.path.basename(f)[:-4]
        if sid == 'gscpi':
            continue
        try:
            d = pd.read_csv(f); idx = pd.to_datetime(d.iloc[:, 0]); fq = freq_of(idx)
            add(S1, f'fast/{sid}.csv', N.get(sid, sid), f'FRED [{sid}](https://fred.stlouisfed.org/series/{sid})', fq, per(idx, fq), f'{pd.to_numeric(d.iloc[:, 1], errors="coerce").notna().sum():,} obs', used.get(sid, 'downloaded, not used in tests'))
        except Exception as e:  # noqa: BLE001
            add(S1, f'fast/{sid}.csv', sid, 'FRED', '', 'unreadable', '', 'not used', str(e)[:60])
    g = pd.read_csv(D + 'fast/gscpi.csv', parse_dates=['Date']).dropna()
    add(S1, 'fast/gscpi.csv', 'NY Fed Global Supply Chain Pressure Index (from gscpi.xlsx, legacy .xls inside)', 'NY Fed (newyorkfed.org gscpi_data.xlsx)', 'Monthly', per(g.Date, 'Monthly'), f'{len(g)} obs',
        'fcst/fastdrivers.py, fcst/eda_lags.py', 'Release about 4 business days after month end')
    S2 = 'Project pipeline, permits and queue (added 2026-11-23)'
    b = safe(lambda: pd.read_csv(prep.O + 'proj_bps_state_monthly.csv', parse_dates=['date']))
    add(S2, 'census_bps/st*c.txt', 'Census Building Permits Survey: state, monthly, units and value by structure size (1, 2, 3-4, 5+ units)', 'census.gov/econ/bps/State (www2.census.gov)', 'Monthly',
        per(b.date, 'Monthly') if isinstance(b, pd.DataFrame) else '2010-01 to 2026-09', f'{len(glob.glob(D + "census_bps/st*c.txt"))} files, 51 states', 'fcst/projdrivers.py, fcst/eda_projects2.py',
        'Residential only; home-state permits, not nonresidential or data-center permits')
    vs = sorted(glob.glob(D + 'eia/eia860m_archive/*.xlsx')) + sorted(glob.glob(D + 'eia/eia860m_files/*.xlsx'))
    e = safe(lambda: pd.read_csv(prep.O + 'proj_eia860m_pipeline.csv', parse_dates=['vintage']))
    add(S2, 'eia/eia860m_archive/*.xlsx + eia/eia860m_files/*.xlsx', 'EIA-860M monthly generator inventory, vintage files; Planned sheet by stage (P, L, T approvals; U, V, TS construction), technology, state, MW',
        'eia.gov/electricity/data/eia860m (archive/xls)', 'Quarterly vintages 2015-2026 plus monthly 2026', f'{e.vintage.min():%Y-%m} to {e.vintage.max():%Y-%m} ({e.vintage.nunique()} vintages)' if isinstance(e, pd.DataFrame) else '',
        f'{len(vs)} files, {size(D + "eia/eia860m_archive/*.xlsx")} + {size(D + "eia/eia860m_files/*.xlsx")}', 'fcst/projdrivers.py, fcst/eda_projects2.py, fcst/backtest4.py',
        'Real-time: shows what was known at each vintage. 2017 June and September files are not valid xlsx and were skipped. Older vintages carry summer capacity, not nameplate')
    add(S2, 'interconnection/LBNL_Ix_Queue_Data_File_thru2025.xlsx', 'LBNL interconnection queue: 38,201 generation requests with request, agreement, in-service, withdrawal dates and MW', 'LBNL Queued Up',
        'Event dates (annual vintage)', '1995 to 2025-12', '38,201 projects', 'fcst/eda_projects.py, eda_projects2.py', 'Annual vintage, not real-time; generation only, no data-center load')
    add(S2, 'out/proj_bps_state_monthly.csv, out/proj_eia860m_pipeline.csv', 'Parsed caches of the BPS and EIA-860M series above (derived, rebuilt by fcst/projdrivers.py)', 'derived', '', '', '', 'fcst/eda_projects2.py, fcst/backtest4.py')
    S3 = 'Attempted and not usable (2026-11-23)'
    add(S3, 'UN Comtrade preview API (not stored)', 'China -> U.S. exports, HS 848180, monthly (mirror trade)', 'comtradeapi.un.org public preview', 'Monthly', '2023-06 and 2024-12 present; empty from about 2025-06', '', 'not usable', 'Lag of more than 12 months, cannot lead U.S. imports')
    add(S3, 'ercot.com large-load pages (not stored)', 'ERCOT large-load interconnection queue (data-center load requests)', 'ercot.com', '', 'not retrieved', '', 'not usable', 'HTTP 403 to curl and browser; not bypassed')
    add(S3, 'sam/ContractOpportunitiesFullCSV.csv', 'SAM.gov contract opportunities, full CSV (already on disk)', 'sam.gov', 'Snapshot', '2008-03 to 2026-11 (93% posted in 2026)', '73,362 notices', 'profiled only',
        'Active-notice snapshot with no history, so no lag analysis possible; 1,963 PSC 48xx notices')


fred_rows(); trade_rows(); census_api_rows(); eia_rows(); project_rows(); sec_rows(); chain_rows(); proc_rows(); doc_rows(); extra_rows(); new_rows()

COLS = ['Name', 'Frequency', 'Period', 'Seasonal adj.', 'Size / count', 'Source', 'File', 'Used by', 'Note']
out = [f'# Valve study: index of downloaded data\n',
       f'Generated {date.today():%Y-%m-%d} by `valve_eda/data_index.py` from the files under `data/public_data/`. '
       'Periods and frequencies are read from the data, not typed in. "Used by" names the script that reads the file. '
       'Download URLs and scripts are in `README.md`; files left out of the bundles are in `NOT_INCLUDED.md`.\n',
       '| Section | Files / series |', '|---|---|']
out += [f'| {s} | {len(r)} |' for s, r in ROWS.items()]
out.append('')
for s, rows in ROWS.items():
    out += [f'## {s}\n', '| ' + ' | '.join(COLS) + ' |', '|' + '---|' * len(COLS)]
    out += ['| ' + ' | '.join(str(c).replace('|', '/') for c in r) + ' |' for r in rows]
    out.append('')
open(os.path.join(HERE, 'DATA_INDEX.md'), 'w').write('\n'.join(out))
print('rows', sum(len(r) for r in ROWS.values()))
```

## dc_valves.py

```python
"""Part 4 of CAUSAL_TEST_PLAN.md: data-center construction -> chilled-water valve imports (units). Writes out/dc/."""
import json, os, warnings
import numpy as np, pandas as pd, statsmodels.api as sm
import prep
warnings.filterwarnings('ignore')
OUT = prep.O + 'dc/'; os.makedirs(OUT, exist_ok=True)
RNG = np.random.default_rng(11)
F = prep.load_fred()
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date'])
imp = t[t.flow == 'imports']
LINES = {'Butterfly iron+steel (units)': ['8481803030', '8481803075'], 'Electrical actuators (units)': ['8481809020', '8481809025'],
         'Faucets, control (units)': ['8481805060', '8481801030', '8481801020']}


def qsum(codes, col='qty'):
    s = imp[imp.hs10.isin(codes)].groupby('date')[col].sum().asfreq('MS')
    return s.resample('QS').sum(min_count=3)


def yoy4(q):
    s = q.rolling(4, min_periods=4).sum()
    return (np.log(s) - np.log(s.shift(4))) * 100


Q = {k: qsum(v) for k, v in LINES.items()}
dc_m = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True)['Data center']
dcq = dc_m.resample('QS').mean()
qm = lambda s: s.resample('QS').mean()
X = {'dc': (np.log(dcq) - np.log(dcq.shift(4))) * 100, 'wti': (np.log(qm(F['DCOILWTICO'])) - np.log(qm(F['DCOILWTICO']).shift(4))) * 100,
     'ip': (np.log(qm(F['INDPRO'])) - np.log(qm(F['INDPRO']).shift(4))) * 100}
Y = {k: yoy4(v) for k, v in Q.items()}
Y['Butterfly minus faucets'] = Y['Butterfly iron+steel (units)'] - Y['Faucets, control (units)']
Y['Actuators minus faucets'] = Y['Electrical actuators (units)'] - Y['Faucets, control (units)']
IX = pd.date_range('2013-01-01', '2026-12-01', freq='QS')


def surrogate(x):
    v = x.values - x.values.mean(); f = np.fft.rfft(v); ph = RNG.uniform(0, 2 * np.pi, len(f)); ph[0] = 0
    if len(v) % 2 == 0: ph[-1] = 0
    return pd.Series(np.fft.irfft(np.abs(f) * np.exp(1j * ph), n=len(v)) + x.values.mean(), index=x.index)


def corr(y, x, L, start):
    z = pd.concat([y, x.shift(L)], axis=1).dropna(); z = z[z.index >= start]
    return (np.corrcoef(z.iloc[:, 0], z.iloc[:, 1])[0, 1], len(z)) if len(z) >= 12 else (np.nan, len(z))


def calibrated(y, x, lags, NS=1000):
    def stat(xx):
        rr = [(corr(y, xx, L, '2021-07-01')[0], L) for L in lags]
        r, L = max(rr, key=lambda a: abs(np.nan_to_num(a[0])))
        return r, L, corr(y, xx, L, '2015-01-01')[0]
    r, L, rf = stat(x)
    xs_ = x.dropna()
    hits_rec = hits_joint = 0
    for _ in range(NS):
        rs, Ls, rfs = stat(surrogate(xs_))
        if abs(rs) >= abs(r):
            hits_rec += 1
            if np.sign(rfs) == np.sign(rs) and abs(rfs) >= abs(rf): hits_joint += 1
    return dict(r_recent=r, lag=L, r_full=rf, p_recent=(hits_rec + 1) / (NS + 1), p_joint=(hits_joint + 1) / (NS + 1))


rows = []
for yk in Y:
    res = calibrated(Y[yk], X['dc'], range(0, 7))
    # all-lag profile both directions (descriptive)
    prof = {L: corr(Y[yk], X['dc'], L, '2015-01-01')[0] for L in range(-6, 7)}
    # partial at chosen lag, controls WTI and IP (full and recent)
    pr = {}
    for nm, st in (('full', '2015-01-01'), ('recent', '2021-07-01')):
        z = pd.concat([Y[yk], X['dc'].shift(res['lag']), X['wti'].shift(res['lag']), X['ip']], axis=1, keys=['y', 'dc', 'wti', 'ip']).dropna()
        z = z[z.index >= st]
        m = sm.OLS(z.y, sm.add_constant(z[['dc', 'wti', 'ip']])).fit(cov_type='HAC', cov_kwds={'maxlags': 4})
        pr[nm] = (float(m.params.dc), float(m.pvalues.dc), int(len(z)))
    rows.append(dict(series=yk, **res, elasticity_full=pr['full'][0], p_partial_full=pr['full'][1], n_full=pr['full'][2],
                     elasticity_recent=pr['recent'][0], p_partial_recent=pr['recent'][1], n_recent=pr['recent'][2],
                     profile=json.dumps({k: round(v, 2) for k, v in prof.items() if not np.isnan(v)})))
D = pd.DataFrame(rows); D.to_csv(OUT + 'dc_tests.csv', index=False)
pd.set_option('display.width', 250); pd.set_option('display.max_colwidth', 200)
print(D.drop(columns='profile').round(3).to_string()); print(D[['series', 'profile']].to_string())
lv = pd.DataFrame({'Data center construction ($M SAAR, qtr mean)': dcq} | {k: v for k, v in Q.items()})
lv['2014-01-01':].to_csv(OUT + 'dc_levels_quarterly.csv')
print(lv['2019-01-01':].resample('YS').agg({c: ('mean' if c.startswith('Data') else 'sum') for c in lv.columns}).round(0).to_string())
```

## diag_failed_drivers.py

```python
"""Exploratory diagnosis (not pre-registered) of why expected drivers fail in drivers_by_category.py.
Writes out/drivers/diag_horizons.csv and diag_series.csv."""
import os, sys, warnings
warnings.filterwarnings('ignore')
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np, pandas as pd, statsmodels.api as sm
import drivers_by_category as d

PAIRS = [('Housing starts', 'Plumbing taps/faucets/trim'), ('Housing starts', 'Pressure-reducing'),
         ('Commercial construction', 'Plumbing taps/faucets/trim'), ('Office construction incl. data centers', 'Butterfly'),
         ('Power construction', 'Control & regulating'), ('Power construction', 'Safety & relief'), ('Power construction', 'Butterfly'),
         ('Public water & sewer construction', 'Gate'), ('Public water & sewer construction', 'Butterfly'),
         ('Rig count', 'Ball'), ('Refinery utilization (pts)', 'Safety & relief'), ('Manufacturing output', 'Solenoid'),
         ('Manufacturing output', 'Fluid power (hydraulic/pneumatic)'), ('Industrial production', 'Plug')]


def lp(y, x, xlog, h, span, lead=False):
    yy, xx = d.tr(y, True), d.tr(x, xlog)
    if lead:  # does demand (imports) lead the driver?  x(t+h)-x(t-1) on dy(t)
        yy, xx, xlog_ = xx, yy, True
    Y = yy.shift(-h) - yy.shift(1); dx = xx.diff()
    c = {'shock': dx}
    for j in range(1, d.P + 1): c[f'dy{j}'], c[f'dx{j}'] = yy.diff().shift(j), dx.shift(j)
    c['dip0'], c['dip1'] = d.dip, d.dip.shift(1)
    X = pd.DataFrame(c); X = X.join(pd.get_dummies(X.index.month, prefix='m', drop_first=True, dtype=float).set_index(X.index))
    z = pd.concat([Y.rename('Y'), X], axis=1).dropna(); z = z[(z.index >= span[0]) & (z.index <= span[1])]
    if len(z) < 30: return np.nan, np.nan, np.nan, len(z)
    z = z.loc[:, (z.std() > 0) | (z.columns == 'Y')].assign(const=1.0)
    r = sm.OLS(z.Y, z.drop(columns='Y')).fit(cov_type='HAC', cov_kwds={'maxlags': h + 1})
    return r.params['shock'], r.bse['shock'], r.pvalues['shock'], len(z)


def yoy_corr(y, x, xlog, k, span):
    a = d.tr(y, True).diff(12); b = d.tr(x, xlog).diff(12).shift(k)
    z = pd.concat([a, b], axis=1).dropna(); z = z[(z.index >= span[0]) & (z.index <= span[1])]
    return z.corr().iloc[0, 1], len(z)


rows = []
for dn, tn in PAIRS:
    x, xl, _ = d.DRIVERS[dn]; y = d.real[tn]
    for h in (3, 6, 12, 18, 24):
        for lead in (False, True):
            b, se, p, n = lp(y, x, xl, h, d.RECENT, lead)
            rows.append(dict(driver=dn, target=tn, h=h, direction='demand leads driver' if lead else 'driver leads demand',
                             beta=b, se=se, p=p, n=n, mde_80pct=2.8 * se))
    for k in (0, 6, 12, 18, 24):
        r_rec, n1 = yoy_corr(y, x, xl, k, ('2021-07-01', '2100-01-01'))
        r_all, n2 = yoy_corr(y, x, xl, k, ('2013-01-01', '2100-01-01'))
        rows.append(dict(driver=dn, target=tn, h=k, direction='12m-change corr, driver lag k', beta=r_rec, p=np.nan, n=n1, se=r_all))
H = pd.DataFrame(rows); H.to_csv(d.OUT + 'diag_horizons.csv', index=False)

# series properties: noise in monthly changes (AC1 of dlog; strongly negative = mostly noise) and signal share
S = []
for dn, (x, xl, _) in d.DRIVERS.items():
    dx = d.tr(x, xl).diff()['2021-07-01':]
    S.append(dict(series=dn, ac1_monthly_change=dx.autocorr(1), sd_monthly=dx.std(), sd_12m=d.tr(x, xl).diff(12)['2021-07-01':].std()))
for tn in d.CATS:
    dy = d.tr(d.real[tn], True).diff()['2021-07-01':]
    S.append(dict(series=tn + ' (imports)', ac1_monthly_change=dy.autocorr(1), sd_monthly=dy.std(), sd_12m=d.tr(d.real[tn], True).diff(12)['2021-07-01':].std()))
S = pd.DataFrame(S); S['noise_ratio'] = S.sd_monthly * np.sqrt(12) / S.sd_12m  # >>1 = monthly changes mostly reversing noise
S.to_csv(d.OUT + 'diag_series.csv', index=False)
pd.set_option('display.width', 250)
lp_ = H[H.direction != '12m-change corr, driver lag k']
print(lp_.pivot_table(index=['driver', 'target'], columns=['direction', 'h'], values='p').round(2).to_string())
print(lp_[lp_.direction == 'driver leads demand'].pivot_table(index=['driver', 'target'], columns='h', values='beta').round(2).to_string())
print(lp_[(lp_.h == 6) & (lp_.direction == 'driver leads demand')][['driver', 'target', 'beta', 'mde_80pct']].round(2).to_string())
c = H[H.direction == '12m-change corr, driver lag k']
print(c.pivot_table(index=['driver', 'target'], columns='h', values=['beta', 'se']).round(2).to_string())
print(S.round(2).to_string())
```

## distributor_books.py

```python
"""Extract MRC Global quarterly sales by sector, sales of the valve product line, and valve inventory from 10-Q / 10-K text.

Input: data/public_data/sec_text/MRC/*.htm (download/sec_filing_text.py).  Output: out/distributors/mrc_books.csv
Runs with system python3 (needs bs4 + lxml, which the XPU .venv lacks):  python3 valve_eda/distributor_books.py
Quarter values: 10-Q "Three Months Ended" current-period column; Q4 = 10-K annual minus the 9-month figure from the Q3 10-Q.
Sector taxonomy changed (Upstream/Midstream/Downstream to Gas Utilities/DIET/PTI); both are kept as reported.
"""
import csv
import glob
import os
import re
import warnings

from bs4 import BeautifulSoup, XMLParsedAsHTMLWarning

warnings.filterwarnings('ignore', category=XMLParsedAsHTMLWarning)
H = os.path.dirname(os.path.abspath(__file__))
SRC = os.path.join(H, '..', 'data', 'public_data', 'sec_text', 'MRC')
OUT = os.path.join(H, 'out', 'distributors')
os.makedirs(OUT, exist_ok=True)
SECTORS = ['Upstream', 'Midstream', 'Downstream and other industrials', 'Downstream',  # to 2019
           'Gas utilities', 'Downstream & industrial', 'Upstream production', 'Midstream pipeline',  # 2020-2022
           'Gas Utilities', 'DIET', 'PTI']  # 2023 on
SECTOR_KEY = {s.lower(): s for s in SECTORS}
# 2020-2022 relabel of downstream; same sector as DIET from 2023 (MRC 10-Q definitions)
SECTOR_KEY.update({'downstream, industrial & energy transition': 'DIET', 'downstream, industrial and energy transition': 'DIET',
                   'downstream & industrial': 'DIET', 'production & transmission infrastructure': 'PTI'})
# Known restatement break: the FY2024 10-K excludes MRC Canada (sold Q4 2024); the 9-month 2024 figures include it,
# so the derived 2024Q4 sector values understate Q4. Flagged in the output.
BREAKS = {'2024Q4': 'FY2024 10-K excludes divested Canada; 9M figures include it'}
VALVE = re.compile(r'^Valves, automation', re.I)


def num(s):
    s = s.replace('\xa0', '').replace('$', '').replace(',', '').replace('(', '-').strip()
    try:
        return float(s)
    except ValueError:
        return None


def tables(f):
    soup = BeautifulSoup(open(f, 'rb').read(), 'lxml')
    for tb in soup.find_all('table'):
        rows = [[c.get_text(' ', strip=True).replace('ï»¿', '') for c in tr.find_all(['td', 'th'])] for tr in tb.find_all('tr')]
        rows = [[c for c in r if c and c not in ('$', ')', '%')] for r in rows]
        yield [r for r in rows if r]


def first_numbers(row):
    return [v for v in (num(c) for c in row[1:]) if v is not None]


def sector_table(rows):
    """Current-period sales by sector from one table, or {} if the table fails its own total check.

    Geography layout (header has 'Total'): first block of rows is the current year; value = last number on the row.
    Percent layout: rows read [current, %, prior, %]; value = first number.
    Accepted only if the sectors sum to the table's first all-numeric (total) row within 1%.
    """
    geo = any('Total' in r for r in rows)
    out, total = {}, None
    for r in rows:
        lab = r[0].lower()
        if lab in SECTOR_KEY:
            if SECTOR_KEY[lab] in out:  # second year block (prior year) reached
                break
            v = [num(c) for c in r[1:]]
            v = [x for x in v if x is not None] + ([0.0] * sum(c == 'â€”' for c in r[1:]) if geo else [])
            vals = [num(c) if num(c) is not None else (0.0 if c == 'â€”' else None) for c in r[1:]]
            vals = [x for x in vals if x is not None]
            if not vals:
                return {}
            out[SECTOR_KEY[lab]] = vals[-1] if geo else vals[0]
        elif out and num(r[0]) is not None:  # total row (no label)
            nums = [num(c) for c in r if num(c) is not None]
            total = nums[-1] if geo else nums[0]
            break
    if not out or total is None or abs(sum(out.values()) - total) > 0.01 * total + 1:
        return {}
    return out


def prior_table(rows):
    """Prior-year column of a percent-layout sector table ([current, %, prior, %]); {} unless it passes its total check.
    Used for the 2020 filings, which restate 2019 under the new sector taxonomy."""
    if any('Total' in r for r in rows):
        return {}
    out, total = {}, None
    for r in rows:
        lab = r[0].lower()
        if lab in SECTOR_KEY:
            v = first_numbers(r)
            if len(v) < 3:
                return {}
            out[SECTOR_KEY[lab]] = v[2]
        elif out and num(r[0]) is not None:
            nums = [num(c) for c in r if num(c) is not None]
            total = nums[2] if len(nums) >= 3 else None
            break
    if not out or total is None or abs(sum(out.values()) - total) > 0.01 * total + 1:
        return {}
    return out


def parse(f):
    """Returns dict: period-type ('3m' | '9m' | '12m') -> {label: value} for sectors and valve sales, plus valve inventory."""
    res = {'sector_3m': {}, 'sector_ytd': {}, 'valve_3m': None, 'valve_ytd': None, 'valve_inv': None,
           'prior_3m': {}, 'prior_ytd': {}}
    is_k = f.endswith('10-K.htm')
    for rows in tables(f):
        txt = ' '.join(' '.join(r) for r in rows)
        if len(rows) > 40:
            continue
        # sector table in "value, % of total" layout: its total row reads [total, 100, prior total, 100]. This excludes the
        # U.S./Canada/International tables, whose first number is the U.S. value, not the total.
        if any(r[0].lower() in SECTOR_KEY for r in rows) and ('Months Ended' in txt or 'Year Ended' in txt):
            key = 'sector_3m' if ('Three Months' in txt and not is_k) else 'sector_ytd'
            if not res[key]:
                got = sector_table(rows)
                if got:
                    res[key] = got
            pkey = 'prior_3m' if key == 'sector_3m' else 'prior_ytd'
            if not res[pkey]:
                res[pkey] = prior_table(rows)
        # product-line sales: valve row; for 10-Q the table has 3m then year-to-date columns
        if re.search(r'Line pipe', txt, re.I) and not re.search(r'inventor', txt, re.I) and any(VALVE.match(r[0]) for r in rows) and res['valve_3m'] is None and res['valve_ytd'] is None:
            for r in rows:
                if VALVE.match(r[0]):
                    v = first_numbers(r)
                    if is_k:
                        res['valve_ytd'] = v[0] if v else None
                    elif len(v) >= 4:
                        res['valve_3m'], res['valve_ytd'] = v[0], v[2]
                    elif v:
                        res['valve_3m'] = v[0]
        if 'Finished goods inventory' in txt and res['valve_inv'] is None:
            for r in rows:
                if VALVE.match(r[0]):
                    v = first_numbers(r)
                    res['valve_inv'] = v[0] if v else None
    return res


def qtr(date, form):
    """Filing date -> fiscal quarter reported (calendar-year company)."""
    y, m = int(date[:4]), int(date[5:7])
    if form == '10-K':
        return f'{y - 1}Q4'
    return f'{y}Q{ {4: 1, 5: 1, 7: 2, 8: 2, 10: 3, 11: 3}.get(m, 0) }'


rows, ytd9 = [], {}
for f in sorted(glob.glob(os.path.join(SRC, '*.htm'))):
    base = os.path.basename(f)
    date, form = base[:10], base[11:].replace('.htm', '')
    q = qtr(date, form)
    p = parse(f)
    if form == '10-Q':
        if q.endswith('Q3'):
            ytd9[q[:4]] = p
        rows.append(dict(quarter=q, source=base, **{f'sales_{k}': v for k, v in p['sector_3m'].items()},
                         valve_sales=p['valve_3m'], valve_inventory=p['valve_inv']))
    else:
        y = q[:4]
        nine = ytd9.get(y)
        d = dict(quarter=q, source=base, valve_inventory=p['valve_inv'])
        if nine:
            for k, v in p['sector_ytd'].items():
                if k in nine['sector_ytd']:
                    d[f'sales_{k}'] = round(v - nine['sector_ytd'][k], 1)
            if p['valve_ytd'] is not None and nine['valve_ytd'] is not None:
                d['valve_sales'] = round(p['valve_ytd'] - nine['valve_ytd'], 1)
        rows.append(d)

# 2019 restated under the 2020 taxonomy: prior-year columns of the 2020 10-Qs (Q1-Q3) and Q4 = FY2019 (2020 10-K prior column)
# minus 9M 2019 (Q3 2020 10-Q prior year-to-date column). Only fills sectors the 2019 filings do not already report.
NEW = {'Gas Utilities', 'DIET', 'Upstream production', 'Midstream pipeline'}
by_q = {r['quarter']: r for r in rows}
restated = {}
for f in sorted(glob.glob(os.path.join(SRC, '2020-*.htm')) + sorted(glob.glob(os.path.join(SRC, '2021-0[1-3]-*10-K.htm')))):
    base = os.path.basename(f)
    form = base[11:].replace('.htm', '')
    p = parse(f)
    q = qtr(base[:10], form)
    if form == '10-Q':
        restated[f'2019{q[4:]}'] = p['prior_3m']
        if q.endswith('Q3'):
            restated['9M'] = p['prior_ytd']
    else:
        restated['FY'] = p['prior_ytd']
if restated.get('FY') and restated.get('9M'):
    restated['2019Q4'] = {k: round(v - restated['9M'][k], 1) for k, v in restated['FY'].items() if k in restated['9M']}
for q in ('2019Q1', '2019Q2', '2019Q3', '2019Q4'):
    for k, v in restated.get(q, {}).items():
        if k in NEW and q in by_q:
            by_q[q][f'sales_{k}'] = v
            by_q[q]['note'] = 'new-taxonomy sectors restated in 2020 filings'
for r in rows:
    r['note'] = r.get('note') or BREAKS.get(r['quarter'], '')
    # PTI = upstream production + midstream pipeline (checked: 2022Q2 178 + 97 = 275, the PTI prior-year value in the 2023Q2 10-Q)
    if 'sales_PTI' not in r and 'sales_Upstream production' in r and 'sales_Midstream pipeline' in r:
        r['sales_PTI'] = r['sales_Upstream production'] + r['sales_Midstream pipeline']
labels = list(dict.fromkeys(SECTOR_KEY.values()))
cols = ['quarter', 'source'] + [f'sales_{s}' for s in labels] + ['valve_sales', 'valve_inventory', 'note']
with open(os.path.join(OUT, 'mrc_books.csv'), 'w', newline='') as fh:
    w = csv.DictWriter(fh, fieldnames=cols)
    w.writeheader()
    for r in sorted(rows, key=lambda r: r['quarter']):
        w.writerow({c: r.get(c, '') for c in cols})
print(open(os.path.join(OUT, 'mrc_books.csv')).read())
```

## drivers_by_category.py

```python
"""Part 2 of CAUSAL_TEST_PLAN.md: demand drivers by valve category, recent window 2021-07..latest.

Writes out/drivers/drivers_all.csv, drivers_established.csv, drivers_data.json and DRIVERS_REPORT.md.
Run: .venv/bin/python valve_eda/drivers_by_category.py   (about 30 s)
"""
import json
import os

import numpy as np
import pandas as pd
import statsmodels.api as sm
from statsmodels.stats.multitest import multipletests

import prep

HERE = os.path.dirname(os.path.abspath(__file__))
OUT = prep.O + 'drivers/'
os.makedirs(OUT, exist_ok=True)
RECENT = ('2021-07-01', '2100-01-01')
EARLY = ('2013-01-01', '2019-12-31')
H, P = 6, 3

F = prep.load_fred()
EIA = prep.load_eia()
cat = pd.read_csv(prep.O + 'category_monthly.csv', header=[0, 1], index_col=0, skiprows=[2])
cat.index = pd.to_datetime(cat.index)
real = cat['imports_real2017']
rigs, _ = prep.rigs_spliced(EIA['Rotary rigs, oil+gas (count)'], prep.load_baker_weekly())
m = lambda s: s.resample('MS').mean()

# name -> (series, log?, industry group)
DRIVERS = {
    'WTI oil price': (m(F['DCOILWTICO']), True, 'Oil & gas'),
    'Henry Hub gas price': (F['MHHNGSP'], True, 'Oil & gas'),
    'Rig count': (rigs, True, 'Oil & gas'),
    'Crude oil production': (EIA['Crude oil field production (kb/d)'], True, 'Oil & gas'),
    'Dry gas production': (EIA['Dry gas production (MMcf)'], True, 'Oil & gas'),
    'LNG exports': (EIA['LNG exports (MMcf)'], True, 'Oil & gas'),
    'Refinery utilization (pts)': (EIA['Refinery utilization (%)'], False, 'Refining & chemicals'),
    'Chemical capacity utilization (pts)': (F['CAPUTLG325S'], False, 'Refining & chemicals'),
    'Power construction': (F['PBPWRCONS'], True, 'Construction'),
    'Office construction incl. data centers': (F['TLOFCONS'], True, 'Construction'),
    'Commercial construction': (F['TLCOMCONS'], True, 'Construction'),
    'Manufacturing construction': (F['TLMFGCONS'], True, 'Construction'),
    'Public water & sewer construction': (F['PBWSCONS'], True, 'Construction'),
    'Housing starts': (F['HOUST'], True, 'Construction'),
    'Industrial production': (F['INDPRO'], True, 'Industry'),
    'Manufacturing output': (F['IPMAN'], True, 'Industry'),
    'Steel mill products PPI': (F['WPU1017'], True, 'Cost & finance'),
    '10-year Treasury yield (pts)': (m(F['DGS10']), False, 'Cost & finance'),
}
CATS = [c for c in real.columns if c != 'Parts']
TARGETS = {f'{c} (real imports)': real[c] for c in CATS}
TARGETS['Domestic valve output (IPG3329S)'] = F['IPG3329S']
TARGETS['Parts (real imports, not demand)'] = real['Parts']
USE = {  # main end uses, for reading the tables (from the pipelines file and chapters)
    'Ball': 'O&G, midstream, LNG, chemicals', 'Gate': 'O&G, water works, refining', 'Check': 'O&G, water, power', 'Plug': 'Gas distribution, O&G',
    'Globe': 'Refining, power (steam)', 'Safety & relief': 'Refining, chemicals, power', 'Butterfly': 'Water, HVAC/data centers, power',
    'Control & regulating': 'Process industries, power', 'Pressure-reducing': 'Buildings, water, gas', 'Solenoid': 'Machinery, HVAC',
    'Fluid power (hydraulic/pneumatic)': 'Machinery, mobile equipment', 'Other valves (NESOI)': 'Mixed',
    'Plumbing taps/faucets/trim': 'Residential & commercial buildings'}

dip = (np.log(F['INDPRO']) * 100).diff()


def tr(s, lg):
    s = s.asfreq('MS') if s.index.freq is None else s
    return np.log(s.where(s > 0)) * 100 if lg else s


def lp(y, x, xlog, span, ctrl_ip=True, asym=False, ylog=True):
    yy, xx = tr(y, ylog), tr(x, xlog)
    Y = yy.shift(-H) - yy.shift(1)
    dx = xx.diff()
    cols = {}
    if asym:
        cols['up'], cols['down'] = dx.clip(lower=0), dx.clip(upper=0)
    else:
        cols['shock'] = dx
    for j in range(1, P + 1):
        cols[f'dy{j}'], cols[f'dx{j}'] = yy.diff().shift(j), dx.shift(j)
    if ctrl_ip:
        cols['dip0'], cols['dip1'] = dip, dip.shift(1)
    X = pd.DataFrame(cols)
    X = X.join(pd.get_dummies(X.index.month, prefix='m', drop_first=True, dtype=float).set_index(X.index))
    d = pd.concat([Y.rename('Y'), X], axis=1).dropna()
    d = d[(d.index >= span[0]) & (d.index <= span[1])]
    if len(d) < 36:
        return None
    d = d.loc[:, (d.std() > 0) | (d.columns == 'Y')].assign(const=1.0)
    r = sm.OLS(d.Y, d.drop(columns='Y')).fit(cov_type='HAC', cov_kwds={'maxlags': H + 1})
    if asym:
        return dict(b_up=r.params.get('up'), p_up=r.pvalues.get('up'), b_down=r.params.get('down'), p_down=r.pvalues.get('down'))
    return dict(b=float(r.params['shock']), se=float(r.bse['shock']), p=float(r.pvalues['shock']), n=int(len(d)),
                start=d.index.min().strftime('%Y-%m'), end=d.index.max().strftime('%Y-%m'))


rows = []
for tn, ys in TARGETS.items():
    for dn, (xs, xlog, grp) in DRIVERS.items():
        ci = dn not in ('Industrial production', 'Manufacturing output')
        rec = lp(ys, xs, xlog, RECENT, ci)
        if rec is None:
            continue
        ear = lp(ys, xs, xlog, EARLY, ci) or {}
        rev = lp(xs, ys, True, RECENT, ci, ylog=xlog) or {}
        asy = lp(ys, xs, xlog, RECENT, ci, asym=True) or {}
        xt = tr(xs, xlog).dropna()
        chg12 = float(xt.iloc[-1] - xt.iloc[-13]) if len(xt) > 13 else np.nan
        rows.append(dict(target=tn, driver=dn, group=grp, beta=rec['b'], se=rec['se'], p=rec['p'], n=rec['n'], window=f"{rec['start']}..{rec['end']}",
                         beta_2013_19=ear.get('b'), p_2013_19=ear.get('p'), rev_t=(rev['b'] / rev['se']) if rev else np.nan, rev_p=rev.get('p', np.nan),
                         beta_up=asy.get('b_up'), p_up=asy.get('p_up'), beta_down=asy.get('b_down'), p_down=asy.get('p_down'),
                         driver_chg12=chg12, driver_last=xt.index[-1].strftime('%Y-%m')))
A = pd.DataFrame(rows)
dem = ~A.target.str.startswith('Parts')
A['q'] = np.nan
A.loc[dem, 'q'] = multipletests(A.loc[dem, 'p'], method='fdr_bh')[1]
A['t'] = A.beta / A.se
A['a_recent'] = A.q < 0.05
A['b_early_same_sign'] = np.sign(A.beta_2013_19) == np.sign(A.beta)
A['c_direction'] = (A.rev_t.abs() < A.t.abs()) | (A.rev_p >= 0.05)
A['grade'] = np.where(A.a_recent & A.b_early_same_sign & A.c_direction, 'Established', np.where(A.a_recent, 'Recent only', 'Not established'))
A['push_6m_pct'] = A.beta * A.driver_chg12  # rough: beta per 1% (or 1 pt) x last-12-month driver change
A['direction'] = np.where(A.beta > 0, 'moves with driver', 'moves against driver')
A['currently'] = np.where(A.push_6m_pct > 0, 'pushing up', 'pushing down')
A.to_csv(OUT + 'drivers_all.csv', index=False)
E = A[A.grade != 'Not established'].sort_values(['target', 'q'])
E.to_csv(OUT + 'drivers_established.csv', index=False)
print(A.grade.value_counts())
print(E[['target', 'driver', 'beta', 'q', 'beta_2013_19', 'grade', 'push_6m_pct']].round(3).to_string())

# null benchmark: share of tests expected to pass by chance = 5% of q-threshold; report count and count of established
R = dict(n_tests=int(dem.sum()), n_recent=int((A.a_recent & dem).sum()), n_est=int(((A.grade == 'Established') & dem).sum()),
         rows=json.loads(A.to_json(orient='records')), recent=RECENT[0][:7], h=H, p=P)
json.dump(R, open(OUT + 'drivers_data.json', 'w'), indent=1, default=str)
```

## drivers_robustness.py

```python
"""Post-hoc robustness of the drivers that pass in drivers_by_category.py (import-factor control, drop 2022, stop at 2025-09).
Writes out/drivers/robustness_posthoc.csv. Run after drivers_by_category.py."""
import sys; import os; sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import warnings; warnings.filterwarnings('ignore')
import numpy as np, pandas as pd, statsmodels.api as sm
import drivers_by_category as d
A=pd.read_csv(d.OUT + 'drivers_all.csv'); S=A[A.grade!='Not established']
basket=d.real[['Plumbing taps/faucets/trim','Fluid power (hydraulic/pneumatic)','Solenoid']].sum(axis=1)
def lpx(y,x,xlog,span,extra=None,drop=None):
    yy,xx=d.tr(y,True),d.tr(x,xlog); Y=yy.shift(-d.H)-yy.shift(1); dx=xx.diff()
    c={'shock':dx}
    for j in range(1,d.P+1): c[f'dy{j}'],c[f'dx{j}']=yy.diff().shift(j),dx.shift(j)
    c['dip0'],c['dip1']=d.dip,d.dip.shift(1)
    if extra is not None:
        e=np.log(extra)*100
        for j in range(0,3): c[f'e{j}']=e.diff().shift(j)
    X=pd.DataFrame(c); X=X.join(pd.get_dummies(X.index.month,prefix='m',drop_first=True,dtype=float).set_index(X.index))
    z=pd.concat([Y.rename('Y'),X],axis=1).dropna(); z=z[(z.index>=span[0])&(z.index<=span[1])]
    if drop: z=z[~((z.index>=drop[0])&(z.index<=drop[1]))]
    z=z.loc[:,(z.std()>0)|(z.columns=='Y')].assign(const=1.0)
    r=sm.OLS(z.Y,z.drop(columns='Y')).fit(cov_type='HAC',cov_kwds={'maxlags':d.H+1}); return r.params['shock'],r.pvalues['shock']
out=[]
for _,r in S.iterrows():
    y=d.TARGETS[r.target]; x,xl,_=d.DRIVERS[r.driver]
    b1,p1=lpx(y,x,xl,d.RECENT,extra=basket if 'real imports' in r.target and not r.target.startswith(('Plumbing','Fluid','Solenoid')) else None)
    b2,p2=lpx(y,x,xl,d.RECENT,drop=('2022-01-01','2022-12-31'))
    b3,p3=lpx(y,x,xl,(d.RECENT[0],'2025-09-30'))
    out.append(dict(target=r.target,driver=r.driver,grade=r.grade,beta=r.beta,p=r.p,b_importfactor=b1,p_importfactor=p1,b_no2022=b2,p_no2022=p2,b_to2025_09=b3,p_to2025_09=p3))
o=pd.DataFrame(out); o.to_csv(d.OUT + 'robustness_posthoc.csv',index=False); print(o.round(3).to_string())
```

## eda.py

```python
"""U.S. valve demand EDA: category demand, domestic benchmarks, demand drivers, trend horizons.

Method notes (also rendered into the report):
* Trade demand by valve category = Census monthly imports for consumption (CON_VAL_MO) and domestic
  exports (ALL_VAL_MO) by HTS/Schedule-B 10-digit line under heading 8481, mapped to categories from the
  official short descriptions. Real values deflate imports by the BLS import price index for NAICS 33291
  (IZ33291) and exports by the export price index (IY33291), both rebased to 2017=100.
* Driver tests use 12-month log changes of 3-month sums (seasonality removed by the annual difference,
  noise damped by the 3-month window). Rates/percent series use 12-month differences instead of logs.
  For lag k = 0..12 months (driver leading), r = corr(dY_t, dX_{t-k}). Significance: OLS slope of the
  standardized series with Newey-West HAC errors (maxlags 15, covering the 14-month overlap of the
  transform). All p-values across categories x drivers x lags are adjusted together by Benjamini-Hochberg.
  The partial r controls for the common manufacturing cycle (12-month log change of IPMAN at the same lag).
  Stability: same sign in 2011-2018 and 2019-latest subsamples, and |r| kept when the COVID window
  (2020-03..2021-12) is removed.
* Trend horizons: short = latest 3 months vs same 3 months a year earlier; medium = latest 12 months vs
  prior 12 months; long = log-linear trend growth over the last 10 complete years with a 95% HAC interval.
"""
import json
import os
import re
import sys
import warnings

import numpy as np
import pandas as pd
import statsmodels.api as sm
from statsmodels.stats.multitest import multipletests

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import prep  # noqa: E402

warnings.filterwarnings('ignore')
D, O = prep.D, prep.O
TR = D + 'census_api/trade/'

# ----------------------------------------------------------------------------- trade
CATS = ['Pressure-reducing', 'Fluid power (hydraulic/pneumatic)', 'Check', 'Safety & relief', 'Ball',
        'Gate', 'Globe', 'Butterfly', 'Plug', 'Solenoid', 'Control & regulating', 'Plumbing taps/faucets/trim',
        'Other valves (NESOI)', 'Parts']


def classify_hs(code, desc):
    h6 = code[:6]
    d = (desc or '').upper()
    if h6 == '848110':
        return 'Pressure-reducing'
    if h6 == '848120':
        return 'Fluid power (hydraulic/pneumatic)'
    if h6 == '848130':
        return 'Check'
    if h6 == '848140':
        return 'Safety & relief'
    if h6 == '848190':
        return 'Parts'
    # 848180: type is named in the description
    rules = [(r'SOLENOID', 'Solenoid'), (r'BUTTERFLY|BTRFLY', 'Butterfly'), (r'\bBALL\b|BALL VAL|BALL TYPE', 'Ball'),
             (r'\bGATE\b', 'Gate'), (r'\bGLOBE\b', 'Globe'), (r'\bPLUG\b', 'Plug'),
             (r'REGULAT|PROPORTION|THERMOST|THERMO|CONTROL|ACTUAT|SELF-OPERAT|SELF OPERAT', 'Control & regulating'),
             (r'FAUCET|BALLCOCK|SUPPLY STOP', 'Plumbing taps/faucets/trim')]
    for pat, cat in rules:
        if re.search(pat, d):
            return cat
    return 'Other valves (NESOI)'


def load_trade():
    rows = []
    for flow, cv, val, q in (('imports', 'I_COMMODITY', 'CON_VAL_MO', 'CON_QY1_MO'), ('exports', 'E_COMMODITY', 'ALL_VAL_MO', 'QTY_1_MO')):
        if not os.path.exists(f'{TR}{flow}_codes.json'):
            print('WARNING: no code list for', flow); continue
        codes = json.load(open(f'{TR}{flow}_codes.json'))
        for c, desc in codes.items():
            f = f'{TR}{flow}/{c}.json'
            if not os.path.exists(f):
                continue
            d = json.load(open(f))
            if not d:
                continue
            h = d[0]
            for r in d[1:]:
                rr = dict(zip(h, r))
                rows.append(dict(flow=flow, hs10=c, desc=desc, date=pd.Timestamp(rr['time'] + '-01'),
                                 value=float(rr[val] or 0), qty=float(rr.get(q) or 0), unit=rr.get('UNIT_QY1'),
                                 duty=float(rr.get('CAL_DUT_MO') or 0)))
    df = pd.DataFrame(rows)
    df['category'] = [classify_hs(c, d) for c, d in zip(df.hs10, df.desc)]
    return df


# ----------------------------------------------------------------------------- helpers
def rebase(s, year=2017):
    return s / s[s.index.year == year].mean() * 100


def monthly(s):
    return s.resample('MS').mean()


def yoy_transform(s, kind='log'):
    """12-month change of the 3-month sum (log) or of the 3-month mean (diff)."""
    s = s.asfreq('MS')
    if kind == 'log':
        s3 = s.rolling(3).sum()
        return np.log(s3.where(s3 > 0)).diff(12)
    s3 = s.rolling(3).mean()
    return s3.diff(12)


def hac_corr(y, x, maxlags=15):
    df = pd.concat([y, x], axis=1).dropna()
    if len(df) < 36:
        return np.nan, np.nan, len(df)
    z = (df - df.mean()) / df.std()
    m = sm.OLS(z.iloc[:, 0], sm.add_constant(z.iloc[:, 1])).fit(cov_type='HAC', cov_kwds={'maxlags': maxlags})
    return float(np.corrcoef(df.iloc[:, 0], df.iloc[:, 1])[0, 1]), float(m.pvalues.iloc[1]), len(df)


def partial_r(y, x, c):
    df = pd.concat([y, x, c], axis=1).dropna()
    if len(df) < 36:
        return np.nan
    ry = sm.OLS(df.iloc[:, 0], sm.add_constant(df.iloc[:, 2])).fit().resid
    rx = sm.OLS(df.iloc[:, 1], sm.add_constant(df.iloc[:, 2])).fit().resid
    return float(np.corrcoef(ry, rx)[0, 1])


def horizons(s, kind='log', how='sum'):
    """Short / medium / long horizon change for a monthly series."""
    s = s.dropna().asfreq('MS')
    last = s.last_valid_index()
    out = dict(last=str(last.date()) if last is not None else None)
    agg = (lambda v: v.sum()) if how == 'sum' else (lambda v: v.mean())
    w3, w3p = s[last - pd.DateOffset(months=2):last], s[last - pd.DateOffset(months=14):last - pd.DateOffset(months=12)]
    w12, w12p = s[last - pd.DateOffset(months=11):last], s[last - pd.DateOffset(months=23):last - pd.DateOffset(months=12)]
    if kind == 'log':
        out['short'] = (agg(w3) / agg(w3p) - 1) * 100 if len(w3p) == 3 else np.nan
        out['medium'] = (agg(w12) / agg(w12p) - 1) * 100 if len(w12p) == 12 else np.nan
    else:
        out['short'] = w3.mean() - w3p.mean() if len(w3p) == 3 else np.nan
        out['medium'] = w12.mean() - w12p.mean() if len(w12p) == 12 else np.nan
    # long: last 10 complete calendar years, annual aggregate, log-linear trend
    yrs = s.groupby(s.index.year).agg(['count', 'sum', 'mean'])
    yrs = yrs[yrs['count'] == 12]
    yrs = yrs.iloc[-10:]
    a = yrs['sum'] if how == 'sum' else yrs['mean']
    if len(a) >= 6 and (a > 0).all():
        if kind == 'log':
            m = sm.OLS(np.log(a.values), sm.add_constant(np.arange(len(a)))).fit(cov_type='HAC', cov_kwds={'maxlags': 2})
            b, se = m.params[1], m.bse[1]
            out['long'] = (np.exp(b) - 1) * 100
            out['long_lo'], out['long_hi'] = (np.exp(b - 1.96 * se) - 1) * 100, (np.exp(b + 1.96 * se) - 1) * 100
        else:
            m = sm.OLS(a.values, sm.add_constant(np.arange(len(a)))).fit(cov_type='HAC', cov_kwds={'maxlags': 2})
            b, se = m.params[1], m.bse[1]
            out['long'], out['long_lo'], out['long_hi'] = b, b - 1.96 * se, b + 1.96 * se
        out['long_span'] = f'{a.index[0]}-{a.index[-1]}'
    # noise band for short/medium: historical sd of the same statistic
    if kind == 'log':
        h3 = (s.rolling(3).sum() / s.rolling(3).sum().shift(12) - 1) * 100
        h12 = (s.rolling(12).sum() / s.rolling(12).sum().shift(12) - 1) * 100
    else:
        h3 = s.rolling(3).mean().diff(12)
        h12 = s.rolling(12).mean().diff(12)
    cut = last - pd.DateOffset(years=10)
    out['short_sd'], out['medium_sd'] = float(h3[cut:].std()), float(h12[cut:].std())
    return out


def direction(v, lo=None, hi=None, sd=None):
    if v is None or (isinstance(v, float) and np.isnan(v)):
        return 'n/a'
    if lo is not None and hi is not None:
        return 'up' if lo > 0 else 'down' if hi < 0 else 'flat (CI spans 0)'
    if sd:
        if abs(v) < 0.25 * sd:
            return 'flat'
    return 'up' if v > 0 else 'down'


# ----------------------------------------------------------------------------- drivers
DRIVERS = [  # (key, label, group, kind)
    ('TLMFGCONS', 'Construction spending: manufacturing', 'Construction', 'log'),
    ('TLWSCONS', 'Construction spending: water supply', 'Construction', 'log'),
    ('TLSWDCON', 'Construction spending: sewage & waste disposal', 'Construction', 'log'),
    ('TLPWRCON', 'Construction spending: power', 'Construction', 'log'),
    ('TLCOMCONS', 'Construction spending: commercial', 'Construction', 'log'),
    ('TLHLTHCONS', 'Construction spending: health care', 'Construction', 'log'),
    ('TLOFCONS', 'Construction spending: office', 'Construction', 'log'),
    ('TLNRESCONS', 'Construction spending: nonresidential total', 'Construction', 'log'),
    ('TLPBLCONS', 'Construction spending: public total', 'Construction', 'log'),
    ('TTLCONS', 'Construction spending: total', 'Construction', 'log'),
    ('HOUST', 'Housing starts', 'Construction', 'log'),
    ('PERMIT', 'Building permits (housing)', 'Construction', 'log'),
    ('INDPRO', 'Industrial production: total', 'Industry', 'log'),
    ('IPMAN', 'Industrial production: manufacturing', 'Industry', 'log'),
    ('IPG325S', 'Industrial production: chemicals', 'Industry', 'log'),
    ('IPG324S', 'Industrial production: petroleum & coal products', 'Industry', 'log'),
    ('IPG211S', 'Industrial production: oil & gas extraction', 'Industry', 'log'),
    ('IPG333S', 'Industrial production: machinery', 'Industry', 'log'),
    ('TCU', 'Capacity utilization: total (pp)', 'Industry', 'diff'),
    ('CAPUTLG325S', 'Capacity utilization: chemicals (pp)', 'Industry', 'diff'),
    ('AMTMNO', 'Manufacturers new orders: total', 'Orders', 'log'),
    ('A33DNO', 'New orders: mining, oil & gas field machinery', 'Orders', 'log'),
    ('A33SVS', 'Shipments: machinery', 'Orders', 'log'),
    ('EIA:Rotary rigs, oil+gas (count)', 'Rotary rig count (oil+gas)', 'Energy', 'log'),
    ('EIA:Crude oil field production (kb/d)', 'Crude oil production', 'Energy', 'log'),
    ('EIA:Dry gas production (MMcf)', 'Dry natural gas production', 'Energy', 'log'),
    ('EIA:LNG exports (MMcf)', 'LNG exports', 'Energy', 'log'),
    ('EIA:Refinery utilization (%)', 'Refinery utilization (pp)', 'Energy', 'diff'),
    ('DCOILWTICO', 'WTI crude price', 'Energy', 'log'),
    ('MHHNGSP', 'Henry Hub gas price', 'Energy', 'log'),
    ('DGS10', '10-year Treasury yield (pp)', 'Rates & costs', 'diff'),
    ('FEDFUNDS', 'Fed funds rate (pp)', 'Rates & costs', 'diff'),
    ('WPU1017', 'PPI steel mill products', 'Rates & costs', 'log'),
    ('WPU102502', 'PPI copper & brass mill shapes', 'Rates & costs', 'log'),
    # project / expansion activity (Census C30 private construction by plant type; EIA pipeline projects; EPA WIFIA)
    ('PROJ:Data center', 'Construction: data centers (private)', 'Projects & expansions', 'log'),
    ('PROJ:Chemical plants', 'Construction: chemical plants', 'Projects & expansions', 'log'),
    ('PROJ:Computer/electronic/electrical plants (fabs)', 'Construction: computer/electronic/electrical plants (fabs)', 'Projects & expansions', 'log'),
    ('PROJ:Food/beverage plants', 'Construction: food/beverage plants', 'Projects & expansions', 'log'),
    ('PROJ:Plastic/rubber plants', 'Construction: plastic/rubber plants', 'Projects & expansions', 'log'),
    ('PROJ:Transportation equipment plants', 'Construction: transportation-equipment plants', 'Projects & expansions', 'log'),
    ('PROJ:Power incl. gas & oil (private)', 'Construction: private power incl. gas & oil', 'Projects & expansions', 'log'),
    ('PROJ:Gas pipeline cost entering service next 12m ($M)', 'Gas pipeline projects: cost entering service next 12m', 'Projects & expansions', 'log'),
    ('PROJ:Gas pipeline miles entering service next 12m', 'Gas pipeline projects: miles entering service next 12m', 'Projects & expansions', 'log'),
    ('PROJ:WIFIA loans closed, trailing 12m ($M)', 'EPA WIFIA water loans closed, trailing 12m', 'Projects & expansions', 'log'),
]


# expected sign of a driver's effect on valve demand (+1 / -1); None = no clear prior (prices, rates)
PRIOR = {k: (None if g == 'Rates & costs' or k in ('DCOILWTICO', 'MHHNGSP') else 1) for k, _, g, _ in DRIVERS}
PRIOR['DCOILWTICO'] = 1  # oil price -> upstream/midstream capex (standard industry view)
PRIOR['MHHNGSP'] = None


def classify_link(b, src):
    if not b['robust']:
        return 'not robust'
    p = PRIOR.get(src)
    if p is not None and np.sign(b['r']) != p:
        return 'counter-intuitive sign (cycle-phase artifact likely; not interpreted)'
    if src in ('IPMAN', 'INDPRO') or (not np.isnan(b['partial_r']) and abs(b['partial_r']) < 0.3):
        return 'cyclical (shared with manufacturing cycle)'
    return 'specific' if p is not None else 'specific (no sign prior)'


def project_series():
    """Monthly project/expansion drivers keyed like 'PROJ:<name>' minus the prefix, plus raw tables."""
    out = dict(prep.load_c30_private())
    gp = prep.load_gas_pipeline_projects()
    out.update(prep.pipeline_forward_series(gp))
    w = prep.load_wifia_closed()
    m = w.dropna(subset=['close']).assign(m=lambda d: d.close.dt.to_period('M').dt.to_timestamp()).groupby('m').loan_m.sum()
    m = m.reindex(pd.date_range('2017-01-01', m.index.max(), freq='MS'), fill_value=0.0)
    out['WIFIA loans closed, trailing 12m ($M)'] = m.rolling(12).sum().dropna()
    return out, dict(pipelines=gp, wifia=w)


def driver_series(fred, eia, proj=None):
    out = {}
    proj = proj or {}
    for key, label, group, kind in DRIVERS:
        s = eia.get(key[4:]) if key.startswith('EIA:') else proj.get(key[5:]) if key.startswith('PROJ:') else fred.get(key)
        if s is None:
            print('missing driver', key)
            continue
        fr = prep.freq_of(s)
        s = prep.monthly_complete(s) if fr == 'D' else monthly(s) if fr == 'M' else None  # daily -> drop in-progress month
        if s is None:
            continue
        out[label] = dict(s=s, group=group, kind=kind, src=key)
    return out


def lead_lag(demand, drivers, cycle, maxlag=12, start='2011-01-01'):
    rows = []
    for dname, (ys, ykind) in demand.items():
        y = yoy_transform(ys, ykind)[start:]
        for xname, dv in drivers.items():
            x = yoy_transform(dv['s'], dv['kind'])
            for k in range(maxlag + 1):
                xl = x.shift(k)
                r, p, n = hac_corr(y, xl)
                rows.append(dict(demand=dname, driver=xname, group=dv['group'], lag=k, r=r, p=p, n=n))
    df = pd.DataFrame(rows)
    ok = df.p.notna()
    df.loc[ok, 'q'] = multipletests(df.loc[ok, 'p'], method='fdr_bh')[1]
    # best lag per pair + robustness diagnostics
    best = df.loc[df.groupby(['demand', 'driver']).r.apply(lambda s: s.abs().idxmax())].copy()
    extra = []
    for _, b in best.iterrows():
        ys, ykind = demand[b.demand]
        y = yoy_transform(ys, ykind)[start:]
        dv = drivers[b.driver]
        x = yoy_transform(dv['s'], dv['kind']).shift(int(b.lag))
        c = yoy_transform(cycle, 'log').shift(int(b.lag))
        pre = hac_corr(y[:'2018-12'], x)[0]
        post = hac_corr(y['2019-01':], x)[0]
        mask = (y.index < '2020-03-01') | (y.index > '2021-12-01')
        exc = hac_corr(y[mask], x)[0]
        pr = partial_r(y, x, c) if dv['src'] not in ('IPMAN', 'INDPRO') else np.nan
        stable = (np.sign(pre) == np.sign(post) == np.sign(b.r)) and abs(exc) >= 0.3
        extra.append(dict(r_pre=pre, r_post=post, r_exCOVID=exc, partial_r=pr,
                          robust=bool(b.q < 0.05 and stable and abs(b.r) >= 0.3)))
    best = pd.concat([best.reset_index(drop=True), pd.DataFrame(extra)], axis=1)
    best['link_class'] = [classify_link(b, drivers[b.driver]['src']) for _, b in best.iterrows()]
    return df, best


def quarterly_lead_lag(qdemand, drivers, maxlag=4, start='2011Q1'):
    rows = []
    for dname, ys in qdemand.items():
        y = np.log(ys.where(ys > 0)).diff(4)[start:]
        for xname, dv in drivers.items():
            xq = dv['s'].resample('QS').mean()
            xq.index = xq.index.to_period('Q')
            x = np.log(xq.where(xq > 0)).diff(4) if dv['kind'] == 'log' else xq.diff(4)
            for k in range(maxlag + 1):
                r, p, n = hac_corr(y, x.shift(k), maxlags=5)
                rows.append(dict(demand=dname, driver=xname, group=dv['group'], lag_q=k, r=r, p=p, n=n))
    df = pd.DataFrame(rows)
    ok = df.p.notna() & (df.n >= 36)
    df['q'] = np.nan
    df.loc[ok, 'q'] = multipletests(df.loc[ok, 'p'], method='fdr_bh')[1]
    best = df.loc[df.dropna(subset=['r']).groupby(['demand', 'driver']).r.apply(lambda s: s.abs().idxmax())]
    return df, best


def horizons_q(s):
    s = s.dropna()
    out = dict(last=str(s.index[-1]))
    out['short'] = (s.iloc[-1] / s.get(s.index[-1] - 4, np.nan) - 1) * 100
    if len(s) >= 8:
        out['medium'] = (s.iloc[-4:].sum() / s.iloc[-8:-4].sum() - 1) * 100
    yrs = s.groupby(s.index.year).agg(['count', 'sum'])
    a = yrs[yrs['count'] == 4]['sum'].iloc[-10:]
    if len(a) >= 6 and (a > 0).all():
        m = sm.OLS(np.log(a.values), sm.add_constant(np.arange(len(a)))).fit(cov_type='HAC', cov_kwds={'maxlags': 2})
        b, se = m.params[1], m.bse[1]
        out.update(long=(np.exp(b) - 1) * 100, long_lo=(np.exp(b - 1.96 * se) - 1) * 100,
                   long_hi=(np.exp(b + 1.96 * se) - 1) * 100, long_span=f'{a.index[0]}-{a.index[-1]}')
    return out


# ----------------------------------------------------------------------------- figures
def ts(s, name, **kw):
    s = s.dropna()
    d = dict(type='scatter', mode='lines', name=name, x=[str(i.date()) if hasattr(i, 'date') else str(i) for i in s.index],
             y=[None if pd.isna(v) else round(float(v), 4) for v in s.values])
    d.update(kw)
    return d


def fig(fid, title, data, note='', ytitle='', layout=None, section=''):
    lay = dict(title=dict(text=title), yaxis=dict(title=ytitle), hovermode='x unified')
    lay.update(layout or {})
    return dict(id=fid, title=title, data=data, layout=lay, note=note, section=section)


def clean(o):
    if isinstance(o, dict):
        return {str(k): clean(v) for k, v in o.items()}
    if isinstance(o, (list, tuple)):
        return [clean(v) for v in o]
    if isinstance(o, (np.floating, float)):
        return None if (np.isnan(o) or np.isinf(o)) else round(float(o), 6)
    if isinstance(o, (np.integer,)):
        return int(o)
    if isinstance(o, (np.bool_,)):
        return bool(o)
    if isinstance(o, (pd.Timestamp, pd.Period)):
        return str(o)
    return o



# ----------------------------------------------------------------------------- timing / release metadata
# Days from end of reference period to first public release (guide sections 3 and 5). Used for 'usable lead' and the
# freshness table. None = not a scheduled release.
NOW = pd.Timestamp.now().normalize()
RELEASE_LAG = {'TL': 31, 'HOUST': 18, 'PERMIT': 18, 'INDPRO': 17, 'IPMAN': 17, 'IPG': 17, 'TCU': 17, 'CAPUTL': 17,
               'AMTMNO': 33, 'A33': 33, 'EIA:Rotary': 7, 'EIA:': 60, 'DCOILWTICO': 3, 'MHHNGSP': 30, 'DGS10': 3, 'FEDFUNDS': 3,
               'WPU': 13, 'PROJ:Data center': 31, 'PROJ:Gas pipeline': None, 'PROJ:WIFIA': None, 'PROJ:': 31}


def release_lag(src):
    for k, v in RELEASE_LAG.items():
        if src.startswith(k):
            return v
    return 30


def expected_month(lag_days, today=None):
    """Latest monthly reference period that should be public on `today` given a release lag in days."""
    today = today or NOW
    m = today.to_period('M')
    while m.end_time.normalize() + pd.Timedelta(days=lag_days) > today:
        m -= 1
    return m.to_timestamp()


def months_between(a, b):
    return (b.year - a.year) * 12 + b.month - a.month


def stamp(figs, built):
    """Append the last reference period and build date to every time-series figure note (guide section 14, item 6)."""
    annual = {'aies', 'ac', 'imp_share', 'asm_products', 'proj_pipe_hist', 'proj_wifia', 'imp_by_cat', 'cbp_states'}
    for f in figs:
        last = None
        for t in f['data']:
            if t.get('type', 'scatter') not in ('scatter',) or not t.get('x'):
                continue
            xs = [x for x, y in zip(t['x'], t['y']) if y is not None]
            if xs and (last is None or max(xs) > last):
                last = max(xs)
        if last:
            if f['id'] in annual:
                lab = last[:4]
            elif f['id'] in ('fed', 'sec_yoy'):  # quarterly series are dated at quarter start
                lab = f'{last[:4]}Q{(int(last[5:7]) - 1) // 3 + 1}'
            else:
                lab = last[:7]
            f['note'] = (f.get('note') or '') + f' <span class="badge">last data point {lab} Â· built {built}</span>'


RELEASES = [  # guide section 6 (agency calendars as researched on 2026-11-18; verify before relying)
    ('2026-11-24', 'Federal Reserve G.17', 'Industrial production ANNUAL REVISION (history changes: IP, IPMAN, capacity use)', 'Re-pull FRED IP series; re-run driver tests'),
    ('2026-11-25', 'Census', 'M3 advance (Oct); revised building permits (Oct)', ''),
    ('2026-11-30', 'EIA', 'Petroleum Supply Monthly, Natural Gas Monthly, rig table (Sep)', 'Replace stale PET.zip / NG.zip'),
    ('2026-11-30', 'SEC', '10-K due for Sep fiscal year-end large filers (Mueller Water Q4)', ''),
    ('2026-12-01', 'Census', 'Construction spending C30 (Oct)', 'Re-pull C30 workbooks'),
    ('2026-12-03', 'Census', 'M3 full report (Oct)', ''),
    ('2026-12-08', 'Census', 'HS 8481 valve trade (Oct)', 'Next trade month: re-run census_pull2.py'),
    ('2026-12-15', 'BLS', 'PPI (Nov); 4-month revision window', 'Re-pull last 5 months'),
    ('2026-12-29', 'FPDS/USAspending', 'DoD awards for Jul-Sep 2026 past the 90-day hold [estimate]', 'Re-pull PSC 4810/4820'),
    ('2027-01-07', 'Census', 'HS 8481 valve trade (Nov)', ''),
    ('2027-02-04', 'Census', 'HS 8481 valve trade (Dec): completes 2026; prior-year SA months revised', ''),
    ('2027-06-09', 'Census', 'Annual trade revision (last 3 years recompiled) [estimate]', 'FULL re-pull of all HS10 lines'),
    ('2027-07-01', 'Census', 'C30 annual revision (SA series back 88 months)', 'FULL re-pull'),
]


def main():
    fred = prep.load_fred(); eia = prep.load_eia()
    # Rig count: EIA PET.zip in the data folder ends 2026-02 (stale). Baker Hughes weekly workbooks run to 2026-11-13, so use
    # EIA before 2013 and Baker calendar-month means from 2013-01 (overlap check below: corr 0.9999).
    RIG = 'Rotary rigs, oil+gas (count)'
    baker_w = prep.load_baker_weekly()
    eia_rigs_raw = eia[RIG].copy()
    eia[RIG], rig_overlap = prep.rigs_spliced(eia_rigs_raw, baker_w)
    aies = prep.load_aies(); asm = prep.load_asm_products(); ecp = prep.load_econ_census_products()
    sec = prep.load_sec_quarterly(); fed = prep.load_usaspending()
    tr = load_trade()
    tr.to_csv(O + 'trade_hs10_monthly.csv', index=False)
    hsmap = tr.groupby(['flow', 'hs10']).agg(desc=('desc', 'first'), category=('category', 'first'),
                                              first=('date', 'min'), last=('date', 'max'), total_value=('value', 'sum')).reset_index()
    hsmap.to_csv(O + 'hs10_category_map.csv', index=False)

    imp = tr[tr.flow == 'imports'].pivot_table(index='date', columns='category', values='value', aggfunc='sum').asfreq('MS')
    exp_ = tr[tr.flow == 'exports'].pivot_table(index='date', columns='category', values='value', aggfunc='sum').asfreq('MS')
    last_m = min(imp.dropna(how='all').index.max(), exp_.dropna(how='all').index.max())
    imp, exp_ = imp[:last_m], exp_[:last_m]
    di = rebase(monthly(fred['IZ33291'])).reindex(imp.index)
    di = di.ffill(limit=2)  # at most 2 months (publication lag); never carried further
    # IY33291 (export prices) was discontinued after 2020-12. Splice to the domestic PPI for metal valves (PCU3329133291)
    # from 2021-01, scaled to match in 2020-12, instead of carrying the last value forward (which left post-2020 'real'
    # exports containing all inflation since 2020).
    de0 = rebase(monthly(fred['IY33291']))
    ppi_v = monthly(fred['PCU3329133291'])
    ppi_v = ppi_v / ppi_v.loc['2020-12-01'] * de0.loc['2020-12-01']
    de = pd.concat([de0, ppi_v['2021-01-01':]]).reindex(exp_.index).ffill(limit=2)
    DEFL_NOTE = ('Export deflator: BLS export price index IY33291 to 2020-12 (series discontinued), then the domestic PPI for metal valve '
                 'manufacturing (PCU3329133291) rescaled to match in 2020-12. Earlier builds carried the last IY33291 value forward, so '
                 '"real" exports after 2020 were still nominal.')
    imp_r = imp.div(di / 100, axis=0)
    exp_r = exp_.div(de / 100, axis=0)
    cats = [c for c in CATS if c in imp.columns]
    imp_tot, exp_tot = imp.sum(axis=1, min_count=1), exp_.sum(axis=1, min_count=1)
    pd.concat({'imports_nominal': imp, 'imports_real2017': imp_r, 'exports_nominal': exp_, 'exports_real2017': exp_r}, axis=1).to_csv(O + 'category_monthly.csv')

    proj, ptab = project_series()
    drivers = driver_series(fred, eia, proj)
    figs, tables = [], {}

    # ---- 1 trade overview
    figs.append(fig('trade_total', 'U.S. imports and exports of valves (HS 8481), 12-month rolling sum, $ billion',
                    [ts(imp_tot.rolling(12).sum() / 1e9, 'Imports for consumption (nominal)'),
                     ts(imp_r.sum(axis=1, min_count=1).rolling(12).sum() / 1e9, 'Imports, real (2017 $, deflated by IZ33291)', line=dict(dash='dot')),
                     ts(exp_tot.rolling(12).sum() / 1e9, 'Domestic exports (nominal)'),
                     ts(exp_r.sum(axis=1, min_count=1).rolling(12).sum() / 1e9, 'Exports, real (2017 $, IY33291 to 2020-12 then PPI 33291)', line=dict(dash='dot'))],
                    'Source: Census International Trade API, HS/Schedule B 10-digit lines under 8481, country total. Rolling 12-month sums remove seasonality. ' + DEFL_NOTE,
                    '$ billion', section='trade'))
    ann_imp = imp[imp.index.year <= last_m.year].groupby(imp.index.year).sum(min_count=1)
    ann_imp = ann_imp[imp.groupby(imp.index.year).size() == 12] if False else ann_imp
    full_years = [y for y in sorted(set(imp.index.year)) if (imp.index.year == y).sum() == 12]
    ann_imp = imp.groupby(imp.index.year).sum().loc[full_years]
    ann_exp = exp_.groupby(exp_.index.year).sum().loc[full_years]
    figs.append(fig('imp_by_cat', 'Imports by valve category, annual (full years), $ billion',
                    [dict(type='bar', name=c, x=[str(y) for y in ann_imp.index], y=(ann_imp[c] / 1e9).round(4).tolist()) for c in cats],
                    'Category assignment uses the official 10-digit HTS description (table in the Data section). "Other valves (NESOI)" collects residual lines that do not name a type.',
                    '$ billion', layout=dict(barmode='stack', hovermode='closest'), section='trade'))
    share = ann_imp[cats].div(ann_imp[cats].sum(axis=1), axis=0) * 100
    figs.append(fig('imp_share', 'Category share of valve imports, % of annual value',
                    [ts(share[c].set_axis(pd.to_datetime([f'{y}-07-01' for y in share.index])), c, stackgroup='one') for c in cats],
                    '', '%', layout=dict(hovermode='x unified'), section='trade'))
    yoy = {c: ((imp_r[c].rolling(12).sum() / imp_r[c].rolling(12).sum().shift(12)) - 1) * 100 for c in cats}
    figs.append(fig('imp_yoy', 'Real imports by category: 12-month sum vs prior 12 months, % change',
                    [ts(yoy[c], c, visible=(True if c in ('Ball', 'Control & regulating', 'Fluid power (hydraulic/pneumatic)', 'Parts', 'Plumbing taps/faucets/trim') else 'legendonly')) for c in cats],
                    'Click legend entries to show/hide categories. Real = deflated by the BLS import price index for metal valves (IZ33291).',
                    '% change', section='trade'))
    # seasonality
    sea = imp_tot.groupby([imp_tot.index.year, imp_tot.index.month]).sum().unstack()
    sea = sea.div(sea.mean(axis=1), axis=0) * 100
    figs.append(fig('season', 'Seasonality: monthly imports as % of that year\'s monthly average (2010-latest)',
                    [dict(type='box', name=str(m), y=sea[m].dropna().round(2).tolist(), marker=dict(color='#3b6ea5')) for m in range(1, 13)],
                    'Each box = distribution across years for one calendar month.', '% of yearly mean', layout=dict(showlegend=False, hovermode='closest'), section='trade'))
    # unit values for lines with count units, highest value
    cnt = tr[(tr.flow == 'imports') & (tr.unit.isin(['NO', 'NO.'])) & (tr.qty > 0)]
    top = cnt.groupby('hs10').value.sum().nlargest(8).index
    uv = []
    for c in top:
        s = cnt[cnt.hs10 == c].set_index('date').sort_index()
        u = s.value.rolling(12).sum() / s.qty.rolling(12).sum()
        uv.append(ts(u, f'{c} {s.desc.iloc[0][:38]}'))
    figs.append(fig('unitval', 'Import unit value ($ per unit), 12-month rolling, top 8 count-based HS10 lines',
                    uv, 'Unit value mixes size, pressure class, material and origin; it is not a price index. Only lines reported in number of units are shown.', '$ per unit', section='trade'))

    # ---- 2 domestic
    a = aies.pivot_table(index='year', columns='NAICS', values='shipments_k') / 1e6
    lab = {'33291': 'Metal valve mfg (33291) total', '332911': 'Industrial valves (332911)', '332912': 'Fluid power valves & hose fittings (332912)',
           '332913': 'Plumbing fixture fittings & trim (332913)', '332919': 'Other metal valves & pipe fittings (332919)'}
    ppi_a = fred['PCU3329133291'].groupby(fred['PCU3329133291'].index.year).mean()
    ppi_a = ppi_a / ppi_a.loc[2017] * 100
    figs.append(fig('aies', 'Domestic shipments of U.S. valve manufacturers (AIES/ASM), $ billion',
                    [ts(a[c].set_axis(pd.to_datetime([f'{y}-07-01' for y in a.index])), lab[c], mode='lines+markers') for c in a.columns] +
                    [ts((a['33291'] / ppi_a.reindex(a.index) * 100).set_axis(pd.to_datetime([f'{y}-07-01' for y in a.index])), '33291 total, real (2017 $, PPI PCU3329133291)', line=dict(dash='dot'), mode='lines+markers')],
                    'Source: Census Annual Integrated Economic Survey (historical bridged series incl. ASM). 6-digit detail published from 2012. Value of shipments includes exports and secondary products.',
                    '$ billion', section='domestic'))
    # apparent consumption total
    yrs = [y for y in full_years if y in a.index]
    ac = pd.DataFrame({'domestic_shipments': a.loc[yrs, '33291'] * 1e9, 'imports': ann_imp.loc[yrs].sum(axis=1), 'exports': ann_exp.loc[yrs].sum(axis=1)})
    ac['apparent_consumption'] = ac.domestic_shipments + ac.imports - ac.exports
    ac['import_penetration_pct'] = ac.imports / ac.apparent_consumption * 100
    ac['real_ac_2017'] = ac.apparent_consumption / ppi_a.reindex(ac.index) * 100
    ac.to_csv(O + 'apparent_consumption_annual.csv')
    tables['ac'] = ac.reset_index().rename(columns={'index': 'year'}).to_dict('records')
    X = pd.to_datetime([f'{y}-07-01' for y in ac.index])
    figs.append(fig('ac', 'U.S. apparent consumption of valves â‰ˆ domestic shipments (NAICS 33291) + imports âˆ’ exports (HS 8481), $ billion',
                    [dict(type='bar', name='Domestic shipments', x=[str(x.date()) for x in X], y=(ac.domestic_shipments / 1e9).round(3).tolist()),
                     dict(type='bar', name='Imports', x=[str(x.date()) for x in X], y=(ac.imports / 1e9).round(3).tolist()),
                     dict(type='bar', name='minus Exports', x=[str(x.date()) for x in X], y=(-ac.exports / 1e9).round(3).tolist()),
                     ts(ac.apparent_consumption.set_axis(X) / 1e9, 'Apparent consumption', mode='lines+markers', line=dict(color='#111', width=3)),
                     ts(ac.real_ac_2017.set_axis(X) / 1e9, 'Apparent consumption, real 2017 $', mode='lines+markers', line=dict(dash='dot', color='#666')),
                     ts(ac.import_penetration_pct.set_axis(X), 'Import penetration % (right axis)', yaxis='y2', mode='lines+markers', line=dict(color='#c0392b'))],
                    'Scope mismatch caveat: NAICS 33291 also includes hose fittings (332912) and pipe fittings/flanges (332919), and excludes valves made in other industries; HS 8481 includes non-metal valves. Shipments are factory-gate value; trade values are customs value. Treat as an order-of-magnitude market-supply estimate.',
                    '$ billion', layout=dict(barmode='relative', yaxis2=dict(overlaying='y', side='right', title='%', showgrid=False), hovermode='x unified'), section='domestic'))
    # Economic Census product benchmark
    mf = ecp[~ecp.category.str.startswith('WHOLESALE')].groupby(['category', 'year']).value_k.apply(lambda v: v.sum() if v.notna().all() else np.nan).unstack()
    mf = mf.loc[mf.max(axis=1).sort_values(ascending=False).index]
    figs.append(fig('econ_products', 'Domestic product shipments by valve type, Economic Census 2017 vs 2022, $ billion (all producing industries)',
                    [dict(type='bar', name=str(y), y=mf.index.tolist(), x=(mf[y] / 1e6).round(4).tolist(), orientation='h') for y in mf.columns],
                    'Source: Economic Census "Products by Industry" (ecnnapcsprd), product total across all industries. A missing bar = value withheld by Census for confidentiality (API returns 0); it is not a true zero. Nominal dollars.',
                    '', layout=dict(barmode='group', hovermode='closest', margin=dict(l=260), height=620), section='domestic'))
    tables['econ_products'] = ecp.to_dict('records')
    # ASM product classes
    keep = asm[asm.code.str.len() == 7]
    keep = keep[~keep.code.str.endswith('W')]
    figs.append(fig('asm_products', 'Domestic product-class shipments 2002-2016 (ASM), $ billion',
                    [ts(g.set_index(pd.to_datetime(g.year.astype(str) + '-07-01')).value_k / 1e6, f'{c} {g.label.iloc[-1][:45]}', mode='lines+markers',
                        visible=(True if c.startswith('332911') else 'legendonly')) for c, g in keep.groupby('code')],
                    'Census ASM product shipments by 7-digit product class; publication of this series ended with 2016. Industrial-valve classes shown by default.',
                    '$ billion', section='domestic'))

    # ---- 3 prices
    pp = [('PCU3329133291', 'Metal valve mfg'), ('PCU332911332911', 'Industrial valves'), ('PCU332911332911N', 'Waterworks/municipal valves'),
          ('PCU332911332911Q', 'Industrial ball valves'), ('PCU332911332911R', 'Industrial butterfly valves'), ('PCU332911332911H', 'Solenoid valves'),
          ('PCU3329113329111', 'Gate/globe/angle valves'), ('PCU332912332912', 'Fluid power valves & hose fittings'), ('PCU332913332913', 'Plumbing fittings & trim'),
          ('PCU332919332919', 'Other metal valves & pipe fittings'), ('IZ33291', 'Import price: metal valves'), ('IY33291', 'Export price: metal valves')]
    figs.append(fig('ppi', 'Valve price indexes (rebased 2017 = 100)',
                    [ts(rebase(monthly(fred[k]))['2005':], v, visible=(True if k in ('PCU3329133291', 'IZ33291', 'PCU332913332913', 'PCU332912332912') else 'legendonly')) for k, v in pp if k in fred],
                    'BLS PPI and import/export price indexes via FRED. Several product indexes are discontinued or start late; hidden series can be toggled in the legend.', 'index', section='prices'))

    # ---- 4 companies
    sec_p = sec.pivot_table(index='cq', columns='ticker', values='val', aggfunc='last').sort_index()
    sec_y = (sec_p / sec_p.shift(4) - 1) * 100
    figs.append(fig('sec_yoy', 'Public valve/flow-control companies: quarterly revenue, % change vs same quarter a year earlier',
                    [ts(sec_y[t].set_axis(sec_y.index.to_timestamp()), t, visible=(True if t in ('FLS', 'MWA', 'WTS', 'CR') else 'legendonly')) for t in sec_y.columns],
                    'Consolidated revenue from SEC XBRL company facts (latest filed value per quarter; Q4 derived as FY minus Q1-Q3 when needed). Includes acquisitions/divestitures and non-valve businesses: Flowserve (pumps+valves), Mueller Water (water valves/hydrants/meters), Watts (plumbing/heating/water valves), Crane (from 2022 entity).',
                    '% YoY', section='companies'))
    fq = fed.pivot_table(index='cq', columns='psc', values='obligations', aggfunc='sum').sort_index()
    # DoD and Army Corps awards are public only after a 90-day hold, so a quarter is complete only 90 days after it ends.
    held = [q for q in fq.index if q.end_time.normalize() + pd.Timedelta(days=90) > NOW]
    fq_ok = fq.drop(index=held)
    pn = {'4810': 'PSC 4810 valves, powered', '4820': 'PSC 4820 valves, nonpowered'}
    figs.append(fig('fed', 'Federal contract obligations for valves (USAspending), 4-quarter rolling sum, $ million',
                    [ts((fq_ok[p].rolling(4).sum() / 1e6).set_axis(fq_ok.index.to_timestamp()), pn[p]) for p in fq.columns] +
                    [ts((fq[p].rolling(4).sum() / 1e6).set_axis(fq.index.to_timestamp()).iloc[-(len(held) + 1):], pn[p] + ' incl. incomplete quarter(s)',
                        line=dict(dash='dot'), visible='legendonly') for p in fq.columns],
                    'Federal fiscal quarters converted to calendar quarters. Obligations, not deliveries; modifications included as net obligations. '
                    f'Quarter(s) {", ".join(str(q) for q in held)} are excluded from the solid lines: DoD and Army Corps awards are published after a 90-day hold, '
                    'so the latest quarter is understated (the dotted lines show it anyway).', '$ million', section='companies'))
    fed_held = [str(q) for q in held]

    # ---- 5 drivers dashboard
    for grp in ['Construction', 'Industry', 'Orders', 'Energy', 'Projects & expansions', 'Rates & costs']:
        tr_ = []
        for lab_, dv in drivers.items():
            if dv['group'] != grp:
                continue
            y_ = yoy_transform(dv['s'], dv['kind'])['2008':] * (100 if dv['kind'] == 'log' else 1)
            tr_.append(ts(y_, lab_))
        figs.append(fig('drv_' + re.sub(r'\W', '', grp), f'Demand drivers â€” {grp}: 12-month change of 3-month total (%; pp for rates/utilization)',
                        tr_, '', '% (logÃ—100) or pp', section='drivers'))

    # ---- 5b project / expansion pipelines (section 'projects')
    lvl = ['Data center', 'Chemical plants', 'Computer/electronic/electrical plants (fabs)', 'Food/beverage plants',
           'Transportation equipment plants', 'Power incl. gas & oil (private)']
    figs.append(fig('proj_c30', 'Private construction put in place by plant type, $ billion SAAR (Census C30)',
                    [ts(proj[k]['2010':] / 1e3, k, visible=(True if k != 'Power incl. gas & oil (private)' else 'legendonly')) for k in lvl],
                    'Census Value of Construction Put in Place (privsatime.xlsx), seasonally adjusted annual rate, nominal. Data centers published separately from 2014. Construction spend leads equipment (valve) installation within the same project; valves are typically bought 6-18 months before completion.',
                    '$ billion SAAR', section='projects'))
    v = prep.load_lng_vintages()
    luc = prep.lng_under_construction(v)
    v.to_csv(O + 'lng_trains_by_vintage.csv', index=False)
    figs.append(fig('proj_lng_uc', 'U.S. LNG liquefaction capacity not yet in commercial operation (under construction + commissioning), Bcf/d, by EIA quarterly vintage',
                    [dict(type='bar', name='Bcf/d under construction', x=[str(p.to_timestamp().date()) for p in luc.dropna().index], y=luc.dropna().round(2).tolist())],
                    'Source: EIA U.S. Liquefaction Capacity workbooks, 27 quarterly vintages 2018Q4 onward (gaps are quarters EIA did not publish). Each bar is what EIA listed as FID-reached but not yet in commercial operation at that date: a real-time measure of the LNG build pipeline. Only ~27 points, so it is not used in the monthly lead-lag tests.',
                    'Bcf/d', section='projects'))
    lat = v[v.vintage == v.vintage.max()].copy()
    lat_f = lat[~lat.status.str.lower().str.startswith('commercial')]
    by_y = lat_f.groupby(lat_f.in_service.dt.year).bcfd.sum()
    figs.append(fig('proj_lng_fwd', f'LNG capacity by STATED in-service year (EIA {v.vintage.max()} vintage), Bcf/d',
                    [dict(type='bar', name='Bcf/d', x=[str(int(y)) for y in by_y.index], y=by_y.round(2).tolist())],
                    'Sponsor-stated in-service dates, not actuals (year-only dates placed mid-year; "1H"/"2H" in April/October). Stated dates move: across 27 EIA vintages Golden Pass slipped ~15-24 months from its first listed dates, while Sabine Pass T6 and Calcasieu Pass came in 12-24 months early. Most pending dates are year-only, so slips under a year are invisible. Treat the profile as indicative and likely front-loaded.',
                    'Bcf/d', section='projects'))
    tables['lng_latest'] = lat[['project', 'train', 'bcfd', 'status', 'in_service']].assign(in_service=lambda d: d.in_service.dt.strftime('%Y-%m')).to_dict('records')
    gp = ptab['pipelines']
    cur = gp[gp.sheet == 'Natural Gas Pipeline Projects'].copy()
    cur = cur[cur.yr_in_service >= 2024]
    piv = cur.pivot_table(index='yr_in_service', columns='Status', values='cap_mmcfd', aggfunc='sum').fillna(0)
    figs.append(fig('proj_pipe_fwd', 'Natural gas pipeline projects in the EIA tracker by expected in-service year and status: added capacity, Bcf/d',
                    [dict(type='bar', name=s_, x=[str(int(y)) for y in piv.index], y=(piv[s_] / 1e3).round(3).tolist()) for s_ in piv.columns],
                    'Source: EIA Natural Gas Pipeline Projects tracker (current sheet). Status ladder: Announced â†’ Pre-applied â†’ Applied â†’ Approved â†’ Construction â†’ Completed. Capacity of announced/applied projects is not committed.',
                    'Bcf/d', layout=dict(barmode='stack'), section='projects'))
    hist = gp[gp.Status.astype(str).str.startswith('Completed') & gp.completed.notna()]
    ha = hist.groupby(hist.completed.dt.year).agg(cost=('cost_m', 'sum'), miles=('Miles', 'sum'), cap=('cap_mmcfd', 'sum'))
    ha = ha[ha.index <= v.vintage.max().year]
    figs.append(fig('proj_pipe_hist', 'Completed natural gas pipeline projects by completion year (EIA): reported cost $ billion (nominal) and miles',
                    [dict(type='bar', name='Cost $bn', x=[str(y) for y in ha.index], y=(ha.cost / 1e3).round(3).tolist()),
                     ts(ha.miles.set_axis(pd.to_datetime([f'{y}-07-01' for y in ha.index])), 'Miles (right axis)', yaxis='y2', mode='lines+markers')],
                    'Cost is missing for ~12% of historical projects (counted as 0 here). Monthly forward-12-month sums of these series enter the driver tests as "Gas pipeline projects" (they use realised completion dates, so they measure construction activity, not a real-time forecast).',
                    '$ billion', layout=dict(yaxis2=dict(overlaying='y', side='right', title='miles', showgrid=False), hovermode='x unified'), section='projects'))
    chips_final, chips_sites = prep.load_chips_awards()
    st = chips_sites.groupby('state').amount_m.sum().sort_values()
    figs.append(fig('proj_chips', 'CHIPS Act semiconductor incentive awards by state, $ billion (direct funding + loans, GAO, as of July 2025)',
                    [dict(type='bar', orientation='h', name='$bn', y=st.index.tolist(), x=(st / 1e3).round(3).tolist())],
                    f'Source: GAO-26-107882 Table 4 ({len(chips_sites)} projects, ${chips_sites.amount_m.sum() / 1e3:.1f}bn). CRS R49031 lists {len(chips_final)} final commercial-fab awards totalling ${chips_final.incentives_m.sum() / 1e3:.1f}bn, finalised {chips_final.final_date.min():%b %Y}â€“{chips_final.final_date.max():%b %Y}. Awards are event data (2024-25 only), so they are shown, not used in correlation tests; fab construction itself is tested via the Census computer/electronic/electrical plant series.',
                    '', layout=dict(height=640, margin=dict(l=140), hovermode='closest'), section='projects'))
    tables['chips_sites'] = chips_sites[['project', 'location', 'amount_m']].sort_values('amount_m', ascending=False).to_dict('records')
    w = ptab['wifia']
    wy = w.groupby(w.close.dt.year).loan_m.agg(['sum', 'count'])
    figs.append(fig('proj_wifia', 'EPA WIFIA water-infrastructure loans closed per year: $ billion and number of loans',
                    [dict(type='bar', name='$bn', x=[str(int(y)) for y in wy.index], y=(wy['sum'] / 1e3).round(3).tolist()),
                     ts(wy['count'].set_axis(pd.to_datetime([f'{int(y)}-07-01' for y in wy.index])), 'Loans (right axis)', yaxis='y2', mode='lines+markers')],
                    f'Source: EPA WIFIA closed-loans page ({len(w)} loans, ${w.loan_m.sum() / 1e3:.1f}bn). WIFIA lends up to 49% of project cost, so project capex is roughly 2Ã— the loan. Pending/invited projects are listed on EPA\'s pending-loans page.',
                    '$ billion', layout=dict(yaxis2=dict(overlaying='y', side='right', title='loans', showgrid=False), hovermode='x unified'), section='projects'))
    for k in ('lng_latest', 'chips_sites'):
        pd.DataFrame(tables[k]).to_csv(O + f'projects_{k}.csv', index=False)
    pd.DataFrame(proj).to_csv(O + 'projects_monthly_drivers.csv')

    # ---- 5c data added 2026-11-18: rigs (Baker Hughes), EIA-860M planned generators, CBP valve footprint, SAM.gov notices, permitting
    bm = prep.baker_monthly(baker_w)
    figs.append(fig('rig_weekly', 'U.S. rotary rig count: Baker Hughes weekly (2013-) and monthly series used in the driver tests',
                    [ts(baker_w['2018':], 'Baker Hughes weekly count', line=dict(width=1)),
                     ts(drivers['Rotary rig count (oil+gas)']['s']['2018':], 'Monthly series used (EIA to 2012, Baker calendar-month mean from 2013)', line=dict(width=3)),
                     ts(eia_rigs_raw['2018':], 'EIA monthly (PET.zip, ends ' + eia_rigs_raw.index.max().strftime('%Y-%m') + ')', mode='lines+markers', line=dict(dash='dot'))],
                    f'Earlier builds dropped rigs from the near-term signal because PET.zip ends {eia_rigs_raw.index.max():%Y-%m}. Baker Hughes weekly workbooks (NA_Rig_Count_*.xlsx, summed over all U.S. rows) run to {baker_w.index.max():%d %b %Y}. '
                    f'Overlap check, {rig_overlap["n"]} months: correlation {rig_overlap["corr"]:.4f}, largest difference {rig_overlap["max_abs_pct_diff"]:.2f}%. EIA months are 4/5-week averages, Baker months are calendar means of Friday counts. Released every Friday, so lag is about 0 days.',
                    'rigs', section='projects'))
    pl = prep.load_eia860m_planned()
    last_v = pl.vintage.max()
    cur = pl[(pl.vintage == last_v) & pl.gas & pl.plan_year.between(2026, 2032)]
    grp = {'U': 'Under construction', 'V': 'Under construction', 'TS': 'Built, awaiting commercial operation', 'T': 'Approved, not started',
           'L': 'Approvals pending', 'P': 'Planned, no approvals yet'}
    cur = cur.assign(g=cur.stage.map(grp).fillna('Other'))
    pv = cur.pivot_table(index='plan_year', columns='g', values='mw', aggfunc='sum').fillna(0) / 1e3
    figs.append(fig('gen860m_year', f'Planned natural-gas power plants (EIA-860M, {last_v:%b %Y}): GW by planned operation year and stage',
                    [dict(type='bar', name=c, x=[str(int(y)) for y in pv.index], y=pv[c].round(2).tolist()) for c in pv.columns],
                    'Source: EIA-860M "Planned" sheet, generators whose technology starts with "Natural Gas" (combined cycle, combustion turbine, engines). Valve demand sits mostly in plants under construction or about to be: large gas plants buy boiler, steam, fuel-gas and cooling valves during construction. Planned dates are sponsor-stated and slip.',
                    'GW', layout=dict(barmode='stack', hovermode='x unified'), section='projects'))
    vv = pd.DataFrame({v: dict(total=d.mw.sum() / 1e3, uc=d[d.stage.isin(['U', 'V', 'TS'])].mw.sum() / 1e3,
                               soon=d[d.plan_year <= v.year + 1].mw.sum() / 1e3) for v, d in pl[pl.gas].groupby('vintage')}).T
    figs.append(fig('gen860m_vint', 'Planned natural-gas capacity by EIA-860M monthly vintage (Jan-Sep 2026), GW',
                    [ts(vv.total, 'All planned gas capacity', mode='lines+markers'), ts(vv.uc, 'Under construction or awaiting commercial operation', mode='lines+markers'),
                     ts(vv.soon, 'Planned to operate this year or next', mode='lines+markers')],
                    'Each point is one monthly workbook. Nine vintages, so this is a short view of how the gas build pipeline is moving, not a time series for correlation tests.',
                    'GW', section='projects'))
    cb = prep.load_cbp_valve()
    c23 = cb[(cb.year == cb.year.max()) & (cb.naics == '33291')].groupby('state').agg(est=('est', 'sum'), emp=('emp', 'sum')).dropna().sort_values('emp').tail(15)
    c22 = cb[(cb.year == cb.year.max() - 1) & (cb.naics == '33291')].groupby('state').emp.sum()
    figs.append(fig('cbp_states', f'Metal valve & fittings manufacturing (NAICS 33291): employment by state, top 15 ({cb.year.max()}, County Business Patterns)',
                    [dict(type='bar', orientation='h', name=str(cb.year.max() - 1), y=c23.index.tolist(), x=c22.reindex(c23.index).tolist()),
                     dict(type='bar', orientation='h', name=str(cb.year.max()), y=c23.index.tolist(), x=c23.emp.tolist())],
                    'Source: Census County Business Patterns, county files summed to state (employment is noise-infused by Census; establishments exact). NAICS 33291 includes hose and pipe fittings. Nation: ' +
                    ', '.join(f'{int(y)}: {int(g.est.sum())} establishments, {int(g.emp.sum()):,} employees' for y, g in cb[cb.naics == '33291'].groupby('year')) + '. Footprint context for domestic capacity, not a demand series.',
                    '', layout=dict(barmode='group', hovermode='closest', height=560, margin=dict(l=60)), section='domestic'))
    sv, sam_n = prep.load_sam_valve()
    sv = sv[sv.posted >= '2026-01-01']
    sm_ = sv.assign(m=sv.posted.dt.to_period('M').dt.to_timestamp(), t=lambda d: d.Type.where(d.Type.isin(['Solicitation', 'Presolicitation', 'Combined Synopsis/Solicitation', 'Sources Sought']), 'Other (award, special notice)'))
    sp = sm_.pivot_table(index='m', columns='t', values='Title', aggfunc='count').fillna(0)
    dod = (sv.agency == 'DEPT OF DEFENSE').mean() * 100
    figs.append(fig('sam_valves', 'Federal valve procurement notices on SAM.gov (product codes 4810/4820) by month posted, 2026',
                    [dict(type='bar', name=c, x=[str(i.date()) for i in sp.index], y=sp[c].astype(int).tolist()) for c in sp.columns],
                    f'Source: SAM.gov ContractOpportunitiesFullCSV ({sam_n:,} notices, {len(sv)} with valve codes posted in 2026; {dod:.0f}% from DoD). The extract keeps active and recent notices, so 2021-2025 is left out and earlier 2026 months are probably understated as old notices expire; part of the rise from July to October may be that, and part federal year-end buying (Q4 starts in October). Notices are a forward indicator of federal orders (solicitation to award takes weeks to months), but only about a year of data exists, so it is shown, not tested. Nov 2026 is partial.',
                    'notices', layout=dict(barmode='stack', hovermode='x unified'), section='companies'))
    tables['sam_top'] = sv[sv.Type.isin(['Solicitation', 'Presolicitation', 'Sources Sought', 'Combined Synopsis/Solicitation'])].sort_values('posted', ascending=False).head(40)[['posted', 'Type', 'agency', 'ClassificationCode', 'Title']].assign(posted=lambda d: d.posted.dt.strftime('%Y-%m-%d')).to_dict('records')
    pm = prep.load_permits()
    en = pm[pm.sector.isin(['Pipelines', 'Conventional Energy Production', 'Renewable Energy Production', 'Electricity Transmission', 'Water Resources', 'Mining'])]
    pp_ = en.assign(active=lambda d: np.where(d.status.astype(str).str.contains('Complete|Cancel|Withdraw', case=False), 'Complete / ended', 'In progress')).groupby(['sector', 'active']).agg(n=('name', 'count'), cost=('cost_m', 'sum')).reset_index()
    figs.append(fig('permits', 'Federal Permitting Dashboard: energy, pipeline and water projects by sector, number of projects and estimated cost',
                    [dict(type='bar', name=a, x=g.sector.tolist(), y=(g.cost / 1e3).round(2).tolist(), text=g.n.astype(str).tolist(), textposition='outside') for a, g in pp_.groupby('active')],
                    f'Source: permitting.gov dashboard export ({len(pm):,} projects, all sectors; {len(en)} shown). Bars = estimated project cost $ billion (label = number of projects). Cost is missing for some projects. Federal permits precede construction by 1-4 years. In this export almost all pipeline projects are already complete or ended; the in-progress cost is mostly transmission and renewables, so it is thin evidence for valve demand.',
                    '$ billion', layout=dict(barmode='group', hovermode='closest'), section='projects'))
    tables['permits_top'] = en[~en.status.astype(str).str.contains('Complete|Cancel|Withdraw', case=False)].sort_values('cost_m', ascending=False).head(30)[['name', 'sector', 'status', 'state', 'cost_m', 'sponsor']].to_dict('records')

    # ---- 6 lead-lag tests
    demand = {f'Imports: {c}': (imp_r[c], 'log') for c in cats if imp_r[c].notna().sum() > 120}
    demand['Imports: ALL VALVES'] = (imp_r[cats].sum(axis=1, min_count=1), 'log')
    demand['Exports: ALL VALVES'] = (exp_r.sum(axis=1, min_count=1), 'log')
    demand['Domestic output proxy: IP other fabricated metal (3329)'] = (monthly(fred['IPG3329S']), 'log')
    allt, best = lead_lag(demand, drivers, monthly(fred['IPMAN']))
    allt.to_csv(O + 'driver_tests_all_lags.csv', index=False)
    best.to_csv(O + 'driver_tests_best_lag.csv', index=False)
    dnames = list(demand)
    xnames = list(drivers)
    Z = [[None] * len(xnames) for _ in dnames]
    T = [[''] * len(xnames) for _ in dnames]
    for _, b in best.iterrows():
        i, j = dnames.index(b.demand), xnames.index(b.driver)
        Z[i][j] = round(float(b.r), 3) if b.q < 0.05 else None
        T[i][j] = f'r={b.r:.2f} lag={int(b.lag)}m q={b.q:.3g}<br>partial r (vs mfg cycle)={b.partial_r:.2f}<br>pre-2019 r={b.r_pre:.2f}, 2019+ r={b.r_post:.2f}, ex-COVID r={b.r_exCOVID:.2f}<br>robust={b.robust}'
    figs.append(fig('heat', 'Correlation of demand with drivers at the best lead (0-12 months), cells shown only where BH-adjusted q < 0.05',
                    [dict(type='heatmap', z=Z, x=xnames, y=dnames, text=T, hovertemplate='%{y}<br>%{x}<br>%{text}<extra></extra>',
                          colorscale='RdBu', zmid=0, zmin=-1, zmax=1, colorbar=dict(title='r'))],
                    'r = Pearson correlation of 12-month changes (driver lagged k months). Blank = not significant after multiple-testing control across all categories Ã— drivers Ã— lags. Hover for lag, partial r controlling for the manufacturing cycle, and subsample stability.',
                    '', layout=dict(height=700, margin=dict(l=330, b=260), xaxis=dict(tickangle=-50), hovermode='closest'), section='drivers'))
    # lead-lag profiles (select per demand series)
    prof = {}
    for dname in dnames:
        sub = allt[allt.demand == dname]
        top = best[best.demand == dname].assign(a=lambda d: d.r.abs()).nlargest(8, 'a').driver
        prof[dname] = [dict(type='scatter', mode='lines+markers', name=x, x=sub[sub.driver == x].lag.tolist(), y=sub[sub.driver == x].r.round(3).tolist()) for x in top]
    tables['leadlag_profiles'] = prof
    rob = best[best.robust].copy()
    rob['abs'] = rob.r.abs()
    tables['robust'] = rob.sort_values(['demand', 'abs'], ascending=[True, False]).drop(columns='abs').to_dict('records')
    tables['best'] = best.to_dict('records')

    # two-sided timing test for project/expansion drivers: does valve demand lead or lag construction put in place?
    # lags -24..+12 (negative = valve demand leads the driver). Own BH family (separate question).
    tw = []
    pdrv = {k: v for k, v in drivers.items() if v['group'] == 'Projects & expansions'}
    for dname, (ys, ykind) in demand.items():
        y = yoy_transform(ys, ykind)['2011':]
        for xname, dv in pdrv.items():
            x = yoy_transform(dv['s'], dv['kind'])
            for k in range(-24, 13):
                r, p, n = hac_corr(y, x.shift(k))
                tw.append(dict(demand=dname, driver=xname, lag=k, r=r, p=p, n=n))
    tw = pd.DataFrame(tw)
    ok = tw.p.notna()
    tw.loc[ok, 'q'] = multipletests(tw.loc[ok, 'p'], method='fdr_bh')[1]
    tw.to_csv(O + 'project_timing_all_lags.csv', index=False)
    # best POSITIVE association per pair (the economically expected sign), and where it sits in time
    tb = tw[ok & (tw.r > 0)].sort_values('r', ascending=False).groupby(['demand', 'driver'], as_index=False).first()
    tb['timing'] = np.where(tb.q >= 0.05, 'n.s.', np.where(tb.lag < -2, 'valve demand leads', np.where(tb.lag > 2, 'driver leads', 'coincident (Â±2m)')))
    tb.to_csv(O + 'project_timing_best.csv', index=False)
    tables['proj_timing'] = tb[tb.q < 0.05].sort_values(['driver', 'r'], ascending=[True, False]).to_dict('records')
    tdn = [d for d in dnames if d in set(tb.demand)]
    txn = list(pdrv)
    Zt = [[None] * len(txn) for _ in tdn]; Tt = [[''] * len(txn) for _ in tdn]
    for _, b in tb.iterrows():
        i, j = tdn.index(b.demand), txn.index(b.driver)
        if b.q < 0.05:
            Zt[i][j] = int(b.lag)
        Tt[i][j] = f'best positive r={b.r:.2f} at lag {int(b.lag)}m, q={b.q:.2g} ({b.timing})'
    figs.append(fig('proj_timing', 'Project/plant construction vs valve imports: lag of strongest positive correlation (descriptive only; timing not established, see note)',
                    [dict(type='heatmap', z=Zt, x=txn, y=tdn, text=Tt, hovertemplate='%{y}<br>%{x}<br>%{text}<extra></extra>',
                          colorscale='PuOr', zmid=0, zmin=-24, zmax=12, colorbar=dict(title='lag (m)'))],
                    'Lags âˆ’24..+12 months tested on overlapping 12-month changes; BH across the grid; blank = no positive correlation with q < 0.05. CAUTION: this view is dominated by shared slow cycles. A prewhitened re-test (AR(6) filter) finds significant lags only at the chance rate with no consistent lead, so these lags must NOT be read as procurement timing. Construction spend is recorded as work is done over multi-year projects and imports record customs entry, not orders.',
                    '', layout=dict(height=640, margin=dict(l=330, b=240), xaxis=dict(tickangle=-40), hovermode='closest'), section='projects'))

    # quarterly company tests
    qd = {t: sec_p[t].dropna() for t in ['FLS', 'MWA', 'WTS', 'EMR', 'ITT', 'PH', 'CW', 'PNR'] if t in sec_p}
    qall, qbest = quarterly_lead_lag(qd, drivers)
    qbest.to_csv(O + 'company_driver_tests.csv', index=False)
    tables['qbest'] = qbest[qbest.q < 0.05].sort_values(['demand', 'r'], key=lambda s: s if s.name == 'demand' else -s.abs()).to_dict('records')

    # ---- 7 horizons
    hz = []
    for c in cats + ['ALL VALVES']:
        s = imp_r[cats].sum(axis=1, min_count=1) if c == 'ALL VALVES' else imp_r[c]
        h = horizons(s); h.update(series=f'Imports (real): {c}', kind='demand', unit='%')
        hz.append(h)
    h = horizons(exp_r.sum(axis=1, min_count=1)); h.update(series='Exports (real): ALL VALVES', kind='demand', unit='%'); hz.append(h)
    h = horizons(monthly(fred['IPG3329S']), how='mean'); h.update(series='Domestic output proxy: IP 3329', kind='demand', unit='%'); hz.append(h)
    for t in qd:
        h = horizons_q(qd[t]); h.update(series=f'Company revenue: {t}', kind='company', unit='%'); hz.append(h)
    for k, v in pp:
        if k in fred:
            h = horizons(monthly(fred[k]), how='mean'); h.update(series=f'Price: {v}', kind='price', unit='%'); hz.append(h)
    for lab_, dv in drivers.items():
        h = horizons(dv['s'], kind=dv['kind'], how='mean'); h.update(series=lab_, kind='driver:' + dv['group'], unit='%' if dv['kind'] == 'log' else 'pp'); hz.append(h)
    for h in hz:
        h['dir_short'] = direction(h.get('short'), sd=h.get('short_sd'))
        h['dir_medium'] = direction(h.get('medium'), sd=h.get('medium_sd'))
        h['dir_long'] = direction(h.get('long'), h.get('long_lo'), h.get('long_hi'))
    pd.DataFrame(hz).to_csv(O + 'trend_horizons.csv', index=False)
    tables['horizons'] = hz
    # domestic annual horizons
    dom = []
    for c in a.columns:
        s = a[c].dropna()
        r1 = (s.iloc[-1] / s.iloc[-2] - 1) * 100
        n = min(10, len(s) - 1)
        cagr = ((s.iloc[-1] / s.iloc[-1 - n]) ** (1 / n) - 1) * 100
        pid = {'33291': 'PCU3329133291', '332911': 'PCU332911332911', '332912': 'PCU332912332912',
               '332913': 'PCU332913332913', '332919': 'PCU332919332919'}[c]
        pa = fred[pid].groupby(fred[pid].index.year).mean(); pa = pa / pa.loc[2017] * 100
        sr = (s / pa.reindex(s.index) * 100)
        cagr_r = ((sr.iloc[-1] / sr.iloc[-1 - n]) ** (1 / n) - 1) * 100
        dom.append(dict(deflator=pid, series=lab[c], last=int(s.index[-1]), last_value_bn=s.iloc[-1], yoy=r1, cagr=cagr, cagr_real=cagr_r, span=f'{s.index[-1 - n]}-{s.index[-1]}'))
    tables['domestic_h'] = dom

    # ---- 8 leading-indicator signal per demand series
    sig = []
    for dname in dnames:
        rr = best[(best.demand == dname) & (best.link_class == 'specific') & (best.lag >= 3)]
        votes = []
        for _, b in rr.iterrows():
            dv = drivers[b.driver]
            x = yoy_transform(dv['s'], dv['kind']).dropna()
            if x.empty or x.index[-1] < last_m - pd.DateOffset(months=6):
                continue  # stale driver (e.g. EIA rig count ends 2026-02): not used for a current signal
            lagd = release_lag(dv['src'])
            usable = int(b.lag) - (lagd or 0) / 30.4
            if usable < 1:
                continue  # statistical lead is eaten by the release lag: no usable warning
            votes.append(dict(driver=b.driver, lag=int(b.lag), usable_lead=round(usable, 1), release_lag_d=lagd, r=b.r, driver_now=float(x.iloc[-1]) * (100 if dv['kind'] == 'log' else 1),
                              asof=str(x.index[-1].date()), implied='up' if np.sign(x.iloc[-1]) * np.sign(b.r) > 0 else 'down'))
        w_up = sum(abs(v['r']) for v in votes if v['implied'] == 'up'); w_dn = sum(abs(v['r']) for v in votes if v['implied'] == 'down')
        sig.append(dict(demand=dname, n=len(votes), up=w_up, down=w_dn,
                        net='up' if w_up > 1.5 * w_dn and votes else 'down' if w_dn > 1.5 * w_up and votes else ('mixed' if votes else 'no robust leading driver'), votes=votes))
    tables['signals'] = sig

    # ---- category benchmark (Economic Census vs trade, 2017 and 2022)
    bm_map = {'Ball valves': ['Ball'], 'Butterfly valves': ['Butterfly'], 'Plug valves': ['Plug'], 'Solenoid valves': ['Solenoid'],
              'Gate/globe/check (industrial)': ['Gate', 'Globe', 'Check'], 'Control & regulating valves': ['Control & regulating', 'Pressure-reducing'],
              'Fluid power valves (aerospace)+(non-aerospace)': ['Fluid power (hydraulic/pneumatic)'], 'Plumbing fixture fittings (faucets etc.)': ['Plumbing taps/faucets/trim'],
              'All valve parts': ['Parts']}
    bm = []
    for k, tc in bm_map.items():
        dom_cats = {'Fluid power valves (aerospace)+(non-aerospace)': ['Fluid power valves (aerospace)', 'Fluid power valves (non-aerospace)'],
                    'All valve parts': ['Valve parts']}.get(k, [k])
        for y in (2017, 2022):
            dsub = ecp[(ecp.year == y) & ecp.category.isin(dom_cats)]
            dv = dsub.value_k.sum() * 1000 if len(dsub) and dsub.value_k.notna().all() else np.nan
            iv = ann_imp.loc[y, [c for c in tc if c in ann_imp.columns]].sum() if y in ann_imp.index else np.nan
            ev = ann_exp.loc[y, [c for c in tc if c in ann_exp.columns]].sum() if y in ann_exp.index else np.nan
            mism = bool(not np.isnan(dv) and ev > dv)
            bm.append(dict(group=k, year=y, domestic=dv, imports=iv, exports=ev,
                           apparent=(dv + iv - ev) if (not np.isnan(dv) and not mism) else np.nan,
                           withheld=bool(dsub.withheld.any()) if len(dsub) else True,
                           status='scope mismatch (exports > domestic shipments)' if mism else ('withheld' if np.isnan(dv) else 'ok')))
    tables['benchmark'] = bm
    pd.DataFrame(bm).to_csv(O + 'category_benchmark_2017_2022.csv', index=False)


    # ---- data freshness vs release calendar (guide sections 3, 5, 14)
    fr_rows = []

    def add_fr(name, source, event, lag, last, freq='M', note=''):
        if last is None:
            return
        last = pd.Timestamp(last)
        if freq == 'M':
            exp = expected_month(lag); behind = months_between(last, exp); lastlab, explab = f'{last:%Y-%m}', f'{exp:%Y-%m}'
        elif freq == 'Q':
            behind = None; lastlab, explab = f'{last.to_period("Q")}', ''
        else:
            behind = None; lastlab, explab = f'{last:%Y-%m-%d}', ''
        status = 'n/a' if behind is None else 'current' if behind <= 0 else 'behind by %d m' % behind if behind < 3 else 'STALE (%d m behind)' % behind
        fr_rows.append(dict(series=name, source=source, event=event, release_lag_d=lag, last=lastlab, expected=explab, status=status, note=note))
    add_fr('HS 8481 imports/exports', 'Census', 'customs clearance / export', 36, last_m)
    for k, nm, lag, ev in [('PCU3329133291', 'PPI metal valves', 13, 'producer price'), ('IZ33291', 'Import price metal valves', 17, 'import price'),
                           ('IY33291', 'Export price metal valves', 17, 'export price (DISCONTINUED)'), ('IPMAN', 'Industrial production: manufacturing', 17, 'output'),
                           ('HOUST', 'Housing starts', 18, 'excavation begins'), ('AMTMNO', 'M3 new orders', 33, 'orders placed'), ('TLMFGCONS', 'C30 manufacturing construction', 31, 'work put in place')]:
        if k in fred:
            add_fr(nm, 'FRED', ev, lag, fred[k].index.max(), note='discontinued after 2020-12; deflator now spliced to PPI' if k == 'IY33291' else '')
    add_fr('Rig count (spliced EIA + Baker)', 'Baker Hughes', 'rigs drilling (weekly)', 7, drivers['Rotary rig count (oil+gas)']['s'].index.max(), note=f'weekly data to {baker_w.index.max():%Y-%m-%d}')
    add_fr('EIA rig series in PET.zip (replaced by Baker Hughes)', 'EIA bulk', 'rigs (4/5-week average)', 30, eia_rigs_raw.index.max(), note='bulk zip last updated Apr 2026; EIA posts Sep 2026 on 30 Nov')
    for nm in ['Crude oil field production (kb/d)', 'Dry gas production (MMcf)', 'LNG exports (MMcf)']:
        add_fr('EIA ' + nm, 'EIA bulk', 'monthly volumes', 60, eia[nm].index.max())
    wti = fred['DCOILWTICO']; add_fr('WTI (daily)', 'FRED/EIA', 'spot price', 3, wti.index.max(), freq='D', note='latest month is partial and is excluded from tests')
    add_fr('Federal valve obligations', 'USAspending', 'contract action date', 90, fq.index.max().to_timestamp(how='end'), freq='Q', note=('incomplete quarter(s) excluded: ' + ', '.join(fed_held)) if fed_held else '')
    add_fr('Company revenue (SEC)', 'SEC XBRL', 'recognised revenue', 45, sec.cq.max().to_timestamp(how='end'), freq='Q', note='MWA latest = ' + str(sec[sec.ticker == 'MWA'].cq.max()))
    add_fr('EIA-860M planned generators', 'EIA', 'planned in-service', 30, last_v, freq='D')
    add_fr('SAM.gov valve notices', 'SAM.gov', 'notice posted', 0, sv.posted.max(), freq='D')
    tables['freshness'] = fr_rows
    tables['releases'] = [dict(date=d, source=a, release=b, action=c) for d, a, b, c in RELEASES if pd.Timestamp(d) >= NOW]
    tables['rig_overlap'] = rig_overlap
    built = pd.Timestamp.now().strftime('%Y-%m-%d')
    stamp(figs, built)

    # ---- data inventory
    tables['hsmap'] = hsmap.sort_values(['flow', 'category', 'hs10']).assign(first=lambda d: d['first'].dt.strftime('%Y-%m'), last=lambda d: d['last'].dt.strftime('%Y-%m')).to_dict('records')
    meta = dict(last_trade_month=str(last_m.date()), n_hs_import=int((hsmap.flow == 'imports').sum()), n_hs_export=int((hsmap.flow == 'exports').sum()),
                built=pd.Timestamp.now().strftime('%Y-%m-%d %H:%M'), n_tests=int(allt.p.notna().sum()))
    json.dump(clean(dict(figs=figs, tables=tables, meta=meta)), open(O + 'report_data.json', 'w'))
    print('figs', len(figs), 'tests', meta['n_tests'], 'robust pairs', len(tables['robust']), 'last', meta['last_trade_month'])


if __name__ == '__main__':
    main()
```

## ferc_pipelines.py

```python
"""Parse FERC 'Approved Major Pipeline Projects (1997-present)' (page tables saved by Playwright) into one project table.

Input: data/public_data/projects/ferc_approved_pipelines.tsv (table index, then row cells) and the container id of each table,
which encodes the approval-year tab: '<group>-tab-content-K' where the group spans six years counting down from its first year.
Output: out/projects_ferc_pipelines.csv (approval_year, docket, applicant, project, state, filed, completed, miles, mmcfd, hp).
"""
import json
import os
import re

import pandas as pd

H = os.path.dirname(os.path.abspath(__file__))
SRC = os.path.join(H, '..', 'data', 'public_data', 'projects', 'ferc_approved_pipelines.tsv')
# container id per table index, captured from the page on 2026-11-18 (same order as the tables in SRC)
IDS = ('0:natural-gas-approved-projects--tab-content-0|1:natural-gas-approved-projects--tab-content-1|2:natural-gas-approved-projects--tab-content-2|'
       '3:natural-gas-approved-projects--tab-content-3|4:natural-gas-approved-projects--tab-content-4|5:natural-gas-approved-projects--tab-content-5|'
       + '|'.join(f'{i}:2020-{k}' for i, k in zip(range(6, 12), range(6)))
       + '|' + '|'.join(f'{i}:2014-{k}' for i, k in zip(range(12, 24), [0, 0, 1, 1, 2, 2, 3, 3, 4, 4, 5, 5]))
       + '|' + '|'.join(f'{i}:2008-{k}' for i, k in zip(range(24, 32), [0, 1, 2, 3, 3, 4, 5, 5]))
       + '|' + '|'.join(f'{i}:2002-{k}' for i, k in zip(range(32, 42), [0, 0, 1, 1, 2, 3, 3, 4, 4, 5])))


def year_of(tag):
    if tag.startswith('natural-gas-approved-projects'):
        return 2026 - int(tag.rsplit('-', 1)[1])
    first, k = tag.split('-')
    return int(first) - int(k)


YEAR = {int(i): year_of(t) for i, t in (x.split(':') for x in IDS.split('|'))}
raw = open(SRC).read()
raw = json.loads(raw) if raw.startswith('"') else raw
def n(x):
    """Numeric cell. Multi-docket projects list one value per docket in the same cell ('2,700 860'): sum them."""
    parts = [float(p.replace(',', '')) for p in re.findall(r'\d[\d,]*\.?\d*', x)]
    return sum(parts) if parts else None


def dt(x):
    return pd.to_datetime(x, errors='coerce', format='mixed')


rows = []
for line in raw.split('\n')[1:]:
    c = line.split('\t')
    if len(c) < 2 or c[1].startswith('Docket'):
        continue
    ti = int(c[0])
    if len(c) == 10:  # 2021+ layout: docket, applicant, project, state, filing date, completion date, miles, MMcf/d, HP
        rows.append(dict(approval_year=YEAR[ti], issued=pd.NaT, docket=c[1], project=f'{c[2]}, {c[3]}', state=c[4], filed=dt(c[5]),
                         completed=dt(c[6]), miles=n(c[7]), mmcfd=n(c[8]), hp=n(c[9])))
    elif len(c) == 9:  # 1997-2020 layout: docket, company/project, MMcf/d, miles, HP, states, filing date, issued (approval) date
        rows.append(dict(approval_year=YEAR[ti], issued=dt(c[8]), docket=c[1], project=c[2], state=c[6], filed=dt(c[7]),
                         completed=pd.NaT, miles=n(c[4]), mmcfd=n(c[3]), hp=n(c[5])))
    # other lengths: tables flattened into one text cell; their rows also appear in the clean sub-table, so they are skipped
d = pd.DataFrame(rows).drop_duplicates(['docket', 'project', 'filed'])
# source typos: three rows report > 10,000 MMcf/d (e.g. Sentinel Expansion 142,000), above any US pipeline project; set missing, not guessed
d.loc[d.mmcfd > 10000, 'mmcfd'] = None
# where the issued date exists, it decides the approval year (the tab and the date must agree)
mismatch = d.issued.notna() & (d.issued.dt.year != d.approval_year)
print('issued-date year differs from tab year:', int(mismatch.sum()))
d.to_csv(os.path.join(H, 'out', 'projects_ferc_pipelines.csv'), index=False)
print(len(d), 'projects;', d.approval_year.min(), '-', d.approval_year.max())
print(d.groupby('approval_year').agg(n=('docket', 'size'), miles=('miles', 'sum'), hp=('hp', 'sum')).round(0).to_string())
# sanity: approval year must lie between filing year and completion year
bad = d[(d.filed.dt.year > d.approval_year) | (d.completed.dt.year < d.approval_year)]
print('rows where approval year is outside filing..completion:', len(bad), 'of', len(d))
print('median filing->approval (days, 1997-2020):', (d.issued - d.filed).dt.days.median(),
      '| median filing->completion (days, 2021+):', (d.completed - d.filed).dt.days.median())
```

## feynman_audit.py

```python
"""Feynman audit of the Step 3h chain tests (2026-11-19).

Re-uses the exact series and test function of chain_tests.py (its source is executed up to the test loop, so
nothing in out/chains/ is overwritten) and runs checks the Step 3h run and the external Copilot re-audit did not:

  P1  Known-answer test: does the method invent a lead when the true lag is zero?
      (driver = yoy of a quarterly level, outcome = yoy of a 4-quarter SUM -> the outcome is a 4q moving average,
       mechanically delayed by ~1.5 q relative to the driver)
  P2  Matched transforms: re-test each Established link with driver and outcome on the same transform.
  P3  COVID mask that actually covers the contamination (4q sums + yoy + lag spread a 2020Q2 shock to 2022Q1).
  P4  Leave-one-episode-out: 2015-16 oil bust, 2020-22 COVID swing, 2023-25.
  P5  Pseudo-replication: how many independent facts are the five rig links?

Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_audit.py
Writes out/feynman/p1_p5.csv
"""
import os
import re

import numpy as np
import pandas as pd

HERE = os.path.dirname(os.path.abspath(__file__))
src = open(os.path.join(HERE, 'chain_tests.py')).read()
src = src[:src.index('\nrows = []\ncovid')]  # series + test machinery only; no test loop, no CSV write
NS_ = {'__file__': os.path.join(HERE, 'chain_tests.py'), '__name__': 'chain_src'}
exec(compile(src, 'chain_tests.py', 'exec'), NS_)
S, test, qs, yoy_flow, yoy_level, rigs, F, QIX = (NS_[k] for k in
                                                   ['S', 'test', 'qs', 'yoy_flow', 'yoy_level', 'rigs', 'F', 'QIX'])
OUT = os.path.join(HERE, 'out', 'feynman') + '/'
os.makedirs(OUT, exist_ok=True)
rows = []


def run(tag, lid, drv, out, lags, start, mask_extra=None):
    base = QIX >= start
    if mask_extra is not None:
        base = base & mask_extra
    a = test(drv, out, list(lags), base)
    rows.append(dict(check=tag, id=lid, driver=drv, outcome=out, **a))
    return a


# ---------------------------------------------------------------- P1 known-answer test (true lag = 0)
rq = qs(rigs, 'mean')
rng = np.random.default_rng(7)
for k, noise in enumerate([0.0, 0.10, 0.25]):
    # outcome responds to rigs in the SAME quarter (elasticity 1), plus multiplicative noise
    y = rq * np.exp(rng.normal(0, noise, len(rq)))
    S[f'SYNTH lag0 noise{noise}'] = yoy_flow(y)            # outcome transformed as a flow (as A2/A3/J2/M3/V1)
    S[f'SYNTH lag0 noise{noise}, level yoy'] = yoy_level(y)  # same outcome, matched transform
    run('P1 known answer (true lag 0), flow transform', f'SYN{k}', 'Rig count', f'SYNTH lag0 noise{noise}', range(0, 4), '2014-01-01')
    run('P1 known answer (true lag 0), matched transform', f'SYN{k}m', 'Rig count', f'SYNTH lag0 noise{noise}, level yoy', range(0, 4), '2014-01-01')

# ---------------------------------------------------------------- P2 matched transforms
S['Rig count (4q avg)'] = yoy_flow(rq)                    # yoy of 4q sum of quarterly means = yoy of 4q average
S['Housing starts (4q avg)'] = yoy_flow(qs(F['HOUST'], 'mean'))
EST = [('A2', 'MRC upstream sales (real)', '2014-01-01'), ('A3', 'Steel ball valve imports (units)', '2014-01-01'),
       ('J2', 'DXP revenue (real)', '2014-01-01'), ('M3', 'Flowserve bookings (real)', '2009-01-01'),
       ('V1', 'MRC valve sales (real)', '2014-01-01')]
for lid, out, st in EST:
    run('P2 as published', lid, 'Rig count', out, range(0, 4 if lid != 'M3' else 5), st)
    run('P2 matched (driver 4q avg)', lid, 'Rig count (4q avg)', out, range(0, 4 if lid != 'M3' else 5), st)
run('P2 as published', 'R4', 'Housing starts', 'Plumbing wholesaler sales (real)', range(1, 5), '2010-01-01')
run('P2 matched (driver 4q avg)', 'R4', 'Housing starts (4q avg)', 'Plumbing wholesaler sales (real)', range(0, 5), '2010-01-01')
run('P2 matched (driver 4q avg)', 'F2', 'Housing starts (4q avg)', 'Plumbing wholesaler sales (real)', range(0, 5), '2014-01-01')

# ---------------------------------------------------------------- P3 full COVID mask, P4 episodes
covid_full = ~((QIX >= '2020-01-01') & (QIX < '2022-04-01'))
bust = ~((QIX >= '2015-01-01') & (QIX < '2017-01-01'))
late = ~(QIX >= '2023-01-01')
ALL = EST + [('R4', 'Plumbing wholesaler sales (real)', '2010-01-01')]
for lid, out, st in ALL:
    drv = 'Housing starts' if lid == 'R4' else 'Rig count'
    lags = range(1, 5) if lid == 'R4' else range(0, 5 if lid == 'M3' else 4)
    run('P3 mask 2020Q1-2022Q1', lid, drv, out, lags, st, covid_full)
    run('P4 drop 2015-16 bust', lid, drv, out, lags, st, bust)
    run('P4 drop 2020-22 AND 2015-16', lid, drv, out, lags, st, covid_full & bust)
    run('P4 drop 2023+', lid, drv, out, lags, st, late)

R = pd.DataFrame(rows)
R.to_csv(OUT + 'p1_p5.csv', index=False)
pd.set_option('display.width', 250)
print(R.round(3).to_string(index=False))

# ---------------------------------------------------------------- P5 pseudo-replication
outs = {lid: S[o] for lid, o, _ in EST}
M = pd.concat(outs, axis=1).loc['2014-01-01':]
C = M.corr()
print('\nP5 correlation of the five rig-link outcomes (yoy, 2014+, pairwise):\n', C.round(2))
ev = np.linalg.eigvalsh(C.fillna(0).values)
print('eigenvalues', ev.round(2), ' first-PC share', round(ev[-1] / ev.sum(), 2),
      ' effective number of tests (Nyholt)', round(1 + (len(ev) - 1) * (1 - np.var(ev, ddof=1) / len(ev)), 2))
C.to_csv(OUT + 'p5_outcome_corr.csv')
```

## feynman_dc.py

```python
"""Data centers: state panel with a weather-adjusted electricity-load proxy (pre-registered in FEYNMAN_AUDIT_PROGRESS.md Â§E).

Driver  : state yoy(4q-sum COMMERCIAL electricity sales) - yoy(4q-sum RESIDENTIAL sales)  [EIA ELEC bulk]
Outcome : state-of-destination imports, HS 848180 (and 848190), value, yoy of 4q sums
Model   : outcome(s,t) = beta * driver(s,t+k) [+ gamma * d rigs(s,t)] + FE(state) + FE(quarter); permutation across states
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_dc.py
Needs out/feynman/eia_retail_sales_state_monthly.csv and out/feynman/rigs_by_state_monthly.csv.
"""
import json
import os

import matplotlib

matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

import prep

HERE = os.path.dirname(os.path.abspath(__file__))
OUT = os.path.join(HERE, 'out', 'feynman') + '/'
FIG = os.path.normpath(os.path.join(HERE, '..', 'reports', 'figures')) + '/'
RNG = np.random.default_rng(20261120)
E = pd.read_csv(OUT + 'eia_retail_sales_state_monthly.csv', index_col=0, parse_dates=True)
SR = pd.read_csv(OUT + 'rigs_by_state_monthly.csv', index_col=0, parse_dates=True)


def yoy4(q):
    s = q.rolling(4, min_periods=4).sum()
    return (np.log(s) - np.log(s.shift(4))) * 100


def twd(M):
    M = M.copy()
    for _ in range(60):
        M = M.sub(M.mean(axis=0), axis=1)
        M = M.sub(M.mean(axis=1), axis=0)
    return M


def state_imports(hs6):
    j = json.load(open(prep.D + f'census_api/trade_geo/state_{hs6}.json'))
    d = pd.DataFrame(j[1:], columns=j[0])
    d['v'] = pd.to_numeric(d.GEN_VAL_MO, errors='coerce')
    d['date'] = pd.to_datetime(d.time)
    d = d[d.STATE.str.match(r'^[A-Z]{2}$') & ~d.STATE.isin(['XX', 'PR', 'VI', 'DC'])]
    return d.pivot_table(index='date', columns='STATE', values='v', aggfunc='sum').resample('QS').sum(min_count=3)


def sector(sec):
    M = E[[c for c in E.columns if c.endswith('_' + sec)]].copy()
    M.columns = [c.split('_')[0] for c in M.columns]
    return M.resample('QS').sum(min_count=3)


COM, RES = sector('COM'), sector('RES')
DCX = yoy4(COM) - yoy4(RES)       # weather-adjusted commercial (data-center) load growth
RESX = yoy4(RES)                  # placebo driver
RIGX = (SR.resample('QS').mean().rolling(4).mean() - SR.resample('QS').mean().rolling(4).mean().shift(4)) / 100


def fit(Y, X, Z=None):
    ok = Y.notna() & X.notna()
    if Z is not None:
        ok &= Z.notna()
    yy, xx = twd(Y.where(ok)), twd(X.where(ok))
    m = yy.notna() & xx.notna()
    if Z is None:
        return float((yy[m] * xx[m]).sum().sum() / (xx[m] ** 2).sum().sum())
    zz = twd(Z.where(ok))
    m &= zz.notna()
    A = np.column_stack([xx.values[m.values], zz.values[m.values]])
    return float(np.linalg.lstsq(A, yy.values[m.values], rcond=None)[0][0])


def run(label, hs6='848180', k=4, drv=DCX, drop=('TX',), end='2026-04-01', rigctl=False, min_q=5e6, nperm=1000):
    V = state_imports(hs6).loc['2013-01-01':end]
    st = V.mean()[V.mean() > min_q].index.difference(list(drop)).intersection(drv.columns)
    Y = V[st].apply(lambda s: yoy4(s.where(s > 0))).loc['2015-01-01':end]
    X = drv[st].shift(-k).reindex(Y.index)  # driver k quarters AFTER t
    Z = RIGX.reindex(columns=st, fill_value=0).reindex(Y.index) if rigctl else None
    b = fit(Y, X, Z)
    perm = []
    for _ in range(nperm):
        p = list(RNG.permutation(X.columns))
        Xp = X[p].copy()
        Xp.columns = X.columns
        perm.append(fit(Y, Xp, Z))
    perm = np.array(perm)
    r = dict(spec=label, hs6=hs6, k=k, states=len(st), beta=b, p_perm=(np.sum(perm >= b) + 1) / (nperm + 1),
             band_lo=np.percentile(perm, 2.5), band_hi=np.percentile(perm, 97.5), n=int(Y.notna().sum().sum()))
    print({kk: (round(v, 4) if isinstance(v, float) else v) for kk, v in r.items()}, flush=True)
    return r


rows = [run('PRIMARY excl. TX, k=4')]
for k in (-4, 0, 2, 6, 8):
    rows.append(run(f'excl. TX, k={k}', k=k))
rows += [run('excl. TX, k=4, + in-state rig control (â‰¤2024Q1)', rigctl=True, end='2024-01-01'),
         run('excl. TX, k=4, â‰¤2024Q1 without rig control (same sample)', end='2024-01-01'),
         run('excl. TX + oil states (ND, WY, OK, NM, LA), k=4', drop=('TX', 'ND', 'WY', 'OK', 'NM', 'LA')),
         run('excl. TX and VA, k=4', drop=('TX', 'VA')),
         run('excl. TX, k=4, outcome HS 848190 parts', hs6='848190', min_q=1e6),
         run('PLACEBO driver: residential sales only, k=4', drv=RESX),
         run('incl. TX, k=4', drop=())]
R = pd.DataFrame(rows)
R.to_csv(OUT + 'dc_state_panel.csv', index=False)

# ------------------------------------------------------------------ figure
C = dict(surface='#fcfcfb', ink='#0b0b0b', ink2='#52514e', muted='#898781', grid='#e1e0d9', axis='#c3c2b7', s1='#2a78d6', s2='#eb6834')
plt.rcParams.update({'figure.facecolor': C['surface'], 'axes.facecolor': C['surface'], 'savefig.facecolor': C['surface'],
                     'font.family': ['Helvetica Neue', 'Arial', 'DejaVu Sans'], 'font.size': 9, 'axes.edgecolor': C['axis'],
                     'xtick.color': C['muted'], 'ytick.color': C['muted'], 'axes.labelcolor': C['ink2'], 'axes.grid': True,
                     'grid.color': C['grid'], 'grid.linewidth': 0.6, 'axes.spines.top': False, 'axes.spines.right': False,
                     'axes.titlesize': 9.5, 'axes.titleweight': 'bold', 'axes.titlelocation': 'left', 'lines.linewidth': 2})
fig, ax = plt.subplots(1, 3, figsize=(15, 4.4), gridspec_kw={'width_ratios': [1.25, 1, 1.15]})
# (a) national levels, indexed 2014 = 100, log scale
c30 = prep.load_c30_private()['Data center'].resample('YS').mean()
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date'])
imp = t[t.flow == 'imports']
bf = imp[imp.hs10.isin(['8481803030', '8481803075'])].groupby('date').qty.sum().resample('YS').sum()
allv = imp.groupby('date').value.sum().resample('YS').sum()
idx = lambda s: s.loc['2014':'2025'] / s.loc['2014'].iloc[0] * 100
a = ax[0]
a.plot(idx(c30).index.year, idx(c30).values, color=C['s1'], marker='o', ms=4, label='C30 data-center construction ($)')
a.plot(idx(bf).index.year, idx(bf).values, color=C['s2'], marker='o', ms=4, label='iron+steel butterfly valve imports (units)')
a.set_yscale('log')
a.set_ylabel('index, 2014 = 100 (log scale)')
a.legend(loc='upper left', fontsize=7.5, frameon=False)
a.set_title('National: a one-way boom vs a cyclical valve series')
# (b) beta by k
kk = R[R.spec.str.startswith('excl. TX, k=') | R.spec.str.startswith('PRIMARY')].copy()
kk = kk[~kk.spec.str.contains('rig|848190|â‰¤2024', regex=True)].sort_values('k')
b = ax[1]
b.fill_between(kk.k, kk.band_lo, kk.band_hi, color=C['grid'], alpha=0.8, lw=0, label='95% permutation band (no effect)')
b.plot(kk.k, kk.beta, color=C['s1'], marker='o', ms=5, label='estimate')
for _, r in kk.iterrows():
    b.annotate(f'p {r.p_perm:.3f}', (r.k, r.beta), textcoords='offset points', xytext=(4, 6), fontsize=7.5, color=C['ink2'])
b.axhline(0, color=C['axis'], lw=0.8)
b.axvline(0, color=C['axis'], lw=0.8)
b.set_xlabel('k: driver measured k quarters AFTER the imports')
b.set_ylabel('Î²: pp import growth per pp load growth')
b.legend(loc='lower left', fontsize=7.5, frameon=False)
b.set_title('State panel (excl. TX): imports vs data-center load at t+k')
# (c) state scatter, cumulative 2019 -> 2025
V = state_imports('848180')
g_imp = (V.loc['2025'].sum() / V.loc['2019'].sum() - 1) * 100
g_com = (COM.loc['2025'].sum() / COM.loc['2019'].sum() - 1) * 100 - (RES.loc['2025'].sum() / RES.loc['2019'].sum() - 1) * 100
S_ = pd.concat([g_com, g_imp], axis=1, keys=['load', 'imp']).dropna()
S_ = S_[V.mean().reindex(S_.index) > 5e6]
c = ax[2]
c.scatter(S_.load, S_.imp, s=36, color=C['s1'], edgecolor=C['surface'], linewidth=1.5, zorder=3)
for stt in ['VA', 'OR', 'AZ', 'OH', 'GA', 'NE', 'TX', 'ND', 'IL', 'CA', 'NY']:
    if stt in S_.index:
        c.annotate(stt, (S_.load[stt], S_.imp[stt]), textcoords='offset points', xytext=(4, 3), fontsize=7.5, color=C['ink2'])
rho = S_.load.corr(S_.imp, method='spearman')
c.axhline(0, color=C['axis'], lw=0.8)
c.axvline(0, color=C['axis'], lw=0.8)
c.set_xlabel('commercial minus residential sales growth 2019â†’2025, pp')
c.set_ylabel('HS 848180 import value growth 2019â†’2025, %')
c.set_title(f'States 2019â†’2025 (Spearman {rho:.2f}; exploratory)')
fig.tight_layout()
fig.savefig(FIG + 'f5_data_centers.png', dpi=130)
print('Spearman states', round(rho, 2), 'n', len(S_))


# ------------------------------------------------------------------ exploratory long differences (NOT pre-registered;
# added after the primary quarterly panel was null). One observation per state; TX excluded; 9 windows x 6 HS6 lines.
from scipy.stats import spearmanr
rows = []
WIN = [('2016', '2019'), ('2017', '2021'), ('2018', '2024'), ('2018', '2025'), ('2019', '2024'), ('2019', '2025'),
       ('2020', '2025'), ('2021', '2025'), ('2016', '2025')]
COMm = E[[c for c in E.columns if c.endswith('_COM')]].rename(columns=lambda c: c.split('_')[0])
RESm = E[[c for c in E.columns if c.endswith('_RES')]].rename(columns=lambda c: c.split('_')[0])
for h in ['848180', '848190', '848110', '848120', '848130', '848140']:
    V = state_imports(h).drop(columns=['TX'], errors='ignore')
    for a_, b_ in WIN:
        g = lambda M: (M.loc[b_].sum() / M.loc[a_].sum() - 1) * 100
        D = pd.concat([g(V), g(COMm) - g(RESm), g(RESm)], axis=1, keys=['imp', 'dc', 'res']).replace([np.inf, -np.inf], np.nan).dropna()
        D = D[V.loc[a_:b_].mean().reindex(D.index) > (5e6 if h == '848180' else 1e6)]
        r1, p1 = spearmanr(D.imp, D.dc)
        r2, p2 = spearmanr(D.imp, D.res)
        rows.append(dict(hs6=h, window=f'{a_}â†’{b_}', n=len(D), rho_dc=r1, p_dc=p1, rho_res_placebo=r2, p_res=p2))
LD = pd.DataFrame(rows)
LD.to_csv(OUT + 'dc_long_difference.csv', index=False)
print(LD.round(3).to_string(index=False))
d8 = LD[LD.hs6 == '848180']
fig, ax = plt.subplots(figsize=(8.6, 3.8))
x = np.arange(len(d8))
ax.bar(x - 0.2, d8.rho_dc, width=0.38, color=C['s1'], label='data-center load (commercial âˆ’ residential growth)')
ax.bar(x + 0.2, d8.rho_res_placebo, width=0.38, color=C['muted'], label='placebo: residential load growth')
for xi, r_, p_ in zip(x, d8.rho_dc, d8.p_dc):
    ax.text(xi - 0.2, r_ + (0.02 if r_ >= 0 else -0.06), f'p {p_:.3f}', ha='center', fontsize=7, color=C['ink2'])
ax.set_xticks(x)
ax.set_xticklabels(d8.window, fontsize=8)
ax.axhline(0, color=C['axis'], lw=0.8)
ax.grid(axis='x', visible=False)
ax.set_ylabel('Spearman Ï across states')
ax.set_xlabel('window (start â†’ end year); 2016â†’2019 is before the data-center boom')
ax.legend(loc='lower left', bbox_to_anchor=(0, 1.0), ncol=2, fontsize=7.5, frameon=False, borderaxespad=0.2)
ax.set_title('Exploratory: state valve-import growth (HS 848180, excl. TX) vs load growth', pad=22)
fig.tight_layout()
fig.savefig(FIG + 'f6_dc_long_difference.png', dpi=130)
```

## feynman_dc_lead.py

```python
"""Exploratory (not pre-registered), 2026-11-19: is 'butterfly/actuator imports lead C30 data-center spending' specific to
data centers, or is it the common cycle? Placebo: the same imports-lead test against every other C30 private category.
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_dc_lead.py
"""
import os

import numpy as np
import pandas as pd

HERE = os.path.dirname(os.path.abspath(__file__))
src = open(os.path.join(HERE, 'chain_tests.py')).read()
src = src[:src.index('\nrows = []\ncovid')]
NS_ = {'__file__': os.path.join(HERE, 'chain_tests.py'), '__name__': 'chain_src'}
exec(compile(src, 'chain_tests.py', 'exec'), NS_)
qs, yoy_flow, F, units, prep, rigs = (NS_[k] for k in ['qs', 'yoy_flow', 'F', 'units', 'prep', 'rigs'])

avg = lambda s: yoy_flow(qs(s, 'mean'))
real = lambda s: yoy_flow(qs(s, 'mean') / qs(F['PPIACO'], 'mean').reindex(qs(s, 'mean').index) * 100)
c30 = prep.load_c30_private()
c30 = pd.DataFrame(c30) if isinstance(c30, dict) else c30
print('C30 categories:', list(c30.columns))
IMPS = {'iron butterfly': units('8481803030'), 'electric actuators': units('8481809025')}
CYC = pd.concat({'IPMAN': avg(F['IPMAN']), 'WTI': avg(F['DCOILWTICO']), 'rigs': avg(rigs)}, axis=1)


def resid(y, X):
    d = pd.concat([y, X], axis=1).dropna()
    A = np.column_stack([np.ones(len(d)), d.iloc[:, 1:].values])
    b = np.linalg.lstsq(A, d.iloc[:, 0].values, rcond=None)[0]
    return pd.Series(d.iloc[:, 0].values - A @ b, index=d.index)


def lead_r(imp, c, mask=False, K=8):
    best = (None, -9, 0)
    for k in range(1, K + 1):   # imports at t-k vs C30 at t
        d = pd.concat([imp.shift(k), c], axis=1).dropna()
        d = d[d.index >= '2015-01-01']
        if mask:
            d = d[~((d.index >= '2020-01-01') & (d.index <= '2022-01-01'))]
        if len(d) < 15:
            continue
        r = d.iloc[:, 0].corr(d.iloc[:, 1])
        if r > best[1]:
            best = (k, r, len(d))
    return best


rows = []
for cat in c30.columns:
    c = real(c30[cat])
    if c.dropna().shape[0] < 20:
        continue
    for iname, imp in IMPS.items():
        for spec in ('raw', 'exCOVID', 'cycle-residual'):
            if spec == 'cycle-residual':
                k, r, n = lead_r(resid(imp, CYC), resid(c, CYC))
            else:
                k, r, n = lead_r(imp, c, mask=(spec == 'exCOVID'))
            rows.append(dict(category=cat, imports=iname, spec=spec, best_k=k, r=r, n=n))
R = pd.DataFrame(rows)
R.to_csv(os.path.join(HERE, 'out', 'feynman', 'dc_lead_placebo.csv'), index=False)
W = R.pivot_table(index=['category'], columns=['imports', 'spec'], values='r').round(2)
pd.set_option('display.width', 250)
print(W.sort_values(('iron butterfly', 'raw'), ascending=False).to_string())
for iname in IMPS:
    for spec in ('raw', 'exCOVID', 'cycle-residual'):
        s = R[(R.imports == iname) & (R.spec == spec)].set_index('category').r
        dc = s.get('Data center', np.nan)
        print(f'{iname:18s} {spec:15s} DC r={dc:.2f}  rank {int((s > dc).sum()) + 1}/{len(s)}  median other={s.drop("Data center", errors="ignore").median():.2f}')
```

## feynman_dc_runner.py

```python
"""Exploratory, 2026-11-19, prompted by field interviews (DC valves: 'strangers' ~1k units/yr became 'runners' ~10k units/month).
Fit monthly log import units on log rigs + log IPMAN over 2013-2019 (pre-boom), project forward, report the gap.
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_dc_runner.py"""
import os
import numpy as np, pandas as pd
HERE = os.path.dirname(os.path.abspath(__file__))
src = open(os.path.join(HERE, 'chain_tests.py')).read(); src = src[:src.index('\nrows = []\ncovid')]
NS_ = {'__file__': os.path.join(HERE, 'chain_tests.py'), '__name__': 'chain_src'}
exec(compile(src, 'chain_tests.py', 'exec'), NS_)
imp, F, rigs, prep = (NS_[k] for k in ['imp', 'F', 'rigs', 'prep'])
c30 = prep.load_c30_private(); c30 = pd.DataFrame(c30) if isinstance(c30, dict) else c30
rg = rigs.copy(); rg.index = pd.DatetimeIndex(rg.index); rg = rg.resample('MS').mean().interpolate()
X = pd.concat({'rigs': np.log(rg), 'ipman': np.log(F['IPMAN'].resample('MS').mean())}, axis=1)
LINES = {'iron butterfly': ['8481803030'], 'steel butterfly': ['8481803075'], 'iron+steel butterfly': ['8481803030', '8481803075'],
         'placebo: steel ball': ['8481803070'], 'placebo: steel gate': ['8481803055'], 'placebo: iron check': ['8481302010']}
rows = []
for nm, hs in LINES.items():
    q = imp[imp.hs10.isin(hs)].groupby('date').qty.sum()
    y = np.log(q.rolling(12).sum())
    d = pd.concat([y.rename('y'), X.shift(3)], axis=1).dropna()   # drivers lead 3 months (WTI/rig lead found earlier)
    tr = d[(d.index >= '2013-12-01') & (d.index <= '2019-12-01')]
    A = np.column_stack([np.ones(len(tr)), tr[['rigs', 'ipman']].values])
    b = np.linalg.lstsq(A, tr.y.values, rcond=None)[0]
    pred = b[0] + d[['rigs', 'ipman']].values @ b[1:]
    gap = pd.Series(d.y.values - pred, index=d.index)
    sd_in = gap[tr.index].std()
    for yr in [2019, 2021, 2023, 2024, 2025, 2026]:
        g = gap[gap.index.year == yr]
        if len(g):
            rows.append(dict(line=nm, year=yr, gap_pct=100 * (np.exp(g.iloc[-1]) - 1), z=g.iloc[-1] / sd_in))
    first = gap[(gap.index >= '2020-01-01') & (gap > 2 * sd_in)]
    rows.append(dict(line=nm, year='first month >2sd after 2020', gap_pct=np.nan, z=np.nan, note=str(first.index[0].date()) if len(first) else 'never'))
R = pd.DataFrame(rows)
R.to_csv(os.path.join(HERE, 'out', 'feynman', 'dc_runner_gap.csv'), index=False)
pd.set_option('display.width', 200)
print(R.round(2).to_string(index=False))
```

## feynman_designs.py

```python
"""Stronger identification designs on data already on disk (Feynman audit, 2026-11-19).

Group labels below were fixed from the HS10 descriptions BEFORE any estimate was run (see FEYNMAN_AUDIT.md).

  P6  Monthly lead-lag of rigs / WTI vs steel ball valve imports (resolution the quarterly test cannot give).
  S1  Exposure panel over 61 HS10 import lines, quarter fixed effects absorb the common cycle.
      Prediction: OG lines load on rigs, residential lines on housing starts, fluid-power lines on manufacturing
      output; off-diagonal loadings ~0.  Inference: permute group labels across lines (keeps the time structure).
  S2  Origin split for steel ball valves: China vs non-China units, China duty rate (tariff confound for A3).
  S3  State panel: state-of-destination imports of HS 848180 vs in-state rig count, quarter + state FE.
      Inference: randomisation of whole rig histories across states.

Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_designs.py
Writes out/feynman/*.csv
"""
import json
import os

import numpy as np
import pandas as pd

import prep

HERE = os.path.dirname(os.path.abspath(__file__))
OUT = os.path.join(HERE, 'out', 'feynman') + '/'
os.makedirs(OUT, exist_ok=True)
RNG = np.random.default_rng(20261119)
F = prep.load_fred()
EIA = prep.load_eia()
rigs_m, _ = prep.rigs_spliced(EIA['Rotary rigs, oil+gas (count)'], prep.load_baker_weekly())
rigs_m.index = pd.DatetimeIndex(rigs_m.index)

OG = ['8481803055', '8481803060', '8481803065', '8481803070', '8481803090', '8481302090', '8481909081',
      '8481903000']  # steel HD-op gate/globe/plug/ball/other, steel check, steel forgings, iron/steel parts
RES = ['8481801020', '8481801030', '8481801040', '8481805060', '8481809010', '8481301010', '8481801050', '8481901000',
       '8481809045']  # copper faucets/stops, faucets nesoi, ballcocks, low-pressure copper, copper parts, thermostatic
FP = ['8481200010', '8481200020', '8481200030', '8481200040', '8481200050', '8481200060', '8481200070', '8481200080',
      '8481100020', '8481100040', '8481100060']  # hydraulic / pneumatic fluid-power valves


def q_sum(s):
    return s.resample('QS').sum(min_count=3)


def yoy4(q):  # yoy log change of 4-quarter sums (or 4q averages)
    s = q.rolling(4, min_periods=4).sum()
    return (np.log(s) - np.log(s.shift(4))) * 100


t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date'])
imp = t[t.flow == 'imports'].pivot_table(index='date', columns='hs10', values='qty', aggfunc='sum').sort_index()
imp = imp.where(imp > 0)

# ------------------------------------------------------------------ P6 monthly lead-lag
def m3yoy(s):
    s = s.rolling(3, min_periods=3).sum()
    return (np.log(s) - np.log(s.shift(12))) * 100


ball = m3yoy(imp['8481803070'])
drv = {'rigs': m3yoy(rigs_m.resample('MS').mean()), 'WTI': m3yoy(F['DCOILWTICO'].resample('MS').mean())}
rows = []
for name, x in drv.items():
    for k in range(-9, 13):  # k>0: driver leads imports by k months
        d = pd.concat([ball, x.shift(k)], axis=1).loc['2014-01-01':'2026-09-01'].dropna()
        dd = d.diff(3).dropna()  # 3-month change of the yoy: removes the shared slow swing, sharpens timing
        rows.append(dict(driver=name, lead_months=k, r_yoy=d.corr().iloc[0, 1], r_diff=dd.corr().iloc[0, 1], n=len(d)))
P6 = pd.DataFrame(rows)
P6.to_csv(OUT + 'p6_monthly_leadlag.csv', index=False)
for name in drv:
    g = P6[P6.driver == name]
    print(f'P6 {name} -> steel ball imports: peak r_yoy at lead {int(g.loc[g.r_yoy.idxmax(), "lead_months"])} m '
          f'(r {g.r_yoy.max():.2f}); peak r_diff at lead {int(g.loc[g.r_diff.idxmax(), "lead_months"])} m (r {g.r_diff.max():.2f})')
print(P6.pivot(index='lead_months', columns='driver', values=['r_yoy', 'r_diff']).round(2).to_string())

# ------------------------------------------------------------------ S1 exposure panel
Y = imp.loc['2013-01-01':].apply(q_sum).apply(yoy4).loc['2014-01-01':'2026-07-01']
Y = Y.loc[:, Y.notna().sum() >= 40]
D = pd.DataFrame({'rigs': yoy4(rigs_m.resample('QS').mean()), 'starts': yoy4(F['HOUST'].resample('QS').mean()),
                  'ipman': yoy4(F['IPMAN'].resample('QS').mean())}).reindex(Y.index)
D = (D - D.mean()) / D.std()  # standardised drivers: coefficients comparable across drivers
covid = (Y.index >= '2020-01-01') & (Y.index < '2022-04-01')


def two_way_demean(M):  # line FE + quarter FE on an unbalanced panel (iterate)
    M = M.copy()
    for _ in range(50):
        M = M.sub(M.mean(axis=0), axis=1)
        M = M.sub(M.mean(axis=1), axis=0)
    return M


_cache = {}


def s1_fit(groups, lag, drop_covid=False):
    key = (lag, drop_covid)
    if key not in _cache:
        Yl = Y.copy()
        if drop_covid:
            Yl[covid] = np.nan
        Dl = D.shift(lag)
        Yl[Dl.isna().any(axis=1)] = np.nan
        Yd = two_way_demean(Yl)
        mask = Yd.notna()
        _cache[key] = (Yl, Dl, Yd, mask)
    Yl, Dl, Yd, mask = _cache[key]
    names, X = [], []
    for g, members in groups.items():
        ind = pd.Series(Yl.columns.isin(members).astype(float), index=Yl.columns)
        for dname in ['rigs', 'starts', 'ipman']:
            M = pd.DataFrame(np.outer(Dl[dname].fillna(0).values, ind.values), index=Yl.index, columns=Yl.columns)
            X.append(two_way_demean(M.where(mask)).values[mask.values])  # same FE absorption on the same cells
            names.append(f'{g}x{dname}')
    b = np.linalg.lstsq(np.column_stack(X), Yd.values[mask.values], rcond=None)[0]
    return dict(zip(names, b))


def s1(lag=0, drop_covid=False, nperm=500):
    groups = {'OG': OG, 'RES': RES, 'FP': FP}
    groups = {g: [c for c in m if c in Y.columns] for g, m in groups.items()}
    est = s1_fit(groups, lag, drop_covid)
    diag = est['OGxrigs'] + est['RESxstarts'] + est['FPxipman']
    off = sum(v for k, v in est.items() if k not in ('OGxrigs', 'RESxstarts', 'FPxipman')) / 6
    stat = diag / 3 - off  # mean diagonal minus mean off-diagonal
    cols = list(Y.columns)
    sizes = {g: len(m) for g, m in groups.items()}
    perm_stats, perm_est = [], []
    for _ in range(nperm):
        sh = list(RNG.permutation(cols))
        pg, i = {}, 0
        for g, n in sizes.items():
            pg[g] = sh[i:i + n]
            i += n
        e = s1_fit(pg, lag, drop_covid)
        perm_est.append(e)
        dg = e['OGxrigs'] + e['RESxstarts'] + e['FPxipman']
        perm_stats.append(dg / 3 - sum(v for k, v in e.items() if k not in ('OGxrigs', 'RESxstarts', 'FPxipman')) / 6)
    pe = pd.DataFrame(perm_est)
    res = []
    for k, v in est.items():
        res.append(dict(lag=lag, drop_covid=drop_covid, term=k, coef=v, p_perm_one_sided=(np.sum(pe[k] >= v) + 1) / (nperm + 1)))
    res.append(dict(lag=lag, drop_covid=drop_covid, term='SPECIFICITY (diag - offdiag)', coef=stat,
                    p_perm_one_sided=(np.sum(np.array(perm_stats) >= stat) + 1) / (nperm + 1)))
    return pd.DataFrame(res)


S1 = pd.concat([s1(0), s1(1), s1(0, True)])
S1.to_csv(OUT + 's1_exposure_panel.csv', index=False)
print('\nS1 exposure panel (coef = % yoy per 1 sd of driver, relative to unlabelled lines; quarter + line FE):')
print(S1.round(3).to_string(index=False))

# ------------------------------------------------------------------ S2 origin split, steel ball valves
j = json.load(open(prep.D + 'census_api/trade_geo/country_8481803070.json'))
c = pd.DataFrame(j[1:], columns=j[0])
for k in ['GEN_VAL_MO', 'GEN_QY1_MO', 'CAL_DUT_MO']:
    c[k] = pd.to_numeric(c[k], errors='coerce')
c['date'] = pd.to_datetime(c.time)
indiv = c[c.CTY_CODE.str.match(r'^[1-9]\d{3}$')]  # individual countries (aggregates start with 0, total is '-')
tot = indiv.groupby('date')[['GEN_VAL_MO', 'GEN_QY1_MO', 'CAL_DUT_MO']].sum()
chn = indiv[indiv.CTY_CODE == '5700'].groupby('date')[['GEN_VAL_MO', 'GEN_QY1_MO', 'CAL_DUT_MO']].sum().reindex(tot.index, fill_value=0)
oth = tot - chn
share = (chn.GEN_QY1_MO.resample('YS').sum() / tot.GEN_QY1_MO.resample('YS').sum())
duty_c = (chn.CAL_DUT_MO.resample('QS').sum() / chn.GEN_VAL_MO.resample('QS').sum() * 100)
duty_o = (oth.CAL_DUT_MO.resample('QS').sum() / oth.GEN_VAL_MO.resample('QS').sum() * 100)
print('\nS2 China share of steel ball valve units by year:\n', share.round(3).to_string())
print('S2 duty rate (% of value), China vs other, selected quarters:')
print(pd.DataFrame({'china': duty_c, 'other': duty_o}).loc['2017-01-01':].iloc[::2].round(1).to_string())
rq = rigs_m.resample('QS').mean()
rq4 = yoy4(rq)
out = []
for nm, s in [('total', tot.GEN_QY1_MO), ('china', chn.GEN_QY1_MO), ('non-china', oth.GEN_QY1_MO)]:
    y = yoy4(q_sum(s.where(s > 0)))
    for lag in range(-2, 4):
        d = pd.concat([y, rq4.shift(lag)], axis=1).loc['2014-01-01':'2026-07-01'].dropna()
        out.append(dict(series=nm, lag=lag, r=d.corr().iloc[0, 1], n=len(d)))
S2 = pd.DataFrame(out)
S2.to_csv(OUT + 's2_origin_split.csv', index=False)
print('S2 corr(rigs 4q-avg yoy at lag, ball-valve units yoy):\n', S2.pivot(index='lag', columns='series', values='r').round(2))

# ------------------------------------------------------------------ S3 state panel
NAME2 = {'ALABAMA': 'AL', 'ALASKA': 'AK', 'ARIZONA': 'AZ', 'ARKANSAS': 'AR', 'CALIFORNIA': 'CA', 'COLORADO': 'CO',
         'FLORIDA': 'FL', 'GEORGIA': 'GA', 'HAWAII': 'HI', 'IDAHO': 'ID', 'ILLINOIS': 'IL', 'INDIANA': 'IN', 'KANSAS': 'KS',
         'KENTUCKY': 'KY', 'LOUISIANA': 'LA', 'MARYLAND': 'MD', 'MICHIGAN': 'MI', 'MISSISSIPPI': 'MS', 'MONTANA': 'MT',
         'NEBRASKA': 'NE', 'NEVADA': 'NV', 'NEW MEXICO': 'NM', 'NEW YORK': 'NY', 'N DAKOTA': 'ND', 'OHIO': 'OH',
         'OKLAHOMA': 'OK', 'OREGON': 'OR', 'PENNSYLVANIA': 'PA', 'S DAKOTA': 'SD', 'TENNESSEE': 'TN', 'TEXAS': 'TX',
         'UTAH': 'UT', 'VIRGINIA': 'VA', 'W VIRGINIA': 'WV', 'WASHINGTON': 'WA', 'WYOMING': 'WY'}
MULTI = {'ALABAMA', 'ALASKA', 'CALIFORNIA', 'FLORIDA', 'LOUISIANA', 'TEXAS'}
cache = OUT + 'rigs_by_state_monthly.csv'
if os.path.exists(cache):
    SR = pd.read_csv(cache, index_col=0, parse_dates=True)
else:
    xl = pd.ExcelFile(prep.D + 'baker_hughes/Rigs_by_State_2000-Mar2024.xlsx')
    recs = {}
    for sh in xl.sheet_names:
        d = pd.read_excel(xl, sh, header=None)
        month = pd.Timestamp(d.iloc[3, 0]).to_period('M').to_timestamp()
        if month < pd.Timestamp('2012-01-01'):
            continue
        row = {}
        for _, r in d.iterrows():
            lab = str(r.iloc[0]).strip()
            vals = pd.to_numeric(r.iloc[1:], errors='coerce').dropna()
            if vals.empty:
                continue
            v = vals.iloc[-1]  # monthly average column is the last numeric
            if lab.startswith('TOTAL '):
                st = lab[6:].strip()
                if st in MULTI:
                    row[NAME2[st]] = v
            elif lab in NAME2 and lab not in MULTI:
                row[NAME2[lab]] = v
        recs[month] = row
    SR = pd.DataFrame(recs).T.sort_index().fillna(0)
    SR.to_csv(cache)
nat_check = pd.concat([SR.sum(axis=1).resample('YS').mean(), rigs_m.resample('YS').mean()], axis=1).loc['2013':'2023']
print('\nS3 check: sum of state rigs vs national series (annual means):\n', nat_check.round(0).to_string())


def state_imports(hs6):
    j = json.load(open(prep.D + f'census_api/trade_geo/state_{hs6}.json'))
    d = pd.DataFrame(j[1:], columns=j[0])
    d['v'] = pd.to_numeric(d.GEN_VAL_MO, errors='coerce')
    d['date'] = pd.to_datetime(d.time)
    return d[d.STATE.str.match(r'^[A-Z]{2}$') & ~d.STATE.isin(['XX', 'PR', 'VI', 'DC'])].pivot_table(
        index='date', columns='STATE', values='v', aggfunc='sum')


def s3(hs6, min_q_value=5e6, drop=(), end='2024-01-01', nperm=1000):
    V = state_imports(hs6).apply(q_sum).loc['2013-01-01':end]
    big = V.mean()[V.mean() > min_q_value].index.difference(list(drop))
    Yv = V[big].apply(lambda s: yoy4(s.where(s > 0)))
    R4 = SR.resample('QS').mean().reindex(columns=big, fill_value=0).loc['2012-01-01':end]
    X = (R4.rolling(4).mean() - R4.rolling(4).mean().shift(4)) / 100  # change in 4q-avg rigs, hundreds
    Yv, X = Yv.loc['2014-01-01':], X.loc['2014-01-01':].reindex(Yv.loc['2014-01-01':].index)
    def fit(Xm):
        ok = Yv.notna() & Xm.notna()
        yy, xx = two_way_demean(Yv.where(ok)), two_way_demean(Xm.where(ok))
        m = yy.notna() & xx.notna()
        return float((yy[m] * xx[m]).sum().sum() / (xx[m] ** 2).sum().sum())
    b = fit(X)
    perm = []
    for _ in range(nperm):  # reassign whole rig histories across states
        p = list(RNG.permutation(X.columns))
        Xp = X[p].copy()
        Xp.columns = X.columns
        perm.append(fit(Xp))
    p_one = (np.sum(np.array(perm) >= b) + 1) / (nperm + 1)
    return dict(hs6=hs6, states=len(big), dropped=','.join(drop) or '-', beta_pct_per_100_rigs=b, p_perm=p_one,
                n_state_quarters=int(Yv.notna().sum().sum()))


rows = [s3('848180'), s3('848180', drop=('TX',)), s3('848180', min_q_value=1e6), s3('848130'), s3('848120'),
        s3('848110'), s3('848190')]
S3 = pd.DataFrame(rows)
S3.to_csv(OUT + 's3_state_panel.csv', index=False)
print('\nS3 state panel (quarter + state FE; beta = % yoy change in state imports per +100 in-state rigs):')
print(S3.round(4).to_string(index=False))
```

## feynman_eia_extract.py

```python
"""Extract EIA monthly retail electricity sales by state x sector (COM, RES, IND, ALL) from the ELEC bulk zip.
Writes out/feynman/eia_retail_sales_state_monthly.csv (columns '<ST>_<SECTOR>'). Run from data/."""
import json, os, re, zipfile
import pandas as pd
HERE = os.path.dirname(os.path.abspath(__file__))
SRC = os.path.normpath(os.path.join(HERE, '..', 'data', 'public_data', 'eia', 'bulk', 'ELEC.zip'))
pat = re.compile(r'"series_id":"ELEC\.SALES\.([A-Z]{2})-(COM|ALL|IND|RES)\.M"')
rows = {}
with zipfile.ZipFile(SRC).open('ELEC.txt') as f:
    for line in f:
        if b'ELEC.SALES.' not in line[:200]:
            continue
        m = pat.search(line[:300].decode('utf8', 'ignore'))
        if not m:
            continue
        j = json.loads(line)
        rows[m.groups()] = pd.Series({pd.Timestamp(d[:4] + '-' + d[4:6] + '-01'): v for d, v in j['data'] if v is not None}).sort_index()
df = pd.concat(rows, axis=1)
df.columns = [f'{a}_{b}' for a, b in df.columns]
df.to_csv(os.path.join(HERE, 'out', 'feynman', 'eia_retail_sales_state_monthly.csv'))
print(len(rows), 'series', df.index.min().date(), df.index.max().date())
```

## feynman_forward_order.py

```python
"""G7: do MTS plumbing imports follow forward housing signals by about one lead time? Pre-registered in FEYNMAN_AUDIT_PROGRESS.md G7.
Run from data/valves/: python3 valve_eda/feynman_forward_order.py"""
import json, os
import numpy as np, pandas as pd
HERE = os.path.dirname(os.path.abspath(__file__))
D = os.path.normpath(os.path.join(HERE, '..', 'data', 'public_data')) + '/'
t = pd.read_csv(os.path.join(HERE, 'out', 'trade_hs10_monthly.csv'), dtype={'hs10': str}, parse_dates=['date'])
imp = t[t.flow == 'imports']
def fred(n):
    f = pd.read_csv(D + f'fred/{n}.csv'); f.columns = ['t', 'v']
    return pd.Series(pd.to_numeric(f.v, errors='coerce').values, index=pd.to_datetime(f.t))
j = json.load(open(D + 'census_api/mwts_4237.json'))
mw = pd.DataFrame(j[1:]).iloc[:, [0, 1, 3, 6]]; mw.columns = ['v', 'dt', 'sa', 'time']
mw = mw[(mw.sa == 'yes') & (mw.dt == 'SM')]
sales = pd.Series(pd.to_numeric(mw.v, errors='coerce').values, index=pd.to_datetime(mw.time)).sort_index()
y = lambda s: (np.log(s.rolling(3).mean()) - np.log(s.rolling(3).mean().shift(12))) * 100
ppi = fred('PCU332913332913').reindex(sales.index, method='ffill')
X = {'permits': y(fred('PERMIT')), 'starts': y(fred('HOUST')), 'wholesaler sales (nominal)': y(sales),
     'wholesaler sales (real)': y(sales / ppi * 100)}
covid = lambda idx: (idx >= '2020-03-01') & (idx <= '2022-03-01')
rows = []
for h, nm in [('8481801030', 'sink/lav faucets'), ('8481801040', 'supply stops'), ('8481801085', 'copper ball valves')]:
    q = y(imp[imp.hs10 == h].set_index('date').qty.sort_index())
    for xn, x in X.items():
        for mask in ('all', 'exCOVID'):
            rr = {}
            for k in range(0, 13):
                d = pd.concat([x.shift(k), q], axis=1).dropna()
                if mask == 'exCOVID':
                    d = d[~covid(d.index)]
                rr[k] = d.iloc[:, 0].corr(d.iloc[:, 1])
            kb = max(rr, key=rr.get)
            rows.append(dict(hs10=h, name=nm, driver=xn, sample=mask, r_k0=rr[0], best_k=kb, r_best=rr[kb], r_k6=rr[6]))
R = pd.DataFrame(rows)
R.to_csv(os.path.join(HERE, 'out', 'feynman', 'g7_forward_order.csv'), index=False)
pd.set_option('display.width', 200)
print(R.round(2).to_string(index=False))
```

## feynman_horizon.py

```python
"""H1 gate at 2- and 4-quarter horizons (direct forecasts) + housing chain with an upstream driver (rates).
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_horizon.py"""
import os
import numpy as np, pandas as pd, statsmodels.api as sm
HERE = os.path.dirname(os.path.abspath(__file__))
src = open(os.path.join(HERE, 'chain_tests.py')).read(); src = src[:src.index('\nrows = []\ncovid')]
NS_ = {'__file__': os.path.join(HERE, 'chain_tests.py'), '__name__': 'chain_src'}; exec(compile(src, 'chain_tests.py', 'exec'), NS_)
S, qs, yoy_flow, F, rigs = (NS_[k] for k in ['S', 'qs', 'yoy_flow', 'F', 'rigs'])
OUT = os.path.join(HERE, 'out', 'feynman') + '/'
S['WTI (4q avg)'] = yoy_flow(qs(F['DCOILWTICO'], 'mean'))
rows = []
for o in ['Steel ball valve imports (units)', 'Steel gate valve imports (units)', 'DXP revenue (real)', 'Flowserve bookings (real)']:
    y = S[o]
    for h in (2, 4):
        for nm, xs in [('AR', []), ('AR+WTI', ['WTI (4q avg)'])]:
            d = pd.DataFrame({'yh': y.shift(-h), 'y0': y, 'y1': y.shift(1)})
            for x in xs:
                d['x0'], d['x1'] = S[x], S[x].shift(1)
            d = d.dropna()
            tr = d.loc['2010-01-01':pd.Timestamp('2022-10-01') - pd.DateOffset(months=3 * h)]  # no target beyond 2022Q4 in training
            te = d.loc['2023-01-01':]
            m = sm.OLS(tr.yh, sm.add_constant(tr.drop(columns='yh'))).fit()
            pred = m.predict(sm.add_constant(te.drop(columns='yh'), has_constant='add'))
            naive = (te.yh - te.y0).abs().mean()
            rows.append(dict(outcome=o, h=h, model=nm, MASE=(te.yh - pred).abs().mean() / naive, n_test=len(te)))
H = pd.DataFrame(rows); H.to_csv(OUT + 'w4_h1_horizons.csv', index=False)
print(H.pivot_table(index=['outcome', 'h'], columns='model', values='MASE').round(2).to_string())

# housing: 10y yield (negated yoy level change in pp) -> permits -> starts -> plumbing wholesale; matched transforms
rate = -(qs(F['DGS10'], 'mean').rolling(4).mean().diff(4))
S2 = {'10y yield, negated (4q avg, 4q diff)': rate, 'Building permits (4q avg)': yoy_flow(qs(F['PERMIT'], 'mean')),
      'Housing starts (4q avg)': yoy_flow(qs(F['HOUST'], 'mean')), 'Plumbing wholesaler sales (real)': S['Plumbing wholesaler sales (real)'],
      'Faucet imports, sink & lavatory (units)': S['Faucet imports, sink & lavatory (units)']}
pairs = [('10y yield, negated (4q avg, 4q diff)', 'Building permits (4q avg)'), ('Building permits (4q avg)', 'Housing starts (4q avg)'),
         ('Housing starts (4q avg)', 'Plumbing wholesaler sales (real)'), ('Building permits (4q avg)', 'Plumbing wholesaler sales (real)'),
         ('10y yield, negated (4q avg, 4q diff)', 'Plumbing wholesaler sales (real)'), ('Housing starts (4q avg)', 'Faucet imports, sink & lavatory (units)')]
rows = []
for a, b in pairs:
    for k in range(-3, 9):
        x = pd.concat([S2[b], S2[a].shift(k)], axis=1).loc['2010-01-01':].dropna()
        rows.append(dict(driver=a, outcome=b, lead_q=k, r=x.corr().iloc[0, 1]))
Hs = pd.DataFrame(rows); Hs.to_csv(OUT + 'w5_housing_chain.csv', index=False)
print(Hs.pivot_table(index=['driver', 'outcome'], columns='lead_q', values='r').round(2).to_string())
```

## feynman_hs10_scan.py

```python
"""Exploratory, 2026-11-19: which HS10 valve lines rose in the last 3 years, beyond the oil/manufacturing cycle?
For each import line: units over the 12m to 2026-09 vs the 12m to 2023-09; and the gap vs a 2013-2019 cycle model
(log 12m units on log rigs + log IPMAN, drivers lead 3m). Placebo/benchmark: the same gap in 2019 (should be ~0).
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_hs10_scan.py"""
import os
import numpy as np, pandas as pd
HERE = os.path.dirname(os.path.abspath(__file__))
src = open(os.path.join(HERE, 'chain_tests.py')).read(); src = src[:src.index('\nrows = []\ncovid')]
NS_ = {'__file__': os.path.join(HERE, 'chain_tests.py'), '__name__': 'chain_src'}
exec(compile(src, 'chain_tests.py', 'exec'), NS_)
imp, F, rigs = (NS_[k] for k in ['imp', 'F', 'rigs'])
rg = rigs.copy(); rg.index = pd.DatetimeIndex(rg.index); rg = rg.resample('MS').mean().interpolate()
X = pd.concat({'rigs': np.log(rg), 'ipman': np.log(F['IPMAN'].resample('MS').mean())}, axis=1).shift(3)
rows = []
for h, g in imp.groupby('hs10'):
    s = g.set_index('date').sort_index()
    q, v = s.qty, s.value
    q12, v12 = q.rolling(12).sum(), v.rolling(12).sum()
    end, base = pd.Timestamp('2026-09-01'), pd.Timestamp('2023-09-01')
    if end not in q12.index or not (q12[base] > 0):
        continue
    d = pd.concat([np.log(q12.where(q12 > 0)).rename('y'), X], axis=1).dropna()
    tr = d[(d.index >= '2013-12-01') & (d.index <= '2019-12-01')]
    A = np.column_stack([np.ones(len(tr)), tr[['rigs', 'ipman']].values])
    b = np.linalg.lstsq(A, tr.y.values, rcond=None)[0]
    gap = d.y - (b[0] + d[['rigs', 'ipman']].values @ b[1:])
    sd = gap[tr.index].std()
    rows.append(dict(hs10=h, desc=s.desc.iloc[0][:48], unit=s.unit.iloc[0], category=s.category.iloc[0],
                     units_per_month_2026=q12[end] / 12, units_3y_pct=100 * (q12[end] / q12[base] - 1),
                     value_3y_pct=100 * (v12[end] / v12[base] - 1),
                     unitvalue_3y_pct=100 * ((v12[end] / q12[end]) / (v12[base] / q12[base]) - 1),
                     gap_vs_cycle_2026_pct=100 * (np.exp(gap.iloc[-1]) - 1), gap_z_2026=gap.iloc[-1] / sd,
                     gap_z_2023=gap[gap.index <= base].iloc[-1] / sd))
R = pd.DataFrame(rows).sort_values('gap_z_2026', ascending=False)
R.to_csv(os.path.join(HERE, 'out', 'feynman', 'hs10_3y_scan.csv'), index=False)
pd.set_option('display.width', 250); pd.set_option('display.max_colwidth', 48)
cols = ['hs10', 'desc', 'units_per_month_2026', 'units_3y_pct', 'unitvalue_3y_pct', 'gap_vs_cycle_2026_pct', 'gap_z_2023', 'gap_z_2026']
print(R[cols].round(1).to_string(index=False))
```

## feynman_robust.py

```python
"""Robustness of the two new results in feynman_designs.py (Feynman audit, 2026-11-19).

  S3r  State panel (HS 848180 imports by state of destination vs in-state rigs, quarter + state FE):
       leave-one-state-out, lag 1, COVID mask, future-rigs falsification (lead -2/-4 should be ~0),
       placebo HS6 lines, and a dose check by state rig intensity.
  S1r  Per-line correlation of import units with the national rig cycle: are steel/O&G lines special?

Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_robust.py
"""
import json
import os

import numpy as np
import pandas as pd

import prep

HERE = os.path.dirname(os.path.abspath(__file__))
OUT = os.path.join(HERE, 'out', 'feynman') + '/'
RNG = np.random.default_rng(11)
SR = pd.read_csv(OUT + 'rigs_by_state_monthly.csv', index_col=0, parse_dates=True)  # written by feynman_designs.py


def yoy4(q):
    s = q.rolling(4, min_periods=4).sum()
    return (np.log(s) - np.log(s.shift(4))) * 100


def twd(M):
    M = M.copy()
    for _ in range(50):
        M = M.sub(M.mean(axis=0), axis=1)
        M = M.sub(M.mean(axis=1), axis=0)
    return M


def state_imports(hs6):
    j = json.load(open(prep.D + f'census_api/trade_geo/state_{hs6}.json'))
    d = pd.DataFrame(j[1:], columns=j[0])
    d['v'] = pd.to_numeric(d.GEN_VAL_MO, errors='coerce')
    d['date'] = pd.to_datetime(d.time)
    d = d[d.STATE.str.match(r'^[A-Z]{2}$') & ~d.STATE.isin(['XX', 'PR', 'VI', 'DC'])]
    return d.pivot_table(index='date', columns='STATE', values='v', aggfunc='sum').resample('QS').sum(min_count=3)


def panel(hs6, min_q_value=5e6, drop=(), lag=0, mask=None, end='2024-01-01'):
    V = state_imports(hs6).loc['2013-01-01':end]
    big = V.mean()[V.mean() > min_q_value].index.difference(list(drop))
    Y = V[big].apply(lambda s: yoy4(s.where(s > 0))).loc['2014-01-01':]
    R = SR.resample('QS').mean().reindex(columns=big, fill_value=0).loc['2012-01-01':end]
    X = ((R.rolling(4).mean() - R.rolling(4).mean().shift(4)) / 100).shift(lag).reindex(Y.index)
    if mask is not None:
        Y = Y[~mask(Y.index)]
        X = X.reindex(Y.index)
    return Y, X


def fit(Y, X):
    ok = Y.notna() & X.notna()
    yy, xx = twd(Y.where(ok)), twd(X.where(ok))
    m = yy.notna() & xx.notna()
    return float((yy[m] * xx[m]).sum().sum() / (xx[m] ** 2).sum().sum())


def est(hs6, nperm=500, **kw):
    Y, X = panel(hs6, **kw)
    b = fit(Y, X)
    perm = []
    for _ in range(nperm):
        p = list(RNG.permutation(X.columns))
        Xp = X[p].copy()
        Xp.columns = X.columns
        perm.append(fit(Y, Xp))
    return b, (np.sum(np.array(perm) >= b) + 1) / (nperm + 1), Y.shape[1]


rows = []
def rec(label, hs6='848180', **kw):
    b, p, k = est(hs6, **kw)
    rows.append(dict(spec=label, hs6=hs6, states=k, beta_pct_per_100_rigs=round(b, 2), p_perm=round(p, 4)))
    print(rows[-1], flush=True)


covid = lambda ix: (ix >= '2020-01-01') & (ix < '2022-04-01')
rec('baseline excl. TX', drop=('TX',))
rec('excl. TX, lag 1', drop=('TX',), lag=1)
rec('excl. TX, mask 2020Q1-2022Q1', drop=('TX',), mask=covid)
rec('FALSIFICATION excl. TX: rigs 2q in the FUTURE', drop=('TX',), lag=-2)
rec('FALSIFICATION excl. TX: rigs 4q in the FUTURE', drop=('TX',), lag=-4)
rec('excl. TX, smaller states included (>$1M/q)', drop=('TX',), min_q_value=1e6)
rec('excl. TX and LA (Gulf hubs)', drop=('TX', 'LA'))
rec('excl. TX, 2014-2019 only', drop=('TX',), end='2019-10-01')
for hs in ['848110', '848120', '848130', '848140', '848190']:
    rec(f'other HS6 excl. TX', hs6=hs, drop=('TX',), min_q_value=1e6)
# leave one oil state out (beyond TX)
Y0, X0 = panel('848180', drop=('TX',))
swing = (X0.abs().mean() * 100).sort_values(ascending=False)
print('\nmean |yoy change| in 4q-avg rigs by state (rigs):\n', swing.head(12).round(1).to_string())
for st in swing.index[:8]:
    rec(f'excl. TX and {st}', drop=('TX', st), nperm=300)
pd.DataFrame(rows).to_csv(OUT + 's3_robustness.csv', index=False)

# ------------------------------------------------------------------ S1r per-line rig correlation
F = prep.load_fred()
EIA = prep.load_eia()
rigs_m, _ = prep.rigs_spliced(EIA['Rotary rigs, oil+gas (count)'], prep.load_baker_weekly())
rigs_m.index = pd.DatetimeIndex(rigs_m.index)
rq = yoy4(rigs_m.resample('QS').mean())
sq = yoy4(F['HOUST'].resample('QS').mean())
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date'])
imp = t[t.flow == 'imports']
desc = imp.drop_duplicates('hs10').set_index('hs10').desc
Q = imp.pivot_table(index='date', columns='hs10', values='qty', aggfunc='sum').resample('QS').sum(min_count=3)
Yq = Q.where(Q > 0).apply(yoy4).loc['2014-01-01':'2026-07-01']
OG = ['8481803055', '8481803060', '8481803065', '8481803070', '8481803090', '8481302090', '8481909081', '8481903000']
RES = ['8481801020', '8481801030', '8481801040', '8481805060', '8481809010', '8481301010', '8481801050', '8481901000',
       '8481809045']
L = pd.DataFrame({'r_rigs': Yq.corrwith(rq.reindex(Yq.index)), 'r_starts': Yq.corrwith(sq.reindex(Yq.index)),
                  'group': ['OG' if c in OG else 'RES' if c in RES else 'other' for c in Yq.columns],
                  'desc': desc.reindex(Yq.columns).str[:45]}).sort_values('r_rigs', ascending=False)
L.to_csv(OUT + 's1_line_correlations.csv')
print('\nS1r per-line corr with rigs / starts (lag 0, matched transforms):')
print(L.round(2).to_string())
print('\nmean by group:\n', L.groupby('group')[['r_rigs', 'r_starts']].agg(['mean', 'median', 'count']).round(2))
common = Yq.sub(Yq.mean()).div(Yq.std()).mean(axis=1)
print('\ncorr(rigs, average of all 61 lines yoy) =', round(common.corr(rq.reindex(common.index)), 2),
      '; corr(steel ball line, average of the other 60) =',
      round(Yq['8481803070'].corr(Yq.drop(columns='8481803070').sub(Yq.mean()).div(Yq.std()).mean(axis=1)), 2))
```

## feynman_s1r_perm.py

```python
"""S1r double-dissociation permutation test on per-line correlations (needs out/feynman/s1_line_correlations.csv
from feynman_robust.py). Labels OG/RES were fixed from HS descriptions before any estimate; this scale-free test was added
after the variance-weighted FE panel (feynman_designs.py S1) came out null -- a disclosed deviation."""
import os
import numpy as np, pandas as pd
HERE = os.path.dirname(os.path.abspath(__file__))
L = pd.read_csv(os.path.join(HERE, 'out', 'feynman', 's1_line_correlations.csv'), dtype={'hs10': str}).dropna(subset=['r_rigs', 'r_starts'])
rng = np.random.default_rng(3)
def stat(g):
    og, res = g == 'OG', g == 'RES'
    a = L.r_rigs[og].mean() - L.r_rigs[res].mean()
    b = L.r_starts[res].mean() - L.r_starts[og].mean()
    return a, b, a + b
obs = stat(L.group.values)
P = np.array([stat(rng.permutation(L.group.values)) for _ in range(20000)])
for i, n in enumerate(['rigs: OG-RES', 'starts: RES-OG', 'double dissociation (sum)']):
    print(f'{n:28s} obs {obs[i]:.2f}  p_perm {(np.sum(P[:, i] >= obs[i]) + 1) / (len(P) + 1):.4f}')
print('Spearman r_rigs vs r_starts across lines:', round(L.r_rigs.corr(L.r_starts, method='spearman'), 2))
```

## feynman_segments.py

```python
"""Segment scorecard + figures (Feynman audit, 2026-11-19). Pairs, transforms and grade rules were pre-registered in
FEYNMAN_AUDIT_PROGRESS.md section D before this script was run.

Writes out/feynman/segment_scorecard.csv and figures to reports/figures/*.png (referenced by US_Valve_Causal_Pipelines_v2.md).
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_segments.py
"""
import json
import os

import matplotlib

matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import statsmodels.api as sm
from statsmodels.stats.multitest import multipletests

HERE = os.path.dirname(os.path.abspath(__file__))
src = open(os.path.join(HERE, 'chain_tests.py')).read()
src = src[:src.index('\nrows = []\ncovid')]
NS_ = {'__file__': os.path.join(HERE, 'chain_tests.py'), '__name__': 'chain_src'}
exec(compile(src, 'chain_tests.py', 'exec'), NS_)
S, test, qs, yoy_flow, deflate, mrc, rigs, F, QIX, units, imp, prep = (NS_[k] for k in
    ['S', 'test', 'qs', 'yoy_flow', 'deflate', 'mrc', 'rigs', 'F', 'QIX', 'units', 'imp', 'prep'])
OUT = os.path.join(HERE, 'out', 'feynman') + '/'
FIG = os.path.normpath(os.path.join(HERE, '..', 'reports', 'figures')) + '/'
os.makedirs(FIG, exist_ok=True)

# ------------------------------------------------------------------ style (dataviz reference palette, light mode)
C = dict(surface='#fcfcfb', ink='#0b0b0b', ink2='#52514e', muted='#898781', grid='#e1e0d9', axis='#c3c2b7',
         s1='#2a78d6', s2='#eb6834', s3='#1baf7a')
plt.rcParams.update({'figure.facecolor': C['surface'], 'axes.facecolor': C['surface'], 'savefig.facecolor': C['surface'],
                     'font.family': ['Helvetica Neue', 'Arial', 'DejaVu Sans'],
                     'font.size': 9, 'text.color': C['ink'], 'axes.labelcolor': C['ink2'], 'axes.edgecolor': C['axis'],
                     'xtick.color': C['muted'], 'ytick.color': C['muted'], 'axes.grid': True, 'grid.color': C['grid'],
                     'grid.linewidth': 0.6, 'axes.spines.top': False, 'axes.spines.right': False,
                     'axes.titlesize': 9.5, 'axes.titleweight': 'bold', 'axes.titlelocation': 'left', 'lines.linewidth': 2})

# ------------------------------------------------------------------ series (matched transforms)
avg = lambda s: yoy_flow(qs(s, 'mean'))  # yoy of 4q average
ppiaco = lambda q: q / qs(F['PPIACO'], 'mean').reindex(q.index) * 100
c30 = prep.load_c30_private()
up_clean = mrc['sales_Upstream'].combine_first(mrc['sales_Upstream production'])
up_clean = up_clean[up_clean.index < '2023-01-01']
hyd = imp[imp.hs10.isin(['8481200010', '8481200020', '8481200030', '8481200040', '8481200050'])].groupby('date').qty.sum()
S.update({
    'WTI (4q avg)': avg(F['DCOILWTICO']), 'Rig count (4q avg)': avg(rigs),
    '10y yield, negated (4q avg, 4q diff)': -(qs(F['DGS10'], 'mean').rolling(4).mean().diff(4)),
    'Building permits (4q avg)': avg(F['PERMIT']), 'Housing starts (4q avg)': avg(F['HOUST']),
    'Public water & sewer construction, real (4q avg)': yoy_flow(ppiaco(qs(F['PBWSCONS'], 'mean'))),
    'C30 chemical plants, real (4q avg)': yoy_flow(ppiaco(qs(c30['Chemical plants'], 'mean'))),
    'C30 private electric power, real (4q avg)': yoy_flow(ppiaco(qs(c30['Electric power (private)'], 'mean'))),
    'C30 data centers, real (4q avg)': yoy_flow(ppiaco(qs(c30['Data center'], 'mean'))),
    'Manufacturing output (4q avg)': avg(F['IPMAN']),
    'MRC upstream, splice-free (real)': yoy_flow(deflate(up_clean, 'PCU332911332911')),
    'Iron gate valve imports (units)': units('8481803010'), 'Safety/relief valve imports (units)': units('8481400000'),
    'Steel globe valve imports (units)': units('8481803060'), 'Iron butterfly valve imports (units)': units('8481803030'),
    'Electric actuator imports (units)': units('8481809025'),
    'Hydraulic valve imports (units)': yoy_flow(qs(hyd.where(hyd > 0), 'sum')),
})
PAIRS = [  # segment, driver, outcome
    ('Upstream O&G', 'WTI', 'Rig count'),
    ('Upstream O&G', 'WTI (4q avg)', 'Steel ball valve imports (units)'),
    ('Upstream O&G', 'WTI (4q avg)', 'Steel gate valve imports (units)'),
    ('Upstream O&G', 'WTI (4q avg)', 'Flowserve bookings (real)'),
    ('Upstream O&G', 'WTI (4q avg)', 'DXP revenue (real)'),
    ('Upstream O&G', 'WTI (4q avg)', 'MRC upstream, splice-free (real)'),
    ('Residential', '10y yield, negated (4q avg, 4q diff)', 'Building permits (4q avg)'),
    ('Residential', 'Building permits (4q avg)', 'Plumbing wholesaler sales (real)'),
    ('Residential', 'Housing starts (4q avg)', 'Plumbing wholesaler sales (real)'),
    ('Residential', 'Housing starts (4q avg)', 'Faucet imports, sink & lavatory (units)'),
    ('Water', 'Public water & sewer construction, real (4q avg)', 'Mueller revenue (real)'),
    ('Water', 'Public water & sewer construction, real (4q avg)', 'Iron gate valve imports (units)'),
    ('Chemicals', 'C30 chemical plants, real (4q avg)', 'MRC downstream sales, continuous (real)'),
    ('Chemicals', 'C30 chemical plants, real (4q avg)', 'Flowserve bookings (real)'),
    ('Power', 'C30 private electric power, real (4q avg)', 'Safety/relief valve imports (units)'),
    ('Power', 'C30 private electric power, real (4q avg)', 'Steel globe valve imports (units)'),
    ('Data centers', 'C30 data centers, real (4q avg)', 'Iron butterfly valve imports (units)'),
    ('Data centers', 'C30 data centers, real (4q avg)', 'Electric actuator imports (units)'),
    ('Manufacturing', 'Manufacturing output (4q avg)', 'Hydraulic valve imports (units)'),
    ('Manufacturing', 'Manufacturing output (4q avg)', 'Applied Industrial revenue (real)'),
    ('Gas distribution', 'Gas-utility capex, long panel (real)', 'MRC gas-network sales (real)'),
    ('MTO pipelines/LNG', 'FERC approved pipeline miles', 'Flowserve bookings (real)'),
    ('MTO pipelines/LNG', 'LNG capacity under construction (4q diff)', 'Flowserve backlog (RPO, real)'),
]
START = '2010-01-01'
LEADS = range(-6, 9)


def lead_profile(x, y):
    out = {}
    for k in LEADS:
        d = pd.concat([y, x.shift(k)], axis=1, sort=True).loc[START:].dropna()
        out[k] = d.corr().iloc[0, 1] if len(d) >= 12 else np.nan
    return pd.Series(out)


def lp(x, y, H=range(0, 7)):
    res = []
    for h in H:
        d = pd.DataFrame({'yh': y.shift(-h), 'x': x})
        for l in range(1, 5):
            d[f'y{l}'], d[f'x{l}'] = y.shift(l), x.shift(l)
        d = d.loc[START:].dropna()
        if len(d) < 16:
            res.append((h, np.nan, np.nan, len(d)))
            continue
        m = sm.OLS(d.yh, sm.add_constant(d.drop(columns='yh'))).fit(cov_type='HAC', cov_kwds={'maxlags': h + 4})
        res.append((h, m.params['x'], m.bse['x'], len(d)))
    return pd.DataFrame(res, columns=['h', 'beta', 'se', 'n'])


def oos(x, y, h=2):
    out = {}
    for nm, use in [('AR', False), ('AR+driver', True)]:
        d = pd.DataFrame({'yh': y.shift(-h), 'y0': y, 'y1': y.shift(1)})
        if use:
            d['x0'], d['x1'] = x, x.shift(1)
        d = d.dropna()
        tr = d.loc[START:pd.Timestamp('2022-10-01') - pd.DateOffset(months=3 * h)]
        te = d.loc['2023-01-01':]
        if len(tr) < 12 or len(te) < 4:
            return np.nan, np.nan, 0
        m = sm.OLS(tr.yh, sm.add_constant(tr.drop(columns='yh'))).fit()
        pred = m.predict(sm.add_constant(te.drop(columns='yh'), has_constant='add'))
        out[nm] = (te.yh - pred).abs().mean() / (te.yh - te.y0).abs().mean()
    return out['AR'], out['AR+driver'], len(te)


rows, cache = [], {}
for seg, dname, oname in PAIRS:
    x, y = S[dname], S[oname]
    t = test(dname, oname, list(range(0, 7)), QIX >= START)
    prof = lead_profile(x, y)
    L = lp(x, y)
    tmax = (L.beta / L.se)[(L.h >= 1) & (L.h <= 4)]
    ar, ard, nte = oos(x, y)
    rows.append(dict(segment=seg, driver=dname, outcome=oname, n=t['n'], best_lead=t['lag_q'], r=t['r'],
                     r_reverse=t['r_reverse'], p=t['p'], lp_tmax_h1_4=tmax.max(), lp_h_at_tmax=int(L.h[tmax.idxmax()]) if tmax.notna().any() else -1,
                     mase_ar_h2=ar, mase_driver_h2=ard, n_test=nte))
    cache[(dname, oname)] = (prof, L)
R = pd.DataFrame(rows)
R['q'] = multipletests(R.p, method='fdr_bh')[1]
R['L1'] = R.q < 0.05
R['L2'] = R.L1 & (R.r > R.r_reverse) & (R.lp_tmax_h1_4 > 2)
R['L5'] = (R.mase_driver_h2 < R.mase_ar_h2) & (R.mase_driver_h2 < 1)
# L3 exists only where a cross-section was tested: import lines (S3 state panel excl. TX for HS 848180; S1r product lines).
L3_OUTCOMES = {('Upstream O&G', 'Steel ball valve imports (units)'), ('Upstream O&G', 'Steel gate valve imports (units)'),
               ('Residential', 'Faucet imports, sink & lavatory (units)')}  # S1r covers residential faucet lines (no state test)
R['L3'] = [(sg, o) in L3_OUTCOMES for sg, o in zip(R.segment, R.outcome)]
R['grade'] = np.select([R.L1 & R.L2 & R.L3 & R.L5, R.L1 & R.L2 & R.L5, R.L1 & R.L2, R.L1],
                       ['Causal-grade', 'Predictive', 'Timing OK, no OOS gain', 'Associated only'], 'Not established')
R.to_csv(OUT + 'segment_scorecard.csv', index=False)
pd.set_option('display.width', 260)
print(R[['segment', 'driver', 'outcome', 'n', 'best_lead', 'r', 'r_reverse', 'p', 'q', 'lp_tmax_h1_4', 'lp_h_at_tmax',
         'mase_ar_h2', 'mase_driver_h2', 'grade']].round(3).to_string(index=False))


# ------------------------------------------------------------------ figures: one per segment, a row per link
def z(s):
    """Standardise on the sample, then reindex to every quarter so missing quarters break the line (no interpolation)."""
    s = s.loc[START:]
    s = (s - s.mean()) / s.std()
    ok = s.dropna()
    return s.reindex(pd.date_range(ok.index.min(), ok.index.max(), freq='QS'))


def short(s):
    return (s.replace(' (4q avg)', '').replace(', 4q diff)', ')').replace(' (real)', '').replace(' (units)', '')
             .replace('(4q avg', '(').replace('()', '').replace(', real', ''))


for seg in R.segment.unique():
    sub = R[R.segment == seg]
    fig, axes = plt.subplots(len(sub), 3, figsize=(13, 3.1 * len(sub)), gridspec_kw={'width_ratios': [2.3, 1, 1]},
                             squeeze=False)
    for i, (_, r) in enumerate(sub.iterrows()):
        x, y = S[r.driver], S[r.outcome]
        prof, L = cache[(r.driver, r.outcome)]
        k = int(r.best_lead)
        a = axes[i, 0]
        zx, zy = z(x.shift(k)), z(y)
        a.plot(zx.index, zx.values, color=C['s1'], label=f'{short(r.driver)}  (shifted +{k} q)')
        a.plot(zy.index, zy.values, color=C['s2'], label=short(r.outcome))
        a.axhline(0, color=C['axis'], lw=0.8)
        a.set_ylabel('yoy, standardised (z)')
        a.legend(loc='lower left', bbox_to_anchor=(0, 1.0), ncol=2, fontsize=7.5, frameon=False, borderaxespad=0.2)
        a.set_title(f'{short(r.driver)} â†’ {short(r.outcome)}   Â·   grade: {r.grade}', fontsize=9.5, pad=20)
        b = axes[i, 1]
        b.axvspan(LEADS.start - 0.5, -0.5, color=C['grid'], alpha=0.5, lw=0)
        b.plot(prof.index, prof.values, color=C['s1'], marker='o', ms=4)
        b.axhline(0, color=C['axis'], lw=0.8)
        b.axvline(0, color=C['axis'], lw=0.8)
        pk = prof.idxmax()
        b.annotate(f'peak {prof.max():.2f} at {pk:+d} q', (pk, prof.max()), textcoords='offset points', xytext=(4, 6),
                   fontsize=7.5, color=C['ink2'])
        b.set_ylim(-1, 1)
        b.set_xlabel('lead of driver (q); shaded = outcome leads')
        b.set_ylabel('correlation')
        b.set_title('Lead profile (matched transforms)', fontsize=8.5, fontweight='normal')
        c = axes[i, 2]
        ok = L.beta.notna()
        c.errorbar(L.h[ok], L.beta[ok], yerr=1.96 * L.se[ok], fmt='o', color=C['s1'], ecolor=C['s1'], elinewidth=1.4,
                   capsize=0, ms=5)
        c.axhline(0, color=C['axis'], lw=0.8)
        c.set_xlabel('horizon h (q)')
        c.set_ylabel('response, pp per pp')
        if ok.any():
            c.set_title(f'Local projection Â±95% HAC (max t, h1â€“4: {r.lp_tmax_h1_4:.1f})', fontsize=8.5, fontweight='normal')
        else:
            c.set_title('Local projection', fontsize=8.5, fontweight='normal')
            c.text(0.5, 0.5, 'too few quarters to estimate\n(needs â‰¥ 16 after 4 lags)', ha='center', va='center',
                   transform=c.transAxes, fontsize=8, color=C['muted'])
            c.set_xticks([])
            c.set_yticks([])
        oos_txt = 'OOS: too few quarters' if np.isnan(r.mase_ar_h2) else f'OOS MASE h2: AR {r.mase_ar_h2:.2f} â†’ +driver {r.mase_driver_h2:.2f}'
        a.text(1.0, -0.24, f'n {r.n} Â· surrogate p {r.p:.3f} Â· BH q {r.q:.3f} Â· {oos_txt}',
               transform=a.transAxes, ha='right', fontsize=7.5, color=C['muted'])
    fig.suptitle(f'{seg}: driver â†’ valve outcome', x=0.01, ha='left', fontsize=12, fontweight='bold', color=C['ink'])
    fig.tight_layout(rect=(0, 0, 1, 0.98 if len(sub) > 2 else 0.95))
    fn = 'seg_' + seg.lower().replace(' ', '_').replace('/', '_').replace('&', 'and') + '.png'
    fig.savefig(FIG + fn, dpi=130)
    plt.close(fig)
    print('wrote', fn)

# ------------------------------------------------------------------ F1 known-answer artifact
rq = qs(rigs, 'mean')
syn = rq * np.exp(np.random.default_rng(7).normal(0, 0.10, len(rq)))
prof_pub = lead_profile(S['Rig count'], yoy_flow(syn))
prof_mat = lead_profile(S['Rig count (4q avg)'], yoy_flow(syn))
fig, ax = plt.subplots(figsize=(8.2, 3.8))
ax.axvspan(LEADS.start - 0.5, -0.5, color=C['grid'], alpha=0.5, lw=0)
ax.plot(prof_pub.index, prof_pub.values, color=C['s2'], marker='o', ms=4, label='published transforms (driver level, outcome 4q sum)')
ax.plot(prof_mat.index, prof_mat.values, color=C['s1'], marker='o', ms=4, label='matched transforms (both 4q)')
ax.axvline(0, color=C['axis'], lw=0.8)
for p_, col in [(prof_pub, C['s2']), (prof_mat, C['s1'])]:
    ax.annotate(f'peak at {p_.idxmax():+d} q', (p_.idxmax(), p_.max()), textcoords='offset points', xytext=(4, 6),
                fontsize=8, color=C['ink2'])
ax.set_xlabel('lead of rig count (q); shaded = outcome leads')
ax.set_ylabel('correlation')
ax.set_ylim(-0.6, 1.18)
ax.legend(loc='lower left', bbox_to_anchor=(0, 1.0), ncol=2, fontsize=8, frameon=False, borderaxespad=0.2)
ax.set_title('Known-answer test: outcome moves with rigs in the SAME quarter (true lead 0)', pad=22)
fig.tight_layout()
fig.savefig(FIG + 'f1_known_answer_artifact.png', dpi=130)
plt.close(fig)

# ------------------------------------------------------------------ F2 state panel robustness
s3 = pd.read_csv(OUT + 's3_robustness.csv')
s3 = s3[s3.hs6 == 848180].copy()
s3a = pd.read_csv(OUT + 's3_state_panel.csv')
allst = s3a[(s3a.hs6 == 848180) & (s3a.dropped == '-')].iloc[0]
lab = ['all states (incl. TX)'] + list(s3.spec)
beta = [allst.beta_pct_per_100_rigs] + list(s3.beta_pct_per_100_rigs)
pv = [allst.p_perm] + list(s3.p_perm)
fig, ax = plt.subplots(figsize=(8.5, 5.2))
yy = np.arange(len(lab))[::-1]
cols = [C['muted'] if ('FALSIFICATION' in l or l.startswith('all')) else C['s1'] for l in lab]
ax.barh(yy, beta, color=cols, height=0.62)
for yv, b_, p_ in zip(yy, beta, pv):
    ax.text(max(b_, 0) + 2, yv, f'p {p_:.3f}' + (f'  (Î² {b_:.0f})' if b_ < 0 else ''), va='center', ha='left',
            fontsize=7.5, color=C['ink2'])
ax.set_yticks(yy)
ax.set_yticklabels([l.replace('excl. TX', 'excl. TX').replace('FALSIFICATION excl. TX: ', 'falsification: ') for l in lab], fontsize=8)
ax.axvline(0, color=C['axis'], lw=0.8)
ax.grid(axis='y', visible=False)
ax.set_xlabel('% change in state valve imports (HS 848180) per +100 in-state rigs, quarter + state FE')
ax.set_title('State panel: in-state rigs â†’ state valve imports (blue = test, grey = reference / falsification)')
fig.tight_layout()
fig.savefig(FIG + 'f2_state_panel.png', dpi=130)
plt.close(fig)

# ------------------------------------------------------------------ F3 product specificity
Lc = pd.read_csv(OUT + 's1_line_correlations.csv', dtype={'hs10': str})
fig, ax = plt.subplots(figsize=(6.8, 5.4))
for g, col, nm in [('other', C['muted'], 'other lines (44)'), ('OG', C['s1'], 'steel / O&G lines (8)'), ('RES', C['s2'], 'copper / residential lines (9)')]:
    d = Lc[Lc.group == g]
    ax.scatter(d.r_rigs, d.r_starts, s=46 if g != 'other' else 30, color=col, edgecolor=C['surface'], linewidth=1.5, label=nm,
               zorder=3 if g != 'other' else 2)
for h, t_ in [('8481803070', 'steel ball'), ('8481803055', 'steel gate'), ('8481801030', 'sink faucets'), ('8481805060', 'faucets nesoi')]:
    d = Lc[Lc.hs10 == h].iloc[0]
    ax.annotate(t_, (d.r_rigs, d.r_starts), textcoords='offset points', xytext=(5, 4), fontsize=7.5, color=C['ink2'])
ax.axhline(0, color=C['axis'], lw=0.8)
ax.axvline(0, color=C['axis'], lw=0.8)
ax.set_xlabel('correlation of line imports with rig count')
ax.set_ylabel('correlation of line imports with housing starts')
ax.legend(loc='upper right', fontsize=8, frameon=False)
ax.set_title('61 HS10 import lines: each tracks its own sector\n(double dissociation p 0.0006; Spearman across lines âˆ’0.73)')
fig.tight_layout()
fig.savefig(FIG + 'f3_product_specificity.png', dpi=130)
plt.close(fig)

# ------------------------------------------------------------------ F4 tariff timing (China vs other duty rate, ball valves)
j = json.load(open(prep.D + 'census_api/trade_geo/country_8481803070.json'))
cc = pd.DataFrame(j[1:], columns=j[0])
for k_ in ['GEN_VAL_MO', 'CAL_DUT_MO']:
    cc[k_] = pd.to_numeric(cc[k_], errors='coerce')
cc['date'] = pd.to_datetime(cc.time)
ind = cc[cc.CTY_CODE.str.match(r'^[1-9]\d{3}$')]
isc = ind.CTY_CODE == '5700'
dq = lambda d: d.groupby('date')[['CAL_DUT_MO', 'GEN_VAL_MO']].sum().resample('QS').sum()
ch, ot = dq(ind[isc]), dq(ind[~isc])
fig, ax = plt.subplots(figsize=(7.5, 3.3))
ax.plot(ch.index, ch.CAL_DUT_MO / ch.GEN_VAL_MO * 100, color=C['s2'], label='China')
ax.plot(ot.index, ot.CAL_DUT_MO / ot.GEN_VAL_MO * 100, color=C['s1'], label='all other origins')
ax.set_ylabel('calculated duty, % of value')
ax.legend(loc='upper left', fontsize=8, frameon=False)
ax.set_title('Steel ball valves (HTS 8481.80.30.70): duty rate by origin â€” the dated tariff shock for design E1')
fig.tight_layout()
fig.savefig(FIG + 'f4_tariff_duty.png', dpi=130)
plt.close(fig)
print('figures in', FIG)
```

## feynman_stocking.py

```python
import json, pandas as pd, numpy as np
import os
B=os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', 'data', 'public_data') + '/'
d=json.load(open(B+'census_api/mwts_4237.json'))
df=pd.DataFrame(d[1:],columns=['v','dt','c','sa','ts','c2','t'])
df=df[(df.sa=='yes')&(df.dt.isin(['SM','IM','IR']))]
df['v']=pd.to_numeric(df.v,errors='coerce')
w=df.pivot_table(index='t',columns='dt',values='v'); w.index=pd.PeriodIndex(w.index,freq='M')
def fred(n):
    f=pd.read_csv(B+f'fred/{n}.csv'); f.columns=['t','v']; f['v']=pd.to_numeric(f.v,errors='coerce')
    f.index=pd.PeriodIndex(pd.to_datetime(f.t),freq='M'); return f.v
w['HOUST']=fred('HOUST'); w['IPMAN']=fred('IPMAN')
w=w.dropna(subset=['SM','IM'])
w['P']=w.SM+w.IM.diff()          # distributor purchases = sales + inventory change
sm=lambda s: s.rolling(3).mean()
y=lambda s: np.log(sm(s)).diff(12)*100
Y=pd.DataFrame({k:y(w[k]) for k in ['SM','IM','P','HOUST','IPMAN']})
covid=(Y.index>=pd.Period('2020-03','M'))&(Y.index<=pd.Period('2022-03','M'))
for lab,m in [('all',np.ones(len(Y),bool)),('exCOVID',~covid)]:
    Z=Y[m].dropna()
    print(f'--- {lab}  {Z.index[0]}..{Z.index[-1]} n={len(Z)}')
    print(' std yoy %:', Z.std().round(1).to_dict())
    print(' bullwhip var(P)/var(S): %.2f'%(Z.P.var()/Z.SM.var()))
    def xc(a,b,K=18):
        r={k:Y[a].shift(k)[m].corr(Y[b][m]) for k in range(-K,K+1)}
        k=max(r,key=r.get); return k,round(r[k],2),round(r[0],2)
    for a,b in [('HOUST','SM'),('IPMAN','SM'),('SM','IM'),('HOUST','IM'),('SM','P')]:
        k,rb,r0=xc(a,b); print(f'  {a:>5} -> {b:<3} best lag {k:+d}m r={rb}  (r at 0 = {r0})')
# I/S ratio: does it spike when sales fall (passive buffer)?
IR=w.IR; ds=Y.SM
print('corr(I/S level change 12m, sales yoy):', round(IR.diff(12).corr(ds),2))
print('I/S by year (mean):'); print(IR.groupby(IR.index.year).mean().round(2).to_string())
```

## feynman_stocking_model.py

```python
"""Trend-based stocking model for make-to-stock valves (Feynman audit, 2026-11-19).
Design pre-registered in FEYNMAN_AUDIT_PROGRESS.md section G before this script was run.

Model (order-up-to with moving-average forecast, Disney & Towill form):
    F_t = MA_m(D)  (m = 12 months: "past trend")
    O_t = D_t + (L + R) * (F_t - F_{t-1}),  R = 1
    A_t = O_{t-L}
    I_t = I_{t-1} + A_t - D_t
Writes out/feynman/g_stocking_*.csv and reports/figures/f7_stocking_*.png.
Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_stocking_model.py
"""
import json
import os

import matplotlib

matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = os.path.dirname(os.path.abspath(__file__))
src = open(os.path.join(HERE, 'chain_tests.py')).read()
src = src[:src.index('\nrows = []\ncovid')]
NS_ = {'__file__': os.path.join(HERE, 'chain_tests.py'), '__name__': 'chain_src'}
exec(compile(src, 'chain_tests.py', 'exec'), NS_)
qs, yoy_flow, yoy_level, F, imp, prep, mrc, cl = (NS_[k] for k in
    ['qs', 'yoy_flow', 'yoy_level', 'F', 'imp', 'prep', 'mrc', 'cl'])
OUT = os.path.join(HERE, 'out', 'feynman') + '/'
FIG = os.path.normpath(os.path.join(HERE, '..', 'reports', 'figures')) + '/'
RNG = np.random.default_rng(20261119)
L0, R = 6, 1
COVID_Q = ('2020-01-01', '2022-01-01')  # quarterly mask 2020Q1-2022Q1 (QS timestamps)

# ------------------------------------------------------------------ data
j = json.load(open(prep.D + 'census_api/mwts_4237.json'))
mw = pd.DataFrame(j[1:]).iloc[:, [0, 1, 3, 6]]
mw.columns = ['v', 'dt', 'sa', 'time']
mw = mw[(mw.sa == 'yes') & mw.dt.isin(['SM', 'IM'])]
mw['v'] = pd.to_numeric(mw.v, errors='coerce')
W = mw.pivot_table(index='time', columns='dt', values='v')
W.index = pd.to_datetime(W.index)
W = W.sort_index().dropna()
S_m, I_m = W.SM, W.IM                     # wholesaler sales (flow), end-of-month inventory (stock)
P_m = S_m + I_m.diff()                     # wholesaler purchases = what suppliers ship


def sim(D, L, m=12, alpha=None, I0=None):
    """Order-up-to simulation. Returns orders O, arrivals A, on-hand I (same index as D)."""
    D = D.dropna()
    Fc = D.ewm(alpha=alpha, adjust=False).mean() if alpha else D.rolling(m).mean()
    O = D + (L + R) * Fc.diff()
    A = O.shift(L)
    I = (A - D).cumsum()
    first = I.first_valid_index()
    I = I + (I0.asof(first) if I0 is not None else (L + R) * Fc.asof(first)) - I.loc[first]
    return O, A, I


def y_m(s):   # monthly: yoy of 3-month average
    s = s.rolling(3).mean()
    return (np.log(s.where(s > 0)) - np.log(s.where(s > 0).shift(12))) * 100


def r_(a, b, mask=None):
    d = pd.concat([a, b], axis=1).dropna()
    if mask is not None:
        d = d[~d.index.to_series().between(*mask)]
    return d.iloc[:, 0].corr(d.iloc[:, 1]), len(d)


def best_lag(a, b, K):   # a shifted by k (k>0: a leads b)
    rr = {k: a.shift(k).corr(b) for k in range(-K, K + 1)}
    k = max(rr, key=rr.get)
    return k, rr[k]


rows = []
# ------------------------------------------------------------------ G1 inventory, G2 purchases (monthly, plumbing wholesalers)
yI = y_m(I_m)
g1 = []
for L in range(0, 13):
    for lab, kw in [('MA12', {}), ('EWMA0.2', {'alpha': 0.2})]:
        O, A, Isim = sim(S_m, L, I0=I_m, **kw)
        g1.append(dict(L=L, forecast=lab, r_inventory=r_(y_m(Isim), yI)[0], r_purchases=r_(y_m(O), y_m(P_m))[0]))
g1 = pd.DataFrame(g1)
g1.to_csv(OUT + 'g_stocking_leadtime_sweep.csv', index=False)
naive = r_(y_m(S_m), yI)[0]
prim = g1[(g1.L == L0) & (g1.forecast == 'MA12')].iloc[0]
bestL = g1[g1.forecast == 'MA12'].sort_values('r_inventory').iloc[-1]
rows += [dict(test='G1', what='inventory: sim (L=6, MA12) vs actual', r=prim.r_inventory),
         dict(test='G1', what='inventory: naive constant cover vs actual', r=naive),
         dict(test='G1', what=f'inventory: best L = {int(bestL.L)} months', r=bestL.r_inventory),
         dict(test='G2', what='purchases: sim orders (L=6) vs observed S+dI', r=prim.r_purchases),
         dict(test='G2', what='purchases: sales S vs observed S+dI', r=r_(y_m(S_m), y_m(P_m))[0])]

avg12_ = S_m.rolling(12).mean()
for L in (0, 3, 6, 9):
    Is_ = sim(S_m, L, I0=I_m)[2]
    rows.append(dict(test='G1b', what=f'non-log: d12(inventory)/avg sales, sim L={L} vs actual',
                     r=r_(Is_.diff(12) / avg12_, I_m.diff(12) / avg12_)[0],
                     n=f'sd cover sim {(Is_ / avg12_).std():.2f} vs actual {(I_m / avg12_).std():.2f}'))

# ------------------------------------------------------------------ G3 revenue (quarterly)
O6, A6, I6 = sim(S_m, L0, I0=I_m)
Q = pd.DataFrame({'Housing starts': yoy_level(qs(F['HOUST'], 'mean')),
                  'Wholesaler sales S': yoy_flow(qs(S_m, 'sum')),
                  'Wholesaler purchases P': yoy_flow(qs(P_m, 'sum')),
                  'Simulated orders O (L=6)': yoy_flow(qs(O6, 'sum'))})
REV = {t: yoy_flow(cl.sec_revenue(t).pipe(lambda s: s.set_axis(s.index.to_timestamp()))) for t in ['WTS', 'ZWS', 'MWA', 'MLI']}


def boot_diff(y, a, b, n=2000, blk=4, mask=None):
    d = pd.concat([y, a, b], axis=1).dropna()
    if mask is not None:
        d = d[~d.index.to_series().between(*mask)]
    v = d.values
    T = len(v)
    out = []
    for _ in range(n):
        idx = np.concatenate([np.arange(s, s + blk) for s in RNG.integers(0, T - blk + 1, int(np.ceil(T / blk)))])[:T]
        x = v[idx]
        out.append(np.corrcoef(x[:, 0], x[:, 1])[0, 1] - np.corrcoef(x[:, 0], x[:, 2])[0, 1])
    return np.percentile(out, [2.5, 97.5])


g3 = []
for t, y in REV.items():
    for lab, mask in [('all', None), ('exCOVID', COVID_Q)]:
        rec = dict(revenue=t, sample=lab)
        for c in Q:
            rec[c], rec['n'] = r_(y, Q[c], mask)
            k, rk = best_lag(Q[c], y, 4)
            rec[c + ' best lag'] = f'{k:+d}q r={rk:.2f}'
        lo, hi = boot_diff(y, Q['Wholesaler purchases P'], Q['Wholesaler sales S'], mask=mask)
        rec['r(P)-r(S) 95% CI'] = f'[{lo:+.2f}, {hi:+.2f}]'
        g3.append(rec)
g3 = pd.DataFrame(g3)
g3.to_csv(OUT + 'g_stocking_revenue.csv', index=False)

# ------------------------------------------------------------------ G4/G5 MRC valve distribution (quarterly)
vs, vi = mrc['valve_sales'].dropna(), mrc['valve_inventory'].dropna()
Oq, Aq, Iq = sim(vs, 2, m=4, I0=vi)
rec_q = vs + vi.diff()                                              # receipts at MRC
ball = qs(imp[imp.hs10 == '8481803070'].set_index('date').qty, 'sum')
gate = qs(imp[imp.hs10 == '8481803055'].set_index('date').qty, 'sum')
rows += [dict(test='G4', what='MRC valve inventory: sim (L=2q, MA4) vs actual', r=r_(yoy_level(Iq), yoy_level(vi))[0], n=r_(yoy_level(Iq), yoy_level(vi))[1]),
         dict(test='G4', what='MRC valve inventory: naive (sales) vs actual', r=r_(yoy_flow(vs), yoy_level(vi))[0]),
         dict(test='G5', what='MRC receipts vs steel ball imports', r=r_(yoy_flow(rec_q), yoy_flow(ball))[0], n=r_(yoy_flow(rec_q), yoy_flow(ball))[1]),
         dict(test='G5', what='MRC receipts vs steel gate imports', r=r_(yoy_flow(rec_q), yoy_flow(gate))[0]),
         dict(test='G5', what='MRC sales vs steel ball imports', r=r_(yoy_flow(vs), yoy_flow(ball))[0])]

# ------------------------------------------------------------------ G6 MTS plumbing imports (monthly units)
ppi = F['PCU332913332913'].reindex(P_m.index, method='ffill')
P_real, S_real = P_m / ppi * 100, S_m / ppi * 100
g6 = []
for h, nm in [('8481801085', 'copper ball valves'), ('8481801040', 'supply stops'), ('8481801030', 'sink/lav faucets')]:
    q = imp[imp.hs10 == h].set_index('date').qty.sort_index()
    yq = y_m(q)
    rec = dict(hs10=h, name=nm, r_sales=r_(y_m(S_real), yq)[0], r_purchases=r_(y_m(P_real), yq)[0])
    for L in (3, 6, 9):
        _, A2, _ = sim(P_real, L)
        rec[f'r_sim_arrivals_L{L}'] = r_(y_m(A2), yq)[0]
    rec['best_lag_sales->imports'] = '%+dm r=%.2f' % best_lag(y_m(S_real), yq, 12)
    g6.append(rec)
g6 = pd.DataFrame(g6)
g6.to_csv(OUT + 'g_stocking_imports.csv', index=False)
pd.DataFrame(rows).to_csv(OUT + 'g_stocking_core.csv', index=False)

pd.set_option('display.width', 250)
print(pd.DataFrame(rows).round(3).to_string(index=False))
print(g1[g1.forecast == 'MA12'].round(3).to_string(index=False))
print(g1[g1.forecast != 'MA12'].round(3).to_string(index=False))
print(g3.round(2).to_string(index=False))
print(g6.round(2).to_string(index=False))

# ------------------------------------------------------------------ figure f7 (dataviz reference palette, light mode)
C = dict(surface='#fcfcfb', ink='#0b0b0b', ink2='#52514e', muted='#898781', grid='#e1e0d9', axis='#c3c2b7',
         s1='#2a78d6', s2='#eb6834', s3='#1baf7a')
plt.rcParams.update({'figure.facecolor': C['surface'], 'axes.facecolor': C['surface'], 'savefig.facecolor': C['surface'],
                     'font.family': ['Helvetica Neue', 'Arial', 'DejaVu Sans'], 'font.size': 9, 'text.color': C['ink'],
                     'axes.labelcolor': C['ink2'], 'axes.edgecolor': C['axis'], 'xtick.color': C['muted'], 'ytick.color': C['muted'],
                     'axes.grid': True, 'grid.color': C['grid'], 'grid.linewidth': 0.6, 'axes.spines.top': False,
                     'axes.spines.right': False, 'axes.titlesize': 9.5, 'axes.titleweight': 'bold', 'axes.titlelocation': 'left',
                     'lines.linewidth': 2})
fig, ax = plt.subplots(2, 2, figsize=(11, 7.4))
a = ax[0, 0]
a.axvspan(3, 9, color=C['grid'], alpha=0.6, lw=0)
a.text(6, 0.97, 'stated lead time 3â€“9 months', ha='center', va='top', color=C['ink2'], fontsize=8)
for lab, col in [('MA12', C['s1']), ('EWMA0.2', C['s2'])]:
    g = g1[g1.forecast == lab]
    a.plot(g.L, g.r_inventory, color=col, marker='o', ms=3.5, label=f'{lab} forecast')
a.axhline(naive, color=C['muted'], lw=1, ls='--')
a.text(12, naive + 0.03, 'naive: stock âˆ current sales', ha='right', color=C['muted'], fontsize=8)
a.set(title='A. Wholesaler inventory: model fit vs assumed lead time', xlabel='lead time L in model (months)',
      ylabel='r(simulated, actual inventory yoy)', ylim=(-0.5, 1.0))
a.legend(loc='lower left', frameon=False, fontsize=8)

a = ax[0, 1]
avg12 = S_m.rolling(12).mean()
for s, lab, col, lw in [(I_m / avg12, 'actual', C['ink'], 2), (sim(S_m, 0, I0=I_m)[2] / avg12, 'model L=0 (cover Ã— 12m avg sales)', C['s1'], 1.5),
                        (I6 / avg12, 'model L=6 months', C['s2'], 1.5)]:
    s = s['2000':]
    s = s - s.mean()
    a.plot(s.index, s.values, color=col, lw=lw, label=lab)
a.axhline(0, color=C['axis'], lw=0.8)
a.set(title='B. Wholesaler months of cover, deviation from own average', ylabel='months (inventory Ã· 12m avg sales)', ylim=(-1.3, 1.6))
a.legend(loc='upper left', frameon=False, fontsize=8, ncol=1)

a = ax[1, 0]
d = pd.concat([REV['WTS'], Q['Wholesaler sales S'], Q['Simulated orders O (L=6)'], Q['Housing starts']], axis=1).dropna()
d.columns = ['Watts revenue', 'wholesaler sales', 'simulated orders (L=6)', 'housing starts']
for c_, col, lw in zip(d.columns, [C['ink'], C['s1'], C['s2'], C['s3']], [2, 1.5, 1.5, 1.2]):
    a.plot(d.index, d[c_], color=col, lw=lw, label=c_)
a.axhline(0, color=C['axis'], lw=0.8)
rw = g3[(g3.revenue == 'WTS') & (g3['sample'] == 'all')].iloc[0]
a.set(title='C. Watts revenue vs wholesaler demand (4q-sum yoy %)', ylabel='yoy %',
      ylim=(min(-45, d.values.min() - 3), max(45, d.values.max() + 3)))
a.text(0.99, 0.03, f"r: sales {rw['Wholesaler sales S']:.2f} Â· sim orders {rw['Simulated orders O (L=6)']:.2f} Â· starts {rw['Housing starts']:.2f}",
       transform=a.transAxes, ha='right', color=C['ink2'], fontsize=8)
a.legend(loc='upper left', frameon=False, fontsize=8, ncol=2)

a = ax[1, 1]
cols = ['r_sales', 'r_sim_arrivals_L3', 'r_sim_arrivals_L6', 'r_sim_arrivals_L9']
labs = ['wholesaler sales (no lag)', 'model arrivals L=3', 'model arrivals L=6', 'model arrivals L=9']
x = np.arange(len(g6)); wdt = 0.2
for i, (c_, lb, col) in enumerate(zip(cols, labs, [C['ink2'], C['s1'], C['s2'], C['s3']])):
    a.bar(x + (i - 1.5) * wdt, g6[c_], wdt, color=col, label=lb)
a.set_xticks(x, g6.name)
a.axhline(0, color=C['axis'], lw=0.8)
a.set(title='D. MTS plumbing imports (units): what explains them?', ylabel='r with import yoy', ylim=(-0.4, 0.9))
a.legend(loc='upper left', frameon=False, fontsize=8, ncol=2)
fig.tight_layout()
fig.savefig(FIG + 'f7_stocking_model.png', dpi=150)
print('saved', FIG + 'f7_stocking_model.png')
```

## feynman_wti.py

```python
"""WTI as the exogenous leading driver; H1 out-of-sample gate; splice-free MRC upstream (Feynman audit, 2026-11-19).

  W1  Matched-transform cross-correlation, WTI (4q-avg yoy) -> outcomes, leads 0..6 q, vs rigs.
  W2  Lag-augmented local projections (Montiel Olea & Plagborg-Moller 2021): y(t+h) on WTI(t) + 4 lags of y and WTI,
      HAC (Newey-West) SEs for reference; h = 0..6 q. Window 2010+ (2014+ for imports-only comparisons is the same data).
  W3  H1 gate (DRIVER_ID_PLAN): fit through 2022Q4, forecast 2023Q1..latest one quarter ahead (rolling origin,
      fixed coefficients from the training window). Models: naive (y_t = y_{t-1}), AR(2), AR(2)+WTI lags 1-2,
      AR(2)+rigs lags 0-1 (rigs contemporaneous is NOT available at forecast time; lag 1 only is the fair version).
      MASE relative to naive; pass = MASE < 1 and beats AR(2).
  Splice fix: MRC upstream = 'Upstream' (to 2019Q4) = 'Upstream production' (2019Q2-2022Q4, identical overlap 284/287/224),
  so a consistent series exists 2014Q3-2022Q4. PTI (2020+) adds midstream pipeline and is not used.

Run from data/valves/:  PYTHONPATH=valve_eda ../../.venv/bin/python valve_eda/feynman_wti.py
"""
import os

import numpy as np
import pandas as pd
import statsmodels.api as sm

HERE = os.path.dirname(os.path.abspath(__file__))
src = open(os.path.join(HERE, 'chain_tests.py')).read()
src = src[:src.index('\nrows = []\ncovid')]
NS_ = {'__file__': os.path.join(HERE, 'chain_tests.py'), '__name__': 'chain_src'}
exec(compile(src, 'chain_tests.py', 'exec'), NS_)
S, qs, yoy_flow, deflate, mrc, rigs, F = (NS_[k] for k in ['S', 'qs', 'yoy_flow', 'deflate', 'mrc', 'rigs', 'F'])
OUT = os.path.join(HERE, 'out', 'feynman') + '/'

up_clean = mrc['sales_Upstream'].combine_first(mrc['sales_Upstream production'])
up_clean = up_clean[up_clean.index < '2023-01-01']
S['MRC upstream, splice-free (real)'] = yoy_flow(deflate(up_clean, 'PCU332911332911'))
S['WTI (4q avg)'] = yoy_flow(qs(F['DCOILWTICO'], 'mean'))
S['Rig count (4q avg)'] = yoy_flow(qs(rigs, 'mean'))
OUTS = ['Steel ball valve imports (units)', 'Steel gate valve imports (units)', 'MRC upstream, splice-free (real)',
        'MRC upstream sales (real)', 'DXP revenue (real)', 'Flowserve bookings (real)', 'MRC valve sales (real)']

# W1
rows = []
for o in OUTS:
    for d in ['WTI (4q avg)', 'Rig count (4q avg)']:
        for k in range(-2, 7):
            x = pd.concat([S[o], S[d].shift(k)], axis=1).loc['2010-01-01':].dropna()
            rows.append(dict(outcome=o, driver=d, lead_q=k, r=x.corr().iloc[0, 1], n=len(x)))
W1 = pd.DataFrame(rows)
W1.to_csv(OUT + 'w1_wti_vs_rigs_leads.csv', index=False)
print('W1 matched-transform corr by lead (q), 2010+:')
print(W1.pivot_table(index=['outcome', 'driver'], columns='lead_q', values='r').round(2).to_string())

# W2 lag-augmented LP
rows = []
for o in OUTS:
    y = S[o]
    x = S['WTI (4q avg)']
    for h in range(0, 7):
        d = pd.DataFrame({'yh': y.shift(-h), 'x': x})
        for l in range(1, 5):
            d[f'y{l}'] = y.shift(l)
            d[f'x{l}'] = x.shift(l)
        d = d.loc['2010-01-01':].dropna()
        if len(d) < 20:
            continue
        m = sm.OLS(d.yh, sm.add_constant(d.drop(columns='yh'))).fit(cov_type='HAC', cov_kwds={'maxlags': h + 4})
        rows.append(dict(outcome=o, h=h, beta=m.params['x'], se=m.bse['x'], t=m.tvalues['x'], n=len(d)))
W2 = pd.DataFrame(rows)
W2.to_csv(OUT + 'w2_lp_wti.csv', index=False)
print('\nW2 lag-augmented LP: response of outcome yoy (pp) at horizon h to +1pp WTI yoy (t-stat):')
print(W2.pivot_table(index='outcome', columns='h', values='t').round(1).to_string())
print(W2.pivot_table(index='outcome', columns='h', values='beta').round(2).to_string())

# W3 H1 out-of-sample gate
def design(o, extra):
    d = pd.DataFrame({'y': S[o], 'y1': S[o].shift(1), 'y2': S[o].shift(2)})
    for nm, ser, lags in extra:
        for l in lags:
            d[f'{nm}{l}'] = S[ser].shift(l)
    return d.dropna()


rows = []
SPECS = {'AR2': [], 'AR2+WTI(l1,l2)': [('w', 'WTI (4q avg)', [1, 2])], 'AR2+rigs(l1)': [('r', 'Rig count (4q avg)', [1])],
         'AR2+rigs(l0,l1) [infeasible]': [('r', 'Rig count (4q avg)', [0, 1])]}
for o in OUTS:
    if o == 'MRC upstream, splice-free (real)':
        continue  # ends 2022Q4: no test window
    base = design(o, [])
    test_ix = base.loc['2023-01-01':].index
    if len(test_ix) < 6:
        continue
    naive_err = (base.y - base.y1).loc[test_ix].abs().mean()
    for nm, extra in SPECS.items():
        d = design(o, extra)
        tr = d.loc['2010-01-01':'2022-10-01']
        te = d.reindex(test_ix).dropna()
        m = sm.OLS(tr.y, sm.add_constant(tr.drop(columns='y'))).fit()
        pred = m.predict(sm.add_constant(te.drop(columns='y'), has_constant='add'))
        rows.append(dict(outcome=o, model=nm, MASE=(te.y - pred).abs().mean() / naive_err, n_test=len(te), n_train=len(tr)))
W3 = pd.DataFrame(rows)
W3.to_csv(OUT + 'w3_h1_oos.csv', index=False)
print('\nW3 H1 gate, 1-q-ahead, train 2010-2022Q4, test 2023Q1+ (MASE vs naive random walk on yoy):')
print(W3.pivot_table(index='outcome', columns='model', values='MASE').round(2).to_string())
```

## htmltables.py

```python
"""Minimal stdlib HTML table extractor (no lxml dependency)."""
from html.parser import HTMLParser


class _T(HTMLParser):
    def __init__(self):
        super().__init__(convert_charrefs=True)
        self.tables, self.stack, self.cell, self.caption = [], [], None, None
        self.in_caption = False
        self.last_heading = ''
        self._htag = None

    def handle_starttag(self, tag, a):
        if tag == 'table':
            self.stack.append(dict(rows=[], caption=None, heading=self.last_heading))
        elif tag == 'tr' and self.stack:
            self.stack[-1]['rows'].append([])
        elif tag in ('td', 'th') and self.stack:
            self.cell = []
        elif tag == 'caption' and self.stack:
            self.in_caption, self.caption = True, []
        elif tag in ('h1', 'h2', 'h3', 'h4', 'p', 'strong', 'b') and not self.stack:
            self._htag, self._hbuf = tag, []
        elif tag == 'br' and self.cell is not None:
            self.cell.append(' ')

    def handle_endtag(self, tag):
        if tag in ('td', 'th') and self.stack and self.cell is not None:
            if not self.stack[-1]['rows']:
                self.stack[-1]['rows'].append([])
            self.stack[-1]['rows'][-1].append(' '.join(''.join(self.cell).split()))
            self.cell = None
        elif tag == 'caption' and self.in_caption:
            self.stack[-1]['caption'] = ' '.join(''.join(self.caption).split())
            self.in_caption = False
        elif tag == 'table' and self.stack:
            self.tables.append(self.stack.pop())
        elif tag == self._htag:
            t = ' '.join(''.join(self._hbuf).split())
            if t:
                self.last_heading = t
            self._htag = None

    def handle_data(self, d):
        if self.cell is not None:
            self.cell.append(d)
        if self.in_caption:
            self.caption.append(d)
        if self._htag:
            self._hbuf.append(d)


def tables(html):
    p = _T()
    p.feed(html)
    return p.tables
```

## level_calibrated.py

```python
"""Part 4c: surrogate-calibrated level horse race. Writes out/dc/level_calibrated.csv. NSUR env (default 1000)."""
import os, warnings
import numpy as np, pandas as pd
from statsmodels.stats.multitest import multipletests
import prep
warnings.filterwarnings('ignore')
NS = int(os.environ.get('NSUR', 1000)); RNG = np.random.default_rng(42)
F = prep.load_fred()
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); imp = t[t.flow == 'imports']
pdv = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True)
qm = lambda s: s.resample('QS').mean()
LV = {'Data center': np.log(qm(pdv['Data center'])), 'Water & sewer (public)': np.log(qm(F['PBWSCONS'])), 'Manufacturing': np.log(qm(F['TLMFGCONS'])),
      'Power': np.log(qm(F['PBPWRCONS'])), 'Office': np.log(qm(F['TLOFCONS'])), 'Housing starts': np.log(qm(F['HOUST']))}
IX = pd.date_range('2015-01-01', '2026-07-01', freq='QS')
trail = lambda s: s.shift(4).rolling(5).mean()
base = pd.DataFrame({k: trail(v) for k, v in LV.items()})
base['IP'] = np.log(qm(F['INDPRO'])); base['WTI'] = np.log(qm(F['DCOILWTICO'])).shift(2)
base = base.reindex(IX)
Y = {}
for h, g in imp.groupby('hs10'):
    s = g.set_index('date').qty.asfreq('MS')
    if s['2014-01-01':'2026-09-01'].isna().any() or (s['2014-01-01':] <= 0).any():
        continue
    Y[h] = (np.log(s.resample('QS').sum(min_count=3).rolling(4).sum()).reindex(IX), g.desc.iloc[0])


def surr_levels(lv):
    """surrogate log-level paths: phase-randomise the changes (keeps mean growth), cumulate from the first value."""
    lv = lv.dropna(); d = lv.diff().dropna(); v = d.values - d.values.mean(); f = np.fft.rfft(v)
    ph = RNG.uniform(0, 2 * np.pi, (NS, len(f))); ph[:, 0] = 0
    if len(v) % 2 == 0: ph[:, -1] = 0
    S = np.fft.irfft(np.abs(f) * np.exp(1j * ph), n=len(v), axis=1) + d.values.mean()
    paths = lv.values[0] + np.concatenate([np.zeros((NS, 1)), np.cumsum(S, axis=1)], axis=1)
    return pd.DataFrame(paths.T, index=lv.index)


rows = []
for dn in LV:
    SP = surr_levels(LV[dn])
    TS = trail(SP).reindex(IX).values  # (T, NS)
    for spec, keep in (('main', np.ones(len(IX), bool)), ('no COVID', ~((IX >= '2020-01-01') & (IX <= '2021-12-31')))):
        for h, (y, desc) in Y.items():
            Xb = base.copy(); Xb['trend'] = np.arange(len(IX)); Xb['const'] = 1.0
            ok = keep & ~np.isnan(y.values) & ~Xb.isna().any(axis=1).values & ~np.isnan(TS).any(axis=1)
            yy = y.values[ok]; Xo = Xb.values[ok]; j = list(Xb.columns).index(dn)
            b_obs = np.linalg.lstsq(Xo, yy, rcond=None)[0][j]
            bs = np.empty(NS)
            for k in range(NS):
                Xs = Xo.copy(); Xs[:, j] = TS[ok, k]
                bs[k] = np.linalg.lstsq(Xs, yy, rcond=None)[0][j]
            rows.append(dict(driver=dn, spec=spec, hs10=h, desc=desc, b=b_obs, p_emp=(np.sum(bs >= b_obs) + 1) / (NS + 1), n=int(ok.sum())))
    print(dn, 'done', flush=True)
R = pd.DataFrame(rows)
for (dn, sp), g in R.groupby(['driver', 'spec']):
    R.loc[g.index, 'q'] = multipletests(g.p_emp, method='fdr_bh')[1]
m = R[R.spec == 'main'].merge(R[R.spec == 'no COVID'][['driver', 'hs10', 'b', 'p_emp']], on=['driver', 'hs10'], suffixes=('', '_noCOVID'))
m['attributed'] = (m.q < 0.05) & (m.p_emp_noCOVID < 0.05) & (m.b > 0)
m.to_csv(prep.O + 'dc/level_calibrated.csv', index=False)
pd.set_option('display.width', 250); pd.set_option('display.max_colwidth', 52)
print(m.groupby('driver').attributed.sum().rename('lines attributed (of %d)' % m.hs10.nunique()))
print(m[m.attributed].sort_values(['driver', 'p_emp'])[['driver', 'hs10', 'desc', 'b', 'p_emp', 'q', 'b_noCOVID', 'p_emp_noCOVID']].round(3).to_string())
```

## level_horse_race.py

```python
"""Part 4b: all-line level horse race (log units on trailing 4-8q average of log drivers + trend + IP + WTI). Writes out/dc/level_horse_race.csv."""
import warnings
import numpy as np, pandas as pd, statsmodels.api as sm
from statsmodels.stats.multitest import multipletests
import prep
warnings.filterwarnings('ignore')
F = prep.load_fred()
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date']); imp = t[t.flow == 'imports']
pdv = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True)
qm = lambda s: s.resample('QS').mean()
lvl = {'Data center': qm(pdv['Data center']), 'Water & sewer (public)': qm(F['PBWSCONS']), 'Manufacturing': qm(F['TLMFGCONS']),
       'Power': qm(F['PBPWRCONS']), 'Office': qm(F['TLOFCONS']), 'Housing starts': qm(F['HOUST'])}
X = pd.DataFrame({k: np.log(v).shift(4).rolling(5).mean() for k, v in lvl.items()})  # mean of log level over lags 4..8
X['Industrial production'] = np.log(qm(F['INDPRO']))
X['WTI (lag 2)'] = np.log(qm(F['DCOILWTICO'])).shift(2)
rows = []
for h, g in imp.groupby('hs10'):
    s = g.set_index('date').qty.asfreq('MS')
    if s['2014-01-01':'2026-09-01'].isna().any() or (s['2014-01-01':] <= 0).any():
        continue
    y = np.log(s.resample('QS').sum(min_count=3).rolling(4).sum())
    for tag, drop in (('main', None), ('no COVID', ('2020-01-01', '2021-12-31'))):
        z = pd.concat([y.rename('y'), X], axis=1).dropna(); z = z[z.index >= '2015-01-01']
        if drop: z = z[(z.index < drop[0]) | (z.index > drop[1])]
        z['trend'] = np.arange(len(z))
        m = sm.OLS(z.y, sm.add_constant(z.drop(columns='y'))).fit(cov_type='HAC', cov_kwds={'maxlags': 4})
        for k in lvl:
            rows.append(dict(hs10=h, desc=g.desc.iloc[0], spec=tag, driver=k, b=m.params[k], p=m.pvalues[k], r2=m.rsquared, n=len(z)))
R = pd.DataFrame(rows)
for tag in R.spec.unique():
    k = R.spec == tag
    # one-sided (positive) p for "drives demand up"
    p1 = np.where(R.loc[k, 'b'] > 0, R.loc[k, 'p'] / 2, 1 - R.loc[k, 'p'] / 2)
    R.loc[k, 'q_pos'] = multipletests(p1, method='fdr_bh')[1]
R.to_csv(prep.O + 'dc/level_horse_race.csv', index=False)
m, nc = R[R.spec == 'main'], R[R.spec == 'no COVID'].set_index(['hs10', 'driver'])
m = m.assign(b_noCOVID=[nc.b.get((a, b)) for a, b in zip(m.hs10, m.driver)], q_noCOVID=[nc.q_pos.get((a, b)) for a, b in zip(m.hs10, m.driver)])
pd.set_option('display.width', 250); pd.set_option('display.max_colwidth', 52)
print('lines', m.hs10.nunique())
print(m[m.q_pos < 0.05].groupby('driver').size().rename('lines attributed (q<0.05, positive)'))
print(m[m.q_pos < 0.05].sort_values(['driver', 'q_pos'])[['driver', 'hs10', 'desc', 'b', 'q_pos', 'b_noCOVID', 'q_noCOVID', 'r2']].round(3).to_string())
```

## line_driver_scan.py

```python
"""Part 4 (amended): every HS10 import line x every driver, quarterly 12-month growth, lags 0..6, surrogate-calibrated, BH.
Writes out/dc/line_driver_scan.csv.  NSUR env var = surrogates (default 1000)."""
import os, warnings
import numpy as np, pandas as pd, statsmodels.api as sm
from statsmodels.stats.multitest import multipletests
import prep
warnings.filterwarnings('ignore')
OUT = prep.O + 'dc/'; os.makedirs(OUT, exist_ok=True)
RNG = np.random.default_rng(2026)
NS = int(os.environ.get('NSUR', 1000))
F = prep.load_fred(); EIA = prep.load_eia()
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date'])
imp = t[t.flow == 'imports']
IX = pd.date_range('2013-01-01', '2026-07-01', freq='QS')


def yoy4(q):
    s = q.rolling(4, min_periods=4).sum()
    return (np.log(s.where(s > 0)) - np.log(s.shift(4).where(s.shift(4) > 0))) * 100


lines, meta = {}, {}
for h, g in imp.groupby('hs10'):
    s = g.set_index('date').qty.asfreq('MS')
    if s['2014-01-01':'2026-09-01'].isna().sum() > 0 or len(s['2014-01-01':]) < 140:
        continue
    lines[h] = yoy4(s.resample('QS').sum(min_count=3)).reindex(IX)
    meta[h] = (g.desc.iloc[0], g.category.iloc[0], g.unit.iloc[0])
Ym = pd.DataFrame(lines)
qm = lambda s: s.resample('QS').mean()
lg4 = lambda q: (np.log(q.where(q > 0)) - np.log(q.where(q > 0).shift(4))) * 100
pdv = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True)
rigs, _ = prep.rigs_spliced(EIA['Rotary rigs, oil+gas (count)'], prep.load_baker_weekly())
DRV = {'Data-center construction': lg4(qm(pdv['Data center'])), 'Power construction': lg4(qm(F['PBPWRCONS'])),
       'Manufacturing construction': lg4(qm(F['TLMFGCONS'])), 'Public water & sewer construction': lg4(qm(F['PBWSCONS'])),
       'Office construction': lg4(qm(F['TLOFCONS'])), 'Housing starts': lg4(qm(F['HOUST'])), 'WTI oil price': lg4(qm(F['DCOILWTICO'])),
       'Rig count': lg4(qm(rigs)), 'Industrial production': lg4(qm(F['INDPRO']))}
DRV = {k: v.reindex(IX) for k, v in DRV.items()}
rec, full = (IX >= '2021-07-01'), (IX >= '2015-01-01')
LAGS = range(0, 7)


def surrogates(x):
    xs = x.dropna(); v = xs.values - xs.values.mean(); f = np.fft.rfft(v)
    ph = RNG.uniform(0, 2 * np.pi, (NS, len(f))); ph[:, 0] = 0
    if len(v) % 2 == 0: ph[:, -1] = 0
    S = np.fft.irfft(np.abs(f) * np.exp(1j * ph), n=len(v), axis=1) + xs.values.mean()
    M = np.full((len(IX), NS + 1), np.nan); pos = IX.get_indexer(xs.index)
    M[pos, 0] = xs.values; M[pos, 1:] = S.T
    return M


def shift(M, L):
    O = np.full_like(M, np.nan); O[L:] = M[:len(M) - L]; return O


def corr_matrix(Y, X, mask):
    """Y (T, a), X (T, b) -> (a, b) correlations over rows in mask where both present (pairwise rows)."""
    Y = np.where(mask[:, None], Y, np.nan); out = np.full((Y.shape[1], X.shape[1]), np.nan)
    okx = ~np.isnan(X).any(1)
    for i in range(Y.shape[1]):
        m = okx & ~np.isnan(Y[:, i])
        if m.sum() < 12: continue
        y = Y[m, i]; x = X[m]
        yc = (y - y.mean()) / y.std(); xc = (x - x.mean(0)) / x.std(0)
        out[i] = (yc[:, None] * xc).mean(0)
    return out


rows = []
Yv = Ym.values
for dn, x in DRV.items():
    M = surrogates(x)
    best_abs = np.zeros((Yv.shape[1], NS + 1)); best_r = np.zeros_like(best_abs); best_L = np.zeros_like(best_abs, dtype=int)
    for L in LAGS:
        r = corr_matrix(Yv, shift(M, L), rec)
        upd = np.nan_to_num(np.abs(r)) > best_abs
        best_abs[upd], best_r[upd], best_L[upd] = np.abs(r[upd]), r[upd], L
    rf = np.full_like(best_abs, np.nan)
    for L in LAGS:
        r = corr_matrix(Yv, shift(M, L), full)
        sel = best_L == L
        rf[sel] = r[sel]
    for i, h in enumerate(Ym.columns):
        ge = best_abs[i, 1:] >= best_abs[i, 0]
        joint = ge & (np.sign(rf[i, 1:]) == np.sign(best_r[i, 1:])) & (np.abs(rf[i, 1:]) >= abs(rf[i, 0]))
        rows.append(dict(hs10=h, desc=meta[h][0], category=meta[h][1], driver=dn, lag_q=int(best_L[i, 0]), r_recent=best_r[i, 0], r_full=rf[i, 0],
                         p_recent=(ge.sum() + 1) / (NS + 1), p_joint=(joint.sum() + 1) / (NS + 1)))
    print(dn, 'done')
S = pd.DataFrame(rows)
S['q_joint'] = multipletests(S.p_joint, method='fdr_bh')[1]


def partial(h, dn, L):
    ctr = [c for c in ('WTI oil price', 'Industrial production') if c != dn]
    z = pd.concat([Ym[h], DRV[dn].shift(L)] + [DRV[c].shift(L if c == 'WTI oil price' else 0) for c in ctr], axis=1).dropna()
    z.columns = ['y', 'x'] + ctr; out = []
    for st in ('2015-01-01', '2021-07-01'):
        zz = z[z.index >= st]; zz = (zz - zz.mean()) / zz.std()
        m = sm.OLS(zz.y, sm.add_constant(zz.drop(columns='y'))).fit(cov_type='HAC', cov_kwds={'maxlags': 4})
        out += [float(m.params.x), float(m.pvalues.x)]
    return out


cand = S.q_joint < 0.05
S.loc[cand, ['pb_full', 'pp_full', 'pb_recent', 'pp_recent']] = [partial(r.hs10, r.driver, r.lag_q) for _, r in S[cand].iterrows()]
S['attributed'] = cand & (S.pp_full < 0.05) & (S.pp_recent < 0.05) & (np.sign(S.pb_full) == np.sign(S.r_recent)) & (np.sign(S.pb_recent) == np.sign(S.r_recent))
S = S.sort_values(['attributed', 'q_joint'], ascending=[False, True])
S.to_csv(OUT + 'line_driver_scan.csv', index=False)
pd.set_option('display.width', 260); pd.set_option('display.max_colwidth', 48)
print('lines', Ym.shape[1], 'tests', len(S), 'q<0.05', int(cand.sum()), 'attributed', int(S.attributed.sum()))
print(S[S.attributed][['hs10', 'desc', 'driver', 'lag_q', 'r_recent', 'r_full', 'p_joint', 'q_joint', 'pb_full', 'pb_recent']].round(3).to_string())
print(S[cand & ~S.attributed][['hs10', 'desc', 'driver', 'lag_q', 'r_recent', 'r_full', 'q_joint', 'pp_full', 'pp_recent']].round(3).to_string())
```

## og_build_html.py

```python
"""Render the oil & gas chapter (draft) from out/og/og_data.json -> og_chapter.html (self-contained, Plotly inlined).

Every number in the text is read from og_data.json, so re-running og_chapter.py and this script keeps text and data in step.
"""
import html
import json
import os

HERE = os.path.dirname(os.path.abspath(__file__))
R = json.load(open(os.path.join(HERE, 'out', 'og', 'og_data.json')))
PLOTLY = open(os.path.join(HERE, 'vendor', 'plotly-2.35.2.min.js'), encoding='utf-8').read()

S = {(r['driver'], r['target']): r for r in R['tests']['summary']}
QS = {(r['driver'], r['target']): r for r in R['tests']['quarterly']}
NOW = R['now']
AL = R['alignment']
LNG = R['lng']
PIPE = R['pipelines']
CO = R['companies']
UNITS, REAL, GATE = 'O&G valve imports: units', 'O&G valve imports: real value', 'Gate: real value'
VM = {r['series']: r for r in AL['volume_metric']}
rig_gate = dict(zip(R['ccf']['rigs'][GATE]['lag'], R['ccf']['rigs'][GATE]['r_rm']))
rig_real = dict(zip(R['ccf']['rigs'][REAL]['lag'], R['ccf']['rigs'][REAL]['r_rm']))
gate_hump = [l for l, r in rig_gate.items() if r >= rig_gate[3] - 0.1]
n_sig_pw = sum(1 for r in R['tests']['summary'] if r['pw_sig_lags'])
n_pairs = len(R['tests']['summary'])
sig_pw = [r for r in R['tests']['summary'] if r['pw_sig_lags']]
sig_q = [r for r in R['tests']['quarterly'] if r['sig_lags_q']]
sig_ex = [r for r in R['tests']['summary'] if r['pw_sig_lags_ex_windows']]
DLAB = {r['driver']: r['label'] for r in R['tests']['summary']}
STAGE = {r['driver']: r['stage'] for r in R['tests']['summary']}
FR = {r['key']: r for r in AL['freshness']}
ex_txt = '; '.join(f"{DLAB[r['driver']]} â†’ {r['target']} at {r['pw_sig_lags_ex_windows']} m" for r in sig_ex) or 'none'


def nz(x):
    return None if x is None or (isinstance(x, float) and x != x) or str(x) in ('nan', 'NaT', 'None') else x


def e(x):
    return html.escape(str(x))


def pct(v, nd=1, sign=True):
    return ('+' if sign and v > 0 else '') + f'{v:.{nd}f}%'


def table(cols, rows, cls=''):
    h = f'<div class="tw"><table class="{cls}"><thead><tr>' + ''.join(f'<th>{c}</th>' for c in cols) + '</tr></thead><tbody>'
    for r in rows:
        h += '<tr>' + ''.join(f'<td>{c}</td>' for c in r) + '</tr>'
    return h + '</tbody></table></div>'


def badge(kind, text):
    return f'<span class="b b-{kind}">{text}</span>'


# ----------------------------------------------------------------------------- headline numbers
rm_r = S[('rigs', GATE)]
yrs_fid = dict(zip(LNG['fid_years']['x'], LNG['fid_years']['y']))
bkr_ord = CO['BKR']['orders_yoy']['y'][-1]
bkr_b2b = CO['BKR']['b2b_4q']['y'][-1]
fls_b2b = CO['FLS']['b2b_4q']['y'][-1]
fls_ord = CO['FLS']['orders_yoy']['y'][-1]
pend = {p['Status']: p for p in PIPE['pending']}
early_miles = sum(pend.get(s, {}).get('miles', 0) for s in ('Announced', 'Pre-applied', 'Applied', 'Approved'))
early_cap = sum(pend.get(s, {}).get('cap', 0) for s in ('Announced', 'Pre-applied', 'Applied', 'Approved'))

# ----------------------------------------------------------------------------- sections
sec = []

# Key findings
sec.append(('findings', 'What this chapter finds', f'''
<ol class="kf">
<li><b>Oil and gas comes first because it has the most complete chain of public data.</b> Every stage from price to
company orders has a public series, most of them monthly or faster, and the oil and gas valve lines (gate, ball, check, safety &amp; relief, plug)
are a clean slice of the import data: all {sum(AL['n_codes'].values())} HS10 lines run unbroken from 2010-01 to {R['meta']['last_trade']}.</li>
<li><b>The valve data moves <i>with</i> the oil and gas cycle, but no measurable lead survives.</b> The main report's headline,
"rig count leads gate valve imports by 3 months (r = {rm_r['rm_best_r']:.2f})", reproduces exactly, but the correlation is
nearly flat: r is within 0.1 of the peak at every lag from {min(gate_hump)} to +{max(gate_hump)} months, and lag 0 gives
r = {rig_gate[0]:.2f}. After removing each series' own momentum (prewhitening), {n_sig_pw} of {n_pairs} monthly
driverâ€“target pairs have any significant lead, and those are at lag 0â€“1. The quarterly re-test agrees.</li>
<li><b>The early warning that is real comes from publication timing, not from economics.</b> Rigs (weekly) and oil prices (daily) for a month are
public about 5 weeks before that month's valve trade data. That makes them <i>nowcasting</i> inputs: they tell you the
current month early. They don't forecast the next one.</li>
<li><b>Long leads exist only at project level.</b> A FERC pipeline application reaches in-service in a median of
{PIPE['lag_median_y']:.0f} year ({PIPE['lag_median_big_y']:.0f} years for projects of 50+ miles). An LNG final investment decision (FID) reaches first
LNG in a median of {LNG['fid_to_first_lng_median_q']:.0f} quarters. There are too few events for monthly correlation, so these belong in a
project-schedule model, not a regression.</li>
<li><b>Right now the drivers and the valve data disagree.</b> Real WTI is {pct(NOW['wti']['value'])}, rigs {pct(NOW['rigs']['value'])},
oilfield machinery orders {pct(NOW['m3o']['value'])} (nominal), 2025 set a record for LNG FIDs ({yrs_fid.get(2025, 0):.1f} Bcf/d), and
Baker Hughes' implied orders are {pct(bkr_ord)} (4 quarters). But oil and gas valve imports are {pct(NOW[REAL]['value'])} in real terms
(gate {pct(NOW[GATE]['value'])}). Public data can't tell whether this is domestic sourcing after the 2025 tariffs, project valves
classified outside these HS lines, or deliveries still to come. Internal bookings can.</li>
</ol>'''))

# 1. Why O&G first
Y, P, N = '<span class="y">â—</span>', '<span class="p">â—</span>', '<span class="n">â—‹</span>'
rows = [
    ['<b>Oil &amp; gas</b>', Y + ' daily prices', Y + ' FERC dockets, EIA pipeline tracker, LNG list', Y + ' weekly rigs, LNG FIDs', Y + ' monthly EIA, IP', Y + ' M3 oilfield machinery', Y + ' 5 HS lines', Y + ' FLS, BKR backlog', '<b>7 / 7</b>'],
    ['Residential &amp; plumbing', Y + ' rates', N, Y + ' permits', Y + ' starts', N, Y + ' plumbing trim', P + ' Watts, Pentair (no backlog)', '5 / 7'],
    ['Process (chemicals, refining, food)', P + ' capacity use', N, N, Y + ' C30 plant construction, IP', N, P + ' control, butterfly (shared)', P + ' EMR, ITT (diversified)', '3 / 7'],
    ['Power &amp; data centers', P, Y + ' EIA-860M planned (9 vintages)', P + ' interconnection queue (not loaded)', Y + ' C30 power, data centers', N, P + ' butterfly, control (shared)', P + ' Watts', '3 / 7'],
    ['Water &amp; wastewater', N, P + ' WIFIA pending', Y + ' WIFIA closed', Y + ' C30 water, sewer', N, N + ' mostly domestic supply', P + ' Mueller (no backlog)', '2 / 7'],
    ['Semiconductors', N, Y + ' CHIPS awards', P, Y + ' C30 fabs', N, N, N, '2 / 7'],
]
sec.append(('why', '1. Why oil and gas comes first', '''
<p>The chapter order follows how much of the chain each industry has in public data. â— = monthly or faster series with long history,
â— = partial (short, annual, or shared with other industries), â—‹ = nothing usable in the bundle.</p>''' +
            table(['Industry', 'Price / economics', 'Intent', 'Commitment', 'Activity', 'Equipment orders', 'Valve volume link', 'Company orders', 'Stages'], rows, 'grid') +
            '<p class="note">Scoring is the analyst\'s reading of what is in <code>data/public_data/</code> today. Housing would be chapter 2: it has a short, well-measured chain (permits â†’ starts â†’ plumbing trim) but no order data.</p>'))

# 2. Chain
chain = [
    ('L0', 'Price', 'WTI, Henry Hub (real)', 'Daily', '~1â€“5 days', 'Sets drilling and project economics'),
    ('L1', 'Intent', 'FERC pipeline applications; LNG projects listed by EIA', 'Annual docket year; quarterly lists', 'Irregular', 'A sponsor files or announces'),
    ('L2', 'Commitment', 'Rig count; LNG FIDs', 'Weekly; quarterly', '~1 day; next EIA list', 'Money committed: rigs contracted, FID signed'),
    ('L3', 'Equipment orders', 'M3 oil &amp; gas field machinery orders, book-to-bill', 'Monthly', '~33 days', 'Closest public series to an order date'),
    ('L4', 'Activity', 'IP oil &amp; gas extraction; crude, dry gas, LNG exports', 'Monthly', '17â€“60 days', 'Output from the wells and plants'),
    ('L5', 'Valve volume', 'Imports: gate, ball, check, safety &amp; relief, plug', 'Monthly', '~36 days', 'Valves clear customs'),
    ('L6', 'Company orders &amp; revenue', 'Flowserve, Baker Hughes revenue + change in backlog', 'Quarterly', '40â€“90 days', 'Orders booked, revenue recognised'),
    ('L7', 'Aftermarket', 'Refinery utilisation; refining output', 'Monthly', '17â€“60 days', 'Wear and replacement demand'),
]
cards = ''.join(f'<div class="card"><div class="lv">{a}</div><div class="st">{b}</div><div class="sr">{c}</div>'
                f'<div class="mt"><span>{d}</span><span>published {f}</span></div><div class="ev">{g}</div></div>'
                for a, b, c, d, f, g in chain)
sec.append(('chain', '2. The chain, in event order', f'''
<p>Each stage is a different event. A month of data is <b>dated</b> when the event happened and <b>published</b> later, so the chain
runs on two clocks. Event order is the economic story. Publication order is what you can use on a given day.</p>
<div class="chain">{cards}</div>
<h3>When a month's data becomes public</h3>
<p>Days after the end of the reference month. For September 2026, the rig count was public within a day of month end, and the valve trade data about five weeks later.</p>
<div class="fig" id="f_arrival"></div>'''))

# 3. Target
vm_rows = [[e(r['series']), f"{r['corr_yoy_units_vs_real_value']:.2f}", f"${r['real_value_per_unit_2015']:.1f}", f"${r['real_value_per_unit_latest']:.1f}",
            pct(r['units_change_2015_latest_pct']), pct(r['real_value_change_2015_latest_pct'])] for r in AL['volume_metric']]
sec.append(('target', '3. What counts as oil and gas valve demand', f'''
<p>The target is imports for consumption of the five HS 8481 valve types most tied to wells, pipelines and process plants:
gate, ball, check, safety &amp; relief and plug. Together they were <b>{R['og_share_of_all_imports_pct']}%</b> of all valve imports in 2025. Ball and check valves also go
into HVAC, plumbing and general industry, so this basket is <i>oil and gasâ€“weighted</i>, not oil and gasâ€“only. Large project valves (cryogenic LNG
valves, actuated control valves) often fall into the "control &amp; regulating" or "other" lines, which this basket leaves out on purpose
because they mix many industries.</p>
<div class="fig" id="f_mix"></div>
<h3>Units or real dollars?</h3>
<p>The goal is <i>volume</i>. Every line in the basket reports a unit count (<code>{'/'.join(AL['units_used'])}</code>), so units looked like the natural measure. They are not.
A count adds a $3 check valve to a $120 gate valve. When the mix moves toward small valves, units rise while the real spend falls:</p>''' +
            table(['Series', 'Corr. of 12-mo changes, units vs real $', 'Real $ per unit 2015', 'Real $ per unit latest', 'Units 2015â†’latest', 'Real $ 2015â†’latest'], vm_rows) + f'''
<p><b>Decision:</b> real value (deflated by the BLS import price index for metal valves, IZ33291) is the primary measure. Units are
shown per category only. Safety &amp; relief units rose {pct(VM['Safety & relief']['units_change_2015_latest_pct'])} since 2015 while real value fell
{pct(VM['Safety & relief']['real_value_change_2015_latest_pct'])}, which is a mix change, not a demand boom.</p>
<div class="fig" id="f_level"></div>'''))

# 4. Explorer
opts = ''.join(f'<option value="{k}">{e(STAGE[k])}: {e(DLAB[k])}</option>' for k in ['wti', 'hh', 'rigs', 'btb', 'm3o', 'ip211', 'crude', 'gas', 'lng', 'ref', 'ip324'])
sec.append(('explore', '4. Stage by stage: does the signal move first?', f'''
<p>Pick a driver. The top chart puts its 12-month change next to the valve basket's, both standardised so they share one scale.
Hover to see the actual % changes. The bottom chart shows the lead test. Bars are the prewhitened monthly correlation at each lag, and the line is the main report's
smoothed method. Positive lag = the driver moves first.</p>
<div class="ctl"><label>Driver <select id="drv">{opts}</select></label>
<label>Target <select id="tgt"><option value="{REAL}">O&amp;G basket, real value</option><option value="{UNITS}">O&amp;G basket, units</option><option value="{GATE}">Gate valves, real value</option></select></label></div>
<div class="fig" id="f_co"></div>
<div class="fig" id="f_ccf"></div>
<p class="note" id="ccf_note"></p>'''))

# 5. Lead tests
lt = []
for k in ['wti', 'hh', 'rigs', 'btb', 'm3o', 'ip211', 'crude', 'gas', 'lng', 'ref', 'ip324']:
    a, g, q = S[(k, REAL)], S[(k, GATE)], QS[(k, REAL)]
    pw = ', '.join(f'{l} (r {r:.2f})' for l, r in zip(a['pw_sig_lags'], a['pw_sig_r'])) or 'â€”'
    qq = ', '.join(str(l) for l in q['sig_lags_q']) or 'â€”'
    sym = abs(a['rm_best_neg_r']) >= abs(a['rm_best_r']) - 0.1
    verdict = (badge('warn', 'shared cycle') if a['rm_best_q'] < 0.05 and sym else
               badge('warn', 'smoothed only') if a['rm_best_q'] < 0.05 else badge('none', 'no link'))
    if a['pw_sig_lags'] or q['sig_lags_q']:
        verdict = badge('ok', 'coincident')
    lt.append([e(STAGE[k]), e(DLAB[k]), f"{int(a['rm_best_lag'])} m, r {a['rm_best_r']:.2f}", f"{int(a['rm_best_neg_lag'])} m, r {a['rm_best_neg_r']:.2f}",
               f"{int(g['rm_best_lag'])} m, r {g['rm_best_r']:.2f}", pw, qq, f"{FR[k]['release_lag_d']} d", verdict])
sec.append(('tests', '5. Lead tests: smoothed vs prewhitened', f'''
<p>Two tests on the same pairs, sample {R['meta']['start'][:7]} to {R['meta']['last_trade']}:</p>
<ul>
<li><b>Smoothed (the main report's method):</b> 12-month log change of 3-month sums, correlation with HAC errors. Each point overlaps the next
14 months, so slow cycles dominate and the "best lag" is poorly pinned down. The mirror column shows the best lag in the <i>other</i> direction
(valves moving first). When it is about as strong, the link is a shared cycle, not a lead.</li>
<li><b>Prewhitened:</b> monthly log change with month-of-year means removed, then an autoregressive filter fitted to the driver and applied to both series
(Boxâ€“Jenkins). Correlations at lags âˆ’12 to +24, with Benjaminiâ€“Hochberg control across all {R['tests']['n_prewhitened']:,} tests. A quarterly version
(lags âˆ’4 to +8 quarters, {R['tests']['n_quarterly']:,} tests) checks whether monthly shipment noise is hiding a lead.</li>
</ul>''' + table(['Stage', 'Driver', 'Smoothed: best lead, O&G real', 'Smoothed: best mirror lag', 'Smoothed: best lead, gate', 'Prewhitened monthly: significant leads', 'Prewhitened quarterly: significant leads (q)', 'Release lag', 'Reading'], lt) + f'''
<p><b>Reading the table.</b> The smoothed method finds strong, "significant" correlations for most drivers, at leads that range from 0 to 23
months and often with the wrong sign at long lags (oil and gas output at âˆ’0.7 around 20 months). That pattern is what two slow cycles look like, not
procurement timing. Once each series' own momentum is removed, {len(sig_pw)} of {n_pairs} monthly pairs and {len(sig_q)} of {len(R['tests']['quarterly'])}
quarterly pairs keep a significant link, all at lag 0â€“1:
{'; '.join(f"{e(DLAB[r['driver']])} â†’ {e(r['target'])} at {r['pw_sig_lags']} m" for r in sig_pw)}
{'; ' if sig_pw and sig_q else ''}{'; '.join(f"{e(DLAB[r['driver']])} â†’ {e(r['target'])} at {r['sig_lags_q']} q" for r in sig_q)}. Without the COVID and tariff windows, only {len(sig_ex)} remain: {e(ex_txt)}. One isolated
long lag with no neighbours is what chance produces at this many tests.</p>
<p><b>What this does and doesn't say.</b> It doesn't say oil and gas activity is unrelated to valve demand. The cycle-level co-movement is strong
(rigs vs the O&amp;G basket, smoothed, r = {rig_real[0]:.2f} at lag 0). It says that public monthly data cannot resolve <i>when</i> valves follow, so
no lead from this chapter should feed a forecast as a fixed number of months.</p>'''))

# 6. Projects
lp_rows = [[e(p['project']), p['fid_vintage'], f"{p['bcfd']:.2f}", nz(p['first_lng_vintage']) or 'not yet',
            (f"{nz(p['fid_to_first_lng_q']):.0f} q" if nz(p['fid_to_first_lng_q']) is not None else 'â€”'),
            nz(p['stated_first_train_at_fid']) or 'â€”', nz(p['stated_first_train_latest']) or 'â€”'] for p in LNG['projects']]
pend_rows = [[s, int(pend[s]['n']), f"{pend[s]['miles']:,.0f}", f"{pend[s]['cap'] / 1000:,.1f}"]
             for s in ['Announced', 'Pre-applied', 'Applied', 'Approved', 'Construction', 'Part Completed', 'On Hold'] if s in pend]
sec.append(('projects', '6. The project chain: where the long leads are', f'''
<p>Project data measures the chain in <i>event time</i>, project by project, so it can show leads that monthly aggregates blur.</p>
<h3>LNG: FID to first LNG</h3>
<p>New FID capacity is measured as the increase in a project's listed capacity between EIA's quarterly workbooks
({len(LNG['vintages'])} versions, 2018Q4â€“2026Q3, gaps up to {LNG['max_gap_q']} quarters, so an FID is dated to within that window).
Projects already listed in 2018Q4 are excluded, since their FID came earlier. Result: <b>{LNG['new_fid_bcfd']:.1f} Bcf/d</b> of new capacity across
{LNG['n_projects_new']} projects, with 2025 the biggest year ({yrs_fid.get(2025, 0):.1f} Bcf/d).</p>
<div class="fig" id="f_lng"></div>''' +
            table(['Project', 'FID (first listed)', 'Bcf/d', 'First LNG (commissioning)', 'FID â†’ first LNG', 'Stated first train at FID', 'Stated first train now'], lp_rows) + f'''
<p>FID to first LNG took {', '.join(str(x) for x in LNG['fid_to_first_lng_q'])} quarters for the projects that got there (median
{LNG['fid_to_first_lng_median_q']:.0f}). Golden Pass is the outlier at 28 quarters, and its stated date slipped {LNG['slip_max_m']:.0f} months. Most stated dates are
year-only, which hides slips under a year. Valves for a liquefaction train are typically ordered in the first year after FID
<i>[analyst assumption; confirm with internal order history]</i>. That makes the 2025 FIDs a 2025â€“27 valve-order wave, which fits
Baker Hughes' backlog jump (section 7).</p>
<h3>Gas pipelines: FERC application to in-service</h3>
<p>The FERC docket number carries the year the application was filed (<code>CP17-â€¦</code> = 2017). Matching it to the completion date in EIA's tracker
gives an application-to-service lag for {PIPE['n_completed_cp']:,} completed projects: median {PIPE['lag_median_y']:.0f} year overall and
{PIPE['lag_median_big_y']:.0f} years for the {PIPE['n_big']} projects of 50+ miles (75th percentile {PIPE['lag_p75_big_y']:.0f} years). Docket years are annual, so this
is a coarse lead.</p>
<div class="fig" id="f_pipe"></div>
<p>What is in EIA's current tracker, by stage. The early stages (announced to approved) add up to {early_miles:,.0f} miles and
{early_cap / 1000:,.1f} Bcf/d of capacity that has not reached construction:</p>''' +
            table(['Status', 'Projects', 'Miles', 'Capacity, Bcf/d'], pend_rows) +
            '<p class="note">The main report\'s "gas pipeline cost/miles entering service next 12 months" drivers are built from <i>actual</i> completion dates, which were not known at the time (look-ahead). They are dropped here. The tracker should be snapshotted quarterly so that status moves (applied â†’ approved â†’ construction) become a real-time series.</p>'))

# 7. Companies
sec.append(('companies', '7. Company orders: the closest public read on valve bookings', f'''
<p>Implied orders = quarterly revenue + change in remaining performance obligations (RPO, the backlog figure filed in XBRL). Book-to-bill above 1
means orders are running ahead of shipments. Latest 4 quarters to {CO['BKR']['last']}: <b>Baker Hughes book-to-bill {bkr_b2b:.2f}</b>, implied orders
{pct(bkr_ord)}. <b>Flowserve {fls_b2b:.2f}</b>, implied orders {pct(fls_ord)}.</p>
<div class="fig" id="f_co_q"></div>
<p class="note">Baker Hughes' RPO includes LNG compression and long service contracts, so it reads the project wave more than valves alone. Flowserve's RPO as tagged is
smaller than the backlog it reports in its earnings releases. Both include FX and acquisitions. These are corroborating evidence, not a valve series.</p>'''))

# 8. Alignment
cont_ok = all(AL['codes_full_coverage'].values())
glob = [
    ['Event date', 'Each series dates a different event (price, rig on site, order, output, customs clearance, revenue)', badge('ok', 'documented'), 'Chain table in section 2. Lag 0 between orders (L3) and customs clearance (L5) is not "same time" in event terms.'],
    ['Release lag', 'A month is usable only once published', badge('ok', 'applied'), 'Usable lead = statistical lead âˆ’ release lag. All series current to their expected month (table below).'],
    ['Revisions', 'Tests use the latest vintage, not what was known at the time', badge('warn', 'open'), 'G.17 annual revision 24 Nov 2026; trade annual revision each June. Point-in-time re-test needs ALFRED / archived vintages (guide Â§9).'],
    ['Period basis', 'EIA rigs are 4/5-week months; Baker is calendar', badge('ok', 'checked'), f"Splice overlap {AL['rig_overlap']['n']} months, corr {AL['rig_overlap']['corr']:.4f}, max gap {AL['rig_overlap']['max_abs_pct_diff']:.2f}%."],
    ['HS code continuity', 'Re-coded HS lines create false breaks', badge('ok', 'pass') if cont_ok else badge('warn', 'breaks'), f"All {sum(AL['n_codes'].values())} oil and gas HS10 lines cover every month 2010-01 to {R['meta']['last_trade']}; {AL['zero_months']} zero-value months."],
    ['Volume measure', 'Unit counts mix $3 and $120 valves', badge('fix', 'changed'), 'Real value is primary; units per category only (section 3).'],
    ['Real vs nominal', 'Real demand against nominal drivers adds inflation', badge('fix', 'changed'), 'Prices CPI-deflated; M3 orders tested as price-neutral book-to-bill. Nominal orders kept only for reference.'],
    ['Seasonality', 'Trade and EIA volumes are not seasonally adjusted; IP, M3 are', badge('ok', 'handled'), 'Month-of-year means removed from every monthly change before testing.'],
    ['Look-ahead', 'Forward pipeline series use future completion dates', badge('fix', 'removed'), 'Dropped (section 6).'],
    ['Shock windows', 'COVID, 2018â€“19 and 2025 tariffs', badge('ok', 'tested'), f"{AL['window_share_pct']}% of test months. Prewhitened test re-run without them: {len(sig_ex)} pairs significant ({e(ex_txt)}). Most lag 0â€“1 links come from the windows, and no consistent lead appears."],
    ['Smoothing artefacts', '3-month sum + 12-month change overlaps 14 months', badge('fix', 'changed'), 'Leads judged on prewhitened tests only.'],
    ['Running totals vs flows', 'LNG "under construction" is a running total', badge('fix', 'changed'), 'FIDs counted as additions (flow) per quarter.'],
    ['Lag window', '0â€“12 months is too short for projects', badge('fix', 'changed'), 'Monthly âˆ’12â€¦+24; project leads measured in event time (section 6).'],
]
fr_rows = [[e(r['series']), e(r['stage']), r['start'], r['last'], r['expected'], f"{r['release_lag_d']} d",
            badge('ok', 'current') if r['months_behind'] <= 0 else badge('warn', f"{r['months_behind']} m behind")] for r in AL['freshness']]
win_rows = [[e(w['window']), w['start'][:7], w['end'][:7], w['months'], pct(w['og_units_yoy_mean'])] for w in AL['windows']]
sec.append(('alignment', '8. Data alignment checklist', '''
<p>Checks run before any test. The guide (<code>valve_external_data_timing_and_merge_guide.md</code>) covers the first three rows in depth. The rest are added
here.</p>''' + table(['Check', 'Risk', 'Status', 'Result / action'], glob) +
            '<h3>Freshness on 18 Nov 2026</h3>' + table(['Series', 'Stage', 'From', 'Last', 'Expected', 'Release lag', 'Status'], fr_rows) +
            '<h3>Shock windows</h3>' + table(['Window', 'From', 'To', 'Months in sample', 'O&G units, avg 12-mo change'], win_rows) +
            '<p class="note">Window dates are the analyst\'s dating of the policy actions. They are used only as a sensitivity check.</p>'))

# 9. Now
now_rows = []
for k in ['wti', 'hh', 'rigs', 'btb', 'm3o', 'ip211', 'crude', 'gas', 'lng', 'ref']:
    v = NOW[k]['value']
    now_rows.append([e(STAGE[k]), e(DLAB[k]), NOW[k]['month'], (f'{v:+.2f} (ratio)' if k == 'btb' else f'{v:+.1f} pp' if k == 'ref' else pct(v))])
for t in [REAL, UNITS] + [f'{c}: real value' for c in R['meta']['og_cats']]:
    now_rows.append(['L5 Valve volume', e(t), NOW[t]['month'], pct(NOW[t]['value'])])
sec.append(('now', '9. Where the chain stands now', '''
<p>12-month change of the latest 3 months vs the same 3 months a year earlier. Book-to-bill shows the change in the ratio; refinery utilisation the change in percentage points.</p>''' +
            table(['Stage', 'Series', 'Latest month', 'Change vs a year earlier'], now_rows) + f'''
<p>The upstream end of the chain is rising: oil prices, rigs, machinery orders, LNG FIDs, Baker Hughes orders. The valve import end is falling.
Three explanations fit the public data, and it cannot tell them apart:</p>
<ol>
<li><b>Sourcing shift:</b> 2025 tariffs moved purchases to domestic valve makers. Check against the 2025 AIES (expected ~Sep 2027) or your own
domestic vs imported mix.</li>
<li><b>Classification:</b> project valves for LNG and pipelines land in "control &amp; regulating" or "other" lines, not in this basket.</li>
<li><b>Timing:</b> orders are being placed now (Baker Hughes book-to-bill {bkr_b2b:.2f}) and will clear customs later. This is the one that matters for a forecast, and it is
exactly what internal order dates can measure.</li>
</ol>'''))

# 10. Next
sec.append(('next', '10. What changes in the main report, and what internal data settles', '''
<h3>Changes to carry back into <code>valve_demand_eda.html</code></h3>
<ul>
<li>Restate "rig count leads gate valves by 3 months (r = 0.84)" as a coincident cycle link. The lead is not resolved.</li>
<li>Drop the two forward-looking pipeline drivers (look-ahead).</li>
<li>Test leads on prewhitened data for every driver, not only the project drivers.</li>
<li>Use the price-neutral book-to-bill in place of nominal M3 orders, and deflate price drivers.</li>
<li>Replace the near-term "vote" for oil and gas categories with a nowcast: the fast series estimate the current month before trade data arrives.</li>
</ul>
<h3>What only internal data can answer</h3>
<ul>
<li><b>Order-to-ship lag by product and end-market</b>: the missing link between L3 (orders) and L5 (customs). Needs order, ship and invoice dates
per line and a customer industry code (NAICS/SIC). Guide Â§11.5 has the method.</li>
<li><b>Project valve timing</b>: match your large orders to LNG and pipeline projects (customer, site, FERC docket) to measure FID â†’ order â†’ ship
directly.</li>
<li><b>Category mapping</b>: your SKUs mapped to HS10 lines and end markets gives the oil and gas share of each line, which replaces the basket assumption in section 3.</li>
</ul>
<h3>Data still to get (oil and gas)</h3>
<ul>
<li>Quarterly snapshots of the EIA pipeline tracker and the FERC pending list (status changes as a real-time series).</li>
<li>Rigs by basin and type (Baker Hughes workbooks are in the bundle; this chapter uses the U.S. total).</li>
<li>Flowserve and Baker Hughes orders as reported in earnings releases (the bookings figure, not the XBRL RPO).</li>
<li>Imports of "control &amp; regulating" and "other" valves by origin country, to test the classification and sourcing explanations.</li>
</ul>'''))

sec.append(('method', 'Method notes', f'''
<ul>
<li>Code: <code>og_chapter.py</code> (analysis, writes <code>out/og/*.csv</code> and <code>og_data.json</code>) and <code>og_build_html.py</code> (this page).
Loaders are reused from <code>prep.py</code> and <code>eda.py</code>.</li>
<li>Real import value = HS10 imports for consumption Ã· IZ33291 (2017 = 100), carried forward at most 2 months.</li>
<li>Prewhitening: AR order chosen by AIC (max 12 monthly, 4 quarterly) on the driver; the same filter applied to the target. p-values from the normal
approximation rÂ·âˆšn; Benjaminiâ€“Hochberg across all lags, drivers and targets in each family.</li>
<li>Smoothed method: identical to the main report (<code>eda.yoy_transform</code>, <code>eda.hac_corr</code>, 15 HAC lags).</li>
<li>Implied orders: XBRL <code>RevenueRemainingPerformanceObligation</code>, latest filing per period end; revenue from <code>prep.load_sec_quarterly</code>.</li>
<li>Built {R['meta']['built']}. Trade data through {R['meta']['last_trade']}.</li>
</ul>'''))

# ----------------------------------------------------------------------------- page
CSS = '''
:root{--bg:#fcfcfb;--panel:#ffffff;--ink:#0b0b0b;--ink2:#52514e;--ink3:#8a8984;--line:#e4e3df;--accent:#2a78d6;
--s1:#2a78d6;--s2:#eb6834;--s3:#1baf7a;--s4:#eda100;--s5:#e87ba4;--ok:#0a7d3b;--okbg:#e5f4ea;--warn:#8a5a00;--warnbg:#fdf1d8;--fix:#1c5cab;--fixbg:#e3eefb;--none:#6b6a66;--nonebg:#efeeea;color-scheme:light}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.6 -apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif}
main{max-width:1120px;margin:0 auto;padding:24px 16px 80px}
header{border-bottom:1px solid var(--line);padding-bottom:16px;margin-bottom:8px}
.kicker{font-size:12px;letter-spacing:.08em;text-transform:uppercase;color:var(--ink3)}
h1{font-size:28px;line-height:1.25;margin:6px 0 8px}h2{font-size:21px;margin:44px 0 10px;padding-top:8px;border-top:1px solid var(--line)}
h3{font-size:16px;margin:24px 0 6px}p,li{color:var(--ink)}.sub{color:var(--ink2);margin:0}
nav{display:flex;flex-wrap:wrap;gap:6px 14px;margin:14px 0 0;font-size:13px}nav a{color:var(--ink2);text-decoration:none}nav a:hover{color:var(--accent)}
.kf li{margin-bottom:10px}
.tw{overflow-x:auto;margin:10px 0 14px;border:1px solid var(--line);border-radius:8px;background:var(--panel)}
table{border-collapse:collapse;width:100%;font-size:13px}th,td{padding:7px 10px;text-align:left;vertical-align:top;border-bottom:1px solid var(--line)}
th{color:var(--ink2);font-weight:600;background:var(--bg);position:sticky;top:0}tr:last-child td{border-bottom:none}
table.grid td{white-space:nowrap}.y{color:var(--ok)}.p{color:var(--warn)}.n{color:var(--ink3)}
.note{font-size:13px;color:var(--ink2)}code{font-size:12.5px;background:var(--nonebg);padding:1px 5px;border-radius:4px}
.b{display:inline-block;font-size:12px;font-weight:600;padding:1px 8px;border-radius:999px;white-space:nowrap}
.b-ok{color:var(--ok);background:var(--okbg)}.b-warn{color:var(--warn);background:var(--warnbg)}.b-fix{color:var(--fix);background:var(--fixbg)}.b-none{color:var(--none);background:var(--nonebg)}
.chain{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:10px;margin:14px 0}
.card{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:12px;position:relative}
.lv{font-size:12px;font-weight:700;color:var(--accent)}.st{font-weight:650;margin:2px 0 4px}.sr{font-size:13px;color:var(--ink)}
.mt{display:flex;justify-content:space-between;gap:8px;font-size:12px;color:var(--ink3);margin:6px 0 4px}.ev{font-size:12.5px;color:var(--ink2)}
.fig{background:var(--panel);border:1px solid var(--line);border-radius:10px;margin:12px 0;min-height:340px}
.ctl{display:flex;flex-wrap:wrap;gap:12px;margin:10px 0}.ctl label{font-size:13px;color:var(--ink2);display:flex;gap:6px;align-items:center}
select,button{font:inherit;font-size:13px;color:var(--ink);background:var(--panel);border:1px solid var(--line);border-radius:6px;padding:4px 8px;max-width:100%}
'''

nav = ''.join(f'<a href="#{k}">{e(t.split(". ", 1)[-1])}</a>' for k, t, _ in sec)
body = ''.join(f'<section id="{k}"><h2>{t}</h2>{h}</section>' for k, t, h in sec)
data = {k: R[k] for k in ('series', 'ccf', 'ccf_q', 'mix', 'lng', 'pipelines', 'companies', 'meta')}
data['freshness'] = AL['freshness']
data['labels'] = DLAB
data['stages'] = STAGE

JS = r'''
const D = DATA;
const css = n => getComputedStyle(document.documentElement).getPropertyValue(n).trim();
function base(extra){ return Object.assign({paper_bgcolor:'rgba(0,0,0,0)', plot_bgcolor:'rgba(0,0,0,0)',
  font:{color:css('--ink2'), size:12}, margin:{l:56,r:16,t:40,b:44}, hovermode:'x unified',
  legend:{orientation:'h', y:-0.18}, xaxis:{gridcolor:css('--line'), zerolinecolor:css('--line'), linecolor:css('--line')},
  yaxis:{gridcolor:css('--line'), zerolinecolor:css('--ink3'), linecolor:css('--line')}}, extra||{}); }
function deep(a,b){ for(const k in b){ if(b[k]&&typeof b[k]==='object'&&!Array.isArray(b[k])) a[k]=deep(a[k]||{},b[k]); else a[k]=b[k]; } return a; }
function draw(id, data, layout){ Plotly.react(id, data, deep(base(), layout||{}), {displayModeBar:false, responsive:true}); }
const z = a => { const v=a.filter(x=>x!=null); const m=v.reduce((s,x)=>s+x,0)/v.length; const sd=Math.sqrt(v.reduce((s,x)=>s+(x-m)**2,0)/v.length); return a.map(x=>(x-m)/sd); };

function arrival(){
  const f = D.freshness.slice().sort((a,b)=>a.release_lag_d-b.release_lag_d);
  draw('f_arrival', [{type:'bar', orientation:'h', y:f.map(r=>r.stage.split(' ')[0]+'  '+r.series), x:f.map(r=>r.release_lag_d),
     marker:{color:f.map(r=>r.stage.startsWith('L5')?css('--s2'):css('--s1'))}, text:f.map(r=>r.release_lag_d+' d'), textposition:'outside',
     cliponaxis:false, hovertemplate:'%{y}: %{x} days after month end<extra></extra>'}],
    {title:{text:'Release lag, days after the end of the reference month'}, hovermode:'closest', margin:{l:330,r:40,t:40,b:64},
     xaxis:{title:'days', range:[0,70]}, yaxis:{automargin:true}, height:420, showlegend:false});
}
function mix(){
  const cols=['--s1','--s2','--s3','--s4','--s5'];
  draw('f_mix', D.meta.og_cats.map((c,i)=>({type:'bar', name:c, x:D.mix.years, y:D.mix.cats[c], marker:{color:css(cols[i]), line:{color:css('--panel'), width:1}},
     hovertemplate:c+': $%{y:.2f} bn<extra></extra>'})), {barmode:'stack', title:{text:'O&G valve basket imports by type, $ billion (nominal, full years)'}, yaxis:{title:'$ bn'}});
}
function level(){
  draw('f_level', [{type:'scatter', mode:'lines', name:'Real value, 12-month sum ($bn, 2017 prices)', x:D.series.og_real_12m.x, y:D.series.og_real_12m.y, line:{color:css('--s1'), width:2}}],
    {title:{text:'O&G valve basket imports, real value, 12-month rolling sum ($ billion, 2017 prices)'}, yaxis:{title:'$ bn'}, showlegend:false});
}
function explorer(){
  const k=document.getElementById('drv').value, t=document.getElementById('tgt').value;
  const T=D.series[t], xs=D.series[k];
  draw('f_co', [
    {type:'scatter', mode:'lines', name:'Valve imports: '+t, x:T.x, y:z(T.y), customdata:T.y,
     line:{color:css('--s1'), width:2}, hovertemplate:'valves %{customdata:.1f}%<extra></extra>'},
    {type:'scatter', mode:'lines', name:D.labels[k], x:xs.x, y:z(xs.y), customdata:xs.y, line:{color:css('--s2'), width:2},
     hovertemplate:D.labels[k]+' %{customdata:.1f}'+(['btb','ref'].includes(k)?' pp':'%')+'<extra></extra>'}],
    {title:{text:'12-month change, standardised (hover for actual values)'}, yaxis:{title:'standard deviations'}});
  const c=D.ccf[k][t];
  const sig=c.q.map(q=>q<0.05);
  draw('f_ccf', [
    {type:'bar', name:'Prewhitened monthly r', x:c.lag, y:c.r, marker:{color:c.r.map((r,i)=>sig[i]?css('--s2'):css('--ink3')), line:{color:css('--panel'),width:1}},
     hovertemplate:'lag %{x} m: r=%{y:.2f}<extra></extra>'},
    {type:'scatter', mode:'lines', name:'Smoothed method r (main report)', x:c.lag, y:c.r_rm, line:{color:css('--s1'), width:2}, hovertemplate:'smoothed r=%{y:.2f}<extra></extra>'}],
    {title:{text:'Correlation by lag (positive = driver moves first). Orange bars = significant after BH'}, hovermode:'closest',
     xaxis:{title:'lag (months)', dtick:3}, yaxis:{title:'r', range:[-1,1]},
     shapes:[{type:'line', x0:0, x1:0, y0:-1, y1:1, line:{color:css('--ink3'), dash:'dot', width:1}}]});
  const pk=c.lag.reduce((b,l,i)=>Math.abs(c.r_rm[i])>Math.abs(c.r_rm[b])?i:b, 0);
  const ns=sig.filter(Boolean).length;
  document.getElementById('ccf_note').textContent = `Smoothed method peaks at lag ${c.lag[pk]} (r = ${c.r_rm[pk].toFixed(2)}). Prewhitened: ${ns} of ${c.lag.length} lags significant after multiple-testing control.`;
}
function lng(){
  draw('f_lng', [
    {type:'bar', name:'New FID capacity added (Bcf/d)', x:D.lng.fid_years.x.map(String), y:D.lng.fid_years.y, marker:{color:css('--s1')}, hovertemplate:'%{x}: %{y:.2f} Bcf/d<extra></extra>'}],
    {title:{text:'LNG: new FID capacity by year first listed by EIA, Bcf/d'}, hovermode:'closest', yaxis:{title:'Bcf/d'}, xaxis:{type:'category'}, showlegend:false});
}
function pipe(){
  draw('f_pipe', [{type:'bar', name:'Completed projects', x:D.pipelines.lag_dist.x, y:D.pipelines.lag_dist.y, marker:{color:css('--s1')}, hovertemplate:'%{x} years: %{y} projects<extra></extra>'}],
    {title:{text:'Gas pipelines: years from FERC application (docket year) to completion, number of projects'}, hovermode:'closest', xaxis:{title:'years', dtick:1}, yaxis:{title:'projects'}, showlegend:false});
}
function compq(){
  const C=D.companies;
  draw('f_co_q', [
    {type:'scatter', mode:'lines', name:'Baker Hughes implied orders', x:C.BKR.orders_yoy.x, y:C.BKR.orders_yoy.y, line:{color:css('--s2'), width:2}},
    {type:'scatter', mode:'lines', name:'Flowserve implied orders', x:C.FLS.orders_yoy.x, y:C.FLS.orders_yoy.y, line:{color:css('--s3'), width:2}},
    {type:'scatter', mode:'lines', name:'O&G valve imports, real', x:C.og_real_yoy_q.x, y:C.og_real_yoy_q.y, line:{color:css('--s1'), width:2}}],
    {title:{text:'4-quarter sums, % change vs a year earlier'}, yaxis:{title:'%', ticksuffix:'%'}, xaxis:{range:['2019-01-01', C.og_real_yoy_q.x[C.og_real_yoy_q.x.length-1]]}});
}
function all(){ arrival(); mix(); level(); explorer(); lng(); pipe(); compq(); }
document.getElementById('drv').addEventListener('change', explorer);
document.getElementById('tgt').addEventListener('change', explorer);
document.getElementById('drv').value='rigs';
document.getElementById('tgt').value='Gate: real value';
all();
'''

page = f'''<!doctype html><html lang="en" data-theme="light"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Oil and Gas Valve Chain</title><style>{CSS}</style><script>{PLOTLY}</script></head><body><main>
<header><div class="kicker">U.S. valve demand Â· Chapter 1 of the industry restructure Â· DRAFT</div>
<h1>Oil &amp; gas: from first signal to valve volume</h1>
<p class="sub">Public data only. Built {R['meta']['built']}, valve trade data through {R['meta']['last_trade']}. Companion to <code>valve_demand_eda.html</code> and
<code>valve_external_data_timing_and_merge_guide.md</code>.</p><nav>{nav}</nav></header>
{body}
</main><script>const DATA = {json.dumps(data, separators=(',', ':'))};</script><script>{JS}</script></body></html>'''
out = os.path.join(HERE, 'og_chapter.html')
open(out, 'w', encoding='utf-8').write(page)
print('wrote', out, f'{len(page) / 1e6:.1f} MB')
```

## og_chapter.py

```python
"""Oil & gas chapter: from the earliest public signal to valve volume.

Draft chapter 1 of the industry-by-industry restructure of valve_demand_eda.html.
Reuses the loaders in prep.py / eda.py so every number traces back to the same raw files.

Chain (event order):
  L0 price            WTI, Henry Hub (real, CPI-deflated)
  L1 intent           FERC pipeline applications (docket year), LNG trains first listed      [annual / quarterly, descriptive]
  L2 commitment       rig count (weekly -> calendar month), LNG FIDs (first 'under construction' vintage)
  L3 equipment orders M3 mining/oil & gas field machinery: book-to-bill (price-neutral) and nominal orders
  L4 activity         IP oil & gas extraction, crude and dry-gas production, LNG exports
  L5 valve volume     imports of the O&G valve basket (gate, ball, check, safety & relief, plug): UNITS and real value
  L6 revenue          Flowserve, Baker Hughes revenue and implied orders (revenue + change in RPO)
  L7 aftermarket      refinery utilisation, IP petroleum & coal products

Alignment checks run before any test (section 'alignment' in the output). Tests:
  A  the main report's method: 12-month log change of 3-month sums, HAC correlation, lags -12..24
  B  prewhitened cross-correlation: monthly log change, month-of-year means removed, AR(p) filter fitted on the
     driver and applied to both series (Box-Jenkins), lags -12..24, Benjamini-Hochberg across the chapter.
     Sensitivity: same test with COVID and tariff windows excluded.

Run:  .venv/bin/python valve_eda/og_chapter.py      -> valve_eda/out/og/og_data.json + CSVs
"""
import glob
import json
import os
import re
import sys
import warnings

import numpy as np
import pandas as pd
from scipy import stats
from statsmodels.stats.multitest import multipletests
from statsmodels.tsa.ar_model import AutoReg, ar_select_order

warnings.filterwarnings('ignore')
HERE = os.path.dirname(os.path.abspath(__file__))
sys.path.insert(0, HERE)
import prep  # noqa: E402
import eda  # noqa: E402

OUT = os.path.join(HERE, 'out', 'og') + '/'
os.makedirs(OUT, exist_ok=True)
TODAY = pd.Timestamp('2026-11-18')
START = '2011-01-01'
LAGS = list(range(-12, 25))  # negative = valve imports move BEFORE the driver

OG_CATS = ['Gate', 'Ball', 'Check', 'Safety & relief', 'Plug']
WINDOWS = {  # sensitivity windows (analyst dating)
    'COVID': ('2020-03-01', '2021-12-01'),
    'Tariffs 2018-19 (Sec. 232 steel, Sec. 301 China)': ('2018-03-01', '2019-06-01'),
    'Tariffs 2025': ('2025-02-01', '2025-12-01'),
}


# ----------------------------------------------------------------------------- helpers
def ser(s, nd=4):
    s = s.dropna()
    return dict(x=[d.strftime('%Y-%m-%d') for d in s.index], y=[round(float(v), nd) for v in s.values])


def yoy3(s, kind='log'):
    return eda.yoy_transform(s, kind) * (100 if kind == 'log' else 1)


def in_windows(idx):
    m = np.zeros(len(idx), dtype=bool)
    for a, b in WINDOWS.values():
        m |= (idx >= a) & (idx <= b)
    return m


def monthly_change(s, kind):
    """Monthly log change (or difference), month-of-year means removed (handles NSA series; harmless for SA)."""
    s = s.asfreq('MS')
    d = np.log(s.where(s > 0)).diff() if kind == 'log' else s.diff()
    d = d[START:]
    return d - d.groupby(d.index.month).transform('mean')


def ar_filter(x, maxp=12):
    xs = x.dropna()
    sel = ar_select_order(xs.values, maxlag=maxp, ic='aic', trend='c')
    p = max(sel.ar_lags) if sel.ar_lags else 0
    phi = AutoReg(xs.values, lags=p, trend='c').fit().params[1:] if p else np.array([])
    return p, phi


def apply_filter(s, phi):
    out = s.copy()
    for i, ph in enumerate(phi, 1):
        out = out - ph * s.shift(i)
    return out


def corr_at(ey, ex, k, mask=None):
    z = pd.concat([ey, ex.shift(k)], axis=1).dropna()
    if mask is not None:
        z = z[~in_windows(z.index)]
    n = len(z)
    if n < 24:
        return np.nan, np.nan, n
    r = float(np.corrcoef(z.iloc[:, 0], z.iloc[:, 1])[0, 1])
    p = float(2 * (1 - stats.norm.cdf(abs(r) * np.sqrt(n))))
    return r, p, n


# ----------------------------------------------------------------------------- data
print('loading ...')
fred = prep.load_fred()
eia = prep.load_eia()
RIG = 'Rotary rigs, oil+gas (count)'
rigs, rig_overlap = prep.rigs_spliced(eia[RIG].copy(), prep.load_baker_weekly())
cpi = eda.rebase(eda.monthly(fred['CPIAUCSL']))
tr = pd.read_csv(os.path.join(HERE, 'out', 'trade_hs10_monthly.csv'), parse_dates=['date'], dtype={'hs10': str})
imp = tr[tr.flow == 'imports']
last_trade = imp.date.max()

# import deflator (IZ33291), at most 2 months carried forward
defl = eda.rebase(eda.monthly(fred['IZ33291']))
idx = pd.date_range('2010-01-01', last_trade, freq='MS')
defl = defl.reindex(idx).ffill(limit=2)

val = imp.pivot_table(index='date', columns='category', values='value', aggfunc='sum').reindex(idx)
qty = imp.pivot_table(index='date', columns='category', values='qty', aggfunc='sum').reindex(idx)
real = val.div(defl, axis=0) * 100

T = {  # targets
    'O&G valve imports: units': qty[OG_CATS].sum(axis=1, min_count=len(OG_CATS)),
    'O&G valve imports: real value': real[OG_CATS].sum(axis=1, min_count=len(OG_CATS)),
}
for c in OG_CATS:
    T[f'{c}: real value'] = real[c]
    T[f'{c}: units'] = qty[c]
TARGET_MAIN = ['O&G valve imports: units', 'O&G valve imports: real value']
RM_TARGETS = TARGET_MAIN + ['Gate: real value']  # also run through the main report's smoothed method

# drivers
wti = prep.monthly_complete(fred['DCOILWTICO'])
hh = eda.monthly(fred['MHHNGSP'])
no, vs = eda.monthly(fred['A33DNO']), eda.monthly(fred['A33DVS'])
btb = no.rolling(3).sum() / vs.rolling(3).sum()
DRV = [  # key, label, stage, series, kind, event, basis, sa, units, release lag (days), source
    ('wti', 'WTI crude price (real)', 'L0 Price', wti / cpi.reindex(wti.index) * 100, 'log', 'Daily spot price, month mean',
     'Calendar month; month in progress dropped', 'n/a', 'Real (CPI, 2017=100)', 1, 'FRED DCOILWTICO / CPIAUCSL'),
    ('hh', 'Henry Hub gas price (real)', 'L0 Price', hh / cpi.reindex(hh.index) * 100, 'log', 'Daily spot price, month mean',
     'Calendar month', 'n/a', 'Real (CPI, 2017=100)', 5, 'FRED MHHNGSP / CPIAUCSL'),
    ('rigs', 'Rotary rig count (oil + gas)', 'L2 Commitment', rigs, 'log', 'Rigs drilling in the survey week',
     'EIA 4/5-week months to 2012, Baker Hughes calendar-month mean of weekly counts from 2013', 'NSA', 'Count', 1,
     'EIA PET.zip + Baker Hughes weekly'),
    ('btb', 'Oil & gas field machinery: book-to-bill', 'L3 Equipment orders', btb, 'diff', 'Orders placed / shipments (3-month sums)',
     'Calendar month', 'SA', 'Ratio (price-neutral)', 33, 'FRED A33DNO / A33DVS (Census M3)'),
    ('m3o', 'Oil & gas field machinery: new orders (nominal)', 'L3 Equipment orders', no, 'log', 'Orders placed, net of cancellations',
     'Calendar month', 'SA', 'NOMINAL $ (no oilfield-machinery deflator in bundle)', 33, 'FRED A33DNO (Census M3)'),
    ('ip211', 'Industrial production: oil & gas extraction', 'L4 Activity', eda.monthly(fred['IPG211S']), 'log', 'Physical output',
     'Calendar month', 'SA', 'Real index', 17, 'FRED IPG211S (Fed G.17)'),
    ('crude', 'Crude oil production', 'L4 Activity', eia['Crude oil field production (kb/d)'], 'log', 'Volume produced',
     'Calendar month', 'NSA', 'kb/d', 60, 'EIA PSM (PET.zip)'),
    ('gas', 'Dry natural gas production', 'L4 Activity', eia['Dry gas production (MMcf)'], 'log', 'Volume produced',
     'Calendar month', 'NSA', 'MMcf', 60, 'EIA NGM (NG.zip)'),
    ('lng', 'LNG exports', 'L4 Activity', eia['LNG exports (MMcf)'], 'log', 'Volume exported',
     'Calendar month', 'NSA', 'MMcf', 60, 'EIA NGM (NG.zip)'),
    ('ref', 'Refinery utilisation', 'L7 Aftermarket', eia['Refinery utilization (%)'], 'diff', 'Crude runs / operable capacity',
     'Calendar month', 'NSA', 'pp', 60, 'EIA PSM (PET.zip)'),
    ('ip324', 'Industrial production: petroleum & coal products', 'L7 Aftermarket', eda.monthly(fred['IPG324S']), 'log', 'Physical output',
     'Calendar month', 'SA', 'Real index', 17, 'FRED IPG324S (Fed G.17)'),
]
D = {k: dict(label=l, stage=st, s=s.dropna().sort_index(), kind=kd, event=ev, basis=b, sa=sa, units=u, lag_d=lg, src=src)
     for k, l, st, s, kd, ev, b, sa, u, lg, src in DRV}

R = dict(meta=dict(built=TODAY.strftime('%Y-%m-%d'), last_trade=last_trade.strftime('%Y-%m'), start=START, og_cats=OG_CATS,
                   windows={k: list(v) for k, v in WINDOWS.items()}, lags=LAGS))

# ============================================================================= ALIGNMENT CHECKS
print('alignment checks ...')
AL = {}

# (1) HTS code continuity at January boundaries, O&G categories
codes = imp[imp.category.isin(OG_CATS)].groupby(['category', 'hs10']).agg(first=('date', 'min'), last=('date', 'max'),
                                                                         desc=('desc', 'first'), units=('unit', lambda u: '/'.join(sorted(set(map(str, u))))))
codes = codes.reset_index()
cont = []
for c in OG_CATS:
    cc = codes[codes.category == c]
    years = sorted(set(cc['first'].dt.year[cc['first'] > idx[0]]) | set((cc['last'].dt.year + 1)[cc['last'] < last_trade]))
    for y in years:
        started = cc[(cc['first'].dt.year == y) & (cc['first'] > idx[0])]
        ended = cc[(cc['last'].dt.year == y - 1) & (cc['last'] < last_trade)]
        prev12 = val.loc[f'{y-1}-01-01':f'{y-1}-12-01', c].sum()
        next12 = val.loc[f'{y}-01-01':f'{y}-12-01', c].sum()
        v_end = imp[imp.hs10.isin(ended.hs10) & (imp.date.dt.year == y - 1)].value.sum()
        v_start = imp[imp.hs10.isin(started.hs10) & (imp.date.dt.year == y)].value.sum()
        # level break: Jan-Mar vs prior Oct-Dec, compared with the same ratio in years without code changes
        q1 = val.loc[f'{y}-01-01':f'{y}-03-01', c].sum(); q4 = val.loc[f'{y-1}-10-01':f'{y-1}-12-01', c].sum()
        cont.append(dict(category=c, year=int(y), codes_ended=int(len(ended)), codes_started=int(len(started)),
                         ended_share_prior_year_pct=round(100 * v_end / prev12, 1) if prev12 else None,
                         started_share_new_year_pct=round(100 * v_start / next12, 1) if next12 else None,
                         q1_over_q4=round(q1 / q4, 3) if q4 else None))
cont = pd.DataFrame(cont, columns=['category', 'year', 'codes_ended', 'codes_started', 'ended_share_prior_year_pct',
                                   'started_share_new_year_pct', 'q1_over_q4'])
AL['codes_full_coverage'] = {c: bool(((codes.category == c) & (codes['first'] == idx[0]) & (codes['last'] == last_trade)).sum()
                                     == (codes.category == c).sum()) for c in OG_CATS}
AL['zero_months'] = int((imp[imp.category.isin(OG_CATS)].value == 0).sum())
# typical Q1/Q4 ratio in years with no code change, per category
typ = {}
for c in OG_CATS:
    chg = set(cont[cont.category == c].year)
    rr = [val.loc[f'{y}-01-01':f'{y}-03-01', c].sum() / val.loc[f'{y-1}-10-01':f'{y-1}-12-01', c].sum()
          for y in range(2011, last_trade.year + 1) if y not in chg and pd.Timestamp(f'{y}-03-01') <= last_trade]
    typ[c] = (float(np.median(rr)), float(np.min(rr)), float(np.max(rr))) if rr else (np.nan,) * 3
cont['typical_q1_over_q4_no_change'] = [round(typ[c][0], 3) for c in cont.category]
cont['outside_normal_range'] = [bool(r is not None and not (typ[c][1] <= r <= typ[c][2])) for c, r in zip(cont.category, cont.q1_over_q4)]
cont.to_csv(OUT + 'hts_code_continuity.csv', index=False)
codes.assign(first=codes['first'].dt.strftime('%Y-%m'), last=codes['last'].dt.strftime('%Y-%m')).to_csv(OUT + 'og_hs10_codes.csv', index=False)
AL['continuity'] = cont.to_dict('records')
AL['continuity_typical'] = {c: [round(v, 3) for v in t] for c, t in typ.items()}
AL['n_codes'] = {c: int((codes.category == c).sum()) for c in OG_CATS}
AL['units_used'] = sorted(set('/'.join(codes.units).split('/')))

# (2) volume metric: units vs real value
vm = []
for c in OG_CATS + ['O&G basket']:
    u = T['O&G valve imports: units'] if c == 'O&G basket' else qty[c]
    v = T['O&G valve imports: real value'] if c == 'O&G basket' else real[c]
    yu, yv = yoy3(u), yoy3(v)
    z = pd.concat([yu, yv], axis=1).dropna()[START:]
    uv = (v.rolling(12).sum() / u.rolling(12).sum())
    vm.append(dict(series=c, corr_yoy_units_vs_real_value=round(float(z.corr().iloc[0, 1]), 2),
                   real_value_per_unit_2015=round(float(uv['2015-12-01']), 1), real_value_per_unit_latest=round(float(uv.dropna().iloc[-1]), 1),
                   units_change_2015_latest_pct=round(100 * (u.rolling(12).sum().dropna().iloc[-1] / u.rolling(12).sum()['2015-12-01'] - 1), 1),
                   real_value_change_2015_latest_pct=round(100 * (v.rolling(12).sum().dropna().iloc[-1] / v.rolling(12).sum()['2015-12-01'] - 1), 1)))
AL['volume_metric'] = vm

# (3) freshness and release-lag alignment, per series
fr = []
for k, d in D.items():
    last = d['s'].index.max()
    exp = eda.expected_month(d['lag_d'], TODAY)
    fr.append(dict(key=k, series=d['label'], stage=d['stage'], start=d['s'].index.min().strftime('%Y-%m'), last=last.strftime('%Y-%m'),
                   expected=exp.strftime('%Y-%m'), months_behind=eda.months_between(last, exp), release_lag_d=d['lag_d']))
for t in TARGET_MAIN:
    last = T[t].dropna().index.max(); exp = eda.expected_month(36, TODAY)
    fr.append(dict(key=t, series=t, stage='L5 Valve volume', start=T[t].dropna().index.min().strftime('%Y-%m'), last=last.strftime('%Y-%m'),
                   expected=exp.strftime('%Y-%m'), months_behind=eda.months_between(last, exp), release_lag_d=36))
AL['freshness'] = fr
AL['rig_overlap'] = rig_overlap

# (4) look-ahead: the main report's forward pipeline drivers use realised completion dates
AL['lookahead_excluded'] = ['Gas pipeline projects: cost entering service next 12m', 'Gas pipeline projects: miles entering service next 12m']

# (5) shock windows: how much of the test sample they cover, and import behaviour inside them
tgt = yoy3(T['O&G valve imports: units'])[START:].dropna()
AL['window_share_pct'] = round(100 * in_windows(tgt.index).mean(), 1)
AL['windows'] = [dict(window=k, start=a, end=b, months=int(((tgt.index >= a) & (tgt.index <= b)).sum()),
                      og_units_yoy_mean=round(float(tgt[a:b].mean()), 1)) for k, (a, b) in WINDOWS.items()]

# ============================================================================= TESTS
print('tests ...')
rows_a, rows_b = [], []
filters = {}
targets_tested = TARGET_MAIN + [f'{c}: real value' for c in OG_CATS]
for k, d in D.items():
    ex_raw = monthly_change(d['s'], d['kind'])
    p, phi = ar_filter(ex_raw)
    filters[k] = dict(p=int(p))
    ex = apply_filter(ex_raw, phi)
    xa = yoy3(d['s'], d['kind'])
    for t in targets_tested:
        ey = apply_filter(monthly_change(T[t], 'log'), phi)
        ya = yoy3(T[t])[START:]
        for lag in LAGS:
            r, pv, n = corr_at(ey, ex, lag)
            rx, px, nx = corr_at(ey, ex, lag, mask=True)
            rows_b.append(dict(driver=k, target=t, lag=lag, r=r, p=pv, n=n, r_ex_windows=rx, p_ex=px, n_ex=nx))
            if t in RM_TARGETS:
                ra, pa, na = eda.hac_corr(ya, xa.shift(lag))
                rows_a.append(dict(driver=k, target=t, lag=lag, r=ra, p=pa, n=na))
A = pd.DataFrame(rows_a)
B = pd.DataFrame(rows_b)
ok = B.p.notna()
B.loc[ok, 'q'] = multipletests(B.loc[ok, 'p'], method='fdr_bh')[1]
okx = B.p_ex.notna()
B.loc[okx, 'q_ex'] = multipletests(B.loc[okx, 'p_ex'], method='fdr_bh')[1]
okA = A.p.notna()
A.loc[okA, 'q'] = multipletests(A.loc[okA, 'p'], method='fdr_bh')[1]
A.to_csv(OUT + 'tests_report_method.csv', index=False)
B.to_csv(OUT + 'tests_prewhitened.csv', index=False)

summ = []
for k, d in D.items():
    for t in targets_tested:
        b = B[(B.driver == k) & (B.target == t)]
        bp = b[b.lag >= 0]
        best = bp.loc[bp.r.abs().idxmax()]
        sig = b[b.q < 0.05]
        sig_pos = sig[sig.lag >= 0]
        sig_neg = sig[sig.lag < 0]
        row = dict(driver=k, label=d['label'], stage=d['stage'], target=t, ar_p=filters[k]['p'],
                   pw_best_lag=int(best.lag), pw_best_r=round(float(best.r), 3), pw_best_q=round(float(best.q), 4),
                   pw_best_r_ex_windows=round(float(best.r_ex_windows), 3) if pd.notna(best.r_ex_windows) else None,
                   pw_sig_lags=[int(x) for x in sig_pos.lag], pw_sig_r=[round(float(x), 2) for x in sig_pos.r],
                   pw_sig_neg_lags=[int(x) for x in sig_neg.lag],
                   pw_sig_lags_ex_windows=[int(x) for x in b[(b.q_ex < 0.05) & (b.lag >= 0)].lag],
                   n=int(best.n), release_lag_d=d['lag_d'])
        row['usable_lead_m'] = round(row['pw_best_lag'] - d['lag_d'] / 30.4, 1)
        if t in RM_TARGETS:
            a = A[(A.driver == k) & (A.target == t)]
            ap = a[a.lag >= 0]
            ba = ap.loc[ap.r.abs().idxmax()]
            bn = a[a.lag < 0].loc[a[a.lag < 0].r.abs().idxmax()]
            row.update(rm_best_lag=int(ba.lag), rm_best_r=round(float(ba.r), 3), rm_best_q=round(float(ba.q), 4),
                       rm_best_neg_lag=int(bn.lag), rm_best_neg_r=round(float(bn.r), 3),
                       rm_flatness=round(float(ap.r.abs().max() - ap.r.abs().min()), 3))
        summ.append(row)
S = pd.DataFrame(summ)
S.to_csv(OUT + 'tests_summary.csv', index=False)
R['tests'] = dict(summary=S.to_dict('records'), n_prewhitened=int(ok.sum()), n_report_method=int(okA.sum()),
                  chance_sig_rate=0.05, filters=filters)
# ---- quarterly prewhitened test: less month-to-month shipment noise, coarser timing (lags -4..8 quarters)
QL = list(range(-4, 9))


def q_change(s, how):
    s = s.asfreq('MS')
    q = s.resample('QS').sum(min_count=3) if how == 'sum' else s.resample('QS').mean()
    return q


def q_prep(q, kind):
    d = np.log(q.where(q > 0)).diff() if kind == 'log' else q.diff()
    d = d[START:]
    return d - d.groupby(d.index.quarter).transform('mean')


rows_q = []
for k, d in D.items():
    exq_raw = q_prep(q_change(d['s'], 'mean'), d['kind'])
    p, phi = ar_filter(exq_raw, maxp=4)
    exq = apply_filter(exq_raw, phi)
    for t in targets_tested:
        eyq = apply_filter(q_prep(q_change(T[t], 'sum'), 'log'), phi)
        for lag in QL:
            z = pd.concat([eyq, exq.shift(lag)], axis=1).dropna()
            n = len(z)
            r = float(np.corrcoef(z.iloc[:, 0], z.iloc[:, 1])[0, 1]) if n >= 20 else np.nan
            pv = float(2 * (1 - stats.norm.cdf(abs(r) * np.sqrt(n)))) if n >= 20 else np.nan
            rows_q.append(dict(driver=k, target=t, lag_q=lag, r=r, p=pv, n=n, ar_p=int(p)))
Q = pd.DataFrame(rows_q)
okq = Q.p.notna()
Q.loc[okq, 'q'] = multipletests(Q.loc[okq, 'p'], method='fdr_bh')[1]
Q.to_csv(OUT + 'tests_prewhitened_quarterly.csv', index=False)
qs = []
for (k, t), g in Q.groupby(['driver', 'target'], sort=False):
    gp = g[g.lag_q >= 0]
    b = gp.loc[gp.r.abs().idxmax()]
    qs.append(dict(driver=k, target=t, best_lag_q=int(b.lag_q), best_r=round(float(b.r), 3), best_q=round(float(b.q), 4),
                   sig_lags_q=[int(x) for x in g[(g.q < 0.05) & (g.lag_q >= 0)].lag_q],
                   sig_neg_lags_q=[int(x) for x in g[(g.q < 0.05) & (g.lag_q < 0)].lag_q], n=int(b.n)))
R['tests']['quarterly'] = qs
R['tests']['n_quarterly'] = int(okq.sum())
R['ccf_q'] = {k: {t: dict(lag=Q[(Q.driver == k) & (Q.target == t)].lag_q.tolist(),
                          r=[round(float(x), 3) for x in Q[(Q.driver == k) & (Q.target == t)].r],
                          q=[round(float(x), 4) for x in Q[(Q.driver == k) & (Q.target == t)].q])
                  for t in RM_TARGETS} for k in D}
# CCF profiles for the chart (main targets)
R['ccf'] = {k: {t: dict(lag=B[(B.driver == k) & (B.target == t)].lag.tolist(),
                        r=[round(float(x), 3) for x in B[(B.driver == k) & (B.target == t)].r],
                        q=[round(float(x), 4) for x in B[(B.driver == k) & (B.target == t)].q],
                        r_rm=[round(float(x), 3) for x in A[(A.driver == k) & (A.target == t)].r])
                for t in RM_TARGETS} for k in D}

# ============================================================================= STAGE CHARTS (12-month change, %)
R['series'] = {}
for t in TARGET_MAIN + [f'{c}: units' for c in OG_CATS] + [f'{c}: real value' for c in OG_CATS]:
    R['series'][t] = ser(yoy3(T[t])['2011-01-01':], 2)
for k, d in D.items():
    R['series'][k] = ser(yoy3(d['s'], d['kind'])['2011-01-01':], 2)
    R['series'][k + '_level'] = ser(d['s']['2008-01-01':], 3)
R['series']['og_units_12m'] = ser(T['O&G valve imports: units'].rolling(12).sum()['2010-12-01':] / 1e6, 3)
R['series']['og_real_12m'] = ser(T['O&G valve imports: real value'].rolling(12).sum()['2010-12-01':] / 1e9, 3)
mix = (val[OG_CATS].groupby(val.index.year).sum())
mix = mix[mix.index <= last_trade.year - (0 if last_trade.month == 12 else 1)]
R['mix'] = dict(years=[int(y) for y in mix.index], cats={c: [round(float(v) / 1e9, 3) for v in mix[c]] for c in OG_CATS})
R['og_share_of_all_imports_pct'] = round(100 * float(val[OG_CATS].loc['2025'].sum().sum() / val.loc['2025'].sum().sum()), 1)

# ============================================================================= PROJECT CHAIN: LNG
print('LNG and pipeline project timing ...')
v = prep.load_lng_vintages()
ALIAS = {'Corpus Christi Liquefaction Stage III': 'Corpus Christi Liquefaction Stage 3',
         'Venture Global CP2 Phase 1H': 'Venture Global CP2 Phase 1'}
v['proj'] = v.project.replace(ALIAS)
v['st'] = v.status.str.lower().str.extract(r'^(commercial operation|under construction|commissioning)')[0]
vints = sorted(v.vintage.unique())
first_v = vints[0]
cap = v.groupby(['proj', 'vintage']).bcfd.sum().unstack()          # project capacity listed in each vintage
# new FID capacity = increase in a project's listed capacity vs the previous published vintage (>0.05 Bcf/d);
# projects already listed in the first vintage (2018Q4) are left-censored, but later additions to them count (Sabine Pass T6).
adds = []
for p, row in cap.iterrows():
    prev = 0.0
    for q in vints:
        x = row.get(q)
        if pd.isna(x):
            continue
        if q != first_v and x - prev > 0.05:
            i = vints.index(q)
            adds.append(dict(project=p, vintage=str(q), added_bcfd=round(float(x - prev), 3),
                             window_q=int((q - vints[i - 1]).n), new_project=bool(prev == 0)))
        prev = max(prev, x)
adds = pd.DataFrame(adds)
adds.to_csv(OUT + 'lng_fid_additions.csv', index=False)
# per new project: FID vintage -> first vintage with any train commissioning/commercial (first LNG) and stated-date slip
proj = []
for p, g in v.groupby('proj'):
    fv = g.vintage.min()
    if fv == first_v:
        continue
    prod = g[g.st.isin(['commissioning', 'commercial operation'])].vintage.min()
    comm = g[g.st == 'commercial operation'].vintage.min()
    s0 = g[g.vintage == fv].in_service.min(); s1 = g[g.vintage == g.vintage.max()].in_service.min()
    proj.append(dict(project=p, fid_vintage=str(fv), bcfd=round(float(cap.loc[p].max()), 2),
                     first_lng_vintage=str(prod) if pd.notna(prod) else None,
                     fid_to_first_lng_q=int((prod - fv).n) if pd.notna(prod) else None,
                     first_commercial_vintage=str(comm) if pd.notna(comm) else None,
                     stated_first_train_at_fid=s0.strftime('%Y-%m') if pd.notna(s0) else None,
                     stated_first_train_latest=s1.strftime('%Y-%m') if pd.notna(s1) else None,
                     slip_m=int(round((s1 - s0).days / 30.4)) if pd.notna(s0) and pd.notna(s1) else None))
LP = pd.DataFrame(proj).sort_values('fid_vintage')
LP.to_csv(OUT + 'lng_projects_timeline.csv', index=False)
fidq = adds.groupby('vintage').added_bcfd.sum()
fidy = adds.assign(y=adds.vintage.str[:4].astype(int)).groupby('y').added_bcfd.sum()
done_l = LP.fid_to_first_lng_q.dropna()
uc = prep.lng_under_construction(v)
R['lng'] = dict(
    n_projects_new=int(len(LP)), new_fid_bcfd=round(float(adds.added_bcfd.sum()), 2),
    fid_quarters=dict(x=list(fidq.index), y=[round(float(x), 3) for x in fidq.values]),
    fid_years=dict(x=[int(x) for x in fidy.index], y=[round(float(x), 2) for x in fidy.values]),
    projects=LP.to_dict('records'),
    fid_to_first_lng_q=[int(x) for x in done_l], fid_to_first_lng_median_q=float(done_l.median()) if len(done_l) else None,
    slip_median_m=float(LP.slip_m.dropna().median()), slip_max_m=float(LP.slip_m.dropna().max()),
    slip_n_positive=int((LP.slip_m > 0).sum()), slip_n=int(LP.slip_m.notna().sum()),
    vintages=[str(x) for x in vints], max_gap_q=int(max((b_ - a_).n for a_, b_ in zip(vints[:-1], vints[1:]))),
    under_construction=ser(uc.set_axis(uc.index.to_timestamp()), 3),
)

# ============================================================================= PROJECT CHAIN: gas pipelines (docket year -> completion)
f = prep.P + 'www.eia.gov_naturalgas_pipelines_EIA-NaturalGasPipelineProjects.xlsx'
pp = []
for sh, dk in (('Historical Projects (1996-2024)', 'Docket Number'), ('Natural Gas Pipeline Projects', 'Docket/Permit  Number')):
    t = pd.read_excel(f, sh, header=1)
    t = t.rename(columns={dk: 'docket', 'Completed Date': 'completed', 'Miles': 'miles', 'Cost (millions)': 'cost',
                          'Additional Capacity (MMcf/d)': 'cap', 'Year In Service Date': 'yr_in_service'})
    t['sheet'] = sh
    pp.append(t[['Project Name', 'Status', 'docket', 'completed', 'yr_in_service', 'miles', 'cap', 'Project Type', 'sheet']])
pp = pd.concat(pp, ignore_index=True)
yy = pp.docket.astype(str).str.extract(r'\b(?:CP|PF)(\d{2})-', flags=re.I)[0]
pp['app_year'] = pd.to_numeric(yy, errors='coerce').map(lambda y: np.nan if pd.isna(y) else (2000 + y if y < 90 else 1900 + y))
pp['docket_type'] = pp.docket.astype(str).str.extract(r'\b(CP|PF)\d{2}-', flags=re.I)[0].str.upper()
pp['Status'] = pp.Status.astype(str).str.strip()
pp['completed'] = pd.to_datetime(pp.completed, errors='coerce')
pp['miles'] = pd.to_numeric(pp.miles, errors='coerce')
pp['cap'] = pd.to_numeric(pp.cap, errors='coerce')
pp['comp_year'] = pp.completed.dt.year
done = pp[pp.Status.astype(str).str.startswith('Completed') & pp.completed.notna() & pp.app_year.notna() & (pp.docket_type == 'CP')].copy()
done['lag_y'] = done.comp_year - done.app_year
done = done[(done.lag_y >= 0) & (done.lag_y <= 12)]
pp.to_csv(OUT + 'pipeline_projects_with_docket_year.csv', index=False)
by_app = pp[pp.docket_type == 'CP'].groupby('app_year').agg(n=('Project Name', 'size'), miles=('miles', 'sum'), cap=('cap', 'sum'))
by_comp = done.groupby('comp_year').agg(n=('Project Name', 'size'), miles=('miles', 'sum'), cap=('cap', 'sum'))
lagd = done.lag_y.value_counts().sort_index()
big = done[done.miles >= 50]
R['pipelines'] = dict(
    n_with_docket=int(pp.app_year.notna().sum()), n_total=int(len(pp)), n_completed_cp=int(len(done)),
    lag_dist=dict(x=[int(x) for x in lagd.index], y=[int(x) for x in lagd.values]),
    lag_median_y=float(done.lag_y.median()), lag_median_big_y=float(big.lag_y.median()) if len(big) else None, n_big=int(len(big)),
    lag_p75_big_y=float(big.lag_y.quantile(0.75)) if len(big) else None,
    by_app=dict(x=[int(x) for x in by_app.index], miles=[round(float(x), 0) for x in by_app.miles], cap=[round(float(x), 0) for x in by_app.cap]),
    by_comp=dict(x=[int(x) for x in by_comp.index], miles=[round(float(x), 0) for x in by_comp.miles], cap=[round(float(x), 0) for x in by_comp.cap]),
    pending=pp[pp.sheet == 'Natural Gas Pipeline Projects'].groupby('Status').agg(n=('Project Name', 'size'), miles=('miles', 'sum'), cap=('cap', 'sum')).reset_index().to_dict('records'),
)

# ============================================================================= COMPANIES: revenue + implied orders
print('companies ...')
sec = prep.load_sec_quarterly()
rpo_rows = []
for fn in glob.glob(prep.D + 'sec/*_companyfacts.json'):
    tk = os.path.basename(fn).split('_')[0]
    if tk not in ('FLS', 'BKR'):
        continue
    g = json.load(open(fn))['facts']['us-gaap'].get('RevenueRemainingPerformanceObligation', {}).get('units', {}).get('USD', [])
    for u in g:
        if 'start' in u or not str(u.get('form', '')).startswith('10'):
            continue
        rpo_rows.append(dict(ticker=tk, end=pd.Timestamp(u['end']), val=u['val'], filed=pd.Timestamp(u['filed'])))
rpo = pd.DataFrame(rpo_rows).sort_values('filed').groupby(['ticker', 'end']).last().reset_index()
rpo['cq'] = rpo.end.dt.to_period('Q')
co = {}
for tk in ('FLS', 'BKR'):
    rv = sec[sec.ticker == tk].set_index('cq').val.sort_index()
    rp = rpo[rpo.ticker == tk].set_index('cq').val.sort_index()
    rp = rp[~rp.index.duplicated(keep='last')]
    q = pd.concat([rv, rp], axis=1, keys=['rev', 'rpo'])
    full = pd.period_range(q.index.min(), q.index.max(), freq='Q')
    q = q.reindex(full)
    q['orders'] = q.rev + q.rpo.diff()
    q['b2b'] = q.orders / q.rev
    q4 = q.rolling(4, min_periods=4).sum()
    co[tk] = dict(
        rev_yoy=ser((q4.rev / q4.rev.shift(4) - 1).mul(100).set_axis(q.index.to_timestamp()), 2),
        orders_yoy=ser((q4.orders / q4.orders.shift(4) - 1).mul(100).set_axis(q.index.to_timestamp()), 2),
        b2b_4q=ser((q4.orders / q4.rev).set_axis(q.index.to_timestamp()), 3),
        rpo=ser((q.rpo / 1e9).set_axis(q.index.to_timestamp()), 3),
        last=str(q.rev.dropna().index.max()), rpo_first=str(rp.index.min()),
    )
    q.to_csv(OUT + f'company_{tk}_implied_orders.csv')
# quarterly O&G volume for comparison
uq = T['O&G valve imports: units'].resample('QS').sum(min_count=3)
uq4 = uq.rolling(4, min_periods=4).sum()
co['og_units_yoy_q'] = ser((uq4 / uq4.shift(4) - 1).mul(100), 2)
rq = T['O&G valve imports: real value'].resample('QS').sum(min_count=3)
rq4 = rq.rolling(4, min_periods=4).sum()
co['og_real_yoy_q'] = ser((rq4 / rq4.shift(4) - 1).mul(100), 2)
R['companies'] = co

# ============================================================================= headline numbers for the narrative
def last_yoy(s, kind='log'):
    y = yoy3(s, kind).dropna()
    return dict(month=y.index[-1].strftime('%Y-%m'), value=round(float(y.iloc[-1]), 1))


R['now'] = {k: last_yoy(d['s'], d['kind']) for k, d in D.items()}
R['now'].update({t: last_yoy(T[t]) for t in TARGET_MAIN + [f'{c}: units' for c in OG_CATS] + [f'{c}: real value' for c in OG_CATS]})
R['alignment'] = AL

json.dump(R, open(OUT + 'og_data.json', 'w'), default=lambda o: None if (isinstance(o, float) and np.isnan(o)) else str(o))
print('done ->', OUT + 'og_data.json')
```

## orders_text.py

```python
"""Quarterly orders / backlog from 10-Q and 10-K text tables, back to 2008 (XBRL RPO only starts 2018).

Rule per filing: the first table row whose label matches the firm's pattern; its first number is the current period.
10-Q -> that quarter (three-month figures come first in the MD&A tables). 10-K -> fiscal year; flows (orders) give
Q4 = year - (Q1+Q2+Q3); stocks (backlog) are the year-end level.
Runs with system python3 (bs4 + lxml):  python3 valve_eda/orders_text.py   Output: out/orders/<ticker>_<measure>.csv
"""
import csv
import glob
import os
import re
import sys
import warnings

from bs4 import BeautifulSoup, XMLParsedAsHTMLWarning

warnings.filterwarnings('ignore', category=XMLParsedAsHTMLWarning)
H = os.path.dirname(os.path.abspath(__file__))
SRC = os.path.join(H, '..', 'data', 'public_data', 'sec_text')
OUT = os.path.join(H, 'out', 'orders')
os.makedirs(OUT, exist_ok=True)

# ticker -> list of (measure, row-label regex, kind 'flow'|'stock', fiscal-year-end month)
SPEC = {
    'FLS': [('bookings', r'^Bookings$', 'flow', 12)],
    # Curtiss-Wright: consolidated 'New orders' row, 2011-2025 (first row = total; segment rows follow and sum to it)
    'CW': [('orders', r'^New orders$', 'flow', 12)],
    # Fluor: consolidated 'New awards' row (EPC awards; energy & chemicals is the largest segment)
    'FLR': [('new_awards', r'^New awards$', 'flow', 12)],
}
# Text-sentence series: regex with named groups 'val' (USD millions) and 'end' (period-end date, 'Month D, YYYY').
# 'q' = three-month sentence (10-Q); 'y' = full-year sentence (10-K), used for Q4 = year - (Q1+Q2+Q3).
TEXT = {
    'GTLS': ('orders', r'orders of \$ ?(?P<val>[\d,.]+) million for the three months ended (?P<end>[A-Z][a-z]+ \d{1,2}, \d{4})',
             r'orders (?:for the year ended [A-Z][a-z]+ \d{1,2}, \d{4} were|of) \$ ?(?P<val>[\d,.]+) million(?: for the year ended)?'),
    'BKR': ('orders', r'three months ended (?P<end>[A-Z][a-z]+ \d{1,2}, \d{4}) ?,? we recognized orders of \$ ?(?P<val>[\d,.]+) (?P<unit>million|billion)',
            r'[Ii]n (?:\d{4}), we recognized orders of \$ ?(?P<val>[\d,.]+) million'),
    'XYL': ('orders', r'(?:Orders|orders) (?:of|were) \$ ?(?P<val>[\d,.]+) million(?:,| in the)? (?:up|down|an increase|a decrease|for the three months)', None),
}


def num(s):
    s = s.replace('\xa0', '').replace('$', '').replace(',', '').replace('(', '-').strip()
    try:
        return float(s)
    except ValueError:
        return None


def rows_of(f):
    soup = BeautifulSoup(open(f, 'rb').read(), 'lxml')
    for tb in soup.find_all('table'):
        for tr in tb.find_all('tr'):
            c = [x.get_text(' ', strip=True).replace('ï»¿', '') for x in tr.find_all(['td', 'th'])]
            c = [x for x in c if x and x not in ('$', ')', '%')]
            if c:
                yield c


def first_value(f, pat):
    rx = re.compile(pat, re.I)
    for r in rows_of(f):
        if rx.match(r[0]):
            v = [num(x) for x in r[1:]]
            v = [x for x in v if x is not None]
            if v:
                return v[0]
    return None


def period(date, form, fye):
    """Filing date -> fiscal quarter label (calendar quarter of the period end), assuming filing 25-75 days after period end."""
    y, m = int(date[:4]), int(date[5:7])
    # period end = the most recent quarter end at least ~25 days before filing
    import datetime as _d
    fd = _d.date(y, m, int(date[8:10])) - _d.timedelta(days=25)
    qm = ((fd.month - 1) // 3) * 3 + 3 if fd.month % 3 == 0 and fd.day >= 28 else ((fd.month - 1) // 3) * 3
    if qm == 0:
        return f'{fd.year - 1}Q4'
    return f'{fd.year}Q{qm // 3}'


def plain(f):
    return re.sub(r'\s+', ' ', BeautifulSoup(open(f, 'rb').read(), 'lxml').get_text(' '))


def end_quarter(s):
    import datetime as _d
    d = _d.datetime.strptime(s, '%B %d, %Y')
    return f'{d.year}Q{(d.month - 1) // 3 + 1}'


def write(tk, measure, out):
    path = os.path.join(OUT, f'{tk}_{measure}.csv')
    with open(path, 'w', newline='') as fh:
        w = csv.writer(fh)
        w.writerow(['quarter', measure])
        for k in sorted(out):
            w.writerow([k, out[k]])
    print(tk, measure, len(out), 'quarters', min(out) if out else '-', '-', max(out) if out else '-')
    print('  ', ' '.join(f'{k}:{out[k]:.0f}' for k in sorted(out)))


for tk, (measure, qre, yre) in TEXT.items():
    if len(sys.argv) > 1 and tk not in sys.argv[1:]:
        continue
    q, annual = {}, {}
    for f in sorted(glob.glob(os.path.join(SRC, tk, '*.htm'))):
        b = os.path.basename(f)
        date, form = b[:10], b[11:].replace('.htm', '')
        t = plain(f)
        if form == '10-Q':
            m = re.search(qre, t)
            if m:
                p = end_quarter(m.group('end')) if 'end' in m.groupdict() and m.group('end') else period(date, form, 12)
                q[p] = float(m.group('val').replace(',', '')) * (1000 if m.groupdict().get('unit') == 'billion' else 1)
        elif yre:
            m = re.search(yre, t)
            if m:
                annual[str(int(date[:4]) - 1)] = float(m.group('val').replace(',', ''))
    out = dict(q)
    for y, v in annual.items():
        parts = [q.get(f'{y}Q{i}') for i in (1, 2, 3)]
        if all(x is not None for x in parts) and v > sum(parts):
            out[f'{y}Q4'] = round(v - sum(parts), 3)
    write(tk, measure, out)

for tk, specs in SPEC.items():
    if len(sys.argv) > 1 and tk not in sys.argv[1:]:
        continue
    files = sorted(glob.glob(os.path.join(SRC, tk, '*.htm')))
    for measure, pat, kind, fye in specs:
        q, annual = {}, {}
        for f in files:
            b = os.path.basename(f)
            date, form = b[:10], b[11:].replace('.htm', '')
            v = first_value(f, pat)
            if v is None:
                continue
            p = period(date, form, fye)
            if form == '10-K':
                annual[p[:4]] = v
            else:
                q[p] = v
        out = dict(q)
        for y, v in annual.items():
            if kind == 'stock':
                out[f'{y}Q4'] = v
            else:
                parts = [q.get(f'{y}Q{i}') for i in (1, 2, 3)]
                if all(x is not None for x in parts):
                    out[f'{y}Q4'] = round(v - sum(parts), 3)
        path = os.path.join(OUT, f'{tk}_{measure}.csv')
        with open(path, 'w', newline='') as fh:
            w = csv.writer(fh)
            w.writerow(['quarter', measure])
            for k in sorted(out):
                w.writerow([k, out[k]])
        print(tk, measure, len(out), 'quarters', min(out), '-', max(out))
        print('  ', ' '.join(f'{k}:{out[k]:.0f}' for k in sorted(out)))
```

## pg_build_html.py

```python
"""Render the power generation & data centers chapter (draft) from out/pg/pg_data.json -> pg_chapter.html (light theme)."""
import json
import os
import sys

HERE = os.path.dirname(os.path.abspath(__file__))
sys.path.insert(0, HERE)
from chapter_lib import badge, esc, page, pct, table  # noqa: E402

R = json.load(open(os.path.join(HERE, 'out', 'pg', 'pg_data.json')))
S = {(r['driver'], r['target']): r for r in R['tests']['summary']}
NOW, AL, Q, CAP, CO = R['now'], R['alignment'], R['queue_meta'], R['capex'], R['companies']
MAIN, EACT, PACT, BFLY, SR = ('Butterfly + control & regulating (basket)', 'Electrically actuated valves', 'Pneumatic/hydraulic actuated valves',
                              'Butterfly (hand-operated)', 'Safety & relief')
LAB, STG, FRQ = R['labels'], R['stages'], R['freqs']
FR = {r['key']: r for r in AL['freshness']}
QL = {r['tech']: r for r in R['queue_lags']}
WD = AL['workday']
M8 = R['m860_summary']
GEV = R['gev_gw']
gev_last = GEV[-1]
DRIVERS = ['sales_com', 'sales_all', 'price_com', 'capex', 'q_req_all', 'q_req_gas', 'q_ia_all', 'dc', 'ppow', 'elec_c', 'pubpow', 'gas_add', 'gen_gas']
ga = R['gen_additions']
gas_by_year = dict(zip(ga['years'], ga['tech']['Gas']))
n_m_pairs = sum(1 for r in R['tests']['summary'] if r['freq'] == 'M')
sig_m = [r for r in R['tests']['summary'] if r.get('pw_sig_lags')]
sig_q = [r for r in R['tests']['summary'] if r.get('q_sig_lags')]
sig_m_ex = [r for r in R['tests']['summary'] if r.get('pw_sig_lags_ex')]
n_q_pairs = sum(1 for r in R['tests']['summary'] if r.get('q_best_lag') is not None)
gev_years = gev_last['total'] / (5 * 4)
sec = []


def fmt_list(rows, key, unit):
    return '; '.join(f"{esc(LAB[r['driver']])} â†’ {esc(r['target'])} at {r[key]} {unit}" for r in rows) or 'none'


# ----------------------------------------------------------------------------- findings
sec.append(('findings', 'What this chapter finds', f'''
<ol class="kf">
<li><b>Two demand engines feed the same valve lines.</b> Data centers: construction reached <b>${NOW['dc_level_bn']:.1f} bn</b> a year (seasonally
adjusted annual rate, {NOW['dc_level_month']}), {pct(NOW['dc']['value'])} on a year earlier. Hyperscaler capital spending (Microsoft, Alphabet, Amazon, Meta)
was <b>${CAP['last_4q_bn']:.0f} bn</b> over the last four quarters, {pct(CAP['last_yoy'])}, against ${CAP['y2019_bn']:.0f} bn in 2019. Gas power:
interconnection requests for gas plants were <b>{Q['req_gas_2025_gw']:.0f} GW in 2025</b> against {Q['req_gas_2020_gw']:.0f} GW in 2020. Planned gas capacity in
EIA's monthly survey rose from {M8['total_first_gw']:.0f} to {M8['total_last_gw']:.0f} GW between {M8['first']} and {M8['last']}. GE Vernova has
<b>{gev_last['total']} GW</b> of gas turbines under contract.</li>
<li><b>Unlike oil and gas, the valve data agrees with the drivers.</b> Real imports of the power and data-center basket (butterfly plus control &amp;
regulating valves) are {pct(NOW[MAIN]['value'])} on a year earlier. Hand-operated butterfly valves are {pct(NOW[BFLY]['value'])}, pneumatic and hydraulic
actuated valves {pct(NOW[PACT]['value'])}, and electrically actuated valves {pct(NOW[EACT]['value'])}.</li>
<li><b>Still no measurable lead in public monthly or quarterly data.</b> Prewhitened tests find no significant lead from data-center construction,
power construction, hyperscaler capex, interconnection requests or agreements. The only link that survives, commercial electricity sales, is
same-month, and mostly a calendar effect plus COVID. After controlling for the number of weekdays and dropping the shock months, its monthly correlation is
r = {WD['M']['partial_ex']:.2f}.</li>
<li><b>The leads are in project timelines.</b> For gas plants, a median of {QL['Gas']['req_to_ia_med_y']} years from interconnection request to signed
agreement and {QL['Gas']['ia_to_cod_med_y']} years from agreement to operation. Only {QL['Gas']['completion_rate_2000_2019_pct']:.0f}% of gas requests filed in
2000â€“2019 reached operation. GE Vernova shipped 5 GW in Q3 2026, so its {gev_last['total']} GW is about {gev_years:.0f} years of output, and turbines
contracted now arrive around the end of the decade.</li>
<li><b>Several series need re-scoping before use.</b> Census counts data centers inside "office" (now {AL['dc_in_office']['dc_share_of_office_latest_pct']:.0f}% of it).
"Electric power" construction mixes plants with transmission lines. Motorised butterfly valves are classified as actuated valves, not butterfly valves.
Hyperscaler capex includes servers and foreign sites.</li>
</ol>'''))

# ----------------------------------------------------------------------------- 1. inventory
inv = [
    ['L0 Demand', 'Electricity retail sales (commercial, all) and price', 'Monthly', '2001', '~55 d', 'EIA Electric Power Monthly'],
    ['L1 Intent', 'Hyperscaler capex (4 companies)', 'Quarterly', '2013', '~35 d', 'SEC XBRL (10-Q cash flow, year-to-date converted to quarters)'],
    ['L1 Intent', 'Interconnection requests by request date, by type', 'Project dates â†’ quarterly', '2000', 'Annual file (data to 2025)', 'LBNL "Queued Up" project file'],
    ['L2 Commitment', 'Interconnection agreements signed (IA date)', 'Project dates â†’ quarterly', '2000', 'Annual file', 'LBNL'],
    ['L2 Commitment', 'Planned gas generators by stage (P, L, T, U, V, TS)', '9 monthly versions', '2026-01', '~50 d', 'EIA-860M'],
    ['L2 Commitment', 'GE Vernova gas turbines under contract (GW)', 'Quarterly, 7 points', '2025Q1', '~28 d', 'Company releases (web-checked)'],
    ['L3 Construction', 'Data centers; private power; electric power; public power', 'Monthly', '2014 (data centers), 1993', '~31 d', 'Census C30'],
    ['L4 In service', 'Generators by month entering operation, by technology', 'Monthly (annual file)', '2001', '~6 months', 'EIA-860 2025 (operable + retired)'],
    ['L5 Valve volume', 'Butterfly, actuated and regulating valve imports (10 HS lines)', 'Monthly', '2010', '~36 d', 'Census trade'],
    ['L6 Companies', 'GE Vernova, Curtiss-Wright (revenue + backlog); Watts, Vertiv (revenue)', 'Quarterly', '2016â€“2024', '40â€“60 d', 'SEC XBRL'],
    ['L7 Operations', 'Gas-fired generation', 'Monthly', '2001', '~55 d', 'EIA'],
]
sec.append(('why', '1. What the data covers', '''
<p>Power and data centers come second in data coverage after oil and gas. The early stages (intent, commitment) are richer here because of the interconnection
queue and EIA's planned-generator survey. The equipment-order stage is thinner: there is no Census order series for power equipment, so company backlogs fill that gap.</p>''' +
            table(['Stage', 'Series', 'Frequency', 'From', 'Published', 'Source'], inv)))

# ----------------------------------------------------------------------------- 2. chain
chain = [
    ('L0', 'Demand', 'Electricity sales, price', 'Monthly', '~55 days', 'Load growth from data centers, industry, electrification'),
    ('L1', 'Intent', 'Hyperscaler capex; interconnection requests', 'Quarterly; project', '35 days; annual file', 'Budgets set, sites requested'),
    ('L2', 'Commitment', 'Interconnection agreements; EIA-860M approvals; turbine contracts', 'Project; monthly', 'Annual; ~50 days', 'Grid connection signed, permits granted, turbines reserved'),
    ('L3', 'Construction', 'Census: data centers, power plants', 'Monthly', '~31 days', 'Work put in place on site'),
    ('L4', 'In service', 'Generators entering operation', 'Monthly (annual file)', '~6 months', 'Plant or building starts operating'),
    ('L5', 'Valve volume', 'Butterfly and actuated valve imports', 'Monthly', '~36 days', 'Valves clear customs'),
    ('L6', 'Companies', 'GE Vernova, Curtiss-Wright, Watts, Vertiv', 'Quarterly', '40â€“60 days', 'Orders booked, revenue recognised'),
    ('L7', 'Operations', 'Gas-fired generation', 'Monthly', '~55 days', 'Running hours drive replacement demand'),
]
cards = ''.join(f'<div class="card"><div class="lv">{a}</div><div class="st">{b}</div><div class="sr">{c}</div>'
                f'<div class="mt"><span>{d}</span><span>{f}</span></div><div class="ev">{g}</div></div>' for a, b, c, d, f, g in chain)
sec.append(('chain', '2. The chain, in event order', f'''
<p>Each stage dates a different event, and each is published after a different delay. Valves sit between commitment (L2) and in-service (L4):
they are ordered once a project is financed and installed during construction. So the valve data should <i>trail</i> commitment and <i>lead</i> in-service.</p>
<div class="chain">{cards}</div>
<h3>When a period's data becomes public</h3>
<div class="fig" id="f_arrival"></div>
<p class="note">The interconnection queue file is an annual snapshot (this one holds data to the end of 2025), and EIA-860 annual data comes out
roughly six months after the year ends. Both show history well but are not real-time.</p>'''))

# ----------------------------------------------------------------------------- 3. target
vm_rows = [[esc(r['series']), f"{r['corr']:.2f}", f"${r['vpu_2015']:.1f}", f"${r['vpu_latest']:.1f}", pct(r['units_chg']), pct(r['real_chg'])]
           for r in AL['volume_metric']]
grp_rows = [[esc(g), ', '.join(f'<code>{c}</code>' for c in codes)] for g, codes in R['groups'].items()]
sec.append(('target', '3. Which valves count', f'''
<p>Power plants and data centers buy many valve types, but three groups of HS 8481 lines are most tied to them:</p>
<ul>
<li><b>Butterfly valves</b> for cooling-water loops, HVAC and condenser water. The "butterfly" HS lines cover only <i>hand-operated</i> valves.</li>
<li><b>Actuated valves.</b> Motorised butterfly and ball valves land in the "control &amp; regulating" lines, split by actuator type.
<i>Electrically actuated</i> lines lean toward building systems and data-center cooling. <i>Pneumatic and hydraulic actuated</i> lines lean toward
power plants and process plants.</li>
<li><b>Safety &amp; relief valves</b> for boilers and heat-recovery steam generators, shown for reference.</li>
</ul>''' + table(['Group', 'HS10 lines'], grp_rows) + f'''
<p>The full basket (butterfly plus control &amp; regulating) was <b>{R['basket_share_2025_pct']}%</b> of all valve imports in 2025, so it is much bigger than the
oil and gas basket. It also serves water, process plants and buildings, so read it as power and data-center <i>weighted</i>.
All {AL['n_codes_basket']} lines cover every month from 2010 to {R['meta']['last_trade']}.</p>
<div class="fig" id="f_mix"></div>
<h3>Units or real dollars?</h3>
<p>Every line reports a unit count, and again units mislead: the mix shifts toward cheaper or dearer valves over time.</p>''' +
            table(['Series', 'Corr. of 12-mo changes, units vs real $', 'Real $ per unit 2015', 'Real $ per unit latest', 'Units 2015â†’latest', 'Real $ 2015â†’latest'], vm_rows) + '''
<p><b>Decision:</b> real value (deflated by the BLS import price index for metal valves) is the measure. The chart below indexes each group's 12-month real
total to 2015 = 100.</p>
<div class="fig" id="f_level"></div>'''))

# ----------------------------------------------------------------------------- 4. engines
gev_rows = [[g['q'], g['backlog'] if g['backlog'] is not None else 'â€”', g['slots'] if g['slots'] is not None else 'â€”', g['total'], esc(g['src'])] for g in GEV]
sec.append(('engines', '4. The two demand engines', f'''
<h3>Data centers</h3>
<p>Census data-center construction (private, from 2014) and the cash capex of the four largest cloud operators. Capex includes servers, chips and
foreign sites, so it overstates U.S. building work. Construction excludes servers and racks by definition (Census). The two measure different things that move together.</p>
<div class="fig" id="f_dc"></div>
<div class="fig" id="f_capex"></div>
<h3>Gas power</h3>
<p>Three views of the same pipeline, earliest first: requests to connect to the grid, planned plants in EIA's monthly survey, and turbine orders at the largest
supplier. Then what actually came online.</p>
<div class="fig" id="f_qreq"></div>
<div class="fig" id="f_860m"></div>
<p class="note">EIA-860M stages: P = planned, no approvals; L = regulatory approvals pending; T = approved, not started; U = under construction, less than 50%; V = more
than 50%; TS = construction complete, testing. Under construction (U + V + TS) went from {M8['uc_first_gw']} to {M8['uc_last_gw']} GW over the nine months.</p>
<div class="fig" id="f_gev"></div>''' +
            table(['Quarter end', 'Firm backlog GW', 'Slot reservations GW', 'Total GW', 'Source'], gev_rows) + f'''
<p class="note">Slot reservations are paid places in the production queue, not firm orders. Two quarters come from trade press and have not been checked against
the filing.</p>
<div class="fig" id="f_add"></div>
<p>Gas capacity entering service was {gas_by_year.get(2024, 0):.1f} GW in 2024 and {gas_by_year.get(2025, 0):.1f} GW in 2025, far below the {Q['req_gas_2025_gw']:.0f} GW
requested in 2025. The valve demand from the current gas wave mostly lies ahead.</p>'''))

# ----------------------------------------------------------------------------- 5. explorer
opts = ''.join(f'<option value="{k}">{esc(STG[k].split(" ")[0])} Â· {esc(LAB[k])}{" (quarterly)" if FRQ[k] == "Q" else ""}</option>' for k in DRIVERS)
sec.append(('explore', '5. Stage by stage: does the signal move first?', f'''
<p>Pick a driver and a valve series. The top chart standardises both 12-month changes onto one scale; hover for actual values. The bottom chart is the
lead test: bars are prewhitened correlations by lag (orange = significant after multiple-testing control), and the line is the main report's smoothed method
(monthly drivers only). Positive lag = driver first. For in-service drivers the expected sign is a <i>negative</i> lag (valves first).</p>
<div class="ctl"><label>Driver <select id="drv">{opts}</select></label>
<label>Valves <select id="tgt"><option value="{MAIN}">Basket: butterfly + control &amp; regulating</option><option value="{EACT}">Electrically actuated valves</option></select></label></div>
<div class="fig" id="f_co"></div>
<div class="fig" id="f_ccf"></div>
<p class="note" id="ccf_note"></p>'''))

# ----------------------------------------------------------------------------- 6. tests
lt = []
for k in DRIVERS:
    a = S[(k, MAIN)]
    e_ = S[(k, EACT)]
    rm = f"{a['rm_best_lag']:.0f} m, r {a['rm_best_r']:.2f} (lag 0: {a['rm_r0']:.2f})" if a.get('rm_best_lag') is not None else 'â€”'
    mir = f"{a['rm_best_neg_lag']:.0f} m, r {a['rm_best_neg_r']:.2f}" if a.get('rm_best_neg_lag') is not None else 'â€”'
    pw = ', '.join(str(x) for x in a['pw_sig_lags']) if a.get('pw_sig_lags') else ('â€”' if FRQ[k] == 'M' else 'n/a')
    qq = ', '.join(str(x) for x in a['q_sig_lags']) or 'â€”'
    qe = ', '.join(str(x) for x in e_['q_sig_lags']) or 'â€”'
    if k in ('sales_com', 'sales_all'):
        rd = badge('warn', 'calendar + COVID')
    elif a.get('pw_sig_lags') or a['q_sig_lags'] or e_['q_sig_lags']:
        rd = badge('ok', 'coincident')
    elif a.get('rm_best_q') is not None and a['rm_best_q'] < 0.05:
        rd = badge('warn', 'smoothed only')
    else:
        rd = badge('none', 'no link')
    lt.append([esc(STG[k]), esc(LAB[k]), rm, mir, pw, qq, qe, f"{FR[k]['lag_d']} d", rd])
sec.append(('tests', '6. Lead tests', f'''
<p>Same two tests as the oil and gas chapter, on {R['meta']['start'][:7]} to {R['meta']['last_trade']}. Monthly prewhitened tests use lags âˆ’24 to +24
({R['tests']['n_B']:,} tests); quarterly tests use âˆ’6 to +8 quarters ({R['tests']['n_Q']:,} tests) and include the quarterly-only series
(capex, the queue, plants entering service). Benjaminiâ€“Hochberg control within each family.</p>''' +
            table(['Stage', 'Driver', 'Smoothed: best lead (basket)', 'Smoothed: best mirror lag', 'Prewhitened monthly: significant leads (basket)',
                   'Prewhitened quarterly: significant leads (basket)', 'Quarterly: electrically actuated', 'Release lag', 'Reading'], lt) + f'''
<p><b>Result.</b> {len(sig_m)} of {n_m_pairs} monthly pairs and {len(sig_q)} of {n_q_pairs} quarterly pairs have a significant link, all at lag 0:
{fmt_list(sig_m, 'pw_sig_lags', 'm')}; {fmt_list(sig_q, 'q_sig_lags', 'q')}. Without the COVID and tariff months, {len(sig_m_ex)} monthly pairs remain.
Data-center construction has only 12 years of history and has grown in one direction for most of it, which leaves little variation to test. Hyperscaler capex
has about 40 usable quarters.</p>
<h3>Checking the one surviving link: commercial electricity sales</h3>
<p>A same-month link between electricity use and customs entries is a warning sign: both scale with the number of business days in the month.</p>''' +
            table(['Test', 'n', 'r (sales vs valves)', 'r (valves vs weekdays)', 'r (sales vs weekdays)', 'r after weekday control', 'r without shock windows', 'Weekday control + no shock windows'],
                  [[lab, WD[p]['n']] + [f"{WD[p][c]:.2f}" for c in ('r', 'r_y_wd', 'r_x_wd', 'partial', 'r_ex', 'partial_ex')] for lab, p in (('Monthly', 'M'), ('Quarterly', 'Q'))]) + f'''
<p>Monthly, the weekday count explains most of the link, and with the shock months removed nothing is left (r = {WD['M']['partial_ex']:.2f}). Quarterly, the
weekday effect washes out but COVID carries the result: imports fell about a third in 2020Q2 alongside electricity use. Without the shock windows a modest
same-quarter link remains (r = {WD['Q']['partial_ex']:.2f}, n = {WD['Q']['n_ex']}). <b>Weekday count should be a standard control in every monthly test in the
main report.</b></p>'''))

# ----------------------------------------------------------------------------- 7. project timing
ql_rows = [[esc(r['tech']), f"{r['n']:,}", f"{r['active_gw']:,.0f}", r['req_to_ia_med_y'], r['ia_to_cod_med_y'], r['req_to_cod_med_y'],
            f"{r['completion_rate_2000_2019_pct']:.0f}%" if r['completion_rate_2000_2019_pct'] is not None else 'â€”', f"{r['n_cod']:,}"] for r in R['queue_lags']]
sec.append(('timing', '7. Project timing: where the long leads are', f'''
<h3>Interconnection queue: request â†’ agreement â†’ operation</h3>
<p>{Q['n']:,} requests in LBNL's file, with signed-agreement dates for {Q['n_ia']:,} and operation dates for {Q['n_on']:,}. Medians in years:</p>''' +
            table(['Technology', 'Requests', 'Active GW (end 2025)', 'Request â†’ agreement', 'Agreement â†’ operation', 'Request â†’ operation',
                   'Reached operation (2000â€“19 requests)', 'Projects with both dates'], ql_rows) + f'''
<div class="fig" id="f_iacod"></div>
<p>For gas plants, valve orders fall inside the agreement-to-operation window: after financing, during construction. With a median of
{QL['Gas']['ia_to_cod_med_y']} years from agreement to operation, a signed agreement is a 1â€“2 year lead on installed valves. The request itself is a weaker signal:
only {QL['Gas']['completion_rate_2000_2019_pct']:.0f}% of 2000â€“2019 gas requests were built. The active gas queue is {Q['active_gas_gw']:.0f} GW.</p>
<h3>Planned gas by year and stage (EIA-860M, {R['m860_by_year']['vintage']})</h3>
<div class="fig" id="f_860y"></div>
<h3>Turbines</h3>
<p>GE Vernova shipped 5 GW of gas equipment in Q3 2026 and holds {gev_last['total']} GW under contract ({gev_last['backlog']} GW firm, {gev_last['slots']} GW
reserved). At 20 GW a year that is about {gev_years:.0f} years of output. Plants using those turbines need their valves in the final 1â€“2 years before operation, so the
turbine backlog points to valve demand running into the 2030s <i>[analyst inference from the company's figures]</i>.</p>
<h3>Data centers</h3>
<p>No public source gives project-level dates for data centers. Industry estimates of a hyperscale build range from 18â€“24 to 24â€“36 months from start to
commissioning, with power equipment as the long-lead item <i>[vendor blogs found by web search, 18 Nov 2026; not an official source]</i>. Interconnection
requests for large loads would be the right early signal. LBNL's file covers generators, not loads.</p>'''))

# ----------------------------------------------------------------------------- 8. companies
gl = CO['GEV']
cwl = CO['CW']
sec.append(('companies', '8. Company orders and revenue', f'''
<p>Implied orders = revenue + change in backlog (remaining performance obligations). GE Vernova (gas turbines, grid equipment): book-to-bill
<b>{gl['b2b']['y'][-1]:.2f}</b>, implied orders {pct(gl['orders_yoy']['y'][-1])} over the last four quarters. GE Vernova's backlog is filed only from 2024, so this is
a short series. Curtiss-Wright (nuclear valves and pumps, defence): book-to-bill {cwl['b2b']['y'][-1]:.2f}. Watts (building water and HVAC valves; cites data centers)
revenue {pct(CO['WTS']['rev_yoy']['y'][-1])}. Vertiv (data-center power and cooling; no backlog in XBRL) revenue {pct(CO['VRT']['rev_yoy']['y'][-1])}.</p>
<div class="fig" id="f_coq"></div>
<p class="note">GE Vernova and Vertiv are not valve makers. They are included as the closest public read on orders for the equipment that valves go into.</p>'''))

# ----------------------------------------------------------------------------- 9. alignment
dco = AL['dc_in_office']
glob = [
    ['Scope: data centers inside office', f"Census counts data centers as \"office\" (computer centers). Data centers are now {dco['dc_share_of_office_latest_pct']:.0f}% of office construction ({dco['dc_share_of_office_2019_pct']:.0f}% in 2019)",
     badge('fix', 'changed'), 'Office is not used as a separate driver; it would double-count data centers.'],
    ['Scope: electric power construction', 'Includes transmission lines, substations and transformers as well as plants', badge('warn', 'flag'),
     f"Private power and electric power move almost identically (r = {AL['electric_vs_private_power_corr']:.2f}). Neither isolates generation plants. Use EIA-860 plants for the generation view."],
    ['Scope: butterfly vs actuated', 'Motorised butterfly valves are classified as actuated valves, not butterfly valves', badge('fix', 'changed'), 'Targets built from HS10 lines, split by actuator type (section 3).'],
    ['Scope: hyperscaler capex', 'Includes servers and foreign sites; excludes finance leases; Amazon includes warehouses', badge('warn', 'flag'), 'Used as an intent signal only, not as a measure of U.S. building work.'],
    ['Survivorship: EIA-860', 'The operable sheet drops plants that later retired', badge('fix', 'changed'), f"Retired sheet added back ({AL['retired_gas_units_added_back']} gas units since 2001)."],
    ['Snapshot data: queue', f"Annual file with history to end-2025; IA dates for {Q['n_ia']:,} of {Q['n']:,} requests", badge('warn', 'flag'),
     'Good for event-time lags; not a real-time series. Release lag assumed 150 days. Requests bunch in cluster windows ' + f"(the 12 busiest months hold {Q['top_month_share_pct']:.0f}% of all MW), so only quarterly tests are used."],
    ['Calendar: working days', 'Customs entries and commercial power use both scale with weekdays', badge('fix', 'tested'), 'Explains most of the only monthly link (section 6). Add as a standard control.'],
    ['Real vs nominal', 'Construction and capex are nominal; the valve target is real', badge('warn', 'open'), 'No construction or IT-equipment deflator in the bundle. Treat growth in nominal drivers as overstating real growth since 2021.'],
    ['Volume measure', 'Units mix valve sizes', badge('fix', 'changed'), 'Real value used (section 3).'],
    ['Release lag', 'A period is usable only once published', badge('ok', 'applied'), 'All monthly series current to their expected month (table below).'],
    ['Revisions', 'Latest vintage used, not what was known at the time', badge('warn', 'open'), 'C30 revises two months back each release and 88 months each July. Point-in-time tests need archived vintages.'],
    ['Shock windows', 'COVID and tariff periods', badge('ok', 'tested'), f"{AL['window_share_pct']}% of months; results re-run without them."],
    ['Lag window', 'Projects take years', badge('fix', 'changed'), 'Monthly âˆ’24â€¦+24, quarterly âˆ’6â€¦+8, and project timing in event time (section 7).'],
]
def qlab(d):
    return d[:4] + 'Q' + str((int(d[5:7]) - 1) // 3 + 1)


fr_rows = [[esc(r['series']), esc(r['stage']), r['freq'], (qlab(r['start']) if r['freq'] != 'Monthly' else r['start']), (qlab(r['last']) if r['freq'] != 'Monthly' else r['last']), r['expected'] or 'â€”', f"{r['lag_d']} d",
            (badge('ok', 'current') if r['behind'] is not None and r['behind'] <= 0 else badge('warn', f"{r['behind']:.0f} m behind") if r['behind'] is not None else badge('none', 'periodic'))]
           for r in AL['freshness']]
sec.append(('alignment', '9. Data alignment checklist', table(['Check', 'Risk', 'Status', 'Result / action'], glob) +
            '<h3>Freshness on 18 Nov 2026</h3>' + table(['Series', 'Stage', 'Frequency', 'From', 'Last', 'Expected', 'Release lag', 'Status'], fr_rows)))

# ----------------------------------------------------------------------------- 10. now
now_rows = []
for k in ['sales_com', 'sales_all', 'price_com', 'capex', 'q_req_gas', 'q_ia_all', 'dc', 'ppow', 'pubpow', 'gen_gas']:
    v = NOW[k]
    per = v['month'] if FRQ[k] == 'M' else v['month'][:4] + 'Q' + str((int(v['month'][5:7]) - 1) // 3 + 1)
    basis = '3 months vs a year earlier' if FRQ[k] == 'M' else '4 quarters vs a year earlier'
    now_rows.append([esc(STG[k]), esc(LAB[k]), per, basis, pct(v['value'])])
for t in [MAIN, BFLY, EACT, PACT, SR]:
    now_rows.append(['L5 Valve volume', esc(t), NOW[t]['month'], '3 months vs a year earlier', pct(NOW[t]['value'])])
sec.append(('now', '10. Where the chain stands now', table(['Stage', 'Series', 'Latest period', 'Basis', 'Change'], now_rows) + f'''
<p>Every stage is rising, and so are the valve lines. The queue figures end in 2025 (annual file). Planned gas in EIA-860M and GE Vernova's turbine contracts carry
the commitment stage to {M8['last']} and Q3 2026. Hand-operated butterfly valves, at {pct(NOW[BFLY]['value'])}, are the fastest-growing line in the basket.</p>'''))

# ----------------------------------------------------------------------------- 11. next
sec.append(('next', '11. What this means, and what internal data settles', f'''
<h3>For the forecast</h3>
<ul>
<li>Don't use fixed monthly leads from these drivers. None are measurable.</li>
<li>Model the gas wave as a <b>project schedule</b>: plants with signed agreements or under construction (EIA-860M U/V), each with a valve-order window
before its planned operation date. EIA-860M updates monthly, so the schedule can be refreshed every month.</li>
<li>Use data-center construction and hyperscaler capex as a <b>level</b> indicator of the build rate, not as a timed lead.</li>
</ul>
<h3>What only internal data can answer</h3>
<ul>
<li>Order date vs project milestone: match large orders to EIA-860M plant IDs or data-center sites to measure when valves are ordered relative to agreement and
operation dates.</li>
<li>Share of each HS line that goes to power and data centers (customer industry codes), replacing the "weighted basket" assumption.</li>
<li>Butterfly vs actuated mix in your own sales, which tells you whether the hand-operated butterfly surge is data-center cooling or something else.</li>
</ul>
<h3>Data still to get</h3>
<ul>
<li>Large-load interconnection requests (data centers) from utilities and ISOs. Not in LBNL's generator file.</li>
<li>Earlier EIA-860M monthly files (2015 onward) to turn the planned-plant stages into a long monthly series.</li>
<li>Siemens Energy and Mitsubishi Power turbine orders, to cover the rest of the turbine market.</li>
<li>Vertiv orders and backlog from earnings releases (not in XBRL).</li>
</ul>'''))

sec.append(('sources', 'Sources and method notes', f'''
<h3>Checked on the web (18 Nov 2026)</h3>
<ul>
<li>GE Vernova Q3 2026 results, gas equipment 116 â†’ 122 GW, 5 GW shipped, 64 GW firm / 58 GW slots: press release filed with SEC,
<code>sec.gov/Archives/edgar/data/1996810/000199681026000162/gevpressrelease3q26.htm</code>.</li>
<li>GE Vernova 1Q25 (29 GW backlog + 21 GW slots) and 3Q25 (55 â†’ 62 GW): company press releases on gevernova.com.</li>
<li>2025Q4 (83 GW) and 2026Q1 (100 GW): trade press (manufacturingmag.com, oilprice.com) citing the company. Not checked against the filing.</li>
<li>Census C30 definitions: "office" includes computer centers; construction excludes "racks or servers in data centers"; "electric" includes power plants and
distribution (lines, substations, transformers). <code>census.gov/construction/c30/definitions.html</code>.</li>
<li>Data-center build times 18â€“36 months: industry blogs (opendock.com, irecruit.co, coloprice.com). Not an official source.</li>
</ul>
<h3>Method</h3>
<ul>
<li>Code: <code>pg_chapter.py</code> (analysis, <code>out/pg/</code>), <code>pg_build_html.py</code> (this page), shared helpers in <code>chapter_lib.py</code>.</li>
<li>New SEC downloads (Microsoft, Alphabet, Amazon, Meta, GE Vernova, Vertiv) are in <code>public_data/sec_extra/</code>, kept apart from the main report's
<code>sec/</code> folder so they don't enter its company charts.</li>
<li>Capex: 10-Q cash-flow values are year-to-date; single quarters are derived by subtraction within each fiscal year.</li>
<li>Prewhitening, smoothed method and multiple-testing control as in the oil and gas chapter. Weekday counts are Mondayâ€“Friday days per month (holidays
ignored).</li>
<li>Built {R['meta']['built']}; trade data through {R['meta']['last_trade']}.</li>
</ul>'''))

# ----------------------------------------------------------------------------- charts
MIXG = {'Hand-operated butterfly': ['8481801090', '8481803030', '8481803075'], 'Electrically actuated': ['8481809020', '8481809025'],
        'Pneumatic/hydraulic actuated': ['8481809030', '8481809035', '8481809040'], 'Self-operating regulators': ['8481809015'],
        'Thermostatic': ['8481809045']}
mixg = {g: [round(sum(v[i] for k, v in R['mix']['lines'].items() if k.split(' ')[0] in codes), 3) for i in range(len(R['mix']['years']))] for g, codes in MIXG.items()}
data = {k: R[k] for k in ('series', 'ccf', 'capex', 'queue_series', 'm860', 'm860_by_year', 'gen_additions', 'companies', 'gev_gw', 'queue_gas_ia_to_cod_hist')}
data.update(labels=LAB, stages=STG, freqs=FRQ, freshness=AL['freshness'], mix=dict(years=R['mix']['years'], groups=mixg),
            targets=[MAIN, BFLY, EACT, PACT], drivers=DRIVERS)

JS = r'''
const D = DATA;
const C = ['--s1','--s2','--s3','--s4','--s5','--s6'];
function arrival(){
  const f = D.freshness.filter((r,i,a)=>!r.stage.startsWith('L5') || r.key===D.targets[0]).slice().sort((a,b)=>a.lag_d-b.lag_d);
  draw('f_arrival', [{type:'bar', orientation:'h', y:f.map(r=>r.stage.split(' ')[0]+'  '+(r.stage.startsWith('L5')?'Valve imports (basket)':r.series)), x:f.map(r=>r.lag_d),
    marker:{color:f.map(r=>r.stage.startsWith('L5')?css('--s2'):css('--s1'))}, text:f.map(r=>r.lag_d+' d'), textposition:'outside', cliponaxis:false,
    hovertemplate:'%{y}: %{x} days<extra></extra>'}],
    {title:{text:'Release lag, days after the end of the period'}, hovermode:'closest', margin:{l:430,r:40,t:40,b:64}, height:470, showlegend:false,
     xaxis:{title:'days', range:[0,200]}});
}
function mix(){
  const g = Object.keys(D.mix.groups);
  draw('f_mix', g.map((k,i)=>({type:'bar', name:k, x:D.mix.years, y:D.mix.groups[k], marker:{color:css(C[i]), line:{color:css('--panel'), width:1}},
    hovertemplate:k+': $%{y:.2f} bn<extra></extra>'})), {barmode:'stack', title:{text:'Butterfly and control & regulating valve imports by group, $ billion (nominal, full years)'}, yaxis:{title:'$ bn'}});
}
function level(){
  draw('f_level', D.targets.map((t,i)=>{ const s=D.series[t+'__12m']; const b=s.y[s.x.indexOf('2015-12-01')];
    return {type:'scatter', mode:'lines', name:t, x:s.x, y:s.y.map(v=>v/b*100), line:{color:css(C[i]), width:2}, hovertemplate:t+': %{y:.0f}<extra></extra>'}; }),
    {title:{text:'Real imports, 12-month rolling total, index 2015 = 100'}, yaxis:{title:'index'}});
}
function dc(){
  draw('f_dc', [{type:'scatter', mode:'lines', name:'Data centers', x:D.series.dc_level.x, y:D.series.dc_level.y, line:{color:css('--s1'), width:2}}],
    {title:{text:'Census construction put in place: data centers (private), $ billion, seasonally adjusted annual rate'}, yaxis:{title:'$ bn SAAR'}, showlegend:false});
}
function capex(){
  const ks=['MSFT','GOOGL','AMZN','META'];
  draw('f_capex', ks.map((k,i)=>({type:'bar', name:k, x:D.capex.each[k].x, y:D.capex.each[k].y, marker:{color:css(C[i]), line:{color:css('--panel'), width:1}},
    hovertemplate:k+': $%{y:.1f} bn<extra></extra>'})), {barmode:'stack', title:{text:'Hyperscaler capex per quarter, $ billion (nominal, cash paid for property and equipment)'}, yaxis:{title:'$ bn'}, xaxis:{range:['2017-01-01', D.capex.each.MSFT.x[D.capex.each.MSFT.x.length-1]]}});
}
function qreq(){
  const yr = s => { const o={}; s.x.forEach((q,i)=>{ const y=q.slice(0,4); o[y]=(o[y]||0)+s.y[i]; }); return o; };
  const a=yr(D.queue_series.q_req_gas), b=yr(D.queue_series.q_ia_gas), c=yr(D.queue_series.q_on_gas);
  const ys=Object.keys(a).filter(y=>y>='2010');
  draw('f_qreq', [
    {type:'bar', name:'Requests filed', x:ys, y:ys.map(y=>a[y]), marker:{color:css('--s1')}, hovertemplate:'requests %{y:.1f} GW<extra></extra>'},
    {type:'bar', name:'Agreements signed', x:ys, y:ys.map(y=>b[y]), marker:{color:css('--s2')}, hovertemplate:'agreements %{y:.1f} GW<extra></extra>'},
    {type:'bar', name:'Reached operation', x:ys, y:ys.map(y=>c[y]), marker:{color:css('--s3')}, hovertemplate:'operational %{y:.1f} GW<extra></extra>'}],
    {barmode:'group', title:{text:'Gas plants in interconnection queues: GW by year of request, agreement and operation (LBNL)'}, yaxis:{title:'GW'}, xaxis:{type:'category'}});
}
function m860(){
  const st=Object.keys(D.m860.stages);
  draw('f_860m', st.map((s,i)=>({type:'bar', name:s+': '+D.m860.stage_labels[s], x:D.m860.vintages, y:D.m860.stages[s], marker:{color:css(C[i%6]), line:{color:css('--panel'), width:1}},
    hovertemplate:s+': %{y:.1f} GW<extra></extra>'})), {barmode:'stack', title:{text:'Planned gas generating capacity by stage, EIA-860M monthly versions 2026, GW'}, yaxis:{title:'GW'}, xaxis:{type:'category'}, height:420});
}
function gev(){
  const g=D.gev_gw;
  draw('f_gev', [{type:'bar', name:'Gas turbines under contract (backlog + slot reservations)', x:g.map(r=>r.q), y:g.map(r=>r.total), marker:{color:css('--s1')}, text:g.map(r=>r.total+' GW'), textposition:'outside', cliponaxis:false,
    hovertemplate:'%{x}: %{y} GW<extra></extra>'}], {title:{text:'GE Vernova gas equipment under contract, GW'}, hovermode:'closest', yaxis:{title:'GW', range:[0,140]}, xaxis:{type:'category'}, showlegend:false});
}
function adds(){
  const t=['Gas','Solar','Wind','Battery','Nuclear','Other'];
  draw('f_add', t.map((k,i)=>({type:'bar', name:k, x:D.gen_additions.years, y:D.gen_additions.tech[k], marker:{color:css(C[i]), line:{color:css('--panel'), width:1}},
    hovertemplate:k+': %{y:.1f} GW<extra></extra>'})), {barmode:'stack', title:{text:'Generating capacity entering service by year and technology, GW (EIA-860 2025)'}, yaxis:{title:'GW'}});
}
function iacod(){
  draw('f_iacod', [{type:'histogram', x:D.queue_gas_ia_to_cod_hist.months, xbins:{start:0, end:120, size:6}, marker:{color:css('--s1'), line:{color:css('--panel'), width:1}},
    hovertemplate:'%{x} months: %{y} projects<extra></extra>'}], {title:{text:'Gas projects: months from signed interconnection agreement to operation (agreements from 2015)'}, hovermode:'closest',
    xaxis:{title:'months', dtick:12}, yaxis:{title:'projects'}, showlegend:false});
}
function y860(){
  const st=Object.keys(D.m860_by_year.stages);
  draw('f_860y', st.map((s,i)=>({type:'bar', name:s+': '+D.m860.stage_labels[s], x:D.m860_by_year.years.map(String), y:D.m860_by_year.stages[s], marker:{color:css(C[i%6]), line:{color:css('--panel'), width:1}},
    hovertemplate:s+': %{y:.1f} GW<extra></extra>'})), {barmode:'stack', title:{text:'Planned gas capacity by planned operation year and stage, GW'}, yaxis:{title:'GW'}, xaxis:{type:'category'}, height:420});
}
function coq(){
  const c=D.companies;
  draw('f_coq', [
    {type:'scatter', mode:'lines', name:'GE Vernova revenue', x:c.GEV.rev_yoy.x, y:c.GEV.rev_yoy.y, line:{color:css('--s1'), width:2}},
    {type:'scatter', mode:'lines', name:'Vertiv revenue', x:c.VRT.rev_yoy.x, y:c.VRT.rev_yoy.y, line:{color:css('--s2'), width:2}},
    {type:'scatter', mode:'lines', name:'Watts revenue', x:c.WTS.rev_yoy.x, y:c.WTS.rev_yoy.y, line:{color:css('--s3'), width:2}},
    {type:'scatter', mode:'lines', name:'Curtiss-Wright implied orders', x:c.CW.orders_yoy.x, y:c.CW.orders_yoy.y, line:{color:css('--s4'), width:2}}],
    {title:{text:'4-quarter sums, % change vs a year earlier'}, yaxis:{title:'%', ticksuffix:'%'}, xaxis:{range:['2019-01-01', c.WTS.rev_yoy.x[c.WTS.rev_yoy.x.length-1]]}});
}
function explorer(){
  const k=document.getElementById('drv').value, t=document.getElementById('tgt').value;
  const q = D.freqs[k]==='Q';
  const T = q ? D.series[t+'__q'] : D.series[t], X = D.series[k];
  draw('f_co', [
    {type:'scatter', mode:'lines', name:'Valves: '+t, x:T.x, y:z(T.y), customdata:T.y, line:{color:css('--s1'), width:2}, hovertemplate:'valves %{customdata:.1f}%<extra></extra>'},
    {type:'scatter', mode:'lines', name:D.labels[k], x:X.x, y:z(X.y), customdata:X.y, line:{color:css('--s2'), width:2}, hovertemplate:D.labels[k]+' %{customdata:.1f}<extra></extra>'}],
    {title:{text:(q?'4-quarter':'12-month')+' change, standardised (hover for actual values)'}, yaxis:{title:'standard deviations'}});
  const c=D.ccf[k][t], sig=c.q.map(v=>v!=null&&v<0.05);
  const tr=[{type:'bar', name:'Prewhitened r', x:c.lag, y:c.r, marker:{color:c.r.map((r,i)=>sig[i]?css('--s2'):css('--ink3'))}, hovertemplate:'lag %{x}: r=%{y:.2f}<extra></extra>'}];
  if(c.r_rm) tr.push({type:'scatter', mode:'lines', name:'Smoothed method r (main report)', x:c.lag, y:c.r_rm, line:{color:css('--s1'), width:2}, hovertemplate:'smoothed r=%{y:.2f}<extra></extra>'});
  draw('f_ccf', tr, {title:{text:'Correlation by lag ('+(q?'quarters':'months')+'; positive = driver first). Orange = significant after BH'}, hovermode:'closest',
    xaxis:{title:'lag ('+(q?'quarters':'months')+')', dtick:q?1:6}, yaxis:{title:'r', range:[-1,1]}, shapes:[{type:'line', x0:0, x1:0, y0:-1, y1:1, line:{color:css('--ink3'), dash:'dot', width:1}}]});
  const ns=sig.filter(Boolean).length;
  document.getElementById('ccf_note').textContent = `${ns} of ${c.lag.length} lags significant after multiple-testing control (${q?'quarterly':'monthly'} prewhitened test).`;
}
document.getElementById('drv').addEventListener('change', explorer);
document.getElementById('tgt').addEventListener('change', explorer);
document.getElementById('drv').value='dc';
arrival(); mix(); level(); dc(); capex(); qreq(); m860(); gev(); adds(); iacod(); y860(); coq(); explorer();
'''

n = page('Power and Data Center Valves', 'U.S. valve demand Â· Chapter 2 of the industry restructure Â· DRAFT',
         'Power generation &amp; data centers: from first signal to valve volume',
         f'Public data only. Built {R["meta"]["built"]}, valve trade data through {R["meta"]["last_trade"]}. Companion to <code>og_chapter.html</code> (chapter 1) and <code>valve_demand_eda.html</code>.',
         sec, data, JS, os.path.join(HERE, 'pg_chapter.html'))
print('wrote pg_chapter.html', f'{n / 1e6:.1f} MB')
```

## pg_chapter.py

```python
"""Power generation & data centers chapter: from the earliest public signal to valve volume.

Chapter 2 of the industry-by-industry restructure. Chain (event order):
  L0 demand           electricity retail sales (commercial = includes data centers), real commercial power price
  L1 intent           interconnection requests (LBNL queue, by request date); hyperscaler capex (MSFT, GOOGL, AMZN, META)
  L2 commitment       interconnection agreements signed (IA date); EIA-860M planned gas by stage; GE Vernova gas turbine contracts
  L3 construction     Census C30: data centers (private), private power, electric power, public power
  L4 in service       EIA-860 generators by operating month (operable + retired, so closed plants are not lost); queue COD
  L5 valve volume     imports: butterfly (hand-operated), electrically actuated, pneumatic/hydraulic actuated, full basket
  L6 companies        Watts, Vertiv, Curtiss-Wright, GE Vernova (revenue, implied orders)
  L7 operations       gas-fired generation

Run:  .venv/bin/python valve_eda/pg_chapter.py   -> valve_eda/out/pg/pg_data.json + CSVs
"""
import json
import os
import sys
import warnings
import zipfile

import numpy as np
import pandas as pd

warnings.filterwarnings('ignore')
HERE = os.path.dirname(os.path.abspath(__file__))
sys.path.insert(0, HERE)
import prep  # noqa: E402
import eda  # noqa: E402
import chapter_lib as L  # noqa: E402

OUT = os.path.join(HERE, 'out', 'pg') + '/'
os.makedirs(OUT, exist_ok=True)
START = '2011-01-01'
LAGS_M = list(range(-24, 25))  # two-sided: in-service series should LAG valve imports
LAGS_Q = list(range(-6, 9))
R = dict(meta=dict(built=L.TODAY.strftime('%Y-%m-%d'), start=START, windows={k: list(v) for k, v in L.WINDOWS.items()}))
print('loading ...')
fred = prep.load_fred()
cpi = eda.rebase(eda.monthly(fred['CPIAUCSL']))

# ============================================================================= L5 valve targets (HS10 lines)
tr = pd.read_csv(os.path.join(HERE, 'out', 'trade_hs10_monthly.csv'), parse_dates=['date'], dtype={'hs10': str})
imp = tr[tr.flow == 'imports']
last_trade = imp.date.max()
idx = pd.date_range('2010-01-01', last_trade, freq='MS')
defl = eda.rebase(eda.monthly(fred['IZ33291'])).reindex(idx).ffill(limit=2)
GROUPS = {
    'Butterfly (hand-operated)': lambda d: d.category == 'Butterfly',
    'Electrically actuated valves': lambda d: d.hs10.isin(['8481809020', '8481809025']),
    'Pneumatic/hydraulic actuated valves': lambda d: d.hs10.isin(['8481809030', '8481809035', '8481809040']),
    'Butterfly + control & regulating (basket)': lambda d: d.category.isin(['Butterfly', 'Control & regulating']),
    'Safety & relief': lambda d: d.category == 'Safety & relief',
}
T, TU = {}, {}
for g, f in GROUPS.items():
    sub = imp[f(imp)]
    v = sub.groupby('date').value.sum().reindex(idx)
    T[g] = v / defl * 100
    TU[g] = sub.groupby('date').qty.sum().reindex(idx)
MAIN = 'Butterfly + control & regulating (basket)'
RM = [MAIN, 'Electrically actuated valves']
R['groups'] = {g: sorted(imp[f(imp)].hs10.unique().tolist()) for g, f in GROUPS.items()}
R['basket_share_2025_pct'] = round(100 * float(imp[GROUPS[MAIN](imp) & (imp.date.dt.year == 2025)].value.sum() /
                                               imp[imp.date.dt.year == 2025].value.sum()), 1)
lines = imp[imp.category.isin(['Butterfly', 'Control & regulating'])]
mix = lines.assign(y=lines.date.dt.year).groupby(['y', 'hs10', 'desc']).value.sum().reset_index()
mix = mix[mix.y <= last_trade.year - (0 if last_trade.month == 12 else 1)]
R['mix'] = dict(years=sorted(mix.y.unique().tolist()),
                lines={f'{h} {d.title()[:44]}': [round(float(mix[(mix.hs10 == h) & (mix.y == y)].value.sum()) / 1e9, 3) for y in sorted(mix.y.unique())]
                       for h, d in mix.groupby(['hs10', 'desc']).size().index})

# ============================================================================= EIA electricity (ELEC.zip)
ELEC_WANT = {'ELEC.SALES.US-COM.M': 'sales_com', 'ELEC.SALES.US-ALL.M': 'sales_all', 'ELEC.SALES.US-IND.M': 'sales_ind',
             'ELEC.GEN.NG-US-99.M': 'gen_gas', 'ELEC.PRICE.US-COM.M': 'price_com'}
elec = {}
with zipfile.ZipFile(prep.D + 'eia/bulk/ELEC.zip') as zf, zf.open(zf.namelist()[0]) as fh:
    for line in fh:
        if b'"f":"M"' not in line:
            continue
        for sid in list(ELEC_WANT):
            if f'"series_id":"{sid}"'.encode() in line:
                d = json.loads(line)
                elec[ELEC_WANT.pop(sid)] = pd.Series({pd.Timestamp(k[:4] + '-' + k[4:6] + '-01'): v for k, v in d['data'] if v is not None},
                                                     dtype=float).sort_index()
        if not ELEC_WANT:
            break
print('ELEC series', list(elec))

# ============================================================================= C30 construction
c30 = prep.load_c30_private()
office = eda.monthly(fred['TLOFCONS'])

# ============================================================================= EIA-860 annual: generators by operating month
print('EIA-860 ...')
with zipfile.ZipFile(prep.D + 'eia/eia860_annual/eia8602025.zip') as z:
    x = pd.ExcelFile(z.open('3_1_Generator_Y2025.xlsx'))
    op = pd.read_excel(x, 'Operable', header=1)
    rt = pd.read_excel(x, 'Retired and Canceled', header=1)
    pr = pd.read_excel(x, 'Proposed', header=1)
rt = rt[rt['Status'].astype(str).str.upper().str.startswith('RE')]  # retired units (cancelled never operated)
gens = pd.concat([op.assign(src='operable'), rt.assign(src='retired')], ignore_index=True)
gens['mw'] = pd.to_numeric(gens['Nameplate Capacity (MW)'], errors='coerce')
gens['y'] = pd.to_numeric(gens['Operating Year'], errors='coerce')
gens['m'] = pd.to_numeric(gens['Operating Month'], errors='coerce')
gens = gens.dropna(subset=['mw', 'y', 'm'])
gens['date'] = pd.to_datetime(dict(year=gens.y.astype(int), month=gens.m.astype(int), day=1), errors='coerce')
gens['gas'] = gens.Technology.astype(str).str.startswith('Natural Gas')


def tech_group(t):
    t = str(t)
    return ('Gas' if t.startswith('Natural Gas') else 'Solar' if 'Solar' in t else 'Wind' if 'Wind' in t else
            'Battery' if 'Batter' in t else 'Nuclear' if 'Nuclear' in t else 'Other')


gens['tg'] = gens.Technology.map(tech_group)
gidx = pd.date_range('2001-01-01', '2025-12-01', freq='MS')
gas_add = gens[gens.gas].groupby('date').mw.sum().reindex(gidx, fill_value=0.0) / 1000  # GW
add_by_tech = gens[gens.date >= '2001-01-01'].assign(yr=lambda d: d.date.dt.year).groupby(['yr', 'tg']).mw.sum().unstack(fill_value=0) / 1000
retired_gas_added_back = int(((gens.src == 'retired') & gens.gas & (gens.date >= '2001-01-01')).sum())
R['gen_additions'] = dict(years=[int(y) for y in add_by_tech.index], tech={c: [round(float(v), 2) for v in add_by_tech[c]] for c in add_by_tech.columns})

# ============================================================================= EIA-860M planned gas by stage (9 monthly vintages, 2026)
pm = prep.load_eia860m_planned()
STAGE_ORDER = ['P', 'L', 'T', 'U', 'V', 'TS', 'OT']
STAGE_LAB = {'P': 'Planned, no approvals', 'L': 'Regulatory approvals pending', 'T': 'Approved, not under construction',
             'U': 'Under construction, <50%', 'V': 'Under construction, >50%', 'TS': 'Construction done, testing', 'OT': 'Other'}
g860 = pm[pm.gas].groupby(['vintage', 'stage']).mw.sum().unstack(fill_value=0) / 1000
R['m860'] = dict(vintages=[v.strftime('%Y-%m') for v in g860.index], stages={s: [round(float(v), 2) for v in g860.get(s, pd.Series(0, index=g860.index))]
                                                                           for s in STAGE_ORDER if s in g860.columns}, stage_labels=STAGE_LAB)
lastv = pm.vintage.max()
byyear = pm[pm.gas & (pm.vintage == lastv)].groupby(['plan_year', 'stage']).mw.sum().unstack(fill_value=0) / 1000
R['m860_by_year'] = dict(vintage=lastv.strftime('%Y-%m'), years=[int(y) for y in byyear.index],
                         stages={s: [round(float(v), 2) for v in byyear[s]] for s in STAGE_ORDER if s in byyear.columns})
tot_first, tot_last = float(g860.iloc[0].sum()), float(g860.iloc[-1].sum())
uc = [s for s in ('U', 'V', 'TS') if s in g860.columns]
R['m860_summary'] = dict(first=g860.index[0].strftime('%Y-%m'), last=g860.index[-1].strftime('%Y-%m'), total_first_gw=round(tot_first, 1),
                         total_last_gw=round(tot_last, 1), uc_first_gw=round(float(g860.iloc[0][uc].sum()), 1), uc_last_gw=round(float(g860.iloc[-1][uc].sum()), 1))

# ============================================================================= LBNL interconnection queue
print('queue ...')
q = pd.read_excel(prep.D + 'interconnection/LBNL_Ix_Queue_Data_File_thru2025.xlsx', '03. Complete Queue Data', header=1)
for c in ('q_date', 'ia_date', 'on_date', 'wd_date'):
    q[c] = pd.to_datetime(q[c], errors='coerce')
q['mw'] = pd.to_numeric(q.mw_1, errors='coerce')
q['tg'] = q.type_clean.astype(str).map(lambda t: 'Gas' if t.startswith('Gas') else 'Solar' if t.startswith('Solar') else
                                       'Wind' if 'Wind' in t else 'Battery' if t == 'Battery' else 'Nuclear' if t == 'Nuclear' else 'Other')
QEND = pd.Timestamp('2025-12-01')
qidx = pd.period_range('2005Q1', '2025Q4', freq='Q')


def qsum(df, col, mask=None):
    d = df if mask is None else df[mask]
    s = d.dropna(subset=[col]).groupby(d[col].dt.to_period('Q')).mw.sum() / 1000
    return s.reindex(qidx, fill_value=0.0)


QS = {
    'q_req_all': qsum(q, 'q_date'), 'q_req_gas': qsum(q, 'q_date', q.tg == 'Gas'),
    'q_ia_all': qsum(q, 'ia_date'), 'q_ia_gas': qsum(q, 'ia_date', q.tg == 'Gas'),
    'q_on_all': qsum(q, 'on_date'), 'q_on_gas': qsum(q, 'on_date', q.tg == 'Gas'),
}
R['queue_series'] = {k: dict(x=[str(p) for p in v.index], y=[round(float(x), 2) for x in v.values]) for k, v in QS.items()}
# event-time lags by technology
lag_rows = []
for tg, g in q.groupby('tg'):
    ia = (g.ia_date - g.q_date).dt.days / 365.25
    cod = (g.on_date - g.ia_date).dt.days / 365.25
    tot = (g.on_date - g.q_date).dt.days / 365.25
    coh = g[(g.q_date >= '2000-01-01') & (g.q_date <= '2019-12-31')]
    done = coh.q_status.eq('operational').sum()
    lag_rows.append(dict(tech=tg, n=int(len(g)), req_to_ia_med_y=round(float(ia[ia >= 0].median()), 1), n_ia=int((ia >= 0).sum()),
                         ia_to_cod_med_y=round(float(cod[cod >= 0].median()), 1), n_cod=int((cod >= 0).sum()),
                         req_to_cod_med_y=round(float(tot[tot >= 0].median()), 1),
                         completion_rate_2000_2019_pct=round(100 * done / len(coh), 1) if len(coh) else None,
                         active_gw=round(float(g[g.q_status == 'active'].mw.sum() / 1000), 1)))
LG = pd.DataFrame(lag_rows).sort_values('active_gw', ascending=False)
LG.to_csv(OUT + 'queue_lags_by_tech.csv', index=False)
R['queue_lags'] = LG.to_dict('records')
gas_recent = q[(q.tg == 'Gas') & (q.ia_date >= '2015-01-01')]
d_ia_cod = ((gas_recent.on_date - gas_recent.ia_date).dt.days / 30.4).dropna()
d_ia_cod = d_ia_cod[d_ia_cod >= 0]
R['queue_gas_ia_to_cod_hist'] = dict(months=[round(float(x), 1) for x in d_ia_cod])
R['queue_meta'] = dict(n=int(len(q)), n_ia=int(q.ia_date.notna().sum()), n_on=int(q.on_date.notna().sum()),
                       n_operational=int((q.q_status == 'operational').sum()), active_gw=round(float(q[q.q_status == 'active'].mw.sum() / 1000), 0),
                       active_gas_gw=round(float(q[(q.q_status == 'active') & (q.tg == 'Gas')].mw.sum() / 1000), 1),
                       req_gas_2025_gw=round(float(QS['q_req_gas']['2025Q1':'2025Q4'].sum()), 1),
                       req_gas_2020_gw=round(float(QS['q_req_gas']['2020Q1':'2020Q4'].sum()), 1),
                       top_month_share_pct=round(100 * float(q.groupby(q.q_date.dt.to_period('M')).mw.sum().nlargest(12).sum() / q.mw.sum()), 1))

# ============================================================================= SEC: hyperscaler capex, companies
print('SEC ...')
CAPEX_TAGS = {'MSFT': ['PaymentsToAcquirePropertyPlantAndEquipment'], 'GOOGL': ['PaymentsToAcquirePropertyPlantAndEquipment'],
              'META': ['PaymentsToAcquirePropertyPlantAndEquipment'],
              'AMZN': ['PaymentsToAcquireProductiveAssets', 'PaymentsToAcquirePropertyPlantAndEquipment']}
capex = pd.DataFrame({t: L.sec_flow_quarterly(t, tags) for t, tags in CAPEX_TAGS.items()}).sort_index()
capex = capex['2013Q1':]
capex.to_csv(OUT + 'hyperscaler_capex_quarterly.csv')
cap_tot = capex.sum(axis=1, min_count=4)
cap_tot.index = cap_tot.index.to_timestamp()
cap_yoy = L.yoy4q(cap_tot)
R['capex'] = dict(each={t: L.ser((capex[t] / 1e9).set_axis(capex.index.to_timestamp()), 2) for t in capex.columns},
                  total_4q=L.ser(cap_tot.rolling(4, min_periods=4).sum() / 1e9, 1), total_yoy=L.ser(cap_yoy, 1),
                  last=str(capex.dropna().index.max()), last_4q_bn=round(float(cap_tot.rolling(4).sum().dropna().iloc[-1] / 1e9), 0),
                  last_yoy=round(float(cap_yoy.dropna().iloc[-1]), 1),
                  y2019_bn=round(float(cap_tot['2019'].sum() / 1e9), 0))
co = {}
for tk in ('WTS', 'VRT', 'CW', 'GEV'):
    rv = L.sec_revenue(tk)
    rp = L.sec_rpo(tk)
    qd = pd.concat([rv, rp], axis=1, keys=['rev', 'rpo'])
    qd = qd.reindex(pd.period_range(qd.index.min(), qd.index.max(), freq='Q'))
    qd['orders'] = qd.rev + qd.rpo.diff()
    q4 = qd.rolling(4, min_periods=4).sum()
    ts = qd.index.to_timestamp()
    co[tk] = dict(rev_yoy=L.ser((q4.rev / q4.rev.shift(4) - 1).mul(100).set_axis(ts), 2),
                  orders_yoy=L.ser((q4.orders / q4.orders.shift(4) - 1).mul(100).set_axis(ts), 2),
                  b2b=L.ser((q4.orders / q4.rev).set_axis(ts), 3), rpo_bn=L.ser((qd.rpo / 1e9).set_axis(ts), 2),
                  last=str(qd.rev.dropna().index.max()), has_rpo=bool(qd.rpo.notna().sum() > 4))
    qd.to_csv(OUT + f'company_{tk}.csv')
R['companies'] = co
# GE Vernova gas turbines under contract (GW): company press releases; verified 18 Nov 2026 via web search
R['gev_gw'] = [
    dict(q='2025Q1', backlog=29, slots=21, total=50, src='GE Vernova 1Q25 press release (gevernova.com)'),
    dict(q='2025Q2', backlog=None, slots=None, total=55, src='GE Vernova 3Q25 press release: "increased from 55 to 62 gigawatts sequentially"'),
    dict(q='2025Q3', backlog=None, slots=None, total=62, src='GE Vernova 3Q25 press release'),
    dict(q='2025Q4', backlog=None, slots=None, total=83, src='Trade press citing GE Vernova (manufacturingmag.com, oilprice.com); not checked against the filing'),
    dict(q='2026Q1', backlog=44, slots=56, total=100, src='Trade press citing GE Vernova Q1 2026 8-K (manufacturingmag.com); not checked against the filing'),
    dict(q='2026Q2', backlog=53, slots=63, total=116, src='GE Vernova 3Q26 press release (SEC 8-K exhibit): backlog 53 GW, slots 63 GW at start of Q3'),
    dict(q='2026Q3', backlog=64, slots=58, total=122, src='GE Vernova 3Q26 press release, SEC EDGAR 0001996810-26-000162; shipped 5 GW in the quarter'),
]

# ============================================================================= drivers
D = {}


def add(key, label, stage, s, kind, freq, lag_d, event, units, src, qhow='mean'):
    D[key] = dict(label=label, stage=stage, s=s.dropna().sort_index(), kind=kind, freq=freq, lag_d=lag_d, event=event, units=units, src=src, qhow=qhow)


add('sales_com', 'Electricity sales: commercial (incl. data centers)', 'L0 Demand', elec['sales_com'], 'log', 'M', 55,
    'Electricity sold to commercial customers', 'GWh', 'EIA Electric Power Monthly (ELEC.zip)', 'sum')
add('sales_all', 'Electricity sales: all sectors', 'L0 Demand', elec['sales_all'], 'log', 'M', 55, 'Electricity sold', 'GWh', 'EIA (ELEC.zip)', 'sum')
add('price_com', 'Commercial electricity price (real)', 'L0 Demand', elec['price_com'] / cpi.reindex(elec['price_com'].index) * 100, 'log', 'M', 55,
    'Average retail price', 'Real (CPI)', 'EIA (ELEC.zip) / CPI')
add('capex', 'Hyperscaler capex (MSFT, GOOGL, AMZN, META)', 'L1 Intent', cap_tot['2013-01-01':], 'log', 'Q', 35,
    'Cash paid for property and equipment', 'NOMINAL $', 'SEC XBRL 10-Q/10-K', 'sum')
add('q_req_all', 'Interconnection requests filed, all types (GW)', 'L1 Intent', QS['q_req_all'].set_axis(qidx.to_timestamp()), 'log', 'Q', 150,
    'Request enters the queue', 'GW', 'LBNL queue file (annual snapshot)', 'sum')
add('q_req_gas', 'Interconnection requests filed, gas (GW)', 'L1 Intent', QS['q_req_gas'].set_axis(qidx.to_timestamp()), 'log', 'Q', 150,
    'Request enters the queue', 'GW', 'LBNL queue file', 'sum')
add('q_ia_all', 'Interconnection agreements signed, all types (GW)', 'L2 Commitment', QS['q_ia_all'].set_axis(qidx.to_timestamp()), 'log', 'Q', 150,
    'Agreement executed', 'GW', 'LBNL queue file', 'sum')
add('dc', 'Construction: data centers (private)', 'L3 Construction', c30['Data center'], 'log', 'M', 31,
    'Value of work put in place', 'NOMINAL $ SAAR', 'Census C30 privsatime.xlsx')
add('ppow', 'Construction: private power incl. gas & oil', 'L3 Construction', c30['Power incl. gas & oil (private)'], 'log', 'M', 31,
    'Value of work put in place', 'NOMINAL $ SAAR', 'Census C30')
add('elec_c', 'Construction: electric power (private)', 'L3 Construction', c30['Electric power (private)'], 'log', 'M', 31,
    'Value of work put in place (plants + wires)', 'NOMINAL $ SAAR', 'Census C30')
add('pubpow', 'Construction: public power', 'L3 Construction', eda.monthly(fred['PBPWRCONS']), 'log', 'M', 31,
    'Value of work put in place', 'NOMINAL $ SAAR', 'FRED PBPWRCONS (Census C30)')
gas_add_q = gas_add.resample('QS').sum()
add('gas_add', 'Gas generating capacity entering service (GW per quarter)', 'L4 In service', gas_add_q, 'diff', 'Q', 180,
    'Generator begins operation', 'GW', 'EIA-860 2025 (operable + retired)', 'sum')
add('gen_gas', 'Gas-fired generation', 'L7 Operations', elec['gen_gas'], 'log', 'M', 55, 'Electricity generated', 'GWh', 'EIA (ELEC.zip)', 'sum')

print('tests ...')
TT = L.run_tests(D, T, RM, START, LAGS_M, LAGS_Q)
for k_, df in TT.items():
    df.to_csv(OUT + f'tests_{k_}.csv', index=False)
S = L.summarise(TT, D, T, RM)
S.to_csv(OUT + 'tests_summary.csv', index=False)
R['tests'] = dict(summary=json.loads(S.to_json(orient='records')), n_B=int(TT['B'].p.notna().sum()), n_Q=int(TT['Q'].p.notna().sum()),
                  n_A=int(TT['A'].p.notna().sum()))
B, A, Qd = TT['B'], TT['A'], TT['Q']
R['ccf'] = {}
for k, d in D.items():
    R['ccf'][k] = {}
    for t in RM:
        if d['freq'] == 'M':
            b, a = B[(B.driver == k) & (B.target == t)], A[(A.driver == k) & (A.target == t)]
            R['ccf'][k][t] = dict(freq='M', lag=b.lag.tolist(), r=[None if pd.isna(x) else round(float(x), 3) for x in b.r],
                                  q=[None if pd.isna(x) else round(float(x), 4) for x in b.q], r_rm=[None if pd.isna(x) else round(float(x), 3) for x in a.r])
        else:
            g = Qd[(Qd.driver == k) & (Qd.target == t)]
            R['ccf'][k][t] = dict(freq='Q', lag=g.lag.tolist(), r=[None if pd.isna(x) else round(float(x), 3) for x in g.r],
                                  q=[None if pd.isna(x) else round(float(x), 4) for x in g.q], r_rm=None)

# ============================================================================= series for charts
R['series'] = {}
for t in T:
    R['series'][t] = L.ser(L.yoy3(T[t])['2011-01-01':], 2)
    R['series'][t + '__q'] = L.ser(L.yoy4q(L.to_quarterly(T[t], 'sum'))['2011-01-01':], 2)
    R['series'][t + '__12m'] = L.ser(T[t].rolling(12).sum()['2010-12-01':] / 1e9, 3)
for k, d in D.items():
    if d['freq'] == 'M':
        R['series'][k] = L.ser(L.yoy3(d['s'], d['kind'])['2011-01-01':], 2)
    else:
        R['series'][k] = L.ser(L.yoy4q(d['s'], d['kind'])['2011-01-01':], 2)
R['series']['dc_level'] = L.ser(c30['Data center'] / 1000, 2)
R['series']['ppow_level'] = L.ser(c30['Power incl. gas & oil (private)'] / 1000, 2)
R['series']['elec_level'] = L.ser(c30['Electric power (private)'] / 1000, 2)
R['series']['pubpow_level'] = L.ser(eda.monthly(fred['PBPWRCONS']) / 1000, 2)
R['labels'] = {k: d['label'] for k, d in D.items()}
R['stages'] = {k: d['stage'] for k, d in D.items()}
R['freqs'] = {k: d['freq'] for k, d in D.items()}

# ============================================================================= alignment checks
AL = {}
dcy, ofy = L.yoy3(c30['Data center']), L.yoy3(office)
z = pd.concat([dcy, ofy], axis=1).dropna()
AL['dc_in_office'] = dict(corr_yoy=round(float(z.corr().iloc[0, 1]), 2),
                          dc_share_of_office_latest_pct=round(100 * float(c30['Data center'].iloc[-1] / office.reindex(c30['Data center'].index).dropna().iloc[-1]), 1),
                          dc_share_of_office_2019_pct=round(100 * float(c30['Data center']['2019'].mean() / office['2019'].mean()), 1),
                          month=c30['Data center'].index[-1].strftime('%Y-%m'))
ey, pp = L.yoy3(c30['Electric power (private)']), L.yoy3(c30['Power incl. gas & oil (private)'])
AL['electric_vs_private_power_corr'] = round(float(pd.concat([ey, pp], axis=1).dropna().corr().iloc[0, 1]), 2)
AL['retired_gas_units_added_back'] = retired_gas_added_back
AL['queue'] = R['queue_meta']
AL['codes_full_coverage'] = bool(all(imp[GROUPS[MAIN](imp)].groupby('hs10').date.nunique() == len(idx)))
AL['n_codes_basket'] = int(imp[GROUPS[MAIN](imp)].hs10.nunique())
vm = []
for g in T:
    yu, yv = L.yoy3(TU[g]), L.yoy3(T[g])
    zz = pd.concat([yu, yv], axis=1).dropna()[START:]
    uv = T[g].rolling(12).sum() / TU[g].rolling(12).sum()
    vm.append(dict(series=g, corr=round(float(zz.corr().iloc[0, 1]), 2), vpu_2015=round(float(uv['2015-12-01']), 1),
                   vpu_latest=round(float(uv.dropna().iloc[-1]), 1),
                   units_chg=round(100 * float(TU[g].rolling(12).sum().dropna().iloc[-1] / TU[g].rolling(12).sum()['2015-12-01'] - 1), 1),
                   real_chg=round(100 * float(T[g].rolling(12).sum().dropna().iloc[-1] / T[g].rolling(12).sum()['2015-12-01'] - 1), 1)))
AL['volume_metric'] = vm
fr = []
for k, d in D.items():
    last = d['s'].index.max()
    if d['freq'] == 'M' and d['lag_d'] < 120:
        exp = eda.expected_month(d['lag_d'], L.TODAY)
        fr.append(dict(key=k, series=d['label'], stage=d['stage'], freq='Monthly', start=d['s'].index.min().strftime('%Y-%m'),
                       last=last.strftime('%Y-%m'), expected=exp.strftime('%Y-%m'), behind=eda.months_between(last, exp), lag_d=d['lag_d']))
    else:
        fr.append(dict(key=k, series=d['label'], stage=d['stage'], freq='Quarterly' if d['freq'] == 'Q' else 'Annual file',
                       start=d['s'].index.min().strftime('%Y-%m'), last=last.strftime('%Y-%m'), expected='', behind=None, lag_d=d['lag_d']))
for t in T:
    exp = eda.expected_month(36, L.TODAY)
    last = T[t].dropna().index.max()
    fr.append(dict(key=t, series=t, stage='L5 Valve volume', freq='Monthly', start='2010-01', last=last.strftime('%Y-%m'),
                   expected=exp.strftime('%Y-%m'), behind=eda.months_between(last, exp), lag_d=36))
AL['freshness'] = fr
tgt = L.yoy3(T[MAIN])[START:].dropna()
AL['window_share_pct'] = round(100 * L.in_windows(tgt.index).mean(), 1)
AL['windows'] = [dict(window=k, start=a, end=b, mean=round(float(tgt[a:b].mean()), 1)) for k, (a, b) in L.WINDOWS.items()]
R['alignment'] = AL

# ---- working-day check for coincident monthly links (customs entries and commercial power use both scale with weekdays)
import statsmodels.api as sm  # noqa: E402
allm = pd.date_range('2009-01-01', '2026-12-01', freq='MS')
wd = pd.Series([np.busday_count(m.date(), (m + pd.offsets.MonthBegin(1)).date()) for m in allm], index=allm, dtype=float)


def _wd_check(x, y, period):
    if period == 'M':
        dy, dx, dw = L.change(y.asfreq('MS'), 'log', START, 'M'), L.change(x.asfreq('MS'), 'log', START, 'M'), L.change(wd, 'log', START, 'M')
    else:
        dy = L.change(L.to_quarterly(y, 'sum'), 'log', START, 'Q')
        dx = L.change(L.to_quarterly(x, 'sum'), 'log', START, 'Q')
        dw = L.change(L.to_quarterly(wd, 'sum'), 'log', START, 'Q')
    z_ = pd.concat([dy, dx, dw], axis=1, keys=['y', 'x', 'w']).dropna()
    ry = sm.OLS(z_.y, sm.add_constant(z_.w)).fit().resid
    rx = sm.OLS(z_.x, sm.add_constant(z_.w)).fit().resid
    m_ = ~L.in_windows(z_.index)
    return dict(n=int(len(z_)), r=round(float(z_.y.corr(z_.x)), 2), r_y_wd=round(float(z_.y.corr(z_.w)), 2), r_x_wd=round(float(z_.x.corr(z_.w)), 2),
                partial=round(float(ry.corr(rx)), 2), r_ex=round(float(z_.y[m_].corr(z_.x[m_])), 2), partial_ex=round(float(ry[m_].corr(rx[m_])), 2),
                n_ex=int(m_.sum()))


AL['workday'] = dict(M=_wd_check(elec['sales_com'], T[MAIN], 'M'), Q=_wd_check(elec['sales_com'], T[MAIN], 'Q'))

# ============================================================================= now
R['now'] = {k: L.last_yoy(d['s'], d['kind']) for k, d in D.items() if d['freq'] == 'M'}
for k, d in D.items():
    if d['freq'] == 'Q':
        y = L.yoy4q(d['s'], d['kind']).dropna()
        R['now'][k] = dict(month=y.index[-1].strftime('%Y-%m'), value=round(float(y.iloc[-1]), 1))
for t in T:
    R['now'][t] = L.last_yoy(T[t])
R['now']['dc_level_bn'] = round(float(c30['Data center'].iloc[-1] / 1000), 1)
R['now']['dc_level_month'] = c30['Data center'].index[-1].strftime('%Y-%m')
R['meta']['last_trade'] = last_trade.strftime('%Y-%m')
json.dump(R, open(OUT + 'pg_data.json', 'w'), default=lambda o: None if (isinstance(o, float) and np.isnan(o)) else str(o))
print('done ->', OUT + 'pg_data.json')
```

## prep.py

```python
"""Data preparation for the U.S. valve demand EDA.

Reads the raw public downloads under data/public_data/ and writes tidy panels to
valve_eda/out/*.csv. No values are imputed; Census cells reported as 0 in the
Economic Census product tables are treated as withheld (NaN), see notes below.
"""
import glob
import json
import os
import re

import numpy as np
import pandas as pd

_HERE = os.path.dirname(os.path.abspath(__file__))
def _find_data():
    """Raw downloads folder: $VALVE_DATA, else the first existing candidate relative to this file.
    (Bundle layout is <root>/data/public_data; the working copy is data/valves/valve_eda.)"""
    cands = [os.environ.get('VALVE_DATA'), os.path.join(_HERE, '..', 'data', 'public_data'),
             os.path.join(_HERE, '..', '..', 'public_data'), os.path.join(_HERE, '..', 'public_data')]
    for c in cands:
        if c and os.path.isdir(c):
            return os.path.normpath(c) + '/'
    raise FileNotFoundError('public_data not found; set VALVE_DATA')


D = _find_data()
O = os.path.join(_HERE, 'out') + '/'
os.makedirs(O, exist_ok=True)


# ----------------------------------------------------------------------------- FRED
def load_fred():
    """All FRED CSVs -> dict id -> pd.Series (DatetimeIndex, float)."""
    out = {}
    for f in sorted(glob.glob(D + 'fred/*.csv')):
        sid = os.path.basename(f)[:-4]
        df = pd.read_csv(f)
        if df.shape[1] < 2:
            continue
        s = pd.to_numeric(df.iloc[:, 1], errors='coerce')
        s.index = pd.to_datetime(df.iloc[:, 0])
        out[sid] = s.dropna()
    return out


def freq_of(s):
    d = np.median(np.diff(s.index.values).astype('timedelta64[D]').astype(int)) if len(s) > 2 else 0
    return 'D' if d < 8 else 'M' if d < 40 else 'Q' if d < 100 else 'A'


# ----------------------------------------------------------------------------- Census domestic
def load_aies():
    """AIES/ASM historical bridged series: value of shipments ($1000) by NAICS, 2007-2024."""
    d = json.load(open(D + 'census_api/aies_hist_3329.json'))
    df = pd.DataFrame(d[1:], columns=d[0]).loc[:, ['NAICS', 'RCPT_TOT_VAL', 'EMP_MAR12_NUM', 'INV_E_FIN_VAL', 'YEAR']]
    df = df.loc[:, ~df.columns.duplicated()]
    for c in ['RCPT_TOT_VAL', 'EMP_MAR12_NUM', 'INV_E_FIN_VAL', 'YEAR']:
        df[c] = pd.to_numeric(df[c], errors='coerce')
    df = df.rename(columns={'RCPT_TOT_VAL': 'shipments_k', 'EMP_MAR12_NUM': 'employees', 'INV_E_FIN_VAL': 'fin_inv_k', 'YEAR': 'year'})
    return df.sort_values(['NAICS', 'year'])


def load_asm_products():
    """ASM product-class shipments ($1000) 2002-2016 by 7-character product class."""
    d = json.load(open(D + 'census_api/asm_product_3329.json'))
    df = pd.DataFrame([r[:4] for r in d[1:]], columns=['code', 'label', 'value_k', 'year'])
    df['value_k'] = pd.to_numeric(df['value_k'], errors='coerce')
    df['year'] = df['year'].astype(int)
    df.loc[df['value_k'] == 0, 'value_k'] = np.nan  # 0 = withheld/not published
    return df


VALVE_PRODUCT_GROUPS = [  # NAPCS (Economic Census 2017/2022) -> analysis category; order matters
    (r'all other miscellaneous industrial valves', 'Other industrial valves'),  # 2022 label mentions "water works" in its exclusions
    (r'^manufacturing of industrial valves for water works and municipal', 'Waterworks & municipal valves'),
    (r'ball valves', 'Ball valves'),
    (r'butterfly valves', 'Butterfly valves'),
    (r'plug valves', 'Plug valves'),
    (r'gates, globes', 'Gate/globe/check (industrial)'),
    (r'automatic regulating and control', 'Control & regulating valves'),
    (r'solenoid', 'Solenoid valves'),
    (r'nuclear valves', 'Nuclear valves'),
    (r'all other miscellaneous industrial valves', 'Other industrial valves'),
    (r'parts for industrial valves', 'Industrial valve parts'),
    (r'aerospace-type (hydraulic|pneumatic) fluid power valves', 'Fluid power valves (aerospace)'),
    (r'nonaerospace-type (hydraulic|pneumatic)', 'Fluid power valves (non-aerospace)'),
    (r'parts for fluid power valves', 'Fluid power valve parts'),
    (r'plumbing and heating valves', 'Plumbing & heating valves'),
    (r'plumbing fixture controls', 'Plumbing fixture fittings (faucets etc.)'),
    (r'metal aerosol valves', 'Aerosol valves'),
    (r'engine intake and exhaust', 'Engine valves'),
    (r'wholesale sales of hydraulic and pneumatic valves', 'WHOLESALE: hydraulic & pneumatic valves'),
    (r'wholesale sales of industrial valves', 'WHOLESALE: industrial valves & fittings'),
]


def classify_product(label):
    l = label.lower()
    if 'castings' in l or 'springs' in l:
        return None
    if l.startswith('manufacturing of parts for') and 'valve' in l:
        return 'Valve parts'
    for pat, cat in VALVE_PRODUCT_GROUPS:
        if re.search(pat, l):
            return cat
    return None


def load_econ_census_products():
    """Economic Census product shipments, all producing industries (ecnnapcsprd), 2017 and 2022."""
    rows = []
    for y in (2017, 2022):
        d = json.load(open(D + f'census_api/ecn{y}_prd_all.json'))
        h = d[0]
        df = pd.DataFrame(d[1:], columns=h)
        df = df[df[f'NAICS{y}'] == '00']  # '00' = product total across all producing industries
        df = df[df[f'NAPCS{y}_LABEL'].str.contains('valve', case=False)]
        for _, r in df.iterrows():
            cat = classify_product(r[f'NAPCS{y}_LABEL'])
            if cat is None:
                continue
            v = pd.to_numeric(r['NAPCSDOL'], errors='coerce')
            rows.append(dict(year=y, napcs=r[f'NAPCS{y}'], label=r[f'NAPCS{y}_LABEL'], category=cat,
                             value_k=np.nan if v == 0 else v, withheld=bool(v == 0)))
    return pd.DataFrame(rows)


# ----------------------------------------------------------------------------- SEC
def load_sec_quarterly():
    """Consolidated single-quarter revenue per issuer; dedup = latest filing per (ticker, period end).
    Q4 is derived as FY - (Q1+Q2+Q3) only when all four are present."""
    rows = []
    tags = ['Revenues', 'RevenueFromContractWithCustomerExcludingAssessedTax', 'SalesRevenueNet',
            'RevenueFromContractWithCustomerIncludingAssessedTax', 'SalesRevenueGoodsNet']
    for f in sorted(glob.glob(D + 'sec/*_companyfacts.json')):
        t = os.path.basename(f).split('_')[0]
        g = json.load(open(f))['facts'].get('us-gaap', {})
        for pr, tag in enumerate(tags):
            for u in g.get(tag, {}).get('units', {}).get('USD', []):
                if 'start' not in u or u.get('form') not in ('10-Q', '10-K', '10-Q/A', '10-K/A'):
                    continue
                days = (pd.Timestamp(u['end']) - pd.Timestamp(u['start'])).days
                rows.append(dict(ticker=t, tag=tag, prio=pr, start=u['start'], end=u['end'], days=days,
                                 val=u['val'], filed=u['filed'], form=u['form']))
    df = pd.DataFrame(rows)
    df['start'] = pd.to_datetime(df['start']); df['end'] = pd.to_datetime(df['end']); df['filed'] = pd.to_datetime(df['filed'])
    # latest filing per (ticker, period, tag); then the largest positive value across revenue tags
    # (some filers report a tag as 0 or a sub-total in some years, e.g. FLS 'Revenues' = 0 from 2024)
    df = df[df.val > 0]
    df = df.sort_values('filed', ascending=False).groupby(['ticker', 'start', 'end', 'tag'], as_index=False).first()
    best = df.sort_values('val', ascending=False).groupby(['ticker', 'start', 'end'], as_index=False).first()
    q = best[(best.days >= 80) & (best.days <= 100)].copy()
    a = best[(best.days >= 350) & (best.days <= 380)].copy()
    q['derived'] = False
    add = []
    for _, r in a.iterrows():
        qq = q[(q.ticker == r.ticker) & (q.start >= r.start - pd.Timedelta(days=5)) & (q.end <= r.end + pd.Timedelta(days=5))]
        if len(qq) == 3 and not (qq.end > r.end - pd.Timedelta(days=20)).any():
            add.append(dict(ticker=r.ticker, tag=r.tag, start=qq.end.max() + pd.Timedelta(days=1), end=r.end,
                            days=(r.end - qq.end.max()).days, val=r.val - qq.val.sum(), filed=r.filed, form='derived FY-9M', derived=True))
    add = [x for x in add if x['val'] > 0]
    q = pd.concat([q, pd.DataFrame(add)], ignore_index=True)
    q = q.sort_values(['ticker', 'end', 'derived']).drop_duplicates(['ticker', 'end'], keep='first')
    # calendar quarter label from period end (fiscal quarters ending within +-20 days of a calendar quarter end)
    # calendar quarter = quarter containing the midpoint of the fiscal period (robust to 52/53-week calendars)
    q['cq'] = (q['start'] + (q['end'] - q['start']) / 2).dt.to_period('Q')
    return q[['ticker', 'cq', 'start', 'end', 'val', 'form', 'derived', 'tag', 'filed']]


# ----------------------------------------------------------------------------- USAspending
def load_usaspending():
    rows = []
    for p in ('4810', '4820'):
        for r in json.load(open(D + f'usaspending/psc{p}_quarterly.json'))['results']:
            fy, fq = int(r['time_period']['fiscal_year']), int(r['time_period']['quarter'])
            # federal FY q1 = Oct-Dec of previous calendar year
            cy, cq = (fy - 1, 4) if fq == 1 else (fy, fq - 1)
            rows.append(dict(psc=p, cq=pd.Period(f'{cy}Q{cq}', 'Q'), obligations=r['aggregated_amount']))
    return pd.DataFrame(rows)


# ----------------------------------------------------------------------------- EIA
EIA_WANT = {
    'PET.E_ERTRR0_XR0_NUS_C.M': 'Rotary rigs, oil+gas (count)',
    'PET.MCRFPUS2.M': 'Crude oil field production (kb/d)',
    'PET.MOPUEUS2.M': 'Refinery utilization (%)',
    'NG.N9070US2.M': 'Dry gas production (MMcf)',
    'NG.N9133US2.M': 'LNG exports (MMcf)',
}


def load_eia():
    out = {}
    import zipfile
    want = dict(EIA_WANT)
    for z in ('PET', 'NG'):
        with zipfile.ZipFile(D + f'eia/bulk/{z}.zip') as zf:
            name = zf.namelist()[0]
            with zf.open(name) as fh:
                for line in fh:
                    if b'"f":"M"' not in line and b'"f": "M"' not in line:
                        continue
                    try:
                        dd = json.loads(line)
                    except Exception:
                        continue
                    sid = dd.get('series_id', '')
                    nm = dd.get('name', '')
                    if sid in want and 'data' in dd:
                        s = pd.Series({pd.Timestamp(k[:4] + '-' + k[4:6] + '-01'): v for k, v in dd['data'] if v is not None}, dtype=float).sort_index()
                        out[want.pop(sid)] = s
    return out


# ----------------------------------------------------------------------------- projects / expansions
P = D + 'projects/'
C30_PRIVATE_WANT = {  # column label in privsatime.xlsx -> driver label (private, SAAR $M)
    'Data center': 'Data center',
    'Chemical': 'Chemical plants',
    'Computer/ electronic/ electrical': 'Computer/electronic/electrical plants (fabs)',
    'Food/beverage/ tobacco': 'Food/beverage plants',
    'Plastic/rubber': 'Plastic/rubber plants',
    'Transportation equipment': 'Transportation equipment plants',
    'Power (inc. Gas and Oil)': 'Power incl. gas & oil (private)',
    'Electric': 'Electric power (private)',
    'Manufacturing': 'Manufacturing (private)',
}


def _c30(file, want):
    x = pd.read_excel(P + 'c30/' + file, header=None)
    hdr = x.iloc[3].astype(str).str.replace('\n', ' ').str.replace('_x000D_', '').str.strip()
    rows = x.iloc[4:]
    dt = pd.to_datetime(rows[0].astype(str).str[:6], format='%b-%y', errors='coerce')
    out = {}
    for col, lab in want.items():
        idx = [i for i, h in enumerate(hdr) if h.rstrip('0123456789') == col]
        if not idx:
            print('C30 column missing', col)
            continue
        s = pd.Series(pd.to_numeric(rows[idx[0]], errors='coerce').values, index=dt)
        out[lab] = s[s.index.notna()].dropna().sort_index()
    return out


def load_c30_private():
    """Census C30 private construction put in place, monthly SAAR $M, Jan-1993 .. latest (p/r flags dropped)."""
    return _c30('privsatime.xlsx', C30_PRIVATE_WANT)


def _parse_inservice(v):
    """EIA in-service field: datetime, '2028', '2H2026', '1H2027' -> mid-period Timestamp."""
    if isinstance(v, pd.Timestamp):
        return v
    s = str(v).strip()
    m = re.match(r'^([12])H(\d{4})$', s)
    if m:
        return pd.Timestamp(f'{m.group(2)}-{"04" if m.group(1) == "1" else "10"}-01')
    m = re.match(r'^(\d{4})', s)
    return pd.Timestamp(f'{m.group(1)}-07-01') if m else pd.NaT


def load_lng_vintages():
    """EIA U.S. liquefaction capacity workbooks (one per quarter, 2018Q4..latest).
    Returns train-level rows from every vintage: vintage, project, train, bcfd, status, in_service."""
    rows = []
    for f in sorted(glob.glob(P + 'eia_lng/*.xlsx')):
        m = re.search(r'_(\d{4})_(?:(\d)Q|Q(\d))', f)
        vint = pd.Period(f'{m.group(1)}Q{m.group(2) or m.group(3)}', 'Q')
        x = pd.read_excel(f, sheet_name=1, header=None)
        hr = next(i for i in range(10) if str(x.iloc[i, 0]).strip() == 'Project name')
        cols = [str(c).lower() for c in x.iloc[hr]]
        ci_st = next(i for i, c in enumerate(cols) if 'status' in c)
        ci_dt = next(i for i, c in enumerate(cols) if 'in-service' in c or 'in service' in c)
        proj = None
        for i in range(hr + 2, len(x)):
            r = x.iloc[i]
            name = r[0]
            if isinstance(name, str) and name.strip().lower().startswith('note'):
                break
            if isinstance(name, str) and name.strip():
                proj = name.strip()
            cap = pd.to_numeric(r[2], errors='coerce')
            if pd.isna(cap) or proj is None or pd.isna(r[1]) or str(r[ci_st]).strip() in ('', 'nan'):
                continue
            rows.append(dict(vintage=vint, project=proj, train=str(r[1]), bcfd=float(cap),
                             status=str(r[ci_st]).strip(), in_service=_parse_inservice(r[ci_dt])))
    return pd.DataFrame(rows)


def lng_under_construction(v):
    """Quarterly Bcf/d not yet in commercial operation (under construction or commissioning) per EIA vintage."""
    st = v.status.str.lower()
    uc = v[~st.str.startswith('commercial') & ~st.str.startswith('operat')]
    s = uc.groupby('vintage').bcfd.sum()
    return s.reindex(pd.period_range(s.index.min(), s.index.max(), freq='Q'))


def load_gas_pipeline_projects():
    """EIA natural gas pipeline projects: historical 1996-2024 sheet + current tracker (2025+)."""
    f = P + 'www.eia.gov_naturalgas_pipelines_EIA-NaturalGasPipelineProjects.xlsx'
    out = []
    for sh in ('Historical Projects (1996-2024)', 'Natural Gas Pipeline Projects'):
        t = pd.read_excel(f, sh, header=1)
        t = t.rename(columns={'Cost (millions)': 'cost_m', 'Additional Capacity (MMcf/d)': 'cap_mmcfd',
                              'Completed Date': 'completed', 'Year In Service Date': 'yr_in_service'})
        t['sheet'] = sh
        out.append(t[['Project Name', 'Status', 'completed', 'yr_in_service', 'cost_m', 'Miles', 'cap_mmcfd',
                      'Project Type', 'sheet']])
    t = pd.concat(out, ignore_index=True)

    def money(v):  # '$13,000-$17,000' -> midpoint; '$18.9' -> 18.9
        if isinstance(v, (int, float)):
            return float(v)
        nums = [float(n.replace(',', '')) for n in re.findall(r'[\d,]*\.?\d+', str(v))]
        return float(np.mean(nums)) if nums else np.nan
    t['cost_m'] = t['cost_m'].map(money)
    for c in ('Miles', 'cap_mmcfd', 'yr_in_service'):
        t[c] = pd.to_numeric(t[c], errors='coerce')
    t['completed'] = pd.to_datetime(t['completed'], errors='coerce')
    return t.drop_duplicates(['Project Name', 'completed', 'yr_in_service'])


def pipeline_forward_series(t, window=12):
    """Monthly: nominal cost ($M) and miles of completed pipeline projects entering service in the NEXT
    `window` months (t+1..t+window). Valves are bought ahead of in-service, so this is a construction-
    activity proxy; it uses realised completion dates (not available in real time)."""
    c = t[t.Status.astype(str).str.startswith('Completed') & t.completed.notna()].copy()
    c['m'] = c.completed.dt.to_period('M').dt.to_timestamp()
    idx = pd.date_range('1996-01-01', c.m.max(), freq='MS')
    out = {}
    for col, lab in (('cost_m', 'Gas pipeline cost entering service next 12m ($M)'),
                     ('Miles', 'Gas pipeline miles entering service next 12m')):
        s = c.groupby('m')[col].sum().reindex(idx, fill_value=0.0)
        fwd = s[::-1].rolling(window).sum()[::-1].shift(-1)
        out[lab] = fwd.dropna()[:c.m.max() - pd.DateOffset(months=window)]
    return out


def load_wifia_closed():
    from htmltables import tables
    t = [x for x in tables(open(P + 'www.epa.gov_wifia_wifia-closed-loans', errors='ignore').read())
         if x['rows'] and x['rows'][0][:2] == ['Borrower', 'Project Name']][0]['rows']
    df = pd.DataFrame(t[1:], columns=t[0]).iloc[:, :5]
    df['close'] = pd.to_datetime(df['Close Date'], errors='coerce')

    def amt(s):
        m = re.search(r'([\d.,]+)\s*(billion|million)', str(s).lower())
        return float(m.group(1).replace(',', '')) * (1000 if m.group(2) == 'billion' else 1) if m else np.nan
    df['loan_m'] = df['Loan Amount'].map(amt)
    df['Borrower'] = df['Borrower'].str.replace(r'\s*\(pdf\).*$', '', regex=True)
    return df


def load_chips_awards():
    """CRS R49031 Table A-1 (final awards, commercial fabs) + GAO-26-107882 Table 4 (award by site)."""
    from htmltables import tables
    crs = tables(open(P + 'www.everycrsreport.com_files_2026-07-14_R49031_157331cbaf561ee49780ef5b60b2f38407b33cde.html',
                      errors='ignore').read())
    a1 = next(x for x in crs if (x['caption'] or x['heading']).startswith('Table A-1'))['rows']
    final = pd.DataFrame(a1[1:], columns=a1[0])
    final.columns = ['company', 'pmt_date', 'final_date', 'incentives_m']
    final = final[final.final_date.str.match(r'^[A-Z][a-z]+ \d')]
    final['final_date'] = pd.to_datetime(final.final_date, errors='coerce')
    final['pmt_date'] = pd.to_datetime(final.pmt_date, errors='coerce')
    final['incentives_m'] = pd.to_numeric(final.incentives_m.str.replace(r'[^\d.]', '', regex=True), errors='coerce')
    gao = tables(open(P + 'files.gao.gov_reports_GAO-26-107882_index.html', errors='ignore').read())
    t4 = next(x for x in gao if (x['caption'] or x['heading']).startswith('Table 4'))['rows']
    sites = pd.DataFrame([r for r in t4[1:] if len(r) == 3], columns=['project', 'amount', 'location'])
    sites['amount_m'] = pd.to_numeric(sites.amount.str.replace(r'[^\d]', '', regex=True), errors='coerce') / 1e6
    sites['state'] = sites.location.str.split(',').str[-1].str.strip()
    return final, sites[sites.amount_m.notna()]

# ----------------------------------------------------------------------------- data added 2026-11-18
def load_baker_weekly():
    """Baker Hughes weekly U.S. rotary rig count (all DrillFor classes, land+inland+offshore), 2013-01 .. latest.
    Newer workbook overrides older ones where they overlap. Index = US publish date (Friday)."""
    parts = []
    for f in sorted(glob.glob(D + 'baker_hughes/NA_Rig_Count_*.xlsx')):
        x = pd.read_excel(f, sheet_name='NAM Weekly', header=10)
        x = x[x['Country'] == 'UNITED STATES']
        w = x.groupby(pd.to_datetime(x['US_PublishDate']))['Rig Count Value'].sum()
        parts.append(w)
    w = pd.concat(parts)
    return w[~w.index.duplicated(keep='last')].sort_index().astype(float)


def baker_monthly(w):
    """Calendar-month mean of weekly counts. A month is kept only when the weekly data cover it to within 6 days of
    month end (so the in-progress month is dropped)."""
    m = w.resample('MS').mean()
    last = w.index.max()
    ends = m.index + pd.offsets.MonthEnd(0)
    return m[ends <= last + pd.Timedelta(days=6)]


def rigs_spliced(eia_rigs, w):
    """EIA monthly rigs (4/5-week averages) before 2013, Baker calendar-month mean from 2013-01.
    Returns (series, overlap_stats)."""
    bm = baker_monthly(w)
    ov = pd.concat([eia_rigs, bm], axis=1, keys=['eia', 'baker']).dropna()
    st = dict(n=int(len(ov)), corr=float(ov.corr().iloc[0, 1]), mean_ratio=float((ov.baker / ov.eia).mean()),
              max_abs_pct_diff=float(((ov.baker / ov.eia - 1).abs()).max() * 100))
    out = pd.concat([eia_rigs[:'2012-12-01'], bm['2013-01-01':]])
    return out.sort_index(), st


def load_eia860m_planned():
    """EIA-860M planned generators, one row per generator per monthly workbook (vintage = file month, 2026)."""
    rows = []
    mon = {m: i + 1 for i, m in enumerate(['january', 'february', 'march', 'april', 'may', 'june', 'july', 'august', 'september',
                                           'october', 'november', 'december'])}
    for f in sorted(glob.glob(D + 'eia/eia860m_files/*_generator20*.xlsx')):
        b = os.path.basename(f)
        m = re.match(r'([a-z]+)_generator(\d{4})', b)
        if not m or m.group(1) not in mon:
            continue
        vint = pd.Timestamp(int(m.group(2)), mon[m.group(1)], 1)
        x = pd.read_excel(f, 'Planned', header=2)
        x = x[x['Plant State'].notna() & x['Nameplate Capacity (MW)'].notna()] if 'Plant State' in x else x
        x['vintage'] = vint
        rows.append(x[['vintage', 'Plant State', 'Nameplate Capacity (MW)', 'Technology', 'Planned Operation Year',
                       'Planned Operation Month', 'Status']])
    df = pd.concat(rows, ignore_index=True)
    df.columns = ['vintage', 'state', 'mw', 'tech', 'plan_year', 'plan_month', 'status']
    df['mw'] = pd.to_numeric(df.mw, errors='coerce')
    df['plan_year'] = pd.to_numeric(df.plan_year, errors='coerce')
    df['stage'] = df.status.astype(str).str.extract(r'^\((\w+)\)')[0]
    df['gas'] = df.tech.astype(str).str.startswith('Natural Gas')
    return df


FIPS = {'01': 'AL', '02': 'AK', '04': 'AZ', '05': 'AR', '06': 'CA', '08': 'CO', '09': 'CT', '10': 'DE', '11': 'DC', '12': 'FL',
        '13': 'GA', '15': 'HI', '16': 'ID', '17': 'IL', '18': 'IN', '19': 'IA', '20': 'KS', '21': 'KY', '22': 'LA', '23': 'ME',
        '24': 'MD', '25': 'MA', '26': 'MI', '27': 'MN', '28': 'MS', '29': 'MO', '30': 'MT', '31': 'NE', '32': 'NV', '33': 'NH',
        '34': 'NJ', '35': 'NM', '36': 'NY', '37': 'NC', '38': 'ND', '39': 'OH', '40': 'OK', '41': 'OR', '42': 'PA', '44': 'RI',
        '45': 'SC', '46': 'SD', '47': 'TN', '48': 'TX', '49': 'UT', '50': 'VT', '51': 'VA', '53': 'WA', '54': 'WV', '55': 'WI', '56': 'WY'}


def load_cbp_valve():
    """County Business Patterns, NAICS 33291 (metal valve mfg) and 6-digit parts: establishments, employment, payroll by
    state and year (2022, 2023 files). emp is noise-infused by Census; est is exact."""
    import zipfile
    out = []
    for f in sorted(glob.glob(D + 'cbp/cbp*co.zip')):
        yr = 2000 + int(re.search(r'cbp(\d\d)co', f).group(1))
        z = zipfile.ZipFile(f)
        c = pd.read_csv(z.open(z.namelist()[0]), dtype=str)
        c = c[c.naics.str.startswith('33291')].copy()
        for k in ('emp', 'ap', 'est'):
            c[k] = pd.to_numeric(c[k], errors='coerce')
        c['state'] = c.fipstate.map(FIPS)
        c['naics'] = c.naics.str.replace('/', '')
        c['year'] = yr
        out.append(c[['year', 'state', 'fipscty', 'naics', 'est', 'emp', 'ap']])
    return pd.concat(out, ignore_index=True)


def load_sam_valve():
    """SAM.gov contract opportunities with product/service code 4810 or 4820 (valves). The extract holds mostly notices that
    are still active or recent, so months before 2026 are survivor-biased and are not used as a time series."""
    s = pd.read_csv(D + 'sam/ContractOpportunitiesFullCSV.csv', encoding='latin1', low_memory=False,
                    usecols=['PostedDate', 'Type', 'ClassificationCode', 'Department/Ind.Agency', 'SetASide', 'ResponseDeadLine',
                             'Award$', 'Title'])
    s['ClassificationCode'] = s.ClassificationCode.astype(str).str.strip()
    v = s[s.ClassificationCode.isin(['4810', '4820'])].copy()
    v['posted'] = pd.to_datetime(v.PostedDate.str[:10], errors='coerce')
    v['agency'] = v['Department/Ind.Agency']
    v['award_usd'] = pd.to_numeric(v['Award$'], errors='coerce')
    return v.drop(columns=['PostedDate', 'Department/Ind.Agency', 'Award$']), int(len(s))


def load_permits():
    """Federal Permitting Dashboard (FAST-41 and other major projects): one row per project."""
    p = pd.read_csv(D + 'permits/permitting_dashboard_full.csv', low_memory=False,
                    usecols=['Project ID', 'Project', 'Project Sector', 'Project Status', 'Project Location State',
                             'Total Estimated Project Cost', 'Project Original Completion Date', 'Project Sponsor'])
    p = p.drop_duplicates('Project ID')
    p['cost_m'] = pd.to_numeric(p['Total Estimated Project Cost'].astype(str).str.replace(r'[^\d.]', '', regex=True), errors='coerce') / 1e6
    p['completion'] = pd.to_datetime(p['Project Original Completion Date'], errors='coerce')
    return p.rename(columns={'Project Sector': 'sector', 'Project Status': 'status', 'Project Location State': 'state',
                             'Project Sponsor': 'sponsor', 'Project': 'name'}).drop(columns=['Total Estimated Project Cost', 'Project Original Completion Date'])


def monthly_complete(s, min_days_before_end=3):
    """Daily series -> calendar-month mean, dropping a final month that is still in progress (guide section 4.4)."""
    if s.empty:
        return s
    m = s.resample('MS').mean()
    last_end = s.index.max()
    month_end = m.index[-1] + pd.offsets.MonthEnd(0)
    if last_end < month_end - pd.Timedelta(days=min_days_before_end):
        m = m.iloc[:-1]
    return m


if __name__ == '__main__':
    fred = load_fred()
    print('FRED series', len(fred))
    aies = load_aies(); aies.to_csv(O + 'domestic_shipments_aies.csv', index=False); print(aies.groupby('NAICS').year.agg(['min', 'max']))
    asm = load_asm_products(); asm.to_csv(O + 'domestic_products_asm_2002_2016.csv', index=False)
    ecp = load_econ_census_products(); ecp.to_csv(O + 'domestic_products_econcensus_2017_2022.csv', index=False); print(ecp)
    sec = load_sec_quarterly(); sec.to_csv(O + 'sec_quarterly_revenue.csv', index=False); print(sec.groupby('ticker').cq.agg(['min', 'max', 'count']))
    us = load_usaspending(); us.to_csv(O + 'federal_valve_obligations_quarterly.csv', index=False)
    eia = load_eia(); print({k: (v.index.min(), v.index.max()) for k, v in eia.items()})
```

## stock_vs_order.py

```python
"""Part 3 of CAUSAL_TEST_PLAN.md: stock vs engineered valves, tariff stock effects, quarterly causal timelines.

Writes out/stock_order/*.csv and stock_order_data.json.  Run: .venv/bin/python valve_eda/stock_vs_order.py (~20 s)
"""
import json
import os
import warnings

import numpy as np
import pandas as pd
import statsmodels.api as sm
from statsmodels.stats.multitest import multipletests

import chapter_lib as cl
import prep

warnings.filterwarnings('ignore')
OUT = prep.O + 'stock_order/'
os.makedirs(OUT, exist_ok=True)
F = prep.load_fred()
EIA = prep.load_eia()
R = {}

# ----------------------------------------------------------------------------- classification of HS10 lines
t = pd.read_csv(prep.O + 'trade_hs10_monthly.csv', dtype={'hs10': str}, parse_dates=['date'])
imp = t[t.flow == 'imports'].copy()
base = imp[(imp.date >= '2019-01-01') & (imp.date < '2025-01-01')].groupby('hs10').agg(v=('value', 'sum'), q=('qty', 'sum'), unit=('unit', 'first'),
                                                                                    desc=('desc', 'first'), category=('category', 'first'))
base['uv'] = base.v / base.q
ACT = r'ACTUATOR|PNEUMATIC ACTUATORS|HYDRAULIC ACTUATORS'
HAND_IS = r'(IRON|STEEL|STL)'
TYPES = r'(GATE|GLOBE|BUTTERFLY|BALL)'


def klass(r):
    if r.category == 'Parts' or r.unit != 'NO':
        return 'Parts'
    d = str(r.desc).upper()
    if pd.Series(d).str.contains(ACT).iloc[0] and r.category == 'Control & regulating':
        return 'Engineered/project'
    if pd.Series(d).str.contains(TYPES).iloc[0] and pd.Series(d).str.contains(HAND_IS).iloc[0] and r.uv >= 50:
        return 'Engineered/project'
    return 'Stock'


base['group'] = base.apply(klass, axis=1)
base.to_csv(OUT + 'hs10_stock_engineered_classes.csv')
imp = imp.join(base.group, on='hs10')
iz = F['IZ33291'].asfreq('MS').interpolate(limit=2)  # BLS skipped Oct 2025 (federal shutdown): log-linear-ish fill of single gaps
imp['real'] = imp.value / imp.date.map(iz) * 100
comp = imp[imp.date.dt.year.between(2019, 2024)].groupby('group').value.sum()
R['composition_2019_24_value_share'] = (comp / comp.sum()).round(4).to_dict()
R['classes'] = {g: base[base.group == g].desc.tolist() for g in ('Engineered/project',)}
print('composition', R['composition_2019_24_value_share'])

mon = imp.groupby(['group', 'date']).agg(real=('real', 'sum'), value=('value', 'sum'), duty=('duty', 'sum'), qty=('qty', 'sum')).reset_index()
# real value per category within stock group (for end-use strata)
mcat = imp[imp.group != 'Parts'].groupby(['group', 'category', 'date']).real.sum()


def q4(s):
    """monthly -> quarterly sum (complete quarters only)."""
    s = s.asfreq('MS')
    return s.resample('QS').sum(min_count=3)


def yoy4(q):
    s = q.rolling(4, min_periods=4).sum()
    return (np.log(s) - np.log(s.shift(4))) * 100


G = {g: q4(mon[mon.group == g].set_index('date').real) for g in ('Stock', 'Engineered/project', 'Parts')}
dutyq = {g: q4(mon[mon.group == g].set_index('date').duty) / q4(mon[mon.group == g].set_index('date').value) * 100 for g in G}
Q = pd.DataFrame({f'{g} real imports': s for g, s in G.items()} | {f'{g} duty rate %': s for g, s in dutyq.items()})
Q.to_csv(OUT + 'groups_quarterly.csv')

# ----------------------------------------------------------------------------- tariff stock effects
EVENTS = [('Sec 301 List 3 (10%) incl. 8481', '2018-09-24'), ('Sec 301 List 3 to 25%', '2019-05-10'), ('IEEPA China/fentanyl', '2025-02-04'),
          ('IEEPA reciprocal', '2025-04-05'), ('Sec 232 derivatives incl. 8481', '2025-08-18'), ('IEEPA struck down', '2026-02-20'),
          ('Sec 232 restructured, 25% full value', '2026-04-02')]
R['events'] = [dict(name=n, date=d) for n, d in EVENTS]


def detrended_q(s, start='2014-01-01', end='2024-12-31'):
    """log quarterly real imports minus a trend + quarter effects fitted on 2014-2017 and 2020Q3-2024Q4 (no tariff-episode quarters)."""
    ly = np.log(s.dropna()) * 100
    fit_mask = ((ly.index >= start) & (ly.index < '2018-01-01')) | ((ly.index >= '2021-01-01') & (ly.index <= end))
    tt = (ly.index.year - 2014) * 4 + ly.index.quarter
    X = pd.get_dummies(ly.index.quarter, prefix='q', drop_first=True, dtype=float).set_index(ly.index).assign(t=tt, const=1.0)
    m = sm.OLS(ly[fit_mask], X[fit_mask]).fit()
    return ly - m.predict(X)


dev = pd.DataFrame({g: detrended_q(s) for g, s in G.items()})
dev.to_csv(OUT + 'groups_deviation_from_trend.csv')
R['dev'] = {g: cl.ser(dev[g], 1) for g in dev}
R['duty'] = {g: cl.ser(dutyq[g], 2) for g in dutyq}
print(dev['2017-07-01':].round(1).to_string())
print(pd.DataFrame(dutyq)['2017-07-01':].round(2).to_string())

# ----------------------------------------------------------------------------- distributor / OEM inventories
INV_TAGS = ['InventoryNet', 'InventoryFinishedGoodsNetOfReserves', 'InventoryGross']


def inventory_q(tk):
    g = json.load(open(cl.facts_path(tk)))['facts']['us-gaap']
    for tag in INV_TAGS:
        u = g.get(tag, {}).get('units', {}).get('USD', [])
        rows = [dict(end=pd.Timestamp(x['end']), val=float(x['val']), filed=pd.Timestamp(x['filed'])) for x in u
                if 'start' not in x and str(x.get('form', '')).startswith('10')]
        if rows:
            d = pd.DataFrame(rows).sort_values('filed').groupby('end').val.last()
            d.index = d.index.to_period('Q')
            return d[~d.index.duplicated(keep='last')].sort_index()
    return pd.Series(dtype=float)


INV = {}
RAW = {}
for tk in ('DNOW', 'MRC'):
    RAW[tk] = pd.concat([inventory_q(tk).rename('inventory'), cl.sec_revenue(tk).rename('revenue')], axis=1)
# DNOW acquired MRC Global in 2025Q4: build a pro forma DNOW+MRC series (sum of both before the merger quarter, DNOW after)
pf = RAW['DNOW'].copy()
pre = pf.index < pd.Period('2025Q4', 'Q')
pf.loc[pre] = RAW['DNOW'].loc[pre].add(RAW['MRC'].reindex(pf.index[pre]))
pf = pf.dropna()
pf['days'] = pf.inventory / pf.revenue * 91.3
pf.index = pf.index.astype(str)
INV['DNOW+MRC (pro forma)'] = pf
pf.to_csv(OUT + 'inventory_DNOW_MRC_proforma.csv')
for tk in ('CNM', 'WTS', 'MWA', 'FLS'):
    try:
        inv, rev = inventory_q(tk), cl.sec_revenue(tk)
    except FileNotFoundError:
        continue
    df = pd.concat([inv.rename('inventory'), rev.rename('revenue')], axis=1).dropna()
    df['days'] = df.inventory / df.revenue * 91.3
    df.index = df.index.astype(str)
    INV[tk] = df
    df.to_csv(OUT + f'inventory_{tk}.csv')
R['inventory'] = {tk: dict(q=list(d.index), days=[round(float(x), 1) for x in d.days], inv=[round(float(x) / 1e6, 1) for x in d.inventory])
                  for tk, d in INV.items()}
INVY = {}
for tk, d in INV.items():
    ix = pd.PeriodIndex(d.index, freq='Q')
    dd = pd.Series(d.days.values, index=ix)
    inv = pd.Series(d.inventory.values, index=ix)
    INVY[tk] = pd.DataFrame({'days': dd, 'days_vs_yr_ago': dd - dd.shift(4).where(ix.to_timestamp().shift(-4, 'QS').isin(ix.to_timestamp()) | True),
                             'inventory_yoy_pct': (inv / inv.shift(4) - 1) * 100})
    INVY[tk].index = INVY[tk].index.astype(str)
    INVY[tk].to_csv(OUT + f'inventory_yoy_{tk.split()[0].replace("+", "_")}.csv')
    print(tk); print(INVY[tk].loc[[i for i in INVY[tk].index if '2017Q3' <= i <= '2019Q4' or i >= '2024Q3']].round(1).T.to_string())
R['inventory_yoy'] = {tk: dict(q=list(d.index), days_vs_yr_ago=[None if pd.isna(x) else round(float(x), 1) for x in d.days_vs_yr_ago],
                               inv_yoy=[None if pd.isna(x) else round(float(x), 1) for x in d.inventory_yoy_pct]) for tk, d in INVY.items()}

# ----------------------------------------------------------------------------- causal-timeline tests (quarterly yoy, HAC 4)
qm = lambda s: s.resample('QS').mean()
rigs, _ = prep.rigs_spliced(EIA['Rotary rigs, oil+gas (count)'], prep.load_baker_weekly())
lng = prep.lng_under_construction(prep.load_lng_vintages()).to_timestamp()
pdv = pd.read_csv(prep.O + 'projects_monthly_drivers.csv', index_col=0, parse_dates=True)
pipe_miles_q = qm(pdv['Gas pipeline miles entering service next 12m'])
fls_rpo = cl.sec_rpo('FLS').to_timestamp() if len(cl.sec_rpo('FLS')) else pd.Series(dtype=float)


def yoy_level(q):  # for stock-like drivers measured as levels (quarterly mean): log change vs 4 quarters back
    return (np.log(q.where(q > 0)) - np.log(q.where(q > 0).shift(4))) * 100


DRV = {  # name -> (quarterly series transformed to yoy, kind)
    'WTI oil price': yoy_level(qm(F['DCOILWTICO'])), 'Rig count': yoy_level(qm(rigs)), 'Industrial production': yoy_level(qm(F['INDPRO'])),
    'Manufacturing output': yoy_level(qm(F['IPMAN'])), 'Total construction': yoy_level(qm(F['TTLCONS'])), 'Housing starts': yoy_level(qm(F['HOUST'])),
    'Chemical utilization (pts, 4q diff)': qm(F['CAPUTLG325S']).diff(4), 'Manufacturing construction': yoy_level(qm(F['TLMFGCONS'])),
    'Power construction': yoy_level(qm(F['PBPWRCONS'])), 'Public water & sewer construction': yoy_level(qm(F['PBWSCONS'])),
    'Office construction incl. data centers': yoy_level(qm(F['TLOFCONS'])), 'LNG capacity under construction': lng.diff(4),
    'Gas pipeline miles (in-service next 12m)': yoy_level(pipe_miles_q + 1), 'Flowserve backlog (RPO)': yoy_level(fls_rpo),
}
stock_cat = {c: q4(mcat.loc['Stock', c]) for c in mcat.loc['Stock'].index.get_level_values(0).unique()}
eng_cat = {c: q4(mcat.loc['Engineered/project', c]) for c in mcat.loc['Engineered/project'].index.get_level_values(0).unique()}
TGT = {'Stock valves (all)': yoy4(G['Stock']), 'Engineered/project valves (all)': yoy4(G['Engineered/project']),
       'Domestic valve output (IPG3329S)': yoy_level(qm(F['IPG3329S']))}
for c, s in stock_cat.items():
    TGT[f'Stock: {c}'] = yoy4(s)
for c, s in eng_cat.items():
    TGT[f'Engineered: {c}'] = yoy4(s)
for tk, d in INV.items():
    rv = pd.Series(d.revenue.values, index=pd.PeriodIndex(d.index, freq='Q').to_timestamp())
    TGT[f'{tk.split()[0]} revenue'] = yoy4(rv)

# pre-set timelines: which drivers apply to which target family, and the lag window (quarters; positive = driver leads)
ACT_STOCK = ['WTI oil price', 'Rig count', 'Industrial production', 'Manufacturing output', 'Total construction', 'Chemical utilization (pts, 4q diff)']
PLAN = []
for tg in TGT:
    eng = tg.startswith('Engineered') or tg in ('FLS revenue', 'Domestic valve output (IPG3329S)')
    for dn in DRV:
        if dn == 'Housing starts':
            lags = range(2, 7)
        elif dn in ('LNG capacity under construction', 'Gas pipeline miles (in-service next 12m)', 'Flowserve backlog (RPO)'):
            lags = range(2, 7) if dn != 'Gas pipeline miles (in-service next 12m)' else range(-8, -3)  # construction year = in-service - 4..8 q
        elif dn in ('Manufacturing construction', 'Power construction', 'Public water & sewer construction', 'Office construction incl. data centers'):
            lags = range(-4, 5)
        else:
            lags = range(0, 3)
        if dn == 'Flowserve backlog (RPO)' and not eng:
            continue
        PLAN.append((tg, dn, list(lags)))


def hac_r(y, x, lag, start):
    z = pd.concat([y, x.shift(lag)], axis=1).dropna()
    z = z[z.index >= start]
    if len(z) < 12:
        return np.nan, np.nan, len(z)
    zz = (z - z.mean()) / z.std()
    m = sm.OLS(zz.iloc[:, 0], sm.add_constant(zz.iloc[:, 1])).fit(cov_type='HAC', cov_kwds={'maxlags': 4})
    return float(np.corrcoef(z.iloc[:, 0], z.iloc[:, 1])[0, 1]), float(m.pvalues.iloc[1]), len(z)


rows = []
for tg, dn, lags in PLAN:
    for lag in lags:
        for win, st in (('full', '2014-01-01'), ('recent', '2021-07-01')):
            r, p, n = hac_r(TGT[tg], DRV[dn], lag, st)
            rows.append(dict(target=tg, driver=dn, lag_q=lag, window=win, r=r, p=p, n=n))
T = pd.DataFrame(rows).dropna(subset=['p'])
for w in ('full', 'recent'):
    k = T.window == w
    T.loc[k, 'q'] = multipletests(T.loc[k, 'p'], method='fdr_bh')[1]
T.to_csv(OUT + 'timeline_tests_all.csv', index=False)
# per target-driver: best lag in recent window, and its full-window counterpart at the same lag
rec = T[T.window == 'recent']
best = rec.loc[rec.groupby(['target', 'driver']).p.idxmin()]
full = T[T.window == 'full'].set_index(['target', 'driver', 'lag_q'])
best['r_full'] = [full.r.get((a, b, c), np.nan) for a, b, c in zip(best.target, best.driver, best.lag_q)]
best['q_full'] = [full.q.get((a, b, c), np.nan) for a, b, c in zip(best.target, best.driver, best.lag_q)]
best['grade'] = np.where((best.q < 0.05) & (best.q_full < 0.05) & (np.sign(best.r) == np.sign(best.r_full)), 'Established (recent + full)',
                         np.where(best.q < 0.05, 'Recent only', np.where((best.q_full < 0.05) & (np.sign(best.r) == np.sign(best.r_full)), 'Full only, same sign recent', 'Not established')))
# --- deviation D5 (post-hoc, logged): specificity. The pre-set correlation passes >100 links, many with implausible signs, because
# every quarterly yoy series shares one business cycle. A driver counts as SPECIFIC only if it also explains the target's growth
# relative to all valve imports (imports targets) and net of industrial-production growth (partial correlation), same lag, BH q < 0.05.
agg = yoy4(G['Stock'] + G['Engineered/project'])
ipy = DRV['Industrial production']


def partial_hac(y, x, lag, ctrl, start):
    z = pd.concat([y, x.shift(lag), ctrl], axis=1).dropna()
    z = z[z.index >= start]
    if len(z) < 12:
        return np.nan, np.nan
    z = (z - z.mean()) / z.std()
    m = sm.OLS(z.iloc[:, 0], sm.add_constant(z.iloc[:, 1:])).fit(cov_type='HAC', cov_kwds={'maxlags': 4})
    return float(m.params.iloc[1]), float(m.pvalues.iloc[1])


sp = []
for _, r in best.iterrows():
    y = TGT[r.target]
    if r.target.startswith(('Stock:', 'Engineered:')):
        y = y - agg
    if r.driver in ('Industrial production', 'Manufacturing output'):
        ctrl = pd.Series(0.0, index=y.index) * np.nan
        b, p = hac_r(y, DRV[r.driver], r.lag_q, '2021-07-01')[:2]
        bf, pf_ = hac_r(y, DRV[r.driver], r.lag_q, '2014-01-01')[:2]
    else:
        b, p = partial_hac(y, DRV[r.driver], r.lag_q, ipy, '2021-07-01')
        bf, pf_ = partial_hac(y, DRV[r.driver], r.lag_q, ipy, '2014-01-01')
    sp.append((b, p, bf, pf_))
best[['spec_b', 'spec_p', 'spec_b_full', 'spec_p_full']] = sp
ok = best.spec_p.notna()
best.loc[ok, 'spec_q'] = multipletests(best.loc[ok, 'spec_p'], method='fdr_bh')[1]
okf = best.spec_p_full.notna()
best.loc[okf, 'spec_q_full'] = multipletests(best.loc[okf, 'spec_p_full'], method='fdr_bh')[1]
best['specific'] = (best.grade == 'Established (recent + full)') & (best.spec_q < 0.05) & (np.sign(best.spec_b) == np.sign(best.r)) & \
                   (np.sign(best.spec_b_full) == np.sign(best.r))
best = best.sort_values(['specific', 'grade', 'q'], ascending=[False, True, True])
best.to_csv(OUT + 'timeline_best.csv', index=False)
print(best.grade.value_counts().to_string(), '\nspecific:', int(best.specific.sum()))
print(best[best.specific][['target', 'driver', 'lag_q', 'r', 'q', 'n', 'r_full', 'spec_b', 'spec_q', 'spec_b_full']].round(3).to_string())
R['timeline'] = json.loads(best.to_json(orient='records'))

# ----------------------------------------------------------------------------- surge check 2021 -> latest (4-quarter sums / means)
def growth(q, mean=False):
    q = q.dropna()
    a = q['2021-01-01':'2021-12-31']
    b = q.iloc[-4:]
    return float((b.mean() / a.mean() - 1) * 100), f"{b.index[-1].year}Q{b.index[-1].quarter}"


S = {f'{g} real imports': growth(G[g]) for g in G}
S['Domestic valve output (IPG3329S)'] = growth(qm(F['IPG3329S']))
S['Valve PPI (PCU332911332911)'] = growth(qm(F['PCU332911332911']))
for tk, d in INV.items():
    ix = pd.PeriodIndex(d.index, freq='Q').to_timestamp()
    S[f'{tk} inventory'] = growth(pd.Series(d.inventory.values, index=ix))
    S[f'{tk} revenue'] = growth(pd.Series(d.revenue.values, index=ix))
if len(fls_rpo):
    S['Flowserve backlog (RPO)'] = growth(fls_rpo)
R['surge'] = {k: dict(pct=round(v[0], 1), last=v[1]) for k, v in S.items()}
print(pd.DataFrame(R['surge']).T.to_string())


def clean(o):
    if isinstance(o, dict):
        return {str(k): clean(v) for k, v in o.items()}
    if isinstance(o, (list, tuple)):
        return [clean(v) for v in o]
    if isinstance(o, (float, np.floating)):
        return None if not np.isfinite(o) else float(o)
    if isinstance(o, np.integer):
        return int(o)
    if isinstance(o, np.bool_):
        return bool(o)
    return o


json.dump(clean(R), open(OUT + 'stock_order_data.json', 'w'), indent=1)

# ----------------------------------------------------------------------------- deviation D6 (post-hoc, logged): calibrated p-values
# HAC on ~21 overlapping yoy quarters is anti-conservative and the best lag is selected from a window. Calibrate each target-driver
# pair against 1000 phase-randomised surrogates of the driver's yoy series (same autocorrelation, no link), applying the identical
# best-lag search in the recent window and the same-lag check in the full window.
RNG = np.random.default_rng(7)


def surrogate(x):
    v = x.values - x.values.mean()
    f = np.fft.rfft(v)
    ph = RNG.uniform(0, 2 * np.pi, len(f)); ph[0] = 0
    if len(v) % 2 == 0:
        ph[-1] = 0
    return pd.Series(np.fft.irfft(np.abs(f) * np.exp(1j * ph), n=len(v)) + x.values.mean(), index=x.index)


QIX = pd.date_range('2008-01-01', '2026-12-01', freq='QS')


def corr_cols(Y, X):
    """row-wise-free correlation of vector Y (n,) with each column of X (n, k), ignoring NaN rows per column."""
    m = ~np.isnan(X) & ~np.isnan(Y)[:, None]
    n = m.sum(0)
    Ym = np.where(m, Y[:, None], 0.0); Xm = np.where(m, X, 0.0)
    my, mx = Ym.sum(0) / np.maximum(n, 1), Xm.sum(0) / np.maximum(n, 1)
    dy, dx = np.where(m, Y[:, None] - my, 0), np.where(m, X - mx, 0)
    r = (dy * dx).sum(0) / np.sqrt((dy ** 2).sum(0) * (dx ** 2).sum(0))
    return np.where(n >= 12, r, np.nan)


def shifted(xv, L):
    out = np.full_like(xv, np.nan)
    if L >= 0:
        out[L:] = xv[:len(xv) - L]
    else:
        out[:L] = xv[-L:]
    return out


rec_mask = QIX >= '2021-07-01'
full_mask = QIX >= '2014-01-01'
NS = int(os.environ.get("NSUR", 1000))
lagmap = {(tg, dn): lags for tg, dn, lags in PLAN}
cal = []
for _, r in best.iterrows():
    y = TGT[r.target].reindex(QIX).values
    x = DRV[r.driver].dropna()
    lags = lagmap[(r.target, r.driver)]
    # surrogates on the driver's own support, then placed on the common index; column 0 = observed
    XS = np.full((len(QIX), NS + 1), np.nan)
    pos = QIX.get_indexer(x.index)
    ok = pos >= 0
    XS[pos[ok], 0] = x.values[ok]
    for k in range(1, NS + 1):
        XS[pos[ok], k] = surrogate(x).values[ok]
    best_abs = np.zeros(NS + 1); best_r_ = np.zeros(NS + 1); best_L = np.zeros(NS + 1, dtype=int)
    yr = np.where(rec_mask, y, np.nan)
    for L in lags:
        XL = np.apply_along_axis(shifted, 0, XS, L)
        rr = corr_cols(yr, XL)
        upd = np.nan_to_num(np.abs(rr)) > best_abs
        best_abs[upd], best_r_[upd], best_L[upd] = np.abs(rr[upd]), rr[upd], L
    yf = np.where(full_mask, y, np.nan)
    rf = np.array([corr_cols(yf, shifted(XS[:, k], best_L[k])[:, None])[0] for k in range(NS + 1)])
    obs_abs, obs_rf = best_abs[0], rf[0]
    ge = best_abs[1:] >= obs_abs
    joint = ge & (np.sign(rf[1:]) == np.sign(best_r_[1:])) & (np.abs(rf[1:]) >= abs(obs_rf))
    cal.append(((ge.sum() + 1) / (NS + 1), (joint.sum() + 1) / (NS + 1)))
best[['emp_p_recent', 'emp_p_joint']] = cal
best['emp_q_joint'] = multipletests(best.emp_p_joint, method='fdr_bh')[1]
best['calibrated'] = best.specific & (best.emp_q_joint < 0.05)
best = best.sort_values(['calibrated', 'emp_p_joint'], ascending=[False, True])
best.to_csv(OUT + 'timeline_best.csv', index=False)
R['timeline'] = clean(json.loads(best.to_json(orient='records')))
json.dump(clean(R), open(OUT + 'stock_order_data.json', 'w'), indent=1)
pd.set_option('display.width', 250)
print('calibrated:', int(best.calibrated.sum()), 'of', len(best), '| emp_p_joint<0.05:', int((best.emp_p_joint < 0.05).sum()))
print(best.head(40)[['target', 'driver', 'lag_q', 'r', 'r_full', 'spec_b', 'specific', 'emp_p_recent', 'emp_p_joint', 'emp_q_joint', 'calibrated']].round(3).to_string())
```

