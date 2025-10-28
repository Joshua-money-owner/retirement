<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>은퇴/연금 계산기 (모바일)</title>
<style>
  :root { --radius:14px; --gap:12px; --shadow:0 6px 18px rgba(0,0,0,.08); }
  * { box-sizing: border-box; }
  body { margin:0; font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif; background:#f7f7fb; color:#111; }
  header { position:sticky; top:0; background:#fff; padding:16px; box-shadow:0 1px 0 rgba(0,0,0,.06); z-index:5;}
  header h1 { margin:0; font-size:18px; }
  .tabs { display:flex; gap:8px; margin-top:8px; flex-wrap:wrap; }
  .tab-btn { flex:1 1 auto; padding:10px 12px; border:1px solid #e6e6ef; border-radius:999px; background:#fff; font-size:13px; }
  .tab-btn.active { background:#111; color:#fff; border-color:#111; }
  main { padding:16px; max-width:900px; margin:0 auto; }
  section { display:none; }
  section.active { display:block; }
  .card { background:#fff; border:1px solid #eee; border-radius:var(--radius); box-shadow:var(--shadow); padding:16px; margin:0 0 16px; }
  .row { display:grid; grid-template-columns: 1fr; gap:var(--gap); margin:12px 0; }
  @media (min-width:720px){ .row.grid-2{ grid-template-columns:1fr 1fr; } }
  label { font-size:13px; color:#333; }
  input[type="number"] , input[type="text"], select {
    width:100%; padding:12px; border:1px solid #ddd; border-radius:10px; background:#fcfcff; font-size:16px;
  }
  .help { font-size:12px; color:#666; }
  .switch { display:flex; align-items:center; gap:8px; font-size:13px; }
  .btn { display:inline-block; padding:12px 16px; background:#111; color:#fff; border:none; border-radius:12px; font-weight:600; }
  .btn.secondary { background:#444; }
  .kpi { display:flex; align-items:baseline; justify-content:space-between; padding:12px 0; border-bottom:1px dashed #eee; }
  .kpi:last-child { border-bottom:0; }
  .kpi .label { color:#666; font-size:13px; }
  .kpi .value { font-size:20px; font-weight:700; }
  .muted { color:#666; font-size:12px; }
  .pill { display:inline-block; padding:6px 10px; font-size:12px; border:1px solid #ddd; border-radius:999px; background:#fff; margin-right:6px; }
  .footer { text-align:center; color:#888; font-size:12px; padding:24px; }
</style>
</head>
<body>
<header>
  <h1>정밀 진단 · 은퇴/연금 계산기</h1>
  <div class="tabs">
    <button class="tab-btn active" data-tab="need-corpus">① 월연금→필요자금</button>
    <button class="tab-btn" data-tab="save-monthly">② 목표자금→월 적립액</button>
    <button class="tab-btn" data-tab="need-years">③ 목표자금→필요기간</button>
    <button class="tab-btn" data-tab="lumpsum-fv">④ 월저축→목돈</button>
    <button class="tab-btn" data-tab="payout">⑤ 보유자금→연금/기간</button>
    <button class="tab-btn" data-tab="settings">⋯ 설정</button>
  </div>
</header>

<main>

  <!-- 공통 가정/설정 -->
  <section id="settings" class="card">
    <h3>공통 설정</h3>
    <div class="row grid-2">
      <div>
        <label>현재 나이</label>
        <input id="ageNow" type="number" value="45" min="0" max="100" />
      </div>
      <div>
        <label>은퇴(연금개시) 나이</label>
        <input id="ageRetire" type="number" value="60" min="0" max="100" />
      </div>
    </div>
    <div class="row grid-2">
      <div>
        <label>적립기 수익률(연, 명목)</label>
        <input id="accReturn" type="number" value="6" step="0.1" />
        <div class="help">예: 6 → 연 6%</div>
      </div>
      <div>
        <label>인출기 수익률(연, 명목)</label>
        <input id="decReturn" type="number" value="4" step="0.1" />
      </div>
    </div>
    <div class="row grid-2">
      <div>
        <label>물가상승률(연)</label>
        <input id="inflation" type="number" value="2.0" step="0.1" />
      </div>
      <div class="switch">
        <input id="useReal" type="checkbox" />
        <label for="useReal">실질(물가 차감) 금리로 계산</label>
      </div>
    </div>
    <div class="muted">※ 실질금리 = (1+명목)/(1+물가) − 1, 계산은 월 단위 복리로 수행됩니다.</div>
  </section>

  <!-- ① 목표 월연금 → 은퇴시점 필요자금 -->
  <section id="need-corpus" class="card active">
    <h3>① 목표 월연금 → 필요자금</h3>
    <div class="row grid-2">
      <div>
        <label>목표 월 연금액 (만 원)</label>
        <input id="targetPmt" type="number" value="500" />
      </div>
      <div>
        <label>연금 수령 기간 (년)</label>
        <input id="payoutYears" type="number" value="30" />
      </div>
    </div>
    <div class="row">
      <button class="btn" onclick="calcNeedCorpus()">필요자금 계산</button>
    </div>
    <div id="needCorpusOut" class="row"></div>
  </section>

  <!-- ② 목표자금 → 월 적립액 -->
  <section id="save-monthly" class="card">
    <h3>② 목표자금 → 월 적립액</h3>
    <div class="row grid-2">
      <div>
        <label>은퇴시점 목표자금 (만 원)</label>
        <input id="goalFV" type="number" value="20000" />
      </div>
      <div>
        <label>현재 보유자금 (만 원)</label>
        <input id="presentPV" type="number" value="3000" />
      </div>
    </div>
    <div class="row">
      <button class="btn" onclick="calcMonthlySaving()">월 적립액 계산</button>
    </div>
    <div id="monthlySavingOut" class="row"></div>
  </section>

  <!-- ③ 목표자금 → 필요기간 -->
  <section id="need-years" class="card">
    <h3>③ 목표자금 → 필요기간</h3>
    <div class="row grid-2">
      <div>
        <label>월 저축액 (만 원)</label>
        <input id="givenPMT" type="number" value="100" />
      </div>
      <div>
        <label>현재 보유자금 (만 원)</label>
        <input id="givenPV" type="number" value="3000" />
      </div>
    </div>
    <div class="row">
      <label>은퇴시점 목표자금 (만 원)</label>
      <input id="givenFV" type="number" value="20000" />
    </div>
    <div class="row">
      <button class="btn" onclick="calcNeededYears()">필요기간 계산</button>
    </div>
    <div id="neededYearsOut" class="row"></div>
  </section>

  <!-- ④ 월저축 → 은퇴시점 목돈 -->
  <section id="lumpsum-fv" class="card">
    <h3>④ 월저축 → 은퇴시점 목돈</h3>
    <div class="row grid-2">
      <div>
        <label>월 저축액 (만 원)</label>
        <input id="pmtFV" type="number" value="100" />
      </div>
      <div>
        <label>현재 보유자금 (만 원)</label>
        <input id="pvFV" type="number" value="3000" />
      </div>
    </div>
    <div class="row">
      <button class="btn" onclick="calcFutureValue()">목돈 계산</button>
    </div>
    <div id="futureValueOut" class="row"></div>
  </section>

  <!-- ⑤ 보유자금 → 월연금/지속기간 -->
  <section id="payout" class="card">
    <h3>⑤ 보유자금 → 월 연금액 / 지속기간</h3>
    <div class="row grid-2">
      <div>
        <label>은퇴시점 보유자금 (만 원)</label>
        <input id="pvPayout" type="number" value="20000" />
      </div>
      <div>
        <label>목표 수령기간 (년)</label>
        <input id="wantYears" type="number" value="30" />
      </div>
    </div>
    <div class="row">
      <button class="btn" onclick="calcPayout()">월 연금액 계산</button>
      <button class="btn secondary" onclick="calcDuration()">지속기간(년) 계산</button>
    </div>
    <div id="payoutOut" class="row"></div>
  </section>

  <div class="footer">
    ⚠️ 모든 결과는 단순 금융수학 가정(월복리·균등 납입/인출)을 사용한 추정치입니다. 실제 운용성과·세금·수수료에 따라 달라질 수 있습니다.
  </div>
</main>

<script>
  // 탭 전환
  document.querySelectorAll('.tab-btn').forEach(btn=>{
    btn.addEventListener('click', ()=>{
      document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
      document.querySelectorAll('section').forEach(s=>s.classList.remove('active'));
      btn.classList.add('active');
      document.getElementById(btn.dataset.tab).classList.add('active');
      // 설정 탭 id가 'settings'가 아니라 섹션 id와 일치 필요 → 위에서 맞춰둠
    });
  });

  // 유틸
  function toNumber(elId){
    const v = Number(document.getElementById(elId).value);
    return isFinite(v) ? v : 0;
  }
  function monthlyRate(annualNominal, useReal, inflation){
    const a = annualNominal/100, inf = inflation/100;
    const eff = useReal ? ((1+a)/(1+inf)-1) : a;
    return eff/12;
  }
  function yearsToMonths(y){ return Math.max(0, Math.round(y*12)); }
  function fmtMoneyKRW(x){ 
    const n = Number(x)||0;
    return n.toLocaleString('ko-KR') + ' 만원';
  }
  function fmtMonthsToY(m){
    return (m/12).toFixed(1) + ' 년';
  }
  function showKPIs(outId, rows){
    const wrap = document.getElementById(outId);
    wrap.innerHTML = '';
    rows.forEach(r=>{
      const div = document.createElement('div');
      div.className='kpi';
      div.innerHTML = `<div class="label">${r.label}</div><div class="value">${r.value}</div>`;
      wrap.appendChild(div);
    });
  }
  function getCommonRates(){
    const useReal = document.getElementById('useReal').checked;
    const infl = toNumber('inflation');
    const accR = monthlyRate(toNumber('accReturn'), useReal, infl);
    const decR = monthlyRate(toNumber('decReturn'), useReal, infl);
    const ageNow = toNumber('ageNow'), ageRet = toNumber('ageRetire');
    const monthsAcc = Math.max(0, (ageRet - ageNow) * 12);
    return {accR, decR, monthsAcc};
  }

  // ① 목표 월연금 → 필요자금 (인출기 연금 공식을 사용)
  function calcNeedCorpus(){
    const {decR} = getCommonRates();
    const targetPmt = toNumber('targetPmt') * 10000; // 원 단위
    const years = toNumber('payoutYears');
    const n = yearsToMonths(years);
    const r = decR;
    // PMT at end of period (ordinary annuity): PV = PMT * (1 - (1+r)^-n) / r
    const pv = r === 0 ? targetPmt * n : targetPmt * (1 - Math.pow(1+r, -n)) / r;
    showKPIs('needCorpusOut', [
      {label:'필요 은퇴자금(은퇴 시점)', value: (pv/10000).toLocaleString('ko-KR')+' 만원'},
      {label:'인출 가정(월, 기간)', value: `${(targetPmt/10000).toLocaleString('ko-KR')} 만원 · ${years}년`},
      {label:'가정된 월 수익률(인출기)', value: (r*100).toFixed(3)+' %'}
    ]);
  }

  // ② 목표자금 → 월 적립액 (적립기 연금의 역해)
  function calcMonthlySaving(){
    const {accR, monthsAcc} = getCommonRates();
    const FV = toNumber('goalFV') * 10000;
    const PV = toNumber('presentPV') * 10000;
    const r = accR, n = monthsAcc;
    // FV = PV*(1+r)^n + PMT*((1+r)^n - 1)/r  → PMT = (FV - PV*(1+r)^n) * r / ((1+r)^n - 1)
    let PMT;
    if(n === 0){
      PMT = 0;
    } else if(r === 0){
      PMT = Math.max(0, (FV - PV)/n);
    } else {
      const a = Math.pow(1+r, n);
      PMT = Math.max(0, (FV - PV*a) * r / (a - 1));
    }
    showKPIs('monthlySavingOut', [
      {label:'필요 월 적립액', value: fmtMoneyKRW(PMT/10000)},
      {label:'적립기간', value: fmtMonthsToY(monthsAcc)},
      {label:'가정된 월 수익률(적립기)', value: (r*100).toFixed(3)+' %'}
    ]);
  }

  // ③ 목표자금 → 필요기간 (해 닫힌형 공식을 사용)
  function calcNeededYears(){
    const {accR} = getCommonRates();
    const PMT = toNumber('givenPMT') * 10000;
    const PV  = toNumber('givenPV') * 10000;
    const FV  = toNumber('givenFV') * 10000;
    const r = accR;
    let n;
    if(PMT<=0 && PV<=0){ showKPIs('neededYearsOut',[{label:'오류', value:'월 저축액 또는 현재자금이 필요합니다'}]); return; }
    if(r === 0){
      // FV = PV + PMT*n  → n = (FV-PV)/PMT
      n = Math.ceil(Math.max(0, (FV - PV)/PMT));
    } else {
      // FV = PV*(1+r)^n + PMT*((1+r)^n -1)/r
      // (1+r)^n = (r*FV + PMT) / (r*PV + PMT)
      const numerator = r*FV + PMT;
      const denom = r*PV + PMT;
      if(numerator <= 0 || denom <= 0){ showKPIs('neededYearsOut',[{label:'계산 불가', value:'가정치가 비현실적입니다'}]); return; }
      const ratio = numerator / denom;
      n = Math.log(ratio) / Math.log(1+r);
      n = Math.max(0, Math.ceil(n));
    }
    showKPIs('neededYearsOut', [
      {label:'필요 기간(개월)', value: n.toLocaleString('ko-KR')+' 개월'},
      {label:'필요 기간(년)', value: (n/12).toFixed(1)+' 년'},
      {label:'가정된 월 수익률(적립기)', value: (r*100).toFixed(3)+' %'}
    ]);
  }

  // ④ 월저축 → 은퇴시점 목돈
  function calcFutureValue(){
    const {accR, monthsAcc} = getCommonRates();
    const PMT = toNumber('pmtFV') * 10000;
    const PV  = toNumber('pvFV') * 10000;
    const r = accR, n = monthsAcc;
    let FV;
    if(r === 0){
      FV = PV + PMT*n;
    } else {
      FV = PV*Math.pow(1+r,n) + PMT*(Math.pow(1+r,n)-1)/r;
    }
    showKPIs('futureValueOut', [
      {label:'은퇴 시점 예상 목돈', value: fmtMoneyKRW(FV/10000)},
      {label:'적립기간', value: fmtMonthsToY(n)},
      {label:'가정된 월 수익률(적립기)', value: (r*100).toFixed(3)+' %'}
    ]);
  }

  // ⑤ 보유자금 → 월 연금액 / 지속기간
  function calcPayout(){
    const {decR} = getCommonRates();
    const PV = toNumber('pvPayout') * 10000;
    const years = toNumber('wantYears');
    const n = yearsToMonths(years);
    const r = decR;
    let PMT;
    if(n === 0){ PMT = PV; }
    else if(r === 0){ PMT = PV / n; }
    else { PMT = PV * r / (1 - Math.pow(1+r, -n)); }
    showKPIs('payoutOut', [
      {label:'가능 월 연금액', value: fmtMoneyKRW(PMT/10000)},
      {label:'가정 수령기간', value: years+' 년'},
      {label:'가정된 월 수익률(인출기)', value: (r*100).toFixed(3)+' %'}
    ]);
  }
  function calcDuration(){
    const {decR} = getCommonRates();
    const PV = toNumber('pvPayout') * 10000;
    const PMT = Math.max(1, toNumber('wantYears')) * 10000; // 여기선 입력칸 재활용 대신 간단히 방지
    // 위 줄은 UX상 혼동될 수 있어, 간단한 팁:
    alert('오른쪽 버튼은 “목표 수령기간(년)” 입력란을 월연금액 입력란으로 재활용하지 않습니다.\n아래 팝업에서 월 연금액을 입력해 주세요.');
    const m = prompt('월 연금액(만원)을 입력하세요', '500');
    if(m===null) return;
    const pmt = Number(m)*10000;
    const r = decR;
    let n;
    if(r === 0){ n = Math.floor(PV / pmt); }
    else {
      // n = ln( PMT / (PMT - r*PV) ) / ln(1+r)
      if(pmt <= r*PV){ showKPIs('payoutOut', [{label:'계산 불가', value:'월 연금액이 너무 커서 자금이 무한히 지속되지 않습니다'}]); return; }
      n = Math.log(pmt / (pmt - r*PV)) / Math.log(1+r);
      n = Math.max(0, Math.floor(n));
    }
    showKPIs('payoutOut', [
      {label:'지속 가능 기간(개월)', value: n.toLocaleString('ko-KR')+' 개월'},
      {label:'지속 가능 기간(년)', value: (n/12).toFixed(1)+' 년'},
      {label:'가정된 월 수익률(인출기)', value: (r*100).toFixed(3)+' %'}
    ]);
  }
</script>
</body>
</html>

