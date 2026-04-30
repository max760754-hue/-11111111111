<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Energy Management Dashboard</title>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    direction: rtl;
    background: #0b1220;
    color: white;
}

/* Sidebar */
.sidebar {
    position: fixed;
    width: 230px;
    height: 100%;
    background: #111827;
    padding: 20px;
}

.sidebar h2 {
    color: #38bdf8;
    margin-bottom: 20px;
}

.sidebar button {
    width: 100%;
    margin: 8px 0;
    padding: 10px;
    border: none;
    border-radius: 8px;
    background: #1f2937;
    color: white;
    cursor: pointer;
}

.sidebar button:hover {
    background: #38bdf8;
    color: black;
}

/* Main */
.main {
    margin-right: 250px;
    padding: 20px;
}

/* Header */
.header {
    background: linear-gradient(90deg, #0ea5e9, #8b5cf6);
    padding: 20px;
    border-radius: 14px;
    margin-bottom: 20px;
}

/* Cards */
.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
}

.card {
    flex: 1;
    min-width: 200px;
    background: #1f2937;
    padding: 18px;
    border-radius: 12px;
    border-left: 4px solid #38bdf8;
    box-shadow: 0 4px 12px rgba(0,0,0,0.3);
}

/* Charts */
.chart-box {
    background: #1f2937;
    padding: 15px;
    margin-top: 20px;
    border-radius: 12px;
}

/* Section */
.section {
    display: none;
}

.active {
    display: block;
}
</style>
</head>

<body>

<!-- Sidebar -->
<div class="sidebar">
    <h2>⚡ Energy BI</h2>
    <button onclick="show('dashboard')">Dashboard</button>
</div>

<!-- Main -->
<div class="main">

<div class="header">
    <h2>جامعة قنا - كلية الآداب</h2>
    <p>نظام إدارة ومراقبة الطاقة - Dashboard احترافي</p>
</div>

<!-- DASHBOARD -->
<div id="dashboard" class="section active">

    <!-- KPIs -->
    <div class="cards">
        <div class="card">⚡ إجمالي الطاقة<br><b>34.75 kWh</b></div>
        <div class="card">👣 عدد الخطوات<br><b>118,650</b></div>
        <div class="card">📊 متوسط الطاقة<br><b>0.293 Wh</b></div>
        <div class="card">🔥 أعلى إنتاج<br><b>8.6 kWh</b></div>
    </div>

    <!-- Charts -->
    <div class="chart-box">
        <h3>📊 توزيع الطاقة حسب المناطق</h3>
        <canvas id="barChart"></canvas>
    </div>

    <div class="chart-box">
        <h3>📈 تحليل نسبة الإنتاج</h3>
        <canvas id="pieChart"></canvas>
    </div>

</div>

</div>

<script>

function show(id){
    document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
    document.getElementById(id).classList.add('active');
}

/* Bar Chart */
new Chart(document.getElementById('barChart'), {
    type: 'bar',
    data: {
        labels: ['الوسطى','الشمال','الجنوب','الشرق','الغرب'],
        datasets: [{
            label: 'kWh',
            data: [8.6, 7.3, 6.1, 5.4, 7.2],
            backgroundColor: ['#38bdf8','#a78bfa','#34d399','#facc15','#f87171']
        }]
    },
    options: {
        plugins: {
            legend: { display: false }
        }
    }
});

/* Pie Chart */
new Chart(document.getElementById('pieChart'), {
    type: 'pie',
    data: {
        labels: ['عالي','متوسط','منخفض'],
        datasets: [{
            data: [45, 35, 20],
            backgroundColor: ['#ef4444','#facc15','#22c55e']
        }]
    }
});

</script>

</body>
</html>
