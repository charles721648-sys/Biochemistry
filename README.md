# Biochemistry
<!DOCTYPE html>
<html lang="zh-Hant" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>生物化學期末複習重點整理（完整版・醫學中醫2A）</title>
  <style>
    :root {
      --bg: #f6f8fb;
      --surface: #ffffff;
      --surface-2: #f0f4f9;
      --border: #dfe6ef;
      --text: #1f2937;
      --muted: #5b6778;
      --accent: #0f766e;
      --accent-soft: #e6f4f1;
      --warn-bg: #fff8e6;
      --warn-border: #e6b84c;
      --warn-text: #7a5200;
      --summary-bg: #eef2ff;
      --summary-border: #6366f1;
      --highlight: #fef08a;
      --shadow: 0 2px 10px rgba(15, 23, 42, 0.05);
    }
    [data-theme="dark"] {
      --bg: #0f172a;
      --surface: #1e293b;
      --surface-2: #273549;
      --border: #334155;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #2dd4bf;
      --accent-soft: rgba(45, 212, 191, 0.14);
      --warn-bg: rgba(230, 184, 76, 0.12);
      --warn-border: #d4a72c;
      --warn-text: #fde68a;
      --summary-bg: rgba(99, 102, 241, 0.14);
      --summary-border: #818cf8;
      --highlight: #854d0e;
      --shadow: 0 4px 16px rgba(0, 0, 0, 0.28);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.65;
    }
    .topbar {
      position: sticky;
      top: 0;
      z-index: 40;
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 12px 18px;
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      box-shadow: var(--shadow);
      flex-wrap: wrap;
    }
    .brand {
      font-weight: 800;
      font-size: 1.05rem;
      color: var(--accent);
      white-space: nowrap;
    }
    .search-wrap {
      flex: 1;
      min-width: 180px;
      max-width: 420px;
      position: relative;
    }
    .search-wrap input {
      width: 100%;
      padding: 8px 12px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface-2);
      color: var(--text);
      font-size: 0.92rem;
      outline: none;
    }
    .search-wrap input:focus { border-color: var(--accent); }
    .btn {
      padding: 7px 13px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface-2);
      color: var(--text);
      font-size: 0.85rem;
      cursor: pointer;
      white-space: nowrap;
    }
    .btn:hover { border-color: var(--accent); color: var(--accent); }
    .layout {
      display: grid;
      grid-template-columns: 260px 1fr;
      max-width: 1320px;
      margin: 0 auto;
      gap: 20px;
      padding: 18px;
    }
    .sidebar {
      position: sticky;
      top: 76px;
      align-self: start;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      box-shadow: var(--shadow);
      max-height: calc(100vh - 96px);
      overflow-y: auto;
    }
    .sidebar-title {
      font-size: 0.82rem;
      font-weight: 700;
      color: var(--muted);
      letter-spacing: 0.04em;
      margin: 0 0 10px 6px;
    }
    .nav-btn {
      display: block;
      width: 100%;
      text-align: left;
      padding: 9px 11px;
      margin-bottom: 4px;
      border: none;
      border-radius: 10px;
      background: transparent;
      color: var(--text);
      font-size: 0.9rem;
      cursor: pointer;
      text-decoration: none;
      transition: background 0.15s;
    }
    .nav-btn:hover, .nav-btn.active {
      background: var(--accent-soft);
      color: var(--accent);
      font-weight: 600;
    }
    .mobile-nav {
      display: none;
      overflow-x: auto;
      gap: 8px;
      padding: 10px 14px;
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 58px;
      z-index: 30;
    }
    .mobile-nav a {
      flex: 0 0 auto;
      padding: 6px 12px;
      border-radius: 999px;
      background: var(--surface-2);
      color: var(--text);
      text-decoration: none;
      font-size: 0.84rem;
      border: 1px solid var(--border);
    }
    main { min-width: 0; }
    .chapter {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 22px 24px;
      margin-bottom: 22px;
      box-shadow: var(--shadow);
      scroll-margin-top: 84px;
    }
    .chapter h2 {
      margin: 0 0 8px 0;
      font-size: 1.38rem;
      color: var(--accent);
      border-bottom: 2px solid var(--accent-soft);
      padding-bottom: 8px;
    }
    .chapter h3 {
      margin: 18px 0 8px 0;
      font-size: 1.05rem;
      color: var(--text);
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .meta {
      font-size: 0.84rem;
      color: var(--muted);
      margin-bottom: 12px;
    }
    .callout {
      background: var(--warn-bg);
      border-left: 4px solid var(--warn-border);
      color: var(--warn-text);
      padding: 11px 14px;
      border-radius: 8px;
      margin: 12px 0;
      font-size: 0.92rem;
    }
    .summary-box {
      background: var(--summary-bg);
      border-left: 4px solid var(--summary-border);
      padding: 12px 15px;
      border-radius: 10px;
      margin-top: 16px;
      font-size: 0.92rem;
    }
    .summary-box strong { color: var(--summary-border); }
    ul { margin: 6px 0 10px 0; padding-left: 20px; }
    li { margin-bottom: 5px; font-size: 0.94rem; }
    .table-wrap { overflow-x: auto; margin: 10px 0 14px 0; }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.89rem;
      min-width: 520px;
    }
    th, td {
      border: 1px solid var(--border);
      padding: 8px 10px;
      text-align: left;
      vertical-align: top;
    }
    th {
      background: var(--surface-2);
      font-weight: 700;
      color: var(--text);
    }
    mark {
      background: var(--highlight);
      color: inherit;
      padding: 0 2px;
      border-radius: 3px;
    }
    .hidden { display: none !important; }
    .status {
      font-size: 0.84rem;
      color: var(--muted);
      margin: 0 0 12px 4px;
    }
    @media (max-width: 900px) {
      .layout { grid-template-columns: 1fr; padding: 12px; }
      .sidebar { display: none; }
      .mobile-nav { display: flex; }
      .chapter { padding: 16px; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand">🧬 生物化學期末重點（完整版・醫學中醫2A）</div>
    <div class="search-wrap">
      <input id="searchInput" type="search" placeholder="搜尋關鍵字（如：PFK、GAG、Q循環、G6PD、2,3-BPG）…" />
    </div>
    <button class="btn" id="clearBtn">清除</button>
    <button class="btn" id="themeBtn">🌙 深色</button>
  </header>

  <nav class="mobile-nav" aria-label="手機章節導覽">
    <a href="#ch1">1. 醣類與醣接合物</a>
    <a href="#ch2">2. 酵素調控</a>
    <a href="#ch3">3. 糖解作用</a>
    <a href="#ch4">4. 糖質新生</a>
    <a href="#ch5">5. TCA 循環</a>
    <a href="#ch6">6. 電子傳遞與氧化磷酸化</a>
    <a href="#ch7">7. 肝醣代謝與 PPP</a>
  </nav>

  <div class="layout">
    <aside class="sidebar" aria-label="章節目錄">
      <div class="sidebar-title">章節目錄（共 7 章）</div>
      <a class="nav-btn" href="#ch1">1. 醣類及細胞表面之醣接合物</a>
      <a class="nav-btn" href="#ch2">2. 酵素的調控機制</a>
      <a class="nav-btn" href="#ch3">3. 糖解作用 (Glycolysis)</a>
      <a class="nav-btn" href="#ch4">4. 糖質新生 (Gluconeogenesis)</a>
      <a class="nav-btn" href="#ch5">5. 三羧酸循環 (TCA Cycle)</a>
      <a class="nav-btn" href="#ch6">6. 電子傳遞與氧化磷酸化</a>
      <a class="nav-btn" href="#ch7">7. 肝醣代謝與戊糖磷酸途徑</a>
    </aside>

    <main id="content">
      <div class="status" id="statusBar">已收錄全部 7 章講義完整重點與補充表格。</div>

      <!-- Chapter 1 -->
      <section class="chapter" id="ch1">
        <h2>1. 醣類及細胞表面之醣接合物</h2>
        <div class="meta">Garrett & Grisham 7e 第 7 章｜醫學中醫 2A / 藥學 2F</div>
        <div class="callout">
          <strong>老師強調重點：</strong>名詞最重要（鏡像、表異構、異頭物、呋喃/吡喃、還原端、糖苷鍵）；<strong>GAG（醣胺聚醣）</strong>歷屆國考出現頻率最高；<strong>蔗糖</strong>是常見雙醣中唯一非還原糖；α/β-澱粉酶都只切 α(1→4)；纖維素與幾丁質都是 β(1→4) 直鏈。
        </div>

        <h3>一、分類與基本名詞</h3>
        <ul>
          <li><strong>一般式：</strong>(CH₂O)ₙ；依官能基分<strong>醛醣</strong>（-CHO，如葡萄糖）與<strong>酮醣</strong>（C=O 在中間，如果糖）；再依碳數稱三碳/五碳/六碳醣。</li>
          <li><strong>單醣</strong>（不能再水解）、<strong>寡醣</strong>（2–10 個單醣，如麥芽糖、乳糖、蔗糖）、<strong>多醣</strong>（澱粉、肝醣、纖維素、幾丁質）。</li>
        </ul>

        <h3>二、單醣的立體化學（★）</h3>
        <ul>
          <li><strong>D/L 構型：</strong>Fischer 投影看離羰基最遠的不對稱碳（葡萄糖看 C5），-OH 在右為 D 型、在左為 L 型；人體代謝幾乎都是 D 型。</li>
          <li><strong>環狀結構：</strong>醛+醇→半縮醛；酮+醇→半縮酮。六員環＝吡喃醣（pyranose），五員環＝呋喃醣（furanose）。實際上六員環呈<strong>椅型構象（chair conformation）</strong>。</li>
          <li><strong>變旋（mutarotation）：</strong>水溶液中 α、β 與開鏈型互轉達平衡，D-葡萄糖平衡時約 <strong>2/3 為 β 型</strong>。D 型糖 Haworth 投影口訣：<strong>α 下、β 上</strong>（L 型相反）。</li>
        </ul>
        <div class="table-wrap">
          <table>
            <thead><tr><th>異構物名詞</th><th>定義</th><th>代表例子</th></tr></thead>
            <tbody>
              <tr><td>鏡像異構物 (enantiomers)</td><td>互為鏡像，所有不對稱碳皆相反</td><td>D-葡萄糖 vs L-葡萄糖</td></tr>
              <tr><td>非鏡像異構物 (diastereomers)</td><td>非鏡像的立體異構物</td><td>D-葡萄糖 vs D-半乳糖</td></tr>
              <tr><td>表異構物 (epimers)</td><td>只有「一個」不對稱碳構型不同</td><td>Glc vs Man (<strong>C2</strong>)；Glc vs Gal (<strong>C4</strong>)</td></tr>
              <tr><td>異頭物 (anomers)</td><td>環化後，只差在異頭碳（醛 C1、酮 C2）OH 方向</td><td>α-D-Glc vs β-D-Glc</td></tr>
              <tr><td>結構異構物（易錯！）</td><td>官能基不同，非 epimer 也非 anomer</td><td>D-葡萄糖（醛醣）vs D-果糖（酮醣）</td></tr>
            </tbody>
          </table>
        </div>

        <h3>三、單醣衍生物與還原糖（★必背六種）</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>衍生物</th><th>形成方式</th><th>重點例子</th></tr></thead>
            <tbody>
              <tr><td>糖酸 (sugar acids)</td><td>醛基或末端 -CH₂OH 氧化成 -COOH</td><td>葡萄糖酸、<strong>葡萄糖醛酸（要圈）</strong></td></tr>
              <tr><td>糖醇 (alditols)</td><td>羰基還原成 -OH</td><td>山梨糖醇 (sorbitol)、木糖醇 (xylitol)</td></tr>
              <tr><td>去氧糖 (deoxy sugars)</td><td>-OH 換成 -H</td><td>2-去氧-D-核糖 (DNA)、<strong>鼠李糖（心醣苷 ouabain）</strong>、岩藻糖 (fucose)</td></tr>
              <tr><td>糖酯 (sugar esters)</td><td>接上磷酸</td><td>G6P、ATP/GTP 核糖 5' 位磷酸化</td></tr>
              <tr><td>胺基糖 (amino sugars)</td><td><strong>C2 接胺基</strong></td><td>GlcN、GalN、胞壁酸 (muramic acid)、唾液酸 (sialic acid)</td></tr>
              <tr><td>糖苷 (glycosides)</td><td>異頭碳 -OH 與醇脫水縮合</td><td>糖苷鍵；<strong>紅黴素、鏈黴素</strong>等抗生素含特殊醣</td></tr>
            </tbody>
          </table>
        </div>
        <ul>
          <li><strong>還原糖：</strong>有「自由異頭碳」即可還原 Cu²⁺（<strong>Fehling 反應</strong>）或 Ag⁺（<strong>Tollens 銀鏡反應</strong>）；所有單醣都是還原糖，<strong>蔗糖是非還原糖</strong>（Glc C1 與 Fru C2 都參與鍵結）。</li>
        </ul>

        <h3>四、雙醣、糖苷鍵與臨床</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>雙醣</th><th>組成與鍵結</th><th>還原糖？</th><th>重點</th></tr></thead>
            <tbody>
              <tr><td>麥芽糖 maltose</td><td>Glc α(1→4) Glc</td><td>是</td><td>澱粉消化產物</td></tr>
              <tr><td>乳糖 lactose</td><td>Gal β(1→4) Glc</td><td>是</td><td>由乳糖酶（β-半乳糖苷酶）水解</td></tr>
              <tr><td>蔗糖 sucrose</td><td>Glc α1→β2 Fru</td><td><strong>否</strong></td><td>兩個異頭碳都被用掉</td></tr>
              <tr><td>纖維二糖 cellobiose</td><td>Glc β(1→4) Glc</td><td>是</td><td>纖維素重複單位</td></tr>
              <tr><td>異麥芽糖 isomaltose</td><td>Glc α(1→6) Glc</td><td>是</td><td>支鏈澱粉、肝醣分支點</td></tr>
            </tbody>
          </table>
        </div>
        <ul>
          <li><strong>O-糖苷鍵</strong>接在 -OH（如麥芽糖、Ser/Thr）；<strong>N-糖苷鍵</strong>接在含氮基團（如核苷酸鹼基、Asn 醯胺氮）。</li>
          <li><strong>乳糖不耐症：</strong>斷奶後乳糖酶活性下降（東亞成人常見），未消化乳糖拉水並被大腸菌發酵脹氣腹瀉；診斷用<strong>氫氣呼氣試驗</strong>。不等於牛奶蛋白過敏（後者為免疫反應）。</li>
        </ul>

        <h3>五、多醣與澱粉消化（★）</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>多醣</th><th>單體與鍵結</th><th>分支</th><th>功能與重點</th></tr></thead>
            <tbody>
              <tr><td>直鏈澱粉 amylose</td><td>α-D-Glc α(1→4)</td><td>無</td><td>佔澱粉 10–30%，遇碘<strong>深藍色</strong></td></tr>
              <tr><td>支鏈澱粉 amylopectin</td><td>α(1→4) + α(1→6)</td><td>每 12–30 殘基</td><td>佔澱粉 70–90%，遇碘<strong>紅紫色</strong></td></tr>
              <tr><td>肝醣 glycogen</td><td>α(1→4) + α(1→6)</td><td>每 8–12 殘基（更密）</td><td>動物儲存（肝 10%、肌 1–2%）；非還原端多釋糖快</td></tr>
              <tr><td>纖維素 cellulose</td><td>β-D-Glc β(1→4)</td><td>無</td><td>植物細胞壁，人類無纖維素酶不能消化</td></tr>
              <tr><td>幾丁質 chitin</td><td><strong>N-乙醯-β-D-GlcN</strong> β(1→4)</td><td>無</td><td>甲殼類、昆蟲外骨骼、真菌細胞壁</td></tr>
              <tr><td>右旋葡聚糖 dextran</td><td>α-D-Glc 主要 α(1→6)</td><td>有</td><td>牙菌斑成分、Sephadex 膠體過濾、擴充血容量</td></tr>
              <tr><td>菊醣 inulin</td><td><strong>果糖 β(1→2)</strong></td><td>—</td><td>清除率測腎絲球過濾率 (GFR)</td></tr>
              <tr><td>洋菜醣 agarose</td><td>D-Gal 與 3,6-脫水-L-Gal 交替</td><td>—</td><td>紅藻洋菜成分，做凝膠電泳分離分子</td></tr>
            </tbody>
          </table>
        </div>
        <ul>
          <li><strong>α-澱粉酶</strong>（內切）與 <strong>β-澱粉酶</strong>（外切，一次切下麥芽糖）都只切 <strong>α(1→4)</strong>；分支點 α(1→6) 須靠<strong>去分支酶</strong>。</li>
        </ul>

        <h3>六、GAG、蛋白聚醣與肽聚糖（★★國考最熱）</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>GAG（重複雙醣直鏈）</th><th>組成雙醣</th><th>硫酸化</th><th>分布與重點</th></tr></thead>
            <tbody>
              <tr><td>玻尿酸 hyaluronate</td><td>GlcUA β1→3 GlcNAc</td><td><strong>無</strong></td><td>玻璃體、關節滑液、軟骨；鏈最長（達 25,000 單位）</td></tr>
              <tr><td>硫酸軟骨素 chondroitin sulfate</td><td>GlcUA β1→3 GalNAc</td><td>有</td><td>軟骨、肌腱；aggrecan 主要鏈</td></tr>
              <tr><td>硫酸皮膚素 dermatan sulfate</td><td>IdoUA–GalNAc</td><td>有</td><td>皮膚、血管；黏多醣症堆積</td></tr>
              <tr><td>硫酸角質素 keratan sulfate</td><td>Gal β1→4 GlcNAc</td><td>有</td><td>角膜、軟骨；<strong>唯一不含糖醛酸</strong></td></tr>
              <tr><td>肝素 heparin / 硫酸乙醯肝素</td><td>GlcN α1→4 IdoUA/GlcUA</td><td>有</td><td>肥大細胞、含 <strong>α1→4</strong>、<strong>負電荷密度最高</strong></td></tr>
            </tbody>
          </table>
        </div>
        <ul>
          <li><strong>肝素抗凝血機轉：</strong>特定<strong>五醣序列</strong>結合抗凝血酶 (antithrombin)，加快凝血酶 (IIa) 與 Xa 失活。未分段肝素 (UFH) 抗 IIa/Xa，用 <strong>aPTT</strong> 監測；低分子量肝素 (LMWH，enoxaparin) 主抗 Xa；fondaparinux 為合成五醣。過量用帶正電的<strong>魚精蛋白 (protamine)</strong> 中和；副作用為出血、HIT（肝素引起血小板低下）。</li>
          <li><strong>蛋白聚醣 (proteoglycan)：</strong>蛋白質核心（主角）接多條 GAG 鏈，如「瓶刷」。軟骨 aggrecan 掛在玻尿酸主幹上吸水膨脹避震，由第二型膠原網限制過度膨脹。</li>
          <li><strong>肽聚糖 (peptidoglycan)：</strong>細菌細胞壁以「醣」為主架構：<strong>NAG + NAM</strong>（β1→4 交替），NAM 接四胜肽（<strong>L-Ala、D-異麩醯胺、L-Lys、D-Ala</strong>），革蘭氏陽性菌再以五個甘胺酸 (pentaglycine) 橋交聯。陽性菌壁厚 (~25 nm) 無外膜；陰性菌壁薄 (2–3 nm) 有外膜及 <strong>LPS（脂多醣）</strong>。<strong>溶菌酶</strong>切 NAM-NAG β(1→4)；<strong>青黴素</strong>抑交聯。</li>
        </ul>

        <h3>七、醣蛋白與 ABO 血型（★★）</h3>
        <ul>
          <li><strong>O-連結：</strong>接 <strong>Ser/Thr</strong>（或羥離胺酸）的 -OH；黏蛋白 (mucin) 以 <strong>GalNAc</strong> 接上。</li>
          <li><strong>N-連結：</strong>接 <strong>Asn</strong> 側鏈醯胺氮；分三型：<strong>高甘露糖型 (high mannose)、複合型 (complex)、混合型 (hybrid)</strong>。</li>
          <li><strong>ABO 血型：</strong>基礎為 <strong>H 抗原</strong>（Fuc α1→2 Gal）。A 型加 <strong>GalNAc</strong>；B 型加 <strong>Gal</strong>；O 型僅 H 抗原。<strong>孟買型 (hh)</strong> 連 H 抗原都沒有，驗起來像 O 型但帶抗 H 抗體，只能輸孟買型血。</li>
          <li><strong>近 7 年國考趨勢：</strong>糖苷鍵型式、anomer/epimer 判斷、GAG 組成（肝素/硫酸角質素/玻尿酸）、N-linked 接 Asn 及可接醣胺基酸、ABO 末端單醣、結構 vs 儲存型多醣。</li>
        </ul>

        <div class="summary-box">
          <strong>考前一分鐘：</strong>醛/酮醣看官能基；D/L 看離羰基最遠不對稱碳；epimer 差 1 碳（C2 Man、C4 Gal），anomer 差 C1；蔗糖非還原糖；肝素特定五醣結合抗凝血酶；硫酸角質素無糖醛酸；玻尿酸無硫酸化；N 接 Asn、O 接 Ser/Thr；A 加 GalNAc、B 加 Gal、O 只有 H。
        </div>
      </section>

      <!-- Chapter 2 -->
      <section class="chapter" id="ch2">
        <h2>2. 酵素的調控機制 (Enzyme Regulation)</h2>
        <div class="meta">Garrett & Grisham 7e 第 15 章｜醫學中醫 2A / 藥學 2F</div>
        <div class="callout">
          <strong>老師強調重點：</strong>① <strong>共價修飾效果遠大於異位調節</strong>（荷爾蒙命令優先於微調）；② 異位酵素曲線呈 S 形、用 <strong>K₀.₅</strong> 不用 Km；③ 被磷酸化胺基酸為 <strong>Ser、Thr、Tyr</strong>；④ 分清楚 homotropic（受質活化）與 heterotropic（終產物抑制）。
        </div>

        <h3>一、五種調控方式比較（★）</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>調控方式</th><th>典型調控者</th><th>結果</th><th>多久見效</th></tr></thead>
            <tbody>
              <tr><td>受質多寡</td><td>受質</td><td>改變反應速度 v₀</td><td>立即</td></tr>
              <tr><td>產物抑制</td><td>反應產物</td><td>改變 Vmax 及/或 Km</td><td>立即</td></tr>
              <tr><td>異位調控 (allosteric)</td><td>代謝路徑終產物</td><td>改變 Vmax 及/或 <strong>K₀.₅</strong></td><td>立即</td></tr>
              <tr><td>共價修飾 (covalent)</td><td>另一個酵素</td><td>改變 Vmax 及/或 Km</td><td>立即到數分鐘</td></tr>
              <tr><td>酵素合成或分解</td><td>荷爾蒙或代謝物</td><td>改變酵素的量</td><td>數小時到數天</td></tr>
            </tbody>
          </table>
        </div>

        <h3>二、酶原 (Zymogen) 不可逆活化（★）</h3>
        <ul>
          <li>字尾 <code>-ogen</code> 或字首 <code>pro-</code> 為無活性前驅物，經<strong>有限度蛋白水解</strong>剪斷胜肽鍵而不可逆活化。例如：胰島素原 <strong>proinsulin (86 aa)</strong> 剪掉 C-peptide 成胰島素。</li>
          <li><strong>消化道連鎖：</strong>小腸<strong>腸激酶 (enteropeptidase)</strong> 剪 trypsinogen → <strong>trypsin（總開關）</strong>，trypsin 再活化 chymotrypsinogen、procarboxypeptidase、proelastase 與更多 trypsinogen。</li>
          <li><strong>糜蛋白酶原 (chymotrypsinogen, 245 aa)：</strong>trypsin 在 <strong>Arg15</strong> 剪開成 π-chymotrypsin；再自我消化（Leu13、Tyr146、Asn148）切掉兩個雙胜肽（Ser14-Arg15、Thr147-Asn148），變成由三條鏈（1–13、16–146、149–245）雙硫鍵連結的 <strong>α-chymotrypsin</strong>。</li>
          <li>臨床：急性胰臟炎是酶原在胰臟內提早活化造成自體消化。</li>
        </ul>

        <h3>三、同功酶 (Isozymes) 與臨床酵素（★）</h3>
        <ul>
          <li>催化相同反應、但結構與器官分布不同的酵素群。<strong>LDH（四聚體）</strong>口訣「<strong>1 心 5 肝</strong>」：LDH1 (H₄, 心)、LDH2 (M₁H₃, RBC/腎/腦)、LDH3 (M₂H₂, WBC/腦)、LDH4 (M₃H)、LDH5 (M₄, 肝/骨骼肌)。</li>
          <li><strong>心肌梗塞酵素時間差：</strong><strong>CK-MB</strong> 最快升（1–2 天高峰約 6 倍，2–3 天降）→ <strong>LDH</strong>（第 3 天高峰，持續 1–2 週）→ <strong>HBDH</strong>（更晚、更久，反映 LDH1）。現代臨床第一線為 <strong>troponin</strong>。</li>
          <li><strong>GOT (AST) / GPT (ALT)：</strong>轉胺酶，輔酶 PLP（維生素 B6），肝功能指標。</li>
        </ul>

        <h3>四、異位調節與兩個構形模型（★）</h3>
        <ul>
          <li>多為寡聚體，具協同性，曲線呈 S 形；活化劑左移、抑制劑右移。</li>
          <li><strong>Homotropic（同向）：</strong>受質本身就是調節分子（促進其他受質結合→正協同）。<strong>Heterotropic（異向）：</strong>調節分子與受質不同（終產物回饋抑制）。</li>
        </ul>
        <div class="table-wrap">
          <table>
            <thead><tr><th>項目</th><th>MWC 對稱模型 (concerted)</th><th>KNF 順位模型 (sequential)</th></tr></thead>
            <tbody>
              <tr><td>提出者</td><td>Monod, Wyman, Changeux</td><td>Koshland, Némethy, Filmer</td></tr>
              <tr><td>狀態轉換</td><td>全部次單元同時為 R 或同時為 T（保持對稱）</td><td>可存在混合狀態（有的 R、有的 T）</td></tr>
              <tr><td>配體角色</td><td><strong>構形選擇</strong>（穩定既有 R 或 T）</td><td><strong>誘導契合</strong>（誘導鄰近次單元改變）</td></tr>
              <tr><td>可解釋範圍</td><td>正協同性</td><td>正協同性與<strong>負協同性</strong></td></tr>
            </tbody>
          </table>
        </div>

        <h3>五、共價修飾：磷酸化與其他修飾（★★）</h3>
        <ul>
          <li><strong>激酶 (kinase)</strong> 用 ATP 加磷酸在 <strong>Ser、Thr、Tyr</strong> 的 -OH；<strong>磷酸酶 (phosphatase)</strong> 水解移除。</li>
          <li><strong>激酶分類：</strong>Ser/Thr 激酶（PKA、PKG、PKC、Ca²⁺-calmodulin 依賴激酶、MAP 激酶）；雙特異性 Ser/Thr/Tyr 激酶（MAPKK 如 MEK）；Tyr 激酶（src、受體型 RTK 如 EGF/PDGF 受體）。</li>
          <li><strong>PKA（最常考）：</strong>R₂C₂ 四聚體（約 170 kD）；每個 R 結合 <strong>2 個 cAMP（共 4 個）</strong>，R 上的<strong>假受質序列 (pseudosubstrate)</strong> 讓開，放出活化的 <strong>C 次單元單體</strong>（內部空間調控）。</li>
        </ul>
        <div class="table-wrap">
          <table>
            <thead><tr><th>其他共價修飾（Table 15.4）</th><th>被修飾胺基酸</th><th>加上什麼</th></tr></thead>
            <tbody>
              <tr><td>腺苷醯化 (adenylylation)</td><td>Tyr</td><td>ATP 上的 <strong>AMP</strong></td></tr>
              <tr><td>尿苷醯化 (uridylylation)</td><td>Tyr</td><td>UTP 上的 <strong>UMP</strong></td></tr>
              <tr><td>ADP-核糖化 (ADP-ribosylation)</td><td>Arg</td><td>NAD⁺ 上的 <strong>ADP-ribose</strong></td></tr>
              <tr><td>甲基化 (methylation)</td><td>Glu</td><td>SAM 的甲基</td></tr>
              <tr><td>氧化還原</td><td>Cys</td><td>雙硫鍵 / 兩個 -SH</td></tr>
              <tr><td>乙醯化 (acetylation)</td><td>Lys</td><td>乙醯 CoA 的乙醯基（組蛋白鬆開利於表現）</td></tr>
            </tbody>
          </table>
        </div>

        <h3>六、經典範例：肝醣磷酸化酶 (GP)</h3>
        <ul>
          <li>切非還原端產生 G1P。異位調控：<strong>AMP 活化</strong>（推向 R）、<strong>ATP / G6P 抑制</strong>（推向 T）；葡萄糖與咖啡因也推向 T。</li>
          <li>共價修飾：磷酸化酶激酶將 GPb 磷酸化（Ser14）成 <strong>GPa（活化、對異位分子不再敏感）</strong>；PP1 去磷酸化回 GPb。結論：<strong>共價修飾勝過異位調節</strong>。</li>
          <li>級聯放大：腎上腺素/升糖素 → adenylyl cyclase → cAMP → PKA → 磷酸化酶激酶 → GPa → G1P。</li>
        </ul>

        <div class="summary-box">
          <strong>考前一分鐘：</strong>改數量慢、改活性快；LDH「1 心 5 肝」；異位酵素 S 形用 K₀.₅；MWC 對稱選擇、KNF 順位誘導；PKA R₂C₂ 由 cAMP 結合 R 放出 C；磷酸化接 Ser/Thr/Tyr；GP 磷酸化成 a 型勝過 AMP 異位調節。
        </div>
      </section>

      <!-- Chapter 3 -->
      <section class="chapter" id="ch3">
        <h2>3. 糖解作用 (Glycolysis)</h2>
        <div class="meta">Garrett & Grisham 7e 第 18 章｜醫學中醫 2A / 營養藥妝 2C</div>
        <div class="callout">
          <strong>老師強調重點：</strong>1 個葡萄糖 → 2 個丙酮酸，淨得 <strong>2 ATP + 2 NADH</strong>（細胞質、無氧）。第 1、3、10 步不可逆（調控點），<strong>PFK（第 3 步）為 committed step</strong>；G6P 為代謝分支點；高能分子為 <strong>1,3-BPG 與 PEP</strong>。
        </div>

        <h3>一、十個反應一覽（含 ΔG 數值・Table 18.1）</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>步</th><th>反應</th><th>酵素</th><th>ΔG (kJ/mol) / 重點</th></tr></thead>
            <tbody>
              <tr><td>1</td><td>Glc + ATP → G6P + ADP</td><td>Hexokinase（肝/β細胞 Glucokinase）</td><td><strong>-33.9</strong>；不可逆；priming</td></tr>
              <tr><td>2</td><td>G6P ⇌ F6P</td><td>Phosphoglucoisomerase</td><td>≈ 0；醛醣變酮醣</td></tr>
              <tr><td>3</td><td>F6P + ATP → F1,6BP + ADP</td><td><strong>PFK</strong></td><td><strong>-18.8</strong>；不可逆；committed step</td></tr>
              <tr><td>4</td><td>F1,6BP ⇌ DHAP + G3P</td><td>Fructose bisphosphate aldolase</td><td>≈ 0；六碳切兩三碳</td></tr>
              <tr><td>5</td><td>DHAP ⇌ G3P</td><td>Triose phosphate isomerase (TPI)</td><td>≈ 0；DHAP 亦可轉甘油骨架</td></tr>
              <tr><td>6</td><td>G3P + NAD⁺ + Pi ⇌ 1,3-BPG + NADH</td><td>G3PDH</td><td>≈ 0；產高能分子與 NADH；<strong>砷酸</strong>在此破壞</td></tr>
              <tr><td>7</td><td>1,3-BPG + ADP ⇌ 3PG + ATP</td><td>Phosphoglycerate kinase</td><td>≈ 0；收支平衡（×2）</td></tr>
              <tr><td>8</td><td>3PG ⇌ 2PG</td><td>Phosphoglycerate mutase</td><td>≈ 0；磷酸 C3→C2</td></tr>
              <tr><td>9</td><td>2PG ⇌ PEP + H₂O</td><td>Enolase</td><td>≈ 0；<strong>氟離子 (F⁻)</strong> 抑制</td></tr>
              <tr><td>10</td><td>PEP + ADP → Pyruvate + ATP</td><td><strong>Pyruvate kinase (PK)</strong></td><td><strong>-23.0</strong>；不可逆；需 Mg²⁺（×2）</td></tr>
            </tbody>
          </table>
        </div>

        <h3>二、關鍵酵素與毒物/旁路細節</h3>
        <ul>
          <li><strong>Hexokinase I–III vs Glucokinase (IV)：</strong>前者 Km 低（親和力高）、受 G6P 回饋抑制；後者存在肝臟與胰臟 β 細胞，<strong>Km 高（血糖感測器）、不受 G6P 抑制</strong>。</li>
          <li><strong>2,3-BPG 旁路（紅血球）：</strong>1,3-BPG 可轉 <strong>2,3-BPG</strong>（紅血球約 4–5 mM，其他細胞微量）再回 3PG，此旁路不產 ATP，用來降低血紅素對氧的親和力。</li>
          <li><strong>砷酸鹽 (AsO₄³⁻)：</strong>取代 Pi 被 G3PDH 誤用成 1-arseno-3-PG，自發水解跳過第 7 步少產 ATP。<strong>氟化鈉 (NaF)：</strong>抽血<strong>灰頭管</strong>抑制 enolase 防紅血球耗糖。</li>
          <li><strong>GLUT 轉運蛋白：</strong><strong>GLUT2</strong>（肝、β 細胞，雙向大容量）；<strong>GLUT4</strong>（骨骼肌、心肌、脂肪，胰島素調控移至膜上）。</li>
        </ul>

        <h3>三、丙酮酸去向與發酵（再生 NAD⁺）</h3>
        <ul>
          <li><strong>有氧：</strong>進粒線體 → 乙醯 CoA → TCA → 電子傳遞鏈。</li>
          <li><strong>缺氧（動物）：</strong>丙酮酸 → 乳酸（LDH，消耗 NADH <strong>再生 NAD⁺</strong>）。例：<strong>冬眠烏龜</strong>靠糖解產乳酸，龜殼釋礦物質中和。</li>
          <li><strong>缺氧（酵母菌）：</strong>丙酮酸 → 乙醛 → 乙醇 + CO₂。</li>
        </ul>

        <h3>四、調控總表（★★）</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>酵素</th><th>異位活化</th><th>異位抑制</th><th>共價修飾（肝臟）</th></tr></thead>
            <tbody>
              <tr><td>Hexokinase I–III</td><td>—</td><td>G6P（產物抑制）</td><td>胰島素促進表現</td></tr>
              <tr><td><strong>PFK（最重要）</strong></td><td><strong>F2,6BP、AMP</strong></td><td><strong>ATP、citrate、H⁺</strong></td><td>受 F2,6BP 間接受升糖素控制</td></tr>
              <tr><td>Pyruvate kinase</td><td>F1,6BP（前饋）、AMP</td><td>ATP、acetyl-CoA、alanine</td><td><strong>去磷酸化（胰島素）＝開</strong>；磷酸化（升糖素/PKA）＝關</td></tr>
            </tbody>
          </table>
        </div>

        <h3>五、其他單醣進入糖解與臨床連結</h3>
        <ul>
          <li><strong>果糖：</strong>肝臟經果糖激酶 → F1P → aldolase B 切成 DHAP + 甘油醛，<strong>繞過 PFK</strong> 易致肝脂肪堆積。</li>
          <li><strong>甘露糖：</strong>hexokinase → M6P → F6P。<strong>半乳糖：</strong>Leloir 路徑 → G1P → G6P。<strong>甘油：</strong>→ DHAP。</li>
          <li><strong>瓦氏效應 (Warburg effect)：</strong>癌細胞有氧下仍大量進行糖解（達正常 200 倍），為了快速取得 NADPH 與核糖-5-P；用 <strong>FDG</strong> 做 PET 追蹤腫瘤。</li>
          <li><strong>糖化與 AGEs：</strong>糖解 DHAP 會產生強效糖化劑<strong>甲基乙二醛 (methylglyoxal)</strong>（佔糖解通量 0.4%），修飾 Cys/Arg/Lys 造成老化、糖尿病併發症；靠 <strong>glyoxalase 系統（GLO1/GLO2 + 穀胱甘肽）</strong>轉成 D-乳酸排出。</li>
          <li><strong>低血糖：</strong>腦最先受影響（頭痛、混亂、抽搐、昏迷），身體降胰島素、升升糖素與腎上腺素搶救。</li>
        </ul>

        <div class="summary-box">
          <strong>考前一分鐘：</strong>糖解淨 2 ATP + 2 NADH；不可逆三步 HK、PFK、PK；F2,6BP 活化 PFK、抑 FBP-1；胰島素去磷酸化開糖解、升糖素磷酸化關糖解；紅血球 2,3-BPG 旁路；灰頭管 NaF 抑 enolase；果糖繞過 PFK。
        </div>
      </section>

      <!-- Chapter 4 -->
      <section class="chapter" id="ch4">
        <h2>4. 糖質新生作用 (Gluconeogenesis)</h2>
        <div class="meta">Garrett & Grisham 7e 第 22 章｜醫學中醫 2A / 藥學 2F</div>
        <div class="callout">
          <strong>基本數據與原則：</strong>建議每日熱量 <strong>蛋白 12–15%、脂質 30–35%、醣 50–55%</strong>。人一天消耗 ~160 g 葡萄糖（75% 給腦），體液僅 ~20 g、肝醣 ~180–200 g。<strong>借 7 步、換 3 步、用 4 酵素</strong>，非糖解直接逆行（避免 ΔG &gt; 0 與浪費 ATP）。
        </div>

        <h3>一、地點與原料（★）</h3>
        <ul>
          <li><strong>地點：</strong>主要在<strong>肝臟</strong>（一夜空腹 ~90%）與<strong>腎臟</strong>（一夜 ~10%，禁食 48 hr 以上達 ~40%）；<strong>小腸</strong>亦可做少量。肌肉與腦缺乏 <strong>glucose 6-phosphatase</strong>，不做糖質新生。</li>
          <li><strong>可用原料：</strong>丙酮酸、乳酸（Cori 循環）、甘油（→DHAP）、生糖胺基酸、所有 TCA 中間產物。</li>
          <li><strong>不能淨合成糖：</strong>脂肪酸、<strong>Leucine、Lysine</strong>（生酮性胺基酸，只產生 acetyl-CoA）。</li>
        </ul>

        <h3>二、三道繞道（四個酵素）</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>取代糖解步驟</th><th>糖質新生酵素</th><th>位置</th><th>關鍵機制與輔因子</th></tr></thead>
            <tbody>
              <tr><td>第 10 步 (PK)</td><td>① <strong>Pyruvate carboxylase (PC)</strong><br>② <strong>PEP carboxykinase (PEPCK)</strong></td><td>① 粒線體基質<br>② 粒線體或細胞質</td><td>PC 需 <strong>biotin</strong>（接 Lys；生蛋白 <strong>avidin</strong> 結合）、ATP、HCO₃⁻；<strong>OAA 轉成蘋果酸出粒線體</strong>。PEPCK 用 GTP + 脫羧（移除 PC 加的 CO₂）</td></tr>
              <tr><td>第 3 步 (PFK-1)</td><td>③ <strong>Fructose 1,6-bisphosphatase (FBP-1)</strong></td><td>細胞質</td><td>水解 F1,6BP→F6P（肝 ΔG ≈ -8.6 kJ/mol）</td></tr>
              <tr><td>第 1 步 (HK/GK)</td><td>④ <strong>Glucose 6-phosphatase (G6Pase)</strong></td><td>內質網 (ER)</td><td>T1 送 G6P 進 ER，<strong>phosphohistidine</strong> 親核攻擊水解，T2/T3 送 Glc 與 Pi 出來，GLUT2 入血（缺 Ib/Ia 為肝醣儲積症）</td></tr>
            </tbody>
          </table>
        </div>

        <h3>三、能量花費與 Cori 循環</h3>
        <ul>
          <li>從 2 個丙酮酸造 1 個葡萄糖：消耗 <strong>4 ATP + 2 GTP + 2 NADH</strong>（共 6 個高能磷酸鍵）。</li>
          <li><strong>Cori 循環：</strong>肌肉缺氧糖解產乳酸（賺 2 ATP）→ 血液 → 肝臟氧化回丙酮酸再造糖（花 6 個高能磷酸鍵）→ 葡萄糖回肌肉。</li>
        </ul>

        <h3>四、調控與糖尿病治療（★★）</h3>
        <ul>
          <li><strong>異位調控：</strong>PC 受 <strong>acetyl-CoA</strong> 活化；FBP-1 受 <strong>citrate 活化、AMP 與 F2,6BP 抑制</strong>（F2,6BP 會增強 AMP 抑制）；G6Pase 為受質層級控制。</li>
          <li><strong>雙功能酵素 PFK-2 / F-2,6-BPase：</strong>N 端為 PFK-2、C 端為 F-2,6-BPase。空腹升糖素→cAMP→PKA <strong>磷酸化 (Ser32)</strong> → 關 PFK-2、開 F-2,6-BPase → <strong>F2,6BP 下降</strong> → 糖質新生加快。</li>
          <li><strong>升糖素三招：</strong>① 降 F2,6BP；② PKA 磷酸化關肝臟 PK；③ 經 CREB 增加 PEPCK 基因表現。</li>
          <li><strong>糖尿病藥物與抑制劑：</strong><strong>Metformin（二甲雙胍）</strong>促周邊攝糖、抑肝臟糖質新生與肝醣分解。其他抑制劑：<strong>3-mercaptopicolinate、hydrazine</strong>（抑 PEPCK）；<strong>綠原酸 (chlorogenic acid)、S-3483</strong>（抑 G6Pase 系統運送蛋白）。</li>
        </ul>

        <div class="summary-box">
          <strong>考前一分鐘：</strong>肝腎造糖、肌肉腦不行；脂肪酸/Leu/Lys 不能淨造糖；借七換三用四酶；PC 需 biotin、OAA 以蘋果酸出粒線體；PEPCK 用 GTP 脫羧；造 1 葡萄糖花 4 ATP + 2 GTP + 2 NADH；升糖素降 F2,6BP 開糖質新生。
        </div>
      </section>

      <!-- Chapter 5 -->
      <section class="chapter" id="ch5">
        <h2>5. 三羧酸循環 (TCA Cycle)</h2>
        <div class="meta">Garrett & Grisham 7e 第 19 章｜醫學中醫 2A / 藥學 2F</div>
        <div class="callout">
          <strong>老師強調重點：</strong>在粒線體基質進行（唯一例外：<strong>succinate dehydrogenase 嵌在內膜＝Complex II</strong>）。不直接耗 O₂；<strong>CO₂ 來自氧化脫羧，H₂O 來自電子傳遞鏈</strong>。動物體內 <strong>acetyl-CoA 不能變回葡萄糖</strong>。
        </div>

        <h3>一、PDH 複合體與五個輔酶（★★必背）</h3>
        <ul>
          <li>反應：Pyruvate + CoA-SH + NAD⁺ → Acetyl-CoA + CO₂ + NADH + H⁺（ΔG°' = -33.4 kJ/mol，不可逆）。</li>
          <li><strong>E1</strong> (TPP)：脫羧形成 HETPP（TPP 噻唑環 C2 去質子化作 ylide、電子槽）→ 轉給硫辛醯胺。<strong>E2</strong> (硫辛醯胺接 Lys、CoA)：<strong>生成 acetyl-CoA</strong>。<strong>E3</strong> (FAD、NAD⁺)：<strong>生成 NADH</strong>。</li>
          <li>五輔酶：<strong>TPP (B₁)、硫辛醯胺（非維生素）、CoA (B₅ 泛酸)、FAD (B₂)、NAD⁺ (B₃)</strong>。</li>
          <li>臨床：B₁ 缺乏致 <strong>Wernicke-Korsakoff 症候群</strong>；<strong>E1 缺陷</strong>為最常見先天性乳酸中毒（X 連鎖顯性）。</li>
        </ul>

        <h3>二、八個反應與自由能表（Table 19.1）</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>步</th><th>酵素</th><th>ΔG°' (kJ/mol)</th><th>ΔG (kJ/mol)</th><th>產物 / 重點</th></tr></thead>
            <tbody>
              <tr><td>1</td><td>Citrate synthase</td><td>-31.4</td><td><strong>-53.9</strong></td><td>縮合 (OAA+AcCoA→Citrate)；調控點</td></tr>
              <tr><td>2</td><td>Aconitase</td><td>+6.7</td><td>+0.8</td><td>脫水再加水；含 Fe-S；<strong>氟乙酸</strong>轉氟檸檬酸抑制</td></tr>
              <tr><td>3</td><td>Isocitrate dehydrogenase (IDH)</td><td>-8.4</td><td><strong>-17.5</strong></td><td>氧化脫羧（第 1 個 CO₂、NADH）；調控點</td></tr>
              <tr><td>4</td><td>α-KGDH complex</td><td>-30.0</td><td><strong>-43.9</strong></td><td>氧化脫羧（第 2 個 CO₂、NADH）；調控點</td></tr>
              <tr><td>5</td><td>Succinyl-CoA synthetase</td><td>-3.3</td><td>≈ 0</td><td>唯一受質層次磷酸化（<strong>GTP/ATP</strong>）</td></tr>
              <tr><td>6</td><td>Succinate dehydrogenase</td><td>+0.4</td><td>≈ 0</td><td>內膜＝Complex II；產 <strong>FADH₂</strong></td></tr>
              <tr><td>7</td><td>Fumarase</td><td>-3.8</td><td>≈ 0</td><td>延胡索酸反式加水→L-蘋果酸</td></tr>
              <tr><td>8</td><td>Malate dehydrogenase (MDH)</td><td><strong>+29.7</strong></td><td>≈ 0</td><td>產 NADH；靠步驟 1 拉動</td></tr>
            </tbody>
          </table>
        </div>
        <ul>
          <li><strong>一圈產物：</strong>2 CO₂ + 3 NADH + 1 FADH₂ + 1 GTP。<strong>每葡萄糖（兩圈+糖解+PDH）：</strong>10 NADH + 2 FADH₂ + 4 ATP 當量（共 24 e⁻）。G&G 第 20 章採 2.7/1.6 → <strong>32–34 ATP</strong>；舊制 3/2 → 最多 38 ATP。</li>
          <li><strong>碳追蹤：</strong>第一圈 CO₂ 來自 OAA；乙醯基<strong>羰基碳</strong>第二圈放出；<strong>甲基碳</strong>前兩圈保留，第三圈起每圈放出一半。</li>
          <li><strong>α-KGDH（PDH 雙胞胎）：</strong>E. coli 中 E1 (24 次單元)、E2 (24)、E3 (12，與 PDH 相同)，用同樣五輔酶。受 <strong>AMP / Ca²⁺ 活化、NADH 與 succinyl-CoA 抑制</strong>（不受磷酸化調控）。</li>
          <li><strong>砷中毒比較：</strong>三價<strong>亞砷酸鹽 (arsenite)</strong> 抓 E2 上還原態硫辛醯基的 -SH，阻斷 PDH 與 α-KGDH，解毒用 <strong>BAL（二巰基丙醇）</strong>。五價<strong>砷酸鹽 (arsenate)</strong> 干擾糖解 G3PDH。</li>
        </ul>

        <h3>三、生合成、回補與蘋果酸酶（★）</h3>
        <ul>
          <li><strong>生合成出口：</strong>α-KG → Glu/Gln/Pro/Arg；Succinyl-CoA + Gly → 紫質/heme；OAA → Asp/PEP（糖質新生）；檸檬酸 → 細胞質 acetyl-CoA（脂肪酸/固醇）。</li>
          <li><strong>回補反應 (anaplerotic)：</strong>最重要為 <strong>pyruvate carboxylase (PC)</strong>（粒線體、生物素、acetyl-CoA 絕對需求）。奇數碳脂肪酸/Val/Ile → propionyl-CoA（需生物素）→ methylmalonyl-CoA（需 <strong>B₁₂</strong>）→ succinyl-CoA。</li>
          <li><strong>PEPC vs PEPCK：</strong>PEP carboxylase (PEPC) 屬於回補，<strong>動物沒有</strong>；PEPCK 傾向生成 PEP（糖質新生）。</li>
          <li><strong>蘋果酸酶 (malic enzyme)：</strong>ME1（細胞質 NADP⁺）、ME2（粒線體 NAD⁺/NADP⁺）、ME3（粒線體 NADP⁺）。蘋果酸 → 丙酮酸產生 <strong>NADPH</strong>。</li>
        </ul>

        <h3>四、調控與乙醛酸循環</h3>
        <ul>
          <li><strong>PDH 共價修飾：</strong>PDK <strong>磷酸化 E1α ＝關</strong>（受高 ATP/NADH/AcCoA 活化，受丙酮酸/ADP 抑制）；PDP <strong>去磷酸化＝開</strong>（受 <strong>Ca²⁺</strong>、胰島素活化）。</li>
          <li><strong>乙醛酸循環（植物萌發種子/細菌，哺乳類無）：</strong>特有酵素 <strong>isocitrate lyase</strong> 與 <strong>malate synthase</strong>，不放 CO₂，每圈用 2 個 acetyl-CoA 淨合成四碳糖前驅物。分工：脂質體（脂解）→ <strong>乙醛酸循環體</strong>（β-氧化＋乙醛酸途徑→琥珀酸）→ <strong>粒線體</strong>（借用 succinate DH、fumarase、MDH→OAA）→ 細胞質（糖質新生→蔗糖）。</li>
        </ul>

        <div class="summary-box">
          <strong>考前一分鐘：</strong>PDH 五輔酶 TPP/硫辛醯胺/CoA/FAD/NAD⁺；AcCoA 在 E2、NADH 在 E3；調控點 citrate synthase/IDH/α-KGDH；亞砷酸鹽抓 E2 硫辛醯基解毒 BAL；乙醛酸循環兩酶 isocitrate lyase + malate synthase。
        </div>
      </section>

      <!-- Chapter 6 -->
      <section class="chapter" id="ch6">
        <h2>6. 電子傳遞與氧化磷酸化</h2>
        <div class="meta">Garrett & Grisham 7e 第 20 章｜醫學中醫 2A / 藥學 2F</div>
        <div class="callout">
          <strong>核心原則：</strong>地點在粒線體內膜。電子由還原電位低（負）往高（正）單向流動：<code>NADH → I → Q → III → Cyt c → IV → O₂</code>；<code>FADH₂ → II → Q → III → Cyt c → IV → O₂</code>。<strong>打質子數：I=4、II=0、III=4、IV=2</strong>（NADH=10 H⁺，FADH₂=6 H⁺）。
        </div>

        <h3>一、還原電位半反應表（Table 19-2）</h3>
        <p style="font-size:0.9rem;margin:4px 0;">公式：<code>ΔG°' = -nFΔE°'</code>。NADH → O₂：<code>ΔE°' = 0.816 - (-0.32) = 1.136 V</code>，<code>ΔG°' ≈ -219 kJ/mol</code>。</p>
        <div class="table-wrap">
          <table>
            <thead><tr><th>半反應（還原方向）</th><th>E°' (V)</th><th>半反應（還原方向）</th><th>E°' (V)</th></tr></thead>
            <tbody>
              <tr><td>NAD⁺ + H⁺ + 2e⁻ → NADH</td><td>-0.320</td><td>Cyt c (Fe³⁺) + e⁻ → Fe²⁺</td><td>+0.254</td></tr>
              <tr><td>FMN + 2H⁺ + 2e⁻ → FMNH₂</td><td>-0.30</td><td>Cyt a (Fe³⁺) + e⁻ → Fe²⁺</td><td>+0.29</td></tr>
              <tr><td>Ubiquinone → Ubiquinol</td><td>+0.045</td><td>Cyt a₃ (Fe³⁺) + e⁻ → Fe²⁺</td><td>+0.35</td></tr>
              <tr><td>Cyt b (Fe³⁺) + e⁻ → Fe²⁺</td><td>+0.077</td><td>½ O₂ + 2H⁺ + 2e⁻ → H₂O</td><td>+0.8166</td></tr>
              <tr><td>Cyt c₁ (Fe³⁺) + e⁻ → Fe²⁺</td><td>+0.22</td><td>(pH 7 氫半電池參考值)</td><td>-0.421</td></tr>
            </tbody>
          </table>
        </div>

        <h3>二、四個複合體與四個黃素蛋白入口</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>成員</th><th>輔基 / 特徵</th><th>質子與 ΔG°'</th></tr></thead>
            <tbody>
              <tr><td>Complex I (FP1)</td><td>FMN、Fe-S（NADH→FMN→Fe-S→Q）</td><td>4 H⁺ / -69.5 kJ/mol</td></tr>
              <tr><td>Complex II (FP2)</td><td>共價 FAD、Fe-S、heme b₅₆₀（即 succinate DH）</td><td><strong>0 H⁺</strong> / ΔE°' 僅 0.029 V</td></tr>
              <tr><td>FP3 (ETF)</td><td>FAD、Fe-S（脂肪酸 β-氧化入口→Q）</td><td>跳過 Complex I</td></tr>
              <tr><td>FP4 (G3PDH)</td><td>FAD、Fe-S（甘油磷酸穿梭入口→Q）</td><td>跳過 Complex I</td></tr>
              <tr><td>Complex III</td><td>heme b_L、b_H、c₁、<strong>Rieske Fe-S</strong>（2Fe-2S 接 2 His）</td><td>4 H⁺ / -36.7 kJ/mol</td></tr>
              <tr><td>Cytochrome c</td><td>膜間腔水溶性、單次單元、heme c（2 Cys 共價接）</td><td>1 e⁻ 攜帶者</td></tr>
              <tr><td>Complex IV</td><td>heme a、a₃、<strong>Cu_A、Cu_B（無 Fe-S！）</strong></td><td>2 H⁺ / -112 kJ/mol</td></tr>
            </tbody>
          </table>
        </div>
        <ul>
          <li><strong>Q 循環（Complex III）：</strong><code>b_L = b₅₆₆ (-0.100 V)</code>，<code>b_H = b₅₆₂ (+0.050 V)</code>。前半圈：第一個 QH₂ 在 Q_p 位丟 2 H⁺ 到膜間腔，1 e⁻ 走 Rieske→c₁→cyt c，另 1 e⁻ 走 b_L→b_H→Q_n 位的 Q 成半醌。後半圈：第二個 QH₂ 再放 2 H⁺，b_H 還原 Q_n 位半醌並從基質取 2 H⁺ 成 QH₂。淨結果：基質取 2 H⁺、膜間腔放 4 H⁺。</li>
          <li><strong>Heme 區別：</strong>heme b（基本型）；heme c（2 Cys 共價連蛋白）；heme a（多異戊二烯長鏈與甲醯基）。</li>
        </ul>

        <h3>三、化學滲透與 ATP Synthase (Complex V)</h3>
        <ul>
          <li><strong>Mitchell (1961)：</strong>質子動力 (pmf) ＝ ΔpH（基質鹼）＋ Δψ（基質負）。</li>
          <li><strong>F₁ (α₃β₃γδε，基質側催化)：</strong>α₃β₃ 為 stator，γδε 為 rotor。<strong>F₀ (a、b、c；o＝oligomycin)：</strong>a/b 為 stator，c 環為 rotor（轉 1 圈產 3 ATP）。物種 c 環數：<strong>脊椎動物/牛＝8</strong>、酵母/大腸桿菌＝10、<em>I. tartaricus</em>＝11、菠菜＝14、<em>S. platensis</em>＝15。</li>
          <li><strong>Boyer 結合改變機制：</strong>L (Loose 抓 ADP+Pi) → T (Tight 合成 ATP) → O (Open 釋放 ATP)。</li>
          <li><strong>質子花費與 P/O 比：</strong>脊椎動物 8/3 ≈ <strong>2.7 H⁺/ATP</strong>，加運 Pi/ATP 交換花 <strong>1 H⁺</strong> ＝ <strong>3.7 H⁺/ATP</strong>（ATP synthasome 複合體）。<strong>P/O：NADH = 10/3.7 ≈ 2.7，FADH₂ = 6/3.7 ≈ 1.6</strong>（舊值 3 與 2）。</li>
        </ul>

        <h3>四、抑制劑、去耦劑與膜運輸系統</h3>
        <ul>
          <li><strong>抑制劑：</strong>Complex I（rotenone、amytal、demerol、<strong>MPTP→MPP⁺ 類巴金森</strong>）；Complex III（antimycin A）；Complex IV（CN⁻/N₃⁻ 結合 <strong>Fe³⁺</strong>；CO 結合 <strong>Fe²⁺</strong>）；ATP synthase（aurovertin 抑 F₁；<strong>oligomycin</strong>/venturicidin/DCCD 抑 F₀，呼吸控制）；<strong>atractyloside</strong> 抑 ATP-ADP 交換。阻斷點前全還原、後全氧化。</li>
          <li><strong>去耦劑：</strong>DNP、dicumarol、FCCP、<strong>高劑量阿斯匹靈</strong>、棕色脂肪 <strong>UCP1 (thermogenin)</strong>。消散梯度 → 電子照走、ATP 減少、能量變熱。</li>
        </ul>
        <div class="table-wrap">
          <table>
            <thead><tr><th>粒線體膜運輸系統（6 大）</th><th>進基質</th><th>出基質</th></tr></thead>
            <tbody>
              <tr><td>ADP/ATP carrier (ANT)</td><td>ADP³⁻</td><td>ATP⁴⁻</td></tr>
              <tr><td>Phosphate translocase (antiport)</td><td>H₂PO₄⁻</td><td>OH⁻</td></tr>
              <tr><td>Phosphate translocase (symport)</td><td>HPO₄²⁻ + 2 H⁺</td><td>—</td></tr>
              <tr><td>Pyruvate transport</td><td>丙酮酸</td><td>OH⁻</td></tr>
              <tr><td>Dicarboxylate transport</td><td>琥珀酸、蘋果酸、延胡索酸</td><td>Pi、琥珀酸、蘋果酸、延胡索酸</td></tr>
              <tr><td>Tricarboxylate transport</td><td>檸檬酸、異檸檬酸</td><td>檸檬酸、異檸檬酸、二羧酸、PEP</td></tr>
            </tbody>
          </table>
        </div>

        <h3>五、穿梭系統與 ROS 清除</h3>
        <ul>
          <li><strong>甘油磷酸穿梭（骨骼肌/腦、不可逆）：</strong>經 FP4 進 Q，1.6 ATP → 總產量 <strong>32 ATP</strong>。</li>
          <li><strong>蘋果酸-天門冬胺酸穿梭（肝/腎/心、可逆）：</strong>進 Complex I，2.7 ATP → 總產量 <strong>34.2 ATP</strong>。</li>
          <li><strong>ROS 鏈：</strong>O₂ + e⁻ → 超氧化物 O₂•⁻（+ NO → <strong>過氧亞硝酸根 ONOO⁻</strong>）→ H₂O₂ →（Fe²⁺）羥自由基 •OH。</li>
          <li><strong>抗氧化物：</strong>非酵素（<strong>穀胱甘肽 GSH、維生素 C、E、尿酸</strong>）；酵素接力（G6PD 產 NADPH → <strong>glutathione reductase</strong> 還原 GSSG 成 2 GSH → <strong>glutathione peroxidase</strong> 清 H₂O₂ 成 2 H₂O）。</li>
        </ul>

        <div class="summary-box">
          <strong>考前一分鐘：</strong>打質子 I=4, III=4, IV=2, II=0；Complex IV 無 Fe-S 用銅；Q 循環基質取 2H⁺ 膜間放 4H⁺；脊椎動物 c 環 8 個→3.7 H⁺/ATP→P/O 2.7/1.6；穿梭 32 vs 34.2 ATP；DNP/UCP1 去耦產熱。
        </div>
      </section>

      <!-- Chapter 7 -->
      <section class="chapter" id="ch7">
        <h2>7. 肝醣代謝與戊糖磷酸途徑 (PPP)</h2>
        <div class="meta">Garrett & Grisham 7e 第 22 章｜醫學中醫 2A / 藥學 2F</div>

        <h3>一、存量與澱粉消化流程</h3>
        <ul>
          <li><strong>骨骼肌：</strong>~400 g（1–2%，<strong>缺 G6Pase 只能自己用</strong>）。<strong>肝臟：</strong>~100 g（10%，維持血糖 10–18 hr / 課本寫至多 24 hr）。</li>
          <li><strong>消化流程：</strong>口腔（唾液 α-amylase → 澱粉糊精）→ 胃（低 pH 停擺）→ 小腸腔（胰臟 α-amylase → 麥芽糖/異麥芽糖/麥芽三糖）→ 小腸刷狀緣（maltase、isomaltase、lactase、sucrase、trehalase → 單醣入肝）。</li>
        </ul>

        <h3>二、肝醣分解、合成與 Glycogenin</h3>
        <ul>
          <li><strong>分解（磷酸解）：</strong><strong>glycogen phosphorylase</strong>（輔酶 <strong>PLP</strong>）從非還原端切 α(1→4) 產 G1P，切到離分支點 4 個殘基停（極限糊精）。<strong>去分支酶</strong> 2 種活性：① 搬 3 個 Glc；② 水解 α(1→6) 放出<strong>游離 Glc</strong>（G1P:Glc ≈ 8:1）。</li>
          <li><strong>合成：</strong>G1P + UTP → <strong>UDP-glucose</strong> + PPi（PPi 水解推動）。引子 <strong>glycogenin</strong>（37 kD 二聚體）在 <strong>Tyr194</strong> 用 8 個 UDP-glucose <strong>自我醣化</strong>。<strong>glycogen synthase</strong> 延長 α(1→4)；<strong>分支酶</strong>切 6–7 殘基接成 α(1→6)。</li>
        </ul>

        <h3>三、荷爾蒙調控與組織差異（★★）</h3>
        <ul>
          <li><strong>相反開關：</strong><strong>Phosphorylase 磷酸化＝活化；GS 磷酸化＝不活化</strong>。PP1 去磷酸化剛好讓 GP 關、GS 開。</li>
          <li><strong>異位調控：</strong>GP 被 ATP/G6P 抑制、游離 Glc（僅肝臟）抑制、<strong>AMP（肌肉）活化</strong>；G6P 異位活化磷酸化的 GS-D。</li>
          <li><strong>升糖素/腎上腺素差異：</strong>共同活化 GP、抑 GS（活化 GSK3）。<strong>肝臟：</strong>糖解↓、糖質新生↑。<strong>骨骼肌：</strong>PFK-1 結合 actin 活化→糖解↑。<strong>心肌：</strong>PFK-2 活化→F2,6BP↑→糖解↑。</li>
          <li><strong>胰島素：</strong>抑制 GSK3、活化 PP1、GLUT4 上膜、活化 PDE 降 cAMP → 促肝醣合成。</li>
          <li><strong>Cortisol（糖皮質素）：</strong>骨骼肌促蛋白分解；肝臟促糖質新生酵素表現、增肝醣合成與尿素循環。</li>
        </ul>

        <h3>四、肝醣儲積症（I–VIII 型・★★）</h3>
        <div class="table-wrap">
          <table>
            <thead><tr><th>型</th><th>名稱</th><th>缺陷酵素</th><th>關鍵特徵 / 遺傳（I–VII 體隱；VIII 性聯）</th></tr></thead>
            <tbody>
              <tr><td>I ★</td><td>Von Gierke</td><td>G6Pase / 運送系統 (Ib)</td><td>嚴重空腹低血糖、肝腫大、酮症、高尿酸/脂血症（生玉米澱粉治療）</td></tr>
              <tr><td>II ★</td><td>Pompe</td><td>溶酶體 α-1,4-glucosidase</td><td>唯一溶酶體貯積症；心肺衰竭，通常 2 歲前死亡</td></tr>
              <tr><td>III</td><td>Cori</td><td>去分支酶 (amylo-1,6)</td><td>外側分支短，像 I 型較輕</td></tr>
              <tr><td>IV ★</td><td>Andersen</td><td>分支酶 (α-1,4→1,6)</td><td>外側分支非常長，進行性肝硬化（2 歲/5 歲前死）</td></tr>
              <tr><td>V</td><td>McArdle</td><td>肌肉 phosphorylase</td><td>運動疼痛痙攣，運動後血乳酸不升</td></tr>
              <tr><td>VI</td><td>Hers</td><td>肝臟 phosphorylase</td><td>像 I 型較輕</td></tr>
              <tr><td>VII</td><td>Tarui</td><td>肌肉 PFK</td><td>像 V 型</td></tr>
              <tr><td>VIII</td><td>—</td><td>肝臟 phosphorylase kinase</td><td>輕度肝腫大、低血糖（性聯）</td></tr>
            </tbody>
          </table>
        </div>

        <h3>五、戊糖磷酸途徑 (PPP) 與 Xu5P 調控</h3>
        <ul>
          <li>地點細胞質（肝、脂肪、乳腺、腎上腺皮質、性腺、RBC），不產/耗 ATP。</li>
          <li><strong>氧化階段（不可逆）：</strong>G6P →（<strong>G6PD，速率限制、受 NADPH 競爭抑制</strong>）→ 內酯 →（lactonase）→ 6-PG →（6-PGD）→ Ru5P + CO₂（C1）+ <strong>2 NADPH</strong>。</li>
          <li><strong>非氧化階段（可逆）：</strong><code>3 Ru5P ⇌ 2 F6P + G3P</code>。<strong>Transketolase 搬 2 碳（需 TPP/B₁）</strong>；<strong>transaldolase 搬 3 碳（Lys Schiff base）</strong>。</li>
          <li><strong>3 種切換模式：</strong>(a) 需 R5P 合成核苷酸；(b) 需 NADPH（F6P 變回 G6P 循環）；(c) 適中（F6P/G3P 進糖解產能）。</li>
          <li><strong>Xylulose 5-P (Xu5P)：</strong>刺激 <strong>PP2A</strong> 去磷酸化 <strong>PFK-2/F-2,6-BPase</strong>（開糖解）與 <strong>ChREBP</strong>（開脂質合成基因）。</li>
        </ul>

        <h3>六、G6PD 缺乏、呼吸爆發與 NO</h3>
        <ul>
          <li><strong>G6PD 缺乏（X 連鎖）：</strong>RBC 無粒線體與核，僅靠 PPP 產 NADPH。遇氧化性藥物（sulfa/抗瘧藥）、感染或<strong>蠶豆（divicine，非 pamaquine！）</strong>→ GSH↓ → 血紅素變性形成 <strong>Heinz bodies</strong> → 溶血性貧血。</li>
          <li><strong>呼吸爆發（吞噬細胞）：</strong><strong>NADPH oxidase</strong> 產 O₂•⁻ → H₂O₂ → <strong>MPO</strong> 產次氯酸 (HOCl) 殺菌。缺陷致<strong>慢性肉芽腫病 (CGD)</strong>。</li>
          <li><strong>NO 合成：</strong>L-arginine + NADPH + O₂ → L-citrulline + NO（<strong>NOS</strong>，輔因子 FMN、FAD、heme、四氫生物蝶呤；半衰期 3–10 秒）。</li>
        </ul>

        <div class="summary-box">
          <strong>考前一分鐘：</strong>肌肉缺 G6Pase 自用、肝維持血糖；glycogenin 在 Tyr194 自我醣化；GP 磷酸化開、GS 磷酸化關；GSD 必記 I/II/IV/V；PPP 氧化產 2 NADPH、G6PD 速率限制；transketolase 搬 2C 需 TPP；G6PD 缺→蠶豆症；NADPH oxidase 缺→CGD。
        </div>
      </section>
    </main>
  </div>

  <script>
    const themeBtn = document.getElementById('themeBtn');
    const searchInput = document.getElementById('searchInput');
    const clearBtn = document.getElementById('clearBtn');
    const statusBar = document.getElementById('statusBar');
    const chapters = Array.from(document.querySelectorAll('.chapter'));
    const navLinks = Array.from(document.querySelectorAll('.nav-btn'));

    // Store original HTML for clean re-highlighting
    const originals = new Map();
    chapters.forEach(ch => originals.set(ch.id, ch.innerHTML));

    themeBtn.addEventListener('click', () => {
      const html = document.documentElement;
      const isDark = html.getAttribute('data-theme') === 'dark';
      html.setAttribute('data-theme', isDark ? 'light' : 'dark');
      themeBtn.textContent = isDark ? '🌙 深色' : '☀️ 淺色';
    });

    function escapeRegExp(s) {
      return s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
    }

    function highlightText(el, regex) {
      const walker = document.createTreeWalker(el, NodeFilter.SHOW_TEXT, null);
      const nodes = [];
      let n;
      while ((n = walker.nextNode())) {
        if (n.nodeValue.trim() && !['SCRIPT', 'STYLE', 'MARK'].includes(n.parentNode.tagName)) {
          nodes.push(n);
        }
      }
      let hits = 0;
      nodes.forEach(node => {
        if (!regex.test(node.nodeValue)) return;
        regex.lastIndex = 0;
        const frag = document.createDocumentFragment();
        let last = 0;
        node.nodeValue.replace(regex, (match, offset) => {
          hits++;
          if (offset > last) frag.appendChild(document.createTextNode(node.nodeValue.slice(last, offset)));
          const m = document.createElement('mark');
          m.textContent = match;
          frag.appendChild(m);
          last = offset + match.length;
        });
        if (last < node.nodeValue.length) frag.appendChild(document.createTextNode(node.nodeValue.slice(last)));
        node.parentNode.replaceChild(frag, node);
      });
      return hits;
    }

    function runSearch() {
      const q = searchInput.value.trim();
      let visible = 0;
      let totalHits = 0;
      chapters.forEach(ch => {
        ch.innerHTML = originals.get(ch.id);
        if (!q) {
          ch.classList.remove('hidden');
          visible++;
          return;
        }
        const regex = new RegExp(escapeRegExp(q), 'gi');
        const hits = highlightText(ch, regex);
        if (hits > 0) {
          ch.classList.remove('hidden');
          visible++;
          totalHits += hits;
        } else {
          ch.classList.add('hidden');
        }
      });
      statusBar.textContent = q
        ? `搜尋「${q}」：在 ${visible} 個章節找到 ${totalHits} 處符合。`
        : '已收錄全部 7 章講義完整重點與補充表格。';
    }

    searchInput.addEventListener('input', runSearch);
    clearBtn.addEventListener('click', () => {
      searchInput.value = '';
      runSearch();
      searchInput.focus();
    });

    // Active sidebar link on scroll
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          navLinks.forEach(l => l.classList.toggle('active', l.getAttribute('href') === '#' + entry.target.id));
        }
      });
    }, { rootMargin: '-20% 0px -65% 0px' });
    chapters.forEach(ch => observer.observe(ch));
  </script>
</body>
</html>
