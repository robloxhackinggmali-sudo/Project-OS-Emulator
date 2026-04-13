[[--This is first version--]]

<!DOCTYPE html>
<html>
<head>
  <title>OrainOS 6 FIX</title>

  <style>
    body {
      margin: 0;
      background: black;
      font-family: sans-serif;
    }

    .screen {
      width: 390px;
      height: 820px;
      margin: 20px auto;
      border-radius: 35px;
      overflow: hidden;
      position: relative;
      background: linear-gradient(180deg,#0f2027,#203a43,#2c5364);
    }

    /* STATUS */
    .statusbar {
      height: 35px;
      color: white;
      display: flex;
      justify-content: space-between;
      padding: 5px 12px;
      font-size: 13px;
    }

    .right img {
      width: 16px;
    }

    /* APPS */
    .apps {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 20px;
      padding: 25px;
    }

    .app {
      text-align: center;
      color: white;
      font-size: 12px;
    }

    .icon {
      width: 65px;
      height: 65px;
      margin: auto;
      border-radius: 20px;
      overflow: hidden;
      backdrop-filter: blur(10px);
      background: rgba(255,255,255,0.1);
    }

    .icon img {
      width: 100%;
    }

    /* DOCK */
    .dock {
      position: absolute;
      bottom: 40px;
      left: 15px;
      right: 15px;
      height: 75px;
      border-radius: 25px;
      backdrop-filter: blur(20px);
      background: rgba(255,255,255,0.1);
      display: flex;
      justify-content: space-around;
      align-items: center;
    }

    /* APP WINDOW */
    .appWindow {
      position: absolute;
      width: 100%;
      height: 100%;
      top: 100%;
      background: black;
      color: white;
      transition: 0.4s cubic-bezier(0.2,1,0.3,1);
      z-index: 10;
    }

    .appWindow.active {
      top: 0;
    }

    .header {
      padding: 15px;
      font-weight: bold;
    }

    iframe {
      width: 100%;
      height: 90%;
      border: none;
    }

    /* SETTINGS */
    .item {
      padding: 15px;
      border-bottom: 1px solid rgba(255,255,255,0.1);
      display: flex;
      gap: 10px;
      align-items: center;
    }

    .item img {
      width: 25px;
    }

    /* GESTURE BAR (FIX) */
    .nav {
      position: absolute;
      bottom: 8px;
      width: 100%;
      display: flex;
      justify-content: center;
      z-index: 999999;
    }

    .gesture {
      width: 140px;
      height: 6px;
      background: white;
      border-radius: 10px;
      opacity: 0.9;
      box-shadow: 0 0 10px white;
    }

  </style>
</head>

<body>

<div class="screen">

  <!-- STATUS -->
  <div class="statusbar">
    <div>OrainOS 6</div>
    <div class="right">
      <img src="https://cdn-icons-png.flaticon.com/512/565/565350.png">
      <img src="https://cdn-icons-png.flaticon.com/512/3103/3103446.png">
      <span id="time">12:00</span>
    </div>
  </div>

  <!-- APPS -->
  <div class="apps">
    <div class="app" onclick="openApp('browser')">
      <div class="icon">
        <img src="https://cdn-icons-png.flaticon.com/512/300/300221.png">
      </div>
      Browser
    </div>

    <div class="app" onclick="openApp('settings')">
      <div class="icon">
        <img src="https://cdn-icons-png.flaticon.com/512/2099/2099058.png">
      </div>
      Settings
    </div>
  </div>

  <!-- DOCK -->
  <div class="dock">
    <img class="icon" src="https://cdn-icons-png.flaticon.com/512/724/724664.png">
    <img class="icon" src="https://cdn-icons-png.flaticon.com/512/2462/2462719.png">
    <img class="icon" src="https://cdn-icons-png.flaticon.com/512/747/747376.png">
    <img class="icon" src="https://cdn-icons-png.flaticon.com/512/716/716784.png">
  </div>

  <!-- BROWSER -->
  <div id="browser" class="appWindow">
    <div class="header">Browser</div>
    <iframe src="https://example.com"></iframe>
  </div>

  <!-- SETTINGS -->
  <div id="settings" class="appWindow">
    <div class="header">Settings</div>

    <div class="item">
      <img src="https://cdn-icons-png.flaticon.com/512/1828/1828884.png">
      Animasi OS
    </div>

    <div class="item">
      <img src="https://cdn-icons-png.flaticon.com/512/1048/1048953.png">
      Device Info
    </div>

    <div class="item">
      <img src="https://cdn-icons-png.flaticon.com/512/1827/1827933.png">
      System Update
    </div>
  </div>

  <!-- GESTURE BAR (SELALU ADA) -->
  <div class="nav">
    <div class="gesture" id="gestureBar"></div>
  </div>

</div>

<script>

let currentApp = null;
let startY = 0;

function openApp(id){
  currentApp = document.getElementById(id);
  currentApp.classList.add("active");
}

// GESTURE REAL
let bar = document.getElementById("gestureBar");

bar.addEventListener("touchstart", e=>{
  startY = e.touches[0].clientY;
});

bar.addEventListener("touchend", e=>{
  let diff = startY - e.changedTouches[0].clientY;

  if(diff > 100 && currentApp){
    currentApp.classList.remove("active");
    currentApp = null;
  }
});

// JAM
setInterval(()=>{
  let d = new Date();
  document.getElementById("time").innerText =
    d.getHours()+":"+String(d.getMinutes()).padStart(2,'0');
},1000);

</script>

</body>
</html>
