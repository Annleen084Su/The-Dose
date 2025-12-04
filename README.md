<!doctype html>
<html lang="th">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ระบบประเมิน e-Health Literacy</title>
  <script src="/_sdk/data_sdk.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <style>
    body {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    
    html, body {
      height: 100%;
    }
    
    * {
      box-sizing: border-box;
    }

    .app-container {
      width: 100%;
      min-height: 100%;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      font-family: 'Sarabun', 'Noto Sans Thai', -apple-system, sans-serif;
      padding: 20px;
    }

    .main-content {
      max-width: 1200px;
      margin: 0 auto;
    }

    .header {
      text-align: center;
      color: white;
      margin-bottom: 40px;
      animation: fadeInDown 0.8s ease-out;
    }

    .header h1 {
      font-size: 48px;
      font-weight: 800;
      margin: 0 0 12px 0;
      text-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    }

    .header p {
      font-size: 20px;
      opacity: 0.95;
      margin: 0;
    }

    .mode-selector {
      display: flex;
      gap: 20px;
      justify-content: center;
      margin-bottom: 40px;
      animation: fadeIn 1s ease-out;
    }

    .mode-button {
      background: white;
      border: none;
      padding: 20px 40px;
      border-radius: 16px;
      font-size: 18px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.3s ease;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .mode-button:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.25);
    }

    .mode-button.active {
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: white;
    }

    .content-card {
      background: white;
      border-radius: 24px;
      padding: 40px;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
      animation: slideUp 0.8s ease-out;
    }

    .student-info {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-bottom: 40px;
    }

    .input-group {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .input-group label {
      font-size: 16px;
      font-weight: 700;
      color: #334155;
    }

    .input-group input,
    .input-group select {
      padding: 14px 18px;
      border: 2px solid #e2e8f0;
      border-radius: 12px;
      font-size: 16px;
      font-family: inherit;
      transition: all 0.3s ease;
    }

    .input-group input:focus,
    .input-group select:focus {
      outline: none;
      border-color: #667eea;
      box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1);
    }

    .question-section {
      margin-bottom: 40px;
    }

    .dimension-title {
      font-size: 24px;
      font-weight: 800;
      color: #1e293b;
      margin-bottom: 24px;
      padding-bottom: 12px;
      border-bottom: 4px solid #667eea;
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .question-card {
      background: linear-gradient(135deg, #f8fafc, #f1f5f9);
      border-radius: 16px;
      padding: 24px;
      margin-bottom: 20px;
      border: 2px solid #e2e8f0;
      transition: all 0.3s ease;
    }

    .question-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 28px rgba(102, 126, 234, 0.15);
      border-color: #667eea;
    }

    .question-text {
      font-size: 18px;
      font-weight: 600;
      color: #334155;
      margin-bottom: 16px;
    }

    .options {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .option-label {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 14px 18px;
      background: white;
      border: 2px solid #e2e8f0;
      border-radius: 12px;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    .option-label:hover {
      background: linear-gradient(135deg, #eff6ff, #dbeafe);
      border-color: #667eea;
      transform: translateX(8px);
    }

    .radio-option {
      appearance: none;
      width: 24px;
      height: 24px;
      border: 3px solid #cbd5e1;
      border-radius: 50%;
      cursor: pointer;
      position: relative;
      transition: all 0.3s ease;
      flex-shrink: 0;
    }

    .radio-option:checked {
      border-color: #667eea;
      background: #667eea;
      transform: scale(1.1);
    }

    .radio-option:checked::after {
      content: '';
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 10px;
      height: 10px;
      background: white;
      border-radius: 50%;
    }

    .option-text {
      font-size: 16px;
      color: #475569;
      font-weight: 500;
    }

    .submit-button {
      width: 100%;
      padding: 18px;
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: white;
      border: none;
      border-radius: 16px;
      font-size: 20px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.3s ease;
      box-shadow: 0 8px 24px rgba(102, 126, 234, 0.4);
      margin-top: 20px;
    }

    .submit-button:hover:not(:disabled) {
      transform: translateY(-4px);
      box-shadow: 0 12px 32px rgba(102, 126, 234, 0.5);
    }

    .submit-button:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .result-modal {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.85);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 9999;
      padding: 20px;
      animation: fadeIn 0.4s ease-out;
    }

    .result-content {
      background: white;
      border-radius: 28px;
      max-width: 800px;
      width: 100%;
      max-height: 90%;
      overflow-y: auto;
      padding: 40px;
      box-shadow: 0 30px 80px rgba(0, 0, 0, 0.4);
      animation: scaleIn 0.5s ease-out;
    }

    .result-header {
      text-align: center;
      margin-bottom: 40px;
    }

    .result-header h2 {
      font-size: 36px;
      font-weight: 800;
      color: #1e293b;
      margin: 0 0 12px 0;
    }

    .score-display {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 40px;
      margin-bottom: 40px;
      flex-wrap: wrap;
    }

    .score-circle {
      width: 180px;
      height: 180px;
      border-radius: 50%;
      background: linear-gradient(135deg, #667eea, #764ba2);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: 0 15px 40px rgba(102, 126, 234, 0.4);
      animation: pulse 2s ease-in-out infinite;
    }

    .score-number {
      font-size: 56px;
      font-weight: 800;
      color: white;
      line-height: 1;
    }

    .score-label {
      font-size: 16px;
      color: rgba(255, 255, 255, 0.9);
      margin-top: 8px;
    }

    .risk-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 12px 24px;
      border-radius: 12px;
      font-size: 18px;
      font-weight: 700;
    }

    .risk-low {
      background: linear-gradient(135deg, #10b981, #059669);
      color: white;
    }

    .risk-medium {
      background: linear-gradient(135deg, #f59e0b, #d97706);
      color: white;
    }

    .risk-high {
      background: linear-gradient(135deg, #ef4444, #dc2626);
      color: white;
    }

    .dimensions-grid {
      display: grid;
      gap: 20px;
      margin-bottom: 40px;
    }

    .dimension-item {
      background: linear-gradient(135deg, #f8fafc, #f1f5f9);
      border-radius: 16px;
      padding: 20px;
      border: 2px solid #e2e8f0;
    }

    .dimension-name {
      font-size: 16px;
      font-weight: 700;
      color: #334155;
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .dimension-score {
      font-size: 18px;
      font-weight: 800;
      color: #667eea;
    }

    .score-bar-container {
      background: #e2e8f0;
      height: 12px;
      border-radius: 6px;
      overflow: hidden;
      position: relative;
    }

    .score-bar {
      height: 100%;
      border-radius: 6px;
      transition: width 1s ease;
      background: linear-gradient(90deg, #667eea, #764ba2);
      position: relative;
    }

    .score-bar::after {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
      animation: shimmer 2s infinite;
    }

    .recommendations {
      background: linear-gradient(135deg, #fef3c7, #fde68a);
      border-radius: 16px;
      padding: 24px;
      border: 2px solid #fbbf24;
      margin-bottom: 20px;
    }

    .recommendations h3 {
      font-size: 20px;
      font-weight: 800;
      color: #92400e;
      margin: 0 0 16px 0;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .recommendations ul {
      margin: 0;
      padding-left: 24px;
      color: #78350f;
      line-height: 1.8;
    }

    .close-button {
      width: 100%;
      padding: 16px;
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: white;
      border: none;
      border-radius: 12px;
      font-size: 18px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    .close-button:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
    }

    .dashboard {
      animation: fadeIn 0.8s ease-out;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      margin-bottom: 40px;
    }

    .stat-card {
      background: white;
      border-radius: 16px;
      padding: 24px;
      text-align: center;
      border: 2px solid #e2e8f0;
      transition: all 0.3s ease;
    }

    .stat-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.1);
    }

    .stat-number {
      font-size: 48px;
      font-weight: 800;
      background: linear-gradient(135deg, #667eea, #764ba2);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      line-height: 1.2;
    }

    .stat-label {
      font-size: 16px;
      color: #64748b;
      margin-top: 8px;
      font-weight: 600;
    }

    .students-table {
      background: white;
      border-radius: 16px;
      overflow: hidden;
      border: 2px solid #e2e8f0;
    }

    .table-header {
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: white;
      padding: 20px;
      font-size: 20px;
      font-weight: 800;
    }

    .table-content {
      max-height: 600px;
      overflow-y: auto;
    }

    .student-row {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr 1fr 1fr auto;
      gap: 16px;
      padding: 20px;
      border-bottom: 1px solid #e2e8f0;
      align-items: center;
      transition: all 0.3s ease;
    }

    .student-row:hover {
      background: linear-gradient(135deg, #f8fafc, #f1f5f9);
    }

    .student-name {
      font-size: 16px;
      font-weight: 700;
      color: #1e293b;
    }

    .student-id {
      font-size: 14px;
      color: #64748b;
    }

    .view-button {
      padding: 10px 20px;
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.3s ease;
      white-space: nowrap;
    }

    .view-button:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 16px rgba(102, 126, 234, 0.4);
    }

    .detail-modal {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.85);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 9999;
      padding: 20px;
      animation: fadeIn 0.4s ease-out;
    }

    .detail-content {
      background: white;
      border-radius: 28px;
      max-width: 900px;
      width: 100%;
      max-height: 90%;
      overflow-y: auto;
      padding: 40px;
      box-shadow: 0 30px 80px rgba(0, 0, 0, 0.4);
      animation: scaleIn 0.5s ease-out;
    }

    .student-header {
      display: flex;
      justify-content: space-between;
      align-items: start;
      margin-bottom: 30px;
      padding-bottom: 20px;
      border-bottom: 3px solid #e2e8f0;
    }

    .student-info-detail {
      flex: 1;
    }

    .student-info-detail h3 {
      font-size: 28px;
      font-weight: 800;
      color: #1e293b;
      margin: 0 0 8px 0;
    }

    .student-meta {
      font-size: 14px;
      color: #64748b;
      margin: 4px 0;
    }

    .teacher-note-section {
      background: linear-gradient(135deg, #fef3c7, #fde68a);
      border-radius: 16px;
      padding: 24px;
      border: 2px solid #fbbf24;
      margin-top: 30px;
    }

    .teacher-note-section h4 {
      font-size: 18px;
      font-weight: 800;
      color: #92400e;
      margin: 0 0 16px 0;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .teacher-note-section textarea {
      width: 100%;
      padding: 14px;
      border: 2px solid #fbbf24;
      border-radius: 12px;
      font-size: 16px;
      font-family: inherit;
      resize: vertical;
      min-height: 100px;
    }

    .teacher-note-section textarea:focus {
      outline: none;
      border-color: #f59e0b;
      box-shadow: 0 0 0 4px rgba(245, 158, 11, 0.1);
    }

    .save-note-button {
      margin-top: 12px;
      padding: 12px 24px;
      background: linear-gradient(135deg, #f59e0b, #d97706);
      color: white;
      border: none;
      border-radius: 12px;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    .save-note-button:hover:not(:disabled) {
      transform: translateY(-2px);
      box-shadow: 0 6px 16px rgba(245, 158, 11, 0.4);
    }

    .save-note-button:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .empty-state {
      text-align: center;
      padding: 60px 20px;
      color: #64748b;
    }

    .empty-state-icon {
      font-size: 64px;
      margin-bottom: 20px;
    }

    .empty-state h3 {
      font-size: 24px;
      font-weight: 700;
      color: #334155;
      margin: 0 0 12px 0;
    }

    .empty-state p {
      font-size: 16px;
      margin: 0;
    }

    .loading {
      text-align: center;
      padding: 20px;
      font-size: 16px;
      color: #64748b;
    }

    .hidden {
      display: none;
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    @keyframes fadeInDown {
      from { 
        opacity: 0; 
        transform: translateY(-40px); 
      }
      to { 
        opacity: 1; 
        transform: translateY(0); 
      }
    }

    @keyframes slideUp {
      from { 
        opacity: 0; 
        transform: translateY(60px); 
      }
      to { 
        opacity: 1; 
        transform: translateY(0); 
      }
    }

    @keyframes scaleIn {
      from { 
        opacity: 0; 
        transform: scale(0.9); 
      }
      to { 
        opacity: 1; 
        transform: scale(1); 
      }
    }

    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.05); }
    }

    @keyframes shimmer {
      0% { transform: translateX(-100%); }
      100% { transform: translateX(100%); }
    }

    @media (max-width: 768px) {
      .header h1 {
        font-size: 32px;
      }

      .header p {
        font-size: 16px;
      }

      .content-card {
        padding: 24px;
      }

      .mode-selector {
        flex-direction: column;
      }

      .student-row {
        grid-template-columns: 1fr;
        gap: 12px;
      }

      .score-display {
        flex-direction: column;
        gap: 20px;
      }
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="https://cdn.tailwindcss.com" type="text/javascript"></script>
 </head>
 <body>
  <div class="app-container">
   <div class="main-content">
    <header class="header">
     <h1 id="appTitle">ระบบประเมิน e-Health Literacy</h1>
     <p id="appSubtitle">แบบประเมินความรอบรู้ด้านสุขภาพดิจิทัล</p>
    </header>
    <div class="mode-selector"><button class="mode-button active" id="studentModeBtn"> <span>📝</span> <span>นักเรียนทำแบบประเมิน</span> </button> <button class="mode-button" id="teacherModeBtn"> <span>👨‍🏫</span> <span id="dashboardTitle">แดชบอร์ดครู</span> </button>
    </div><!-- Student Mode -->
    <div id="studentMode" class="content-card">
     <form id="assessmentForm">
      <div class="student-info">
       <div class="input-group"><label for="studentName">ชื่อ-นามสกุล *</label> <input type="text" id="studentName" required placeholder="กรอกชื่อ-นามสกุล">
       </div>
       <div class="input-group"><label for="studentId">รหัสนักเรียน *</label> <input type="text" id="studentId" required placeholder="กรอกรหัสนักเรียน">
       </div>
       <div class="input-group"><label for="classLevel">ระดับชั้น *</label> <select id="classLevel" required> <option value="">เลือกระดับชั้น</option> <option value="ม.1">ม.1</option> <option value="ม.2">ม.2</option> <option value="ม.3">ม.3</option> <option value="ม.4">ม.4</option> <option value="ม.5">ม.5</option> <option value="ม.6">ม.6</option> </select>
       </div>
      </div>
      <div id="questionsContainer"></div><button type="submit" class="submit-button" id="submitBtn"> ส่งแบบประเมิน </button>
     </form>
    </div><!-- Teacher Dashboard -->
    <div id="teacherMode" class="content-card hidden">
     <div class="dashboard">
      <div class="stats-grid" id="statsGrid">
       <div class="stat-card">
        <div class="stat-number" id="totalStudents">
         0
        </div>
        <div class="stat-label">
         นักเรียนทั้งหมด
        </div>
       </div>
       <div class="stat-card">
        <div class="stat-number" id="highRiskCount">
         0
        </div>
        <div class="stat-label">
         กลุ่มเสี่ยงสูง
        </div>
       </div>
       <div class="stat-card">
        <div class="stat-number" id="mediumRiskCount">
         0
        </div>
        <div class="stat-label">
         กลุ่มเสี่ยงปานกลาง
        </div>
       </div>
       <div class="stat-card">
        <div class="stat-number" id="lowRiskCount">
         0
        </div>
        <div class="stat-label">
         กลุ่มปกติ
        </div>
       </div>
      </div>
      <div class="students-table">
       <div class="table-header">
        รายชื่อนักเรียนทั้งหมด
       </div>
       <div class="table-content" id="studentsTableContent">
        <div class="loading">
         กำลังโหลดข้อมูล...
        </div>
       </div>
      </div>
     </div>
    </div>
   </div>
  </div>
  <script>
    // Questions Data
    const dimensions = [
      {
        id: 'digital_literacy',
        name: 'Digital Literacy (ความรอบรู้ดิจิทัล)',
        icon: '💻',
        questions: [
          'ฉันสามารถใช้อุปกรณ์ดิจิทัลและแอปพลิเคชันต่างๆ ได้อย่างคล่องแคล่ว',
          'ฉันรู้วิธีปกป้องข้อมูลส่วนตัวและความเป็นส่วนตัวออนไลน์'
        ]
      },
      {
        id: 'information_literacy',
        name: 'Information Literacy (ความรอบรู้สารสนเทศ)',
        icon: '🔍',
        questions: [
          'ฉันสามารถค้นหาข้อมูลสุขภาพที่น่าเชื่อถือจากอินเทอร์เน็ตได้',
          'ฉันสามารถประเมินความน่าเชื่อถือของข้อมูลสุขภาพออนไลน์ได้'
        ]
      },
      {
        id: 'health_literacy',
        name: 'Health Literacy (ความรอบรู้สุขภาพ)',
        icon: '🏥',
        questions: [
          'ฉันเข้าใจข้อมูลสุขภาพที่อ่านจากแหล่งต่างๆ',
          'ฉันสามารถนำความรู้ด้านสุขภาพไปใช้ในชีวิตประจำวันได้'
        ]
      },
      {
        id: 'science_literacy',
        name: 'Science Literacy (ความรอบรู้วิทยาศาสตร์)',
        icon: '🔬',
        questions: [
          'ฉันเข้าใจหลักการทางวิทยาศาสตร์พื้นฐานเกี่ยวกับสุขภาพ',
          'ฉันสามารถแยกแยะข้อมูลที่มีหลักฐานทางวิทยาศาสตร์และไม่มีได้'
        ]
      },
      {
        id: 'media_literacy',
        name: 'Media Literacy (ความรอบรู้สื่อ)',
        icon: '📱',
        questions: [
          'ฉันสามารถวิเคราะห์เนื้อหาสุขภาพที่พบในสื่อโซเชียลได้อย่างมีวิจารณญาณ',
          'ฉันตระหนักถึงอิทธิพลของสื่อที่มีต่อการตัดสินใจด้านสุขภาพ'
        ]
      }
    ];

    const options = [
      { value: 1, label: 'ไม่เห็นด้วยอย่างยิ่ง' },
      { value: 2, label: 'ไม่เห็นด้วย' },
      { value: 3, label: 'เห็นด้วย' },
      { value: 4, label: 'เห็นด้วยอย่างยิ่ง' }
    ];

    // Default Config
    const defaultConfig = {
      app_title: 'ระบบประเมิน e-Health Literacy',
      app_subtitle: 'แบบประเมินความรอบรู้ด้านสุขภาพดิจิทัล',
      dashboard_title: 'แดชบอร์ดครู'
    };

    // State
    let allStudents = [];
    let currentMode = 'student';

    // Render Questions
    function renderQuestions() {
      const container = document.getElementById('questionsContainer');
      container.innerHTML = '';

      dimensions.forEach((dimension, dimIndex) => {
        const section = document.createElement('div');
        section.className = 'question-section';
        
        const title = document.createElement('div');
        title.className = 'dimension-title';
        title.innerHTML = `<span>${dimension.icon}</span><span>${dimension.name}</span>`;
        section.appendChild(title);

        dimension.questions.forEach((question, qIndex) => {
          const questionId = `${dimension.id}_q${qIndex}`;
          const card = document.createElement('div');
          card.className = 'question-card';
          
          const questionText = document.createElement('div');
          questionText.className = 'question-text';
          questionText.textContent = `${dimIndex * 2 + qIndex + 1}. ${question}`;
          card.appendChild(questionText);

          const optionsDiv = document.createElement('div');
          optionsDiv.className = 'options';

          options.forEach(option => {
            const label = document.createElement('label');
            label.className = 'option-label';
            
            const radio = document.createElement('input');
            radio.type = 'radio';
            radio.name = questionId;
            radio.value = option.value;
            radio.className = 'radio-option';
            radio.required = true;

            const text = document.createElement('span');
            text.className = 'option-text';
            text.textContent = option.label;

            label.appendChild(radio);
            label.appendChild(text);
            optionsDiv.appendChild(label);
          });

          card.appendChild(optionsDiv);
          section.appendChild(card);
        });

        container.appendChild(section);
      });
    }

    // Calculate Scores
    function calculateScores(formData) {
      const scores = {};
      let totalScore = 0;

      dimensions.forEach(dimension => {
        let dimScore = 0;
        dimension.questions.forEach((_, qIndex) => {
          const questionId = `${dimension.id}_q${qIndex}`;
          const value = parseInt(formData.get(questionId) || 0);
          dimScore += value;
        });
        scores[dimension.id] = dimScore;
        totalScore += dimScore;
      });

      const maxScore = dimensions.length * 2 * 4; // 5 dimensions × 2 questions × 4 points
      const averageScore = (totalScore / maxScore) * 100;

      let riskLevel = 'ต่ำ (ปกติ)';
      if (averageScore < 50) {
        riskLevel = 'สูง';
      } else if (averageScore < 70) {
        riskLevel = 'ปานกลาง';
      }

      return {
        ...scores,
        total_score: totalScore,
        average_score: Math.round(averageScore),
        risk_level: riskLevel
      };
    }

    // Show Result Modal
    function showResultModal(studentData, scores) {
      const modal = document.createElement('div');
      modal.className = 'result-modal';
      modal.id = 'resultModal';

      const riskClass = scores.risk_level === 'สูง' ? 'risk-high' : 
                       scores.risk_level === 'ปานกลาง' ? 'risk-medium' : 'risk-low';

      let recommendations = '';
      if (scores.risk_level === 'สูง') {
        recommendations = `
          <div class="recommendations">
            <h3>💡 คำแนะนำเร่งด่วน</h3>
            <ul>
              <li>ควรพบครูที่ปรึกษาหรือพยาบาลโรงเรียนเพื่อขอคำแนะนำเพิ่มเติม</li>
              <li>เข้าร่วมกิจกรรมอบรมความรอบรู้ด้านสุขภาพดิจิทัล</li>
              <li>ศึกษาแหล่งข้อมูลสุขภาพที่น่าเชื่อถือจากหน่วยงานราชการ</li>
              <li>ฝึกวิเคราะห์ข้อมูลสุขภาพก่อนเชื่อและแชร์</li>
            </ul>
          </div>
        `;
      } else if (scores.risk_level === 'ปานกลาง') {
        recommendations = `
          <div class="recommendations">
            <h3>💡 คำแนะนำ</h3>
            <ul>
              <li>พัฒนาทักษะการค้นหาและประเมินข้อมูลสุขภาพให้มากขึ้น</li>
              <li>ติดตามแหล่งข้อมูลสุขภาพที่น่าเชื่อถืออย่างสม่ำเสมอ</li>
              <li>ฝึกตั้งคำถามกับข้อมูลที่พบในโซเชียลมีเดีย</li>
              <li>เรียนรู้เพิ่มเติมเกี่ยวกับการปกป้องข้อมูลส่วนตัว</li>
            </ul>
          </div>
        `;
      } else {
        recommendations = `
          <div class="recommendations">
            <h3>✨ เยี่ยมมาก!</h3>
            <ul>
              <li>คุณมีความรอบรู้ด้านสุขภาพดิจิทัลอยู่ในระดับดี</li>
              <li>ช่วยแนะนำเพื่อนๆ ในการใช้ข้อมูลสุขภาพอย่างถูกต้อง</li>
              <li>ติดตามความรู้ใหม่ๆ ด้านสุขภาพอย่างต่อเนื่อง</li>
              <li>เป็นแบบอย่างที่ดีในการใช้สื่อดิจิทัลอย่างมีสติ</li>
            </ul>
          </div>
        `;
      }

      const dimensionsHTML = dimensions.map(dim => {
        const score = scores[dim.id];
        const maxDimScore = 8; // 2 questions × 4 points
        const percentage = (score / maxDimScore) * 100;
        return `
          <div class="dimension-item">
            <div class="dimension-name">
              <span>${dim.icon} ${dim.name}</span>
              <span class="dimension-score">${score}/${maxDimScore}</span>
            </div>
            <div class="score-bar-container">
              <div class="score-bar" style="width: ${percentage}%"></div>
            </div>
          </div>
        `;
      }).join('');

      modal.innerHTML = `
        <div class="result-content">
          <div class="result-header">
            <h2>📊 ผลการประเมิน</h2>
            <p style="font-size: 18px; color: #64748b; margin: 8px 0 0 0;">
              ${studentData.get('studentName')} (${studentData.get('studentId')})
            </p>
          </div>

          <div class="score-display">
            <div class="score-circle">
              <div class="score-number">${scores.average_score}</div>
              <div class="score-label">คะแนนเฉลี่ย</div>
            </div>
            <div>
              <div style="text-align: center; margin-bottom: 16px;">
                <div style="font-size: 16px; color: #64748b; margin-bottom: 8px;">ระดับความเสี่ยง</div>
                <div class="risk-badge ${riskClass}">
                  ${scores.risk_level === 'สูง' ? '⚠️' : scores.risk_level === 'ปานกลาง' ? '⚡' : '✅'}
                  ${scores.risk_level}
                </div>
              </div>
              <div style="text-align: center; color: #64748b; font-size: 14px;">
                คะแนนรวม: ${scores.total_score}/${dimensions.length * 2 * 4}
              </div>
            </div>
          </div>

          <div class="dimensions-grid">
            ${dimensionsHTML}
          </div>

          ${recommendations}

          <button class="close-button" onclick="closeResultModal()">ปิดหน้าต่าง</button>
        </div>
      `;

      document.body.appendChild(modal);
    }

    // Close Result Modal
    function closeResultModal() {
      const modal = document.getElementById('resultModal');
      if (modal) {
        modal.remove();
      }
    }

    // Show Student Detail Modal
    function showStudentDetail(student) {
      const modal = document.createElement('div');
      modal.className = 'detail-modal';
      modal.id = 'detailModal';

      const riskClass = student.risk_level === 'สูง' ? 'risk-high' : 
                       student.risk_level === 'ปานกลาง' ? 'risk-medium' : 'risk-low';

      const dimensionsHTML = dimensions.map(dim => {
        const score = student[dim.id];
        const maxDimScore = 8;
        const percentage = (score / maxDimScore) * 100;
        return `
          <div class="dimension-item">
            <div class="dimension-name">
              <span>${dim.icon} ${dim.name}</span>
              <span class="dimension-score">${score}/${maxDimScore}</span>
            </div>
            <div class="score-bar-container">
              <div class="score-bar" style="width: ${percentage}%"></div>
            </div>
          </div>
        `;
      }).join('');

      const completedDate = new Date(student.completed_date);
      const dateStr = completedDate.toLocaleDateString('th-TH', {
        year: 'numeric',
        month: 'long',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      });

      modal.innerHTML = `
        <div class="detail-content">
          <div class="student-header">
            <div class="student-info-detail">
              <h3>${student.student_name}</h3>
              <div class="student-meta">รหัสนักเรียน: ${student.student_id}</div>
              <div class="student-meta">ระดับชั้น: ${student.class_level}</div>
              <div class="student-meta">วันที่ทำแบบประเมิน: ${dateStr}</div>
            </div>
            <div>
              <div class="risk-badge ${riskClass}">
                ${student.risk_level === 'สูง' ? '⚠️' : student.risk_level === 'ปานกลาง' ? '⚡' : '✅'}
                ${student.risk_level}
              </div>
            </div>
          </div>

          <div class="score-display">
            <div class="score-circle">
              <div class="score-number">${student.average_score}</div>
              <div class="score-label">คะแนนเฉลี่ย</div>
            </div>
            <div style="text-align: center; color: #64748b; font-size: 14px;">
              คะแนนรวม: ${student.total_score}/${dimensions.length * 2 * 4}
            </div>
          </div>

          <div class="dimensions-grid">
            ${dimensionsHTML}
          </div>

          <div class="teacher-note-section">
            <h4>📝 บันทึกของครู</h4>
            <textarea id="teacherNoteInput" placeholder="เพิ่มความคิดเห็นหรือคำแนะนำเพิ่มเติม...">${student.teacher_note || ''}</textarea>
            <button class="save-note-button" id="saveNoteBtn" onclick="saveTeacherNote('${student.__backendId}')">
              บันทึกความคิดเห็น
            </button>
          </div>

          <button class="close-button" onclick="closeDetailModal()">ปิดหน้าต่าง</button>
        </div>
      `;

      document.body.appendChild(modal);
    }

    // Close Detail Modal
    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      if (modal) {
        modal.remove();
      }
    }

    // Save Teacher Note
    async function saveTeacherNote(backendId) {
      const textarea = document.getElementById('teacherNoteInput');
      const button = document.getElementById('saveNoteBtn');
      const note = textarea.value.trim();

      button.disabled = true;
      button.textContent = 'กำลังบันทึก...';

      const student = allStudents.find(s => s.__backendId === backendId);
      if (student) {
        student.teacher_note = note;
        const result = await window.dataSdk.update(student);
        
        if (result.isOk) {
          button.textContent = '✓ บันทึกเรียบร้อย';
          setTimeout(() => {
            button.disabled = false;
            button.textContent = 'บันทึกความคิดเห็น';
          }, 2000);
        } else {
          button.textContent = '✗ เกิดข้อผิดพลาด';
          button.disabled = false;
          setTimeout(() => {
            button.textContent = 'บันทึกความคิดเห็น';
          }, 2000);
        }
      }
    }

    // Render Dashboard
    function renderDashboard() {
      const totalStudents = allStudents.length;
      const highRisk = allStudents.filter(s => s.risk_level === 'สูง').length;
      const mediumRisk = allStudents.filter(s => s.risk_level === 'ปานกลาง').length;
      const lowRisk = allStudents.filter(s => s.risk_level === 'ต่ำ (ปกติ)').length;

      document.getElementById('totalStudents').textContent = totalStudents;
      document.getElementById('highRiskCount').textContent = highRisk;
      document.getElementById('mediumRiskCount').textContent = mediumRisk;
      document.getElementById('lowRiskCount').textContent = lowRisk;

      const tableContent = document.getElementById('studentsTableContent');
      
      if (totalStudents === 0) {
        tableContent.innerHTML = `
          <div class="empty-state">
            <div class="empty-state-icon">📋</div>
            <h3>ยังไม่มีข้อมูล</h3>
            <p>ยังไม่มีนักเรียนทำแบบประเมิน</p>
          </div>
        `;
        return;
      }

      // Sort by risk level (high first) and score (low first)
      const sorted = [...allStudents].sort((a, b) => {
        const riskOrder = { 'สูง': 0, 'ปานกลาง': 1, 'ต่ำ (ปกติ)': 2 };
        const riskDiff = riskOrder[a.risk_level] - riskOrder[b.risk_level];
        if (riskDiff !== 0) return riskDiff;
        return a.average_score - b.average_score;
      });

      const rowsHTML = sorted.map(student => {
        const riskClass = student.risk_level === 'สูง' ? 'risk-high' : 
                         student.risk_level === 'ปานกลาง' ? 'risk-medium' : 'risk-low';
        
        const completedDate = new Date(student.completed_date);
        const dateStr = completedDate.toLocaleDateString('th-TH', {
          day: 'numeric',
          month: 'short',
          year: 'numeric'
        });

        return `
          <div class="student-row">
            <div>
              <div class="student-name">${student.student_name}</div>
              <div class="student-id">${student.student_id} | ${student.class_level}</div>
            </div>
            <div style="text-align: center;">
              <div style="font-size: 24px; font-weight: 800; color: #667eea;">${student.average_score}</div>
              <div style="font-size: 12px; color: #64748b;">คะแนน</div>
            </div>
            <div style="text-align: center;">
              <div class="risk-badge ${riskClass}" style="font-size: 12px; padding: 6px 12px;">
                ${student.risk_level}
              </div>
            </div>
            <div style="text-align: center; font-size: 14px; color: #64748b;">
              ${dateStr}
            </div>
            <div style="text-align: center; font-size: 14px; color: #64748b;">
              ${student.teacher_note ? '✓ มีบันทึก' : '-'}
            </div>
            <div>
              <button class="view-button" onclick="viewStudentDetail('${student.__backendId}')">
                ดูรายละเอียด
              </button>
            </div>
          </div>
        `;
      }).join('');

      tableContent.innerHTML = rowsHTML;
    }

    // View Student Detail
    function viewStudentDetail(backendId) {
      const student = allStudents.find(s => s.__backendId === backendId);
      if (student) {
        showStudentDetail(student);
      }
    }

    // Switch Mode
    function switchMode(mode) {
      currentMode = mode;
      
      const studentModeBtn = document.getElementById('studentModeBtn');
      const teacherModeBtn = document.getElementById('teacherModeBtn');
      const studentMode = document.getElementById('studentMode');
      const teacherMode = document.getElementById('teacherMode');

      if (mode === 'student') {
        studentModeBtn.classList.add('active');
        teacherModeBtn.classList.remove('active');
        studentMode.classList.remove('hidden');
        teacherMode.classList.add('hidden');
      } else {
        studentModeBtn.classList.remove('active');
        teacherModeBtn.classList.add('active');
        studentMode.classList.add('hidden');
        teacherMode.classList.remove('hidden');
        renderDashboard();
      }
    }

    // Form Submit
    document.getElementById('assessmentForm').addEventListener('submit', async (e) => {
      e.preventDefault();
      
      const submitBtn = document.getElementById('submitBtn');
      submitBtn.disabled = true;
      submitBtn.textContent = 'กำลังบันทึกข้อมูล...';

      const formData = new FormData(e.target);
      const scores = calculateScores(formData);

      if (allStudents.length >= 999) {
        submitBtn.disabled = false;
        submitBtn.textContent = 'ส่งแบบประเมิน';
        
        const tempModal = document.createElement('div');
        tempModal.className = 'result-modal';
        tempModal.innerHTML = `
          <div class="result-content" style="max-width: 500px; text-align: center;">
            <h2 style="color: #ef4444; margin-bottom: 16px;">⚠️ เกินจำนวนที่กำหนด</h2>
            <p style="font-size: 16px; color: #64748b; margin-bottom: 24px;">
              ระบบสามารถเก็บข้อมูลได้สูงสุด 999 รายการ<br>
              กรุณาติดต่อครูหรือผู้ดูแลระบบ
            </p>
            <button class="close-button" onclick="this.closest('.result-modal').remove()">
              ปิดหน้าต่าง
            </button>
          </div>
        `;
        document.body.appendChild(tempModal);
        return;
      }

      const studentData = {
        student_name: formData.get('studentName'),
        student_id: formData.get('studentId'),
        class_level: formData.get('classLevel'),
        digital_literacy: scores.digital_literacy,
        information_literacy: scores.information_literacy,
        health_literacy: scores.health_literacy,
        science_literacy: scores.science_literacy,
        media_literacy: scores.media_literacy,
        total_score: scores.total_score,
        average_score: scores.average_score,
        risk_level: scores.risk_level,
        completed_date: new Date().toISOString(),
        teacher_note: ''
      };

      const result = await window.dataSdk.create(studentData);

      if (result.isOk) {
        showResultModal(formData, scores);
        e.target.reset();
        submitBtn.disabled = false;
        submitBtn.textContent = 'ส่งแบบประเมิน';
      } else {
        submitBtn.disabled = false;
        submitBtn.textContent = 'ส่งแบบประเมิน';
        
        const errorModal = document.createElement('div');
        errorModal.className = 'result-modal';
        errorModal.innerHTML = `
          <div class="result-content" style="max-width: 500px; text-align: center;">
            <h2 style="color: #ef4444; margin-bottom: 16px;">❌ เกิดข้อผิดพลาด</h2>
            <p style="font-size: 16px; color: #64748b; margin-bottom: 24px;">
              ไม่สามารถบันทึกข้อมูลได้<br>
              กรุณาลองใหม่อีกครั้ง
            </p>
            <button class="close-button" onclick="this.closest('.result-modal').remove()">
              ปิดหน้าต่าง
            </button>
          </div>
        `;
        document.body.appendChild(errorModal);
      }
    });

    // Mode Buttons
    document.getElementById('studentModeBtn').addEventListener('click', () => {
      switchMode('student');
    });

    document.getElementById('teacherModeBtn').addEventListener('click', () => {
      switchMode('teacher');
    });

    // Data Handler
    const dataHandler = {
      onDataChanged(data) {
        allStudents = data;
        if (currentMode === 'teacher') {
          renderDashboard();
        }
      }
    };

    // Config Change Handler
    async function onConfigChange(config) {
      const appTitle = config.app_title || defaultConfig.app_title;
      const appSubtitle = config.app_subtitle || defaultConfig.app_subtitle;
      const dashboardTitle = config.dashboard_title || defaultConfig.dashboard_title;

      document.getElementById('appTitle').textContent = appTitle;
      document.getElementById('appSubtitle').textContent = appSubtitle;
      document.getElementById('dashboardTitle').textContent = dashboardTitle;
    }

    // Initialize
    async function init() {
      renderQuestions();

      if (window.dataSdk) {
        const initResult = await window.dataSdk.init(dataHandler);
        if (!initResult.isOk) {
          console.error('Failed to initialize Data SDK');
        }
      }

      if (window.elementSdk) {
        await window.elementSdk.init({
          defaultConfig,
          onConfigChange,
          mapToCapabilities: (config) => ({
            recolorables: [],
            borderables: [],
            fontEditable: undefined,
            fontSizeable: undefined
          }),
          mapToEditPanelValues: (config) => new Map([
            ['app_title', config.app_title || defaultConfig.app_title],
            ['app_subtitle', config.app_subtitle || defaultConfig.app_subtitle],
            ['dashboard_title', config.dashboard_title || defaultConfig.dashboard_title]
          ])
        });

        await onConfigChange(window.elementSdk.config);
      }
    }

    // Make functions global for onclick
    window.closeResultModal = closeResultModal;
    window.closeDetailModal = closeDetailModal;
    window.saveTeacherNote = saveTeacherNote;
    window.viewStudentDetail = viewStudentDetail;

    init();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9a8b244143dc5fba',t:'MTc2NDg0OTYwOC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
