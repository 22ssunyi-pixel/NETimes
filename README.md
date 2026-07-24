[index.html.html](https://github.com/user-attachments/files/30333298/index.html.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>NE Times Monthly Learning Report — 유형별 전체 보기</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+KR:wght@500;700&family=Noto+Sans+KR:wght@400;500;700&family=JetBrains+Mono:wght@500&display=swap" rel="stylesheet">
<style>

  :root {
    --ink: #26314D;
    --sage: #5C7A63;
    --sage-bg: #EAF0EC;
    --rose: #9C5B54;
    --rose-bg: #F5E9E7;
    --gold: #B8863C;
    --paper: #F4F6F5;
    --card: #FFFFFF;
    --line: #DCD9CF;
    --muted: #6B7480;
  }
  * { box-sizing: border-box; }
  body {
    background: var(--paper);
    font-family: 'Noto Sans KR', sans-serif;
    color: var(--ink);
    margin: 0;
    padding: 48px 16px;
  }
  .page { max-width: 560px; margin: 0 auto; }

  /* 마스트헤드 */
  .masthead { text-align: center; margin-bottom: 6px; }
  .masthead .brand {
    font-family: 'Noto Serif KR', serif;
    font-weight: 700;
    font-size: 30px;
    letter-spacing: 1px;
    color: var(--ink);
  }
  .masthead .tagline {
    font-size: 11px;
    color: var(--muted);
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-top: 2px;
  }
  .rule-gold { border: none; border-top: 2px solid var(--gold); margin: 14px 0 8px; }
  .rule-thin { border: none; border-top: 1px solid var(--line); margin: 4px 0 20px; }
  .dateline {
    display: flex; justify-content: space-between;
    font-size: 12px; color: var(--muted);
  }

  .card {
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 20px 22px;
    margin-bottom: 18px;
  }
  .card-label {
    font-size: 10.5px; letter-spacing: 2px; text-transform: uppercase;
    color: var(--muted); font-weight: 500; margin-bottom: 10px;
  }

  /* 참여 카드 */
  .participation-row { display: flex; justify-content: space-between; font-size: 13.5px; padding: 5px 0; }
  .participation-row + .participation-row { border-top: 1px dashed var(--line); }

  /* 성취 그래프 */
  .bar-wrap { display: flex; justify-content: space-around; align-items: flex-end; height: 130px; margin: 10px 0 6px; }
  .bar-group { display: flex; align-items: flex-end; gap: 5px; }
  .bar-col { display: flex; flex-direction: column; align-items: center; justify-content: flex-end; width: 22px; height: 110px; }
  .bar-num { font-family: 'JetBrains Mono', monospace; font-size: 10px; margin-bottom: 3px; color: var(--ink); }
  .bar-fill { width: 100%; border-radius: 4px 4px 0 0; background: var(--ink); }
  .bar-fill.avg { background: #D9D5C9; }
  .bar-axis { display: flex; justify-content: space-around; margin-top: 6px; }
  .bar-axis span { font-size: 12px; color: var(--muted); width: 56px; text-align: center; }
  .legend { font-size: 11px; color: var(--muted); text-align: right; margin-top: 8px; }
  .legend .dot { display:inline-block; width:9px; height:9px; border-radius:2px; margin-right:4px; vertical-align:middle; }

  /* 읽기수행 카드 */
  .reading-note { font-size: 11.5px; color: var(--muted); margin-bottom: 8px; font-style: italic; }

  /* 유형(진단) 히어로 카드 */
  .diagnosis-card { border: 1.5px solid var(--rose); background: var(--rose-bg); border-radius: 14px; padding: 24px; }
  .kicker {
    font-family: 'Noto Serif KR', serif; font-size: 11px; letter-spacing: 3px;
    text-transform: uppercase; color: var(--rose); font-weight: 700; margin-bottom: 6px;
  }
  .headline {
    font-family: 'Noto Serif KR', serif; font-size: 26px; font-weight: 700;
    color: var(--ink); margin: 0 0 10px; line-height: 1.25;
  }
  .deck {
    font-size: 14.5px; color: #3A3F4C; line-height: 1.6; margin-bottom: 16px;
    padding-bottom: 16px; border-bottom: 1px solid rgba(156,91,84,0.25);
  }
  .action-box {
    background: var(--card); border: 1px solid var(--rose); border-radius: 8px;
    padding: 12px 14px; font-size: 13.5px; display: flex; gap: 10px; align-items: flex-start;
  }
  .action-box .box { width:16px; height:16px; border:1.5px solid var(--rose); border-radius:4px; flex-shrink:0; margin-top:1px; }

  /* 자세히 보기 토글 */
  details.evidence-toggle { margin-top: 14px; }
  summary.toggle-label {
    cursor: pointer; font-size: 12.5px; color: var(--rose); font-weight: 500;
    list-style: none; user-select: none;
  }
  summary.toggle-label::-webkit-details-marker { display: none; }
  summary.toggle-label::before { content: "▸ "; }
  details[open] summary.toggle-label::before { content: "▾ "; }
  .ledger { margin-top: 10px; border-top: 1px solid rgba(156,91,84,0.3); padding-top: 10px; }
  .ledger-row { display: flex; justify-content: space-between; font-family: 'JetBrains Mono', monospace; font-size: 12.5px; padding: 4px 0; }
  .ledger-row .val { font-weight: 500; }
  .ledger-row.flag .val { color: var(--rose); }
  .ledger-note { font-size: 11px; color: var(--muted); margin-top: 6px; }

  /* 기사표 */
  .article-table { width: 100%; border-collapse: collapse; font-size: 11.5px; }
  .article-table th { font-size: 10px; letter-spacing:1px; text-transform:uppercase; color: var(--muted); font-weight:500; padding: 6px 4px; text-align:center; border-bottom: 2px solid var(--line); }
  .article-table td { padding: 8px 4px; text-align:center; border-bottom: 1px solid var(--line); }
  .article-table td.title { text-align: left; }
  .rep-row td { background: var(--rose-bg); font-weight: 500; }
  .rep-tag { font-size: 9.5px; color: var(--rose); display:block; font-weight:500; }
  .table-note { font-size: 11px; color: var(--muted); margin-top: 10px; line-height:1.5; }

  /* 대표 보완 사례 */
  .evidence-card { border: 1px solid var(--gold); background: #FBF6EA; border-radius: 12px; padding: 22px; }
  .tier { margin-bottom: 14px; }
  .tier-label { font-size: 10px; letter-spacing:1.5px; text-transform:uppercase; color: var(--gold); font-weight:700; margin-bottom: 4px; }
  .tier-value { font-size: 14px; color: var(--ink); }
  .tier-value.article-title { font-family:'Noto Serif KR', serif; font-weight:700; font-size:15px; }
  .chip { display:inline-block; border:1px solid var(--rose); color:var(--rose); border-radius:14px; padding:3px 12px; font-size:12.5px; font-weight:500; margin-right:6px; }
  .chip.soft { border-color:#B9AFA9; color:#7A736D; }
  .quote { font-family:'Noto Serif KR', serif; font-style:italic; font-size:14.5px; color:var(--ink); border-left:3px solid var(--gold); padding-left:14px; margin:10px 0; line-height:1.55; }
  .ai-box { background:#fff; border:1px solid var(--line); border-radius:10px; padding:16px; font-size:13.5px; line-height:1.7; margin-top:6px; }

  /* 가정 학습 가이드 */
  .guide-card { border: 1px solid var(--sage); background: var(--sage-bg); border-radius: 12px; padding: 20px 22px; margin-bottom: 18px; }
  .guide-block + .guide-block { margin-top: 16px; padding-top: 16px; border-top: 1px dashed rgba(92,122,99,0.35); }
  .guide-role { font-size: 10.5px; letter-spacing: 2px; text-transform: uppercase; color: var(--sage); font-weight: 700; margin-bottom: 6px; }
  .guide-text { font-size: 13.5px; color: var(--ink); line-height: 1.65; }

  /* 각주 */
  .footnote { font-size: 10.5px; color: var(--muted); margin-top: 4px; }

  /* 상세 표 토글 */
  details.table-toggle summary.toggle-label { color: var(--muted); }
  details.table-toggle summary.toggle-label::before { content: "▸ "; }
  details.table-toggle[open] summary.toggle-label::before { content: "▾ "; }


  body { padding: 24px 16px 60px; }
  .tab-bar {
    max-width: 900px; margin: 0 auto 28px; display: flex; flex-wrap: wrap; gap: 8px;
    justify-content: center; position: sticky; top: 0; z-index: 10;
    background: var(--paper); padding: 12px 8px; border-bottom: 1px solid var(--line);
  }
  .tab-btn {
    font-family: 'Noto Sans KR', sans-serif; font-size: 13px; font-weight: 500;
    padding: 9px 16px; border-radius: 20px; border: 1px solid var(--line);
    background: var(--card); color: var(--ink); cursor: pointer; transition: all 0.15s;
  }
  .tab-btn:hover { border-color: var(--gold); }
  .tab-btn.active { background: var(--ink); color: #fff; border-color: var(--ink); }
  .intro-title { text-align:center; font-family:'Noto Serif KR', serif; font-weight:700; font-size:22px; color:var(--ink); margin: 8px 0 2px; }
  .intro-sub { text-align:center; font-size:12.5px; color:var(--muted); margin-bottom: 18px; }

</style>
</head>
<body>

<div class="intro-title">NE Times Monthly Learning Report</div>
<div class="intro-sub">학습 유형별 리포트 한눈에 보기 · 탭을 눌러 유형을 전환하세요</div>

<div class="tab-bar">
<button class="tab-btn active" data-tab="c1" onclick="showTab('c1')">우수 수행형</button>
<button class="tab-btn" data-tab="c2" onclick="showTab('c2')">어휘·문장 보완형</button>
<button class="tab-btn" data-tab="c3" onclick="showTab('c3')">듣기 인식 보완형</button>
<button class="tab-btn" data-tab="c4" onclick="showTab('c4')">읽기 수행 지원형</button>
<button class="tab-btn" data-tab="c5" onclick="showTab('c5')">학습 과부하형</button>
<button class="tab-btn" data-tab="c6" onclick="showTab('c6')">점수 유사형</button>
<button class="tab-btn" data-tab="c7" onclick="showTab('c7')">반복 패턴형</button>
</div>

<div class="tab-panel" id="panel-c1" style="display:block;"><div class="page">

  <div class="masthead">
    <div class="brand">NE Times</div>
    <div class="tagline">Monthly Learning Report</div>
  </div>
  <hr class="rule-gold">
  <div class="dateline"><span>김지우 학생 · Kids 레벨</span><span>2025년 5월호</span></div>
  <hr class="rule-thin">

  <div class="card">
    <div class="card-label">이번 달 학습 참여</div>
    <div class="participation-row"><span>완료율</span><span>100% (12/12)</span></div>
    <div class="participation-row"><span>적시 완료율</span><span>100% (12/12)</span></div>
    <div class="participation-row"><span>녹음 제출률</span><span>100% (12/12)</span></div>
  </div>

  <div class="card">
    <div class="card-label">영역별 학습 결과</div>
    <div class="bar-wrap">
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">88</span><div class="bar-fill" style="height:88%"></div></div>
        <div class="bar-col"><span class="bar-num">72</span><div class="bar-fill avg" style="height:72%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">86</span><div class="bar-fill" style="height:86%"></div></div>
        <div class="bar-col"><span class="bar-num">78</span><div class="bar-fill avg" style="height:78%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">85</span><div class="bar-fill" style="height:85%"></div></div>
        <div class="bar-col"><span class="bar-num">79</span><div class="bar-fill avg" style="height:79%"></div></div>
      </div>
    </div>
    <div class="bar-axis"><span>어휘</span><span>문장</span><span>듣기·쓰기</span></div>
    <div class="legend"><span class="dot" style="background:var(--ink);"></span>내 점수 &nbsp;&nbsp; <span class="dot" style="background:#D9D5C9;"></span>반 평균</div>
    <div class="footnote">※ 듣기·쓰기는 딕테이션(받아쓰기) 점수입니다. 반 평균은 같은 레벨(Kids) 전체 학생 평균입니다.</div>
  </div>

  <div class="diagnosis-card">
    <div class="kicker">이번 달 학습 유형</div>
    <div class="headline">전 영역 우수 수행형</div>
    <div class="deck">어휘 88점 · 문장 86점 · 듣기·쓰기 85점으로 세 영역 모두 80점 이상이므로 전 영역 우수 수행형으로 진단되었습니다.</div>
    <div class="action-box">
      <div class="box"></div>
      <div>다음 달 목표 — 한 단계 높은 난이도의 기사에 도전합니다.</div>
    </div>
    <details class="evidence-toggle">
      <summary class="toggle-label">영역별 점수 확인하기</summary>
      <div class="ledger">
        <div class="ledger-row"><span>어휘</span><span class="val">88점 (우수 기준에 해당)</span></div>
        <div class="ledger-row"><span>문장</span><span class="val">86점 (우수 기준에 해당)</span></div>
        <div class="ledger-row"><span>듣기·쓰기</span><span class="val">85점 (우수 기준에 해당)</span></div>
        <div class="ledger-note">전 영역이 80점 이상으로 우수 수행 기준에 해당합니다.</div>
      </div>
    </details>
  </div>

  <div class="guide-card">
    <div class="guide-block">
      <div class="guide-role">학부모 가정 학습 가이드</div>
      <div class="guide-text">이번 달 대표 사례에서는 'diplomatic' 문항에서 정답이 확인되었습니다. 다음 달에는 조금 더 어려운 기사를 함께 골라봐도 좋습니다.</div>
    </div>
  </div>

  <div class="card" style="margin-top:18px;">
    <div class="card-label">이번 달 기사별 결과 요약</div>
    <div class="participation-row"><span>최고 어휘 점수</span><span>93점 · Korea and France Mark 140th Anniversary of Diplomatic Ties</span></div>
    <div class="participation-row"><span>최저 어휘 점수</span><span>84점 · Scientists Explain Why Volcanoes Erupt</span></div>
    <details class="evidence-toggle table-toggle" style="margin-top:12px;">
      <summary class="toggle-label">완료한 기사 12개 전체 점수 보기</summary>
      <table class="article-table" style="margin-top:10px;">
        <tr><th style="text-align:left;">기사 제목</th><th>어휘</th><th>문장</th><th>듣기·쓰기</th><th>녹음</th><th>기한내</th></tr>
        <tr><td class="title">Knitting Trend Grows Among Young Adults</td><td>90</td><td>88</td><td>84</td><td>O</td><td>O</td></tr>
        <tr><td class="title">New Headphone Policy Announced by Major US Airline</td><td>85</td><td>84</td><td>80</td><td>O</td><td>O</td></tr>
        <tr><td class="title">How Renewable Energy Is Reshaping Global Power Grids</td><td>92</td><td>86</td><td>88</td><td>O</td><td>O</td></tr>
        <tr class="rep-row"><td class="title">Korea and France Mark 140th Anniversary of Diplomatic Ties<span class="rep-tag">대표 우수 사례 · 어휘 최고점</span></td><td>93</td><td>90</td><td>89</td><td>O</td><td>O</td></tr>
        <tr><td class="title">World Water Day Highlights Global Water Scarcity</td><td>86</td><td>84</td><td>82</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Scientists Explain Why Volcanoes Erupt</td><td>84</td><td>85</td><td>83</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Artificial Intelligence Enters the Classroom</td><td>89</td><td>87</td><td>86</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Inside the Olympic Opening Ceremony</td><td>87</td><td>86</td><td>85</td><td>O</td><td>O</td></tr>
        <tr><td class="title">The First Pet to Travel Into Space</td><td>88</td><td>85</td><td>84</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Songkran Festival Brings Water Fun to Thailand</td><td>91</td><td>89</td><td>87</td><td>O</td><td>O</td></tr>
        <tr><td class="title">South Korea Wins Big at Winter Paralympics</td><td>90</td><td>88</td><td>86</td><td>O</td><td>O</td></tr>
        <tr><td class="title">BTS Achieves New Global Milestone</td><td>89</td><td>87</td><td>85</td><td>O</td><td>O</td></tr>
      </table>
    </details>
    <div class="table-note">전체 12개 배정 · 12개 완료 · 어휘 점수는 88점 평균(12개 기사 기준)이며, 아래 대표 사례는 그중 최고점 기사입니다.</div>
  </div>

  <div class="evidence-card" style="margin-top:18px;">
    <div class="card-label" style="color:var(--gold);">이번 달 대표 우수 사례</div>
    <div style="font-size:12.5px; color:var(--muted); font-style:italic; margin-bottom:14px;">이번 달 어휘 진단(평균 88점)은 완료한 기사 12개의 누적 평균을 기준으로 하며, 아래는 그중 점수가 가장 높았던 개별 사례입니다.</div>
    <div class="tier"><div class="tier-label">대표 기사</div><div class="tier-value article-title">Korea and France Mark 140th Anniversary of Diplomatic Ties</div></div>
    <div class="tier">
      <div class="tier-label">핵심 정답 단어</div>
      <span class="chip">diplomatic</span>
      <div style="margin-top:8px;"><span class="tier-label">함께 학습한 단어</span></div>
      <span class="chip soft">anniversary</span><span class="chip soft">adaptation</span>
    </div>
    <div class="tier">
      <div class="tier-label">대표 문장</div>
      <div class="quote">"This year marks the 140th anniversary of diplomatic relations."</div>
    </div>
    
  </div>

</div></div>
<div class="tab-panel" id="panel-c2" style="display:none;"><div class="page">

  <div class="masthead">
    <div class="brand">NE Times</div>
    <div class="tagline">Monthly Learning Report</div>
  </div>
  <hr class="rule-gold">
  <div class="dateline"><span>이서준 학생 · Kids 레벨</span><span>2025년 5월호</span></div>
  <hr class="rule-thin">

  <div class="card">
    <div class="card-label">이번 달 학습 참여</div>
    <div class="participation-row"><span>완료율</span><span>100% (10/10)</span></div>
    <div class="participation-row"><span>적시 완료율</span><span>90% (9/10)</span></div>
    <div class="participation-row"><span>녹음 제출률</span><span>90% (9/10)</span></div>
  </div>

  <div class="card">
    <div class="card-label">영역별 학습 결과</div>
    <div class="bar-wrap">
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">58</span><div class="bar-fill" style="height:58%"></div></div>
        <div class="bar-col"><span class="bar-num">72</span><div class="bar-fill avg" style="height:72%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">84</span><div class="bar-fill" style="height:84%"></div></div>
        <div class="bar-col"><span class="bar-num">78</span><div class="bar-fill avg" style="height:78%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">83</span><div class="bar-fill" style="height:83%"></div></div>
        <div class="bar-col"><span class="bar-num">79</span><div class="bar-fill avg" style="height:79%"></div></div>
      </div>
    </div>
    <div class="bar-axis"><span>어휘</span><span>문장</span><span>듣기·쓰기</span></div>
    <div class="legend"><span class="dot" style="background:var(--ink);"></span>내 점수 &nbsp;&nbsp; <span class="dot" style="background:#D9D5C9;"></span>반 평균</div>
    <div class="footnote">※ 듣기·쓰기는 딕테이션(받아쓰기) 점수입니다. 반 평균은 같은 레벨(Kids) 전체 학생 평균입니다.</div>
  </div>

  <div class="diagnosis-card">
    <div class="kicker">이번 달 학습 유형</div>
    <div class="headline">어휘 이해 보완형</div>
    <div class="deck">어휘 평균 58점으로 세 영역 중 가장 낮고 70점 미만이므로 '어휘 이해 보완형'으로 진단되었습니다.</div>
    <div class="reading-note" style="margin-bottom:16px;">함께 관찰된 영역 — 문장 84점 · 듣기·쓰기 83점으로 두 영역 모두 70점 이상입니다.</div>
    <div class="action-box">
      <div class="box"></div>
      <div>다음 달 목표 — 기사 학습 전에 핵심 단어를 먼저 확인합니다.</div>
    </div>
    <details class="evidence-toggle">
      <summary class="toggle-label">영역별 점수 확인하기</summary>
      <div class="ledger">
        <div class="ledger-row flag"><span>어휘</span><span class="val">58점 (보완 기준에 해당)</span></div>
        <div class="ledger-row"><span>문장</span><span class="val">84점</span></div>
        <div class="ledger-row"><span>듣기·쓰기</span><span class="val">83점</span></div>
        <div class="ledger-row"><span>전월 어휘 점수</span><span class="val">62점</span></div>
        <div class="ledger-note">어휘가 세 영역 중 가장 낮으며, 70점 미만이었습니다. 전월(62점) 대비 4점 낮아졌습니다.</div>
      </div>
    </details>
  </div>

  <div class="guide-card">
    <div class="guide-block">
      <div class="guide-role">학부모 가정 학습 가이드</div>
      <div class="guide-text">이번 달 대표 사례에서는 'bilateral' 문항에서 오답이 확인되었습니다. 다음 기사 학습 전에는 단어 카드를 먼저 확인해 주세요.</div>
    </div>
  </div>

  <div class="card" style="margin-top:18px;">
    <div class="card-label">이번 달 기사별 결과 요약</div>
    <div class="participation-row"><span>최고 어휘 점수</span><span>70점 · New Headphone Policy Announced by Major US Airline</span></div>
    <div class="participation-row"><span>최저 어휘 점수</span><span>48점 · Why Bilateral Ties Between Korea and France Still Matter</span></div>
    <details class="evidence-toggle table-toggle" style="margin-top:12px;">
      <summary class="toggle-label">완료한 기사 10개 전체 점수 보기</summary>
      <table class="article-table" style="margin-top:10px;">
        <tr><th style="text-align:left;">기사 제목</th><th>어휘</th><th>문장</th><th>듣기·쓰기</th><th>녹음</th><th>기한내</th></tr>
        <tr><td class="title">Knitting Trend Grows Among Young Adults</td><td>65</td><td>78</td><td>75</td><td>O</td><td>O</td></tr>
        <tr><td class="title">New Headphone Policy Announced by Major US Airline</td><td>70</td><td>80</td><td>77</td><td>O</td><td>X</td></tr>
        <tr><td class="title">How Renewable Energy Is Reshaping Global Power Grids</td><td>62</td><td>74</td><td>76</td><td>O</td><td>O</td></tr>
        <tr class="rep-row"><td class="title">Why Bilateral Ties Between Korea and France Still Matter<span class="rep-tag">대표 보완 사례 · 어휘 최저점</span></td><td>48</td><td>80</td><td>82</td><td>O</td><td>O</td></tr>
        <tr><td class="title">World Water Day Highlights Global Water Scarcity</td><td>68</td><td>77</td><td>78</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Scientists Explain Why Volcanoes Erupt</td><td>55</td><td>75</td><td>75</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Artificial Intelligence Enters the Classroom</td><td>60</td><td>79</td><td>76</td><td>X</td><td>O</td></tr>
        <tr><td class="title">Inside the Olympic Opening Ceremony</td><td>58</td><td>76</td><td>77</td><td>O</td><td>O</td></tr>
        <tr><td class="title">The First Pet to Travel Into Space</td><td>63</td><td>73</td><td>78</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Songkran Festival Brings Water Fun to Thailand</td><td>66</td><td>81</td><td>79</td><td>O</td><td>O</td></tr>
      </table>
    </details>
    <div class="table-note">전체 10개 완료 · 어휘 점수는 58점 평균(10개 기사 기준)이며, 아래 대표 보완 사례는 그중 최저점 기사입니다.</div>
  </div>

  <div class="evidence-card" style="margin-top:18px;">
    <div class="card-label" style="color:var(--gold);">이번 달 대표 보완 사례</div>
    <div style="font-size:12.5px; color:var(--muted); font-style:italic; margin-bottom:14px;">이번 달 어휘 진단(평균 58점)은 완료한 기사 10개의 누적 평균을 기준으로 하며, 아래는 그중 어휘 점수가 가장 낮았던 개별 사례입니다.</div>
    <div class="tier"><div class="tier-label">대표 기사</div><div class="tier-value article-title">Why Bilateral Ties Between Korea and France Still Matter</div></div>
    <div class="tier">
      <div class="tier-label">핵심 오답 단어</div>
      <span class="chip">bilateral</span>
      <div style="margin-top:8px;"><span class="tier-label">관련 단어 (오답 확인되지 않음)</span></div>
      <span class="chip soft">diplomatic</span><span class="chip soft">treaty</span>
    </div>
    <div class="tier">
      <div class="tier-label">대표 문장</div>
      <div class="quote">“The bilateral relationship began with the Korea-France Treaty of 1886.”</div>
    </div>
  </div>

</div></div>
<div class="tab-panel" id="panel-c3" style="display:none;"><div class="page">

  <div class="masthead">
    <div class="brand">NE Times</div>
    <div class="tagline">Monthly Learning Report</div>
  </div>
  <hr class="rule-gold">
  <div class="dateline"><span>박하은 학생 · Kids 레벨</span><span>2025년 5월호</span></div>
  <hr class="rule-thin">

  <div class="card">
    <div class="card-label">이번 달 학습 참여</div>
    <div class="participation-row"><span>완료율</span><span>75% (9/12)</span></div>
    <div class="participation-row"><span>적시 완료율</span><span>89% (8/9)</span></div>
    <div class="participation-row"><span>녹음 제출률</span><span>89% (8/9)</span></div>
  </div>

  <div class="card">
    <div class="card-label">영역별 학습 결과</div>
    <div class="bar-wrap">
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">80</span><div class="bar-fill" style="height:80%"></div></div>
        <div class="bar-col"><span class="bar-num">72</span><div class="bar-fill avg" style="height:72%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">78</span><div class="bar-fill" style="height:78%"></div></div>
        <div class="bar-col"><span class="bar-num">78</span><div class="bar-fill avg" style="height:78%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">62</span><div class="bar-fill" style="height:62%"></div></div>
        <div class="bar-col"><span class="bar-num">79</span><div class="bar-fill avg" style="height:79%"></div></div>
      </div>
    </div>
    <div class="bar-axis"><span>어휘</span><span>문장</span><span>듣기·쓰기</span></div>
    <div class="legend"><span class="dot" style="background:var(--ink);"></span>내 점수 &nbsp;&nbsp; <span class="dot" style="background:#D9D5C9;"></span>반 평균</div>
    <div class="footnote">※ 듣기·쓰기는 딕테이션(받아쓰기) 점수입니다. 반 평균은 같은 레벨(Kids) 전체 학생 평균입니다.</div>
  </div>

  <div class="diagnosis-card">
    <div class="kicker">이번 달 학습 유형</div>
    <div class="headline">듣기 인식 보완형</div>
    <div class="deck">듣기·쓰기 평균 62점으로 세 영역 중 가장 낮고 70점 미만이므로 '듣기 인식 보완형'으로 진단되었습니다.</div>
    <div class="reading-note" style="margin-bottom:16px;">함께 관찰된 영역 — 어휘 80점 · 문장 78점으로 두 영역 모두 70점 이상입니다.</div>
    <div class="action-box">
      <div class="box"></div>
      <div>다음 달 목표 — 기사 음원을 먼저 들은 뒤 같은 문장을 받아쓰는 연습을 해봅니다.</div>
    </div>
    <details class="evidence-toggle">
      <summary class="toggle-label">영역별 점수 확인하기</summary>
      <div class="ledger">
        <div class="ledger-row"><span>어휘</span><span class="val">80점</span></div>
        <div class="ledger-row"><span>문장</span><span class="val">78점</span></div>
        <div class="ledger-row flag"><span>듣기·쓰기</span><span class="val">62점 (보완 기준에 해당)</span></div>
        <div class="ledger-row"><span>전월 듣기·쓰기 점수</span><span class="val">68점</span></div>
        <div class="ledger-note">듣기·쓰기가 세 영역 중 가장 낮으며, 70점 미만이었습니다. 전월(68점) 대비 6점 낮아졌습니다.</div>
      </div>
    </details>
  </div>

  <div class="guide-card">
    <div class="guide-block">
      <div class="guide-role">학부모 가정 학습 가이드</div>
      <div class="guide-text">이번 달 대표 사례에서는 'enforcing' 받아쓰기에서 오답이 확인되었습니다. 기사 음원을 먼저 들려준 뒤, 같은 문장을 다시 들으며 받아쓰는 연습을 함께 해보세요.</div>
    </div>
  </div>

  <div class="card" style="margin-top:18px;">
    <div class="card-label">이번 달 기사별 결과 요약</div>
    <div class="participation-row"><span>최고 듣기·쓰기 점수</span><span>70점 · Knitting Trend Grows Among Young Adults</span></div>
    <div class="participation-row"><span>최저 듣기·쓰기 점수</span><span>48점 · New Headphone Policy Announced by Major US Airline</span></div>
    <details class="evidence-toggle table-toggle" style="margin-top:12px;">
      <summary class="toggle-label">완료한 기사 9개 전체 점수 보기</summary>
      <table class="article-table" style="margin-top:10px;">
        <tr><th style="text-align:left;">기사 제목</th><th>어휘</th><th>문장</th><th>듣기·쓰기</th><th>녹음</th><th>기한내</th></tr>
        <tr><td class="title">Knitting Trend Grows Among Young Adults</td><td>82</td><td>80</td><td>70</td><td>O</td><td>O</td></tr>
        <tr><td class="title">South Korea Wins Big at Winter Paralympics</td><td>85</td><td>82</td><td>68</td><td>O</td><td>O</td></tr>
        <tr class="rep-row"><td class="title">New Headphone Policy Announced by Major US Airline<span class="rep-tag">대표 보완 사례 · 듣기·쓰기 최저점</span></td><td>78</td><td>76</td><td>48</td><td>O</td><td>O</td></tr>
        <tr><td class="title">World Water Day Highlights Global Water Scarcity</td><td>80</td><td>79</td><td>65</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Scientists Explain Why Volcanoes Erupt</td><td>79</td><td>77</td><td>60</td><td>O</td><td>X</td></tr>
        <tr><td class="title">The First Pet to Travel Into Space</td><td>81</td><td>78</td><td>63</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Songkran Festival Brings Water Fun to Thailand</td><td>83</td><td>80</td><td>67</td><td>O</td><td>O</td></tr>
        <tr><td class="title">How Renewable Energy Is Reshaping Global Power Grids</td><td>79</td><td>78</td><td>62</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Inside the Olympic Opening Ceremony</td><td>77</td><td>76</td><td>55</td><td>X</td><td>O</td></tr>
      </table>
    </details>
    <div class="table-note">전체 12개 배정 · 9개 완료 · 듣기·쓰기 점수는 62점 평균(9개 기사 기준)이며, 아래 대표 보완 사례는 그중 최저점 기사입니다.</div>
  </div>

  <div class="evidence-card" style="margin-top:18px;">
    <div class="card-label" style="color:var(--gold);">이번 달 대표 보완 사례</div>
    <div style="font-size:12.5px; color:var(--muted); font-style:italic; margin-bottom:14px;">이번 달 듣기·쓰기 진단(평균 62점)은 완료한 기사 9개의 누적 평균을 기준으로 하며, 아래는 그중 점수가 가장 낮았던 개별 사례입니다.</div>
    <div class="tier"><div class="tier-label">대표 기사</div><div class="tier-value article-title">New Headphone Policy Announced by Major US Airline</div></div>
    <div class="tier">
      <div class="tier-label">핵심 오답 단어</div>
      <span class="chip">enforcing</span>
      <div style="margin-top:8px;"><span class="tier-label">관련 단어 (오답 확인되지 않음)</span></div>
      <span class="chip soft">disturb</span><span class="chip soft">refusal</span>
    </div>
    <div class="tier">
      <div class="tier-label">대표 문장</div>
      <div class="quote">"By enforcing this policy, the airline hopes to create a more enjoyable experience."</div>
    </div>
    
  </div>

</div></div>
<div class="tab-panel" id="panel-c4" style="display:none;"><div class="page">

  <div class="masthead">
    <div class="brand">NE Times</div>
    <div class="tagline">Monthly Learning Report</div>
  </div>
  <hr class="rule-gold">
  <div class="dateline"><span>최민서 학생 · Kids 레벨</span><span>2025년 5월호</span></div>
  <hr class="rule-thin">

  <div class="card">
    <div class="card-label">이번 달 학습 참여</div>
    <div class="participation-row"><span>완료율</span><span>75% (9/12)</span></div>
    <div class="participation-row"><span>적시 완료율</span><span>89% (8/9)</span></div>
    <div class="participation-row"><span>녹음 제출률</span><span>56% (5/9)</span></div>
  </div>

  <div class="card">
    <div class="card-label">영역별 학습 결과</div>
    <div class="bar-wrap">
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">75</span><div class="bar-fill" style="height:75%"></div></div>
        <div class="bar-col"><span class="bar-num">72</span><div class="bar-fill avg" style="height:72%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">72</span><div class="bar-fill" style="height:72%"></div></div>
        <div class="bar-col"><span class="bar-num">78</span><div class="bar-fill avg" style="height:78%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">71</span><div class="bar-fill" style="height:71%"></div></div>
        <div class="bar-col"><span class="bar-num">79</span><div class="bar-fill avg" style="height:79%"></div></div>
      </div>
    </div>
    <div class="bar-axis"><span>어휘</span><span>문장</span><span>듣기·쓰기</span></div>
    <div class="legend"><span class="dot" style="background:var(--ink);"></span>내 점수 &nbsp;&nbsp; <span class="dot" style="background:#D9D5C9;"></span>반 평균</div>
    <div class="footnote">※ 듣기·쓰기는 딕테이션(받아쓰기) 점수입니다. 반 평균은 같은 레벨(Kids) 전체 학생 평균입니다.</div>
  </div>

  <div class="diagnosis-card">
    <div class="kicker">이번 달 학습 유형</div>
    <div class="headline">읽기 수행 지원형</div>
    <div class="deck">녹음 제출률 56%로 80% 미만이므로 읽기 수행 지원형으로 진단되었습니다.</div>
    <div class="reading-note" style="margin-bottom:16px;">어휘 75점 · 문장 72점 · 듣기·쓰기 71점으로 세 영역 모두 70점 이상입니다.</div>
    <div class="action-box">
      <div class="box"></div>
      <div>다음 달 목표 — 짧은 문장 1~2개 단위로 녹음을 시도합니다.</div>
    </div>
    <details class="evidence-toggle">
      <summary class="toggle-label">영역별 점수 확인하기</summary>
      <div class="ledger">
        <div class="ledger-row"><span>어휘</span><span class="val">75점</span></div>
        <div class="ledger-row"><span>문장</span><span class="val">72점</span></div>
        <div class="ledger-row"><span>듣기·쓰기</span><span class="val">71점</span></div>
        <div class="ledger-row flag"><span>녹음 제출률</span><span class="val">56% (보완 기준에 해당)</span></div>
        <div class="ledger-note">녹음 제출률이 80% 미만으로 읽기 수행 지원 기준에 해당합니다.</div>
      </div>
    </details>
  </div>

  <div class="guide-card">
    <div class="guide-block">
      <div class="guide-role">학부모 가정 학습 가이드</div>
      <div class="guide-text">완료된 학습 9건 중 4건에서 녹음이 제출되지 않았습니다. 다음 달에는 짧은 문장 1~2개 단위로 녹음을 시도해 주세요.</div>
    </div>
  </div>

  <div class="card" style="margin-top:18px;">
    <div class="card-label">이번 달 기사별 결과 요약</div>
    <div class="participation-row"><span>완료 학습</span><span>9건 (녹음 제출 5건 · 미제출 4건)</span></div>
    <div class="participation-row"><span>대표 행동 사례</span><span>A Perfect Picnic Day (녹음 미제출)</span></div>
    <details class="evidence-toggle table-toggle" style="margin-top:12px;">
      <summary class="toggle-label">완료한 기사 9개 전체 점수 보기</summary>
      <table class="article-table" style="margin-top:10px;">
        <tr><th style="text-align:left;">기사 제목</th><th>어휘</th><th>문장</th><th>듣기·쓰기</th><th>녹음</th><th>기한내</th></tr>
        <tr><td class="title">Knitting Trend Grows Among Young Adults</td><td>78</td><td>74</td><td>73</td><td>O</td><td>O</td></tr>
        <tr class="rep-row"><td class="title">A Perfect Picnic Day<span class="rep-tag">대표 행동 사례 · 녹음 미제출</span></td><td>72</td><td>70</td><td>69</td><td>X</td><td>O</td></tr>
        <tr><td class="title">World Water Day Highlights Global Water Scarcity</td><td>76</td><td>73</td><td>72</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Scientists Explain Why Volcanoes Erupt</td><td>74</td><td>71</td><td>70</td><td>X</td><td>O</td></tr>
        <tr><td class="title">The First Pet to Travel Into Space</td><td>77</td><td>74</td><td>72</td><td>O</td><td>X</td></tr>
        <tr><td class="title">Songkran Festival Brings Water Fun to Thailand</td><td>75</td><td>72</td><td>71</td><td>X</td><td>O</td></tr>
        <tr><td class="title">How Renewable Energy Is Reshaping Global Power Grids</td><td>73</td><td>70</td><td>69</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Inside the Olympic Opening Ceremony</td><td>76</td><td>73</td><td>71</td><td>O</td><td>O</td></tr>
        <tr><td class="title">New Headphone Policy Announced by Major US Airline</td><td>74</td><td>71</td><td>70</td><td>X</td><td>O</td></tr>
      </table>
    </details>
    <div class="table-note">전체 12개 배정 · 9개 완료 · 녹음 제출률은 56%(9개 기사 기준)이며, 아래 대표 행동 사례는 녹음이 제출되지 않은 기사 중 하나입니다.</div>
  </div>

  <div class="evidence-card" style="margin-top:18px;">
    <div class="card-label" style="color:var(--gold);">이번 달 대표 행동 사례</div>
    <div style="font-size:12.5px; color:var(--muted); font-style:italic; margin-bottom:14px;">이번 달 읽기 수행 진단(녹음 제출률 56%)은 완료한 기사 9개 기준이며, 아래는 그중 녹음이 제출되지 않은 기사입니다.</div>
    <div class="tier"><div class="tier-label">대표 기사</div><div class="tier-value article-title">A Perfect Picnic Day</div></div>
    <div class="tier">
      <div class="tier-label">녹음 대상 문장</div>
      <div class="quote">"I'll bring a portable speaker so we can listen to music under the trees."</div>
    </div>
    
  </div>

</div></div>
<div class="tab-panel" id="panel-c5" style="display:none;"><div class="page">

  <div class="masthead">
    <div class="brand">NE Times</div>
    <div class="tagline">Monthly Learning Report</div>
  </div>
  <hr class="rule-gold">
  <div class="dateline"><span>정도윤 학생 · Kids 레벨</span><span>2025년 5월호</span></div>
  <hr class="rule-thin">

  <div class="card">
    <div class="card-label">이번 달 학습 참여</div>
    <div class="participation-row"><span>완료율</span><span>50% (6/12)</span></div>
    <div class="participation-row"><span>적시 완료율</span><span>67% (4/6)</span></div>
    <div class="participation-row"><span>녹음 제출률</span><span>33% (2/6)</span></div>
  </div>

  <div class="card">
    <div class="card-label">영역별 학습 결과</div>
    <div class="bar-wrap">
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">55</span><div class="bar-fill" style="height:55%"></div></div>
        <div class="bar-col"><span class="bar-num">72</span><div class="bar-fill avg" style="height:72%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">58</span><div class="bar-fill" style="height:58%"></div></div>
        <div class="bar-col"><span class="bar-num">78</span><div class="bar-fill avg" style="height:78%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">54</span><div class="bar-fill" style="height:54%"></div></div>
        <div class="bar-col"><span class="bar-num">79</span><div class="bar-fill avg" style="height:79%"></div></div>
      </div>
    </div>
    <div class="bar-axis"><span>어휘</span><span>문장</span><span>듣기·쓰기</span></div>
    <div class="legend"><span class="dot" style="background:var(--ink);"></span>내 점수 &nbsp;&nbsp; <span class="dot" style="background:#D9D5C9;"></span>반 평균</div>
    <div class="footnote">※ 듣기·쓰기는 딕테이션(받아쓰기) 점수입니다. 반 평균은 같은 레벨(Kids) 전체 학생 평균입니다.</div>
  </div>

  <div class="diagnosis-card">
    <div class="kicker">이번 달 학습 유형</div>
    <div class="headline">학습 과부하형</div>
    <div class="deck">어휘 55점 · 문장 58점 · 듣기·쓰기 54점으로 세 영역 모두 70점 미만이므로 학습 과부하형으로 진단되었습니다.</div>
    <div class="action-box">
      <div class="box"></div>
      <div>다음 달 목표 — 더 쉬운 기사로 하루 학습량을 줄여 진행합니다.</div>
    </div>
    <details class="evidence-toggle">
      <summary class="toggle-label">영역별 점수 확인하기</summary>
      <div class="ledger">
        <div class="ledger-row flag"><span>어휘</span><span class="val">55점 (보완 기준에 해당)</span></div>
        <div class="ledger-row flag"><span>문장</span><span class="val">58점 (보완 기준에 해당)</span></div>
        <div class="ledger-row flag"><span>듣기·쓰기</span><span class="val">54점 (보완 기준에 해당)</span></div>
        <div class="ledger-note">어휘·문장·듣기·쓰기 모두 70점 미만으로 학습 과부하 기준에 해당합니다.</div>
      </div>
    </details>
  </div>

  <div class="guide-card">
    <div class="guide-block">
      <div class="guide-role">학부모 가정 학습 가이드</div>
      <div class="guide-text">이번 달 대표 사례에서는 'absorb' 문항에서 오답이 확인되었습니다. 다음 달에는 더 쉬운 기사로 하루 학습량을 줄여 진행합니다.</div>
    </div>
  </div>

  <div class="card" style="margin-top:18px;">
    <div class="card-label">이번 달 기사별 결과 요약</div>
    <div class="participation-row"><span>최저 어휘 점수</span><span>50점 · Why Flamingos Are Pink</span></div>
    <div class="participation-row"><span>최고 어휘 점수</span><span>58점 · Knitting Trend Grows Among Young Adults</span></div>
    <details class="evidence-toggle table-toggle" style="margin-top:12px;">
      <summary class="toggle-label">완료한 기사 6개 전체 점수 보기</summary>
      <table class="article-table" style="margin-top:10px;">
        <tr><th style="text-align:left;">기사 제목</th><th>어휘</th><th>문장</th><th>듣기·쓰기</th><th>녹음</th><th>기한내</th></tr>
        <tr class="rep-row"><td class="title">Why Flamingos Are Pink<span class="rep-tag">대표 보완 사례 · 전 영역 최저</span></td><td>50</td><td>54</td><td>52</td><td>X</td><td>X</td></tr>
        <tr><td class="title">Knitting Trend Grows Among Young Adults</td><td>58</td><td>60</td><td>56</td><td>O</td><td>O</td></tr>
        <tr><td class="title">World Water Day Highlights Global Water Scarcity</td><td>54</td><td>57</td><td>53</td><td>X</td><td>O</td></tr>
        <tr><td class="title">Scientists Explain Why Volcanoes Erupt</td><td>57</td><td>59</td><td>55</td><td>X</td><td>O</td></tr>
        <tr><td class="title">The First Pet to Travel Into Space</td><td>56</td><td>58</td><td>54</td><td>X</td><td>X</td></tr>
        <tr><td class="title">Songkran Festival Brings Water Fun to Thailand</td><td>55</td><td>60</td><td>54</td><td>O</td><td>O</td></tr>
      </table>
    </details>
    <div class="table-note">전체 12개 배정 · 6개 완료 · 어휘 점수는 55점 평균(6개 기사 기준)이며, 아래 대표 보완 사례는 그중 전 영역 점수가 가장 낮은 기사입니다.</div>
  </div>

  <div class="evidence-card" style="margin-top:18px;">
    <div class="card-label" style="color:var(--gold);">이번 달 대표 보완 사례</div>
    <div style="font-size:12.5px; color:var(--muted); font-style:italic; margin-bottom:14px;">이번 달 학습 과부하 진단은 완료한 기사 6개의 누적 평균을 기준으로 하며, 아래는 그중 전 영역 점수가 가장 낮았던 개별 사례입니다.</div>
    <div class="tier"><div class="tier-label">대표 기사</div><div class="tier-value article-title">Why Flamingos Are Pink</div></div>
    <div class="tier">
      <div class="tier-label">핵심 오답 단어</div>
      <span class="chip">absorb</span>
      <div style="margin-top:8px;"><span class="tier-label">관련 단어 (오답 확인되지 않음)</span></div>
      <span class="chip soft">feather</span><span class="chip soft">diet</span>
    </div>
    <div class="tier">
      <div class="tier-label">대표 문장</div>
      <div class="quote">"As flamingos eat and digest these foods, their bodies absorb the pigments."</div>
    </div>
    
  </div>

</div></div>
<div class="tab-panel" id="panel-c6" style="display:none;"><div class="page">

  <div class="masthead">
    <div class="brand">NE Times</div>
    <div class="tagline">Monthly Learning Report</div>
  </div>
  <hr class="rule-gold">
  <div class="dateline"><span>강예린 학생 · Kids 레벨</span><span>2025년 5월호</span></div>
  <hr class="rule-thin">

  <div class="card">
    <div class="card-label">이번 달 학습 참여</div>
    <div class="participation-row"><span>완료율</span><span>83% (10/12)</span></div>
    <div class="participation-row"><span>적시 완료율</span><span>90% (9/10)</span></div>
    <div class="participation-row"><span>녹음 제출률</span><span>100% (10/10)</span></div>
  </div>

  <div class="card">
    <div class="card-label">영역별 학습 결과</div>
    <div class="bar-wrap">
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">76</span><div class="bar-fill" style="height:76%"></div></div>
        <div class="bar-col"><span class="bar-num">72</span><div class="bar-fill avg" style="height:72%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">76</span><div class="bar-fill" style="height:76%"></div></div>
        <div class="bar-col"><span class="bar-num">78</span><div class="bar-fill avg" style="height:78%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">76</span><div class="bar-fill" style="height:76%"></div></div>
        <div class="bar-col"><span class="bar-num">79</span><div class="bar-fill avg" style="height:79%"></div></div>
      </div>
    </div>
    <div class="bar-axis"><span>어휘</span><span>문장</span><span>듣기·쓰기</span></div>
    <div class="legend"><span class="dot" style="background:var(--ink);"></span>내 점수 &nbsp;&nbsp; <span class="dot" style="background:#D9D5C9;"></span>반 평균</div>
    <div class="footnote">※ 듣기·쓰기는 딕테이션(받아쓰기) 점수입니다. 반 평균은 같은 레벨(Kids) 전체 학생 평균입니다.</div>
  </div>

  <div class="diagnosis-card">
    <div class="kicker">이번 달 학습 유형</div>
    <div class="headline">전 영역 고른 수행 중</div>
    <div class="deck">어휘 76점 · 문장 76점 · 듣기·쓰기 76점으로 세 영역 간 점수 차이가 3점 이내이므로 점수 유사형으로 진단되었습니다.</div>
    
    <div class="action-box">
      <div class="box"></div>
      <div>다음 달 목표 — 세 영역의 균형을 유지하며 전체 점수를 함께 끌어올립니다.</div>
    </div>
    <details class="evidence-toggle">
      <summary class="toggle-label">영역별 점수 확인하기</summary>
      <div class="ledger">
        <div class="ledger-row"><span>어휘</span><span class="val">76점</span></div>
        <div class="ledger-row"><span>문장</span><span class="val">76점</span></div>
        <div class="ledger-row"><span>듣기·쓰기</span><span class="val">76점</span></div>
        <div class="ledger-note">세 영역 간 점수 차이가 3점 이내로 점수 유사형 기준에 해당합니다.</div>
      </div>
    </details>
  </div>

  <div class="guide-card">
    <div class="guide-block">
      <div class="guide-role">학부모 가정 학습 가이드</div>
      <div class="guide-text">어휘 76점 · 문장 76점 · 듣기·쓰기 76점으로 세 영역이 고르게 나타났습니다. 지금의 균형을 유지하면서 세 영역 점수를 함께 조금씩 높여가 보세요.</div>
    </div>
  </div>

  <div class="card" style="margin-top:18px;">
    <div class="card-label">이번 달 기사별 결과 요약</div>
    <div class="participation-row"><span>세 영역 점수</span><span>어휘 76 · 문장 76 · 듣기·쓰기 76 (평균)</span></div>
    <div class="participation-row"><span>대표 학습 사례</span><span>Knitting Trend Grows Among Young Adults</span></div>
    <details class="evidence-toggle table-toggle" style="margin-top:12px;">
      <summary class="toggle-label">완료한 기사 10개 전체 점수 보기</summary>
      <table class="article-table" style="margin-top:10px;">
        <tr><th style="text-align:left;">기사 제목</th><th>어휘</th><th>문장</th><th>듣기·쓰기</th><th>녹음</th><th>기한내</th></tr>
        <tr class="rep-row"><td class="title">Knitting Trend Grows Among Young Adults<span class="rep-tag">대표 학습 사례 · 평균과 동일</span></td><td>76</td><td>76</td><td>76</td><td>O</td><td>O</td></tr>
        <tr><td class="title">New Headphone Policy Announced by Major US Airline</td><td>75</td><td>77</td><td>76</td><td>O</td><td>O</td></tr>
        <tr><td class="title">How Renewable Energy Is Reshaping Global Power Grids</td><td>77</td><td>75</td><td>77</td><td>O</td><td>O</td></tr>
        <tr><td class="title">World Water Day Highlights Global Water Scarcity</td><td>76</td><td>78</td><td>75</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Scientists Explain Why Volcanoes Erupt</td><td>78</td><td>76</td><td>74</td><td>O</td><td>X</td></tr>
        <tr><td class="title">Artificial Intelligence Enters the Classroom</td><td>75</td><td>76</td><td>77</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Inside the Olympic Opening Ceremony</td><td>77</td><td>77</td><td>75</td><td>O</td><td>O</td></tr>
        <tr><td class="title">The First Pet to Travel Into Space</td><td>76</td><td>75</td><td>78</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Songkran Festival Brings Water Fun to Thailand</td><td>74</td><td>77</td><td>76</td><td>O</td><td>O</td></tr>
        <tr><td class="title">South Korea Wins Big at Winter Paralympics</td><td>76</td><td>77</td><td>76</td><td>O</td><td>O</td></tr>
      </table>
    </details>
    <div class="table-note">전체 12개 배정 · 10개 완료 · 세 영역 평균은 각 76점(10개 기사 기준)이며, 아래 대표 학습 사례는 평균과 동일한 점수의 기사입니다.</div>
  </div>

  <div class="evidence-card" style="margin-top:18px;">
    <div class="card-label" style="color:var(--gold);">이번 달 평균 수준 대표 사례</div>
    <div style="font-size:12.5px; color:var(--muted); font-style:italic; margin-bottom:14px;">이번 달 점수 유사형 진단은 완료한 기사 10개의 세 영역 평균(각 76점)을 기준으로 하며, 아래는 그 평균과 동일한 점수의 개별 사례입니다.</div>
    <div class="tier"><div class="tier-label">대표 기사</div><div class="tier-value article-title">Knitting Trend Grows Among Young Adults</div></div>
    <div class="tier">
      <div class="tier-label">이달 학습 단어</div>
      <span class="chip soft">trend</span><span class="chip soft">reduce</span><span class="chip soft">portable</span>
    </div>
    <div class="tier">
      <div class="tier-label">대표 문장</div>
      <div class="quote">"In Korea, knitting has emerged as a particularly popular hobby among youths."</div>
    </div>
    
  </div>

</div></div>
<div class="tab-panel" id="panel-c7" style="display:none;"><div class="page">

  <div class="masthead">
    <div class="brand">NE Times</div>
    <div class="tagline">Monthly Learning Report</div>
  </div>
  <hr class="rule-gold">
  <div class="dateline"><span>오지훈 학생 · Kids 레벨</span><span>2025년 5월호</span></div>
  <hr class="rule-thin">

  <div class="card">
    <div class="card-label">이번 달 학습 참여</div>
    <div class="participation-row"><span>완료율</span><span>83% (10/12)</span></div>
    <div class="participation-row"><span>적시 완료율</span><span>80% (8/10)</span></div>
    <div class="participation-row"><span>녹음 제출률</span><span>90% (9/10)</span></div>
  </div>

  <div class="card">
    <div class="card-label">영역별 학습 결과</div>
    <div class="bar-wrap">
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">61</span><div class="bar-fill" style="height:61%"></div></div>
        <div class="bar-col"><span class="bar-num">72</span><div class="bar-fill avg" style="height:72%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">77</span><div class="bar-fill" style="height:77%"></div></div>
        <div class="bar-col"><span class="bar-num">78</span><div class="bar-fill avg" style="height:78%"></div></div>
      </div>
      <div class="bar-group">
        <div class="bar-col"><span class="bar-num">77</span><div class="bar-fill" style="height:77%"></div></div>
        <div class="bar-col"><span class="bar-num">79</span><div class="bar-fill avg" style="height:79%"></div></div>
      </div>
    </div>
    <div class="bar-axis"><span>어휘</span><span>문장</span><span>듣기·쓰기</span></div>
    <div class="legend"><span class="dot" style="background:var(--ink);"></span>내 점수 &nbsp;&nbsp; <span class="dot" style="background:#D9D5C9;"></span>반 평균</div>
    <div class="footnote">※ 듣기·쓰기는 딕테이션(받아쓰기) 점수입니다. 반 평균은 같은 레벨(Kids) 전체 학생 평균입니다.</div>
  </div>

  <div class="diagnosis-card">
    <div class="kicker">이번 달 학습 유형</div>
    <div class="headline">어휘 이해 보완형</div>
    <div class="deck">어휘 평균 61점으로 세 영역 중 가장 낮고 70점 미만이므로 어휘 이해 보완형으로 진단되었습니다. 지난달에도 동일한 유형으로 진단되었습니다.</div>
    <div class="reading-note" style="margin-bottom:16px;">함께 관찰된 영역 — 문장 77점 · 듣기·쓰기 77점으로 두 영역 모두 70점 이상입니다.</div>
    <div class="action-box">
      <div class="box"></div>
      <div>다음 달 목표 — 지난달에는 기사 학습 전 핵심 단어 확인을 권장했습니다. 이번 달에는 오답 단어를 따로 모아 단어장을 만들고 매일 복습합니다.</div>
    </div>
    <details class="evidence-toggle">
      <summary class="toggle-label">영역별 점수 확인하기</summary>
      <div class="ledger">
        <div class="ledger-row flag"><span>어휘</span><span class="val">61점 (보완 기준에 해당)</span></div>
        <div class="ledger-row"><span>문장</span><span class="val">77점</span></div>
        <div class="ledger-row"><span>듣기·쓰기</span><span class="val">77점</span></div>
        <div class="ledger-note">어휘가 세 영역 중 가장 낮으며, 2개월 연속 동일한 유형으로 진단되었습니다.</div>
      </div>
    </details>
  </div>

  <div class="guide-card">
    <div class="guide-block">
      <div class="guide-role">학부모 가정 학습 가이드</div>
      <div class="guide-text">이번 달 대표 사례에서는 'tendency' 문항에서 오답이 확인되었습니다. 지난달과 같은 방법(단어 먼저 확인하기)을 이어왔으나 이번 달도 같은 유형으로 진단되어, 이번 달에는 오답 단어만 따로 모아 단어장을 만들고 매일 복습해 주세요.</div>
    </div>
  </div>

  <div class="card" style="margin-top:18px;">
    <div class="card-label">이번 달 기사별 결과 요약</div>
    <div class="participation-row"><span>최저 어휘 점수</span><span>52점 · Artificial Intelligence Enters the Classroom</span></div>
    <div class="participation-row"><span>최고 어휘 점수</span><span>66점 · How Renewable Energy Is Reshaping Global Power Grids</span></div>
    <details class="evidence-toggle table-toggle" style="margin-top:12px;">
      <summary class="toggle-label">완료한 기사 10개 전체 점수 보기</summary>
      <table class="article-table" style="margin-top:10px;">
        <tr><th style="text-align:left;">기사 제목</th><th>어휘</th><th>문장</th><th>듣기·쓰기</th><th>녹음</th><th>기한내</th></tr>
        <tr class="rep-row"><td class="title">Artificial Intelligence Enters the Classroom<span class="rep-tag">대표 보완 사례 · 어휘 최저점</span></td><td>52</td><td>78</td><td>78</td><td>O</td><td>O</td></tr>
        <tr><td class="title">BTS Achieves New Global Milestone</td><td>65</td><td>80</td><td>79</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Knitting Trend Grows Among Young Adults</td><td>60</td><td>77</td><td>76</td><td>O</td><td>O</td></tr>
        <tr><td class="title">New Headphone Policy Announced by Major US Airline</td><td>58</td><td>76</td><td>78</td><td>O</td><td>O</td></tr>
        <tr><td class="title">World Water Day Highlights Global Water Scarcity</td><td>63</td><td>78</td><td>77</td><td>O</td><td>X</td></tr>
        <tr><td class="title">Scientists Explain Why Volcanoes Erupt</td><td>59</td><td>75</td><td>76</td><td>O</td><td>O</td></tr>
        <tr><td class="title">The First Pet to Travel Into Space</td><td>64</td><td>77</td><td>78</td><td>O</td><td>O</td></tr>
        <tr><td class="title">Songkran Festival Brings Water Fun to Thailand</td><td>61</td><td>76</td><td>77</td><td>O</td><td>X</td></tr>
        <tr><td class="title">Inside the Olympic Opening Ceremony</td><td>62</td><td>79</td><td>78</td><td>X</td><td>O</td></tr>
        <tr><td class="title">How Renewable Energy Is Reshaping Global Power Grids</td><td>66</td><td>78</td><td>77</td><td>O</td><td>O</td></tr>
      </table>
    </details>
    <div class="table-note">전체 12개 배정 · 10개 완료 · 어휘 점수는 61점 평균(10개 기사 기준)이며, 아래 대표 보완 사례는 그중 최저점 기사입니다.</div>
  </div>

  <div class="evidence-card" style="margin-top:18px;">
    <div class="card-label" style="color:var(--gold);">이번 달 대표 보완 사례</div>
    <div style="font-size:12.5px; color:var(--muted); font-style:italic; margin-bottom:14px;">이번 달 어휘 진단(평균 61점)은 완료한 기사 10개의 누적 평균을 기준으로 하며, 아래는 그중 점수가 가장 낮았던 개별 사례입니다.</div>
    <div class="tier"><div class="tier-label">대표 기사</div><div class="tier-value article-title">Artificial Intelligence Enters the Classroom</div></div>
    <div class="tier">
      <div class="tier-label">핵심 오답 단어</div>
      <span class="chip">tendency</span>
      <div style="margin-top:8px;"><span class="tier-label">관련 단어 (오답 확인되지 않음)</span></div>
      <span class="chip soft">misconception</span><span class="chip soft">curiosity</span>
    </div>
    <div class="tier">
      <div class="tier-label">대표 문장</div>
      <div class="quote">"AI has a tendency to hallucinate, which means it gives incorrect information."</div>
    </div>
    
  </div>

</div></div>


<script>
  function showTab(key) {
    document.querySelectorAll('.tab-panel').forEach(p => p.style.display = 'none');
    document.getElementById('panel-' + key).style.display = 'block';
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.querySelector('.tab-btn[data-tab="' + key + '"]').classList.add('active');
    window.scrollTo({top: 0, behavior: 'instant'});
  }
</script>

</body>
</html>
