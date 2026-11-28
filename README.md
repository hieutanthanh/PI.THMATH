<!DOCTYPE html>
<html lang="vi" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>THMAT_HỌC LÀ HIỂU</title>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#F0F8FF',
              100: '#E0F2FE',
              200: '#BAE6FD',
              500: '#1660A0',
              600: '#0F4C81',
              700: '#0A355C',
              800: '#093256',
              900: '#07223B',
            }
          }
        }
      }
    };
  </script>
  <style>
    /* Tùy chỉnh thanh cuộn tinh tế & hiệu ứng mượt mà */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.45); border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(100, 116, 139, 0.7); }

    @keyframes fadeSlideIn {
      from { opacity: 0; transform: translateY(-8px) scale(0.98); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }
    .animate-modal { animation: fadeSlideIn 0.2s cubic-bezier(0.16, 1, 0.3, 1); }

    @keyframes toastIn {
      from { opacity: 0; transform: translateX(24px); }
      to { opacity: 1; transform: translateX(0); }
    }
    .animate-toast { animation: toastIn 0.25s cubic-bezier(0.16, 1, 0.3, 1); }

    /* Ẩn thanh cuộn cho thanh tab trên mobile nhưng vẫn cuộn được */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="bg-slate-50 dark:bg-slate-950 text-slate-800 dark:text-slate-100 font-sans antialiased min-h-screen flex flex-col selection:bg-brand-500 selection:text-white transition-colors duration-200">

  <!-- ===================== HEADER CHÍNH ===================== -->
  <header class="sticky top-0 z-30 bg-gradient-to-r from-brand-800 via-brand-600 to-brand-500 text-white shadow-lg shadow-brand-900/15">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Logo & Thông tin giáo viên -->
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-11 h-11 rounded-2xl bg-white text-brand-600 font-extrabold flex flex-col items-center justify-center leading-none border-2 border-sky-300 shadow-md shrink-0 select-none">
          <span class="text-sm tracking-tight">TH</span>
          <span class="text-[8px] tracking-widest font-bold text-brand-500">MAT</span>
        </div>
        <div class="min-w-0">
          <h1 class="text-base sm:text-lg font-extrabold tracking-tight truncate">THMAT_HỌC LÀ HIỂU</h1>
          <p class="text-[11px] sm:text-xs text-sky-100 truncate">
            <strong class="text-white font-semibold">GV. Đặng Minh Hiếu – 0326867373</strong>
            <span class="hidden sm:inline"> • Trung Nghĩa - Nam Đồ Sơn - TP. Hải Phòng</span>
          </p>
        </div>
      </div>

      <!-- Bộ điều khiển lớp học, giao diện & chế độ -->
      <div class="flex flex-wrap items-center gap-2 sm:gap-3 w-full sm:w-auto justify-between sm:justify-end">
        <!-- Trạng thái đồng bộ đám mây -->
        <div id="cloudStatusBadge" class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-white/10 border border-white/15 text-[11px] font-semibold text-sky-100">
          <span id="cloudStatusDot" class="w-2 h-2 rounded-full bg-amber-300 animate-pulse"></span>
          <span id="cloudStatusText">Đang kết nối...</span>
        </div>

        <!-- Chọn lớp & Nút thêm nhanh lớp (Giáo viên) -->
        <div class="flex items-center gap-1.5 bg-white/15 hover:bg-white/20 transition px-3 py-1.5 rounded-xl border border-white/20">
          <svg class="w-4 h-4 text-sky-200 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5z"/><path stroke-linecap="round" stroke-linejoin="round" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z"/></svg>
          <span class="text-xs text-sky-100 font-medium">Lớp:</span>
          <select id="headerClassSelect" onchange="setCls(this.value)" class="bg-transparent text-white font-bold text-xs sm:text-sm focus:outline-none cursor-pointer pr-1">
          </select>
          <button id="quickAddClassBtn" onclick="openAddClassModal()" title="Thêm lớp học mới" class="ml-0.5 w-6 h-6 rounded-lg bg-white/20 hover:bg-white/30 text-white flex items-center justify-center transition cursor-pointer shrink-0">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/></svg>
          </button>
        </div>

        <div class="flex items-center gap-2">
          <!-- Nút chuyển Sáng/Tối -->
          <button id="themeToggleBtn" onclick="toggleTheme()" title="Chuyển chế độ Sáng / Tối" class="p-2 rounded-xl bg-white/15 hover:bg-white/25 border border-white/20 transition text-white">
            <svg id="sunIcon" class="w-4 h-4 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"/></svg>
            <svg id="moonIcon" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"/></svg>
          </button>

          <!-- Chuyển chế độ Giáo viên / Học sinh -->
          <div class="inline-flex bg-slate-950/30 p-1 rounded-xl border border-white/15">
            <button id="modeTeacherBtn" onclick="reqMode('teacher')" class="px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all cursor-pointer">Giáo viên</button>
            <button id="modeStudentBtn" onclick="reqMode('student')" class="px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all cursor-pointer">Học sinh</button>
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- ===================== NỘI DUNG CHÍNH ===================== -->
  <main id="app" class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-5 sm:py-6"></main>

  <!-- ===================== FOOTER ===================== -->
  <footer class="mt-auto border-t border-slate-200 dark:border-slate-800 bg-white/70 dark:bg-slate-900/70 backdrop-blur">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500 dark:text-slate-400">
      <div><strong class="text-brand-600 dark:text-sky-400">THMAT_HỌC LÀ HIỂU</strong> • GV. Đặng Minh Hiếu (Zalo: 0326867373)</div>
      <div class="flex flex-wrap items-center gap-x-3 gap-y-1 justify-center">
        <span>Địa chỉ: Trung Nghĩa - Nam Đồ Sơn - TP. Hải Phòng</span>
        <span id="cloudUserBadge" class="hidden font-mono text-[11px] px-2 py-0.5 rounded-md bg-slate-100 dark:bg-slate-800 text-slate-500 dark:text-slate-400"></span>
      </div>
    </div>
  </footer>

  <!-- ===================== MODAL OVERLAY ===================== -->
  <div id="modal" onclick="if(event.target.id === 'modal') closeM()" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/70 backdrop-blur-xs p-3 sm:p-4 overflow-y-auto">
  </div>

  <!-- ===================== TOAST NOTIFICATION ===================== -->
  <div id="toast" class="fixed top-20 right-4 z-60 flex flex-col gap-2 max-w-xs sm:max-w-sm pointer-events-none"></div>

  <!-- ===================== JAVASCRIPT LOGIC (CLOUD REALTIME) ===================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import {
      getFirestore,
      doc,
      getDoc,
      setDoc,
      deleteDoc,
      onSnapshot,
      collection,
      getDocs,
      writeBatch
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    /* =========================================================================
       1. HẰNG SỐ, CẤU HÌNH ĐÁM MÂY & HÀM TIỆN ÍCH CƠ BẢN
    ========================================================================= */
    const DEFAULT_CLASSES = ['Lớp 6', 'Lớp 7', 'Lớp 8', 'Lớp 9A', 'Lớp 9B', 'Lớp 10', 'Lớp 11', 'Lớp 12'];
    const SCHEMA_VERSION = 2;

    // Nếu đưa tệp này lên Netlify / GitHub Pages riêng, dán cấu hình ứng dụng web của bạn vào đây:
// ... existing code ... -->
    /* =========================================================================
       3. DỮ LIỆU MẪU & ĐỒNG BỘ ĐÁM MÂY THỜI GIAN THỰC
    ========================================================================= */
    function createSeedData() {
      const defaultClass = 'Lớp 9B';
      const classes = [...DEFAULT_CLASSES];
      const rosters = {};
      // Để trống toàn bộ danh sách học sinh để Giáo viên tự nhập từ đầu
      classes.forEach((c) => { rosters[c] = []; });

      return {
        classes,
        rosters,
        lectures: [
          {
            id: 'l1',
            className: defaultClass,
            topic: 'Hình học - Đường tròn',
            n: 1,
            title: 'Vị trí tương đối của hai đường tròn',
            dur: '45 phút',
            free: 'Có',
            views: 0,
            video: 'https://www.youtube.com/watch?v=9bZkp7q19f0',
            sum: "Đặt d = OO', R ≥ r:\n• Cắt nhau: R - r < d < R + r\n• Tiếp xúc ngoài: d = R + r\n• Tiếp xúc trong: d = R - r > 0\n• Ở ngoài nhau: d > R + r\n• Đựng nhau: d < R - r",
            status: 'published'
          },
          {
            id: 'l2',
            className: defaultClass,
            topic: 'Đại số - PT Bậc hai',
            n: 2,
            title: 'Phương trình bậc hai & Công thức nghiệm',
            dur: '50 phút',
            free: 'Có',
            views: 0,
            video: 'https://youtu.be/3JZ_D3ELwOQ',
            sum: 'ax² + bx + c = 0 (a ≠ 0), Δ = b² - 4ac:\n• Δ > 0: hai nghiệm x = (-b ± √Δ)/(2a)\n• Δ = 0: nghiệm kép x = -b/(2a)\n• Δ < 0: vô nghiệm',
            status: 'published'
          },
          {
            id: 'l3',
            className: defaultClass,
            topic: 'Đại số - Định lí Vi-ét',
            n: 3,
            title: 'Định lí Vi-ét và ứng dụng',
            dur: '60 phút',
            free: 'Có',
            views: 0,
            video: 'https://www.youtube.com/watch?v=kJQP7kiw5Fk',
            sum: 'S = x₁ + x₂ = -b/a; P = x₁x₂ = c/a\n• x₁² + x₂² = S² - 2P\n• x₁³ + x₂³ = S³ - 3SP\n• a + b + c = 0 ⇒ x₁ = 1, x₂ = c/a',
            status: 'published'
          },
          {
            id: 'l4',
            className: 'Lớp 10',
            topic: 'Hình học - Vectơ',
            n: 1,
            title: 'Tổng và hiệu của hai vectơ',
            dur: '45 phút',
            free: 'Có',
            views: 0,
            video: '',
            sum: '• Quy tắc ba điểm: MN + NP = MP\n• Hình bình hành: AB + AD = AC\n• Trọng tâm G: GA + GB + GC = 0',
            status: 'published'
          }
        ],
        comps: [],
        hws: [
          {
            id: 'h1',
            className: defaultClass,
            topic: 'Đại số - Định lí Vi-ét',
            title: 'Phiếu bài tập: Định lí Vi-ét và ứng dụng (Dạng 1 & 2)',
            desc: 'Hoàn thành Dạng 1 và Dạng 2. Kiểm tra điều kiện Δ ≥ 0 trước khi áp dụng Vi-ét.',
            due: '2026-11-28T19:00',
            url: '',
            created: '2026-11-27T08:30'
          },
          {
            id: 'h2',
            className: defaultClass,
            topic: 'Hình học - Đường tròn',
            title: 'Phiếu bài tập: Vị trí tương đối của hai đường tròn',
            desc: 'Vẽ hình bằng compa rõ nét, chụp ảnh vở rồi nộp trước hạn.',
            due: '2026-12-02T21:00',
            url: '',
            created: '2026-11-25T15:00'
          }
        ],
        mats: [
          {
            id: 'm1',
            className: defaultClass,
            topic: 'Đại số - Định lí Vi-ét',
            title: 'Chuyên đề: Định lí Vi-ét và Ứng dụng',
            desc: '5 dạng toán trọng tâm ôn thi vào lớp 10.',
            url: '',
            created: '2026-11-26T09:00'
          },
          {
            id: 'm2',
            className: defaultClass,
            topic: 'Đại số - PT Bậc hai',
            title: 'Chuyên đề: Phương trình bậc hai và Cách giải',
            desc: '4 dạng bài từ nhận biết đến biện luận tham số m.',
            url: '',
            created: '2026-11-24T10:00'
          }
        ],
        subs: [],
        pin: { on: false, code: '1234' }
      };
    }

    let D = createSeedData();

    const S = {
      mode: 'teacher',     // 'teacher' | 'student'
      cls: 'Lớp 9B',
      tab: 'outline',      // tab giáo viên
      stab: 'outline',     // tab học sinh
      collapsed: {},       // trạng thái thu gọn các chuyên đề trong giáo trình
      topic: 'ALL',
      hw: '',
      flt: 'all',          // 'all' | 'submitted' | 'missing' | 'late'
      name: '',
      custom: true,
      view: null           // ID bài giảng đang mở trong modal
    };

    const getClasses = () => (Array.isArray(D.classes) && D.classes.length ? D.classes : Object.keys(D.rosters || {}));
    const getRoster = (className) => D.rosters[className] || [];

    // Đường dẫn dữ liệu công khai dùng chung giữa Giáo viên và Học sinh
// ... existing code ... -->
    async function syncConfigToCloud() {
      if (!db || !currentUser) return;
      try {
        await setDoc(pubDoc('config', 'main'), {
          classes: getClasses(),
          rosters: D.rosters,
          pin: D.pin,
          schemaVersion: SCHEMA_VERSION,
          seeded: true,
          updatedAt: new Date().toISOString()
        });
      } catch (err) {
        console.error('Lỗi đồng bộ cấu hình:', err);
        toast('Không thể lưu cấu hình lên đám mây.', 'err');
      }
    }
// ... existing code ... -->
      // Ghi cấu hình lớp & mã PIN
      await setDoc(pubDoc('config', 'main'), {
        classes: Array.isArray(dataObj.classes) && dataObj.classes.length ? dataObj.classes : Object.keys(dataObj.rosters || {}),
        rosters: dataObj.rosters || {},
        pin: dataObj.pin || { on: false, code: '1234' },
        schemaVersion: SCHEMA_VERSION,
        seeded: true,
        updatedAt: new Date().toISOString()
      });

      // Ghi các danh sách bài giảng, bài tập, tài liệu, tiến độ, bài nộp
// ... existing code ... -->
    async function ensureInitialSeedInCloud() {
      if (!db || !currentUser) return;
      const cfgSnap = await getDoc(pubDoc('config', 'main'));
      if (!cfgSnap.exists() || (cfgSnap.data()?.schemaVersion || 0) < SCHEMA_VERSION) {
        await writeFullDataToCloud(createSeedData());
      }
    }

    function attachRealtimeListeners() {
      if (!db || !currentUser) return;
      unsubscribers.forEach((u) => { try { u(); } catch (e) {} });
      unsubscribers = [];

      const onSyncUpdate = () => {
        // Nếu đang nhập liệu ở các ô nhập tay thì tránh làm mất con trỏ đang gõ
        const activeId = document.activeElement?.id;
        if (activeId === 'customStudentNameInput' || activeId === 'newClassInput' || activeId === 'rosterInput') return;
        render();
        if (S.view) renderLectureProgressBox();
      };

      const onListenerError = (label) => (err) => {
        console.error(`Lỗi lắng nghe dữ liệu (${label}):`, err);
        setCloudStatus('error', 'Mất kết nối đồng bộ');
      };

      unsubscribers.push(
        onSnapshot(
          pubDoc('config', 'main'),
          (snap) => {
            if (snap.exists()) {
              const data = snap.data();
              if (Array.isArray(data.classes) && data.classes.length) D.classes = data.classes;
              if (data.rosters) D.rosters = data.rosters;
              if (data.pin) D.pin = data.pin;
              const clsList = getClasses();
              if (clsList.length && !clsList.includes(S.cls)) {
                S.cls = clsList[0];
              }
              initClassSelector();
              const r = getRoster(S.cls);
              if (!r.length) {
                S.custom = true;
              } else if (!S.custom && (!S.name || !r.includes(S.name))) {
                S.name = r[0];
              }
              onSyncUpdate();
            }
          },
          onListenerError('config')
        )
      );
// ... existing code ... -->
    function setMode(mode) {
      S.mode = mode;
      const tBtn = $('#modeTeacherBtn');
      const sBtn = $('#modeStudentBtn');
      const quickAddBtn = $('#quickAddClassBtn');
      const activeCls = 'bg-white text-brand-700 shadow-sm';
      const inactiveCls = 'text-sky-100 hover:text-white';

      tBtn.className = `px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all cursor-pointer ${mode === 'teacher' ? activeCls : inactiveCls}`;
      sBtn.className = `px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all cursor-pointer ${mode === 'student' ? activeCls : inactiveCls}`;
      if (quickAddBtn) quickAddBtn.classList.toggle('hidden', mode !== 'teacher');
      render();
    }
// ... existing code ... -->
      openForm(
        id ? 'Chỉnh sửa bài giảng' : 'Thêm bài giảng mới',
        [
          { k: 'className', l: 'Lớp học', t: 'select', o: getClasses() },
          { k: 'n', l: 'Số thứ tự bài', t: 'number', r: 1 },
// ... existing code ... -->
    function copyZaloLectureMissing() {
      const l = D.lectures.find((x) => x.id === S.view);
      const st = lecStats(l);
      if (!st.todo.length) return toast('Cả lớp đã hoàn thành bài giảng này!', 'ok');
      const msg = `📢 [THMAT_HỌC LÀ HIỂU - NHẮC HỌC BÀI GIẢNG]\nLớp: ${l.className}\nBài ${l.n} - ${l.title}\n\nChưa hoàn thành (${st.todo.length}/${st.total}):\n${st.todo.map((x, i) => `${i + 1}. ${x.n}`).join('\n')}\n\n– GV. Đặng Minh Hiếu (Zalo: 0326867373)`;
      copyToClipboard(msg, 'Đã sao chép danh sách chưa học để gửi Zalo!');
    }
// ... existing code ... -->
      openForm(
        id ? 'Chỉnh sửa bài tập' : 'Giao bài tập mới',
        [
          { k: 'className', l: 'Lớp học', t: 'select', o: getClasses() },
          { k: 'due', l: 'Hạn nộp bài', t: 'datetime-local', r: 1 },
// ... existing code ... -->
      openForm(
        id ? 'Chỉnh sửa tài liệu' : 'Đăng tài liệu mới',
        [
          { k: 'className', l: 'Lớp học', t: 'select', o: getClasses() },
          { k: 'topic', l: 'Chuyên đề', r: 1, p: 'VD: Đại số - PT Bậc hai' },
// ... existing code ... -->
    function copyZaloHwMissing() {
      const hw = D.hws.find((x) => x.id === S.hw);
      const missing = hwStats(hw).filter((x) => !x.s);
      if (!missing.length) return toast('Cả lớp đã nộp bài đầy đủ!', 'ok');
      const msg = `📢 [THMAT_HỌC LÀ HIỂU - THÔNG BÁO NỘP BÀI TẬP]\nLớp: ${hw.className}\nBài tập: ${hw.title}\nHạn nộp: ${formatDateTime(hw.due)}\n\nChưa nộp (${missing.length} bạn):\n${missing.map((x, i) => `${i + 1}. ${x.n}`).join('\n')}\n\nNhờ phụ huynh nhắc các em sớm hoàn thành và nộp lên cổng THMAT_HỌC LÀ HIỂU nhé!\n– GV. Đặng Minh Hiếu (Zalo: 0326867373)`;
      copyToClipboard(msg, 'Đã sao chép danh sách chưa nộp để gửi Zalo!');
    }

    function exportScoreCSV() {
      const hw = D.hws.find((x) => x.id === S.hw);
      const esc = (v) => `"${String(v ?? '').replace(/"/g, '""')}"`;
      const lines = [
        ['STT', 'Lớp', 'Họ tên', 'Bài tập', 'Trạng thái', 'Tình trạng hạn', 'Thời gian nộp', 'Điểm', 'Nhận xét', 'Lời nhắn'].map(esc).join(',')
      ];
      hwStats(hw).forEach((x, idx) => {
        const s = x.s;
        lines.push([
          idx + 1,
          hw.className,
          x.n,
          hw.title,
          !s ? 'Chưa nộp' : s.status === 'graded' ? 'Đã chấm' : 'Chờ chấm',
          !s ? '' : x.late ? 'Nộp muộn' : 'Đúng hạn',
          s ? formatDateTime(s.at) : '',
          s && s.score != null ? s.score : '',
          s ? s.fb : '',
          s ? s.note : ''
        ].map(esc).join(','));
      });
      const blob = new Blob(['\uFEFF' + lines.join('\r\n')], { type: 'text/csv;charset=utf-8;' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `THMAT_BangDiem_${hw.className.replace(/\s+/g, '')}.csv`;
      a.click();
      URL.revokeObjectURL(a.href);
      toast('Đã xuất bảng điểm CSV thành công.', 'ok');
    }
// ... existing code ... -->
    /* =========================================================================
       12. MODULE QUẢN LÝ LỚP HỌC & DANH SÁCH LỚP (CLASSES & ROSTER)
    ========================================================================= */
    function renderRoster() {
      const classes = getClasses();
      const r = getRoster(S.cls);
      const hws = D.hws.filter((x) => x.className === S.cls);
      const lecs = D.lectures.filter((x) => x.className === S.cls);

      return `
        <div class="space-y-4">
          <!-- Khu vực Quản lý lớp học (Thêm / Xóa lớp) -->
          <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5 shadow-xs space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-3">
              <div>
                <h3 class="text-base font-bold text-slate-900 dark:text-white">Quản lý lớp học (${classes.length} lớp)</h3>
                <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Thêm lớp học mới, bấm vào tên lớp để chuyển nhanh hoặc bấm ✕ để xóa lớp.</p>
              </div>
              <form onsubmit="event.preventDefault(); addClassFromPanel()" class="flex items-center gap-2 w-full sm:w-auto">
                <input id="newClassInput" type="text" placeholder="VD: Lớp 9C, Ôn thi vào 10..." class="flex-1 sm:w-56 px-3.5 py-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500/40">
                <button type="submit" class="inline-flex items-center gap-1 px-4 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-xs sm:text-sm font-semibold shadow-xs transition cursor-pointer shrink-0">
                  ${ICONS.plus} Thêm lớp
                </button>
              </form>
            </div>

            <div class="flex flex-wrap gap-2">
              ${classes.map((c) => {
                const count = getRoster(c).length;
                const isActive = c === S.cls;
                return `
                  <div data-cls="${escapeHtml(c)}" onclick="setCls(this.dataset.cls)" class="inline-flex items-center gap-2 pl-3.5 pr-1.5 py-1.5 rounded-xl border text-xs sm:text-sm font-semibold transition cursor-pointer ${
                    isActive
                      ? 'bg-brand-600 text-white border-brand-600 shadow-xs'
                      : 'bg-slate-50 dark:bg-slate-800/80 text-slate-700 dark:text-slate-200 border-slate-200 dark:border-slate-700 hover:border-brand-400 dark:hover:border-brand-600'
                  }">
                    <span>${escapeHtml(c)}</span>
                    <span class="px-1.5 py-0.5 rounded-md text-[11px] font-bold ${isActive ? 'bg-white/20 text-white' : 'bg-brand-50 dark:bg-slate-700 text-brand-700 dark:text-sky-300'}">${count} HS</span>
                    <button type="button" data-cls="${escapeHtml(c)}" onclick="event.stopPropagation(); deleteClass(this.dataset.cls)" title="Xóa lớp ${escapeHtml(c)}" class="w-6 h-6 rounded-lg flex items-center justify-center transition cursor-pointer ${
                      isActive
                        ? 'hover:bg-rose-500 text-white/80 hover:text-white'
                        : 'hover:bg-rose-100 dark:hover:bg-rose-900/50 text-slate-400 hover:text-rose-600 dark:hover:text-rose-400'
                    }">✕</button>
                  </div>
                `;
              }).join('')}
            </div>
          </div>

          <!-- Khu vực Quản lý danh sách học sinh trong lớp đang chọn -->
          <div class="grid grid-cols-1 lg:grid-cols-3 gap-4 items-start">
            <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5 shadow-xs space-y-3">
              <h3 class="text-base font-bold text-slate-900 dark:text-white">Thêm học sinh vào ${escapeHtml(S.cls)}</h3>
              <p class="text-xs text-slate-500 dark:text-slate-400">Nhập danh sách học sinh, mỗi dòng một họ tên. Hệ thống sẽ tự động bỏ qua tên trùng lặp.</p>
              <textarea id="rosterInput" rows="6" placeholder="Nguyễn Văn An&#10;Trần Thị Bình&#10;Lê Hoàng Cường" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500/40"></textarea>
              <button onclick="addStudents()" class="w-full py-2.5 rounded-xl bg-brand-600 hover:bg-brand-700 text-white font-semibold text-sm shadow-xs transition cursor-pointer">
                + Thêm vào danh sách lớp
              </button>
            </div>

            <div class="lg:col-span-2 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-xs overflow-hidden">
              <div class="p-5 border-b border-slate-100 dark:border-slate-800 flex flex-wrap items-center justify-between gap-2">
                <h3 class="text-base font-bold text-slate-900 dark:text-white">Sĩ số ${escapeHtml(S.cls)}</h3>
                <div class="flex items-center gap-2">
                  <span class="px-3 py-1 rounded-lg bg-brand-50 dark:bg-slate-800 text-brand-700 dark:text-sky-300 text-xs font-bold">${r.length} học sinh</span>
                  ${r.length ? `<button onclick="clearClassRoster()" class="px-2.5 py-1 rounded-lg bg-rose-50 dark:bg-rose-950/50 hover:bg-rose-100 dark:hover:bg-rose-900/60 text-rose-600 dark:text-rose-400 text-xs font-semibold transition cursor-pointer">Xóa tất cả HS</button>` : ''}
                </div>
              </div>
              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse">
                  <thead>
                    <tr class="bg-brand-50/80 dark:bg-slate-800/80 text-brand-700 dark:text-sky-300 text-[11px] uppercase tracking-wider">
                      <th class="py-3 px-4 font-bold">STT</th>
                      <th class="py-3 px-4 font-bold">Họ và tên</th>
                      <th class="py-3 px-4 font-bold">Bài giảng đã học</th>
                      <th class="py-3 px-4 font-bold">Bài tập đã nộp</th>
                      <th class="py-3 px-4 font-bold">Điểm TB</th>
                      <th class="py-3 px-4 font-bold text-right"></th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100 dark:divide-slate-800 text-sm">
                    ${r.map((name, i) => {
                      const k = normalizeKey(name);
                      const lecDone = lecs.filter((l) => D.comps.some((c) => c.lectureId === l.id && normalizeKey(c.studentName) === k)).length;
                      const subs = D.subs.filter((s) => hws.some((x) => x.id === s.hw) && normalizeKey(s.name) === k);
                      const graded = subs.filter((s) => s.status === 'graded');
                      const avg = graded.length ? (graded.reduce((acc, s) => acc + s.score, 0) / graded.length).toFixed(2) : '—';
                      return `
                        <tr class="hover:bg-slate-50/80 dark:hover:bg-slate-800/40 transition">
                          <td class="py-3 px-4 text-slate-500">${i + 1}</td>
                          <td class="py-3 px-4 font-semibold text-slate-900 dark:text-white whitespace-nowrap">${escapeHtml(name)}</td>
                          <td class="py-3 px-4 text-slate-600 dark:text-slate-300">${lecDone}/${lecs.length}</td>
                          <td class="py-3 px-4 text-slate-600 dark:text-slate-300">${subs.length}/${hws.length}</td>
                          <td class="py-3 px-4 font-bold text-brand-600 dark:text-sky-400">${avg}</td>
                          <td class="py-3 px-4 text-right">
                            <button onclick="removeStudent(${i})" class="px-2.5 py-1 rounded-lg bg-rose-50 dark:bg-rose-950/50 hover:bg-rose-100 dark:hover:bg-rose-900/60 text-rose-600 dark:text-rose-400 text-xs font-semibold transition cursor-pointer">Xóa</button>
                          </td>
                        </tr>
                      `;
                    }).join('') || '<tr><td colspan="6" class="py-8 text-center text-slate-400">Lớp hiện chưa có học sinh nào. Hãy nhập danh sách ở khung bên trái!</td></tr>'}
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      `;
    }

    async function addClass(rawName) {
      const name = String(rawName || '').trim();
      if (!name) return toast('Vui lòng nhập tên lớp học.', 'err');
      const classes = getClasses();
      if (classes.some((c) => normalizeKey(c) === normalizeKey(name))) {
        return toast(`Lớp "${name}" đã tồn tại trong danh sách.`, 'err');
      }
      D.classes = [...classes, name];
      D.rosters[name] = [];
      S.cls = name;
      S.topic = 'ALL';
      S.hw = '';
      S.name = '';
      S.custom = true;
      initClassSelector();
      await syncConfigToCloud();
      render();
      toast(`Đã thêm lớp "${name}" thành công!`, 'ok');
    }

    function addClassFromPanel() {
      const input = $('#newClassInput');
      if (!input) return;
      const val = input.value.trim();
      if (!val) return toast('Vui lòng nhập tên lớp muốn thêm.', 'err');
      input.value = '';
      addClass(val);
    }

    function openAddClassModal() {
      openForm(
        'Thêm lớp học mới',
        [{ k: 'name', l: 'Tên lớp học', r: 1, p: 'VD: Lớp 9C, Lớp 10 Chuyên Toán...' }],
        {},
        async (v) => {
          const name = String(v.name || '').trim();
          if (!name) return toast('Vui lòng nhập tên lớp học.', 'err');
          if (getClasses().some((c) => normalizeKey(c) === normalizeKey(name))) {
            return toast(`Lớp "${name}" đã tồn tại.`, 'err');
          }
          closeM();
          await addClass(name);
        }
      );
    }

    function deleteClass(className) {
      const classes = getClasses();
      if (classes.length <= 1) {
        return toast('Cần giữ lại ít nhất 1 lớp học trong hệ thống.', 'err');
      }
      confirmDialog(
        `Bạn có chắc chắn muốn xóa lớp "${className}"? Toàn bộ danh sách học sinh, bài giảng, bài tập, tài liệu và bài nộp thuộc lớp này sẽ bị xóa.`,
        async () => {
          D.classes = classes.filter((c) => c !== className);
          delete D.rosters[className];

          const rmLectures = D.lectures.filter((l) => l.className === className);
          const rmLectureIds = new Set(rmLectures.map((l) => l.id));
          D.lectures = D.lectures.filter((l) => l.className !== className);

          const rmComps = D.comps.filter((c) => c.className === className || rmLectureIds.has(c.lectureId));
          D.comps = D.comps.filter((c) => c.className !== className && !rmLectureIds.has(c.lectureId));

          const rmHws = D.hws.filter((h) => h.className === className);
          const rmHwIds = new Set(rmHws.map((h) => h.id));
          D.hws = D.hws.filter((h) => h.className !== className);

          const rmMats = D.mats.filter((m) => m.className === className);
          D.mats = D.mats.filter((m) => m.className !== className);

          const rmSubs = D.subs.filter((s) => s.className === className || rmHwIds.has(s.hw));
          D.subs = D.subs.filter((s) => s.className !== className && !rmHwIds.has(s.hw));

          if (S.cls === className) {
            S.cls = D.classes[0];
            S.topic = 'ALL';
            S.hw = '';
            const nextRoster = getRoster(S.cls);
            S.name = nextRoster[0] || '';
            S.custom = !nextRoster.length;
          }

          initClassSelector();
          await syncConfigToCloud();
          for (const item of rmLectures) await deleteDocFromCloud('lectures', item.id);
          for (const item of rmComps) await deleteDocFromCloud('comps', item.id);
          for (const item of rmHws) await deleteDocFromCloud('hws', item.id);
          for (const item of rmMats) await deleteDocFromCloud('mats', item.id);
          for (const item of rmSubs) await deleteDocFromCloud('subs', item.id);

          render();
          toast(`Đã xóa lớp "${className}".`, 'info');
        }
      );
    }

    function clearClassRoster() {
      confirmDialog(`Xóa toàn bộ học sinh khỏi danh sách ${S.cls}?`, async () => {
        D.rosters[S.cls] = [];
        S.name = '';
        S.custom = true;
        await syncConfigToCloud();
        render();
        toast(`Đã xóa toàn bộ danh sách học sinh của ${S.cls}.`, 'info');
      });
    }

    async function addStudents() {
// ... existing code ... -->
            <div class="p-3.5 rounded-xl bg-brand-50/70 dark:bg-slate-800/60 border border-brand-100 dark:border-slate-700 text-xs sm:text-sm space-y-1 text-slate-700 dark:text-slate-300">
              <div><strong>Đơn vị:</strong> THMAT_HỌC LÀ HIỂU – GV. Đặng Minh Hiếu</div>
              <div><strong>Zalo hỗ trợ:</strong> 0326867373</div>
              <div><strong>Địa chỉ:</strong> Trung Nghĩa - Nam Đồ Sơn - TP. Hải Phòng</div>
              ${currentUser ? `<div class="pt-1 text-xs font-mono text-slate-500 dark:text-slate-400 break-all"><strong>Mã định danh phiên:</strong> ${escapeHtml(currentUser.uid)}</div>` : ''}
            </div>
// ... existing code ... -->
    function exportBackupJSON() {
      const blob = new Blob([JSON.stringify(D, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `THMAT_Backup_${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      URL.revokeObjectURL(a.href);
      toast('Đã tải xuống tệp sao lưu dữ liệu.', 'ok');
    }

    function importBackupJSON(input) {
      const file = input.files && input.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = async () => {
        try {
          const parsed = JSON.parse(reader.result);
          if (!parsed || !parsed.rosters || !Array.isArray(parsed.lectures)) {
            throw new Error('Cấu trúc tệp không hợp lệ.');
          }
          if (!Array.isArray(parsed.classes) || !parsed.classes.length) {
            parsed.classes = Object.keys(parsed.rosters);
          }
          D = parsed;
          if (!D.classes.includes(S.cls) && D.classes.length) S.cls = D.classes[0];
          initClassSelector();
          await writeFullDataToCloud(D);
          render();
          toast('Đã khôi phục và đồng bộ dữ liệu từ tệp sao lưu!', 'ok');
        } catch (err) {
          console.error(err);
          toast('Tệp sao lưu không hợp lệ hoặc bị lỗi.', 'err');
        }
      };
      reader.readAsText(file);
      input.value = '';
    }

    function resetSeedData() {
      confirmDialog('Nạp lại dữ liệu mẫu sẽ ghi đè toàn bộ dữ liệu trực tuyến hiện tại (danh sách học sinh sẽ trống). Bạn có chắc muốn tiếp tục?', async () => {
        D = createSeedData();
        await writeFullDataToCloud(D);
        S.cls = D.classes[4] || D.classes[0];
        S.name = '';
        S.custom = true;
        initClassSelector();
        render();
        toast('Đã khôi phục dữ liệu ban đầu lên đám mây.', 'ok');
      });
    }
// ... existing code ... -->
      return `
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5 sm:p-6 shadow-xs">
          <span class="inline-block px-3 py-1 rounded-lg bg-brand-600 text-white text-xs font-bold mb-2">Cổng Học Sinh THMAT_HỌC LÀ HIỂU</span>
          <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900 dark:text-white">Chào em! Hãy xem bài giảng & nộp bài tập đầy đủ nhé</h2>
          <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 mt-1">Tiến độ học tập và bài làm sẽ được gửi trực tuyến ngay lập tức tới GV. Đặng Minh Hiếu.</p>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mt-5">
            <div>
              <label class="block text-xs font-semibold text-slate-500 dark:text-slate-400 mb-1.5">Lớp học của em</label>
              <select onchange="setCls(this.value)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-500/40 cursor-pointer">
                ${getClasses().map((c) => `<option value="${escapeHtml(c)}" ${c === S.cls ? 'selected' : ''}>${escapeHtml(c)}</option>`).join('')}
              </select>
            </div>
// ... existing code ... -->
    /* =========================================================================
       15. KHỞI TẠO ỨNG DỤNG & GẮN HÀM TOÀN CỤC CHO HTML HANDLERS
    ========================================================================= */
    function initClassSelector() {
      $('#headerClassSelect').innerHTML = getClasses().map((c) => `<option value="${escapeHtml(c)}" class="text-slate-900" ${c === S.cls ? 'selected' : ''}>${escapeHtml(c)}</option>`).join('');
    }

    function render() {
      $('#headerClassSelect').value = S.cls;
      $('#app').innerHTML = S.mode === 'teacher' ? renderTeacherView() : renderStudentView();
    }

    // Đưa các hàm & trạng thái ra window để các sự kiện onclick/onchange hoạt động trong module
    Object.assign(window, {
      S,
      render,
      setCls,
      toggleTheme,
      reqMode,
      closeM,
      setT,
      setST,
      setTopic,
      toggleSection,
      handleOutlineAction,
      editLec,
      delItem,
      openLec,
      toggleStudentLectureDone,
      copyZaloLectureMissing,
      editHw,
      editMat,
      copyZaloHwMissing,
      exportScoreCSV,
      openGradeModal,
      previewAttachment,
      openAddClassModal,
      addClassFromPanel,
      deleteClass,
      clearClassRoster,
      addStudents,
      removeStudent,
      savePinSettings,
      exportBackupJSON,
      importBackupJSON,
      resetSeedData,
      pickStudentName,
      openSub,
      submitDynamicForm
    });

    // Chạy khởi tạo giao diện & kết nối đồng bộ đám mây
    initTheme();
    initClassSelector();
    setMode('teacher');
    initCloudSync();
  </script>
</body>
</html>
