<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Trợ Lý AI Xuất Phiếu Liên Lạc Học Sinh - Bản Pro</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,400&display=swap" rel="stylesheet">
  <!-- html2canvas to convert HTML area to Image for Zalo -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
  <style>
    body {
      font-family: 'Inter', sans-serif;
    }
    .font-serif-elegant {
      font-family: 'Playfair Display', serif;
    }
    @media print {
      body * {
        visibility: hidden;
      }
      #print-area, #print-area * {
        visibility: visible;
      }
      #print-area {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
      }
      .no-print {
        display: none !important;
      }
    }
  </style>
</head>
<body class="bg-slate-50 min-h-screen text-slate-800 flex flex-col">

  <!-- Header -->
  <header class="bg-gradient-to-r from-emerald-800 to-teal-950 text-white shadow-md no-print">
    <div class="max-w-7xl mx-auto px-4 py-4 flex flex-col md:flex-row justify-between items-center gap-4">
      <div class="flex items-center gap-3">
        <div class="bg-white p-2 rounded-xl shadow-md">
          <i class="fa-solid fa-graduation-cap text-2xl text-emerald-800"></i>
        </div>
        <div>
          <h1 class="text-xl font-bold tracking-tight">Trợ Lý AI Xuất Phiếu Gửi Phụ Huynh</h1>
          <p class="text-xs text-emerald-200 flex items-center gap-1">
            <span class="inline-block w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
            Tự động hóa nhận xét thông minh & xuất ảnh gửi nhanh Zalo
          </p>
        </div>
      </div>
      
      <!-- API Key Setup -->
      <div class="flex items-center gap-2 bg-emerald-900/60 p-2 rounded-xl border border-emerald-700/40 w-full md:w-auto">
        <div class="flex-1 md:flex-initial">
          <label class="block text-[10px] text-emerald-300 uppercase font-bold">Cài đặt Gemini API Key (Không bắt buộc)</label>
          <div class="relative">
            <input type="password" id="api-key-input" placeholder="Dán API Key để dùng AI thật..." 
                   class="bg-emerald-950/75 text-white text-xs rounded px-2 py-1.5 pr-8 w-full md:w-64 border border-emerald-800 focus:outline-none focus:border-emerald-400 placeholder-emerald-500">
            <button onclick="toggleApiKeyVisibility()" class="absolute right-2 top-2 text-emerald-400 hover:text-white">
              <i id="eye-icon" class="fa-solid fa-eye text-xs"></i>
            </button>
          </div>
        </div>
        <button onclick="saveApiKey()" class="bg-emerald-500 hover:bg-emerald-400 text-white font-semibold text-xs px-3 py-2 rounded-lg transition duration-200 flex items-center gap-1 mt-4 md:mt-0">
          <i class="fa-solid fa-floppy-disk"></i> Lưu Key
        </button>
      </div>
    </div>
  </header>

  <!-- Main Container -->
  <main class="max-w-7xl mx-auto px-4 py-6 grid grid-cols-1 lg:grid-cols-12 gap-6 flex-1 w-full">
    
    <!-- LEFT PANEL: Student Database (7 Columns) -->
    <section class="lg:col-span-7 space-y-6 no-print">
      
      <!-- Informative Quick Guide -->
      <div class="bg-emerald-50 border-l-4 border-emerald-600 p-4 rounded-r-xl shadow-sm">
        <div class="flex items-start gap-3">
          <div class="text-emerald-700 mt-0.5"><i class="fa-solid fa-circle-question text-lg"></i></div>
          <div class="text-xs text-emerald-950">
            <span class="font-bold text-sm block mb-1 text-emerald-900">Tính Năng Chụp Ảnh Gửi Zalo Đã Hoạt Động!</span>
            Giờ đây, thầy cô chỉ cần nhập nhận xét thô $\rightarrow$ Bấm nút <i class="fa-solid fa-wand-magic-sparkles text-indigo-600"></i> để AI viết hộ $\rightarrow$ Sau đó chọn **"Xuất File Ảnh"** để tải ảnh phiếu cực đẹp về máy và gửi ngay cho Ba Mẹ học sinh qua Zalo!
          </div>
        </div>
      </div>

      <!-- Database Table Card -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="p-4 bg-slate-50 border-b border-slate-200 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3">
          <div>
            <h2 class="font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-table text-emerald-700"></i> Danh Sách Học Sinh Hiện Tại
            </h2>
            <p class="text-[11px] text-slate-500">Thầy cô chỉnh sửa trực tiếp thông tin trên từng dòng của bảng</p>
          </div>
          <div class="flex gap-2 w-full sm:w-auto">
            <button onclick="addNewStudent()" class="flex-1 sm:flex-none bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold px-3 py-2 rounded-lg transition flex items-center justify-center gap-1.5">
              <i class="fa-solid fa-user-plus"></i> Thêm Bé Mới
            </button>
            <button onclick="resetToDemoData()" class="flex-1 sm:flex-none bg-slate-200 hover:bg-slate-300 text-slate-700 text-xs font-semibold px-3 py-2 rounded-lg transition flex items-center justify-center gap-1.5" title="Khôi phục lại dữ liệu mẫu gốc">
              <i class="fa-solid fa-rotate-left"></i> Khôi phục mẫu gốc
            </button>
          </div>
        </div>

        <!-- Table Responsive Container -->
        <div class="overflow-x-auto max-h-[420px]">
          <table class="w-full text-left border-collapse text-xs">
            <thead class="bg-slate-100 text-slate-600 uppercase font-semibold sticky top-0 z-10 border-b border-slate-200">
              <tr>
                <th class="py-3 px-3 w-10 text-center">STT</th>
                <th class="py-3 px-3 w-40">Tên Học Sinh & Lớp</th>
                <th class="py-3 px-3 w-44">Nội Dung Học & Môn</th>
                <th class="py-3 px-3">Nhận Xét Thô Của Giáo Viên</th>
                <th class="py-3 px-3 w-28 text-center">Chạy AI</th>
              </tr>
            </thead>
            <tbody id="student-table-body" class="divide-y divide-slate-100">
              <!-- Rendered Dynamically -->
            </tbody>
          </table>
        </div>
      </div>

      <!-- Config & Tone Selection -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 space-y-4">
        <h3 class="font-bold text-slate-800 flex items-center gap-2 text-sm">
          <i class="fa-solid fa-gears text-emerald-700"></i> Cấu Hình Mẫu Phiếu & Hành Văn AI
        </h3>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Tông giọng thư AI</label>
            <select id="ai-tone" class="w-full border border-slate-200 rounded-lg p-2 text-xs focus:ring-2 focus:ring-emerald-500 focus:outline-none bg-slate-50">
              <option value="ấm áp, động viên, ân cần sâu sắc">Ấm áp, Động viên, Khích lệ</option>
              <option value="chuyên nghiệp, khách quan, phân tích chi tiết">Chuyên nghiệp & Khách quan</option>
              <option value="truyền cảm hứng, giúp học sinh tự giác">Truyền cảm hứng học tập</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Tên Giáo viên ký cuối thư</label>
            <input type="text" id="teacher-name-input" value="Hồng Hoa Nguyễn Thị" oninput="updateTeacherSignature()"
                   class="w-full border border-slate-200 rounded-lg p-2 text-xs focus:ring-2 focus:ring-emerald-500 focus:outline-none bg-slate-50">
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Độ dài nội dung viết hộ</label>
            <select id="ai-length" class="w-full border border-slate-200 rounded-lg p-2 text-xs focus:ring-2 focus:ring-emerald-500 focus:outline-none bg-slate-50">
              <option value="đầy đủ, chi tiết, rành mạch từng mục">Đầy đủ từng mục (Khuyên dùng)</option>
              <option value="ngắn gọn, cô đọng, đi thẳng vào ý chính">Ngắn gọn, Trọng tâm</option>
            </select>
          </div>
        </div>
      </div>
    </section>

    <!-- RIGHT PANEL: Live Card Preview & Action Controls (5 Columns) -->
    <section class="lg:col-span-5 space-y-6">
      
      <!-- Real-time Controls Header -->
      <div class="bg-slate-950 text-white rounded-2xl p-4 shadow-md flex flex-wrap justify-between items-center gap-2 no-print">
        <div class="flex items-center gap-2">
          <div class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></div>
          <span class="text-xs font-bold uppercase tracking-wider text-slate-300">Bản Xem Trước Phiếu Liên Lạc</span>
        </div>
        <div class="flex gap-1.5">
          <button onclick="downloadAsImage()" class="bg-emerald-600 hover:bg-emerald-500 text-white text-[11px] font-semibold px-3 py-1.5 rounded-lg transition flex items-center gap-1" title="Tải phiếu dạng ảnh để gửi Zalo">
            <i class="fa-solid fa-image"></i> Xuất Ảnh
          </button>
          <button onclick="copyReportText()" class="bg-slate-800 hover:bg-slate-700 text-white text-[11px] font-semibold px-3 py-1.5 rounded-lg transition flex items-center gap-1" title="Copy chữ gửi Zalo nhanh">
            <i class="fa-solid fa-copy"></i> Copy Chữ
          </button>
          <button onclick="window.print()" class="bg-white/10 hover:bg-white/20 text-white text-[11px] font-semibold px-2 py-1.5 rounded-lg transition">
            <i class="fa-solid fa-print"></i> In
          </button>
        </div>
      </div>

      <!-- DESIGN TEMPLATE FOR EXPORT (PRINT/IMAGE) -->
      <div id="print-area" class="bg-white rounded-2xl shadow-xl border border-slate-200 overflow-hidden relative max-w-full">
        
        <!-- Parent Green Title Ribbon -->
        <div class="bg-gradient-to-r from-[#0d5c3a] to-[#147a4e] text-white p-6 relative">
          <!-- Geometric background overlay for elegant feeling -->
          <div class="absolute right-0 top-0 opacity-10 text-9xl transform translate-x-12 -translate-y-12 pointer-events-none select-none">
            <i class="fa-solid fa-medal"></i>
          </div>
          
          <div class="relative z-10 flex justify-between items-start">
            <div>
              <span class="bg-amber-400 text-[#0d5c3a] font-bold text-[9px] px-2.5 py-0.5 rounded-full uppercase tracking-widest">Phiếu Nhận Xét Định Kỳ</span>
              <h2 id="preview-student-title" class="text-2xl font-bold mt-1.5 font-serif-elegant">Học sinh: Tuệ Lâm</h2>
              <p id="preview-student-class" class="text-emerald-100 text-xs mt-0.5">Lớp: Tth</p>
            </div>
            <div class="text-right">
              <p class="text-[11px] font-bold text-amber-300 uppercase tracking-wider">HỒNG HOA NGUYỄN THỊ</p>
              <p class="text-[9px] text-emerald-100">Học kỳ hè - Năm học 2026</p>
            </div>
          </div>
        </div>

        <!-- Contents Body -->
        <div class="p-6 space-y-6 text-xs leading-relaxed text-slate-700">
          
          <!-- Subject Block -->
          <div class="bg-slate-50 rounded-xl p-3.5 border border-slate-150">
            <div class="flex items-center gap-2 mb-1.5 text-emerald-800 font-bold">
              <i class="fa-solid fa-book-open"></i>
              <span class="text-[10px] uppercase tracking-wide">Chương trình học tập của con</span>
            </div>
            <p id="preview-subject" class="font-bold text-slate-800 text-xs">Môn: ToánÔn luyện toán, làm sách bt + phiếu</p>
            <p id="preview-content" class="text-slate-600 mt-1 text-[11px] leading-relaxed">
              Chi tiết: Ôn tập toán tư duy, hoàn thành sách bài tập bổ trợ nâng cao và phiếu bài tập rèn luyện tính toán.
            </p>
          </div>

          <!-- Original Comment of Teacher -->
          <div>
            <div class="flex items-center gap-2 mb-1.5 text-emerald-800 font-bold">
              <i class="fa-solid fa-comment-dots"></i>
              <span class="text-[10px] uppercase tracking-wide">Nhận xét trực tiếp tại lớp</span>
            </div>
            <div id="preview-raw-feedback" class="bg-emerald-50/40 border-l-2 border-emerald-600 px-4 py-2 italic text-[11px] text-slate-600 rounded-r-lg">
              "con ngoan ngão nghe lời giáo viên.rất thích viết, là toán và phiếu bài tập cô giao và con không thích đọc bài. dẫn tới có nhiều chữ bị quên"
            </div>
          </div>

          <!-- AI Magic Section -->
          <div class="border-t border-dashed border-slate-200 pt-4">
            <div class="flex items-center justify-between mb-2">
              <div class="flex items-center gap-2 text-indigo-900 font-bold">
                <i class="fa-solid fa-wand-magic-sparkles"></i>
                <span class="text-[10px] uppercase tracking-wide">Bản tin học tập do AI Phân Tích</span>
              </div>
              <span id="ai-loading-indicator" class="hidden text-[9px] bg-indigo-100 text-indigo-700 px-2 py-0.5 rounded-full animate-pulse">
                Trợ lý AI đang soạn thư...
              </span>
            </div>
            
            <!-- Output Container for Rich Text -->
            <div id="preview-ai-report" class="space-y-3 text-[11px] leading-relaxed text-slate-700">
              <!-- Rendered via Javascript -->
            </div>
          </div>

          <!-- Card Footer - Signature -->
          <div class="border-t border-slate-100 pt-5 flex justify-between items-center text-[11px] text-slate-500">
            <div>
              <p class="font-medium text-slate-600">Trân trọng gửi tới Gia đình!</p>
              <p class="text-[9px] mt-0.5" id="current-report-date">Ngày báo cáo: 19/07/2026</p>
            </div>
            <div class="text-center w-36">
              <p class="text-[10px] font-medium text-slate-500 uppercase tracking-wider">Giáo viên chủ nhiệm</p>
              <!-- Handwriting-like Signature Design -->
              <div class="h-10 flex items-center justify-center my-1">
                <span id="calligraphy-text" class="font-serif-elegant italic text-emerald-700 text-base font-semibold opacity-75 select-none">Nguyen Thi Hong Hoa</span>
              </div>
              <p id="preview-teacher-signature" class="font-bold text-slate-800 text-[11px]">Hồng Hoa Nguyễn Thị</p>
            </div>
          </div>

        </div>
      </div>

    </section>

  </main>

  <!-- App Footer -->
  <footer class="bg-white border-t border-slate-200 py-6 text-center text-xs text-slate-400 no-print mt-auto">
    <p class="font-bold text-slate-500">Hệ Thống Trợ Lý Giáo Viên Thông Minh AI v2.5</p>
    <p class="mt-1">Dữ liệu được lưu an toàn trên máy tính của giáo viên. Không chia sẻ ra ngoài trái phép.</p>
  </footer>

  <!-- Toast Notification Dynamic Box -->
  <div id="toast" class="fixed bottom-5 right-5 bg-slate-900 text-white px-4 py-3 rounded-xl shadow-2xl flex items-center gap-2 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none z-50">
    <i class="fa-solid fa-circle-check text-emerald-400" id="toast-icon"></i>
    <span id="toast-message" class="text-xs font-semibold">Thông báo thành công!</span>
  </div>

  <script>
    // Exact screenshot database representation
    const INITIAL_DEMO_LIST = [
      {
        id: "1",
        name: "Tuệ Lâm",
        class: "Tth",
        subject: "ToánÔn luyện toán, làm sách bt + phiếu",
        content: "Ôn tập toán tư duy, hoàn thành các phiếu bài tập củng cố kiến thức đã học trên lớp.",
        rawFeedback: "con ngoan ngão nghe lời giáo viên.rất thích viết, là toán và phiếu bài tập cô giao và con không thích đọc bài. dẫn tới có nhiều chữ bị quên",
        plan: ""
      },
      {
        id: "2",
        name: "Ngọc Khánh",
        class: "Tth",
        subject: "ToánÔn luyện toán, làm sách bt + phiếu",
        content: "Học tập các nội dung nâng cao, củng cố toàn bộ kỹ năng qua các phiếu chuyên đề bổ trợ.",
        rawFeedback: "Trong thời gian vừa qua, Ngọc Khánh đã hoàn thành tốt các nội dung ôn tập toán, chăm chỉ thực hiện các bài tập trong sách bổ trợ và hoàn thành đầy đủ các phiếu bài tập được giao. Về nề nếp, con thích nghi tốt với chế độ sinh hoạt bán trú, hòa đồng và có ý thức kỷ luật cao. Hiện tại, về mặt học tập, con đang duy trì phong độ ổn định và chưa bộc lộ khó khăn nào đáng kể.",
        plan: ""
      },
      {
        id: "3",
        name: "Bảo Châu (Bán trú)",
        class: "Tth",
        subject: "ToánÔn luyện toán, làm sách bt + phiếu",
        content: "Chương trình ôn tập Toán lớp Tth, nề nếp bán trú ngủ trưa và rèn luyện kỹ năng mềm.",
        rawFeedback: "Trong thời gian qua, Bảo Châu đã hoàn thành tốt các nội dung ôn tập toán, tích cực hoàn thiện các bài tập trong sách bổ trợ và phiếu bài tập rèn luyện. Cô khen con có ý thức học tập tốt, đặc biệt là nề nếp sinh hoạt và học tập tại lớp bán trú rất quy củ, gương mẫu. Hiện tại, các kỹ năng của con đang phát triển ổn định, chưa ghi nhận hạn chế nào đáng kể.",
        plan: ""
      },
      {
        id: "4",
        name: "Gia Phong",
        class: "Tth",
        subject: "ToánÔn luyện toán, làm sách bt + phiếu",
        content: "Luyện kiến thức toán học cơ bản, rèn thói quen tập trung làm việc độc lập tại chỗ ngồi.",
        rawFeedback: "Con có tư duy toán học tốt, viết vở sạch sẽ nhưng chưa nghe lời giáo viên. Tự ra khỏi chỗ nhiều lần. Con đã tiến bộ hơn so với những ngày đầu. Hơi lười viết. Có mẹ bên cạnh lại chăm viết hơn.",
        plan: ""
      }
    ];

    let students = [];
    let selectedStudentId = "1";
    let geminiApiKey = "";

    window.onload = function() {
      // Set current date in footer
      const today = new Date();
      const dateString = `Ngày báo cáo: ${today.getDate().toString().padStart(2, '0')}/${(today.getMonth() + 1).toString().padStart(2, '0')}/${today.getFullYear()}`;
      document.getElementById('current-report-date').innerText = dateString;

      // Load Key from storage
      const savedKey = localStorage.getItem('gemini_api_key_v2');
      if (savedKey) {
        geminiApiKey = savedKey;
        document.getElementById('api-key-input').value = savedKey;
      }

      // Load Database from local storage or set defaults
      const savedDb = localStorage.getItem('students_db_v2');
      if (savedDb) {
        students = JSON.parse(savedDb);
      } else {
        students = JSON.parse(JSON.stringify(INITIAL_DEMO_LIST));
      }

      renderStudentTable();
      selectStudent(students[0]?.id || "1");
    };

    // Render Student list Rows
    function renderStudentTable() {
      const tbody = document.getElementById('student-table-body');
      tbody.innerHTML = '';

      students.forEach((student, index) => {
        const isSelected = student.id === selectedStudentId;
        const rowBg = isSelected ? 'bg-emerald-50 border-l-4 border-l-emerald-600' : 'hover:bg-slate-50';

        tbody.innerHTML += `
          <tr class="${rowBg} transition cursor-pointer" onclick="selectStudent('${student.id}')">
            <td class="py-3 px-3 text-center font-bold text-slate-400">${index + 1}</td>
            <td class="py-3 px-3">
              <input type="text" value="${student.name}" onchange="updateStudentField('${student.id}', 'name', this.value)"
                     onclick="event.stopPropagation()" class="font-bold text-slate-800 bg-transparent border-b border-transparent hover:border-slate-300 focus:border-emerald-600 focus:outline-none w-full py-0.5">
              <input type="text" value="${student.class}" onchange="updateStudentField('${student.id}', 'class', this.value)"
                     onclick="event.stopPropagation()" class="text-slate-400 text-[10px] bg-transparent border-b border-transparent hover:border-slate-300 focus:border-emerald-600 focus:outline-none w-full">
            </td>
            <td class="py-3 px-3">
              <input type="text" value="${student.subject}" onchange="updateStudentField('${student.id}', 'subject', this.value)"
                     onclick="event.stopPropagation()" class="font-semibold text-slate-700 bg-transparent border-b border-transparent hover:border-slate-300 focus:border-emerald-600 focus:outline-none w-full py-0.5" placeholder="Tên môn học">
              <textarea onchange="updateStudentField('${student.id}', 'content', this.value)"
                        onclick="event.stopPropagation()" class="text-[10px] text-slate-400 bg-transparent border-b border-transparent hover:border-slate-300 focus:border-emerald-600 focus:outline-none w-full resize-none h-8" placeholder="Chi tiết nội dung đã học...">${student.content}</textarea>
            </td>
            <td class="py-3 px-3">
              <textarea onchange="updateStudentField('${student.id}', 'rawFeedback', this.value)"
                        onclick="event.stopPropagation()" class="w-full h-12 text-[11px] p-2 rounded border border-slate-200 focus:ring-1 focus:ring-emerald-500 focus:outline-none bg-white resize-none" placeholder="Nhập nhận xét nhanh từ lớp của giáo viên...">${student.rawFeedback}</textarea>
            </td>
            <td class="py-3 px-3 text-center" onclick="event.stopPropagation()">
              <div class="flex items-center justify-center gap-1">
                <button onclick="triggerAiGeneration('${student.id}')" class="bg-indigo-600 hover:bg-indigo-700 text-white p-2 rounded-lg transition" title="Cho AI viết nội dung thư học sinh này">
                  <i class="fa-solid fa-wand-magic-sparkles text-xs"></i>
                </button>
                <button onclick="deleteStudent('${student.id}')" class="bg-slate-100 hover:bg-rose-100 hover:text-rose-600 text-slate-400 p-2 rounded-lg transition" title="Xóa học sinh">
                  <i class="fa-solid fa-trash-can text-xs"></i>
                </button>
              </div>
            </td>
          </tr>
        `;
      });
    }

    // Select Row and Load to Preview Card
    function selectStudent(id) {
      selectedStudentId = id;
      const student = students.find(s => s.id === id);
      if (!student) return;

      document.getElementById('preview-student-title').innerText = `Học sinh: ${student.name}`;
      document.getElementById('preview-student-class').innerText = `Lớp: ${student.class}`;
      document.getElementById('preview-subject').innerText = `Môn: ${student.subject}`;
      document.getElementById('preview-content').innerText = `Chi tiết: ${student.content || 'Đang cập nhật nội dung ôn tập của kỳ.'}`;
      document.getElementById('preview-raw-feedback').innerText = `"${student.rawFeedback || 'Chưa cập nhật nhận xét thô.'}"`;

      renderPreviewPlan(student);

      // Re-apply select focus highlights in DOM
      const tbody = document.getElementById('student-table-body');
      const rows = tbody.children;
      students.forEach((s, idx) => {
        if (s.id === id) {
          rows[idx].className = 'bg-emerald-50 border-l-4 border-l-emerald-600 transition cursor-pointer';
        } else {
          rows[idx].className = 'hover:bg-slate-50 transition cursor-pointer';
        }
      });
    }

    // Format Text / HTML on right preview box
    function renderPreviewPlan(student) {
      const container = document.getElementById('preview-ai-report');
      const teacherName = document.getElementById('teacher-name-input').value || "Giáo viên chủ nhiệm";

      if (student.plan) {
        if (student.plan.includes('</div>') || student.plan.includes('<p>')) {
          container.innerHTML = student.plan;
        } else {
          container.innerHTML = `
            <p><strong>Kính gửi Quý Phụ huynh học sinh ${student.name},</strong></p>
            <p>Căn cứ tình hình học tập thực tế, trung tâm gửi đến ba mẹ một số đánh giá và lời khuyên:</p>
            <div class="bg-indigo-50/50 p-3 rounded-lg border border-indigo-150">
              <p class="font-bold text-indigo-900"><i class="fa-solid fa-lightbulb text-indigo-500"></i> Nội dung đánh giá:</p>
              <p class="text-slate-700 mt-1">${student.plan}</p>
            </div>
          `;
        }
      } else {
        // Fallback placeholder
        container.innerHTML = `
          <div class="text-center py-6 text-slate-400 bg-slate-50/50 rounded-xl border border-slate-100">
            <i class="fa-solid fa-wand-magic-sparkles text-2xl mb-1.5 text-indigo-400"></i>
            <p class="text-[11px] font-medium text-slate-500">Chưa có bản phân tích của AI cho bé này</p>
            <button onclick="triggerAiGeneration('${student.id}')" class="mt-2 bg-indigo-600 hover:bg-indigo-700 text-white text-[10px] px-3 py-1.5 rounded-lg font-bold transition inline-flex items-center gap-1">
              <i class="fa-solid fa-bolt"></i> Chạy Trợ Lý AI Viết Hộ
            </button>
          </div>
        `;
      }

      // Live Update Signatures
      document.getElementById('preview-teacher-signature').innerText = teacherName;
      updateTeacherSignature();
    }

    // Create a beautiful signature handwriting text
    function updateTeacherSignature() {
      const name = document.getElementById('teacher-name-input').value || "Nguyen Thi Hong Hoa";
      document.getElementById('preview-teacher-signature').innerText = name;
      
      const cleanSigText = name.normalize("NFD").replace(/[\u0300-\u036f]/g, "").replace(/đ/g, "d").replace(/Đ/g, "D");
      document.getElementById('calligraphy-text').innerText = cleanSigText;
    }

    // Field Editor update event
    function updateStudentField(id, field, value) {
      const idx = students.findIndex(s => s.id === id);
      if (idx > -1) {
        students[idx][field] = value;
        localStorage.setItem('students_db_v2', JSON.stringify(students));

        if (id === selectedStudentId) {
          if (field === 'name') document.getElementById('preview-student-title').innerText = `Học sinh: ${value}`;
          if (field === 'class') document.getElementById('preview-student-class').innerText = `Lớp: ${value}`;
          if (field === 'subject') document.getElementById('preview-subject').innerText = `Môn: ${value}`;
          if (field === 'content') document.getElementById('preview-content').innerText = `Chi tiết: ${value}`;
          if (field === 'rawFeedback') document.getElementById('preview-raw-feedback').innerText = `"${value}"`;
          if (field === 'plan') renderPreviewPlan(students[idx]);
        }
      }
    }

    // Append standard Row
    function addNewStudent() {
      const newId = String(Date.now());
      const newStu = {
        id: newId,
        name: "Học sinh mới",
        class: "Tth",
        subject: "ToánÔn luyện toán, làm sách bt + phiếu",
        content: "Nội dung ôn tập toán tư duy, hoàn thiện các phiếu chuyên đề.",
        rawFeedback: "Học sinh ngoan, có ý thức tập trung làm bài.",
        plan: ""
      };
      students.push(newStu);
      localStorage.setItem('students_db_v2', JSON.stringify(students));
      renderStudentTable();
      selectStudent(newId);
      showToast("Đã thêm hàng mới vào bảng!");
    }

    // Remove row
    function deleteStudent(id) {
      if (students.length <= 1) {
        showToast("Phải duy trì tối thiểu 1 dòng trong bảng dữ liệu!", true);
        return;
      }
      students = students.filter(s => s.id !== id);
      localStorage.setItem('students_db_v2', JSON.stringify(students));
      renderStudentTable();
      selectStudent(students[0].id);
      showToast("Đã xóa dòng thành công.");
    }

    // Reset default rows
    function resetToDemoData() {
      if (confirm("Hành động này sẽ xóa các học sinh tự tạo để tải lại danh sách gốc. Bạn có chắc chắn không?")) {
        students = JSON.parse(JSON.stringify(INITIAL_DEMO_LIST));
        localStorage.setItem('students_db_v2', JSON.stringify(students));
        renderStudentTable();
        selectStudent(students[0].id);
        showToast("Đã khôi phục trạng thái bảng mẫu gốc!");
      }
    }

    // Toast alerts helper
    function showToast(message, isError = false) {
      const toast = document.getElementById('toast');
      const toastMsg = document.getElementById('toast-message');
      const toastIcon = document.getElementById('toast-icon');

      toastMsg.innerText = message;
      if (isError) {
        toastIcon.className = "fa-solid fa-triangle-exclamation text-rose-500";
        toast.className = "fixed bottom-5 right-5 bg-rose-950 border border-rose-800 text-white px-4 py-3 rounded-xl shadow-2xl flex items-center gap-2 transform transition-all duration-300 pointer-events-none z-50 opacity-100 translate-y-0";
      } else {
        toastIcon.className = "fa-solid fa-circle-check text-emerald-400";
        toast.className = "fixed bottom-5 right-5 bg-slate-900 text-white px-4 py-3 rounded-xl shadow-2xl flex items-center gap-2 transform transition-all duration-300 pointer-events-none z-50 opacity-100 translate-y-0";
      }

      setTimeout(() => {
        toast.classList.add('translate-y-20', 'opacity-0');
        toast.classList.remove('translate-y-0', 'opacity-100');
      }, 3000);
    }

    // Save key to LS
    function saveApiKey() {
      const keyVal = document.getElementById('api-key-input').value.trim();
      geminiApiKey = keyVal;
      localStorage.setItem('gemini_api_key_v2', keyVal);
      showToast("Khóa API đã được lưu cục bộ!");
    }

    function toggleApiKeyVisibility() {
      const input = document.getElementById('api-key-input');
      const icon = document.getElementById('eye-icon');
      if (input.type === "password") {
        input.type = "text";
        icon.className = "fa-solid fa-eye-slash text-xs";
      } else {
        input.type = "password";
        icon.className = "fa-solid fa-eye text-xs";
      }
    }

    // Backoff network call helper for API Key integration
    async function fetchGeminiContent(promptText, retries = 5, delay = 1000) {
      const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${geminiApiKey}`;
      
      const bodyPayload = {
        contents: [{
          parts: [{ text: promptText }]
        }]
      };

      for (let attempt = 1; attempt <= retries; attempt++) {
        try {
          const response = await fetch(endpoint, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(bodyPayload)
          });

          if (response.ok) {
            const data = await response.json();
            return data.candidates?.[0]?.content?.parts?.[0]?.text;
          }

          if (response.status === 429) {
            await new Promise(r => setTimeout(r, delay));
            delay *= 2;
            continue;
          }
          throw new Error("API Connection Failed");
        } catch (e) {
          if (attempt === retries) throw e;
          await new Promise(r => setTimeout(r, delay));
          delay *= 2;
        }
      }
    }

    // Core AI Builder
    async function triggerAiGeneration(id) {
      const student = students.find(s => s.id === id);
      if (!student) return;

      const tone = document.getElementById('ai-tone').value;
      const length = document.getElementById('ai-length').value;
      const teacherName = document.getElementById('teacher-name-input').value || "Hồng Hoa Nguyễn Thị";

      const loadingIndicator = document.getElementById('ai-loading-indicator');
      loadingIndicator.classList.remove('hidden');

      if (!geminiApiKey) {
        // Highly contextual mock simulation so the app is instantly productive out of the box
        setTimeout(() => {
          const mockResult = generateMockAiFeedback(student, tone, length, teacherName);
          updateStudentField(id, 'plan', mockResult);
          loadingIndicator.classList.add('hidden');
          showToast(`Trợ lý ảo AI nội bộ đã biên soạn thành công cho ${student.name}!`);
        }, 1200);
        return;
      }

      const prompt = `
        Bạn là một Trợ lý Giáo dục thông minh chuyên viết báo cáo liên lạc định kỳ chuyên nghiệp và chuẩn sư phạm.
        Hãy chuyển nhận xét thô rách của giáo viên thành văn bản ấm áp, khoa học và tinh tế để gửi tới phụ huynh học sinh.
        
        THÔNG TIN CHI TIẾT:
        - Tên: ${student.name}
        - Lớp: ${student.class}
        - Môn học: ${student.subject}
        - Nội dung chính: ${student.content}
        - Nhận xét từ lớp: "${student.rawFeedback}"
        
        YÊU CẦU:
        1. Giọng văn: ${tone}.
        2. Mức độ chi tiết: ${length}.
        3. Sử dụng cấu trúc HTML để có giao diện đẹp mắt (chỉ sử dụng <p>, <strong>, và các khối <div> có màu nền nhạt như: bg-amber-50/60, bg-emerald-50/60, bg-indigo-50/60). KHÔNG chèn rác markdown \`\`\`html hay các thẻ ngoài luồng khác.
        4. Chia rõ ràng các phần:
           - Điểm mạnh xuất sắc của học sinh tại lớp.
           - Những khía cạnh, lỗ hổng kiến thức hoặc tác phong cần cải thiện.
           - Phương hướng và lời khuyên chân thành cho phụ huynh để đồng hành kèm cặp con tại nhà.
      `;

      try {
        const responseText = await fetchGeminiContent(prompt);
        let parsedHtml = responseText.replace(/```html|```/gi, '').trim();
        updateStudentField(id, 'plan', parsedHtml);
        showToast(`AI đã xử lý xong phiếu cho bé ${student.name}!`);
      } catch (err) {
        console.error(err);
        showToast("Không liên kết được máy chủ AI. Vui lòng kiểm tra lại API Key hoặc mạng kết nối.", true);
      } finally {
        loadingIndicator.classList.add('hidden');
      }
    }

    // Generates precise mock feedback matching the sheet rows
    function generateMockAiFeedback(student, tone, length, teacherName) {
      let strength = "";
      let weakness = "";
      let homePlan = "";

      if (student.name.includes("Tuệ Lâm")) {
        strength = "Con Tuệ Lâm rất ngoan ngoãn, vâng lời thầy cô. Điểm sáng nổi bật của con là lòng yêu thích đối với việc viết bài, khả năng hoàn thành bài toán tư duy và các phiếu bài tập cô giao rất tốt.";
        weakness = "Tuy nhiên, Tuệ Lâm có biểu hiện ngại đọc hoặc không tự tin khi đọc văn bản hay đề bài toán. Thói quen lười đọc này dẫn tới hiện trạng con dễ bị quên mất mặt chữ khi học lâu dài.";
        homePlan = "Gia đình cần rèn cho con thói quen luyện đọc đề và phát âm khoảng 15 phút mỗi buổi tối tại nhà. Hãy khuyến khích con đọc to trước khi bắt tay vào thực hiện tính toán nhé ạ.";
      } else if (student.name.includes("Ngọc Khánh")) {
        strength = "Ngọc Khánh đã hoàn thành xuất sắc các nội dung ôn luyện toán. Con vô cùng chăm chỉ, thích nghi rất nhanh với nề nếp bán trú, ăn ngủ ngoan ngoãn, hòa đồng cùng bạn bè và có ý thức kỷ luật gương mẫu.";
        weakness = "Hiện tại về mặt học tập con đang giữ phong độ ổn định cao và chưa bộc lộ khó khăn gì lớn đáng lo ngại.";
        homePlan = "Gia đình tiếp tục động viên tinh thần tự giác tuyệt vời này của con. Có thể cho con tập làm các dạng đề mở rộng để thử thách tư duy tính toán nhanh của con.";
      } else if (student.name.includes("Bảo Châu")) {
        strength = "Bảo Châu chăm chỉ hoàn thiện rất tốt sách bài tập bổ trợ và các phiếu củng cố hàng ngày. Ở lớp bán trú con là một tấm gương xuất sắc về nề nếp, gọn gàng và lễ phép.";
        weakness = "Các kỹ năng của con tiến bộ đều đặn, chỉ cần lưu ý nhắc nhở con tập trung kiểm tra lại các phép tính để hạn chế sai sót số học nhỏ.";
        homePlan = "Ba mẹ hãy duy trì thời gian biểu sinh hoạt khoa học của con tại nhà và dành lời khen ngợi tích cực để con tự tin phát huy hơn nữa phong độ học tập hiện tại.";
      } else if (student.name.includes("Gia Phong")) {
        strength = "Gia Phong là học sinh thông minh, tư duy toán học rất nhanh nhạy và sắc bén. Khi con tập trung, con có khả năng giữ vở sạch chữ đẹp và làm toán vô cùng chính xác.";
        weakness = "Tuy vậy, con còn biểu hiện hiếu động, hay rời chỗ tự do nhiều lần trong giờ học và còn lười viết nếu không có giáo viên hoặc phụ huynh đốc thúc trực tiếp ở bên.";
        homePlan = "Gia đình nên rèn cho con tính kiên nhẫn khi ngồi tại bàn học bằng phương pháp đặt giới hạn thời gian tập trung làm bài ngắn (khoảng 20 phút rồi nghỉ). Mẹ đồng hành sát sao ở nhà sẽ giúp ích cực kỳ lớn cho con vượt qua thói quen này.";
      } else {
        strength = "Học sinh ngoan ngoãn, hoàn thành các nhiệm vụ học tập giáo viên yêu cầu, hòa đồng với tập thể lớp học.";
        weakness = "Con thỉnh thoảng còn bị phân tán tư duy trong giờ, đôi khi chưa thật sự tự giác tập trung rèn luyện viết bài.";
        homePlan = "Ba mẹ tạo không gian yên tĩnh và cùng con lập thời gian biểu rèn luyện tính tập trung, làm bài tập về nhà mỗi ngày.";
      }

      return `
        <p><strong>Kính gửi Quý Phụ huynh học sinh ${student.name},</strong></p>
        <p>Tôi là giáo viên chủ nhiệm xin được phép gửi lời chúc sức khỏe và thông báo kết quả học tập của con như sau:</p>
        
        <div class="bg-emerald-50/60 p-3 rounded-xl border border-emerald-100 mb-3.5">
          <p class="font-bold text-emerald-900"><i class="fa-solid fa-circle-check text-emerald-600"></i> Ưu điểm của học sinh:</p>
          <p class="text-slate-700 mt-0.5">${strength}</p>
        </div>

        <div class="bg-amber-50/60 p-3 rounded-xl border border-amber-100 mb-3.5">
          <p class="font-bold text-amber-900"><i class="fa-solid fa-triangle-exclamation text-amber-600"></i> Điểm cần lưu ý:</p>
          <p class="text-slate-700 mt-0.5">${weakness}</p>
        </div>

        <div class="bg-indigo-50/60 p-3 rounded-xl border border-indigo-100">
          <p class="font-bold text-indigo-900"><i class="fa-solid fa-handshake-angle text-indigo-600"></i> Định hướng phối hợp của phụ huynh:</p>
          <p class="text-slate-700 mt-0.5">${homePlan}</p>
        </div>
      `;
    }

    // Copies plain text with elegant alignment for Zalo Send
    function copyReportText() {
      const student = students.find(s => s.id === selectedStudentId);
      if (!student) return;

      const aiText = document.getElementById('preview-ai-report').innerText;
      const cleanFullText = `
🌸 PHIẾU BÁO CÁO KẾT QUẢ HỌC TẬP 🌸
Học sinh: ${student.name} | Lớp: ${student.class}
Môn học: ${student.subject}
Nội dung ôn luyện: ${student.content}

----------------------------------------
📌 NHẬN XÉT GHI NHẬN TỪ LỚP:
"${student.rawFeedback}"

📌 LỜI KHUYÊN & ĐỒNG HÀNH TỪ GIÁO VIÊN:
${aiText.replace(/\n\n+/g, '\n')}

Trân trọng gửi đến Quý phụ huynh học sinh!
      `.trim();

      const el = document.createElement('textarea');
      el.value = cleanFullText;
      document.body.appendChild(el);
      el.select();
      document.execCommand('copy');
      document.body.removeChild(el);

      showToast("Đã sao chép văn bản! Hãy dán (Ctrl+V) vào Zalo gửi phụ huynh.");
    }

    // Capture HTML Area using html2canvas and automatically download image
    function downloadAsImage() {
      const printArea = document.getElementById('print-area');
      showToast("Đang chụp màn hình phiếu liên lạc...");

      // Configuration parameters for high fidelity capturing
      const config = {
        scale: 2, // Double the canvas size for crisp HD text
        useCORS: true,
        logging: false,
        backgroundColor: '#ffffff',
        borderRadius: 16
      };

      html2canvas(printArea, config).then(canvas => {
        const student = students.find(s => s.id === selectedStudentId);
        const fileName = `Phieu_Lien_Lac_${student ? student.name.replace(/\s+/g, '_') : 'Hoc_Sinh'}.png`;

        // Direct anchor download
        const link = document.createElement('a');
        link.download = fileName;
        link.href = canvas.toDataURL('image/png');
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);

        showToast("Đã tải ảnh phiếu liên lạc về máy của bạn!");
      }).catch(err => {
        console.error(err);
        showToast("Đã xảy ra lỗi khi tạo file ảnh.", true);
      });
    }
  </script>
</body>
</html>

