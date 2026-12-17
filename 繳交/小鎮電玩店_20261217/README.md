---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://orangecat0908-oss.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://orangecat0908-oss.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/orangecat0908-oss/20261217
📝 **HackMD 筆記**：https://hackmd.io/@HKY/Bkgh0WZ-Xe
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 15:04:35

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂，多邊形與橢圓形屋頂，可愛的造型的樹，路燈）、8 棵樹；電玩店是淺藍色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹暖黃字）；主角用圓形身體、球形頭、圓柱手腳組成，戴咖啡色帽子；遊戲在 game/index.html，數學題目在math/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>小鎮電玩店 — 3D 小鎮與 p5.js 闖關</title>

  <!-- 因為放在 math/ 資料夾內，用 ../ 回到上一層找本機 lib/three.module.js（不用 CDN） -->
  <script type="importmap">
    {
      "imports": {
        "three": "../lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 基礎重置與全螢幕設定 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #111827;
      font-family: "Microsoft JhengHei", "PingFang TC", "Noto Sans TC", sans-serif;
    }

    /* 3D 畫布全螢幕 */
    #scene-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    /* 提示文字（桌機：畫面下方中央；手機：改放畫面上方） */
    #prompt-banner {
      position: fixed;
      left: 50%;
      bottom: 28px;
      transform: translateX(-50%);
      z-index: 20;
      background: rgba(15, 23, 42, 0.85);
      color: #fef08a;
      border: 2px solid rgba(250, 204, 21, 0.65);
      border-radius: 999px;
      padding: 10px 22px;
      font-size: 16px;
      font-weight: 700;
      letter-spacing: 0.5px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.2s ease, transform 0.2s ease;
      white-space: nowrap;
    }

    #prompt-banner.visible {
      opacity: 1;
    }

    /* 過關橫幅（畫面上方中央） */
    #clear-banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(-20px);
      z-index: 30;
      background: linear-gradient(135deg, rgba(16, 185, 129, 0.95), rgba(5, 150, 105, 0.95));
      color: #ffffff;
      border: 2px solid #a7f3d0;
      border-radius: 16px;
      padding: 12px 28px;
      font-size: 20px;
      font-weight: 800;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.3s ease, transform 0.3s ease;
      text-align: center;
      white-space: nowrap;
    }

    #clear-banner.visible {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* 進門黑幕轉場效果 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      z-index: 40;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.45s ease;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* p5.js 遊戲全螢幕 iframe */
    #game-iframe {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      z-index: 50;
      display: none;
      background: #000000;
    }

    #game-iframe.active {
      display: block;
    }

    /* 手機 / 觸控控制按鈕群組（預設隱藏，觸控裝置或窄螢幕手機模式顯示） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 25;
      pointer-events: none;
    }

    .dpad-area {
      position: fixed;
      left: 20px;
      bottom: 20px;
      width: 168px;
      height: 168px;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
      pointer-events: auto;
      touch-action: none;
    }

    .pad-btn {
      background: rgba(15, 23, 42, 0.72);
      color: #f8fafc;
      border: 2px solid rgba(148, 163, 184, 0.65);
      border-radius: 12px;
      font-size: 20px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.35);
      touch-action: none;
    }

    .pad-btn:active,
    .pad-btn.pressed {
      background: rgba(56, 189, 248, 0.85);
      color: #0f172a;
      transform: scale(0.95);
    }

    .btn-up    { grid-column: 2; grid-row: 1; }
    .btn-left  { grid-column: 1; grid-row: 2; }
    .btn-right { grid-column: 3; grid-row: 2; }
    .btn-down  { grid-column: 2; grid-row: 3; }

    /* 右下角圓形「E」開門按鈕 */
    #btn-action-e {
      position: fixed;
      right: 24px;
      bottom: 32px;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      background: rgba(245, 158, 11, 0.88);
      color: #0f172a;
      border: 3px solid #fef08a;
      font-size: 28px;
      font-weight: 900;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.45);
      pointer-events: auto;
      touch-action: none;
    }

    #btn-action-e:active,
    #btn-action-e.pressed {
      background: rgba(250, 204, 21, 1);
      transform: scale(0.94);
    }

    /* 手機模式或觸控螢幕版面調整 */
    @media (hover: none) and (pointer: coarse), (max-width: 820px) {
      #mobile-controls {
        display: block;
      }

      /* 手機模式將提示文字改放畫面上方 */
      #prompt-banner {
        bottom: auto;
        top: 18px;
        font-size: 15px;
        padding: 8px 18px;
      }

      #clear-banner {
        top: 64px;
        font-size: 17px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 場景容器 -->
  <div id="scene-container"></div>

  <!-- 提示文字橫幅 -->
  <div id="prompt-banner">按 E 開門</div>

  <!-- 闖關完成橫幅 -->
  <div id="clear-banner">闖關完成！得分 0 / 3</div>

  <!-- 進門轉場黑幕 -->
  <div id="fade-overlay"></div>

  <!-- p5.js 遊戲全螢幕 iframe -->
  <iframe id="game-iframe" title="p5.js 角色闖關測驗"></iframe>

  <!-- 手機虛擬方向鍵與圓形 E 按鈕 -->
  <div id="mobile-controls" aria-label="手機控制按鈕">
    <div class="dpad-area">
      <button type="button" class="pad-btn btn-up" data-dir="up" aria-label="向上">↑</button>
      <button type="button" class="pad-btn btn-left" data-dir="left" aria-label="向左">←</button>
      <button type="button" class="pad-btn btn-right" data-dir="right" aria-label="向右">→</button>
      <button type="button" class="pad-btn btn-down" data-dir="down" aria-label="向下">↓</button>
    </div>
    <button type="button" id="btn-action-e" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // ==========================================
    // 1. 基本參數與狀態管理
    // ==========================================
    const TOWN_HALF_SIZE = 20; // 40 x 40 草地範圍為 [-20, 20]
    const PLAYER_RADIUS = 0.55; // 主角碰撞半徑
    const WALK_SPEED = 6.5; // 每秒移動公尺數
    const RUN_OUT_SPEED = 7.5; // 破關後從門口跑出來的速度

    const gameState = {
      mode: 'free', // 'free' | 'entering' | 'playing' | 'exiting'
      doorAngle: 0, // 0 為關門，正值為繞門軸轉開角度
      doorTargetAngle: 0,
      enterTimer: 0,
      exitPhase: 'none', // 'none' | 'run_out' | 'celebrate'
      exitTimer: 0,
      jumpVel: 0,
      jumpY: 0,
      walkCycle: 0,
      bannerTimer: 0
    };

    const inputState = {
      up: false,
      down: false,
      left: false,
      right: false
    };

    // DOM 元素參考
    const container = document.getElementById('scene-container');
    const promptBanner = document.getElementById('prompt-banner');
    const clearBanner = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameIframe = document.getElementById('game-iframe');
    const btnActionE = document.getElementById('btn-action-e');

    // ==========================================
    // 2. 初始化 Scene、Camera、Renderer 與燈光
    // ==========================================
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 清朗天空藍
    scene.fog = new THREE.Fog(0x87ceeb, 28, 65); // 遠景柔和霧氣增加立體感

    const camera = new THREE.PerspectiveCamera(
      55,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );
    camera.position.set(0, 7, 14);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // 環境光與方向光（陰影）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.68);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xfffbeb, 1.15);
    dirLight.position.set(16, 26, 18);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 2048;
    dirLight.shadow.mapSize.height = 2048;
    dirLight.shadow.camera.near = 2;
    dirLight.shadow.camera.far = 75;
    const d = 24;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // ==========================================
    // 3. 建立 40×40 草地與十字道路
    // ==========================================
    const groundGeo = new THREE.PlaneGeometry(40, 40);
    const groundMat = new THREE.MeshStandardMaterial({
      color: 0x56ab54,
      roughness: 0.9
    });
    const groundMesh = new THREE.Mesh(groundGeo, groundMat);
    groundMesh.rotation.x = -Math.PI / 2;
    groundMesh.receiveShadow = true;
    scene.add(groundMesh);

    // 十字道路（南北向與東西向，寬度 4.4 公尺，略高於草地 0.02 避免穿插閃爍）
    const roadMat = new THREE.MeshStandardMaterial({
      color: 0x3f4652,
      roughness: 0.85
    });
    const roadNS = new THREE.Mesh(new THREE.BoxGeometry(4.4, 0.04, 40), roadMat);
    roadNS.position.set(0, 0.02, 0);
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.BoxGeometry(40, 0.04, 4.4), roadMat);
    roadEW.position.set(0, 0.02, 0);
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路中央白色虛線標記
    const lineMat = new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.6 });
    for (let z = -17; z <= 17; z += 3.4) {
      if (Math.abs(z) < 2.6) continue; // 避開十字路口中心
      const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.05, 1.4), lineMat);
      dashNS.position.set(0, 0.025, z);
      scene.add(dashNS);
    }
    for (let x = -17; x <= 17; x += 3.4) {
      if (Math.abs(x) < 2.6) continue;
      const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.05, 0.16), lineMat);
      dashEW.position.set(x, 0.025, 0);
      scene.add(dashEW);
    }

    // ==========================================
    // 4. 碰撞箱系統（房子與樹木/路燈）
    // ==========================================
    const colliders = []; // 每個元素：{ minX, maxX, minZ, maxZ }

    function addBoxCollider(centerX, centerZ, width, depth) {
      colliders.push({
        minX: centerX - width / 2,
        maxX: centerX + width / 2,
        minZ: centerZ - depth / 2,
        maxZ: centerZ + depth / 2
      });
    }

    // 檢查圓形主角在 (nextX, nextZ) 是否與任何障礙物重疊
    function collidesAt(nextX, nextZ) {
      for (const box of colliders) {
        const closestX = Math.max(box.minX, Math.min(nextX, box.maxX));
        const closestZ = Math.max(box.minZ, Math.min(nextZ, box.maxZ));
        const dx = nextX - closestX;
        const dz = nextZ - closestZ;
        if (dx * dx + dz * dz < PLAYER_RADIUS * PLAYER_RADIUS) {
          return true;
        }
      }
      return false;
    }

    // ==========================================
    // 5. 建立淺藍色電玩店（含 CanvasTexture 霓虹暖黃字招牌與可轉動門）
    // ==========================================
    const arcadeShopGroup = new THREE.Group();
    const shopPos = { x: -8.5, z: -8.5 };
    arcadeShopGroup.position.set(shopPos.x, 0, shopPos.z);
    scene.add(arcadeShopGroup);

    // 淺藍色大房子主體（寬 7.6、高 3.6、深 6.4）
    const shopWallMat = new THREE.MeshStandardMaterial({
      color: 0x7dd3fc,
      roughness: 0.65
    });
    const shopBody = new THREE.Mesh(new THREE.BoxGeometry(7.6, 3.6, 6.4), shopWallMat);
    shopBody.position.set(0, 1.8, 0);
    shopBody.castShadow = true;
    shopBody.receiveShadow = true;
    arcadeShopGroup.add(shopBody);

    // 電玩店屋頂（使用多邊形稜柱屋頂造型）
    const prismShape = new THREE.Shape();
    prismShape.moveTo(-4.0, 0);
    prismShape.lineTo(4.0, 0);
    prismShape.lineTo(2.4, 1.5);
    prismShape.lineTo(-2.4, 1.5);
    prismShape.closePath();

    const prismGeo = new THREE.ExtrudeGeometry(prismShape, {
      depth: 6.8,
      bevelEnabled: false
    });
    prismGeo.translate(0, 0, -3.4);
    const roofMat = new THREE.MeshStandardMaterial({
      color: 0x1e3a8a,
      roughness: 0.55
    });
    const shopRoof = new THREE.Mesh(prismGeo, roofMat);
    shopRoof.position.set(0, 3.6, 0);
    shopRoof.castShadow = true;
    arcadeShopGroup.add(shopRoof);

    // 屋頂招牌：CanvasTexture 寫「GAME 電玩店」（霓虹暖黃字）
    const signCanvas = document.createElement('canvas');
    signCanvas.width = 1024;
    signCanvas.height = 256;
    const sCtx = signCanvas.getContext('2d');

    sCtx.fillStyle = '#0f172a';
    sCtx.fillRect(0, 0, signCanvas.width, signCanvas.height);

    sCtx.strokeStyle = '#fde047';
    sCtx.lineWidth = 10;
    sCtx.strokeRect(14, 14, signCanvas.width - 28, signCanvas.height - 28);

    sCtx.font = '900 84px "Microsoft JhengHei", "Noto Sans TC", sans-serif';
    sCtx.textAlign = 'center';
    sCtx.textBaseline = 'middle';
    sCtx.fillStyle = '#fef08a';
    sCtx.shadowColor = '#facc15';
    sCtx.shadowBlur = 28;
    sCtx.fillText('GAME 電玩店', signCanvas.width / 2, signCanvas.height / 2 + 4);

    const signTexture = new THREE.CanvasTexture(signCanvas);
    signTexture.colorSpace = THREE.SRGBColorSpace;
    const signMat = new THREE.MeshStandardMaterial({
      map: signTexture,
      emissiveMap: signTexture,
      emissive: new THREE.Color(0xffea70),
      emissiveIntensity: 0.75,
      roughness: 0.3
    });
    const roofSign = new THREE.Mesh(new THREE.BoxGeometry(6.4, 1.35, 0.25), signMat);
    roofSign.position.set(0, 4.75, 3.45);
    arcadeShopGroup.add(roofSign);

    // 門框與可轉動門片（門軸設在門框左邊緣，讓門繞著門邊轉開）
    const doorFrameMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.5 });
    const doorLeftPost = new THREE.Mesh(new THREE.BoxGeometry(0.16, 2.3, 0.24), doorFrameMat);
    doorLeftPost.position.set(-0.85, 1.15, 3.24);
    arcadeShopGroup.add(doorLeftPost);

    const doorRightPost = new THREE.Mesh(new THREE.BoxGeometry(0.16, 2.3, 0.24), doorFrameMat);
    doorRightPost.position.set(0.85, 1.15, 3.24);
    arcadeShopGroup.add(doorRightPost);

    const doorTopPost = new THREE.Mesh(new THREE.BoxGeometry(1.86, 0.16, 0.24), doorFrameMat);
    doorTopPost.position.set(0, 2.32, 3.24);
    arcadeShopGroup.add(doorTopPost);

    // 門軸群組（位於 x = -0.77, z = 3.24）
    const doorHinge = new THREE.Group();
    doorHinge.position.set(-0.77, 0, 3.24);
    arcadeShopGroup.add(doorHinge);

    const doorPanelMat = new THREE.MeshStandardMaterial({
      color: 0xf59e0b,
      roughness: 0.45,
      metalness: 0.15
    });
    const doorPanel = new THREE.Mesh(new THREE.BoxGeometry(1.54, 2.2, 0.12), doorPanelMat);
    // 門片中心相對於門軸往右移一半寬度（0.77），這樣轉動時會繞門邊旋轉
    doorPanel.position.set(0.77, 1.1, 0);
    doorPanel.castShadow = true;
    doorHinge.add(doorPanel);

    // 電玩店門口踏墊與門前世界座標（用於偵測 2 公尺內與進出動畫）
    const doorWorldPos = new THREE.Vector3(shopPos.x, 0, shopPos.z + 3.85);
    const shopInsidePos = new THREE.Vector3(shopPos.x, 0, shopPos.z + 2.2);

    // 電玩店牆壁碰撞箱（留出門口通道區域，避免卡住門前）
    addBoxCollider(shopPos.x - 2.35, shopPos.z, 2.9, 6.4);
    addBoxCollider(shopPos.x + 2.35, shopPos.z, 2.9, 6.4);
    addBoxCollider(shopPos.x, shopPos.z - 1.75, 1.8, 2.9);

    // ==========================================
    // 6. 建立另外 3 棟顏色不同的房子（共 4 棟，含四角錐與橢圓形屋頂）
    // ==========================================
    function createHouse({ x, z, w, d, h, wallColor, roofColor, roofType }) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.7 })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roofMatLocal = new THREE.MeshStandardMaterial({
        color: roofColor,
        roughness: 0.55
      });

      if (roofType === 'cone4') {
        // 四角錐屋頂（ConeGeometry 4 邊，旋轉 45 度對齊方塊牆面）
        const roof = new THREE.Mesh(new THREE.ConeGeometry(w * 0.76, 2.1, 4), roofMatLocal);
        roof.position.y = h + 1.05;
        roof.rotation.y = Math.PI / 4;
        roof.castShadow = true;
        group.add(roof);
      } else {
        // 橢圓形屋頂（壓扁拉伸的球體）
        const roof = new THREE.Mesh(new THREE.SphereGeometry(w * 0.58, 24, 16), roofMatLocal);
        roof.scale.set(1.05, 0.65, d / w);
        roof.position.y = h + 0.35;
        roof.castShadow = true;
        group.add(roof);
      }

      // 裝飾門與窗戶
      const frontDoor = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 1.8, 0.14),
        new THREE.MeshStandardMaterial({ color: 0x78350f, roughness: 0.7 })
      );
      frontDoor.position.set(0, 0.9, d / 2 + 0.04);
      group.add(frontDoor);

      scene.add(group);
      addBoxCollider(x, z, w, d);
    }

    // 房子 2：珊瑚橘牆 + 四角錐屋頂（東北區）
    createHouse({
      x: 8.5,
      z: -8.5,
      w: 5.4,
      d: 5.4,
      h: 3.0,
      wallColor: 0xfb7185,
      roofColor: 0x991b1b,
      roofType: 'cone4'
    });

    // 房子 3：鵝黃牆 + 橢圓形屋頂（西南區）
    createHouse({
      x: -8.5,
      z: 8.5,
      w: 5.6,
      d: 5.0,
      h: 2.8,
      wallColor: 0xfde047,
      roofColor: 0x15803d,
      roofType: 'oval'
    });

    // 房子 4：薰衣草紫牆 + 四角錐屋頂（東南區）
    createHouse({
      x: 8.5,
      z: 8.5,
      w: 5.2,
      d: 5.2,
      h: 3.1,
      wallColor: 0xc084fc,
      roofColor: 0x4c1d95,
      roofType: 'cone4'
    });

    // ==========================================
    // 7. 建立 8 棵可愛造型的樹與街道路燈
    // ==========================================
    const trunkMat = new THREE.MeshStandardMaterial({ color: 0x854d0e, roughness: 0.85 });
    const leafColors = [0x22c55e, 0x4ade80, 0x16a34a, 0x84cc16];

    function createCuteTree(x, z, colorHex) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.22, 0.3, 1.4, 10), trunkMat);
      trunk.position.y = 0.7;
      trunk.castShadow = true;
      tree.add(trunk);

      const crownMat = new THREE.MeshStandardMaterial({ color: colorHex, roughness: 0.7 });
      // 可愛雙層圓潤樹冠
      const mainCrown = new THREE.Mesh(new THREE.SphereGeometry(1.15, 16, 14), crownMat);
      mainCrown.position.y = 2.0;
      mainCrown.scale.set(1.05, 0.92, 1.05);
      mainCrown.castShadow = true;
      tree.add(mainCrown);

      const subCrown = new THREE.Mesh(new THREE.SphereGeometry(0.75, 14, 12), crownMat);
      subCrown.position.set(0.45, 2.55, 0.25);
      subCrown.castShadow = true;
      tree.add(subCrown);

      scene.add(tree);
      addBoxCollider(x, z, 0.75, 0.75);
    }

    // 8 棵樹位置（避開十字道路與房子門口）
    const treePositions = [
      [-15.5, -14.5],
      [-3.5, -14.5],
      [4.2, -14.5],
      [15.5, -14.5],
      [-15.5, 14.5],
      [-4.0, 14.5],
      [4.2, 14.5],
      [15.5, 14.5]
    ];

    treePositions.forEach(([tx, tz], idx) => {
      createCuteTree(tx, tz, leafColors[idx % leafColors.length]);
    });

    // 建立路燈（沿十字道路旁設置，不阻擋行人）
    const poleMat = new THREE.MeshStandardMaterial({ color: 0x334155, metalness: 0.5, roughness: 0.4 });
    const bulbMat = new THREE.MeshStandardMaterial({
      color: 0xfef9c3,
      emissive: 0xfef08a,
      emissiveIntensity: 0.9
    });

    function createStreetLamp(x, z, rotY = 0) {
      const lamp = new THREE.Group();
      lamp.position.set(x, 0, z);
      lamp.rotation.y = rotY;

      const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.13, 3.8, 10), poleMat);
      pole.position.y = 1.9;
      pole.castShadow = true;
      lamp.add(pole);

      const arm = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.09, 0.09), poleMat);
      arm.position.set(0.4, 3.75, 0);
      lamp.add(arm);

      const bulb = new THREE.Mesh(new THREE.SphereGeometry(0.2, 12, 10), bulbMat);
      bulb.position.set(0.8, 3.6, 0);
      lamp.add(bulb);

      scene.add(lamp);
      addBoxCollider(x, z, 0.35, 0.35);
    }

    createStreetLamp(-2.8, -4.5, 0);
    createStreetLamp(2.8, -4.5, Math.PI);
    createStreetLamp(-2.8, 4.5, 0);
    createStreetLamp(2.8, 4.5, Math.PI);

    // ==========================================
    // 8. 建立主角（圓形身體、球形頭、圓柱手腳、咖啡色帽子）
    // ==========================================
    const playerRoot = new THREE.Group();
    // 起始位置站在十字道路中央偏南，面向北方電玩店方向
    playerRoot.position.set(0, 0, 5.5);
    scene.add(playerRoot);

    // 身體骨架群組（方便做走路上下起伏與破關跳躍）
    const playerBodyGroup = new THREE.Group();
    playerRoot.add(playerBodyGroup);

    const torsoMat = new THREE.MeshStandardMaterial({ color: 0x3b82f6, roughness: 0.5 });
    const torso = new THREE.Mesh(new THREE.SphereGeometry(0.48, 20, 16), torsoMat);
    torso.scale.set(1.0, 1.15, 0.85);
    torso.position.y = 1.12;
    torso.castShadow = true;
    playerBodyGroup.add(torso);

    const headMat = new THREE.MeshStandardMaterial({ color: 0xfde68a, roughness: 0.6 });
    const head = new THREE.Mesh(new THREE.SphereGeometry(0.36, 20, 16), headMat);
    head.position.y = 1.96;
    head.castShadow = true;
    playerBodyGroup.add(head);

    // 咖啡色帽子（帽頂 + 帽簷）
    const hatMat = new THREE.MeshStandardMaterial({ color: 0x78350f, roughness: 0.7 });
    const hatTop = new THREE.Mesh(new THREE.SphereGeometry(0.38, 18, 12, 0, Math.PI * 2, 0, Math.PI * 0.55), hatMat);
    hatTop.position.y = 2.02;
    hatTop.castShadow = true;
    playerBodyGroup.add(hatTop);

    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.48, 0.48, 0.05, 18), hatMat);
    hatBrim.position.y = 2.04;
    playerBodyGroup.add(hatBrim);

    // 手臂樞紐（以肩膀為旋轉中心，方便擺動與破關舉手）
    const limbMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.6 });

    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.56, 1.42, 0);
    const leftArmMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.1, 0.62, 12), limbMat);
    leftArmMesh.position.y = -0.26;
    leftArmMesh.castShadow = true;
    leftArmPivot.add(leftArmMesh);
    playerBodyGroup.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.56, 1.42, 0);
    const rightArmMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.1, 0.62, 12), limbMat);
    rightArmMesh.position.y = -0.26;
    rightArmMesh.castShadow = true;
    rightArmPivot.add(rightArmMesh);
    playerBodyGroup.add(rightArmPivot);

    // 雙腿樞紐（以臀部為旋轉中心，方便走路擺動）
    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.22, 0.68, 0);
    const leftLegMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.11, 0.64, 12), limbMat);
    leftLegMesh.position.y = -0.32;
    leftLegMesh.castShadow = true;
    leftLegPivot.add(leftLegMesh);
    playerBodyGroup.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.22, 0.68, 0);
    const rightLegMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.11, 0.64, 12), limbMat);
    rightLegMesh.position.y = -0.32;
    rightLegMesh.castShadow = true;
    rightLegPivot.add(rightLegMesh);
    playerBodyGroup.add(rightLegPivot);

    // ==========================================
    // 9. 輸入控制（鍵盤方向鍵 / WASD / E 鍵 與 手機按鈕）
    // ==========================================
    function setPrompt(text, show) {
      if (text) promptBanner.textContent = text;
      promptBanner.classList.toggle('visible', Boolean(show));
    }

    function showClearBanner(score) {
      const safeScore = typeof score === 'number' ? score : 0;
      clearBanner.textContent = `闖關完成！得分 ${safeScore} / 3`;
      clearBanner.classList.add('visible');
      gameState.bannerTimer = 4.5;
    }

    function isNearDoor() {
      const dx = playerRoot.position.x - doorWorldPos.x;
      const dz = playerRoot.position.z - doorWorldPos.z;
      return Math.hypot(dx, dz) <= 2.0;
    }

    function triggerOpenDoorAndEnter() {
      if (gameState.mode !== 'free') return;
      if (!isNearDoor()) return;

      // 1. 門繞門邊轉開（約 85 度）
      gameState.mode = 'entering';
      gameState.doorTargetAngle = Math.PI * 0.47;
      gameState.enterTimer = 0;
      setPrompt('', false);
    }

    function openGameIframe() {
      gameState.mode = 'playing';
      fadeOverlay.classList.add('active');

      // 因為在 math/ 子資料夾內，用 ../game/index.html 載入上一層的遊戲
      gameIframe.src = '../game/index.html';
      gameIframe.classList.add('active');

      setTimeout(() => {
        fadeOverlay.classList.remove('active');
        try {
          gameIframe.contentWindow && gameIframe.contentWindow.focus();
        } catch (err) {
          // 忽略焦點例外
        }
      }, 250);
    }

    gameIframe.addEventListener('load', () => {
      if (gameState.mode === 'playing') {
        try {
          gameIframe.contentWindow && gameIframe.contentWindow.focus();
        } catch (err) {
          // 忽略焦點例外
        }
      }
    });

    // 監聽來自 p5.js 遊戲的 postMessage：{ type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || typeof data !== 'object') return;

      if (data.type === 'game-cleared') {
        // 關閉遊戲畫面並把主角放回店門口內側，準備往外跑出
        gameIframe.classList.remove('active');
        gameIframe.src = 'about:blank';
        fadeOverlay.classList.remove('active');

        playerRoot.position.set(doorWorldPos.x, 0, doorWorldPos.z - 0.6);
        playerRoot.rotation.y = 0; // 面向 +Z（往外走出電玩店）

        gameState.mode = 'exiting';
        gameState.exitPhase = 'run_out';
        gameState.exitTimer = 0;
        gameState.jumpVel = 0;
        gameState.jumpY = 0;
        gameState.doorAngle = Math.PI * 0.47;
        gameState.doorTargetAngle = Math.PI * 0.47;

        showClearBanner(data.score);
      }
    });

    // 鍵盤事件
    window.addEventListener('keydown', (e) => {
      if (gameState.mode === 'playing') return;

      const key = e.key.toLowerCase();
      if (['arrowup', 'arrowdown', 'arrowleft', 'arrowright', ' '].includes(key)) {
        e.preventDefault();
      }

      if (key === 'arrowup' || key === 'w') inputState.up = true;
      if (key === 'arrowdown' || key === 's') inputState.down = true;
      if (key === 'arrowleft' || key === 'a') inputState.left = true;
      if (key === 'arrowright' || key === 'd') inputState.right = true;

      if (key === 'e') {
        triggerOpenDoorAndEnter();
      }
    });

    window.addEventListener('keyup', (e) => {
      const key = e.key.toLowerCase();
      if (key === 'arrowup' || key === 'w') inputState.up = false;
      if (key === 'arrowdown' || key === 's') inputState.down = false;
      if (key === 'arrowleft' || key === 'a') inputState.left = false;
      if (key === 'arrowright' || key === 'd') inputState.right = false;
    });

    // 手機方向按鈕綁定（支援 pointerdown / pointerup / pointercancel）
    document.querySelectorAll('.pad-btn[data-dir]').forEach((btn) => {
      const dir = btn.dataset.dir;

      const press = (ev) => {
        ev.preventDefault();
        if (gameState.mode === 'playing') return;
        inputState[dir] = true;
        btn.classList.add('pressed');
      };

      const release = (ev) => {
        ev.preventDefault();
        inputState[dir] = false;
        btn.classList.remove('pressed');
      };

      btn.addEventListener('pointerdown', press);
      btn.addEventListener('pointerup', release);
      btn.addEventListener('pointercancel', release);
      btn.addEventListener('pointerleave', release);
    });

    // 手機圓形 E 按鈕綁定
    btnActionE.addEventListener('pointerdown', (ev) => {
      ev.preventDefault();
      btnActionE.classList.add('pressed');
      triggerOpenDoorAndEnter();
    });

    btnActionE.addEventListener('pointerup', (ev) => {
      ev.preventDefault();
      btnActionE.classList.remove('pressed');
    });

    btnActionE.addEventListener('pointercancel', () => {
      btnActionE.classList.remove('pressed');
    });

    // ==========================================
    // 10. 主角動作更新（走路擺動、跳躍舉手、碰撞與邊界）
    // ==========================================
    function applyLimbPose(isMoving, raiseArms, dt) {
      if (raiseArms) {
        // 舉起雙手慶祝
        leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, -2.7, dt * 12);
        rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, -2.7, dt * 12);
        leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 12);
        rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 12);
        playerBodyGroup.position.y = gameState.jumpY;
        return;
      }

      if (isMoving) {
        gameState.walkCycle += dt * 11;
        const swing = Math.sin(gameState.walkCycle) * 0.72;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing * 0.85;
        rightLegPivot.rotation.x = swing * 0.85;
        playerBodyGroup.position.y = Math.abs(Math.cos(gameState.walkCycle)) * 0.08 + gameState.jumpY;
      } else {
        // 站立回到自然姿勢
        gameState.walkCycle = 0;
        leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, dt * 10);
        rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, dt * 10);
        leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 10);
        rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 10);
        playerBodyGroup.position.y = THREE.MathUtils.lerp(playerBodyGroup.position.y, gameState.jumpY, dt * 10);
      }
    }

    function clampToTown(pos) {
      const limit = TOWN_HALF_SIZE - PLAYER_RADIUS - 0.2;
      pos.x = Math.max(-limit, Math.min(limit, pos.x));
      pos.z = Math.max(-limit, Math.min(limit, pos.z));
    }

    function updateFreeMovement(dt) {
      let moveX = 0;
      let moveZ = 0;

      // 螢幕上：↑ 為 -Z（往北走），↓ 為 +Z（往南走），← 為 -X（往西走），→ 為 +X（往東走）
      if (inputState.up) moveZ -= 1;
      if (inputState.down) moveZ += 1;
      if (inputState.left) moveX -= 1;
      if (inputState.right) moveX += 1;

      const isMoving = moveX !== 0 || moveZ !== 0;

      if (isMoving) {
        const len = Math.hypot(moveX, moveZ);
        moveX /= len;
        moveZ /= len;

        // 角色面向移動方向
        const targetRotY = Math.atan2(moveX, moveZ);
        playerRoot.rotation.y = targetRotY;

        const stepX = moveX * WALK_SPEED * dt;
        const stepZ = moveZ * WALK_SPEED * dt;

        // 分軸檢測碰撞，撞到房子會停住，沿牆面滑動手感更順暢
        const candidateX = THREE.MathUtils.clamp(
          playerRoot.position.x + stepX,
          -(TOWN_HALF_SIZE - PLAYER_RADIUS - 0.2),
          TOWN_HALF_SIZE - PLAYER_RADIUS - 0.2
        );
        if (!collidesAt(candidateX, playerRoot.position.z)) {
          playerRoot.position.x = candidateX;
        }

        const candidateZ = THREE.MathUtils.clamp(
          playerRoot.position.z + stepZ,
          -(TOWN_HALF_SIZE - PLAYER_RADIUS - 0.2),
          TOWN_HALF_SIZE - PLAYER_RADIUS - 0.2
        );
        if (!collidesAt(playerRoot.position.x, candidateZ)) {
          playerRoot.position.z = candidateZ;
        }
      }

      applyLimbPose(isMoving, false, dt);

      // 靠近電玩店門口 2 公尺內顯示「按 E 開門」
      if (isNearDoor()) {
        setPrompt('按 E 開門', true);
      } else {
        setPrompt('', false);
      }
    }

    function updateEnteringSequence(dt) {
      gameState.enterTimer += dt;

      // 門轉開後，讓主角自動往門內走進去
      if (gameState.enterTimer > 0.35) {
        const targetX = doorWorldPos.x;
        const targetZ = shopInsidePos.z;
        const dx = targetX - playerRoot.position.x;
        const dz = targetZ - playerRoot.position.z;
        const dist = Math.hypot(dx, dz);

        if (dist > 0.08) {
          playerRoot.rotation.y = Math.atan2(dx, dz);
          const speed = 4.2;
          playerRoot.position.x += (dx / dist) * Math.min(dist, speed * dt);
          playerRoot.position.z += (dz / dist) * Math.min(dist, speed * dt);
          applyLimbPose(true, false, dt);
        } else {
          applyLimbPose(false, false, dt);
        }
      }

      // 約 0.95 秒後畫面變黑並開啟 game/index.html
      if (gameState.enterTimer >= 0.95) {
        openGameIframe();
      }
    }

    function updateExitingSequence(dt) {
      gameState.exitTimer += dt;

      if (gameState.exitPhase === 'run_out') {
        // 從門裡往外跑出到門前空地
        const exitTargetZ = doorWorldPos.z + 1.8;
        if (playerRoot.position.z < exitTargetZ) {
          playerRoot.position.z += RUN_OUT_SPEED * dt;
          clampToTown(playerRoot.position);
          applyLimbPose(true, false, dt);
        } else {
          // 跑到門外後跳一下並舉起雙手
          gameState.exitPhase = 'celebrate';
          gameState.exitTimer = 0;
          gameState.jumpVel = 5.4;
          gameState.jumpY = 0.01;
        }
      } else if (gameState.exitPhase === 'celebrate') {
        // 跳躍物理更新
        gameState.jumpVel -= 15.0 * dt;
        gameState.jumpY += gameState.jumpVel * dt;
        if (gameState.jumpY <= 0) {
          gameState.jumpY = 0;
          gameState.jumpVel = 0;
        }

        applyLimbPose(false, true, dt);

        // 約 1.1 秒後關門並恢復自由走動
        if (gameState.exitTimer >= 1.1) {
          gameState.jumpY = 0;
          gameState.jumpVel = 0;
          gameState.doorTargetAngle = 0;
          gameState.mode = 'free';
          gameState.exitPhase = 'none';
        }
      }
    }

    // ==========================================
    // 11. 相機跟隨與主迴圈（requestAnimationFrame）
    // ==========================================
    const desiredCamPos = new THREE.Vector3();
    const lookTarget = new THREE.Vector3();
    let prevTime = performance.now();

    function animate(now) {
      requestAnimationFrame(animate);

      const dt = Math.min((now - prevTime) / 1000, 0.05);
      prevTime = now;

      // 更新門的轉動角度
      gameState.doorAngle = THREE.MathUtils.lerp(
        gameState.doorAngle,
        gameState.doorTargetAngle,
        dt * 7.5
      );
      doorHinge.rotation.y = gameState.doorAngle;

      // 更新過關橫幅倒數
      if (gameState.bannerTimer > 0) {
        gameState.bannerTimer -= dt;
        if (gameState.bannerTimer <= 0) {
          clearBanner.classList.remove('visible');
        }
      }

      // 依目前模式更新主角狀態
      if (gameState.mode === 'free') {
        updateFreeMovement(dt);
      } else if (gameState.mode === 'entering') {
        updateEnteringSequence(dt);
      } else if (gameState.mode === 'exiting') {
        updateExitingSequence(dt);
      }

      // 相機在主角後上方跟隨
      desiredCamPos.set(
        playerRoot.position.x,
        playerRoot.position.y + 6.2,
        playerRoot.position.z + 8.5
      );
      camera.position.lerp(desiredCamPos, dt * 6.5);

      lookTarget.set(
        playerRoot.position.x,
        playerRoot.position.y + 1.3,
        playerRoot.position.z - 1.5
      );
      camera.lookAt(lookTarget);

      renderer.render(scene, camera);
    }

    requestAnimationFrame(animate);

    // 視窗大小改變時同步更新相機與渲染器
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 1 / 8 項（打包時間：2026/12/17 15:26:31）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
