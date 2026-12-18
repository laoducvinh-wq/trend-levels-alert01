
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#101827">
<title>Trend Levels Alert</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101827;color:white;
 font-family:Arial,sans-serif;padding:18px
}
h2{margin-top:5px;color:#55d69e}
.card{
 background:#1e293b;padding:18px;
 border-radius:14px;margin:14px 0
}
.label{color:#9ca3af;font-size:13px}
.value{font-size:25px;font-weight:bold;margin:8px 0}
.green{color:#22c55e}
.red{color:#fb7185}
button{
 border:0;border-radius:10px;padding:14px;
 background:#16a34a;color:white;font-size:16px;
 width:100%;margin-top:10px
}
#history{font-size:13px;line-height:1.8}
</style>
</head>
<body>

<h2>TREND LEVELS ALERT</h2>
<div class="label">BINANCE FUTURES · BTWUSDT · 1 PHÚT</div>

<div class="card">
 <div class="label">TRẠNG THÁI GIÁM SÁT</div>
 <div id="status" class="value">ĐANG KẾT NỐI...</div>
 <div class="label" id="last">Chưa có dữ liệu</div>
</div>

<div class="card">
 <div class="label">UPPER LEVEL (h1)</div>
 <div id="upper" class="value green">Đang tính...</div>
 <div class="label">Theo dõi thay đổi tức thời</div>
</div>

<div class="card">
 <div class="label">LOWER LEVEL (l1)</div>
 <div id="lower" class="value red">Đang tính...</div>
 <div class="label">Theo dõi thay đổi tức thời</div>
</div>

<div class="card">
 <div class="label">LỊCH SỬ THAY ĐỔI</div>
 <div id="history">Chưa có sự kiện</div>
</div>

<button onclick="startMonitor()">BẮT ĐẦU GIÁM SÁT</button>
<button onclick="stopMonitor()" style="background:#475569">
 DỪNG GIÁM SÁT
</button>
<button onclick="enableSound()" style="background:#2563eb">
 BẬT ÂM THANH
</button>

<script>
const SYMBOL = "BTWUSDT";
const API = "https://fapi.binance.com/fapi/v1/klines";
const LENGTH = 30;

let timer = null;
let previousH = null;
let previousL = null;
let soundEnabled = false;
let audioContext = null;
let running = false;

function notifySound(){
 if(!soundEnabled || !audioContext) return;
 const oscillator = audioContext.createOscillator();
 const gain = audioContext.createGain();
 oscillator.connect(gain);
 gain.connect(audioContext.destination);
 oscillator.frequency.value = 880;
 gain.gain.value = 0.15;
 oscillator.start();
 oscillator.stop(audioContext.currentTime + 0.3);
}

function vibrate(){
 if(navigator.vibrate) navigator.vibrate([300,150,300]);
}

function eventLog(message){
 const box = document.getElementById("history");
 const time = new Date().toLocaleTimeString("vi-VN");
 if(box.innerText === "Chưa có sự kiện") box.innerHTML = "";
 box.innerHTML =
 `<div>${time} - ${message}</div>` + box.innerHTML;
}

function changed(oldValue,newValue){
 return oldValue !== null &&
        newValue !== null &&
        Math.abs(oldValue-newValue) > 1e-10;
}

// Tái tạo logic Trend Levels trên dữ liệu nến.
// Dữ liệu nến đang chạy được cập nhật theo từng lần kiểm tra.
function calculateLevels(data){
 let trend = null;
 let bars = 0;
 let h1 = null;
 let l1 = null;

 for(let i=0;i<data.length;i++){
   const start = Math.max(0,i-LENGTH+1);
   const window = data.slice(start,i+1);
   const high = data[i].high;
   const low = data[i].low;

   const highest = Math.max(...window.map(x=>x.high));
   const lowest = Math.min(...window.map(x=>x.low));

   const oldTrend = trend;

   if(highest === high) trend = true;
   if(lowest === low) trend = false;

   if(trend === true || trend === false) bars++;

   if(oldTrend !== null && trend !== oldTrend){
     bars = 1;
   }

   if(bars > 1){
     const range = data.slice(Math.max(0,i-bars+1),i+1);
     h1 = Math.max(...range.map(x=>x.high));
     l1 = Math.min(...range.map(x=>x.low));
   }else{
     h1 = null;
     l1 = null;
   }
 }
 return {h1,l1,trend};
}

async function checkData(){
 try{
   const url = `${API}?symbol=${SYMBOL}&interval=1m&limit=200`;
   const response = await fetch(url);
   if(!response.ok) throw new Error("Binance API error");

   const raw = await response.json();
   const candles = raw.map(k=>({
     time:k[0],
     high:Number(k[2]),
     low:Number(k[3]),
     close:Number(k[4])
   }));

   const result = calculateLevels(candles);

   document.getElementById("status").innerText="ĐANG GIÁM SÁT";
   document.getElementById("status").className="value green";
   document.getElementById("last").innerText=
     "Cập nhật: "+new Date().toLocaleTimeString("vi-VN");

   if(result.h1 !== null){
     document.getElementById("upper").innerText=result.h1;
     document.getElementById("lower").innerText=result.l1;

     if(changed(previousH,result.h1)){
       eventLog("UPPER LEVEL: "+result.h1);
       notifySound();
       vibrate();
     }

     if(changed(previousL,result.l1)){
       eventLog("LOWER LEVEL: "+result.l1);
       notifySound();
       vibrate();
     }

     previousH=result.h1;
     previousL=result.l1;
   }
 }catch(error){
   document.getElementById("status").innerText="MẤT KẾT NỐI";
   document.getElementById("last").innerText=error.message;
 }
}

function startMonitor(){
 if(running) return;
 running=true;
 checkData();
 timer=setInterval(checkData,1000);
}

function stopMonitor(){
 running=false;
 if(timer) clearInterval(timer);
 timer=null;
 document.getElementById("status").innerText="ĐÃ DỪNG";
}

async function enableSound(){
 try{
   const AudioContextClass =
     window.AudioContext || window.webkitAudioContext;
   audioContext=new AudioContextClass();
   await audioContext.resume();
   soundEnabled=true;
   notifySound();
   alert("Đã bật âm thanh!");
 }catch(e){
   alert("Không bật được âm thanh trên trình duyệt.");
 }
}
</script>
</body>
</html>
