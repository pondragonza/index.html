<!DOCTYPE html>
<html>
<head>
  <base target="_top">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <!-- LIBRARIES -->
  <script src="https://unpkg.com/html5-qrcode@2.3.8"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      margin: 0;
      padding: 15px;
      background: #f5f7fa;
    }

    h2, h3 { margin-top: 10px; }

    button {
      padding: 12px;
      margin: 6px;
      font-size: 16px;
      border-radius: 8px;
      border: none;
      background: #1976d2;
      color: white;
      cursor: pointer;
    }

    button:hover { opacity: 0.9; }

    #reader {
      width: 320px;
      margin: auto;
    }

    .hidden { display: none; }

    input {
      padding: 8px;
      font-size: 16px;
      margin: 8px;
    }

    #result {
      margin-top: 15px;
      font-weight: bold;
      min-height: 30px;
    }
  </style>
</head>

<body>

<h2 id="mainTitle">ระบบสแกนเข้างาน</h2>

<button onclick="showAdminLogin()">📊 Report (Admin)</button>

<div id="siteSelect">
  <p>เลือกไซต์งาน</p>
  <button onclick="start('TOYOTA BP')">TOYOTA BP</button>
  <button onclick="start('TOYOTA GW')">TOYOTA GW</button>
  <button onclick="start('TOYOTA SR')">TOYOTA SR</button>
  <button onclick="start('ISUZU SR')">ISUZU SR</button>
  <button onclick="start('ISUZU GW')">ISUZU GW</button>
</div>

<div id="scanner" class="hidden">
  <h3 id="siteTitle"></h3>
  <div id="reader"></div>
  <button onclick="switchCamera()">🔄 สลับกล้อง</button>
  <button onclick="backHome()">⬅ กลับหน้าเลือกไซต์</button>
  <div id="result"></div>
</div>

<div id="adminLogin" class="hidden">
  <h3>เข้าสู่ระบบ Admin</h3>
  <input type="password" id="adminPass" placeholder="กรอกรหัสผ่าน">
  <br>
  <button onclick="loginAdmin()">เข้าสู่ระบบ</button>
  <button onclick="backHome()">⬅ กลับหน้าแรก</button>
</div>

<div id="reportSection" class="hidden">
  <h3>📊 รายงานสรุป</h3>
  <button onclick="loadReport('week')">รายสัปดาห์</button>
  <button onclick="loadReport('month')">รายเดือน</button>
  <button onclick="loadReport('year')">รายปี</button>
  <br><br>
  <canvas id="myChart" width="350"></canvas>
  <br>
  <button onclick="logoutAdmin()">🚪 ออกจากระบบ</button>
</div>

<audio id="beep" src="https://actions.google.com/sounds/v1/cartoon/clang_and_wobble.ogg"></audio>

<script>

/* ================= CONFIG ================= */
let CURRENT_SITE = "";
let html5QrCode = null;
let cameraDevices = [];
let currentCameraIndex = 0;
let isProcessing = false;
let lastScan = "";
const scanCooldown = 2000;
let chartInstance = null;

/* ================= INIT CHECK ================= */
document.addEventListener("DOMContentLoaded", () => {
  if (location.protocol !== "https:") {
    alert("❌ ต้องเปิดผ่าน HTTPS เท่านั้น");
  }
});

/* ================= UI ================= */
function hideAll() {
  ["siteSelect","scanner","adminLogin","reportSection"]
    .forEach(id => document.getElementById(id).classList.add("hidden"));
}

function backHome() {
  stopScanner();
  hideAll();
  document.getElementById("mainTitle").innerText = "ระบบสแกนเข้างาน";
  document.getElementById("siteSelect").classList.remove("hidden");
}

function showAdminLogin() {
  stopScanner();
  hideAll();
  document.getElementById("adminLogin").classList.remove("hidden");
}

