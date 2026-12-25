<!DOCTYPE html>
<html lang="am">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#070b14" />
  <link rel="manifest" href="./manifest.json" />
  <title>EUEE Prep Pro</title>
  <style>
    :root {
      --bg: #070b14;
      --surface: #0f172a;
      --card: rgba(30, 41, 59, 0.72);
      --border: rgba(148, 163, 184, 0.16);
      --txt: #f8fafc;
      --muted: #94a3b8;
      --acc: #3b82f6;
      --acc2: #6366f1;
      --ok: #10b981;
      --bad: #ef4444;
      --warn: #f59e0b;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      background: radial-gradient(circle at top right, #172554 0%, var(--bg) 42%);
      background-attachment: fixed;
      color: var(--txt);
      padding-bottom: 84px;
      min-height: 100vh;
    }
    header {
      position: sticky; top: 0; z-index: 20;
      padding: 14px 16px;
      background: rgba(7, 11, 20, 0.82);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border);
      display: flex; justify-content: space-between; align-items: center;
    }
    .brand { display: flex; align-items: center; gap: 10px; }
    .logo {
      width: 34px; height: 34px; border-radius: 10px;
      background: linear-gradient(135deg, var(--acc), var(--acc2));
      display: grid; place-items: center; font-weight: 800; font-size: 16px;
      box-shadow: 0 4px 14px rgba(59, 130, 246, 0.35);
    }
    .brand h1 { margin: 0; font-size: 17px; letter-spacing: 0.2px; }
    .brand small { display: block; font-size: 11px; color: var(--muted); }
    .pill {
      font-size: 11px; font-weight: 600; color: #bfdbfe;
      background: rgba(59, 130, 246, 0.16); border: 1px solid rgba(59, 130, 246, 0.35);
      padding: 4px 10px; border-radius: 999px;
    }

    main { max-width: 720px; margin: 0 auto; padding: 14px; }
    .stats {
      display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 14px;
    }
    .stat {
      background: var(--card); border: 1px solid var(--border); border-radius: 14px;
      padding: 10px 6px; text-align: center; backdrop-filter: blur(10px);
    }
    .stat b { display: block; font-size: 17px; color: #fff; }
    .stat span { font-size: 10px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.4px; }

    .tab { display: none; animation: fadeIn 0.22s ease; }
    .tab.active { display: block; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

    .card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 18px; padding: 16px; margin-bottom: 14px;
      backdrop-filter: blur(12px); box-shadow: 0 8px 24px rgba(0, 0, 0, 0.22);
    }
    .card-title { font-size: 14px; font-weight: 700; margin: 0 0 10px; display: flex; justify-content: space-between; align-items: center; }

    label { display: block; font-size: 11px; color: var(--muted); margin: 10px 0 4px; font-weight: 600; }
    select, input, textarea {
      width: 100%; background: rgba(7, 11, 20, 0.75); color: var(--txt);
      border: 1px solid rgba(148, 163, 184, 0.22); border-radius: 12px;
      padding: 11px 12px; font-size: 14px; outline: none; transition: border-color 0.2s;
    }
    select:focus, input:focus, textarea:focus { border-color: var(--acc); }
    textarea { min-height: 92px; resize: vertical; line-height: 1.5; }
    .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }

    .btn {
      width: 100%; border: 0; border-radius: 12px; padding: 12px;
      font-weight: 600; font-size: 14px; color: #fff; cursor: pointer;
      background: linear-gradient(135deg, var(--acc), var(--acc2));
      margin-top: 12px; box-shadow: 0 4px 14px rgba(59, 130, 246, 0.28);
      transition: transform 0.12s, opacity 0.2s;
    }
    .btn:active { transform: scale(0.98); }
    .btn.sec { background: rgba(51, 65, 85, 0.8); box-shadow: none; }
    .btn.ok { background: linear-gradient(135deg, #059669, #10b981); box-shadow: none; }
    .btn.sm { width: auto; margin: 0; padding: 7px 12px; font-size: 12px; border-radius: 9px; }
    .btn.del { background: rgba(239, 68, 68, 0.18); color: #fca5a5; border: 1px solid rgba(239, 68, 68, 0.35); box-shadow: none; }

    .filters { display: flex; gap: 6px; overflow-x: auto; padding-bottom: 6px; margin-bottom: 8px; scrollbar-width: none; }
    .filters::-webkit-scrollbar { display: none; }
    .chip {
      flex: 0 0 auto; border: 1px solid var(--border); background: rgba(15, 23, 42, 0.8);
      color: var(--muted); padding: 6px 12px; border-radius: 999px; font-size: 12px; cursor: pointer;
    }
    .chip.active { background: var(--acc); color: #fff; border-color: var(--acc); }

    .item {
      background: rgba(7, 11, 20, 0.62); border: 1px solid var(--border);
      border-radius: 14px; padding: 12px; margin-top: 10px;
      display: flex; justify-content: space-between; align-items: flex-start; gap: 10px;
    }
    .item-body { flex: 1; min-width: 0; }
    .item-title { font-weight: 700; font-size: 14px; word-break: break-word; }
    .meta { font-size: 11px; color: var(--muted); margin-top: 4px; }
    .note-text { margin-top: 8px; font-size: 13px; line-height: 1.55; color: #e2e8f0; white-space: pre-wrap; }
    .actions { display: flex; gap: 6px; flex-shrink: 0; }

    .progress { height: 6px; background: rgba(148, 163, 184, 0.16); border-radius: 999px; overflow: hidden; margin: 8px 0 14px; }
    .progress > div { height: 100%; background: linear-gradient(90deg, var(--acc), var(--ok)); transition: width 0.3s; }
    .opt {
      display: block; width: 100%; text-align: left; background: rgba(7, 11, 20, 0.72);
      border: 1px solid var(--border); margin-top: 8px; padding: 12px;
      border-radius: 12px; color: var(--txt); font-size: 14px; cursor: pointer; transition: 0.15s;
    }
    .opt.ok { border-color: var(--ok); background: rgba(16, 185, 129, 0.2); }
    .opt.bad { border-color: var(--bad); background: rgba(239, 68, 68, 0.2); }
    .exp-box { margin-top: 10px; padding: 10px; border-radius: 10px; background: rgba(59, 130, 246, 0.12); border: 1px solid rgba(59, 130, 246, 0.3); font-size: 13px; color: #dbeafe; }

    nav {
      position: fixed; bottom: 0; left: 0; right: 0; z-index: 30;
      background: rgba(7, 11, 20, 0.92); backdrop-filter: blur(16px);
      border-top: 1px solid var(--border);
      display: grid; grid-template-columns: repeat(4, 1fr);
      padding: 6px 8px 10px;
    }
    nav button {
      border: 0; background: transparent; color: var(--muted);
      display: flex; flex-direction: column; align-items: center; gap: 4px;
      font-size: 11px; font-weight: 600; padding: 6px 4px; cursor: pointer; border-radius: 10px;
    }
    nav button svg { width: 20px; height: 20px; stroke: currentColor; fill: none; stroke-width: 2; }
    nav button.active { color: #60a5fa; background: rgba(59, 130, 246, 0.12); }

    .toast {
      position: fixed; top: 68px; left: 50%; transform: translateX(-50%);
      background: #10b981; color: #fff; padding: 9px 16px; border-radius: 999px;
      font-size: 13px; font-weight: 600; z-index: 50; display: none;
      box-shadow: 0 8px 20px rgba(0,0,0,0.35);
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">E</div>
      <div>
        <h1>EUEE Prep Pro</h1>
        <small>Grade 9–12 Natural Science</small>
      </div>
    </div>
    <span class="pill">PRO</span>
  </header>

  <div id="toast" class="toast"></div>

  <main>
    <div class="stats">
      <div class="stat"><b id="sPdf">0</b><span>PDFs</span></div>
      <div class="stat"><b id="sNote">0</b><span>Notes</span></div>
      <div class="stat"><b id="sQuiz">0</b><span>Quiz</span></div>
      <div class="stat"><b id="sAlarm">0</b><span>Alarms</span></div>
    </div>

    <!-- 1. PDF TAB -->
    <section id="pdfTab" class="tab active">
      <div class="card">
        <div class="card-title">PDF አስገባ (G9–G12)</div>
        <div class="grid2">
          <div>
            <label>Grade</label>
            <select id="pGrade"><option>Grade 9</option><option>Grade 10</option><option>Grade 11</option><option selected>Grade 12</option></select>
          </div>
          <div>
            <label>Subject</label>
            <select id="pSubj"><option>Physics</option><option>Chemistry</option><option>Biology</option><option>Mathematics</option><option>English</option></select>
          </div>
        </div>
        <label>Unit / Chapter</label>
        <input id="pUnit" placeholder="ምሳሌ፡ Unit 2 - Microorganisms" />
        <label>PDF ፋይል ምረጥ</label>
        <input id="pFile" type="file" accept="application/pdf" />
        <button class="btn" onclick="savePdf()">PDF አስቀምጥ</button>
      </div>

      <div class="card">
        <div class="card-title">የተቀመጡ PDFs</div>
        <div class="filters" id="pdfFilters"></div>
        <div id="pdfList"></div>
      </div>
    </section>

    <!-- 2. SHORT NOTES TAB -->
    <section id="noteTab" class="tab">
      <div class="card">
        <div class="card-title">አዲስ Short Note</div>
        <div class="grid2">
          <div>
            <label>Grade</label>
            <select id="nGrade"><option>Grade 9</option><option>Grade 10</option><option>Grade 11</option><option selected>Grade 12</option></select>
          </div>
          <div>
            <label>Subject</label>
            <select id="nSubj"><option>Physics</option><option>Chemistry</option><option>Biology</option><option>Mathematics</option><option>English</option></select>
          </div>
        </div>
        <label>Unit / Topic</label>
        <input id="nUnit" placeholder="ምሳሌ፡ Unit 1 - Motion & Vectors" />
        <label>Short Note</label>
        <textarea id="nText" placeholder="ዋና ዋና ነጥቦችን ወይም ፎርሙላዎችን እዚህ ጻፍ..."></textarea>
        <button class="btn" onclick="saveNote()">ኖት አስቀምጥ</button>
      </div>

      <div class="card">
        <input id="nSearch" placeholder="በርዕስ፣ በSubject ወይም በቃል ፈልግ..." oninput="renderNotes()" />
        <div id="noteList"></div>
      </div>
    </section>

    <!-- 3. QUIZ TAB -->
    <section id="quizTab" class="tab">
      <div class="card">
        <div class="card-title">
          <span>AI Quiz አስገባ (JSON)</span>
          <button class="btn sm sec" onclick="copyAiPrompt()">AI Prompt ኮፒ</button>
        </div>
        <textarea id="qJson" placeholder='[{"unit":"G12 Bio Unit 2","q":"ጥያቄ...","opts":["A","B","C","D"],"ans":0,"exp":"አጭር ማብራሪያ"}]'></textarea>
        <div class="grid2">
          <button class="btn" onclick="importQuiz()">ጥያቄ አስገባ</button>
          <button class="btn sec" onclick="clearQuiz()">ሁሉንም አጽዳ</button>
        </div>
      </div>

      <div class="card">
        <div class="card-title">
          <span id="quizMeta">ጥያቄ የለም</span>
          <span class="pill" id="quizScoreBadge">0 / 0</span>
        </div>
        <div class="progress"><div id="quizBar" style="width:0%"></div></div>
        <div id="quizBox"></div>
      </div>
    </section>

    <!-- 4. ALARM TAB -->
    <section id="alarmTab" class="tab">
      <div class="card">
        <div class="card-title">የጥናት አላርም</div>
        <label>የጥናት ርዕስ</label>
        <input id="aTitle" placeholder="ምሳሌ፡ Physics Unit 3 Revision" />
        <label>ሰዓት</label>
        <input id="aTime" type="time" />
        <button class="btn" onclick="saveAlarm()">አላርም አስቀምጥ</button>
        <div class="meta" style="margin-top:8px;">ማሳሰቢያ፡ አፑ ክፍት ሲሆን በሰዓቱ ድምጽ + ማሳወቂያ ያሰማል።</div>
      </div>

      <div class="card">
        <div class="card-title">የተቀመጡ አላርሞች</div>
        <div id="alarmList"></div>
      </div>
    </section>
  </main>

  <nav>
    <button class="active" onclick="go('pdfTab', this)">
      <svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>
      PDF
    </button>
    <button onclick="go('noteTab', this)">
      <svg viewBox="0 0 24 24"><path d="M12 20h9"/><path d="M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>
      Notes
    </button>
    <button onclick="go('quizTab', this)">
      <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M9.1 9a3 3 0 0 1 5.8 1c0 2-3 3-3 3"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>
      Quiz
    </button>
    <button onclick="go('alarmTab', this)">
      <svg viewBox="0 0 24 24"><circle cx="12" cy="13" r="8"/><path d="M12 9v4l2 2"/><path d="M5 3 2 6"/><path d="m22 6-3-3"/></svg>
      Alarm
    </button>
  </nav>

  <script>
    const K = { pdf: "euee_pdf_v2", note: "euee_note_v2", quiz: "euee_quiz_v2", alarm: "euee_alarm_v2" };
    const SUBJECTS = ["All", "Physics", "Chemistry", "Biology", "Mathematics", "English"];
    let activePdfSubj = "All";

    const get = (k) => JSON.parse(localStorage.getItem(k) || "[]");
    const set = (k, v) => { localStorage.setItem(k, JSON.stringify(v)); updateStats(); };
    const esc = (s) => String(s ?? "").replace(/[&<>"']/g, c => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c]));

    function toast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg; t.style.display = "block";
      clearTimeout(t._tm); t._tm = setTimeout(() => t.style.display = "none", 2200);
    }

    function updateStats() {
      document.getElementById("sPdf").textContent = get(K.pdf).length;
      document.getElementById("sNote").textContent = get(K.note).length;
      document.getElementById("sQuiz").textContent = get(K.quiz).length;
      document.getElementById("sAlarm").textContent = get(K.alarm).length;
    }

    function go(id, btn) {
      document.querySelectorAll(".tab").forEach(t => t.classList.remove("active"));
      document.getElementById(id).classList.add("active");
      document.querySelectorAll("nav button").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
    }

    // --- IndexedDB for PDFs ---
    let db;
    const req = indexedDB.open("EUEE_PRO_DB", 1);
    req.onupgradeneeded = (e) => e.target.result.createObjectStore("pdfs", { keyPath: "id" });
    req.onsuccess = (e) => { db = e.target.result; renderPdfFilters(); renderPdfs(); };

    function renderPdfFilters() {
      document.getElementById("pdfFilters").innerHTML = SUBJECTS.map(s =>
        `<button class="chip ${s === activePdfSubj ? 'active' : ''}" onclick="activePdfSubj='${s}';renderPdfFilters();renderPdfs();">${s}</button>`
      ).join("");
    }

    function savePdf() {
      const f = document.getElementById("pFile").files[0];
      if (!f || !db) return toast("እባክህ PDF ፋይል ምረጥ");
      const id = Date.now();
      const meta = {
        id,
        grade: document.getElementById("pGrade").value,
        subj: document.getElementById("pSubj").value,
        unit: document.getElementById("pUnit").value.trim() || f.name,
        size: (f.size / (1024 * 1024)).toFixed(1) + " MB"
      };
      const tx = db.transaction("pdfs", "readwrite");
      tx.objectStore("pdfs").put({ id, blob: f });
      tx.oncomplete = () => {
        const list = get(K.pdf); list.unshift(meta); set(K.pdf, list);
        document.getElementById("pFile").value = ""; document.getElementById("pUnit").value = "";
        renderPdfs(); toast("PDF ተቀምጧል");
      };
    }

    function openPdf(id) {
      db.transaction("pdfs", "readonly").objectStore("pdfs").get(id).onsuccess = (e) => {
        if (!e.target.result) return toast("ፋይሉ አልተገኘም");
        window.open(URL.createObjectURL(e.target.result.blob), "_blank");
      };
    }

    function delPdf(id) {
      set(K.pdf, get(K.pdf).filter(x => x.id !== id));
      if (db) db.transaction("pdfs", "readwrite").objectStore("pdfs").delete(id);
      renderPdfs(); toast("PDF ተሰርዟል");
    }

    function renderPdfs() {
      const items = get(K.pdf).filter(x => activePdfSubj === "All" || x.subj === activePdfSubj);
      document.getElementById("pdfList").innerHTML = items.length ? items.map(x => `
        <div class="item">
          <div class="item-body">
            <div class="item-title">${esc(x.unit)}</div>
            <div class="meta">${esc(x.grade)} • ${esc(x.subj)} • ${esc(x.size || "")}</div>
          </div>
          <div class="actions">
            <button class="btn sm sec" onclick="openPdf(${x.id})">ክፈት</button>
            <button class="btn sm del" onclick="delPdf(${x.id})">X</button>
          </div>
        </div>`).join("") : `<div class="meta">ምንም PDF አልተገኘም።</div>`;
    }

    // --- Short Notes ---
    function saveNote() {
      const text = document.getElementById("nText").value.trim();
      if (!text) return toast("ኖት ጻፍ");
      const list = get(K.note);
      list.unshift({
        id: Date.now(),
        grade: document.getElementById("nGrade").value,
        subj: document.getElementById("nSubj").value,
        unit: document.getElementById("nUnit").value.trim() || "General",
        text
      });
      set(K.note, list);
      document.getElementById("nText").value = "";
      renderNotes(); toast("ኖት ተቀምጧል");
    }
    function delNote(id) { set(K.note, get(K.note).filter(x => x.id !== id)); renderNotes(); }
    function renderNotes() {
      const q = (document.getElementById("nSearch").value || "").toLowerCase();
      const items = get(K.note).filter(x => (x.unit + x.subj + x.grade + x.text).toLowerCase().includes(q));
      document.getElementById("noteList").innerHTML = items.length ? items.map(x => `
        <div class="item">
          <div class="item-body">
            <div class="item-title">${esc(x.unit)}</div>
            <div class="meta">${esc(x.grade)} • ${esc(x.subj)}</div>
            <div class="note-text">${esc(x.text)}</div>
          </div>
          <button class="btn sm del" onclick="delNote(${x.id})">X</button>
        </div>`).join("") : `<div class="meta">ምንም ኖት የለም።</div>`;
    }

    // --- Quiz ---
    let qIdx = 0, qScore = 0;
    function copyAiPrompt() {
      const p = `Create 10 Grade 12 EUEE multiple-choice questions from this unit. Output ONLY valid JSON array with no extra text: [{"unit":"Unit Name","q":"Question?","opts":["Option A","Option B","Option C","Option D"],"ans":0,"exp":"Short explanation"}]`;
      navigator.clipboard?.writeText(p).then(() => toast("AI Prompt ኮፒ ሆኗል")).catch(() => alert(p));
    }
    function importQuiz() {
      try {
        const arr = JSON.parse(document.getElementById("qJson").value.trim());
        if (!Array.isArray(arr) || !arr.length) throw 0;
        set(K.quiz, get(K.quiz).concat(arr));
        document.getElementById("qJson").value = "";
        qIdx = 0; qScore = 0; renderQuiz(); toast(arr.length + " ጥያቄዎች ገብተዋል");
      } catch { toast("ትክክለኛ JSON አስገባ"); }
    }
    function clearQuiz() { set(K.quiz, []); qIdx = 0; qScore = 0; renderQuiz(); toast("ጥያቄዎች ጸድተዋል"); }
    function renderQuiz() {
      const items = get(K.quiz);
      const box = document.getElementById("quizBox");
      const pct = items.length ? Math.round((Math.min(qIdx, items.length) / items.length) * 100) : 0;
      document.getElementById("quizBar").style.width = pct + "%";
      document.getElementById("quizScoreBadge").textContent = `${qScore} / ${items.length}`;
      document.getElementById("quizMeta").textContent = items.length ? `ጥያቄ ${Math.min(qIdx + 1, items.length)} ከ ${items.length}` : "ጥያቄ የለም";

      if (!items.length) { box.innerHTML = `<div class="meta">ከላይ AI Prompt ኮፒ አድርገህ ከPDFህ ጥያቄ አውጥተህ እዚህ ለጥፍ።</div>`; return; }
      if (qIdx >= items.length) {
        box.innerHTML = `<div style="text-align:center;padding:12px 0;"><h3>ጨርሰሃል!</h3><p class="meta">ውጤትህ: <b style="color:#fff;">${qScore} / ${items.length}</b></p><button class="btn ok" onclick="qIdx=0;qScore=0;renderQuiz()">እንደገና ጀምር</button></div>`;
        return;
      }
      const it = items[qIdx];
      box.innerHTML = `<div class="meta">${esc(it.unit || "")}</div><div style="margin:8px 0 10px;font-weight:700;font-size:15px;">${esc(it.q)}</div>` +
        it.opts.map((o, i) => `<button class="opt" onclick="ans(this,${i},${it.ans})">${esc(o)}</button>`).join("") +
        `<div id="expSlot"></div>`;
    }
    function ans(btn, pick, right) {
      const opts = document.querySelectorAll(".opt");
      opts.forEach((b, i) => {
        b.disabled = true;
        if (i === right) b.classList.add("ok");
      });
      if (pick === right) qScore++; else btn.classList.add("bad");
      const it = get(K.quiz)[qIdx];
      document.getElementById("expSlot").innerHTML =
        (it.exp ? `<div class="exp-box">${esc(it.exp)}</div>` : "") +
        `<button class="btn" onclick="qIdx++;renderQuiz()">ቀጣይ ጥያቄ →</button>`;
    }

    // --- Alarms + Beep ---
    function playBeep() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator(); const g = ctx.createGain();
        osc.type = "sine"; osc.frequency.value = 880;
        osc.connect(g); g.connect(ctx.destination);
        osc.start(); g.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + 1.2);
        osc.stop(ctx.currentTime + 1.2);
      } catch {}
    }
    function saveAlarm() {
      const t = document.getElementById("aTime").value;
      if (!t) return toast("ሰዓት ምረጥ");
      const items = get(K.alarm);
      items.push({ id: Date.now(), title: document.getElementById("aTitle").value.trim() || "የጥናት ሰዓት", time: t, fired: "" });
      set(K.alarm, items);
      document.getElementById("aTitle").value = "";
      renderAlarms(); toast("አላርም ተቀምጧል");
      if ("Notification" in window && Notification.permission === "default") Notification.requestPermission();
    }
    function delAlarm(id) { set(K.alarm, get(K.alarm).filter(x => x.id !== id)); renderAlarms(); }
    function renderAlarms() {
      const items = get(K.alarm);
      document.getElementById("alarmList").innerHTML = items.length ? items.map(x => `
        <div class="item">
          <div class="item-body"><div class="item-title">${esc(x.time)}</div><div class="meta">${esc(x.title)}</div></div>
          <button class="btn sm del" onclick="delAlarm(${x.id})">X</button>
        </div>`).join("") : `<div class="meta">ምንም አላርም የለም።</div>`;
    }
    setInterval(() => {
      const now = new Date(), hhmm = now.toTimeString().slice(0, 5), day = now.toDateString();
      const items = get(K.alarm); let changed = false;
      items.forEach(a => {
        if (a.time === hhmm && a.fired !== day) {
          a.fired = day; changed = true; playBeep();
          if ("Notification" in window && Notification.permission === "granted") new Notification("EUEE Prep Pro", { body: a.title });
          else alert("የጥናት አላርም: " + a.title);
        }
      });
      if (changed) set(K.alarm, items);
    }, 15000);

    if ("serviceWorker" in navigator) navigator.serviceWorker.register("./sw.js").catch(() => {});
    updateStats(); renderNotes(); renderQuiz(); renderAlarms();
  </script>
</body>
</html>
