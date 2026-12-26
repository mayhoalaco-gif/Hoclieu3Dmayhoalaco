<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Học liệu số Toán 11 | Mô phỏng tương tác 3D</title>
  <style>
    :root {
      --bg: #f8fafc;
      --surface: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
    }
    body.dark {
      --bg: #0f172a;
      --surface: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --border: #334155;
      --primary: #3b82f6;
      --primary-hover: #60a5fa;
      --shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      transition: background 0.2s, color 0.2s;
    }
    .container { max-width: 1120px; margin: 0 auto; padding: 24px 16px 48px; }

    /* Header */
    .badge {
      display: inline-block;
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.06em;
      color: var(--primary);
      background: rgba(37, 99, 235, 0.1);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 10px;
    }
    h1 { font-size: 26px; margin-bottom: 6px; }
    .subtitle { color: var(--muted); font-size: 15px; margin-bottom: 20px; }

    /* Toolbar */
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 12px 16px;
      border-radius: 14px;
      box-shadow: var(--shadow);
      margin-bottom: 24px;
    }
    .toolbar-group { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    .stats { font-size: 13px; color: var(--muted); display: flex; gap: 16px; flex-wrap: wrap; }
    .stats strong { color: var(--text); }

    button, select {
      font: inherit;
      font-size: 14px;
      padding: 8px 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      cursor: pointer;
      transition: 0.15s;
    }
    button:hover, select:hover { border-color: var(--primary); }
    .btn-primary {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }
    .btn-primary:hover { background: var(--primary-hover); }

    /* Grid */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
      gap: 16px;
    }
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 18px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
      cursor: pointer;
      transition: transform 0.15s, border-color 0.15s;
    }
    .card:hover { transform: translateY(-3px); border-color: var(--primary); }
    .card-top { display: flex; justify-content: space-between; align-items: center; font-size: 12px; color: var(--muted); }
    .card-num { font-weight: 700; color: var(--primary); }
    .card h3 { font-size: 17px; margin: 4px 0; }
    .card p { font-size: 14px; color: var(--muted); }
    .card-actions { display: flex; justify-content: space-between; align-items: center; padding-top: 8px; border-top: 1px solid var(--border); }

    /* Viewer Modal */
    .modal {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.8);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 1000;
      padding: 16px;
    }
    .modal.open { display: flex; }
    .viewer-box {
      width: 100%;
      height: 100%;
      max-width: 1360px;
      max-height: 92vh;
      background: var(--surface);
      border-radius: 16px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      border: 1px solid var(--border);
    }
    .viewer-header {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      justify-content: space-between;
      padding: 10px 16px;
      border-bottom: 1px solid var(--border);
    }
    .viewer-title { font-weight: 700; font-size: 15px; }
    .viewer-frame { flex: 1; width: 100%; border: none; background: #0f172a; }

    /* QR Modal */
    .qr-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 24px;
      width: 100%;
      max-width: 400px;
      text-align: center;
    }
    .qr-box h2 { font-size: 18px; margin-bottom: 8px; }
    .qr-box p { font-size: 13px; color: var(--muted); margin-bottom: 16px; }
    .qr-img { width: 220px; height: 220px; margin: 0 auto 16px; display: block; border-radius: 12px; background: #fff; padding: 8px; }
    .qr-input {
      width: 100%;
      padding: 8px 10px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      margin-bottom: 12px;
      font-size: 13px;
    }

    /* Footer */
    footer {
      margin-top: 40px;
      padding-top: 20px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      font-size: 13px;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <div class="container">
    <span class="badge">HỌC LIỆU SỐ TOÁN 11 · MÔ PHỎNG TƯƠNG TÁC 3D</span>
    <h1>Chương 4: Quan hệ song song trong không gian</h1>
    <p class="subtitle">Bài 05. Phép chiếu song song · <span id="lessonCount">0</span> học liệu</p>

    <div class="toolbar">
      <div class="toolbar-group">
        <button class="btn-primary" onclick="openQR(window.location.href)">Mã QR trang này</button>
        <select id="sortSelect" onchange="renderCards()">
          <option value="default">Thứ tự gốc</option>
          <option value="popular">Mở nhiều nhất</option>
        </select>
        <button id="themeBtn" onclick="toggleTheme()">Chế độ Tối</button>
      </div>
      <div class="stats">
        <span>Lượt truy cập mục lục: <strong id="pageViews">0</strong></span>
        <span>Tổng lượt mở học liệu: <strong id="totalOpens">0</strong></span>
      </div>
    </div>

    <div id="cardGrid" class="grid"></div>

    <footer>
      <div><strong>Tác giả: [Tên giáo viên]</strong> - Tổ Toán, THPT [Tên trường]</div>
      <button onclick="resetCounters()">Đặt lại bộ đếm cục bộ</button>
    </footer>
  </div>

  <!-- Khung trình chiếu học liệu -->
  <div id="viewerModal" class="modal">
    <div class="viewer-box" id="viewerBox">
      <div class="viewer-header">
        <div class="viewer-title" id="viewerTitle">Đang trình chiếu...</div>
        <div class="toolbar-group">
          <button onclick="navigateLesson(-1)">← Trước</button>
          <button onclick="navigateLesson(1)">Sau →</button>
          <button onclick="openQR(currentUrl())">Mã QR</button>
          <button onclick="toggleFullscreen()">Toàn màn hình</button>
          <button onclick="window.open(currentUrl(), '_blank')">Mở tab mới</button>
          <button class="btn-primary" onclick="closeViewer()">Đóng</button>
        </div>
      </div>
      <iframe id="viewerFrame" class="viewer-frame" src=""></iframe>
    </div>
  </div>

  <!-- Khung tạo mã QR -->
  <div id="qrModal" class="modal" onclick="if(event.target===this) closeQR()">
    <div class="qr-box">
      <h2>Mã QR truy cập nhanh</h2>
      <p>Mở camera điện thoại hoặc Zalo để quét mã mở nhanh học liệu.</p>
      <img id="qrImage" class="qr-img" src="" alt="Mã QR" />
      <input id="qrInput" class="qr-input" type="text" />
      <div class="toolbar-group" style="justify-content:center;">
        <button onclick="updateQR()">Tạo lại</button>
        <button onclick="copyQRLink()">Sao chép link</button>
        <button class="btn-primary" onclick="closeQR()">Đóng</button>
      </div>
    </div>
  </div>

  <script>
    // =================================================================
    // DANH SÁCH HỌC LIỆU (Bạn chỉ cần sửa hoặc thêm bài mới vào đây)
    // =================================================================
    const LESSONS = [
      {
        id: "sim-01",
        title: "01. Khái niệm phép chiếu song song",
        desc: "Quan sát mặt phẳng chiếu (P), phương chiếu Δ và ảnh M' của điểm M trong không gian 3D.",
        url: "test-3d.html" // Trỏ tới tệp 3D bạn đã tạo ở Bước 1
      },
      {
        id: "sim-02",
        title: "02. Hình chiếu của đường thẳng và đoạn thẳng",
        desc: "Thay đổi phương chiếu để kiểm chứng khi đường thẳng song song hoặc cắt phương chiếu.",
        url: "test-3d.html"
      },
      {
        id: "sim-03",
        title: "03. Bảo toàn thứ tự và tỉ số đoạn thẳng",
        desc: "Kiểm chứng tỉ số AB/AC = A'B'/A'C' khi di chuyển điểm trên đoạn thẳng.",
        url: "test-3d.html"
      },
      {
        id: "sim-04",
        title: "04. Hình biểu diễn của hình chóp & lăng trụ",
        desc: "Xoay khối đa diện 3D, quan sát nét liền, nét đứt và hình chiếu lên mặt phẳng đáy.",
        url: "test-3d.html"
      }
    ];

    // Quản lý bộ đếm cục bộ (localStorage)
    const STORAGE_KEY = "hoclieuso_stats_v1";
    let stats = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{"pageViews":0,"opens":{}}');
    stats.pageViews += 1;
    localStorage.setItem(STORAGE_KEY, JSON.stringify(stats));

    let currentIndex = 0;

    function saveStats() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(stats));
      updateStatsUI();
    }

    function updateStatsUI() {
      document.getElementById("lessonCount").textContent = LESSONS.length;
      document.getElementById("pageViews").textContent = stats.pageViews;
      const total = Object.values(stats.opens).reduce((a, b) => a + b, 0);
      document.getElementById("totalOpens").textContent = total;
    }

    function renderCards() {
      const sort = document.getElementById("sortSelect").value;
      const list = LESSONS.map((item, idx) => ({ ...item, origIndex: idx }));
      if (sort === "popular") {
        list.sort((a, b) => (stats.opens[b.id] || 0) - (stats.opens[a.id] || 0));
      }

      const grid = document.getElementById("cardGrid");
      grid.innerHTML = list.map(item => `
        <div class="card" onclick="openViewer(${item.origIndex})">
          <div>
            <div class="card-top">
              <span class="card-num">MÔ PHỎNG 3D</span>
              <span>${stats.opens[item.id] || 0} lượt mở</span>
            </div>
            <h3>${item.title}</h3>
            <p>${item.desc}</p>
          </div>
          <div class="card-actions">
            <span style="font-size:13px;color:var(--primary);font-weight:600;">Mở trình chiếu →</span>
            <button onclick="event.stopPropagation(); openQR(new URL('${item.url}', window.location.href).href)">QR</button>
          </div>
        </div>
      `).join("");
      updateStatsUI();
    }

    // Trình chiếu toàn màn hình
    function openViewer(index) {
      currentIndex = index;
      const lesson = LESSONS[currentIndex];
      stats.opens[lesson.id] = (stats.opens[lesson.id] || 0) + 1;
      saveStats();
      renderCards();

      document.getElementById("viewerTitle").textContent = lesson.title;
      document.getElementById("viewerFrame").src = lesson.url;
      document.getElementById("viewerModal").classList.add("open");
    }

    function closeViewer() {
      document.getElementById("viewerModal").classList.remove("open");
      document.getElementById("viewerFrame").src = "";
    }

    function navigateLesson(step) {
      const next = (currentIndex + step + LESSONS.length) % LESSONS.length;
      openViewer(next);
    }

    function currentUrl() {
      return new URL(LESSONS[currentIndex].url, window.location.href).href;
    }

    function toggleFullscreen() {
      const el = document.getElementById("viewerBox");
      if (!document.fullscreenElement) el.requestFullscreen?.();
      else document.exitFullscreen?.();
    }

    // Mã QR
    function openQR(url) {
      document.getElementById("qrInput").value = url;
      updateQR();
      document.getElementById("qrModal").classList.add("open");
    }
    function updateQR() {
      const url = document.getElementById("qrInput").value.trim();
      document.getElementById("qrImage").src =
        "https://api.qrserver.com/v1/create-qr-code/?size=240x240&data=" + encodeURIComponent(url);
    }
    function copyQRLink() {
      navigator.clipboard.writeText(document.getElementById("qrInput").value);
      alert("Đã sao chép đường dẫn!");
    }
    function closeQR() {
      document.getElementById("qrModal").classList.remove("open");
    }

    // Chế độ Sáng / Tối & Đặt lại bộ đếm
    function toggleTheme() {
      document.body.classList.toggle("dark");
      const isDark = document.body.classList.contains("dark");
      document.getElementById("themeBtn").textContent = isDark ? "Chế độ Sáng" : "Chế độ Tối";
    }

    function resetCounters() {
      if (confirm("Đặt lại toàn bộ lượt truy cập và lượt mở trên thiết bị này về 0?")) {
        stats = { pageViews: 0, opens: {} };
        saveStats();
        renderCards();
      }
    }

    renderCards();
  </script>
</body>
</html>