/* ================= SCANNER ================= */
function start(site) {
  CURRENT_SITE = site;
  hideAll();
  document.getElementById("scanner").classList.remove("hidden");

  document.getElementById("mainTitle").innerText =
    "ระบบสแกนเข้างาน - " + site;

  document.getElementById("siteTitle").innerText =
    "กำลังสแกนที่ไซต์: " + site;

  startScanner();
}

/* 🔥 FIX กล้องเปิดไม่ได้ */
async function startScanner() {

  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: "environment" }
    });

    stream.getTracks().forEach(track => track.stop());

  } catch (err) {
    console.error(err);
    showResult("❌ กรุณาอนุญาตสิทธิ์กล้อง", "red");
    return;
  }

  html5QrCode = new Html5Qrcode("reader");

  Html5Qrcode.getCameras()
    .then(devices => {

      if (!devices.length) {
        showResult("❌ ไม่พบกล้อง", "red");
        return;
      }

      cameraDevices = devices;
      currentCameraIndex = 0;

      startCamera(devices[0].id);

    })
    .catch(err => {
      console.error(err);
      showResult("❌ เปิดกล้องไม่สำเร็จ", "red");
    });
}

function startCamera(cameraId) {
  html5QrCode.start(
    cameraId,
    { fps: 10, qrbox: 250 },
    onScanSuccess
  ).catch(err => {
    console.error(err);
    showResult("❌ เปิดกล้องไม่สำเร็จ", "red");
  });
}

function stopScanner() {
  if (html5QrCode) {
    html5QrCode.stop().catch(()=>{});
    html5QrCode = null;
  }
}

function switchCamera() {
  if (!cameraDevices.length) return;

  html5QrCode.stop().then(() => {
    currentCameraIndex =
      (currentCameraIndex + 1) % cameraDevices.length;
    startCamera(cameraDevices[currentCameraIndex].id);
  });
}

function onScanSuccess(decodedText) {

  const empId = decodedText.trim().toUpperCase();

  if (isProcessing || empId === lastScan) return;

  isProcessing = true;
  lastScan = empId;

  google.script.run
    .withSuccessHandler(handleResponse)
    .withFailureHandler(err => {
      console.error(err);
      showResult("❌ ระบบผิดพลาด", "red");
      resetScan();
    })
    .processScan(empId, CURRENT_SITE);
}

function handleResponse(data) {

  if (data.status === "success") {
    showResult("✅ ผ่าน: " + data.name, "green");
    document.getElementById("beep").play();
  }
  else if (data.status === "duplicate") {
    showResult("⚠️ ซ้ำแล้ว: " + data.name, "orange");
  }
  else {
    showResult("❌ ไม่พบพนักงาน", "red");
  }

  resetScan();
}

function resetScan() {
  setTimeout(() => {
    isProcessing = false;
    lastScan = "";
  }, scanCooldown);
}

function showResult(text, color) {
  const el = document.getElementById("result");
  el.style.color = color;
  el.innerText = text;
}

/* ================= ADMIN ================= */
function loginAdmin() {

  const pass = document.getElementById("adminPass").value;

  google.script.run
    .withSuccessHandler(res => {
      if (res) {
        hideAll();
        document.getElementById("reportSection")
          .classList.remove("hidden");
      } else {
        alert("รหัสผ่านไม่ถูกต้อง");
      }
    })
    .checkAdmin(pass);
}

function logoutAdmin() {
  backHome();
}

/* ================= REPORT ================= */
function loadReport(type) {

  google.script.run.withSuccessHandler(data => {

    const ctx = document
      .getElementById("myChart")
      .getContext("2d");

    if (chartInstance) chartInstance.destroy();

    chartInstance = new Chart(ctx, {
      type: "bar",
      data: {
        labels: Object.keys(data),
        datasets: [{
          label: "จำนวนพนักงานเข้า",
          data: Object.values(data)
        }]
      }
    });

  }).getReport(type);
}

</script>
</body>
</html>
