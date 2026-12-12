<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>英単語マスター 296＋ Ver 2.2（四択クイズ完備）</title>
<style>
  :root {
    --primary: #2563eb; --bg: #f8fafc; --card: #ffffff;
    --text: #0f172a; --muted: #64748b; --border: #e2e8f0;
    --success: #16a34a; --warning: #d97706; --danger: #dc2626;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Hiragino Sans", "Noto Sans JP", sans-serif;
    background: var(--bg); color: var(--text); line-height: 1.5; padding: 16px;
  }
  .container { max-width: 960px; margin: 0 auto; }
  header {
    display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center;
    gap: 12px; margin-bottom: 16px; padding-bottom: 12px; border-bottom: 2px solid var(--border);
  }
  h1 { font-size: 1.3rem; font-weight: 700; }
  .ver-tag {
    font-size: 0.75rem; background: #dbeafe; color: var(--primary);
    padding: 2px 8px; border-radius: 6px; vertical-align: middle; margin-left: 6px;
  }
  .save-badge {
    font-size: 0.8rem; padding: 4px 10px; border-radius: 999px;
    background: #dcfce7; color: var(--success); font-weight: 600;
  }
  .stats-grid {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
    gap: 10px; margin-bottom: 16px;
  }
  .stat-card {
    background: var(--card); border: 1px solid var(--border); border-radius: 10px;
    padding: 10px; text-align: center;
  }
  .stat-val { font-size: 1.35rem; font-weight: 700; color: var(--primary); }
  .stat-label { font-size: 0.78rem; color: var(--muted); }
  .tabs { display: flex; gap: 8px; margin-bottom: 16px; flex-wrap: wrap; }
  .tab-btn {
    padding: 8px 14px; border: 1px solid var(--border); background: var(--card);
    border-radius: 8px; cursor: pointer; font-weight: 600; font-size: 0.88rem;
  }
  .tab-btn.active { background: var(--primary); color: #fff; border-color: var(--primary); }
  .panel { display: none; }
  .panel.active { display: block; }
  .controls {
    display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px; align-items: center;
    background: var(--card); padding: 12px; border-radius: 10px; border: 1px solid var(--border);
  }
  select, input[type="text"], input[type="number"], textarea {
    padding: 8px 10px; border: 1px solid var(--border); border-radius: 6px; font-size: 0.9rem;
  }
  button {
    padding: 8px 14px; border: none; border-radius: 6px; cursor: pointer;
    font-weight: 600; font-size: 0.88rem;
  }
  .btn-primary { background: var(--primary); color: #fff; }
  .btn-success { background: var(--success); color: #fff; }
  .btn-warning { background: var(--warning); color: #fff; }
  .btn-danger { background: var(--danger); color: #fff; }
  .btn-outline { background: #fff; border: 1px solid var(--border); color: var(--text); }

  .flashcard, .quiz-card {
    background: var(--card); border: 1px solid var(--border); border-radius: 14px;
    padding: 36px 20px 24px; text-align: center;
    box-shadow: 0 4px 12px rgba(0,0,0,0.04); margin-bottom: 14px; position: relative;
  }
  .flashcard {
    min-height: 240px; display: flex; flex-direction: column;
    justify-content: center; align-items: center; cursor: pointer;
  }
  .card-meta {
    position: absolute; top: 14px; left: 16px; right: 16px;
    display: flex; justify-content: space-between; font-size: 0.8rem; color: var(--muted);
  }
  .word-en, .quiz-question { font-size: 2rem; font-weight: 800; margin: 10px 0 6px; word-break: break-word; }
  .word-pos { font-size: 0.85rem; color: var(--muted); margin-bottom: 10px; }
  .word-ja { font-size: 1.4rem; font-weight: 700; color: var(--primary); margin-top: 8px; }
  .word-ex { font-size: 0.9rem; color: var(--muted); margin-top: 8px; max-width: 600px; }
  .hidden { display: none !important; }
  .rating-bar { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; }

  /* 四択クイズ選択肢 */
  .quiz-choices {
    display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 16px;
  }
  @media (max-width: 600px) { .quiz-choices { grid-template-columns: 1fr; } }
  .choice-btn {
    background: #fff; border: 2px solid var(--border); color: var(--text);
    padding: 14px 16px; border-radius: 10px; text-align: left;
    font-size: 0.95rem; font-weight: 600; display: flex; align-items: center; gap: 10px;
  }
  .choice-btn:hover:not(:disabled) { border-color: var(--primary); background: #eff6ff; }
  .choice-btn:disabled { cursor: default; opacity: 1; }
  .choice-num {
    display: inline-flex; align-items: center; justify-content: center;
    width: 24px; height: 24px; border-radius: 6px; background: #f1f5f9;
    color: var(--muted); font-size: 0.8rem; font-weight: 700; flex-shrink: 0;
  }
  .choice-btn.correct { background: #dcfce7; border-color: var(--success); color: #14532d; }
  .choice-btn.correct .choice-num { background: var(--success); color: #fff; }
  .choice-btn.wrong { background: #fee2e2; border-color: var(--danger); color: #7f1d1d; }
  .choice-btn.wrong .choice-num { background: var(--danger); color: #fff; }
  .quiz-feedback { margin-top: 14px; padding: 10px; border-radius: 8px; font-weight: 700; }
  .fb-ok { background: #dcfce7; color: #15803d; }
  .fb-ng { background: #fee2e2; color: #b91c1c; }

  .auto-progress-wrap {
    width: 100%; height: 6px; background: var(--border); border-radius: 999px;
    overflow: hidden; margin-bottom: 12px;
  }
  .auto-progress-bar { height: 100%; width: 0%; background: var(--primary); transition: width 0.1s linear; }
  .table-wrap { background: var(--card); border: 1px solid var(--border); border-radius: 10px; overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; font-size: 0.88rem; }
  th, td { padding: 10px 12px; border-bottom: 1px solid var(--border); text-align: left; }
  th { background: #f1f5f9; font-weight: 700; }
  .badge { display: inline-block; padding: 2px 8px; border-radius: 999px; font-size: 0.75rem; font-weight: 600; }
  .b-new { background: #e2e8f0; color: #334155; }
  .b-learning { background: #fef3c7; color: #b45309; }
  .b-mastered { background: #dcfce7; color: #15803d; }
  .upload-box { background: var(--card); border: 2px dashed #94a3b8; border-radius: 12px; padding: 18px; margin-bottom: 14px; }
  .upload-box h3 { font-size: 1rem; margin-bottom: 6px; }
  .upload-box p { font-size: 0.84rem; color: var(--muted); margin-bottom: 10px; }
  textarea.bulk-input { width: 100%; height: 110px; font-family: monospace; margin-bottom: 10px; }
</style>
</head>
<body>
<div class="container">
  <header>
    <h1>📘 英単語マスター 296＋ <span class="ver-tag">Ver 2.2 四択クイズ完備</span></h1>
    <div style="display:flex; gap:8px; align-items:center;">
      <span id="saveStatus" class="save-badge">● 自動保存済み</span>
      <button class="btn-outline" onclick="exportBackup()">バックアップ出力</button>
    </div>
  </header>

  <div class="stats-grid">
    <div class="stat-card"><div class="stat-val" id="statTotal">0</div><div class="stat-label">総単語数</div></div>
    <div class="stat-card"><div class="stat-val" id="statMastered" style="color:var(--success)">0</div><div class="stat-label">習得済み</div></div>
    <div class="stat-card"><div class="stat-val" id="statLearning" style="color:var(--warning)">0</div><div class="stat-label">学習中</div></div>
    <div class="stat-card"><div class="stat-val" id="statNew" style="color:var(--muted)">0</div><div class="stat-label">未学習</div></div>
  </div>

  <!-- メインタブ -->
  <div class="tabs">
    <button class="tab-btn active" onclick="switchTab('study', this)">通常学習</button>
    <button class="tab-btn" onclick="switchTab('quiz', this)">📝 四択クイズ</button>
    <button class="tab-btn" onclick="switchTab('auto', this)">自動暗記モード</button>
    <button class="tab-btn" onclick="switchTab('list', this)">単語一覧・検索</button>
    <button class="tab-btn" onclick="switchTab('upload', this)">単語アップロード・管理</button>
  </div>

  <!-- 1. 通常学習 -->
  <div id="panel-study" class="panel active">
    <div class="controls">
      <select id="studyFilter" onchange="resetStudyQueue()">
        <option value="all">すべて</option>
        <option value="unmastered">未習得のみ（未学習＋学習中）</option>
        <option value="new">未学習のみ</option>
        <option value="learning">学習中のみ</option>
        <option value="custom">追加単語のみ</option>
      </select>
      <button class="btn-outline" onclick="shuffleStudyQueue()">シャッフル</button>
      <button class="btn-outline" onclick="speakCurrent()">🔊 発音</button>
    </div>
    <div class="flashcard" onclick="revealAnswer()">
      <div class="card-meta">
        <span id="cardIndex">1 / 296</span>
        <span id="cardStatusBadge">未学習</span>
      </div>
      <div class="word-en" id="cardEn">loading...</div>
      <div class="word-pos" id="cardPos"></div>
      <div id="answerArea" class="hidden">
        <div class="word-ja" id="cardJa"></div>
        <div class="word-ex" id="cardEx"></div>
      </div>
      <div id="tapHint" style="font-size:0.82rem; color:var(--muted); margin-top:14px;">タップまたは Space キーで意味を表示</div>
    </div>
    <div class="rating-bar">
      <button class="btn-danger" onclick="rateWord(0)">× もう一度 (1)</button>
      <button class="btn-warning" onclick="rateWord(1)">△ 曖昧 (2)</button>
      <button class="btn-success" onclick="rateWord(2)">○ 覚えた (3)</button>
    </div>
  </div>

  <!-- 2. 四択クイズ -->
  <div id="panel-quiz" class="panel">
    <div class="controls">
      <select id="quizFilter" onchange="resetQuiz()">
        <option value="all">全単語から出題</option>
        <option value="unmastered">未習得のみ（未学習＋学習中）</option>
        <option value="learning">学習中のみ</option>
        <option value="new">未学習のみ</option>
        <option value="custom">追加単語のみ</option>
      </select>
      <select id="quizDirection" onchange="renderQuizQuestion()">
        <option value="en2ja">英単語 → 日本語</option>
        <option value="ja2en">日本語 → 英単語</option>
      </select>
      <label style="font-size:0.85rem;"><input type="checkbox" id="quizAutoAdvance" checked> 正解で自動次問</label>
      <label style="font-size:0.85rem;"><input type="checkbox" id="quizVoice" checked> 音声</label>
      <button class="btn-outline" onclick="resetQuiz()">リセット</button>
    </div>
    <div class="quiz-card">
      <div class="card-meta">
        <span id="quizProgress">問題 1</span>
        <span id="quizScoreText">正解: 0 / 0（連続 0）</span>
      </div>
      <div class="quiz-question" id="quizQuestion">loading...</div>
      <div class="word-pos" id="quizPos"></div>
      <button class="btn-outline" style="padding:4px 10px; font-size:0.8rem;" onclick="speakQuizWord()">🔊 発音を聞く</button>
      <div class="quiz-choices" id="quizChoices"></div>
      <div id="quizFeedback" class="quiz-feedback hidden"></div>
      <div id="quizEx" class="word-ex" style="margin:10px auto 0;"></div>
      <div style="margin-top:14px;">
        <button id="quizNextBtn" class="btn-primary hidden" onclick="nextQuizQuestion()">次の問題へ (Enter)</button>
      </div>
    </div>
  </div>

  <!-- 3. 自動暗記モード -->
  <div id="panel-auto" class="panel">
    <div class="controls">
      <select id="autoFilter">
        <option value="unmastered">未習得のみ</option>
        <option value="all">全単語</option>
        <option value="learning">学習中のみ</option>
      </select>
      <label style="font-size:0.85rem;">英→日 秒数: <input type="number" id="autoDelayFront" value="2.5" min="0.5" max="15" step="0.5" style="width:65px;"></label>
      <label style="font-size:0.85rem;">意味表示 秒数: <input type="number" id="autoDelayBack" value="2.5" min="0.5" max="15" step="0.5" style="width:65px;"></label>
      <label style="font-size:0.85rem;"><input type="checkbox" id="autoVoice" checked> 自動音声</label>
      <button id="autoToggleBtn" class="btn-primary" onclick="toggleAutoPlay()">▶ 自動暗記スタート</button>
    </div>
    <div class="auto-progress-wrap"><div class="auto-progress-bar" id="autoProgressBar"></div></div>
    <div class="flashcard" style="cursor:default;">
      <div class="card-meta"><span id="autoIndex">待機中</span><span id="autoPhase">停止中</span></div>
      <div class="word-en" id="autoEn">スタートを押してください</div>
      <div class="word-pos" id="autoPos"></div>
      <div id="autoAnswerArea" class="hidden">
        <div class="word-ja" id="autoJa"></div>
        <div class="word-ex" id="autoEx"></div>
      </div>
    </div>
  </div>

  <!-- 4. 単語一覧・検索 -->
  <div id="panel-list" class="panel">
    <div class="controls">
      <input type="text" id="searchInput" placeholder="英単語・日本語で検索..." oninput="renderTable()" style="flex:1; min-width:180px;">
      <select id="listStatusFilter" onchange="renderTable()">
        <option value="all">全ステータス</option>
        <option value="0">未学習</option>
        <option value="1">学習中</option>
        <option value="2">習得済み</option>
      </select>
    </div>
    <div class="table-wrap">
      <table>
        <thead><tr><th>#</th><th>英単語</th><th>品詞</th><th>意味</th><th>状態</th><th>操作</th></tr></thead>
        <tbody id="wordTableBody"></tbody>
      </table>
    </div>
  </div>

  <!-- 5. 単語アップロード・管理 -->
  <div id="panel-upload" class="panel">
    <div class="upload-box">
      <h3>📁 ファイルから単語をアップロード（CSV / TSV / JSON）</h3>
      <p>CSV/TSV形式: <code>英単語,意味,品詞(任意),例文(任意)</code> / JSON形式: <code>[{"en":"...","ja":"..."}]</code></p>
      <input type="file" id="fileUploader" accept=".csv,.tsv,.txt,.json" onchange="handleFileUpload(event)">
    </div>
    <div class="upload-box">
      <h3>✍️ テキスト貼り付けで一括追加</h3>
      <p>カンマ区切りまたはタブ区切りで貼り付けてください（例: <code>ubiquitous,至る所にある,形</code>）</p>
      <textarea id="bulkTextarea" class="bulk-input" placeholder="abandon,見捨てる,動,Never abandon hope.&#10;benevolent,慈悲深い,形"></textarea>
      <div style="display:flex; gap:8px; flex-wrap:wrap;">
        <button class="btn-primary" onclick="importFromTextarea()">単語を追加する</button>
        <button class="btn-outline" onclick="downloadTemplateCSV()">テンプレートCSVをダウンロード</button>
      </div>
    </div>
    <div class="upload-box" style="border-color:#fca5a5;">
      <h3>⚙️ データ復元・初期化</h3>
      <p>バックアップJSONの復元や、学習履歴のリセットを行えます。</p>
      <div style="display:flex; gap:8px; flex-wrap:wrap; align-items:center;">
        <input type="file" id="backupRestoreInput" accept=".json" onchange="restoreBackup(event)">
        <button class="btn-danger" onclick="resetAllProgress()">学習進捗のみリセット</button>
      </div>
    </div>
  </div>
</div>

<script>
const BASE_WORDS_RAW = [
  ["abandon","見捨てる、断念する","動"],["abstract","抽象的な、要約","形"],["academic","学問の、大学の","形"],
  ["accelerate","加速する","動"],["access","接近、利用権","名"],["accommodate","収容する、適応させる","動"],
  ["accompany","同行する、伴う","動"],["accomplish","成し遂げる","動"],["account","説明、口座、割合を占める","名"],
  ["accumulate","蓄積する","動"],["accurate","正確な","形"],["accuse","非難する、告訴する","動"],
  ["achieve","達成する","動"],["acknowledge","認める、感謝する","動"],["acquire","習得する、獲得する","動"],
  ["adapt","適応する、改作する","動"],["adequate","十分な、適切な","形"],["adjust","調整する、慣れる","動"],
  ["administer","管理する、投与する","動"],["admire","称賛する、感心する","動"],["admit","認める、入場を許す","動"],
  ["adopt","採用する、養子にする","動"],["advance","前進する、進歩","動"],["advantage","利点、有利","名"],
  ["adverse","逆の、不利な","形"],["advocate","主張する、擁護者","動"],["affect","影響を与える","動"],
  ["afford","余裕がある、提供する","動"],["agency","代理店、機関","名"],["agenda","議題、予定表","名"],
  ["aggressive","攻撃的な、積極的な","形"],["aid","援助、助ける","名"],["alter","変える、変更する","動"],
  ["alternative","代わりの、選択肢","形"],["ambiguous","曖昧な","形"],["ambition","野心、大望","名"],
  ["amend","修正する、改正する","動"],["amount","量、合計になる","名"],["ample","十分な、広い","形"],
  ["analyze","分析する","動"],["ancestor","祖先","名"],["annual","年に一度の、年間の","形"],
  ["anticipate","予期する、楽しみに待つ","動"],["anxiety","不安、心配","名"],["apparent","明白な、見かけ上の","形"],
  ["appeal","訴える、魅力","動"],["append","付け加える","動"],["appetite","食欲、欲求","名"],
  ["applaud","拍手する、称賛する","動"],["apply","申し込む、適用する","動"],["appoint","任命する、指定する","動"],
  ["appreciate","感謝する、真価を認める","動"],["approach","近づく、取り組み方","動"],["appropriate","適切な","形"],
  ["approve","賛成する、承認する","動"],["approximate","おおよその","形"],["arbitrary","任意の、独断的な","形"],
  ["architecture","建築、構造","名"],["arise","生じる、起こる","動"],["arouse","刺激する、呼び起こす","動"],
  ["arrange","手配する、並べる","動"],["arrest","逮捕する、止める","動"],["artificial","人工の","形"],
  ["ascend","登る、上昇する","動"],["aspect","側面、様相","名"],["assemble","集める、組み立てる","動"],
  ["assert","主張する、断言する","動"],["assess","評価する、査定する","動"],["assign","割り当てる、任命する","動"],
  ["assist","手伝う、援助する","動"],["associate","関連づける、仲間","動"],["assume","仮定する、引き受ける","動"],
  ["assure","保証する、安心させる","動"],["astonish","驚かせる","動"],["attach","取り付ける、添付する","動"],
  ["attain","達成する、到達する","動"],["attempt","試みる、試み","動"],["attend","出席する、世話をする","動"],
  ["attitude","態度、考え方","名"],["attribute","〜のせいにする、特性","動"],["authority","権威、当局","名"],
  ["automate","自動化する","動"],["available","利用可能な、手に入る","形"],["avoid","避ける","動"],
  ["aware","気づいている","形"],["ban","禁止する、禁止","動"],["barrier","障壁、限界","名"],
  ["behalf","利益、代表して","名"],["benefit","利益、恩恵を受ける","名"],["betray","裏切る、漏らす","動"],
  ["bias","偏見、先入観","名"],["bind","縛る、義務づける","動"],["blame","非難する、責任","動"],
  ["blend","混ぜる、調和する","動"],["boast","自慢する、誇る","動"],["bond","絆、債券、結合","名"],
  ["boundary","境界、限界","名"],["breed","繁殖させる、育てる","動"],["brief","簡潔な、要約","形"],
  ["brilliant","輝かしい、優秀な","形"],["burden","重荷、負担","名"],["calculate","計算する","動"],
  ["campaign","運動、キャンペーン","名"],["capable","能力がある","形"],["capacity","容量、能力","名"],
  ["capture","捕らえる、魅了する","動"],["cease","やめる、終わる","動"],["challenge","挑戦、異議を唱える","名"],
  ["channel","水路、経路、向ける","名"],["chaos","混沌、大混乱","名"],["characteristic","特徴、特有の","名"],
  ["charge","料金、責任、請求する","名"],["charity","慈善、思いやり","名"],["circumstance","状況、事情","名"],
  ["cite","引用する、挙げる","動"],["civil","市民の、民間の","形"],["claim","主張する、要求","動"],
  ["clarify","明確にする","動"],["classify","分類する","動"],["client","顧客、依頼人","名"],
  ["climate","気候、風潮","名"],["cling","しがみつく、固執する","動"],["code","規範、暗号、法典","名"],
  ["coincide","同時に起こる、一致する","動"],["collapse","崩壊する、倒れる","動"],["colleague","同僚","名"],
  ["combine","結合させる","動"],["command","命令する、指揮","動"],["comment","論評、意見","名"],
  ["commerce","商業、貿易","名"],["commit","犯す、委ねる、約束する","動"],["commodity","商品、日用品","名"],
  ["communicate","伝達する、意思疎通する","動"],["community","地域社会、共同体","名"],["compare","比較する","動"],
  ["compel","強制する","動"],["compensate","補償する、埋め合わせる","動"],["compete","競争する","動"],
  ["compile","編集する、まとめる","動"],["complain","不平を言う","動"],["complement","補完する、補足物","動"],
  ["complex","複雑な、複合体","形"],["comply","従う、応じる","動"],["component","構成要素、部品","名"],
  ["compose","構成する、作曲する","動"],["comprehensive","包括的な、総合的な","形"],["comprise","〜から成る、含む","動"],
  ["compromise","妥協する、妥協","動"],["conceal","隠す","動"],["conceive","思いつく、想像する","動"],
  ["concentrate","集中する","動"],["concept","概念、考え","名"],["concern","心配、関係する","名"],
  ["conclude","結論づける、終える","動"],["concrete","具体的な、コンクリート","形"],["condemn","非難する、有罪宣告する","動"],
  ["conduct","行う、振る舞い","動"],["confer","授ける、協議する","動"],["confess","告白する、認める","動"],
  ["confine","制限する、閉じ込める","動"],["confirm","確認する、裏付ける","動"],["conflict","対立、紛争","名"],
  ["conform","従う、適合する","動"],["confront","立ち向かう、直面する","動"],["confuse","混乱させる、混同する","動"],
  ["congress","議会、会議","名"],["connect","つなぐ、関連づける","動"],["conscience","良心","名"],
  ["conscious","意識している","形"],["consent","同意する、承諾","動"],["consequence","結果、重要性","名"],
  ["conserve","保護する、節約する","動"],["consider","よく考える、みなす","動"],["consist","〜から成る","動"],
  ["consistent","一貫した、一致する","形"],["constant","絶え間ない、一定の","形"],["constitute","構成する、制定する","動"],
  ["constrain","制限する、強制する","動"],["construct","建設する、組み立てる","動"],["consult","相談する、参照する","動"],
  ["consume","消費する、食べ尽くす","動"],["contact","接触、連絡を取る","名"],["contain","含む、抑える","動"],
  ["contemporary","現代の、同時代の","形"],["contend","主張する、争う","動"],["context","文脈、背景","名"],
  ["contract","契約、収縮する","名"],["contradict","矛盾する、反論する","動"],["contrary","反対の、逆","形"],
  ["contrast","対比、対照","名"],["contribute","貢献する、寄付する","動"],["controversy","論争","名"],
  ["convenient","便利な、都合がよい","形"],["convention","慣習、大会、協定","名"],["convert","変換する、改宗させる","動"],
  ["convey","伝える、運ぶ","動"],["convince","確信させる、納得させる","動"],["cooperate","協力する","動"],
  ["coordinate","調整する、対等の","動"],["cope","うまく対処する","動"],["core","核心、中心","名"],
  ["corporate","企業の、法人の","形"],["correspond","一致する、文通する","動"],["corrupt","腐敗した、堕落させる","形"],
  ["council","評議会、議会","名"],["counsel","助言、弁護士","名"],["counter","反撃する、逆の","動"],
  ["courage","勇気","名"],["crucial","極めて重要な","形"],["cultivate","耕す、養う","動"],
  ["curious","好奇心が強い、奇妙な","形"],["currency","通貨、普及","名"],["current","現在の、流れ","形"],
  ["custom","習慣、関税","名"],["debate","討論する、議論","動"],["decade","10年間","名"],
  ["decay","腐敗する、衰退する","動"],["deceive","だます","動"],["decline","減少する、断る","動"],
  ["decorate","飾る","動"],["decrease","減少する","動"],["dedicate","捧げる、専念する","動"],
  ["deduce","推論する","動"],["defeat","打ち負かす、敗北","動"],["defend","守る、弁護する","動"],
  ["define","定義する、明確にする","動"],["definite","明確な、一定の","形"],["delay","遅らせる、遅延","動"],
  ["deliberate","故意の、慎重な","形"],["delicate","繊細な、微妙な","形"],["deliver","配達する、演説する","動"],
  ["demand","要求する、需要","動"],["demonstrate","実証する、デモをする","動"],["deny","否定する、拒む","動"],
  ["depart","出発する、逸脱する","動"],["depend","頼る、〜次第である","動"],["depict","描く、描写する","動"],
  ["deposit","預金、堆積物、預ける","名"],["depress","落胆させる、不景気にする","動"],["deprive","奪う","動"],
  ["derive","由来する、引き出す","動"],["descend","降りる、受け継がれる","動"],["describe","描写する、説明する","動"],
  ["deserve","〜に値する","動"],["designate","指定する、任命する","動"],["desire","強く望む、欲求","動"],
  ["despair","絶望、絶望する","名"],["despite","〜にもかかわらず","前"],["destroy","破壊する","動"],
  ["detach","切り離す","動"],["detail","詳細、詳述する","名"],["detect","発見する、探知する","動"],
  ["determine","決定する、決心する","動"],["develop","発達させる、開発する","動"],["device","装置、工夫","名"],
  ["devise","考案する、発明する","動"],["devote","捧げる、充てる","動"],["dictate","命じる、書き取らせる","動"],
  ["differ","異なる","動"],["diminish","減少する、弱める","動"],["diplomat","外交官","名"],
  ["discard","捨てる","動"],["discipline","規律、訓練、学問分野","名"],["disclose","暴露する、公開する","動"],
  ["discount","割引、軽視する","名"],["discourage","やる気を失わせる、思いとどまらせる","動"],["discover","発見する","動"],
  ["discrete","個別の、別々の","形"],["discriminate","差別する、区別する","動"],["discuss","議論する","動"],
  ["dismiss","解雇する、退ける","動"],["disorder","無秩序、障害","名"],["display","展示する、表す","動"],
  ["dispose","処分する、配置する","動"],["dispute","論争、異議を唱える","名"],["disrupt","混乱させる、中断させる","動"],
  ["distinct","明確に異なる、明白な","形"],["distinguish","区別する、見分ける","動"],["distort","ゆがめる","動"],
  ["distract","注意をそらす","動"],["distribute","分配する、流通させる","動"],["diverse","多様な","形"],
  ["domestic","国内の、家庭の","形"],["dominate","支配する、優勢である","動"],["donate","寄付する","動"],
  ["draft","草稿、下書き、徴兵","名"],["dramatic","劇的な、目覚ましい","形"],["duration","持続期間","名"],
  ["eager","熱心な、切望して","形"],["earn","稼ぐ、得る","動"],["ecology","生態学、環境","名"],
  ["economic","経済の、採算が合う","形"],["edit","編集する","動"],["efficient","効率的な","形"],
  ["elaborate","精巧な、詳しく述べる","形"],["elderly","年配の","形"]
];

const STORAGE_KEY = "vocab_master_296_state_v2";
const IDB_NAME = "VocabMaster296DB";
const IDB_STORE = "appState";

let words = [], studyQueue = [], studyIdx = 0, isRevealed = false;
let autoTimer = null, autoProgressTimer = null, autoRunning = false, autoQueue = [], autoIdx = 0;
let saveDebounceTimer = null;
let quizPool = [], quizCurrent = null, quizChoicesData = [], quizAnswered = false;
let quizTotalCount = 0, quizCorrectCount = 0, quizStreak = 0, quizNextTimer = null;

function createInitialWords() {
  return BASE_WORDS_RAW.map((w, i) => ({
    id: `base_${i + 1}`, en: w[0], ja: w[1], pos: w[2] || "", ex: w[3] || "",
    status: 0, reviews: 0, isCustom: false, updatedAt: Date.now()
  }));
}

function openIDB() {
  return new Promise((resolve) => {
    if (!window.indexedDB) return resolve(null);
    const req = indexedDB.open(IDB_NAME, 1);
    req.onupgradeneeded = (e) => {
      if (!e.target.result.objectStoreNames.contains(IDB_STORE)) e.target.result.createObjectStore(IDB_STORE);
    };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => resolve(null);
  });
}

async function saveToIDB(data) {
  try {
    const db = await openIDB();
    if (!db) return;
    db.transaction(IDB_STORE, "readwrite").objectStore(IDB_STORE).put(data, "main");
  } catch (e) {}
}

async function loadFromIDB() {
  try {
    const db = await openIDB();
    if (!db) return null;
    return new Promise((resolve) => {
      const req = db.transaction(IDB_STORE, "readonly").objectStore(IDB_STORE).get("main");
      req.onsuccess = () => resolve(req.result || null);
      req.onerror = () => resolve(null);
    });
  } catch (e) { return null; }
}

function setSaveBadge(state) {
  const badge = document.getElementById("saveStatus");
  if (state === "saving") {
    badge.textContent = "↻ 自動保存中..."; badge.style.background = "#fef3c7"; badge.style.color = "#b45309";
  } else {
    badge.textContent = `● 自動保存済み (${new Date().toTimeString().slice(0, 5)})`;
    badge.style.background = "#dcfce7"; badge.style.color = "#15803d";
  }
}

function persistStateImmediate() {
  const payload = { version: 2, savedAt: Date.now(), words };
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(payload)); } catch (e) {}
  saveToIDB(payload);
  setSaveBadge("saved");
}

function triggerAutoSave() {
  setSaveBadge("saving");
  clearTimeout(saveDebounceTimer);
  saveDebounceTimer = setTimeout(persistStateImmediate, 200);
}

window.addEventListener("beforeunload", persistStateImmediate);
document.addEventListener("visibilitychange", () => { if (document.visibilityState === "hidden") persistStateImmediate(); });

async function initApp() {
  let loaded = null;
  try { const raw = localStorage.getItem(STORAGE_KEY); if (raw) loaded = JSON.parse(raw); } catch (e) {}
  if (!loaded) loaded = await loadFromIDB();

  if (loaded && Array.isArray(loaded.words) && loaded.words.length > 0) {
    words = loaded.words;
    const existingEn = new Set(words.map(w => w.en.toLowerCase()));
    BASE_WORDS_RAW.forEach((bw, idx) => {
      if (!existingEn.has(bw[0].toLowerCase())) {
        words.push({
          id: `base_${idx + 1}`, en: bw[0], ja: bw[1], pos: bw[2] || "", ex: bw[3] || "",
          status: 0, reviews: 0, isCustom: false, updatedAt: Date.now()
        });
      }
    });
  } else {
    words = createInitialWords();
  }
  persistStateImmediate();
  updateStats();
  resetStudyQueue();
  resetQuiz();
  renderTable();
}

function updateStats() {
  document.getElementById("statTotal").textContent = words.length;
  document.getElementById("statMastered").textContent = words.filter(w => w.status === 2).length;
  document.getElementById("statLearning").textContent = words.filter(w => w.status === 1).length;
  document.getElementById("statNew").textContent = words.filter(w => w.status === 0).length;
}

function switchTab(tabName, btn) {
  if (autoRunning && tabName !== "auto") stopAutoPlay();
  clearTimeout(quizNextTimer);
  document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
  document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
  btn.classList.add("active");
  document.getElementById(`panel-${tabName}`).classList.add("active");
  if (tabName === "list") renderTable();
  if (tabName === "quiz" && !quizCurrent) resetQuiz();
}

function getFilteredWords(filterType) {
  if (filterType === "unmastered") return words.filter(w => w.status !== 2);
  if (filterType === "new") return words.filter(w => w.status === 0);
  if (filterType === "learning") return words.filter(w => w.status === 1);
  if (filterType === "custom") return words.filter(w => w.isCustom);
  return [...words];
}

// 通常学習
function resetStudyQueue() {
  studyQueue = getFilteredWords(document.getElementById("studyFilter").value);
  studyIdx = 0; renderStudyCard();
}
function shuffleStudyQueue() {
  for (let i = studyQueue.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [studyQueue[i], studyQueue[j]] = [studyQueue[j], studyQueue[i]];
  }
  studyIdx = 0; renderStudyCard();
}
function renderStudyCard() {
  const answerArea = document.getElementById("answerArea"), tapHint = document.getElementById("tapHint");
  if (studyQueue.length === 0) {
    document.getElementById("cardIndex").textContent = "0 / 0";
    document.getElementById("cardStatusBadge").textContent = "";
    document.getElementById("cardEn").textContent = "該当する単語がありません 🎉";
    document.getElementById("cardPos").textContent = "";
    answerArea.classList.add("hidden"); tapHint.classList.add("hidden"); return;
  }
  if (studyIdx >= studyQueue.length) studyIdx = 0;
  const w = studyQueue[studyIdx]; isRevealed = false;
  document.getElementById("cardIndex").textContent = `${studyIdx + 1} / ${studyQueue.length}`;
  document.getElementById("cardStatusBadge").textContent = w.status === 2 ? "習得済み" : w.status === 1 ? "学習中" : "未学習";
  document.getElementById("cardEn").textContent = w.en;
  document.getElementById("cardPos").textContent = w.pos ? `[${w.pos}]` : "";
  document.getElementById("cardJa").textContent = w.ja;
  document.getElementById("cardEx").textContent = w.ex || "";
  answerArea.classList.add("hidden"); tapHint.classList.remove("hidden");
}
function revealAnswer() {
  if (studyQueue.length === 0) return;
  isRevealed = true;
  document.getElementById("answerArea").classList.remove("hidden");
  document.getElementById("tapHint").classList.add("hidden");
}
function rateWord(newStatus) {
  if (studyQueue.length === 0) return;
  const target = words.find(w => w.id === studyQueue[studyIdx].id);
  if (target) { target.status = newStatus; target.reviews = (target.reviews || 0) + 1; target.updatedAt = Date.now(); }
  updateStats(); triggerAutoSave();
  studyIdx++; studyIdx >= studyQueue.length ? resetStudyQueue() : renderStudyCard();
}
function speakText(text) {
  if (!("speechSynthesis" in window)) return;
  window.speechSynthesis.cancel();
  const uttr = new SpeechSynthesisUtterance(text); uttr.lang = "en-US"; uttr.rate = 0.95;
  window.speechSynthesis.speak(uttr);
}
function speakCurrent() { if (studyQueue.length > 0) speakText(studyQueue[studyIdx].en); }

// 四択クイズ
function resetQuiz() {
  clearTimeout(quizNextTimer);
  quizTotalCount = 0; quizCorrectCount = 0; quizStreak = 0;
  quizPool = getFilteredWords(document.getElementById("quizFilter").value);
  updateQuizScoreUI(); nextQuizQuestion();
}
function updateQuizScoreUI() {
  document.getElementById("quizProgress").textContent = `問題 ${quizTotalCount + 1}`;
  document.getElementById("quizScoreText").textContent = `正解: ${quizCorrectCount} / ${quizTotalCount}（連続 ${quizStreak}）`;
}
function nextQuizQuestion() {
  clearTimeout(quizNextTimer);
  quizPool = getFilteredWords(document.getElementById("quizFilter").value);
  const fbEl = document.getElementById("quizFeedback"), nextBtn = document.getElementById("quizNextBtn");
  fbEl.classList.add("hidden"); nextBtn.classList.add("hidden");
  document.getElementById("quizEx").textContent = "";

  if (quizPool.length === 0 || words.length < 4) {
    quizCurrent = null;
    document.getElementById("quizQuestion").textContent = "出題できる単語がありません 🎉";
    document.getElementById("quizPos").textContent = "";
    document.getElementById("quizChoices").innerHTML = "";
    return;
  }
  quizAnswered = false;
  quizCurrent = quizPool[Math.floor(Math.random() * quizPool.length)];
  const distractors = [], usedIds = new Set([quizCurrent.id]);
  for (const cand of [...words].sort(() => Math.random() - 0.5)) {
    if (!usedIds.has(cand.id) && cand.ja !== quizCurrent.ja) {
      usedIds.add(cand.id); distractors.push(cand);
      if (distractors.length === 3) break;
    }
  }
  quizChoicesData = [quizCurrent, ...distractors].sort(() => Math.random() - 0.5);
  renderQuizQuestion();
}
function renderQuizQuestion() {
  if (!quizCurrent) return;
  const dir = document.getElementById("quizDirection").value;
  updateQuizScoreUI();
  document.getElementById("quizQuestion").textContent = dir === "en2ja" ? quizCurrent.en : quizCurrent.ja;
  document.getElementById("quizPos").textContent = quizCurrent.pos ? `[${quizCurrent.pos}]` : "";
  if (dir === "en2ja" && document.getElementById("quizVoice").checked) speakText(quizCurrent.en);
  document.getElementById("quizChoices").innerHTML = quizChoicesData.map((item, idx) => `
    <button class="choice-btn" id="qchoice_${idx}" onclick="selectQuizChoice(${idx})">
      <span class="choice-num">${idx + 1}</span>
      <span>${escapeHtml(dir === "en2ja" ? item.ja : item.en)}</span>
    </button>
  `).join("");
}
function selectQuizChoice(chosenIdx) {
  if (quizAnswered || !quizCurrent) return;
  quizAnswered = true; quizTotalCount++;
  const isCorrect = quizChoicesData[chosenIdx].id === quizCurrent.id;
  const fbEl = document.getElementById("quizFeedback");

  quizChoicesData.forEach((item, idx) => {
    const btn = document.getElementById(`qchoice_${idx}`);
    btn.disabled = true;
    if (item.id === quizCurrent.id) btn.classList.add("correct");
    else if (idx === chosenIdx) btn.classList.add("wrong");
  });

  const target = words.find(w => w.id === quizCurrent.id);
  if (target) {
    target.reviews = (target.reviews || 0) + 1; target.updatedAt = Date.now();
    if (isCorrect) target.status = target.status === 0 ? 1 : 2;
    else target.status = 1;
    updateStats(); triggerAutoSave();
  }

  if (isCorrect) {
    quizCorrectCount++; quizStreak++;
    fbEl.textContent = `○ 正解！ ${quizCurrent.en} ＝ ${quizCurrent.ja}`;
    fbEl.className = "quiz-feedback fb-ok";
  } else {
    quizStreak = 0;
    fbEl.textContent = `× 不正解… 正解は「${quizCurrent.en} ＝ ${quizCurrent.ja}」`;
    fbEl.className = "quiz-feedback fb-ng";
  }
  fbEl.classList.remove("hidden");
  document.getElementById("quizEx").textContent = quizCurrent.ex || "";
  document.getElementById("quizNextBtn").classList.remove("hidden");
  updateQuizScoreUI();
  if (document.getElementById("quizVoice").checked) speakText(quizCurrent.en);
  if (isCorrect && document.getElementById("quizAutoAdvance").checked) {
    quizNextTimer = setTimeout(nextQuizQuestion, 900);
  }
}
function speakQuizWord() { if (quizCurrent) speakText(quizCurrent.en); }

document.addEventListener("keydown", (e) => {
  if (["INPUT", "TEXTAREA", "SELECT"].includes(document.activeElement.tagName)) return;
  if (document.getElementById("panel-study").classList.contains("active")) {
    if (e.code === "Space") { e.preventDefault(); isRevealed ? speakCurrent() : revealAnswer(); }
    if (e.key === "1") rateWord(0); if (e.key === "2") rateWord(1); if (e.key === "3") rateWord(2);
  } else if (document.getElementById("panel-quiz").classList.contains("active")) {
    if (["1", "2", "3", "4"].includes(e.key)) selectQuizChoice(Number(e.key) - 1);
    else if ((e.code === "Space" || e.code === "Enter") && quizAnswered) { e.preventDefault(); nextQuizQuestion(); }
  }
});

// 自動暗記モード
function toggleAutoPlay() { autoRunning ? stopAutoPlay() : startAutoPlay(); }
function startAutoPlay() {
  autoQueue = getFilteredWords(document.getElementById("autoFilter").value);
  if (autoQueue.length === 0) return alert("対象の単語がありません。");
  autoRunning = true; autoIdx = 0;
  const btn = document.getElementById("autoToggleBtn"); btn.textContent = "■ 停止"; btn.className = "btn-danger";
  runAutoStep();
}
function stopAutoPlay() {
  autoRunning = false; clearTimeout(autoTimer); clearInterval(autoProgressTimer);
  const btn = document.getElementById("autoToggleBtn"); btn.textContent = "▶ 自動暗記スタート"; btn.className = "btn-primary";
  document.getElementById("autoPhase").textContent = "停止中";
  document.getElementById("autoProgressBar").style.width = "0%";
}
function animateProgress(durationMs) {
  clearInterval(autoProgressTimer);
  const bar = document.getElementById("autoProgressBar"), start = Date.now();
  bar.style.width = "0%";
  autoProgressTimer = setInterval(() => {
    const pct = Math.min(100, ((Date.now() - start) / durationMs) * 100);
    bar.style.width = pct + "%";
    if (pct >= 100) clearInterval(autoProgressTimer);
  }, 50);
}
function runAutoStep() {
  if (!autoRunning) return;
  if (autoIdx >= autoQueue.length) autoIdx = 0;
  const w = autoQueue[autoIdx];
  const frontMs = Math.max(500, parseFloat(document.getElementById("autoDelayFront").value || 2.5) * 1000);
  const backMs = Math.max(500, parseFloat(document.getElementById("autoDelayBack").value || 2.5) * 1000);
  document.getElementById("autoIndex").textContent = `${autoIdx + 1} / ${autoQueue.length}`;
  document.getElementById("autoPhase").textContent = "英単語提示中...";
  document.getElementById("autoEn").textContent = w.en;
  document.getElementById("autoPos").textContent = w.pos ? `[${w.pos}]` : "";
  document.getElementById("autoJa").textContent = w.ja;
  document.getElementById("autoEx").textContent = w.ex || "";
  document.getElementById("autoAnswerArea").classList.add("hidden");
  if (document.getElementById("autoVoice").checked) speakText(w.en);
  animateProgress(frontMs);
  autoTimer = setTimeout(() => {
    if (!autoRunning) return;
    document.getElementById("autoPhase").textContent = "意味表示中...";
    document.getElementById("autoAnswerArea").classList.remove("hidden");
    animateProgress(backMs);
    autoTimer = setTimeout(() => { if (autoRunning) { autoIdx++; runAutoStep(); } }, backMs);
  }, frontMs);
}

// 一覧・検索
function renderTable() {
  const q = document.getElementById("searchInput").value.trim().toLowerCase();
  const st = document.getElementById("listStatusFilter").value;
  const filtered = words.filter(w => (!q || w.en.toLowerCase().includes(q) || w.ja.toLowerCase().includes(q)) && (st === "all" || String(w.status) === st));
  document.getElementById("wordTableBody").innerHTML = filtered.map((w, idx) => {
    const bCls = w.status === 2 ? "b-mastered" : w.status === 1 ? "b-learning" : "b-new";
    const bTxt = w.status === 2 ? "習得済み" : w.status === 1 ? "学習中" : "未学習";
    const cTag = w.isCustom ? ` <span style="font-size:0.72rem;color:var(--primary)">[追加]</span>` : "";
    return `<tr>
      <td>${idx + 1}</td>
      <td><strong>${escapeHtml(w.en)}</strong>${cTag} <button class="btn-outline" style="padding:2px 6px;font-size:0.75rem;" onclick="speakText('${escapeAttr(w.en)}')">🔊</button></td>
      <td>${escapeHtml(w.pos)}</td><td>${escapeHtml(w.ja)}</td>
      <td><span class="badge ${bCls}">${bTxt}</span></td>
      <td>
        <select onchange="changeWordStatus('${w.id}', this.value)" style="padding:4px;font-size:0.8rem;">
          <option value="0" ${w.status===0?"selected":""}>未学習</option>
          <option value="1" ${w.status===1?"selected":""}>学習中</option>
          <option value="2" ${w.status===2?"selected":""}>習得済み</option>
        </select>
        ${w.isCustom ? `<button class="btn-danger" style="padding:3px 7px;font-size:0.75rem;margin-left:4px;" onclick="deleteCustomWord('${w.id}')">削除</button>` : ""}
      </td>
    </tr>`;
  }).join("");
}
function changeWordStatus(id, val) {
  const t = words.find(w => w.id === id);
  if (t) { t.status = Number(val); t.updatedAt = Date.now(); updateStats(); triggerAutoSave(); renderTable(); }
}
function deleteCustomWord(id) {
  if (!confirm("この追加単語を削除しますか？")) return;
  words = words.filter(w => w.id !== id); updateStats(); triggerAutoSave(); renderTable(); resetStudyQueue();
}

// アップロード・管理
function parseAndMergeWords(newEntries) {
  const map = new Map(words.map(w => [w.en.toLowerCase(), w]));
  let added = 0, updated = 0;
  newEntries.forEach(item => {
    const en = (item.en || "").trim(), ja = (item.ja || "").trim();
    if (!en || !ja) return;
    const key = en.toLowerCase();
    if (map.has(key)) {
      const ex = map.get(key); ex.ja = ja;
      if (item.pos) ex.pos = item.pos.trim(); if (item.ex) ex.ex = item.ex.trim();
      ex.updatedAt = Date.now(); updated++;
    } else {
      const nw = { id: `custom_${Date.now()}_${Math.random().toString(36).slice(2,7)}`, en, ja, pos: (item.pos||"").trim(), ex: (item.ex||"").trim(), status: 0, reviews: 0, isCustom: true, updatedAt: Date.now() };
      words.push(nw); map.set(key, nw); added++;
    }
  });
  if (added > 0 || updated > 0) { persistStateImmediate(); updateStats(); resetStudyQueue(); renderTable(); }
  alert(`インポート完了: 新規追加 ${added}語 / 上書き更新 ${updated}語`);
}
function parseDelimitedText(text) {
  return text.split(/\r?\n/).map(l => l.trim()).filter(Boolean).reduce((acc, line, idx) => {
    const cols = line.split(line.includes("\t") ? "\t" : ",").map(c => c.replace(/^["']|["']$/g, "").trim());
    if (cols.length >= 2 && !(idx === 0 && /^(en|word|english|英単語)$/i.test(cols[0]))) {
      acc.push({ en: cols[0], ja: cols[1], pos: cols[2] || "", ex: cols[3] || "" });
    }
    return acc;
  }, []);
}
function handleFileUpload(e) {
  const file = e.target.files[0]; if (!file) return;
  const r = new FileReader();
  r.onload = (ev) => {
    try {
      if (file.name.toLowerCase().endsWith(".json")) {
        const p = JSON.parse(ev.target.result);
        parseAndMergeWords(Array.isArray(p) ? p : (p.words || []));
      } else parseAndMergeWords(parseDelimitedText(ev.target.result));
    } catch (err) { alert("読み込みに失敗しました。"); }
    e.target.value = "";
  };
  r.readAsText(file, "UTF-8");
}
function importFromTextarea() {
  const arr = parseDelimitedText(document.getElementById("bulkTextarea").value);
  if (arr.length === 0) return alert("「英単語,意味」の形式で入力してください。");
  parseAndMergeWords(arr); document.getElementById("bulkTextarea").value = "";
}
function downloadTemplateCSV() {
  const a = document.createElement("a");
  a.href = URL.createObjectURL(new Blob(["\uFEFFen,ja,pos,ex\nresilient,回復力のある,形,She is remarkably resilient.\n"], { type: "text/csv;charset=utf-8;" }));
  a.download = "vocab_template.csv"; a.click();
}
function exportBackup() {
  const a = document.createElement("a");
  a.href = URL.createObjectURL(new Blob([JSON.stringify({ version: 2, exportedAt: new Date().toISOString(), words }, null, 2)], { type: "application/json" }));
  a.download = `vocab_backup_${new Date().toISOString().slice(0,10)}.json`; a.click();
}
function restoreBackup(e) {
  const file = e.target.files[0]; if (!file) return;
  const r = new FileReader();
  r.onload = (ev) => {
    try {
      const p = JSON.parse(ev.target.result);
      if (!Array.isArray(p.words)) throw new Error();
      words = p.words; persistStateImmediate(); updateStats(); resetStudyQueue(); resetQuiz(); renderTable();
      alert(`${words.length}語を復元しました。`);
    } catch (err) { alert("形式が正しくありません。"); }
    e.target.value = "";
  };
  r.readAsText(file, "UTF-8");
}
function resetAllProgress() {
  if (!confirm("学習ステータスをすべて未学習に戻しますか？")) return;
  words.forEach(w => { w.status = 0; w.reviews = 0; w.updatedAt = Date.now(); });
  persistStateImmediate(); updateStats(); resetStudyQueue(); resetQuiz(); renderTable();
}
function escapeHtml(s) { return String(s||"").replace(/[&<>"']/g, m => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[m])); }
function escapeAttr(s) { return String(s||"").replace(/'/g, "\\'"); }

initApp();
</script>
</body>
</html>
