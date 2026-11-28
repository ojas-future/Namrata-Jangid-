<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ojas - Custom Focus & Global Notes Hub</title>
  <link rel="icon" type="image/png" href="logo.png" />
  <link rel="apple-touch-icon" href="logo.png" />
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', sans-serif; }
    body {
      background: linear-gradient(rgba(15, 15, 28, 0.82), rgba(15, 15, 28, 0.9)), url('bg.jpg');
      background-color: #1e1e2f;
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      color: #ffffff;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 18px;
    }
    .container { width: 100%; max-width: 420px; }
    .header { text-align: center; margin-bottom: 16px; }
    .app-logo {
      width: 68px; height: 68px; border-radius: 18px; object-fit: cover;
      border: 2px solid #a78bfa; margin-bottom: 8px;
    }
    .header h1 { font-size: 1.6rem; color: #a78bfa; }
    .header p { font-size: 0.8rem; color: #cbd5e1; }
    .tabs {
      display: flex; gap: 6px; background: rgba(255, 255, 255, 0.08);
      padding: 6px; border-radius: 14px; margin-bottom: 16px;
    }
    .tab-btn {
      flex: 1; padding: 10px 6px; border: none; border-radius: 10px;
      background: transparent; color: #cbd5e1; font-size: 0.82rem; font-weight: 600; cursor: pointer;
    }
    .tab-btn.active { background: #8b5cf6; color: #ffffff; }
    .section { display: none; }
    .section.active { display: block; }
    .card {
      background: rgba(255, 255, 255, 0.1);
      backdrop-filter: blur(12px);
      border-radius: 20px; padding: 22px;
      box-shadow: 0 8px 25px rgba(0,0,0,0.4);
    }

    /* Custom Timer Controls */
    .timer-box { text-align: center; }
    .presets { display: flex; gap: 8px; justify-content: center; margin-bottom: 12px; }
    .preset-btn {
      background: rgba(167, 139, 250, 0.2);
      color: #ddd6fe;
      border: 1px solid rgba(167, 139, 250, 0.4);
      padding: 6px 12px;
      border-radius: 8px;
      font-size: 0.8rem;
      cursor: pointer;
    }
    .custom-input-row {
      display: flex; gap: 8px; justify-content: center; margin-bottom: 10px;
    }
    .custom-min {
      width: 110px; padding: 7px 10px; border-radius: 8px;
      border: 1px solid rgba(255,255,255,0.25);
      background: rgba(0,0,0,0.35); color: white; font-size: 0.85rem; text-align: center;
    }
    .set-btn {
      background: #6366f1; color: white; border: none;
      padding: 7px 14px; border-radius: 8px; font-size: 0.85rem; font-weight: 600; cursor: pointer;
    }
    .time { font-size: 3.5rem; font-weight: bold; margin: 14px 0; }
    .btn-group { display: flex; gap: 8px; justify-content: center; }
    button.action {
      border: none; padding: 10px 18px; border-radius: 10px;
      font-size: 0.9rem; font-weight: 600; cursor: pointer;
    }
    .start { background: #8b5cf6; color: white; }
    .pause { background: #475569; color: white; }
    .reset { background: #ef4444; color: white; }

    /* Library & Notes */
    input.search {
      width: 100%; padding: 10px 14px; border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.2);
      background: rgba(0,0,0,0.35); color: white; margin-bottom: 12px; font-size: 0.9rem;
    }
    .lib-item {
      background: rgba(255,255,255,0.08);
      padding: 14px; border-radius: 14px; margin-bottom: 10px; border-left: 4px solid #a78bfa;
    }
    .lib-tag {
      font-size: 0.7rem; background: rgba(167,139,250,0.25);
      color: #ddd6fe; padding: 3px 8px; border-radius: 6px; display: inline-block; margin-bottom: 6px;
    }
    .lib-title { font-size: 1rem; font-weight: bold; margin-bottom: 4px; color: #fff; }
    .lib-text { font-size: 0.85rem; color: #e2e8f0; line-height: 1.4; }
    textarea {
      width: 100%; height: 85px; background: rgba(0,0,0,0.35);
      border: 1px solid rgba(255,255,255,0.2); border-radius: 12px;
      padding: 10px; color: white; font-size: 0.9rem; resize: none; margin-bottom: 10px;
    }
    .save-btn { width: 100%; background: #10b981; color: white; }
    .note-item {
      background: rgba(255,255,255,0.08); padding: 10px 12px;
      border-radius: 10px; font-size: 0.85rem; margin-top: 8px;
      display: flex; justify-content: space-between; align-items: center; gap: 10px;
    }
    .del-btn { background: #ef4444; color: white; border: none; padding: 4px 8px; border-radius: 6px; font-size: 0.75rem; }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <img src="logo.png" alt="Ojas Logo" class="app-logo" onerror="this.style.display='none'" />
      <h1>✨ Ojas</h1>
      <p>By Namrata Jangid • Global Study & Notes Hub</p>
    </div>

    <div class="tabs">
      <button class="tab-btn active" onclick="switchTab('timer', this)">⏳ Focus</button>
      <button class="tab-btn" onclick="switchTab('library', this)">📚 Ojas Notes</button>
      <button class="tab-btn" onclick="switchTab('mynotes', this)">✍️ My Notes</button>
    </div>

    <!-- Custom Timer Section -->
    <div id="timer" class="section active card timer-box">
      <div class="presets">
        <button class="preset-btn" onclick="setMinutes(15)">15 min</button>
        <button class="preset-btn" onclick="setMinutes(25)">25 min</button>
        <button class="preset-btn" onclick="setMinutes(50)">50 min</button>
      </div>
      <div class="custom-input-row">
        <input type="number" id="customMinInput" class="custom-min" min="1" max="300" placeholder="Custom mins" />
        <button class="set-btn" onclick="applyCustomMinutes()">Set</button>
      </div>
      <div class="time" id="t">25:00</div>
      <div class="btn-group">
        <button class="action start" onclick="start()">Start</button>
        <button class="action pause" onclick="pause()">Pause</button>
        <button class="action reset" onclick="reset()">Reset</button>
      </div>
    </div>

    <!-- Ojas Notes Library -->
    <div id="library" class="section card">
      <input type="text" class="search" id="searchInput" onkeyup="filterLibrary()" placeholder="🔍 Search notes (e.g. Science, Focus, English)..." />
      <div id="libraryList"></div>
    </div>

    <!-- Personal Notes -->
    <div id="mynotes" class="section card">
      <textarea id="noteInput" placeholder="Write your personal study notes here..."></textarea>
      <button class="action save-btn" onclick="addNote()">+ Save My Note</button>
      <div id="noteList"></div>
    </div>
  </div>

  <script>
    function switchTab(tabId, btn) {
      document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      document.getElementById(tabId).classList.add('active');
      btn.classList.add('active');
    }

    // Custom Timer JavaScript
    let defaultSec = 25 * 60;
    let sec = defaultSec;
    let timer = null;

    function show() {
      let m = Math.floor(sec / 60);
      let s = sec % 60;
      document.getElementById('t').innerText = (m < 10 ? '0' : '') + m + ':' + (s < 10 ? '0' : '') + s;
    }

    function setMinutes(mins) {
      pause();
      defaultSec = mins * 60;
      sec = defaultSec;
      show();
    }

    function applyCustomMinutes() {
      const val = parseInt(document.getElementById('customMinInput').value);
      if (!val || val <= 0) {
        alert("Please enter valid minutes (e.g. 10, 30, 60)");
        return;
      }
      setMinutes(val);
      document.getElementById('customMinInput').value = '';
    }

    function start() {
      if (timer !== null) return;
      timer = setInterval(() => {
        if (sec > 0) {
          sec--;
          show();
        } else {
          pause();
          alert("🎉 Focus Session Complete! Great job!");
        }
      }, 1000);
    }

    function pause() {
      clearInterval(timer);
      timer = null;
    }

    function reset() {
      pause();
      sec = defaultSec;
      show();
    }

    // Ojas Notes Library
    const libraryData = [
      {
        category: "Productivity • Global",
        title: "The 25-Minute Rule (Pomodoro)",
        content: "Study for 25 minutes with zero phone distraction, then take a 5-minute break. After 4 rounds, take a 20-minute break."
      },
      {
        category: "Science • Physics",
        title: "Newton's Three Laws of Motion",
        content: "1st Law: An object stays at rest or motion unless acted upon by force. 2nd Law: F = m × a. 3rd Law: Every action has an equal and opposite reaction."
      },
      {
        category: "English • Communication",
        title: "5 Daily Vocabulary Words",
        content: "1. Resilient (strong), 2. Ephemeral (short-lived), 3. Lucid (clear), 4. Diligent (hardworking), 5. Serene (peaceful)."
      },
      {
        category: "Self-Growth • Mindset",
        title: "How to Build Consistency",
        content: "Do not wait for motivation. Start with just 10 minutes a day—small daily steps create massive results over 1 year."
      }
    ];

    function renderLibrary(data) {
      const container = document.getElementById('libraryList');
      container.innerHTML = '';
      data.forEach(item => {
        container.innerHTML += `
          <div class="lib-item">
            <span class="lib-tag">${item.category}</span>
            <div class="lib-title">${item.title}</div>
            <div class="lib-text">${item.content}</div>
          </div>`;
      });
    }

    function filterLibrary() {
      const q = document.getElementById('searchInput').value.toLowerCase();
      const filtered = libraryData.filter(item =>
        item.title.toLowerCase().includes(q) ||
        item.category.toLowerCase().includes(q) ||
        item.content.toLowerCase().includes(q)
      );
      renderLibrary(filtered);
    }

    

    
