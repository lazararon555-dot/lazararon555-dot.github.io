<!DOCTYPE html>
<html lang="hu">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Vexezz — Free Tweaks</title>
  <style>
    :root {
      --bg: #080405;
      --card: #14070a;
      --card-hover: #1e0a0f;
      --red: #ff1e38;
      --red-dark: #9e0b1c;
      --text: #fff5f6;
      --muted: #b8989d;
      --border: rgba(255, 30, 56, 0.28);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      background: radial-gradient(circle at top, #2a060c 0%, var(--bg) 62%);
      color: var(--text);
      font-family: Inter, system-ui, -apple-system, sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 36px 18px;
    }
    .wrap {
      width: 100%;
      max-width: 820px;
      text-align: center;
    }
    .brand {
      font-size: clamp(2.8rem, 9vw, 4.6rem);
      font-weight: 900;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--red);
      text-shadow: 0 0 28px rgba(255, 30, 56, 0.45);
      margin-bottom: 8px;
    }
    .sub {
      color: var(--muted);
      font-size: 0.98rem;
      margin-bottom: 32px;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 18px;
      margin-bottom: 24px;
    }
    .box {
      background: var(--card);
      border: 2px solid var(--border);
      border-radius: 16px;
      padding: 30px 22px;
      cursor: pointer;
      transition: 0.18s ease;
      text-align: left;
      color: var(--text);
    }
    .box:hover {
      background: var(--card-hover);
      transform: translateY(-3px);
      border-color: rgba(255, 30, 56, 0.65);
    }
    .box.active {
      border-color: var(--red);
      background: linear-gradient(180deg, rgba(255, 30, 56, 0.18), var(--card));
      box-shadow: 0 0 24px rgba(255, 30, 56, 0.28);
    }
    .top-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      gap: 8px;
    }
    .badge {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--red);
      font-weight: 700;
    }
    .tag {
      font-size: 0.85rem;
      font-weight: 800;
      color: var(--text);
      background: rgba(255, 30, 56, 0.16);
      border: 1px solid rgba(255, 30, 56, 0.45);
      padding: 4px 10px;
      border-radius: 999px;
    }
    .box h2 {
      font-size: 1.55rem;
      margin-bottom: 8px;
    }
    .box p {
      color: var(--muted);
      font-size: 0.92rem;
      line-height: 1.5;
    }
    .panel {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px 22px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
    }
    .selected-text {
      text-align: left;
      font-size: 0.95rem;
    }
    .selected-text strong {
      color: var(--red);
    }
    .btn {
      padding: 13px 24px;
      border-radius: 10px;
      font-weight: 800;
      font-size: 0.95rem;
      border: 1px solid var(--red);
      background: var(--red);
      color: #fff;
      cursor: pointer;
    }
    .btn:hover {
      background: var(--red-dark);
    }
    .note {
      margin-top: 14px;
      font-size: 0.84rem;
      color: var(--muted);
    }
    @media (max-width: 600px) {
      .grid { grid-template-columns: 1fr; }
      .panel { flex-direction: column; align-items: stretch; }
      .btn { text-align: center; }
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="brand">Vexezz</div>
    <p class="sub">Ingyenes tweak csomagok — kattints egy kockára, majd töltsd le</p>

    <div class="grid">
      <button class="box active" type="button" data-pack="Zero Ping" data-mode="net">
        <div class="top-row">
          <span class="badge">Network</span>
          <span class="tag">FREE</span>
        </div>
        <h2>Zero Ping</h2>
        <p>Fortnite EU ping teszt, DNS ürítés, hálózati reset és alap optimalizálás.</p>
      </button>

      <button class="box" type="button" data-pack="FPS Boost" data-mode="all">
        <div class="top-row">
          <span class="badge">Performance</span>
          <span class="tag">FREE</span>
        </div>
        <h2>FPS Boost</h2>
        <p>Teljes csomag: ping teszt, temp fájlok törlése, High Performance és visszaállítás.</p>
      </button>
    </div>

    <div class="panel">
      <div class="selected-text">
        Kiválasztva: <strong id="chosenName">Zero Ping</strong> — <span>FREE (.bat)</span>
      </div>
      <button id="downloadBtn" class="btn" type="button">Letöltés</button>
    </div>

    <p class="note">Futtatás után: jobb klikk a .bat fájlra → Futtatás rendszergazdaként.</p>
  </div>

  <script>
    const boxes = document.querySelectorAll('.box');
    const chosenName = document.getElementById('chosenName');
    const downloadBtn = document.getElementById('downloadBtn');

    let selectedPack = 'Zero Ping';
    let selectedMode = 'net';

    const batCode = `@echo off
title Vexezz Tweak v1.0
color 0C
chcp 65001 >nul

:menu
cls
echo ============================================
echo              VEXEZZ TWEAK v1.0
echo ============================================
echo.
echo   [1] Fortnite EU Ping teszt
echo   [2] Halozat optimalizalas (DNS flush)
echo   [3] Temp fajlok torlese (FPS / hely)
echo   [4] High Performance energiagazdalkodas
echo   [5] Minden optimalizalas futtatasa (2+3+4)
echo   [6] Visszaallitas (Balanced energia)
echo   [0] Kilepes
echo.
set /p choice="Valassz egy szamot: "

if "%choice%"=="1" goto pingtest
if "%choice%"=="2" goto netopt
if "%choice%"=="3" goto tempclean
if "%choice%"=="4" goto poweropt
if "%choice%"=="5" goto allopt
if "%choice%"=="6" goto revert
if "%choice%"=="0" exit
goto menu

:pingtest
cls
echo [Vexezz] Fortnite / AWS EU (Frankfurt) ping merese...
ping -n 4 3.64.0.1
echo.
echo --- Cloudflare (1.1.1.1) ---
ping -n 4 1.1.1.1
echo.
echo --- Google (8.8.8.8) ---
ping -n 4 8.8.8.8
echo.
pause
goto menu

:netopt
cls
echo [Vexezz] Halozati gyorsitotar uritese...
ipconfig /flushdns
netsh int ip reset >nul
netsh winsock reset >nul
echo Kesz! Inditsd ujra a gepet a teljes hatashoz.
pause
goto menu

:tempclean
cls
echo [Vexezz] Ideiglenes fajlok torlese...
del /q /f /s "%TEMP%\\*" >nul 2>&1
del /q /f /s "C:\\Windows\\Temp\\*" >nul 2>&1
echo Kesz!
pause
goto menu

:poweropt
cls
echo [Vexezz] High Performance energiaterv aktivalasa...
powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c >nul 2>&1
echo Kesz!
pause
goto menu

:allopt
cls
echo [Vexezz] Minden optimalizalas futtatasa...
ipconfig /flushdns >nul
netsh int ip reset >nul
netsh winsock reset >nul
del /q /f /s "%TEMP%\\*" >nul 2>&1
del /q /f /s "C:\\Windows\\Temp\\*" >nul 2>&1
powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c >nul 2>&1
echo Minden kesz!
pause
goto menu

:revert
cls
echo [Vexezz] Balanced energiaterv visszaallitasa...
powercfg -setactive 381b4222-f694-41f0-9685-ff5bb260df2e >nul 2>&1
echo Kesz!
pause
goto menu
`;

    boxes.forEach((box) => {
      box.addEventListener('click', () => {
        boxes.forEach((b) => b.classList.remove('active'));
        box.classList.add('active');
        selectedPack = box.dataset.pack;
        selectedMode = box.dataset.mode;
        chosenName.textContent = selectedPack;
      });
    });

    downloadBtn.addEventListener('click', () => {
      const fileName = selectedMode === 'all' ? 'vexezz_fps_boost.bat' : 'vexezz_zero_ping.bat';
      const blob = new Blob([batCode], { type: 'text/bat;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = fileName;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);
    });
  </script>
</body>
</html>
