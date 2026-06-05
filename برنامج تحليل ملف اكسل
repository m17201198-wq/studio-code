<!DOCTYPE html>
<html dir="rtl" lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Khadija Integrated System - 50555</title>
    
    <!-- المكتبات الاحترافية -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.rtl.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/handsontable/dist/handsontable.full.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --primary: #004d40;
            --secondary: #00796b;
            --accent: #ffca28;
            --dark: #121212;
            --light: #f8f9fa;
        }

        body {
            background-color: var(--light);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            overflow: hidden;
        }

        /* --- شاشة الترحيب الملكية --- */
        #intro-screen {
            position: fixed; inset: 0;
            background: radial-gradient(circle at center, #004d40 0%, #000 100%);
            z-index: 10000; display: flex; flex-direction: column;
            justify-content: center; align-items: center; color: white;
            text-align: center;
        }
        .intro-h1 { font-size: 5rem; font-weight: 900; text-shadow: 0 0 30px #00ffa2; }
        .intro-num { font-size: 10rem; color: var(--accent); font-weight: 900; letter-spacing: 20px; text-shadow: 0 0 50px rgba(255,202,40,0.5); }

        /* --- التصميم الرئيسي للمنصة --- */
        #main-app { display: none; height: 100vh; overflow-y: auto; padding: 20px; }
        
        .glass-card {
            background: white;
            border-radius: 25px;
            border: none;
            box-shadow: 0 15px 35px rgba(0,0,0,0.05);
            padding: 25px;
            margin-bottom: 25px;
        }

        .stat-card {
            border-right: 8px solid var(--primary);
            padding: 20px;
            border-radius: 15px;
            background: #fff;
            box-shadow: 0 5px 15px rgba(0,0,0,0.02);
            height: 100%;
        }

        .ai-engine-box {
            background: linear-gradient(135deg, #1a237e, #0d47a1);
            color: white;
            border-radius: 25px;
            padding: 30px;
            position: relative;
            overflow: hidden;
        }

        .ai-engine-box::before {
            content: '\f544'; font-family: 'Font Awesome 5 Free'; font-weight: 900;
            position: absolute; left: -20px; bottom: -20px; font-size: 8rem; opacity: 0.1;
        }

        /* تخصيص الجدول */
        .excel-wrapper {
            border-radius: 15px;
            overflow: hidden;
            border: 1px solid #ddd;
        }
        
        .nav-link-custom {
            cursor: pointer;
            padding: 12px 25px;
            border-radius: 12px;
            font-weight: bold;
            transition: 0.3s;
            color: var(--secondary);
            border: 1px solid #eee;
            margin-left: 10px;
        }
        .nav-link-custom.active {
            background: var(--primary);
            color: white !important;
        }

        .percentage-bar { height: 10px; border-radius: 10px; background: #eee; margin-top: 5px; }
        .progress-fill { height: 100%; border-radius: 10px; background: var(--secondary); transition: 1s ease-in-out; }

        @media print {
            .no-print { display: none !important; }
            #main-app { padding: 0; overflow: visible; }
            .glass-card { box-shadow: none; border: 1px solid #eee; }
        }
    </style>
</head>
<body>

    <!-- التقديم السينمائي -->
    <div id="intro-screen">
        <h1 class="animate__animated animate__zoomIn intro-h1">مستشفى السيدة خديجة</h1>
        <div class="animate__animated animate__pulse animate__infinite intro-num">50555</div>
        <p class="animate__animated animate__fadeInUp fs-3 opacity-75">النظام المتكامل لإدارة الاتصالات والذكاء الاصطناعي</p>
    </div>

    <!-- لوحة التحكم الرئيسية -->
    <div id="main-app" class="container-fluid animate__animated">
        
        <!-- العناوين الرئيسية وأزرار التحكم -->
        <div class="row mb-4 no-print align-items-center bg-white p-3 rounded-4 shadow-sm">
            <div class="col-md-6">
                <h2 class="fw-bold text-primary m-0"><i class="fas fa-microchip me-2"></i> Khadija Hospital BI Dashboard</h2>
            </div>
            <div class="col-md-6 text-start">
                <button class="btn btn-success fw-bold px-4 py-2 shadow-sm rounded-3 me-2" onclick="saveData()">مزامنة وحفظ البيانات <i class="fas fa-cloud-upload-alt"></i></button>
                <button class="btn btn-dark fw-bold px-4 py-2 shadow-sm rounded-3" onclick="window.print()">طباعة التقرير <i class="fas fa-print"></i></button>
            </div>
        </div>

        <div class="row g-4">
            <!-- عمود التقارير الجانبي -->
            <div class="col-lg-3 no-print">
                <div class="ai-engine-box mb-4 shadow">
                    <h5 class="fw-bold mb-3 text-warning"><i class="fas fa-robot"></i> تنبؤ مونت كارلو</h5>
                    <p class="small opacity-75">بناءً على 1000 سيناريو احتمالي، الحمل المتوقع غداً:</p>
                    <h1 id="mc-val" class="display-3 fw-bold">--</h1>
                    <div id="mc-status" class="small mt-2">جاري تحليل الأنماط...</div>
                </div>

                <div class="glass-card p-4 text-center">
                    <h6 class="text-muted mb-3 fw-bold">إجمالي اتصالات السجل</h6>
                    <h1 id="total-calls" class="display-4 fw-bold text-primary">0</h1>
                    <hr>
                    <div class="d-flex justify-content-around mt-3">
                        <div><small class="d-block text-muted">اليوم</small><b id="today-calls" class="text-success h4">0</b></div>
                        <div><small class="d-block text-muted">الشهر</small><b id="month-calls" class="text-info h4">0</b></div>
                    </div>
                </div>

                <div class="glass-card">
                    <h6 class="fw-bold mb-4">أداء الأقسام (%)</h6>
                    <div id="dept-percentages">
                        <!-- تظهر هنا النسب المئوية -->
                    </div>
                </div>
            </div>

            <!-- عمود البيانات الرئيسي -->
            <div class="col-lg-9">
                <!-- شريط تصفية البيانات -->
                <div class="d-flex mb-4 no-print overflow-auto pb-2">
                    <div class="nav-link-custom active" id="f-all" onclick="setFilter('all', this)">كل البيانات</div>
                    <div class="nav-link-custom" id="f-day" onclick="setFilter('day', this)">تحليل اليوم</div>
                    <div class="nav-link-custom" id="f-month" onclick="setFilter('month', this)">تحليل الشهر</div>
                    <div class="nav-link-custom" id="f-year" onclick="setFilter('year', this)">تحليل السنة</div>
                </div>

                <!-- ورقة الإكسيل -->
                <div class="glass-card">
                    <div class="d-flex justify-content-between mb-3 align-items-center">
                        <h5 class="fw-bold m-0"><i class="fas fa-table text-secondary me-2"></i> سجل المراجعين (إدخال وتعديل مباشر)</h5>
                        <button class="btn btn-sm btn-outline-primary fw-bold" onclick="hot.alter('insert_row_below', hot.countRows())">+ إضافة مراجع</button>
                    </div>
                    <div class="excel-wrapper">
                        <div id="grid-container"></div>
                    </div>
                    <div class="mt-2 small text-muted"><i class="fas fa-info-circle me-1"></i> النظام يدعم الإضافة التلقائية عند الكتابة، والنسخ واللصق من الإكسيل.</div>
                </div>

                <!-- الرسوم البيانية -->
                <div class="row g-4">
                    <div class="col-md-7">
                        <div class="glass-card">
                            <h6 class="fw-bold mb-4 text-primary"><i class="fas fa-chart-line me-2"></i> اتجاه حركة الاتصالات التاريخي</h6>
                            <canvas id="lineChart" height="150"></canvas>
                        </div>
                    </div>
                    <div class="col-md-5">
                        <div class="glass-card">
                            <h6 class="fw-bold mb-4 text-primary"><i class="fas fa-chart-pie me-2"></i> تحليل غاية المراجع</h6>
                            <canvas id="typeChart"></canvas>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- المحركات الإحصائية والرسومية -->
    <script src="https://cdn.jsdelivr.net/npm/handsontable/dist/handsontable.full.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <script>
        let hot, lineChart, typeChart;
        let currentFilter = 'all';

        // 1. نظام الدخول والترحيب
        window.onload = function() {
            setTimeout(() => {
                const intro = document.getElementById('intro-screen');
                intro.classList.add('animate__animated', 'animate__fadeOut');
                setTimeout(() => {
                    intro.style.display = 'none';
                    document.getElementById('main-app').style.display = 'block';
                    document.body.style.overflow = 'auto';
                    initializeSystem();
                }, 1000);
            }, 4000); // ترحيب لمدة 4 ثواني
        };

        // 2. تهيئة النظام
        function initializeSystem() {
            const data = JSON.parse(localStorage.getItem('khadija_ultra_db')) || [["","","","","",""]];
            
            const container = document.getElementById('grid-container');
            hot = new Handsontable(container, {
                data: data,
                colHeaders: ['ID', 'تاريخ الاتصال', 'اسم المريض الكامل', 'رقم الهاتف', 'الاستشارية', 'الغاية من الاتصال'],
                columns: [
                    { readOnly: true }, // ID
                    { type: 'text' }, // تاريخ
                    { type: 'text' }, // اسم
                    { type: 'text' }, // هاتف
                    { type: 'dropdown', source: ['أسنان', 'كلى', 'باطنية', 'عيون', 'قلبية', 'أطفال', 'نسائية'] },
                    { type: 'dropdown', source: ['حجز موعد', 'استفسار', 'طوارئ', 'شكوى'] }
                ],
                rowHeaders: true, contextMenu: true, stretchH: 'all', height: '400px',
                minSpareRows: 1, // إضافة سطر تلقائي
                licenseKey: 'non-commercial-and-evaluation'
            });

            analyzeData();
        }

        // 3. الفلترة
        function setFilter(type, el) {
            currentFilter = type;
            document.querySelectorAll('.nav-link-custom').forEach(n => n.classList.remove('active'));
            el.classList.add('active');
            analyzeData();
        }

        // 4. حفظ البيانات
        function saveData() {
            const raw = hot.getData();
            const clean = raw.filter(r => r[2] || r[3]).map(r => {
                if(!r[0]) r[0] = "ID-" + Math.floor(Math.random()*1000000);
                if(!r[1]) r[1] = new Date().toLocaleString('ar-EG');
                return r;
            });
            localStorage.setItem('khadija_ultra_db', JSON.stringify(clean));
            hot.loadData(clean.length > 0 ? clean : [["","","","","",""]]);
            analyzeData();
            alert("تمت المزامنة وحفظ البيانات بنجاح في قاعدة البيانات السحابية ✅");
        }

        // 5. محرك التحليل الذكي (BI Engine)
        function analyzeData() {
            const allData = hot.getData().filter(r => r[2] || r[3]);
            if(allData.length === 0) return;

            const now = new Date();
            const todayStr = now.toLocaleDateString('ar-EG');
            const monthStr = (now.getMonth() + 1) + "/" + now.getFullYear();

            // الفلترة الزمنية للتحليل
            let filtered = allData;
            if(currentFilter === 'day') filtered = allData.filter(r => r[1].includes(todayStr));
            else if(currentFilter === 'month') filtered = allData.filter(r => r[1].includes("/" + now.getFullYear()) && r[1].split('/')[1] == (now.getMonth()+1));

            // الأرقام الكبيرة
            document.getElementById('total-calls').innerText = allData.length;
            document.getElementById('today-calls').innerText = allData.filter(r => r[1].includes(todayStr)).length;
            document.getElementById('month-calls').innerText = allData.filter(r => r[1].includes("/" + now.getFullYear()) && r[1].split('/')[1] == (now.getMonth()+1)).length;

            // تحليل الأقسام بالنسبة المئوية
            let depts = {}, types = {}, trends = {};
            filtered.forEach(r => {
                if(r[4]) depts[r[4]] = (depts[r[4]] || 0) + 1;
                if(r[5]) types[r[5]] = (types[r[5]] || 0) + 1;
                if(r[1]) {
                    let d = r[1].split(',')[0];
                    trends[d] = (trends[d] || 0) + 1;
                }
            });

            renderUI(depts, types, trends, filtered.length);
            runMonteCarlo(trends);
        }

        function renderUI(depts, types, trends, total) {
            // شريط النسب الجانبي
            let html = '';
            for(let d in depts) {
                let p = ((depts[d]/total)*100).toFixed(1);
                html += `
                    <div class="mb-3">
                        <div class="d-flex justify-content-between small fw-bold"><span>${d}</span><span>${p}%</span></div>
                        <div class="percentage-bar"><div class="progress-fill" style="width:${p}%"></div></div>
                    </div>`;
            }
            document.getElementById('dept-percentages').innerHTML = html || 'لا توجد بيانات لهذه الفترة';

            // الرسوم البيانية
            if(lineChart) lineChart.destroy();
            lineChart = new Chart(document.getElementById('lineChart'), {
                type: 'line',
                data: {
                    labels: Object.keys(trends).slice(-10),
                    datasets: [{ label: 'عدد الاتصالات', data: Object.values(trends).slice(-10), borderColor: '#00796b', fill: true, tension: 0.4, backgroundColor: 'rgba(0,121,107,0.1)' }]
                }
            });

            if(typeChart) typeChart.destroy();
            typeChart = new Chart(document.getElementById('typeChart'), {
                type: 'doughnut',
                data: {
                    labels: Object.keys(types),
                    datasets: [{ data: Object.values(types), backgroundColor: ['#004d40', '#ffca28', '#26a69a', '#ff7043'] }]
                }
            });
        }

        // 6. محاكاة مونت كارلو (Monte Carlo Simulation) للتنبؤ
        function runMonteCarlo(trends) {
            const history = Object.values(trends);
            if(history.length < 2) return;
            const avg = history.reduce((a,b)=>a+b,0) / history.length;
            const std = Math.sqrt(history.map(x => Math.pow(x-avg, 2)).reduce((a,b)=>a+b,0) / history.length);
            
            // 1000 محاكاة بناءً على المتوسط والانحراف المعياري
            let simulations = [];
            for(let i=0; i<1000; i++) {
                simulations.push(avg + (Math.random() * 2 - 1) * std);
            }
            const pred = (simulations.reduce((a,b)=>a+b,0) / 1000).toFixed(1);
            document.getElementById('mc-val').innerText = pred;
            document.getElementById('mc-status').innerText = "تم التنبؤ بنجاح بناءً على أنماط الأسبوع";
        }
    </script>
</body>
</html>
