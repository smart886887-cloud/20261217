---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://smart886887-cloud.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://smart886887-cloud.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/smart886887-cloud/20261217
📝 **HackMD 筆記**：https://hackmd.io/@kYx6RsqsS0O12Jdkb2jbow/Sk_o0WZ-ml
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:29:30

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
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進超帥電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子；遊戲在 game/index.html，數學題目再math/index.htmi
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
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <!-- 設定手機自適應縮放，避免雙擊縮放干擾觸控操作 -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 小鎮與 GAME 電玩店</title>
  <link rel="stylesheet" href="style.css" />

  <!-- 使用 importmap 指定本機 lib/three.module.js，不連外部 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
</head>
<body>
  <!-- 3D 畫布掛載容器 -->
  <div id="scene-container"></div>

  <!-- 過場黑幕（開門進店、出來時做平順黑屏過渡） -->
  <div id="fade-overlay" aria-hidden="true"></div>

  <!-- 畫面上方中央：闖關完成橫幅 -->
  <div id="clear-banner" role="status" aria-live="polite"></div>

  <!-- 提示文字（桌機在下方中央，手機模式會透過 CSS 移到畫面上方） -->
  <div id="prompt-box">使用方向鍵或 WASD 移動</div>

  <!-- 手機 / 觸控模式控制器（左下方向鍵、右下圓形 E 鍵） -->
  <div id="mobile-controls" aria-label="手機操作按鈕">
    <div id="dpad">
      <button type="button" class="ctrl-btn pad-btn" data-dir="up" aria-label="向上">↑</button>
      <button type="button" class="ctrl-btn pad-btn" data-dir="left" aria-label="向左">←</button>
      <button type="button" class="ctrl-btn pad-btn" data-dir="down" aria-label="向下">↓</button>
      <button type="button" class="ctrl-btn pad-btn" data-dir="right" aria-label="向右">→</button>
    </div>
    <button type="button" id="btn-interact" class="ctrl-btn action-btn" aria-label="互動開門">E</button>
  </div>

  <!-- 遊戲全螢幕 iframe 容器（預設隱藏，進店後才顯示） -->
  <div id="game-frame-wrapper">
    <iframe id="game-iframe" title="p5.js 電玩店闖關遊戲"></iframe>
  </div>

  <!-- 載入主程式（ES Module） -->
  <script type="module" src="./main.js"></script>
</body>
</html>
```
:::
:::info
**main.js**
```javascript=
import * as THREE from "three";

/* ============================================================================
 * 1. 場景、相機與渲染器初始化
 * ============================================================================ */
const container = document.getElementById("scene-container");
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb); // 白天晴空藍背景
scene.fog = new THREE.Fog(0x87ceeb, 38, 85); // 遠景淡霧增加立體深度

const camera = new THREE.PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.1,
  150
);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
container.appendChild(renderer.domElement);

/* ============================================================================
 * 2. 燈光設定（環境光 + 平行光陰影）
 * ============================================================================ */
const ambientLight = new THREE.AmbientLight(0xffffff, 0.72);
scene.add(ambientLight);

const dirLight = new THREE.DirectionalLight(0xfff7e6, 1.15);
dirLight.position.set(18, 28, 16);
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 1024;
dirLight.shadow.mapSize.height = 1024;
dirLight.shadow.camera.near = 2;
dirLight.shadow.camera.far = 80;
const d = 26;
dirLight.shadow.camera.left = -d;
dirLight.shadow.camera.right = d;
dirLight.shadow.camera.top = d;
dirLight.shadow.camera.bottom = -d;
scene.add(dirLight);

/* ============================================================================
 * 3. 40×40 草地與十字道路
 * ============================================================================ */
const TOWN_SIZE = 40; // 小鎮邊長 40 公尺（x 與 z 範圍皆為 -20 ~ +20）
const HALF_TOWN = TOWN_SIZE / 2;

// 40×40 草地面
const grassGeo = new THREE.BoxGeometry(TOWN_SIZE, 0.4, TOWN_SIZE);
const grassMat = new THREE.MeshStandardMaterial({ color: 0x4caf50, roughness: 0.9 });
const grassMesh = new THREE.Mesh(grassGeo, grassMat);
grassMesh.position.set(0, -0.2, 0);
grassMesh.receiveShadow = true;
scene.add(grassMesh);

// 十字道路材質（深灰柏油路）
const roadMat = new THREE.MeshStandardMaterial({ color: 0x373a40, roughness: 0.85 });
const roadWidth = 5.2;

// 東西向道路（沿 X 軸）
const roadEW = new THREE.Mesh(new THREE.BoxGeometry(TOWN_SIZE, 0.06, roadWidth), roadMat);
roadEW.position.set(0, 0.03, 0);
roadEW.receiveShadow = true;
scene.add(roadEW);

// 南北向道路（沿 Z 軸）
const roadNS = new THREE.Mesh(new THREE.BoxGeometry(roadWidth, 0.06, TOWN_SIZE), roadMat);
roadNS.position.set(0, 0.03, 0);
roadNS.receiveShadow = true;
scene.add(roadNS);

// 十字路口虛線標記（純幾何組合）
const lineMat = new THREE.MeshStandardMaterial({ color: 0xffe066, roughness: 0.6 });
for (let pos = -16; pos <= 16; pos += 4) {
  if (Math.abs(pos) < 3.5) continue; // 避開中央十字交會處
  const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.07, 0.16), lineMat);
  dashEW.position.set(pos, 0.035, 0);
  scene.add(dashEW);

  const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.07, 1.6), lineMat);
  dashNS.position.set(0, 0.035, pos);
  scene.add(dashNS);
}

/* ============================================================================
 * 4. 碰撞箱系統（避免主角穿過房子或走出小鎮）
 * ============================================================================ */
// 每個碰撞箱為 { minX, maxX, minZ, maxZ }
const colliders = [];

function addColliderBox(centerX, centerZ, width, depth) {
  colliders.push({
    minX: centerX - width / 2,
    maxX: centerX + width / 2,
    minZ: centerZ - depth / 2,
    maxZ: centerZ + depth / 2,
  });
}

// 檢查圓形主角（半徑 r）在 (nextX, nextZ) 是否會撞到房子或超出草地邊界
function isBlocked(nextX, nextZ, radius = 0.55) {
  const limit = HALF_TOWN - radius - 0.2;
  if (nextX < -limit || nextX > limit || nextZ < -limit || nextZ > limit) {
    return true;
  }

  for (const box of colliders) {
    const closestX = Math.max(box.minX, Math.min(nextX, box.maxX));
    const closestZ = Math.max(box.minZ, Math.min(nextZ, box.maxZ));
    const dx = nextX - closestX;
    const dz = nextZ - closestZ;
    if (dx * dx + dz * dz < radius * radius) {
      return true;
    }
  }
  return false;
}

/* ============================================================================
 * 5. 四棟顏色不同的房子（方塊牆身 + 四角錐屋頂）與電玩店機關
 * ============================================================================ */
// 建立一般房子（方塊本體 + 四角錐屋頂）
function createHouse({ x, z, width, height, depth, wallColor, roofColor, rotateY = 0 }) {
  const houseGroup = new THREE.Group();
  houseGroup.position.set(x, 0, z);
  houseGroup.rotation.y = rotateY;

  // 方塊牆身
  const wallMesh = new THREE.Mesh(
    new THREE.BoxGeometry(width, height, depth),
    new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
  );
  wallMesh.position.y = height / 2;
  wallMesh.castShadow = true;
  wallMesh.receiveShadow = true;
  houseGroup.add(wallMesh);

  // 四角錐屋頂（ConeGeometry 設定 4 邊形並旋轉 45 度讓底面正方形對齊方塊）
  const roofHeight = Math.min(width, depth) * 0.62;
  const roofRadius = Math.hypot(width / 2, depth / 2) * 1.04;
  const roofMesh = new THREE.Mesh(
    new THREE.ConeGeometry(roofRadius, roofHeight, 4),
    new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.7 })
  );
  roofMesh.position.y = height + roofHeight / 2;
  roofMesh.rotation.y = Math.PI / 4;
  roofMesh.castShadow = true;
  houseGroup.add(roofMesh);

  // 簡單窗戶裝飾（方塊）
  const winMat = new THREE.MeshStandardMaterial({ color: 0xfff3b0, roughness: 0.3 });
  const winLeft = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.1, 0.14), winMat);
  winLeft.position.set(-width * 0.25, height * 0.55, depth / 2 + 0.05);
  houseGroup.add(winLeft);

  const winRight = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.1, 0.14), winMat);
  winRight.position.set(width * 0.25, height * 0.55, depth / 2 + 0.05);
  houseGroup.add(winRight);

  scene.add(houseGroup);

  // 依照旋轉角度計算世界座標的碰撞包圍盒
  const cos = Math.abs(Math.cos(rotateY));
  const sin = Math.abs(Math.sin(rotateY));
  const worldW = width * cos + depth * sin;
  const worldD = width * sin + depth * cos;
  addColliderBox(x, z, worldW, worldD);

  return houseGroup;
}

// 另外 3 棟不同顏色的房子
createHouse({
  x: -11,
  z: -10,
  width: 5.6,
  height: 3.6,
  depth: 5.2,
  wallColor: 0xf4a261, // 暖橘色牆身
  roofColor: 0xb53737, // 磚紅屋頂
});

createHouse({
  x: 11,
  z: -10,
  width: 5.4,
  height: 3.4,
  depth: 5.0,
  wallColor: 0x6ec6ca, // 水藍牆身
  roofColor: 0x2b5b84, // 深藍屋頂
});

createHouse({
  x: -11,
  z: 10.5,
  width: 5.8,
  height: 3.5,
  depth: 5.2,
  wallColor: 0xf7dc6f, // 鵝黃牆身
  roofColor: 0x5d8a4e, // 墨綠屋頂
});

// 建立深紫色大房子「GAME 電玩店」（位於右前側，面向南方 z 正向道路方便走進）
const ARCADE_POS = { x: 11, z: 9.5 };
const ARCADE_W = 7.4;
const ARCADE_H = 4.5;
const ARCADE_D = 6.4;
const DOOR_W = 1.6;
const DOOR_H = 2.5;

const arcadeGroup = new THREE.Group();
arcadeGroup.position.set(ARCADE_POS.x, 0, ARCADE_POS.z);
scene.add(arcadeGroup);

// 電玩店深紫色牆身（正面留出門洞寬度 DOOR_W，用左右牆與門楣拼接，讓門真的可以轉開走進去）
const purpleMat = new THREE.MeshStandardMaterial({
  color: 0x3b1566, // 深紫色大房子
  roughness: 0.65,
});

const sideWallW = (ARCADE_W - DOOR_W) / 2;

// 左側牆
const leftWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, ARCADE_H, ARCADE_D), purpleMat);
leftWall.position.set(-(DOOR_W / 2 + sideWallW / 2), ARCADE_H / 2, 0);
leftWall.castShadow = true;
leftWall.receiveShadow = true;
arcadeGroup.add(leftWall);

// 右側牆
const rightWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, ARCADE_H, ARCADE_D), purpleMat);
rightWall.position.set(DOOR_W / 2 + sideWallW / 2, ARCADE_H / 2, 0);
rightWall.castShadow = true;
rightWall.receiveShadow = true;
arcadeGroup.add(rightWall);

// 門上方牆面（門楣）
const topLintelH = ARCADE_H - DOOR_H;
const topLintel = new THREE.Mesh(new THREE.BoxGeometry(DOOR_W, topLintelH, ARCADE_D), purpleMat);
topLintel.position.set(0, DOOR_H + topLintelH / 2, 0);
topLintel.castShadow = true;
topLintel.receiveShadow = true;
arcadeGroup.add(topLintel);

// 店內地板與深色背板（避免從門縫看到空白）
const interiorFloor = new THREE.Mesh(
  new THREE.BoxGeometry(ARCADE_W - 0.4, 0.08, ARCADE_D - 0.4),
  new THREE.MeshStandardMaterial({ color: 0x1e1035, roughness: 0.8 })
);
interiorFloor.position.set(0, 0.04, 0);
arcadeGroup.add(interiorFloor);

const backWall = new THREE.Mesh(
  new THREE.BoxGeometry(ARCADE_W - 0.2, ARCADE_H - 0.1, 0.3),
  new THREE.MeshStandardMaterial({ color: 0x260d44, roughness: 0.8 })
);
backWall.position.set(0, ARCADE_H / 2, -ARCADE_D / 2 + 0.2);
arcadeGroup.add(backWall);

// 電玩店四角錐屋頂
const arcadeRoofH = 2.8;
const arcadeRoofR = Math.hypot(ARCADE_W / 2, ARCADE_D / 2) * 1.05;
const arcadeRoof = new THREE.Mesh(
  new THREE.ConeGeometry(arcadeRoofR, arcadeRoofH, 4),
  new THREE.MeshStandardMaterial({ color: 0x220a3d, roughness: 0.65 })
);
arcadeRoof.position.set(0, ARCADE_H + arcadeRoofH / 2, 0);
arcadeRoof.rotation.y = Math.PI / 4;
arcadeRoof.castShadow = true;
arcadeGroup.add(arcadeRoof);

// 屋頂招牌：使用 CanvasTexture 繪製「GAME 電玩店」（霓虹粉紅字）
const signCanvas = document.createElement("canvas");
signCanvas.width = 512;
signCanvas.height = 160;
const sCtx = signCanvas.getContext("2d");

// 深色招牌底板與霓虹邊框
sCtx.fillStyle = "#160626";
sCtx.fillRect(0, 0, signCanvas.width, signCanvas.height);
sCtx.strokeStyle = "#ff2d95";
sCtx.lineWidth = 10;
sCtx.strokeRect(8, 8, signCanvas.width - 16, signCanvas.height - 16);

// 霓虹粉紅字「GAME 電玩店」
sCtx.fillStyle = "#ff5ec4";
sCtx.shadowColor = "#ff2d95";
sCtx.shadowBlur = 22;
sCtx.font = "bold 56px 'Microsoft JhengHei', 'Noto Sans TC', sans-serif";
sCtx.textAlign = "center";
sCtx.textBaseline = "middle";
sCtx.fillText("GAME 電玩店", signCanvas.width / 2, signCanvas.height / 2 + 2);

const signTexture = new THREE.CanvasTexture(signCanvas);
signTexture.colorSpace = THREE.SRGBColorSpace;

const signMesh = new THREE.Mesh(
  new THREE.BoxGeometry(5.6, 1.5, 0.35),
  new THREE.MeshStandardMaterial({
    map: signTexture,
    emissiveMap: signTexture,
    emissive: new THREE.Color(0xff4da6),
    emissiveIntensity: 0.65,
    roughness: 0.3,
  })
);
signMesh.position.set(0, ARCADE_H + 0.95, ARCADE_D / 2 - 0.4);
arcadeGroup.add(signMesh);

// 門樞紐（pivot）：放在門框左側邊緣，讓門「繞著門邊轉開」
const doorPivot = new THREE.Group();
doorPivot.position.set(-DOOR_W / 2, 0, ARCADE_D / 2);
arcadeGroup.add(doorPivot);

const doorMesh = new THREE.Mesh(
  new THREE.BoxGeometry(DOOR_W - 0.1, DOOR_H, 0.18),
  new THREE.MeshStandardMaterial({
    color: 0x9b5de5,
    emissive: 0x3a0ca3,
    emissiveIntensity: 0.3,
    roughness: 0.4,
  })
);
// 門板中心往右偏移半個門寬，使左邊緣正好落在 doorPivot 原點
doorMesh.position.set(DOOR_W / 2, DOOR_H / 2, 0);
doorMesh.castShadow = true;
doorPivot.add(doorMesh);

// 將電玩店左右牆與背牆加入碰撞箱（留出正前方門洞讓主角能走進去）
addColliderBox(ARCADE_POS.x - (DOOR_W / 2 + sideWallW / 2), ARCADE_POS.z, sideWallW, ARCADE_D);
addColliderBox(ARCADE_POS.x + (DOOR_W / 2 + sideWallW / 2), ARCADE_POS.z, sideWallW, ARCADE_D);
addColliderBox(ARCADE_POS.x, ARCADE_POS.z - ARCADE_D / 2 + 0.2, ARCADE_W, 0.4);

// 電玩店門口世界座標（距離此點 2 公尺內提示「按 E 開門」）
const DOOR_WORLD_POS = new THREE.Vector3(
  ARCADE_POS.x,
  0,
  ARCADE_POS.z + ARCADE_D / 2 + 0.6
);

/* ============================================================================
 * 6. 8 棵樹（圓柱樹幹 + 圓錐/球體樹冠）
 * ============================================================================ */
const trunkMat = new THREE.MeshStandardMaterial({ color: 0x795548, roughness: 0.9 });
const crownMat = new THREE.MeshStandardMaterial({ color: 0x2e7d32, roughness: 0.8 });

function createTree(x, z, scale = 1) {
  const tree = new THREE.Group();
  tree.position.set(x, 0, z);
  tree.scale.setScalar(scale);

  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.36, 1.8, 8), trunkMat);
  trunk.position.y = 0.9;
  trunk.castShadow = true;
  tree.add(trunk);

  const crown = new THREE.Mesh(new THREE.ConeGeometry(1.45, 3.0, 8), crownMat);
  crown.position.y = 3.1;
  crown.castShadow = true;
  tree.add(crown);

  scene.add(tree);
  addColliderBox(x, z, 0.8 * scale, 0.8 * scale);
}

const treeCoords = [
  [-16, -4, 1.0],
  [-5, -15, 1.1],
  [5, -15, 0.95],
  [16, -4, 1.05],
  [-16, 4, 1.0],
  [-5, 15, 1.1],
  [5.2, 5.5, 0.9],
  [16.5, 4.5, 1.0],
];
treeCoords.forEach(([tx, tz, s]) => createTree(tx, tz, s));

/* ============================================================================
 * 7. 主角模型（方塊身體、球形頭、圓柱手腳、紅色帽子）
 * ============================================================================ */
const heroRoot = new THREE.Group();
// 初始站在十字道路附近，方便一眼看到小鎮、電玩店招牌與主角
heroRoot.position.set(2.5, 0, 12.5);
heroRoot.rotation.y = Math.PI; // 面向北方（-Z）
scene.add(heroRoot);

// 身體高度設定：腳高 0.65，身體高 0.95，頭半徑 0.42
const LEG_LEN = 0.65;
const BODY_H = 0.95;

// 軀幹容器（方便慶祝時整個人跳起來）
const heroBodyRig = new THREE.Group();
heroRoot.add(heroBodyRig);

// 方塊身體
const torsoMesh = new THREE.Mesh(
  new THREE.BoxGeometry(0.85, BODY_H, 0.5),
  new THREE.MeshStandardMaterial({ color: 0x3a86ff, roughness: 0.6 })
);
torsoMesh.position.y = LEG_LEN + BODY_H / 2;
torsoMesh.castShadow = true;
heroBodyRig.add(torsoMesh);

// 球形頭
const headMesh = new THREE.Mesh(
  new THREE.SphereGeometry(0.42, 16, 16),
  new THREE.MeshStandardMaterial({ color: 0xffd1a9, roughness: 0.6 })
);
headMesh.position.y = LEG_LEN + BODY_H + 0.44;
headMesh.castShadow = true;
heroBodyRig.add(headMesh);

// 紅色帽子（帽頂 + 帽舌）
const hatMat = new THREE.MeshStandardMaterial({ color: 0xe63946, roughness: 0.5 });
const hatDome = new THREE.Mesh(
  new THREE.SphereGeometry(0.45, 16, 12, 0, Math.PI * 2, 0, Math.PI * 0.55),
  hatMat
);
hatDome.position.set(0, LEG_LEN + BODY_H + 0.48, 0);
hatDome.castShadow = true;
heroBodyRig.add(hatDome);

const hatBrim = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.07, 0.35), hatMat);
hatBrim.position.set(0, LEG_LEN + BODY_H + 0.5, 0.34);
heroBodyRig.add(hatBrim);

// 圓柱手臂（以肩膀為樞紐，方便走路擺動與過關舉起雙手）
const armGeo = new THREE.CylinderGeometry(0.13, 0.12, 0.72, 10);
const armMat = new THREE.MeshStandardMaterial({ color: 0xffd1a9, roughness: 0.65 });

const leftArmPivot = new THREE.Group();
leftArmPivot.position.set(-0.56, LEG_LEN + BODY_H - 0.12, 0);
const leftArmMesh = new THREE.Mesh(armGeo, armMat);
leftArmMesh.position.y = -0.32;
leftArmMesh.castShadow = true;
leftArmPivot.add(leftArmMesh);
heroBodyRig.add(leftArmPivot);

const rightArmPivot = new THREE.Group();
rightArmPivot.position.set(0.56, LEG_LEN + BODY_H - 0.12, 0);
const rightArmMesh = new THREE.Mesh(armGeo, armMat);
rightArmMesh.position.y = -0.32;
rightArmMesh.castShadow = true;
rightArmPivot.add(rightArmMesh);
heroBodyRig.add(rightArmPivot);

// 圓柱腿部（以髖關節為樞紐，方便走路前後擺動）
const legGeo = new THREE.CylinderGeometry(0.15, 0.14, LEG_LEN, 10);
const legMat = new THREE.MeshStandardMaterial({ color: 0x2b2d42, roughness: 0.75 });

const leftLegPivot = new THREE.Group();
leftLegPivot.position.set(-0.22, LEG_LEN, 0);
const leftLegMesh = new THREE.Mesh(legGeo, legMat);
leftLegMesh.position.y = -LEG_LEN / 2;
leftLegMesh.castShadow = true;
leftLegPivot.add(leftLegMesh);
heroBodyRig.add(leftLegPivot);

const rightLegPivot = new THREE.Group();
rightLegPivot.position.set(0.22, LEG_LEN, 0);
const rightLegMesh = new THREE.Mesh(legGeo, legMat);
rightLegMesh.position.y = -LEG_LEN / 2;
rightLegMesh.castShadow = true;
rightLegPivot.add(rightLegMesh);
heroBodyRig.add(rightLegPivot);

/* ============================================================================
 * 8. 輸入控制（鍵盤方向鍵 / WASD / E + 手機觸控按鈕）
 * ============================================================================ */
const keysPressed = new Set();
const touchDirs = { up: false, down: false, left: false, right: false };

// 偵測是否為觸控裝置或窄螢幕手機模式
function syncMobileModeClass() {
  const isTouch = "ontouchstart" in window || navigator.maxTouchPoints > 0;
  const isSmallScreen = window.innerWidth <= 900;
  document.body.classList.toggle("mobile-mode", isTouch || isSmallScreen);
}
syncMobileModeClass();

// 遊戲狀態機：
// "exploring" -> 自由走動
// "entering"  -> 開門並自動走進電玩店
// "playing"   -> 遊戲 iframe 進行中
// "exiting"   -> 從電玩店跑出來、跳一下舉起雙手並顯示得分橫幅
let gameState = "exploring";
let doorTargetAngle = 0; // 0 為關門，約 -Math.PI * 0.55 為向外轉開
let walkPhase = 0;
let celebrateTimer = 0;
let bannerTimeoutId = null;

const fadeOverlay = document.getElementById("fade-overlay");
const promptBox = document.getElementById("prompt-box");
const clearBanner = document.getElementById("clear-banner");
const gameFrameWrapper = document.getElementById("game-frame-wrapper");
const gameIframe = document.getElementById("game-iframe");

// 取得目前距離電玩店門口的距離
function getDistanceToDoor() {
  const dx = heroRoot.position.x - DOOR_WORLD_POS.x;
  const dz = heroRoot.position.z - DOOR_WORLD_POS.z;
  return Math.hypot(dx, dz);
}

// 觸發開門並走進電玩店
function startEnterArcade() {
  if (gameState !== "exploring") return;
  if (getDistanceToDoor() > 2.0) return;

  gameState = "entering";
  promptBox.textContent = "正在開門走進 GAME 電玩店...";
  promptBox.classList.remove("highlight");

  // 1. 門繞著門邊向外轉開
  doorTargetAngle = -Math.PI * 0.55;

  // 2. 主角轉向門內並往前走進店裡
  const targetX = ARCADE_POS.x;
  const targetZ = ARCADE_POS.z + 0.4;

  const walkIntoShop = () => {
    const dx = targetX - heroRoot.position.x;
    const dz = targetZ - heroRoot.position.z;
    const dist = Math.hypot(dx, dz);

    if (dist > 0.12) {
      const step = Math.min(dist, 0.08);
      heroRoot.position.x += (dx / dist) * step;
      heroRoot.position.z += (dz / dist) * step;
      heroRoot.rotation.y = Math.atan2(dx, dz);
      walkPhase += 0.25;
      animateLimbs(walkPhase, false);
      requestAnimationFrame(walkIntoShop);
    } else {
      // 3. 畫面變黑後載入 game/index.html 並讓遊戲取得鍵盤焦點
      fadeOverlay.classList.add("active");
      setTimeout(() => {
        gameState = "playing";
        gameFrameWrapper.classList.add("active");
        gameIframe.onload = () => {
          try {
            gameIframe.contentWindow.focus();
          } catch (_) {
            // 若同源皆可正常取得焦點
          }
          gameIframe.focus();
        };
        gameIframe.src = "game/index.html";
      }, 360);
    }
  };

  setTimeout(walkIntoShop, 260);
}

// 監聽鍵盤按下
window.addEventListener("keydown", (e) => {
  if (gameState === "playing") return; // 遊戲進行中交由 iframe 處理鍵盤

  const code = e.code;
  if (
    ["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", "KeyW", "KeyA", "KeyS", "KeyD", "KeyE"].includes(
      code
    )
  ) {
    e.preventDefault();
  }

  keysPressed.add(code);

  if (code === "KeyE" && gameState === "exploring") {
    startEnterArcade();
  }
});

// 監聽鍵盤放開
window.addEventListener("keyup", (e) => {
  keysPressed.delete(e.code);
});

// 視窗失焦時清空按鍵狀態，避免卡鍵
window.addEventListener("blur", () => {
  keysPressed.clear();
  touchDirs.up = false;
  touchDirs.down = false;
  touchDirs.left = false;
  touchDirs.right = false;
});

// 手機方向按鈕事件綁定
document.querySelectorAll(".pad-btn").forEach((btn) => {
  const dir = btn.dataset.dir;

  const pressDir = (ev) => {
    ev.preventDefault();
    touchDirs[dir] = true;
    btn.classList.add("pressed");
  };

  const releaseDir = (ev) => {
    ev.preventDefault();
    touchDirs[dir] = false;
    btn.classList.remove("pressed");
  };

  btn.addEventListener("pointerdown", pressDir);
  btn.addEventListener("pointerup", releaseDir);
  btn.addEventListener("pointerleave", releaseDir);
  btn.addEventListener("pointercancel", releaseDir);
});

// 手機圓形 E 互動按鈕
const btnInteract = document.getElementById("btn-interact");
btnInteract.addEventListener("pointerpointerdown", () => {});
btnInteract.addEventListener("pointerdown", (ev) => {
  ev.preventDefault();
  btnInteract.classList.add("pressed");
  if (gameState === "exploring") {
    startEnterArcade();
  }
});
btnInteract.addEventListener("pointerup", (ev) => {
  ev.preventDefault();
  btnInteract.classList.remove("pressed");
});
btnInteract.addEventListener("pointerleave", () => btnInteract.classList.remove("pressed"));
btnInteract.addEventListener("pointercancel", () => btnInteract.classList.remove("pressed"));

/* ============================================================================
 * 9. 接收 p5.js 遊戲過關 postMessage（{ type: "game-cleared", score }）
 * ============================================================================ */
window.addEventListener("message", (event) => {
  const data = event.data;
  if (!data || data.type !== "game-cleared") return;

  const score = typeof data.score === "number" ? data.score : 0;

  // 1. 關閉遊戲 iframe
  gameFrameWrapper.classList.remove("active");
  gameIframe.src = "about:blank";

  // 2. 顯示上方闖關完成橫幅
  clearBanner.textContent = `闖關完成！得分 ${score} / 3`;
  clearBanner.classList.add("show");
  if (bannerTimeoutId) clearTimeout(bannerTimeoutId);
  bannerTimeoutId = setTimeout(() => {
    clearBanner.classList.remove("show");
  }, 4500);

  // 3. 將主角放在門內準備往外跑，並淡出黑幕
  gameState = "exiting";
  doorTargetAngle = -Math.PI * 0.55;
  heroRoot.position.set(ARCADE_POS.x, 0, ARCADE_POS.z + 0.5);
  heroRoot.rotation.y = 0; // 面向南方（+Z，門外方向）
  fadeOverlay.classList.remove("active");

  // 4. 主角從門裡往外跑，跑到門外後跳一下並舉起雙手
  const exitTargetZ = ARCADE_POS.z + ARCADE_D / 2 + 1.5;
  let reachedOutside = false;
  celebrateTimer = 0;

  const runOutStep = () => {
    if (gameState !== "exiting") return;

    if (!reachedOutside) {
      heroRoot.position.z += 0.09;
      walkPhase += 0.32;
      animateLimbs(walkPhase, false);

      if (heroRoot.position.z >= exitTargetZ) {
        reachedOutside = true;
        celebrateTimer = 0;
      }
      requestAnimationFrame(runOutStep);
      return;
    }

    // 跳一下並舉起雙手（約 1.1 秒）
    celebrateTimer += 0.025;
    const jumpProgress = Math.min(celebrateTimer / 0.55, 1);
    const jumpHeight = Math.sin(jumpProgress * Math.PI) * 1.05;
    heroBodyRig.position.y = jumpHeight;

    // 雙手向上舉起
    leftArmPivot.rotation.x = -Math.PI * 0.88;
    rightArmPivot.rotation.x = -Math.PI * 0.88;
    leftLegPivot.rotation.x = 0;
    rightLegPivot.rotation.x = 0;

    if (celebrateTimer < 1.1) {
      requestAnimationFrame(runOutStep);
    } else {
      // 恢復站姿、關門並回到可自由走動狀態
      heroBodyRig.position.y = 0;
      leftArmPivot.rotation.x = 0;
      rightArmPivot.rotation.x = 0;
      doorTargetAngle = 0;
      gameState = "exploring";
    }
  };

  requestAnimationFrame(runOutStep);
});

/* ============================================================================
 * 10. 主角肢體動畫、相機跟隨與主迴圈
 * ============================================================================ */
function animateLimbs(phase, isMoving) {
  if (!isMoving) {
    leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, 0.25);
    rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, 0.25);
    leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, 0.25);
    rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, 0.25);
    return;
  }

  const swing = Math.sin(phase) * 0.65;
  leftLegPivot.rotation.x = swing;
  rightLegPivot.rotation.x = -swing;
  // 手臂與對側腳反向自然擺動
  leftArmPivot.rotation.x = -swing * 0.85;
  rightArmPivot.rotation.x = swing * 0.85;
}

function updateExploringMovement() {
  // 計算輸入方向向量（螢幕畫面：上/W 為 -Z，下/S 為 +Z，左/A 為 -X，右/D 為 +X）
  let moveX = 0;
  let moveZ = 0;

  if (keysPressed.has("ArrowUp") || keysPressed.has("KeyW") || touchDirs.up) moveZ -= 1;
  if (keysPressed.has("ArrowDown") || keysPressed.has("KeyS") || touchDirs.down) moveZ += 1;
  if (keysPressed.has("ArrowLeft") || keysPressed.has("KeyA") || touchDirs.left) moveX -= 1;
  if (keysPressed.has("ArrowRight") || keysPressed.has("KeyD") || touchDirs.right) moveX += 1;

  const isMoving = moveX !== 0 || moveZ !== 0;

  if (isMoving) {
    const len = Math.hypot(moveX, moveZ);
    const nx = moveX / len;
    const nz = moveZ / len;
    const speed = 0.11;

    const tryX = heroRoot.position.x + nx * speed;
    const tryZ = heroRoot.position.z + nz * speed;

    // 分軸碰撞檢測：撞到房子或邊界會停住，沿可走方向滑動
    if (!isBlocked(tryX, heroRoot.position.z)) {
      heroRoot.position.x = tryX;
    }
    if (!isBlocked(heroRoot.position.x, tryZ)) {
      heroRoot.position.z = tryZ;
    }

    // 主角面向移動方向
    heroRoot.rotation.y = Math.atan2(nx, nz);

    // 走路時手腳擺動
    walkPhase += 0.24;
    animateLimbs(walkPhase, true);
  } else {
    animateLimbs(0, false);
  }

  // 檢查是否靠近電玩店門口 2 公尺內
  if (getDistanceToDoor() <= 2.0) {
    promptBox.textContent = "按 E 開門";
    promptBox.classList.add("highlight");
  } else {
    promptBox.textContent = "使用方向鍵或 WASD 移動";
    promptBox.classList.remove("highlight");
  }
}

function updateCamera() {
  // 相機跟在主角後上方（依照主角目前朝向後方拉出距離，並抬高 5.2 公尺）
  const backDist = 7.5;
  const heightOffset = 5.2;
  const yaw = heroRoot.rotation.y;

  const desiredX = heroRoot.position.x - Math.sin(yaw) * backDist;
  const desiredZ = heroRoot.position.z - Math.cos(yaw) * backDist;
  const desiredY = heroRoot.position.y + heightOffset;

  camera.position.lerp(new THREE.Vector3(desiredX, desiredY, desiredZ), 0.12);
  camera.lookAt(heroRoot.position.x, heroRoot.position.y + 1.4, heroRoot.position.z);
}

function animate() {
  requestAnimationFrame(animate);

  // 門軸平滑轉開或關上
  doorPivot.rotation.y = THREE.MathUtils.lerp(doorPivot.rotation.y, doorTargetAngle, 0.14);

  if (gameState === "exploring") {
    updateExploringMovement();
  }

  updateCamera();
  renderer.render(scene, camera);
}

// 視窗大小改變時更新相機比例與渲染器尺寸
window.addEventListener("resize", () => {
  syncMobileModeClass();
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

animate();
```
:::
:::info
**style.css**
```css=
/* 全域重設與全螢幕鎖定 */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  user-select: none;
  -webkit-user-select: none;
  -webkit-touch-callout: none;
}

html,
body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  background-color: #141824;
  font-family: "Microsoft JhengHei", "PingFang TC", "Noto Sans TC", sans-serif;
}

/* 3D 場景全螢幕容器 */
#scene-container {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

/* 進店／出店的黑幕過渡 */
#fade-overlay {
  position: fixed;
  inset: 0;
  background-color: #000000;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.35s ease;
  z-index: 20;
}

#fade-overlay.active {
  opacity: 1;
}

/* 畫面上方中央：闖關完成橫幅 */
#clear-banner {
  position: fixed;
  top: 24px;
  left: 50%;
  transform: translate(-50%, -140%);
  padding: 12px 28px;
  border-radius: 999px;
  background: linear-gradient(135deg, rgba(255, 45, 149, 0.95), rgba(112, 46, 255, 0.95));
  color: #ffffff;
  font-size: 20px;
  font-weight: 700;
  letter-spacing: 1px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45), 0 0 20px rgba(255, 45, 149, 0.6);
  opacity: 0;
  pointer-events: none;
  transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.3s ease;
  z-index: 15;
  white-space: nowrap;
}

#clear-banner.show {
  transform: translate(-50%, 0);
  opacity: 1;
}

/* 提示文字（預設：畫面下方中央） */
#prompt-box {
  position: fixed;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  padding: 10px 22px;
  border-radius: 12px;
  background-color: rgba(18, 20, 32, 0.82);
  border: 1px solid rgba(255, 255, 255, 0.22);
  color: #ffffff;
  font-size: 16px;
  font-weight: 600;
  letter-spacing: 0.5px;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
  z-index: 12;
  pointer-events: none;
  text-align: center;
  white-space: nowrap;
}

/* 互動提示強調樣式（例如靠近電玩店門口的「按 E 開門」） */
#prompt-box.highlight {
  background-color: rgba(255, 45, 149, 0.92);
  border-color: #ffd6eb;
  box-shadow: 0 0 20px rgba(255, 45, 149, 0.75);
}

/* 手機操作按鈕（預設隱藏，手機或窄螢幕 / 觸控模式顯示） */
#mobile-controls {
  display: none;
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 14;
}

.ctrl-btn {
  pointer-events: auto;
  border: 2px solid rgba(255, 255, 255, 0.45);
  background-color: rgba(20, 24, 38, 0.72);
  color: #ffffff;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.4);
  touch-action: none;
  transition: transform 0.08s ease, background-color 0.12s ease;
}

.ctrl-btn:active,
.ctrl-btn.pressed {
  transform: scale(0.93);
  background-color: rgba(255, 45, 149, 0.85);
}

/* 左下角方向鍵區塊 */
#dpad {
  position: fixed;
  left: 22px;
  bottom: 22px;
  width: 156px;
  height: 156px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(3, 1fr);
  gap: 6px;
}

.pad-btn {
  width: 100%;
  height: 100%;
  border-radius: 12px;
  font-size: 20px;
}

.pad-btn[data-dir="up"] {
  grid-column: 2;
  grid-row: 1;
}

.pad-btn[data-dir="left"] {
  grid-column: 1;
  grid-row: 2;
}

.pad-btn[data-dir="right"] {
  grid-column: 3;
  grid-row: 2;
}

.pad-btn[data-dir="down"] {
  grid-column: 2;
  grid-row: 3;
}

/* 右下角圓形 E 按鈕 */
.action-btn {
  position: fixed;
  right: 26px;
  bottom: 34px;
  width: 78px;
  height: 78px;
  border-radius: 50%;
  font-size: 26px;
  background-color: rgba(112, 46, 255, 0.85);
}

/* 手機模式（螢幕寬度 <= 900px 或由 JS 加上 .mobile-mode） */
body.mobile-mode #mobile-controls,
@media (max-width: 900px) {
  #mobile-controls {
    display: block;
  }

  /* 手機模式下提示文字改放畫面上方，避免被下方按鈕擋住 */
  #prompt-box {
    top: 18px;
    bottom: auto;
    font-size: 14px;
    padding: 8px 16px;
  }

  #clear-banner {
    top: 64px;
    font-size: 16px;
    padding: 10px 20px;
  }
}

/* 遊戲全螢幕 iframe 遮罩層 */
#game-frame-wrapper {
  display: none;
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  background-color: #000000;
  z-index: 30;
}

#game-frame-wrapper.active {
  display: block;
}

#game-iframe {
  width: 100%;
  height: 100%;
  border: none;
  display: block;
}
```
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 需求卡｜結果：成功｜2026/12/17 14:55:34

:::success
```tex!
我想要豐富一點 新增更多店家 然後自然造景也更多

【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
```javascript=
import * as THREE from "three";

/* ============================================================================
 * 1. 場景、相機與渲染器初始化
 * ============================================================================ */
const container = document.getElementById("scene-container");
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb); // 晴空藍背景
scene.fog = new THREE.Fog(0x87ceeb, 44, 100); // 遠景淡霧

const camera = new THREE.PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.1,
  180
);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
container.appendChild(renderer.domElement);

/* ============================================================================
 * 2. 燈光設定（環境光 + 平行光陰影）
 * ============================================================================ */
const ambientLight = new THREE.AmbientLight(0xffffff, 0.75);
scene.add(ambientLight);

const dirLight = new THREE.DirectionalLight(0xfff7e6, 1.15);
dirLight.position.set(20, 32, 18);
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 1024;
dirLight.shadow.mapSize.height = 1024;
dirLight.shadow.camera.near = 2;
dirLight.shadow.camera.far = 90;
const d = 30;
dirLight.shadow.camera.left = -d;
dirLight.shadow.camera.right = d;
dirLight.shadow.camera.top = d;
dirLight.shadow.camera.bottom = -d;
scene.add(dirLight);

/* ============================================================================
 * 3. 3D 島嶼底座、40×40 草地與十字道路
 * ============================================================================ */
const TOWN_SIZE = 40; // 小鎮草地邊長 40 公尺（x 與 z 範圍為 -20 ~ +20）
const HALF_TOWN = TOWN_SIZE / 2;

// 沙灘與岩盤島嶼底座
const sandIsland = new THREE.Mesh(
  new THREE.BoxGeometry(TOWN_SIZE + 4.8, 0.7, TOWN_SIZE + 4.8),
  new THREE.MeshStandardMaterial({ color: 0xf4d58d, roughness: 0.9 })
);
sandIsland.position.set(0, -0.55, 0);
sandIsland.receiveShadow = true;
scene.add(sandIsland);

const rockBase = new THREE.Mesh(
  new THREE.BoxGeometry(TOWN_SIZE + 2.6, 1.3, TOWN_SIZE + 2.6),
  new THREE.MeshStandardMaterial({ color: 0x6c757d, roughness: 0.95 })
);
rockBase.position.set(0, -1.5, 0);
scene.add(rockBase);

// 40×40 草地面
const grassMesh = new THREE.Mesh(
  new THREE.BoxGeometry(TOWN_SIZE, 0.4, TOWN_SIZE),
  new THREE.MeshStandardMaterial({ color: 0x4caf50, roughness: 0.9 })
);
grassMesh.position.set(0, -0.2, 0);
grassMesh.receiveShadow = true;
scene.add(grassMesh);

// 十字道路（深灰柏油路）
const roadMat = new THREE.MeshStandardMaterial({ color: 0x373a40, roughness: 0.85 });
const roadWidth = 5.2;

const roadEW = new THREE.Mesh(new THREE.BoxGeometry(TOWN_SIZE, 0.06, roadWidth), roadMat);
roadEW.position.set(0, 0.03, 0);
roadEW.receiveShadow = true;
scene.add(roadEW);

const roadNS = new THREE.Mesh(new THREE.BoxGeometry(roadWidth, 0.06, TOWN_SIZE), roadMat);
roadNS.position.set(0, 0.03, 0);
roadNS.receiveShadow = true;
scene.add(roadNS);

// 十字路口黃色虛線標記
const lineMat = new THREE.MeshStandardMaterial({ color: 0xffe066, roughness: 0.6 });
for (let pos = -16; pos <= 16; pos += 4) {
  if (Math.abs(pos) < 3.5) continue;
  const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.07, 0.16), lineMat);
  dashEW.position.set(pos, 0.035, 0);
  scene.add(dashEW);

  const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.07, 1.6), lineMat);
  dashNS.position.set(0, 0.035, pos);
  scene.add(dashNS);
}

/* ============================================================================
 * 4. 碰撞箱系統（避免主角、路人與動物穿過建築、池塘或走出小鎮）
 * ============================================================================ */
const colliders = [];

function addColliderBox(centerX, centerZ, width, depth) {
  colliders.push({
    minX: centerX - width / 2,
    maxX: centerX + width / 2,
    minZ: centerZ - depth / 2,
    maxZ: centerZ + depth / 2,
  });
}

function isBlocked(nextX, nextZ, radius = 0.55) {
  const limit = HALF_TOWN - radius - 0.25;
  if (nextX < -limit || nextX > limit || nextZ < -limit || nextZ > limit) {
    return true;
  }

  for (const box of colliders) {
    const closestX = Math.max(box.minX, Math.min(nextX, box.maxX));
    const closestZ = Math.max(box.minZ, Math.min(nextZ, box.maxZ));
    const dx = nextX - closestX;
    const dz = nextZ - closestZ;
    if (dx * dx + dz * dz < radius * radius) {
      return true;
    }
  }
  return false;
}

/* ============================================================================
 * 5. 招牌貼圖小工具（使用 CanvasTexture，無外部圖片）
 * ============================================================================ */
function makeSignTexture(text, bgColor, borderColor, textColor, glowColor = null) {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 160;
  const ctx = canvas.getContext("2d");

  ctx.fillStyle = bgColor;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  ctx.strokeStyle = borderColor;
  ctx.lineWidth = 10;
  ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);

  ctx.fillStyle = textColor;
  if (glowColor) {
    ctx.shadowColor = glowColor;
    ctx.shadowBlur = 22;
  }
  ctx.font = "bold 54px 'Microsoft JhengHei', 'Noto Sans TC', sans-serif";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.fillText(text, canvas.width / 2, canvas.height / 2 + 2);

  const tex = new THREE.CanvasTexture(canvas);
  tex.colorSpace = THREE.SRGBColorSpace;
  return tex;
}

/* ============================================================================
 * 6. 店家與民宅（3 棟民宅 + 咖啡廳 + 麵包坊 + 便利商店 + GAME 電玩店）
 * ============================================================================ */
function createHouse({ x, z, width, height, depth, wallColor, roofColor, rotateY = 0 }) {
  const houseGroup = new THREE.Group();
  houseGroup.position.set(x, 0, z);
  houseGroup.rotation.y = rotateY;

  const wallMesh = new THREE.Mesh(
    new THREE.BoxGeometry(width, height, depth),
    new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
  );
  wallMesh.position.y = height / 2;
  wallMesh.castShadow = true;
  wallMesh.receiveShadow = true;
  houseGroup.add(wallMesh);

  const roofHeight = Math.min(width, depth) * 0.62;
  const roofRadius = Math.hypot(width / 2, depth / 2) * 1.04;
  const roofMesh = new THREE.Mesh(
    new THREE.ConeGeometry(roofRadius, roofHeight, 4),
    new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.7 })
  );
  roofMesh.position.y = height + roofHeight / 2;
  roofMesh.rotation.y = Math.PI / 4;
  roofMesh.castShadow = true;
  houseGroup.add(roofMesh);

  const winMat = new THREE.MeshStandardMaterial({ color: 0xfff3b0, roughness: 0.3 });
  const winLeft = new THREE.Mesh(new THREE.BoxGeometry(1.0, 1.0, 0.14), winMat);
  winLeft.position.set(-width * 0.26, height * 0.56, depth / 2 + 0.05);
  houseGroup.add(winLeft);

  const winRight = new THREE.Mesh(new THREE.BoxGeometry(1.0, 1.0, 0.14), winMat);
  winRight.position.set(width * 0.26, height * 0.56, depth / 2 + 0.05);
  houseGroup.add(winRight);

  scene.add(houseGroup);

  const cos = Math.abs(Math.cos(rotateY));
  const sin = Math.abs(Math.sin(rotateY));
  addColliderBox(x, z, width * cos + depth * sin, width * sin + depth * cos);
  return houseGroup;
}

// 通用街邊店家（含遮雨棚與招牌）
function createShop({
  x,
  z,
  width,
  height,
  depth,
  wallColor,
  roofColor,
  awningColor,
  signText,
  signBg,
  signBorder,
  signColor,
  rotateY = 0,
}) {
  const shop = createHouse({ x, z, width, height, depth, wallColor, roofColor, rotateY });

  // 遮雨棚
  const awning = new THREE.Mesh(
    new THREE.BoxGeometry(width * 0.88, 0.18, 1.15),
    new THREE.MeshStandardMaterial({ color: awningColor, roughness: 0.65 })
  );
  awning.position.set(0, height * 0.62, depth / 2 + 0.5);
  awning.rotation.x = 0.22;
  awning.castShadow = true;
  shop.add(awning);

  // 門口裝飾
  const shopDoor = new THREE.Mesh(
    new THREE.BoxGeometry(1.15, 2.0, 0.16),
    new THREE.MeshStandardMaterial({ color: 0x5c3d2e, roughness: 0.6 })
  );
  shopDoor.position.set(0, 1.0, depth / 2 + 0.04);
  shop.add(shopDoor);

  // 店面招牌
  const tex = makeSignTexture(signText, signBg, signBorder, signColor);
  const sign = new THREE.Mesh(
    new THREE.BoxGeometry(width * 0.84, 1.05, 0.24),
    new THREE.MeshStandardMaterial({ map: tex, roughness: 0.35 })
  );
  sign.position.set(0, height + 0.45, depth / 2 + 0.12);
  shop.add(sign);

  return shop;
}

// 左上方區塊：暖橘民宅 + 咖啡廳
createHouse({
  x: -14.2,
  z: -14.0,
  width: 4.8,
  height: 3.4,
  depth: 4.5,
  wallColor: 0xf4a261,
  roofColor: 0xb53737,
});

createShop({
  x: -7.5,
  z: -9.5,
  width: 5.0,
  height: 3.4,
  depth: 4.6,
  wallColor: 0xd4a373,
  roofColor: 0x5c3d2e,
  awningColor: 0xbc6c25,
  signText: "CAFE 咖啡廳",
  signBg: "#3d2618",
  signBorder: "#f4a261",
  signColor: "#fff1d6",
});

// 右上方區塊：水藍民宅 + 便利商店
createHouse({
  x: 14.5,
  z: -14.2,
  width: 4.6,
  height: 3.3,
  depth: 4.4,
  wallColor: 0x6ec6ca,
  roofColor: 0x2b5b84,
});

createShop({
  x: 8.2,
  z: -9.2,
  width: 5.2,
  height: 3.5,
  depth: 4.6,
  wallColor: 0xeaf4f4,
  roofColor: 0x1d7874,
  awningColor: 0x00a8e8,
  signText: "MART 便利商店",
  signBg: "#003049",
  signBorder: "#00d4ff",
  signColor: "#ffffff",
});

// 左下方區塊：鵝黃民宅 + 麵包坊
createHouse({
  x: -14.2,
  z: 14.0,
  width: 4.8,
  height: 3.4,
  depth: 4.6,
  wallColor: 0xf7dc6f,
  roofColor: 0x5d8a4e,
});

createShop({
  x: -7.8,
  z: 9.8,
  width: 5.0,
  height: 3.3,
  depth: 4.6,
  wallColor: 0xffddd2,
  roofColor: 0xc97b63,
  awningColor: 0xe29578,
  signText: "BAKERY 麵包坊",
  signBg: "#5c2e2e",
  signBorder: "#ffb4a2",
  signColor: "#fff5f2",
});

// 右下方區塊：深紫色大房子「GAME 電玩店」（可開門進入 p5.js 遊戲）
const ARCADE_POS = { x: 11, z: 9.5 };
const ARCADE_W = 7.4;
const ARCADE_H = 4.5;
const ARCADE_D = 6.4;
const DOOR_W = 1.6;
const DOOR_H = 2.5;

const arcadeGroup = new THREE.Group();
arcadeGroup.position.set(ARCADE_POS.x, 0, ARCADE_POS.z);
scene.add(arcadeGroup);

const purpleMat = new THREE.MeshStandardMaterial({
  color: 0x3b1566,
  roughness: 0.65,
});

const sideWallW = (ARCADE_W - DOOR_W) / 2;

const leftWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, ARCADE_H, ARCADE_D), purpleMat);
leftWall.position.set(-(DOOR_W / 2 + sideWallW / 2), ARCADE_H / 2, 0);
leftWall.castShadow = true;
leftWall.receiveShadow = true;
arcadeGroup.add(leftWall);

const rightWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, ARCADE_H, ARCADE_D), purpleMat);
rightWall.position.set(DOOR_W / 2 + sideWallW / 2, ARCADE_H / 2, 0);
rightWall.castShadow = true;
rightWall.receiveShadow = true;
arcadeGroup.add(rightWall);

const topLintelH = ARCADE_H - DOOR_H;
const topLintel = new THREE.Mesh(new THREE.BoxGeometry(DOOR_W, topLintelH, ARCADE_D), purpleMat);
topLintel.position.set(0, DOOR_H + topLintelH / 2, 0);
topLintel.castShadow = true;
topLintel.receiveShadow = true;
arcadeGroup.add(topLintel);

const interiorFloor = new THREE.Mesh(
  new THREE.BoxGeometry(ARCADE_W - 0.4, 0.08, ARCADE_D - 0.4),
  new THREE.MeshStandardMaterial({ color: 0x1e1035, roughness: 0.8 })
);
interiorFloor.position.set(0, 0.04, 0);
arcadeGroup.add(interiorFloor);

const backWall = new THREE.Mesh(
  new THREE.BoxGeometry(ARCADE_W - 0.2, ARCADE_H - 0.1, 0.3),
  new THREE.MeshStandardMaterial({ color: 0x260d44, roughness: 0.8 })
);
backWall.position.set(0, ARCADE_H / 2, -ARCADE_D / 2 + 0.2);
arcadeGroup.add(backWall);

const arcadeRoofH = 2.8;
const arcadeRoofR = Math.hypot(ARCADE_W / 2, ARCADE_D / 2) * 1.05;
const arcadeRoof = new THREE.Mesh(
  new THREE.ConeGeometry(arcadeRoofR, arcadeRoofH, 4),
  new THREE.MeshStandardMaterial({ color: 0x220a3d, roughness: 0.65 })
);
arcadeRoof.position.set(0, ARCADE_H + arcadeRoofH / 2, 0);
arcadeRoof.rotation.y = Math.PI / 4;
arcadeRoof.castShadow = true;
arcadeGroup.add(arcadeRoof);

// 電玩店霓虹粉紅字招牌（CanvasTexture）
const arcadeSignTex = makeSignTexture("GAME 電玩店", "#160626", "#ff2d95", "#ff5ec4", "#ff2d95");
const signMesh = new THREE.Mesh(
  new THREE.BoxGeometry(5.6, 1.5, 0.35),
  new THREE.MeshStandardMaterial({
    map: arcadeSignTex,
    emissiveMap: arcadeSignTex,
    emissive: new THREE.Color(0xff4da6),
    emissiveIntensity: 0.65,
    roughness: 0.3,
  })
);
signMesh.position.set(0, ARCADE_H + 0.95, ARCADE_D / 2 - 0.4);
arcadeGroup.add(signMesh);

// 門樞紐放在門框左側邊緣，讓門繞著門邊向外轉開
const doorPivot = new THREE.Group();
doorPivot.position.set(-DOOR_W / 2, 0, ARCADE_D / 2);
arcadeGroup.add(doorPivot);

const doorMesh = new THREE.Mesh(
  new THREE.BoxGeometry(DOOR_W - 0.1, DOOR_H, 0.18),
  new THREE.MeshStandardMaterial({
    color: 0x9b5de5,
    emissive: 0x3a0ca3,
    emissiveIntensity: 0.3,
    roughness: 0.4,
  })
);
doorMesh.position.set(DOOR_W / 2, DOOR_H / 2, 0);
doorMesh.castShadow = true;
doorPivot.add(doorMesh);

addColliderBox(ARCADE_POS.x - (DOOR_W / 2 + sideWallW / 2), ARCADE_POS.z, sideWallW, ARCADE_D);
addColliderBox(ARCADE_POS.x + (DOOR_W / 2 + sideWallW / 2), ARCADE_POS.z, sideWallW, ARCADE_D);
addColliderBox(ARCADE_POS.x, ARCADE_POS.z - ARCADE_D / 2 + 0.2, ARCADE_W, 0.4);

const DOOR_WORLD_POS = new THREE.Vector3(
  ARCADE_POS.x,
  0,
  ARCADE_POS.z + ARCADE_D / 2 + 0.6
);

/* ============================================================================
 * 7. 豐富自然造景（兩種樹木、小池塘＋石頭、灌木叢、花圃、長椅與路燈）
 * ============================================================================ */
const trunkMat = new THREE.MeshStandardMaterial({ color: 0x795548, roughness: 0.9 });
const pineMat = new THREE.MeshStandardMaterial({ color: 0x2e7d32, roughness: 0.8 });
const roundLeafMat = new THREE.MeshStandardMaterial({ color: 0x52b788, roughness: 0.8 });

// 松樹（圓錐樹冠）
function createPineTree(x, z, scale = 1) {
  const tree = new THREE.Group();
  tree.position.set(x, 0, z);
  tree.scale.setScalar(scale);

  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.34, 1.8, 8), trunkMat);
  trunk.position.y = 0.9;
  trunk.castShadow = true;
  tree.add(trunk);

  const crown = new THREE.Mesh(new THREE.ConeGeometry(1.4, 2.9, 8), pineMat);
  crown.position.y = 3.05;
  crown.castShadow = true;
  tree.add(crown);

  scene.add(tree);
  addColliderBox(x, z, 0.75 * scale, 0.75 * scale);
}

// 闊葉樹（球形樹冠）
function createRoundTree(x, z, scale = 1) {
  const tree = new THREE.Group();
  tree.position.set(x, 0, z);
  tree.scale.setScalar(scale);

  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.32, 1.9, 8), trunkMat);
  trunk.position.y = 0.95;
  trunk.castShadow = true;
  tree.add(trunk);

  const crown = new THREE.Mesh(new THREE.SphereGeometry(1.35, 12, 12), roundLeafMat);
  crown.position.y = 2.85;
  crown.castShadow = true;
  tree.add(crown);

  scene.add(tree);
  addColliderBox(x, z, 0.75 * scale, 0.75 * scale);
}

// 14 棵樹混搭環繞小鎮
const pineCoords = [
  [-17.2, -5.2, 1.0],
  [-4.2, -16.2, 1.1],
  [4.5, -16.0, 0.95],
  [17.2, -5.0, 1.05],
  [-17.2, 5.2, 1.0],
  [-4.5, 16.5, 1.05],
  [17.0, 4.8, 0.95],
  [17.2, 16.2, 1.1],
];
pineCoords.forEach(([x, z, s]) => createPineTree(x, z, s));

const roundTreeCoords = [
  [-16.8, -10.5, 0.92],
  [17.2, -10.5, 0.9],
  [-17.2, 10.2, 0.88],
  [5.0, 5.2, 0.82],
  [4.8, 16.2, 0.9],
  [-4.5, -5.0, 0.8],
];
roundTreeCoords.forEach(([x, z, s]) => createRoundTree(x, z, s));

// 公園小池塘＋周邊鵝卵石
const pondGroup = new THREE.Group();
pondGroup.position.set(-13.8, 0.04, 4.6);
scene.add(pondGroup);

const waterMesh = new THREE.Mesh(
  new THREE.CylinderGeometry(2.3, 2.3, 0.08, 24),
  new THREE.MeshStandardMaterial({
    color: 0x48cae4,
    roughness: 0.18,
    metalness: 0.15,
  })
);
waterMesh.receiveShadow = true;
pondGroup.add(waterMesh);

const rockMat = new THREE.MeshStandardMaterial({ color: 0x8d99ae, roughness: 0.9 });
for (let i = 0; i < 8; i++) {
  const angle = (i / 8) * Math.PI * 2;
  const rock = new THREE.Mesh(new THREE.DodecahedronGeometry(0.32 + (i % 2) * 0.12), rockMat);
  rock.position.set(Math.cos(angle) * 2.25, 0.12, Math.sin(angle) * 2.25);
  rock.scale.y = 0.65;
  rock.castShadow = true;
  pondGroup.add(rock);
}
addColliderBox(-13.8, 4.6, 3.9, 3.9);

// 灌木叢與小花圃（純視覺點綴，不阻礙主要道路）
const bushMat = new THREE.MeshStandardMaterial({ color: 0x40916c, roughness: 0.85 });
const flowerColors = [0xff4d6d, 0xffd166, 0x9b5de5, 0xffffff];

function createBush(x, z, scale = 1) {
  const bush = new THREE.Mesh(new THREE.SphereGeometry(0.55 * scale, 10, 10), bushMat);
  bush.position.set(x, 0.35 * scale, z);
  bush.scale.y = 0.72;
  bush.castShadow = true;
  scene.add(bush);
}

[
  [-11.2, -5.2, 1.0],
  [-4.2, -10.5, 0.85],
  [4.2, -10.2, 0.85],
  [12.2, -5.2, 0.95],
  [-10.8, 5.2, 0.9],
  [16.2, 9.8, 1.0],
  [16.0, 12.2, 0.8],
].forEach(([x, z, s]) => createBush(x, z, s));

// 散落小花
for (let i = 0; i < 18; i++) {
  const fx = (i % 2 === 0 ? -1 : 1) * (4.2 + ((i * 2.3) % 12));
  const fz = (i % 3 === 0 ? -1 : 1) * (4.2 + ((i * 3.1) % 12));
  const flower = new THREE.Mesh(
    new THREE.SphereGeometry(0.14, 8, 8),
    new THREE.MeshStandardMaterial({ color: flowerColors[i % flowerColors.length] })
  );
  flower.position.set(fx, 0.14, fz);
  scene.add(flower);
}

// 路邊長椅
function createBench(x, z, rotateY = 0) {
  const bench = new THREE.Group();
  bench.position.set(x, 0, z);
  bench.rotation.y = rotateY;
  const woodMat = new THREE.MeshStandardMaterial({ color: 0xa47148, roughness: 0.75 });
  const legMat = new THREE.MeshStandardMaterial({ color: 0x343a40, roughness: 0.6 });

  const seat = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.12, 0.55), woodMat);
  seat.position.y = 0.45;
  seat.castShadow = true;
  bench.add(seat);

  const back = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.42, 0.1), woodMat);
  back.position.set(0, 0.78, -0.22);
  back.castShadow = true;
  bench.add(back);

  const legL = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.45, 0.48), legMat);
  legL.position.set(-0.62, 0.22, 0);
  bench.add(legL);

  const legR = legL.clone();
  legR.position.x = 0.62;
  bench.add(legR);

  scene.add(bench);
}
createBench(-4.2, 4.2, Math.PI / 2);
createBench(4.2, -4.2, -Math.PI / 2);

// 街道路燈
function createStreetLamp(x, z) {
  const lamp = new THREE.Group();
  lamp.position.set(x, 0, z);

  const pole = new THREE.Mesh(
    new THREE.CylinderGeometry(0.08, 0.11, 3.6, 8),
    new THREE.MeshStandardMaterial({ color: 0x2b2d42, roughness: 0.5 })
  );
  pole.position.y = 1.8;
  pole.castShadow = true;
  lamp.add(pole);

  const bulb = new THREE.Mesh(
    new THREE.SphereGeometry(0.26, 12, 12),
    new THREE.MeshStandardMaterial({
      color: 0xfff3b0,
      emissive: 0xffd166,
      emissiveIntensity: 0.85,
    })
  );
  bulb.position.y = 3.7;
  lamp.add(bulb);

  scene.add(lamp);
}
[
  [-3.2, -3.2],
  [3.2, -3.2],
  [-3.2, 3.2],
  [3.2, 3.2],
].forEach(([x, z]) => createStreetLamp(x, z));

/* ============================================================================
 * 8. 3D 動物生成（貓、狗、兔子）與島上漫步邏輯
 * ============================================================================ */
const animals = [];

function createAnimal(species, x, z, furColor, accentColor) {
  const root = new THREE.Group();
  root.position.set(x, 0, z);

  const bodyGroup = new THREE.Group();
  root.add(bodyGroup);

  const furMat = new THREE.MeshStandardMaterial({ color: furColor, roughness: 0.75 });
  const accentMat = new THREE.MeshStandardMaterial({ color: accentColor, roughness: 0.65 });

  const body = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.38, 0.72), furMat);
  body.position.set(0, 0.36, 0);
  body.castShadow = true;
  bodyGroup.add(body);

  const head = new THREE.Mesh(new THREE.SphereGeometry(0.26, 14, 14), furMat);
  head.position.set(0, 0.62, 0.38);
  head.castShadow = true;
  bodyGroup.add(head);

  if (species === "cat") {
    const earGeo = new THREE.ConeGeometry(0.08, 0.22, 4);
    const earL = new THREE.Mesh(earGeo, accentMat);
    earL.position.set(-0.14, 0.9, 0.36);
    earL.rotation.z = 0.15;
    bodyGroup.add(earL);

    const earR = new THREE.Mesh(earGeo, accentMat);
    earR.position.set(0.14, 0.9, 0.36);
    earR.rotation.z = -0.15;
    bodyGroup.add(earR);

    const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.035, 0.045, 0.55, 8), furMat);
    tail.position.set(0, 0.55, -0.45);
    tail.rotation.x = -0.65;
    bodyGroup.add(tail);
  } else if (species === "dog") {
    const earGeo = new THREE.BoxGeometry(0.09, 0.22, 0.12);
    const earL = new THREE.Mesh(earGeo, accentMat);
    earL.position.set(-0.24, 0.58, 0.38);
    earL.rotation.z = 0.25;
    bodyGroup.add(earL);

    const earR = new THREE.Mesh(earGeo, accentMat);
    earR.position.set(0.24, 0.58, 0.38);
    earR.rotation.z = -0.25;
    bodyGroup.add(earR);

    const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.05, 0.28, 8), accentMat);
    tail.position.set(0, 0.55, -0.42);
    tail.rotation.x = 0.5;
    bodyGroup.add(tail);
  } else {
    const earGeo = new THREE.BoxGeometry(0.08, 0.36, 0.08);
    const earL = new THREE.Mesh(earGeo, furMat);
    earL.position.set(-0.1, 0.96, 0.36);
    earL.rotation.x = -0.1;
    bodyGroup.add(earL);

    const earR = new THREE.Mesh(earGeo, furMat);
    earR.position.set(0.1, 0.96, 0.36);
    earR.rotation.x = -0.1;
    bodyGroup.add(earR);

    const puffTail = new THREE.Mesh(new THREE.SphereGeometry(0.09, 10, 10), accentMat);
    puffTail.position.set(0, 0.36, -0.42);
    bodyGroup.add(puffTail);
  }

  const legGeo = new THREE.CylinderGeometry(0.065, 0.065, 0.22, 8);
  const legPositions = [
    [-0.15, 0.11, 0.22],
    [0.15, 0.11, 0.22],
    [-0.15, 0.11, -0.22],
    [0.15, 0.11, -0.22],
  ];
  const legs = legPositions.map(([lx, ly, lz]) => {
    const leg = new THREE.Mesh(legGeo, furMat);
    leg.position.set(lx, ly, lz);
    leg.castShadow = true;
    bodyGroup.add(leg);
    return leg;
  });

  scene.add(root);

  const initAngle = Math.random() * Math.PI * 2;
  root.rotation.y = initAngle;

  animals.push({
    species,
    root,
    bodyGroup,
    legs,
    dirX: Math.sin(initAngle),
    dirZ: Math.cos(initAngle),
    speed: species === "rabbit" ? 0.042 : 0.032,
    phase: Math.random() * Math.PI * 2,
    decisionTimer: 1.5 + Math.random() * 2.5,
  });
}

createAnimal("cat", -7.5, 4.0, 0xff9f1c, 0xe76f51);
createAnimal("cat", 7.8, -4.8, 0xadb5bd, 0x495057);
createAnimal("dog", -6.5, -4.5, 0xc68b59, 0x6f4518);
createAnimal("dog", 6.2, 14.5, 0xf8f9fa, 0x8d5524);
createAnimal("rabbit", -9.5, 15.2, 0xffffff, 0xffb3c6);
createAnimal("rabbit", 15.0, -4.5, 0xf1faee, 0xffb3c6);

/* ============================================================================
 * 9. 多位路人 NPC 生成與島上走動邏輯
 * ============================================================================ */
const npcs = [];

function createNpc({ x, z, shirtColor, pantsColor, skinColor = 0xffd1a9, hatColor = null }) {
  const root = new THREE.Group();
  root.position.set(x, 0, z);

  const npcLegLen = 0.62;
  const npcBodyH = 0.9;

  const torso = new THREE.Mesh(
    new THREE.BoxGeometry(0.8, npcBodyH, 0.48),
    new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.65 })
  );
  torso.position.y = npcLegLen + npcBodyH / 2;
  torso.castShadow = true;
  root.add(torso);

  const head = new THREE.Mesh(
    new THREE.SphereGeometry(0.4, 14, 14),
    new THREE.MeshStandardMaterial({ color: skinColor, roughness: 0.6 })
  );
  head.position.y = npcLegLen + npcBodyH + 0.42;
  head.castShadow = true;
  root.add(head);

  if (hatColor !== null) {
    const cap = new THREE.Mesh(
      new THREE.SphereGeometry(0.42, 14, 10, 0, Math.PI * 2, 0, Math.PI * 0.5),
      new THREE.MeshStandardMaterial({ color: hatColor, roughness: 0.55 })
    );
    cap.position.y = npcLegLen + npcBodyH + 0.46;
    root.add(cap);
  }

  const armGeo = new THREE.CylinderGeometry(0.12, 0.11, 0.68, 8);
  const armMat = new THREE.MeshStandardMaterial({ color: skinColor, roughness: 0.65 });

  const leftArm = new THREE.Group();
  leftArm.position.set(-0.52, npcLegLen + npcBodyH - 0.12, 0);
  const leftArmMesh = new THREE.Mesh(armGeo, armMat);
  leftArmMesh.position.y = -0.3;
  leftArmMesh.castShadow = true;
  leftArm.add(leftArmMesh);
  root.add(leftArm);

  const rightArm = new THREE.Group();
  rightArm.position.set(0.52, npcLegLen + npcBodyH - 0.12, 0);
  const rightArmMesh = new THREE.Mesh(armGeo, armMat);
  rightArmMesh.position.y = -0.3;
  rightArmMesh.castShadow = true;
  rightArm.add(rightArmMesh);
  root.add(rightArm);

  const legGeo = new THREE.CylinderGeometry(0.14, 0.13, npcLegLen, 8);
  const legMat = new THREE.MeshStandardMaterial({ color: pantsColor, roughness: 0.75 });

  const leftLeg = new THREE.Group();
  leftLeg.position.set(-0.2, npcLegLen, 0);
  const leftLegMesh = new THREE.Mesh(legGeo, legMat);
  leftLegMesh.position.y = -npcLegLen / 2;
  leftLegMesh.castShadow = true;
  leftLeg.add(leftLegMesh);
  root.add(leftLeg);

  const rightLeg = new THREE.Group();
  rightLeg.position.set(0.2, npcLegLen, 0);
  const rightLegMesh = new THREE.Mesh(legGeo, legMat);
  rightLegMesh.position.y = -npcLegLen / 2;
  rightLegMesh.castShadow = true;
  rightLeg.add(rightLegMesh);
  root.add(rightLeg);

  scene.add(root);

  const initAngle = Math.random() * Math.PI * 2;
  root.rotation.y = initAngle;

  npcs.push({
    root,
    leftArm,
    rightArm,
    leftLeg,
    rightLeg,
    dirX: Math.sin(initAngle),
    dirZ: Math.cos(initAngle),
    speed: 0.045 + Math.random() * 0.02,
    phase: Math.random() * Math.PI * 2,
    decisionTimer: 1.5 + Math.random() * 3.0,
  });
}

createNpc({ x: -1.5, z: 6.0, shirtColor: 0xff6b6b, pantsColor: 0x3d5a80, hatColor: 0xffd166 });
createNpc({ x: 1.4, z: -7.5, shirtColor: 0x4ecdc4, pantsColor: 0x2b2d42 });
createNpc({ x: -8.5, z: 0.5, shirtColor: 0xffbe0b, pantsColor: 0x4a4e69, hatColor: 0x8338ec });
createNpc({ x: 8.5, z: -1.2, shirtColor: 0x06d6a0, pantsColor: 0x1d3557 });
createNpc({ x: 3.5, z: 15.0, shirtColor: 0xf72585, pantsColor: 0x3a0ca3 });

/* ============================================================================
 * 10. 主角模型（方塊身體、球形頭、圓柱手腳、紅色帽子）
 * ============================================================================ */
const heroRoot = new THREE.Group();
heroRoot.position.set(2.5, 0, 12.5);
heroRoot.rotation.y = Math.PI;
scene.add(heroRoot);

const LEG_LEN = 0.65;
const BODY_H = 0.95;

const heroBodyRig = new THREE.Group();
heroRoot.add(heroBodyRig);

const torsoMesh = new THREE.Mesh(
  new THREE.BoxGeometry(0.85, BODY_H, 0.5),
  new THREE.MeshStandardMaterial({ color: 0x3a86ff, roughness: 0.6 })
);
torsoMesh.position.y = LEG_LEN + BODY_H / 2;
torsoMesh.castShadow = true;
heroBodyRig.add(torsoMesh);

const headMesh = new THREE.Mesh(
  new THREE.SphereGeometry(0.42, 16, 16),
  new THREE.MeshStandardMaterial({ color: 0xffd1a9, roughness: 0.6 })
);
headMesh.position.y = LEG_LEN + BODY_H + 0.44;
headMesh.castShadow = true;
heroBodyRig.add(headMesh);

const hatMat = new THREE.MeshStandardMaterial({ color: 0xe63946, roughness: 0.5 });
const hatDome = new THREE.Mesh(
  new THREE.SphereGeometry(0.45, 16, 12, 0, Math.PI * 2, 0, Math.PI * 0.55),
  hatMat
);
hatDome.position.set(0, LEG_LEN + BODY_H + 0.48, 0);
hatDome.castShadow = true;
heroBodyRig.add(hatDome);

const hatBrim = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.07, 0.35), hatMat);
hatBrim.position.set(0, LEG_LEN + BODY_H + 0.5, 0.34);
heroBodyRig.add(hatBrim);

const armGeo = new THREE.CylinderGeometry(0.13, 0.12, 0.72, 10);
const armMat = new THREE.MeshStandardMaterial({ color: 0xffd1a9, roughness: 0.65 });

const leftArmPivot = new THREE.Group();
leftArmPivot.position.set(-0.56, LEG_LEN + BODY_H - 0.12, 0);
const leftArmMesh = new THREE.Mesh(armGeo, armMat);
leftArmMesh.position.y = -0.32;
leftArmMesh.castShadow = true;
leftArmPivot.add(leftArmMesh);
heroBodyRig.add(leftArmPivot);

const rightArmPivot = new THREE.Group();
rightArmPivot.position.set(0.56, LEG_LEN + BODY_H - 0.12, 0);
const rightArmMesh = new THREE.Mesh(armGeo, armMat);
rightArmMesh.position.y = -0.32;
rightArmMesh.castShadow = true;
rightArmPivot.add(rightArmMesh);
heroBodyRig.add(rightArmPivot);

const legGeo = new THREE.CylinderGeometry(0.15, 0.14, LEG_LEN, 10);
const legMat = new THREE.MeshStandardMaterial({ color: 0x2b2d42, roughness: 0.75 });

const leftLegPivot = new THREE.Group();
leftLegPivot.position.set(-0.22, LEG_LEN, 0);
const leftLegMesh = new THREE.Mesh(legGeo, legMat);
leftLegMesh.position.y = -LEG_LEN / 2;
leftLegMesh.castShadow = true;
leftLegPivot.add(leftLegMesh);
heroBodyRig.add(leftLegPivot);

const rightLegPivot = new THREE.Group();
rightLegPivot.position.set(0.22, LEG_LEN, 0);
const rightLegMesh = new THREE.Mesh(legGeo, legMat);
rightLegMesh.position.y = -LEG_LEN / 2;
rightLegMesh.castShadow = true;
rightLegPivot.add(rightLegMesh);
heroBodyRig.add(rightLegPivot);

/* ============================================================================
 * 11. 自由調整視角控制（滑鼠拖曳旋轉 + 滾輪縮放 + 手機單指滑動轉視角）
 * ============================================================================ */
let camYaw = 0;
let camPitch = 0.62;
let camDistance = 10.5;

const MIN_PITCH = 0.18;
const MAX_PITCH = 1.28;
const MIN_DISTANCE = 4.5;
const MAX_DISTANCE = 22.0;

let isDraggingCamera = false;
let activeCamPointerId = null;
let lastPointerX = 0;
let lastPointerY = 0;

container.addEventListener("pointerdown", (e) => {
  if (gameState !== "exploring") return;
  if (activeCamPointerId !== null) return;

  activeCamPointerId = e.pointerId;
  isDraggingCamera = true;
  lastPointerX = e.clientX;
  lastPointerY = e.clientY;
  container.setPointerCapture(e.pointerId);
});

container.addEventListener("pointermove", (e) => {
  if (!isDraggingCamera || e.pointerId !== activeCamPointerId) return;
  if (gameState !== "exploring") return;

  const dx = e.clientX - lastPointerX;
  const dy = e.clientY - lastPointerY;
  lastPointerX = e.clientX;
  lastPointerY = e.clientY;

  const rotateSensitivity = 0.0065;
  camYaw -= dx * rotateSensitivity;
  camPitch = THREE.MathUtils.clamp(
    camPitch + dy * rotateSensitivity,
    MIN_PITCH,
    MAX_PITCH
  );
});

function releaseCameraPointer(e) {
  if (e.pointerId !== activeCamPointerId) return;
  isDraggingCamera = false;
  activeCamPointerId = null;
  if (container.hasPointerCapture(e.pointerId)) {
    container.releasePointerCapture(e.pointerId);
  }
}

container.addEventListener("pointerup", releaseCameraPointer);
container.addEventListener("pointercancel", releaseCameraPointer);

window.addEventListener(
  "wheel",
  (e) => {
    if (gameState !== "exploring") return;
    e.preventDefault();
    camDistance = THREE.MathUtils.clamp(
      camDistance + e.deltaY * 0.008,
      MIN_DISTANCE,
      MAX_DISTANCE
    );
  },
  { passive: false }
);

/* ============================================================================
 * 12. 輸入控制（鍵盤方向鍵 / WASD / E + 手機觸控按鈕）
 * ============================================================================ */
const keysPressed = new Set();
const touchDirs = { up: false, down: false, left: false, right: false };

function syncMobileModeClass() {
  const isTouch = "ontouchstart" in window || navigator.maxTouchPoints > 0;
  const isSmallScreen = window.innerWidth <= 900;
  document.body.classList.toggle("mobile-mode", isTouch || isSmallScreen);
}
syncMobileModeClass();

let gameState = "exploring";
let doorTargetAngle = 0;
let walkPhase = 0;
let celebrateTimer = 0;
let bannerTimeoutId = null;

const fadeOverlay = document.getElementById("fade-overlay");
const promptBox = document.getElementById("prompt-box");
const clearBanner = document.getElementById("clear-banner");
const gameFrameWrapper = document.getElementById("game-frame-wrapper");
const gameIframe = document.getElementById("game-iframe");

function getDistanceToDoor() {
  const dx = heroRoot.position.x - DOOR_WORLD_POS.x;
  const dz = heroRoot.position.z - DOOR_WORLD_POS.z;
  return Math.hypot(dx, dz);
}

function startEnterArcade() {
  if (gameState !== "exploring") return;
  if (getDistanceToDoor() > 2.0) return;

  gameState = "entering";
  isDraggingCamera = false;
  activeCamPointerId = null;
  promptBox.textContent = "正在開門走進 GAME 電玩店...";
  promptBox.classList.remove("highlight");

  doorTargetAngle = -Math.PI * 0.55;

  const targetX = ARCADE_POS.x;
  const targetZ = ARCADE_POS.z + 0.4;

  const walkIntoShop = () => {
    const dx = targetX - heroRoot.position.x;
    const dz = targetZ - heroRoot.position.z;
    const dist = Math.hypot(dx, dz);

    if (dist > 0.12) {
      const step = Math.min(dist, 0.08);
      heroRoot.position.x += (dx / dist) * step;
      heroRoot.position.z += (dz / dist) * step;
      heroRoot.rotation.y = Math.atan2(dx, dz);
      walkPhase += 0.25;
      animateLimbs(walkPhase, false);
      requestAnimationFrame(walkIntoShop);
    } else {
      fadeOverlay.classList.add("active");
      setTimeout(() => {
        gameState = "playing";
        gameFrameWrapper.classList.add("active");
        gameIframe.onload = () => {
          try {
            gameIframe.contentWindow.focus();
          } catch (_) {}
          gameIframe.focus();
        };
        gameIframe.src = "game/index.html";
      }, 360);
    }
  };

  setTimeout(walkIntoShop, 260);
}

window.addEventListener("keydown", (e) => {
  if (gameState === "playing") return;

  const code = e.code;
  if (
    ["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", "KeyW", "KeyA", "KeyS", "KeyD", "KeyE"].includes(
      code
    )
  ) {
    e.preventDefault();
  }

  keysPressed.add(code);

  if (code === "KeyE" && gameState === "exploring") {
    startEnterArcade();
  }
});

window.addEventListener("keyup", (e) => {
  keysPressed.delete(e.code);
});

window.addEventListener("blur", () => {
  keysPressed.clear();
  touchDirs.up = false;
  touchDirs.down = false;
  touchDirs.left = false;
  touchDirs.right = false;
  isDraggingCamera = false;
  activeCamPointerId = null;
});

document.querySelectorAll(".pad-btn").forEach((btn) => {
  const dir = btn.dataset.dir;

  const pressDir = (ev) => {
    ev.preventDefault();
    touchDirs[dir] = true;
    btn.classList.add("pressed");
  };

  const releaseDir = (ev) => {
    ev.preventDefault();
    touchDirs[dir] = false;
    btn.classList.remove("pressed");
  };

  btn.addEventListener("pointerdown", pressDir);
  btn.addEventListener("pointerup", releaseDir);
  btn.addEventListener("pointerleave", releaseDir);
  btn.addEventListener("pointercancel", releaseDir);
});

const btnInteract = document.getElementById("btn-interact");
btnInteract.addEventListener("pointerdown", (ev) => {
  ev.preventDefault();
  btnInteract.classList.add("pressed");
  if (gameState === "exploring") {
    startEnterArcade();
  }
});
btnInteract.addEventListener("pointerup", (ev) => {
  ev.preventDefault();
  btnInteract.classList.remove("pressed");
});
btnInteract.addEventListener("pointerleave", () => btnInteract.classList.remove("pressed"));
btnInteract.addEventListener("pointercancel", () => btnInteract.classList.remove("pressed"));

/* ============================================================================
 * 13. 接收 p5.js 遊戲過關 postMessage（{ type: "game-cleared", score }）
 * ============================================================================ */
window.addEventListener("message", (event) => {
  const data = event.data;
  if (!data || data.type !== "game-cleared") return;

  const score = typeof data.score === "number" ? data.score : 0;

  gameFrameWrapper.classList.remove("active");
  gameIframe.src = "about:blank";

  clearBanner.textContent = `闖關完成！得分 ${score} / 3`;
  clearBanner.classList.add("show");
  if (bannerTimeoutId) clearTimeout(bannerTimeoutId);
  bannerTimeoutId = setTimeout(() => {
    clearBanner.classList.remove("show");
  }, 4500);

  gameState = "exiting";
  camYaw = 0;
  camPitch = 0.62;
  doorTargetAngle = -Math.PI * 0.55;
  heroRoot.position.set(ARCADE_POS.x, 0, ARCADE_POS.z + 0.5);
  heroRoot.rotation.y = 0;
  fadeOverlay.classList.remove("active");

  const exitTargetZ = ARCADE_POS.z + ARCADE_D / 2 + 1.5;
  let reachedOutside = false;
  celebrateTimer = 0;

  const runOutStep = () => {
    if (gameState !== "exiting") return;

    if (!reachedOutside) {
      heroRoot.position.z += 0.09;
      walkPhase += 0.32;
      animateLimbs(walkPhase, false);

      if (heroRoot.position.z >= exitTargetZ) {
        reachedOutside = true;
        celebrateTimer = 0;
      }
      requestAnimationFrame(runOutStep);
      return;
    }

    celebrateTimer += 0.025;
    const jumpProgress = Math.min(celebrateTimer / 0.55, 1);
    const jumpHeight = Math.sin(jumpProgress * Math.PI) * 1.05;
    heroBodyRig.position.y = jumpHeight;

    leftArmPivot.rotation.x = -Math.PI * 0.88;
    rightArmPivot.rotation.x = -Math.PI * 0.88;
    leftLegPivot.rotation.x = 0;
    rightLegPivot.rotation.x = 0;

    if (celebrateTimer < 1.1) {
      requestAnimationFrame(runOutStep);
    } else {
      heroBodyRig.position.y = 0;
      leftArmPivot.rotation.x = 0;
      rightArmPivot.rotation.x = 0;
      doorTargetAngle = 0;
      gameState = "exploring";
    }
  };

  requestAnimationFrame(runOutStep);
});

/* ============================================================================
 * 14. 動物與路人 AI 走動、主角肢體動畫、自由相機與主迴圈
 * ============================================================================ */
function pickRandomDirection(entity) {
  const angle = Math.random() * Math.PI * 2;
  entity.dirX = Math.sin(angle);
  entity.dirZ = Math.cos(angle);
  entity.root.rotation.y = angle;
}

function updateAnimals(dt) {
  for (const animal of animals) {
    animal.decisionTimer -= dt;
    if (animal.decisionTimer <= 0) {
      pickRandomDirection(animal);
      animal.decisionTimer = 1.6 + Math.random() * 2.8;
    }

    const nextX = animal.root.position.x + animal.dirX * animal.speed;
    const nextZ = animal.root.position.z + animal.dirZ * animal.speed;

    if (!isBlocked(nextX, nextZ, 0.42)) {
      animal.root.position.x = nextX;
      animal.root.position.z = nextZ;
    } else {
      pickRandomDirection(animal);
    }

    animal.phase += animal.species === "rabbit" ? 0.28 : 0.18;
    const swing = Math.sin(animal.phase) * 0.55;
    animal.legs[0].rotation.x = swing;
    animal.legs[1].rotation.x = -swing;
    animal.legs[2].rotation.x = -swing;
    animal.legs[3].rotation.x = swing;

    if (animal.species === "rabbit") {
      animal.bodyGroup.position.y = Math.abs(Math.sin(animal.phase)) * 0.16;
    }
  }
}

function updateNpcs(dt) {
  for (const npc of npcs) {
    npc.decisionTimer -= dt;
    if (npc.decisionTimer <= 0) {
      pickRandomDirection(npc);
      npc.decisionTimer = 2.0 + Math.random() * 3.2;
    }

    const nextX = npc.root.position.x + npc.dirX * npc.speed;
    const nextZ = npc.root.position.z + npc.dirZ * npc.speed;

    if (!isBlocked(nextX, nextZ, 0.5)) {
      npc.root.position.x = nextX;
      npc.root.position.z = nextZ;
    } else {
      pickRandomDirection(npc);
    }

    npc.phase += 0.2;
    const swing = Math.sin(npc.phase) * 0.55;
    npc.leftLeg.rotation.x = swing;
    npc.rightLeg.rotation.x = -swing;
    npc.leftArm.rotation.x = -swing * 0.8;
    npc.rightArm.rotation.x = swing * 0.8;
  }
}

function animateLimbs(phase, isMoving) {
  if (!isMoving) {
    leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, 0.25);
    rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, 0.25);
    leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, 0.25);
    rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, 0.25);
    return;
  }

  const swing = Math.sin(phase) * 0.65;
  leftLegPivot.rotation.x = swing;
  rightLegPivot.rotation.x = -swing;
  leftArmPivot.rotation.x = -swing * 0.85;
  rightArmPivot.rotation.x = swing * 0.85;
}

function rotateHeroToward(targetAngle, factor = 0.24) {
  let diff = targetAngle - heroRoot.rotation.y;
  while (diff > Math.PI) diff -= Math.PI * 2;
  while (diff < -Math.PI) diff += Math.PI * 2;
  heroRoot.rotation.y += diff * factor;
}

function updateExploringMovement() {
  let rightInput = 0;
  let forwardInput = 0;

  if (keysPressed.has("ArrowUp") || keysPressed.has("KeyW") || touchDirs.up) forwardInput += 1;
  if (keysPressed.has("ArrowDown") || keysPressed.has("KeyS") || touchDirs.down) forwardInput -= 1;
  if (keysPressed.has("ArrowRight") || keysPressed.has("KeyD") || touchDirs.right) rightInput += 1;
  if (keysPressed.has("ArrowLeft") || keysPressed.has("KeyA") || touchDirs.left) rightInput -= 1;

  const isMoving = rightInput !== 0 || forwardInput !== 0;

  if (isMoving) {
    const fwdX = -Math.sin(camYaw);
    const fwdZ = -Math.cos(camYaw);
    const rightX = Math.cos(camYaw);
    const rightZ = -Math.sin(camYaw);

    let moveX = fwdX * forwardInput + rightX * rightInput;
    let moveZ = fwdZ * forwardInput + rightZ * rightInput;

    const len = Math.hypot(moveX, moveZ);
    if (len > 0) {
      moveX /= len;
      moveZ /= len;
    }

    const speed = 0.11;
    const tryX = heroRoot.position.x + moveX * speed;
    const tryZ = heroRoot.position.z + moveZ * speed;

    if (!isBlocked(tryX, heroRoot.position.z)) {
      heroRoot.position.x = tryX;
    }
    if (!isBlocked(heroRoot.position.x, tryZ)) {
      heroRoot.position.z = tryZ;
    }

    const targetYaw = Math.atan2(moveX, moveZ);
    rotateHeroToward(targetYaw, 0.24);

    walkPhase += 0.24;
    animateLimbs(walkPhase, true);
  } else {
    animateLimbs(0, false);
  }

  if (getDistanceToDoor() <= 2.0) {
    promptBox.textContent = "按 E 開門";
    promptBox.classList.add("highlight");
  } else {
    promptBox.textContent = "拖曳轉視角、滾輪縮放｜方向鍵/WASD 移動";
    promptBox.classList.remove("highlight");
  }
}

const camTargetPos = new THREE.Vector3();
const camLookTarget = new THREE.Vector3();

function computeOrbitCameraPosition(outVec) {
  const horizDist = Math.cos(camPitch) * camDistance;
  const vertDist = Math.sin(camPitch) * camDistance;

  outVec.set(
    heroRoot.position.x + Math.sin(camYaw) * horizDist,
    heroRoot.position.y + 1.2 + vertDist,
    heroRoot.position.z + Math.cos(camYaw) * horizDist
  );
}

function initCameraPosition() {
  computeOrbitCameraPosition(camTargetPos);
  camera.position.copy(camTargetPos);
  camera.lookAt(heroRoot.position.x, heroRoot.position.y + 1.2, heroRoot.position.z);
  camLookTarget.set(heroRoot.position.x, heroRoot.position.y + 1.2, heroRoot.position.z);
}

function updateCamera() {
  computeOrbitCameraPosition(camTargetPos);
  camera.position.lerp(camTargetPos, 0.25);

  camLookTarget.lerp(
    new THREE.Vector3(heroRoot.position.x, heroRoot.position.y + 1.2, heroRoot.position.z),
    0.3
  );
  camera.lookAt(camLookTarget);
}

let lastTime = performance.now();

function animate(now = performance.now()) {
  requestAnimationFrame(animate);
  const dt = Math.min((now - lastTime) / 1000, 0.1);
  lastTime = now;

  doorPivot.rotation.y = THREE.MathUtils.lerp(doorPivot.rotation.y, doorTargetAngle, 0.14);

  updateAnimals(dt);
  updateNpcs(dt);

  if (gameState === "exploring") {
    updateExploringMovement();
  }

  updateCamera();
  renderer.render(scene, camera);
}

window.addEventListener("resize", () => {
  syncMobileModeClass();
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

initCameraPosition();
animate();
```
:::
::::

![貼圖_2]()

---

## 詢問AI_3

> 求助（三句話問題描述）｜結果：成功｜2026/12/17 14:59:52

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】按f12沒有手機模式的頁面
【目前的程式】（main.js）
'''
import * as THREE from "three";

/* ============================================================================
 * 1. 場景、相機與渲染器初始化
 * ============================================================================ */
const container = document.getElementById("scene-container");
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb); // 晴空藍背景
scene.fog = new THREE.Fog(0x87ceeb, 44, 100); // 遠景淡霧

const camera = new THREE.PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.1,
  180
);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
container.appendChild(renderer.domElement);

/* ============================================================================
 * 2. 燈光設定（環境光 + 平行光陰影）
 * ============================================================================ */
const ambientLight = new THREE.AmbientLight(0xffffff, 0.75);
scene.add(ambientLight);

const dirLight = new THREE.DirectionalLight(0xfff7e6, 1.15);
dirLight.position.set(20, 32, 18);
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 1024;
dirLight.shadow.mapSize.height = 1024;
dirLight.shadow.camera.near = 2;
dirLight.shadow.camera.far = 90;
const d = 30;
dirLight.shadow.camera.left = -d;
dirLight.shadow.camera.right = d;
dirLight.shadow.camera.top = d;
dirLight.shadow.camera.bottom = -d;
scene.add(dirLight);

/* ============================================================================
 * 3. 3D 島嶼底座、40×40 草地與十字道路
 * ============================================================================ */
const TOWN_SIZE = 40; // 小鎮草地邊長 40 公尺（x 與 z 範圍為 -20 ~ +20）
const HALF_TOWN = TOWN_SIZE / 2;

// 沙灘與岩盤島嶼底座
const sandIsland = new THREE.Mesh(
  new THREE.BoxGeometry(TOWN_SIZE + 4.8, 0.7, TOWN_SIZE + 4.8),
  new THREE.MeshStandardMaterial({ color: 0xf4d58d, roughness: 0.9 })
);
sandIsland.position.set(0, -0.55, 0);
sandIsland.receiveShadow = true;
scene.add(sandIsland);

const rockBase = new THREE.Mesh(
  new THREE.BoxGeometry(TOWN_SIZE + 2.6, 1.3, TOWN_SIZE + 2.6),
  new THREE.MeshStandardMaterial({ color: 0x6c757d, roughness: 0.95 })
);
rockBase.position.set(0, -1.5, 0);
scene.add(rockBase);

// 40×40 草地面
const grassMesh = new THREE.Mesh(
  new THREE.BoxGeometry(TOWN_SIZE, 0.4, TOWN_SIZE),
  new THREE.MeshStandardMaterial({ color: 0x4caf50, roughness: 0.9 })
);
grassMesh.position.set(0, -0.2, 0);
grassMesh.receiveShadow = true;
scene.add(grassMesh);

// 十字道路（深灰柏油路）
const roadMat = new THREE.MeshStandardMaterial({ color: 0x373a40, roughness: 0.85 });
const roadWidth = 5.2;

const roadEW = new THREE.Mesh(new THREE.BoxGeometry(TOWN_SIZE, 0.06, roadWidth), roadMat);
roadEW.position.set(0, 0.03, 0);
roadEW.receiveShadow = true;
scene.add(roadEW);

const roadNS = new THREE.Mesh(new THREE.BoxGeometry(roadWidth, 0.06, TOWN_SIZE), roadMat
'''

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_3
::::spoiler 按下顯示_程式碼_3
:::info
**main.js**
```javascript=
import * as THREE from "three";

/* ============================================================================
 * 1. 場景、相機與渲染器初始化
 * ============================================================================ */
const container = document.getElementById("scene-container");
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb); // 晴空藍背景
scene.fog = new THREE.Fog(0x87ceeb, 44, 100); // 遠景淡霧

const camera = new THREE.PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.1,
  180
);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
container.appendChild(renderer.domElement);

/* ============================================================================
 * 2. 燈光設定（環境光 + 平行光陰影）
 * ============================================================================ */
const ambientLight = new THREE.AmbientLight(0xffffff, 0.75);
scene.add(ambientLight);

const dirLight = new THREE.DirectionalLight(0xfff7e6, 1.15);
dirLight.position.set(20, 32, 18);
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 1024;
dirLight.shadow.mapSize.height = 1024;
dirLight.shadow.camera.near = 2;
dirLight.shadow.camera.far = 90;
const d = 30;
dirLight.shadow.camera.left = -d;
dirLight.shadow.camera.right = d;
dirLight.shadow.camera.top = d;
dirLight.shadow.camera.bottom = -d;
scene.add(dirLight);

/* ============================================================================
 * 3. 3D 島嶼底座、40×40 草地與十字道路
 * ============================================================================ */
const TOWN_SIZE = 40; // 小鎮草地邊長 40 公尺（x 與 z 範圍為 -20 ~ +20）
const HALF_TOWN = TOWN_SIZE / 2;

const sandIsland = new THREE.Mesh(
  new THREE.BoxGeometry(TOWN_SIZE + 4.8, 0.7, TOWN_SIZE + 4.8),
  new THREE.MeshStandardMaterial({ color: 0xf4d58d, roughness: 0.9 })
);
sandIsland.position.set(0, -0.55, 0);
sandIsland.receiveShadow = true;
scene.add(sandIsland);

const rockBase = new THREE.Mesh(
  new THREE.BoxGeometry(TOWN_SIZE + 2.6, 1.3, TOWN_SIZE + 2.6),
  new THREE.MeshStandardMaterial({ color: 0x6c757d, roughness: 0.95 })
);
rockBase.position.set(0, -1.5, 0);
scene.add(rockBase);

const grassMesh = new THREE.Mesh(
  new THREE.BoxGeometry(TOWN_SIZE, 0.4, TOWN_SIZE),
  new THREE.MeshStandardMaterial({ color: 0x4caf50, roughness: 0.9 })
);
grassMesh.position.set(0, -0.2, 0);
grassMesh.receiveShadow = true;
scene.add(grassMesh);

const roadMat = new THREE.MeshStandardMaterial({ color: 0x373a40, roughness: 0.85 });
const roadWidth = 5.2;

const roadEW = new THREE.Mesh(new THREE.BoxGeometry(TOWN_SIZE, 0.06, roadWidth), roadMat);
roadEW.position.set(0, 0.03, 0);
roadEW.receiveShadow = true;
scene.add(roadEW);

const roadNS = new THREE.Mesh(new THREE.BoxGeometry(roadWidth, 0.06, TOWN_SIZE), roadMat);
roadNS.position.set(0, 0.03, 0);
roadNS.receiveShadow = true;
scene.add(roadNS);

const lineMat = new THREE.MeshStandardMaterial({ color: 0xffe066, roughness: 0.6 });
for (let pos = -16; pos <= 16; pos += 4) {
  if (Math.abs(pos) < 3.5) continue;
  const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.07, 0.16), lineMat);
  dashEW.position.set(pos, 0.035, 0);
  scene.add(dashEW);

  const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.07, 1.6), lineMat);
  dashNS.position.set(0, 0.035, pos);
  scene.add(dashNS);
}

/* ============================================================================
 * 4. 碰撞箱系統（避免主角、路人與動物穿過建築、池塘或走出小鎮）
 * ============================================================================ */
const colliders = [];

function addColliderBox(centerX, centerZ, width, depth) {
  colliders.push({
    minX: centerX - width / 2,
    maxX: centerX + width / 2,
    minZ: centerZ - depth / 2,
    maxZ: centerZ + depth / 2,
  });
}

function isBlocked(nextX, nextZ, radius = 0.55) {
  const limit = HALF_TOWN - radius - 0.25;
  if (nextX < -limit || nextX > limit || nextZ < -limit || nextZ > limit) {
    return true;
  }

  for (const box of colliders) {
    const closestX = Math.max(box.minX, Math.min(nextX, box.maxX));
    const closestZ = Math.max(box.minZ, Math.min(nextZ, box.maxZ));
    const dx = nextX - closestX;
    const dz = nextZ - closestZ;
    if (dx * dx + dz * dz < radius * radius) {
      return true;
    }
  }
  return false;
}

/* ============================================================================
 * 5. 招牌貼圖小工具（使用 CanvasTexture，無外部圖片）
 * ============================================================================ */
function makeSignTexture(text, bgColor, borderColor, textColor, glowColor = null) {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 160;
  const ctx = canvas.getContext("2d");

  ctx.fillStyle = bgColor;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  ctx.strokeStyle = borderColor;
  ctx.lineWidth = 10;
  ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);

  ctx.fillStyle = textColor;
  if (glowColor) {
    ctx.shadowColor = glowColor;
    ctx.shadowBlur = 22;
  }
  ctx.font = "bold 54px 'Microsoft JhengHei', 'Noto Sans TC', sans-serif";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.fillText(text, canvas.width / 2, canvas.height / 2 + 2);

  const tex = new THREE.CanvasTexture(canvas);
  tex.colorSpace = THREE.SRGBColorSpace;
  return tex;
}

/* ============================================================================
 * 6. 店家與民宅（3 棟民宅 + 咖啡廳 + 麵包坊 + 便利商店 + GAME 電玩店）
 * ============================================================================ */
function createHouse({ x, z, width, height, depth, wallColor, roofColor, rotateY = 0 }) {
  const houseGroup = new THREE.Group();
  houseGroup.position.set(x, 0, z);
  houseGroup.rotation.y = rotateY;

  const wallMesh = new THREE.Mesh(
    new THREE.BoxGeometry(width, height, depth),
    new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
  );
  wallMesh.position.y = height / 2;
  wallMesh.castShadow = true;
  wallMesh.receiveShadow = true;
  houseGroup.add(wallMesh);

  const roofHeight = Math.min(width, depth) * 0.62;
  const roofRadius = Math.hypot(width / 2, depth / 2) * 1.04;
  const roofMesh = new THREE.Mesh(
    new THREE.ConeGeometry(roofRadius, roofHeight, 4),
    new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.7 })
  );
  roofMesh.position.y = height + roofHeight / 2;
  roofMesh.rotation.y = Math.PI / 4;
  roofMesh.castShadow = true;
  houseGroup.add(roofMesh);

  const winMat = new THREE.MeshStandardMaterial({ color: 0xfff3b0, roughness: 0.3 });
  const winLeft = new THREE.Mesh(new THREE.BoxGeometry(1.0, 1.0, 0.14), winMat);
  winLeft.position.set(-width * 0.26, height * 0.56, depth / 2 + 0.05);
  houseGroup.add(winLeft);

  const winRight = new THREE.Mesh(new THREE.BoxGeometry(1.0, 1.0, 0.14), winMat);
  winRight.position.set(width * 0.26, height * 0.56, depth / 2 + 0.05);
  houseGroup.add(winRight);

  scene.add(houseGroup);

  const cos = Math.abs(Math.cos(rotateY));
  const sin = Math.abs(Math.sin(rotateY));
  addColliderBox(x, z, width * cos + depth * sin, width * sin + depth * cos);
  return houseGroup;
}

function createShop({
  x,
  z,
  width,
  height,
  depth,
  wallColor,
  roofColor,
  awningColor,
  signText,
  signBg,
  signBorder,
  signColor,
  rotateY = 0,
}) {
  const shop = createHouse({ x, z, width, height, depth, wallColor, roofColor, rotateY });

  const awning = new THREE.Mesh(
    new THREE.BoxGeometry(width * 0.88, 0.18, 1.15),
    new THREE.MeshStandardMaterial({ color: awningColor, roughness: 0.65 })
  );
  awning.position.set(0, height * 0.62, depth / 2 + 0.5);
  awning.rotation.x = 0.22;
  awning.castShadow = true;
  shop.add(awning);

  const shopDoor = new THREE.Mesh(
    new THREE.BoxGeometry(1.15, 2.0, 0.16),
    new THREE.MeshStandardMaterial({ color: 0x5c3d2e, roughness: 0.6 })
  );
  shopDoor.position.set(0, 1.0, depth / 2 + 0.04);
  shop.add(shopDoor);

  const tex = makeSignTexture(signText, signBg, signBorder, signColor);
  const sign = new THREE.Mesh(
    new THREE.BoxGeometry(width * 0.84, 1.05, 0.24),
    new THREE.MeshStandardMaterial({ map: tex, roughness: 0.35 })
  );
  sign.position.set(0, height + 0.45, depth / 2 + 0.12);
  shop.add(sign);

  return shop;
}

createHouse({
  x: -14.2,
  z: -14.0,
  width: 4.8,
  height: 3.4,
  depth: 4.5,
  wallColor: 0xf4a261,
  roofColor: 0xb53737,
});

createShop({
  x: -7.5,
  z: -9.5,
  width: 5.0,
  height: 3.4,
  depth: 4.6,
  wallColor: 0xd4a373,
  roofColor: 0x5c3d2e,
  awningColor: 0xbc6c25,
  signText: "CAFE 咖啡廳",
  signBg: "#3d2618",
  signBorder: "#f4a261",
  signColor: "#fff1d6",
});

createHouse({
  x: 14.5,
  z: -14.2,
  width: 4.6,
  height: 3.3,
  depth: 4.4,
  wallColor: 0x6ec6ca,
  roofColor: 0x2b5b84,
});

createShop({
  x: 8.2,
  z: -9.2,
  width: 5.2,
  height: 3.5,
  depth: 4.6,
  wallColor: 0xeaf4f4,
  roofColor: 0x1d7874,
  awningColor: 0x00a8e8,
  signText: "MART 便利商店",
  signBg: "#003049",
  signBorder: "#00d4ff",
  signColor: "#ffffff",
});

createHouse({
  x: -14.2,
  z: 14.0,
  width: 4.8,
  height: 3.4,
  depth: 4.6,
  wallColor: 0xf7dc6f,
  roofColor: 0x5d8a4e,
});

createShop({
  x: -7.8,
  z: 9.8,
  width: 5.0,
  height: 3.3,
  depth: 4.6,
  wallColor: 0xffddd2,
  roofColor: 0xc97b63,
  awningColor: 0xe29578,
  signText: "BAKERY 麵包坊",
  signBg: "#5c2e2e",
  signBorder: "#ffb4a2",
  signColor: "#fff5f2",
});

// 深紫色大房子「GAME 電玩店」
const ARCADE_POS = { x: 11, z: 9.5 };
const ARCADE_W = 7.4;
const ARCADE_H = 4.5;
const ARCADE_D = 6.4;
const DOOR_W = 1.6;
const DOOR_H = 2.5;

const arcadeGroup = new THREE.Group();
arcadeGroup.position.set(ARCADE_POS.x, 0, ARCADE_POS.z);
scene.add(arcadeGroup);

const purpleMat = new THREE.MeshStandardMaterial({
  color: 0x3b1566,
  roughness: 0.65,
});

const sideWallW = (ARCADE_W - DOOR_W) / 2;

const leftWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, ARCADE_H, ARCADE_D), purpleMat);
leftWall.position.set(-(DOOR_W / 2 + sideWallW / 2), ARCADE_H / 2, 0);
leftWall.castShadow = true;
leftWall.receiveShadow = true;
arcadeGroup.add(leftWall);

const rightWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, ARCADE_H, ARCADE_D), purpleMat);
rightWall.position.set(DOOR_W / 2 + sideWallW / 2, ARCADE_H / 2, 0);
rightWall.castShadow = true;
rightWall.receiveShadow = true;
arcadeGroup.add(rightWall);

const topLintelH = ARCADE_H - DOOR_H;
const topLintel = new THREE.Mesh(new THREE.BoxGeometry(DOOR_W, topLintelH, ARCADE_D), purpleMat);
topLintel.position.set(0, DOOR_H + topLintelH / 2, 0);
topLintel.castShadow = true;
topLintel.receiveShadow = true;
arcadeGroup.add(topLintel);

const interiorFloor = new THREE.Mesh(
  new THREE.BoxGeometry(ARCADE_W - 0.4, 0.08, ARCADE_D - 0.4),
  new THREE.MeshStandardMaterial({ color: 0x1e1035, roughness: 0.8 })
);
interiorFloor.position.set(0, 0.04, 0);
arcadeGroup.add(interiorFloor);

const backWall = new THREE.Mesh(
  new THREE.BoxGeometry(ARCADE_W - 0.2, ARCADE_H - 0.1, 0.3),
  new THREE.MeshStandardMaterial({ color: 0x260d44, roughness: 0.8 })
);
backWall.position.set(0, ARCADE_H / 2, -ARCADE_D / 2 + 0.2);
arcadeGroup.add(backWall);

const arcadeRoofH = 2.8;
const arcadeRoofR = Math.hypot(ARCADE_W / 2, ARCADE_D / 2) * 1.05;
const arcadeRoof = new THREE.Mesh(
  new THREE.ConeGeometry(arcadeRoofR, arcadeRoofH, 4),
  new THREE.MeshStandardMaterial({ color: 0x220a3d, roughness: 0.65 })
);
arcadeRoof.position.set(0, ARCADE_H + arcadeRoofH / 2, 0);
arcadeRoof.rotation.y = Math.PI / 4;
arcadeRoof.castShadow = true;
arcadeGroup.add(arcadeRoof);

const arcadeSignTex = makeSignTexture("GAME 電玩店", "#160626", "#ff2d95", "#ff5ec4", "#ff2d95");
const signMesh = new THREE.Mesh(
  new THREE.BoxGeometry(5.6, 1.5, 0.35),
  new THREE.MeshStandardMaterial({
    map: arcadeSignTex,
    emissiveMap: arcadeSignTex,
    emissive: new THREE.Color(0xff4da6),
    emissiveIntensity: 0.65,
    roughness: 0.3,
  })
);
signMesh.position.set(0, ARCADE_H + 0.95, ARCADE_D / 2 - 0.4);
arcadeGroup.add(signMesh);

const doorPivot = new THREE.Group();
doorPivot.position.set(-DOOR_W / 2, 0, ARCADE_D / 2);
arcadeGroup.add(doorPivot);

const doorMesh = new THREE.Mesh(
  new THREE.BoxGeometry(DOOR_W - 0.1, DOOR_H, 0.18),
  new THREE.MeshStandardMaterial({
    color: 0x9b5de5,
    emissive: 0x3a0ca3,
    emissiveIntensity: 0.3,
    roughness: 0.4,
  })
);
doorMesh.position.set(DOOR_W / 2, DOOR_H / 2, 0);
doorMesh.castShadow = true;
doorPivot.add(doorMesh);

addColliderBox(ARCADE_POS.x - (DOOR_W / 2 + sideWallW / 2), ARCADE_POS.z, sideWallW, ARCADE_D);
addColliderBox(ARCADE_POS.x + (DOOR_W / 2 + sideWallW / 2), ARCADE_POS.z, sideWallW, ARCADE_D);
addColliderBox(ARCADE_POS.x, ARCADE_POS.z - ARCADE_D / 2 + 0.2, ARCADE_W, 0.4);

const DOOR_WORLD_POS = new THREE.Vector3(
  ARCADE_POS.x,
  0,
  ARCADE_POS.z + ARCADE_D / 2 + 0.6
);

/* ============================================================================
 * 7. 豐富自然造景（兩種樹木、小池塘＋石頭、灌木叢、花圃、長椅與路燈）
 * ============================================================================ */
const trunkMat = new THREE.MeshStandardMaterial({ color: 0x795548, roughness: 0.9 });
const pineMat = new THREE.MeshStandardMaterial({ color: 0x2e7d32, roughness: 0.8 });
const roundLeafMat = new THREE.MeshStandardMaterial({ color: 0x52b788, roughness: 0.8 });

function createPineTree(x, z, scale = 1) {
  const tree = new THREE.Group();
  tree.position.set(x, 0, z);
  tree.scale.setScalar(scale);

  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.34, 1.8, 8), trunkMat);
  trunk.position.y = 0.9;
  trunk.castShadow = true;
  tree.add(trunk);

  const crown = new THREE.Mesh(new THREE.ConeGeometry(1.4, 2.9, 8), pineMat);
  crown.position.y = 3.05;
  crown.castShadow = true;
  tree.add(crown);

  scene.add(tree);
  addColliderBox(x, z, 0.75 * scale, 0.75 * scale);
}

function createRoundTree(x, z, scale = 1) {
  const tree = new THREE.Group();
  tree.position.set(x, 0, z);
  tree.scale.setScalar(scale);

  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.32, 1.9, 8), trunkMat);
  trunk.position.y = 0.95;
  trunk.castShadow = true;
  tree.add(trunk);

  const crown = new THREE.Mesh(new THREE.SphereGeometry(1.35, 12, 12), roundLeafMat);
  crown.position.y = 2.85;
  crown.castShadow = true;
  tree.add(crown);

  scene.add(tree);
  addColliderBox(x, z, 0.75 * scale, 0.75 * scale);
}

const pineCoords = [
  [-17.2, -5.2, 1.0],
  [-4.2, -16.2, 1.1],
  [4.5, -16.0, 0.95],
  [17.2, -5.0, 1.05],
  [-17.2, 5.2, 1.0],
  [-4.5, 16.5, 1.05],
  [17.0, 4.8, 0.95],
  [17.2, 16.2, 1.1],
];
pineCoords.forEach(([x, z, s]) => createPineTree(x, z, s));

const roundTreeCoords = [
  [-16.8, -10.5, 0.92],
  [17.2, -10.5, 0.9],
  [-17.2, 10.2, 0.88],
  [5.0, 5.2, 0.82],
  [4.8, 16.2, 0.9],
  [-4.5, -5.0, 0.8],
];
roundTreeCoords.forEach(([x, z, s]) => createRoundTree(x, z, s));

const pondGroup = new THREE.Group();
pondGroup.position.set(-13.8, 0.04, 4.6);
scene.add(pondGroup);

const waterMesh = new THREE.Mesh(
  new THREE.CylinderGeometry(2.3, 2.3, 0.08, 24),
  new THREE.MeshStandardMaterial({
    color: 0x48cae4,
    roughness: 0.18,
    metalness: 0.15,
  })
);
waterMesh.receiveShadow = true;
pondGroup.add(waterMesh);

const rockMat = new THREE.MeshStandardMaterial({ color: 0x8d99ae, roughness: 0.9 });
for (let i = 0; i < 8; i++) {
  const angle = (i / 8) * Math.PI * 2;
  const rock = new THREE.Mesh(new THREE.DodecahedronGeometry(0.32 + (i % 2) * 0.12), rockMat);
  rock.position.set(Math.cos(angle) * 2.25, 0.12, Math.sin(angle) * 2.25);
  rock.scale.y = 0.65;
  rock.castShadow = true;
  pondGroup.add(rock);
}
addColliderBox(-13.8, 4.6, 3.9, 3.9);

const bushMat = new THREE.MeshStandardMaterial({ color: 0x40916c, roughness: 0.85 });
const flowerColors = [0xff4d6d, 0xffd166, 0x9b5de5, 0xffffff];

function createBush(x, z, scale = 1) {
  const bush = new THREE.Mesh(new THREE.SphereGeometry(0.55 * scale, 10, 10), bushMat);
  bush.position.set(x, 0.35 * scale, z);
  bush.scale.y = 0.72;
  bush.castShadow = true;
  scene.add(bush);
}

[
  [-11.2, -5.2, 1.0],
  [-4.2, -10.5, 0.85],
  [4.2, -10.2, 0.85],
  [12.2, -5.2, 0.95],
  [-10.8, 5.2, 0.9],
  [16.2, 9.8, 1.0],
  [16.0, 12.2, 0.8],
].forEach(([x, z, s]) => createBush(x, z, s));

for (let i = 0; i < 18; i++) {
  const fx = (i % 2 === 0 ? -1 : 1) * (4.2 + ((i * 2.3) % 12));
  const fz = (i % 3 === 0 ? -1 : 1) * (4.2 + ((i * 3.1) % 12));
  const flower = new THREE.Mesh(
    new THREE.SphereGeometry(0.14, 8, 8),
    new THREE.MeshStandardMaterial({ color: flowerColors[i % flowerColors.length] })
  );
  flower.position.set(fx, 0.14, fz);
  scene.add(flower);
}

function createBench(x, z, rotateY = 0) {
  const bench = new THREE.Group();
  bench.position.set(x, 0, z);
  bench.rotation.y = rotateY;
  const woodMat = new THREE.MeshStandardMaterial({ color: 0xa47148, roughness: 0.75 });
  const legMat = new THREE.MeshStandardMaterial({ color: 0x343a40, roughness: 0.6 });

  const seat = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.12, 0.55), woodMat);
  seat.position.y = 0.45;
  seat.castShadow = true;
  bench.add(seat);

  const back = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.42, 0.1), woodMat);
  back.position.set(0, 0.78, -0.22);
  back.castShadow = true;
  bench.add(back);

  const legL = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.45, 0.48), legMat);
  legL.position.set(-0.62, 0.22, 0);
  bench.add(legL);

  const legR = legL.clone();
  legR.position.x = 0.62;
  bench.add(legR);

  scene.add(bench);
}
createBench(-4.2, 4.2, Math.PI / 2);
createBench(4.2, -4.2, -Math.PI / 2);

function createStreetLamp(x, z) {
  const lamp = new THREE.Group();
  lamp.position.set(x, 0, z);

  const pole = new THREE.Mesh(
    new THREE.CylinderGeometry(0.08, 0.11, 3.6, 8),
    new THREE.MeshStandardMaterial({ color: 0x2b2d42, roughness: 0.5 })
  );
  pole.position.y = 1.8;
  pole.castShadow = true;
  lamp.add(pole);

  const bulb = new THREE.Mesh(
    new THREE.SphereGeometry(0.26, 12, 12),
    new THREE.MeshStandardMaterial({
      color: 0xfff3b0,
      emissive: 0xffd166,
      emissiveIntensity: 0.85,
    })
  );
  bulb.position.y = 3.7;
  lamp.add(bulb);

  scene.add(lamp);
}
[
  [-3.2, -3.2],
  [3.2, -3.2],
  [-3.2, 3.2],
  [3.2, 3.2],
].forEach(([x, z]) => createStreetLamp(x, z));

/* ============================================================================
 * 8. 3D 動物生成（貓、狗、兔子）與島上漫步邏輯
 * ============================================================================ */
const animals = [];

function createAnimal(species, x, z, furColor, accentColor) {
  const root = new THREE.Group();
  root.position.set(x, 0, z);

  const bodyGroup = new THREE.Group();
  root.add(bodyGroup);

  const furMat = new THREE.MeshStandardMaterial({ color: furColor, roughness: 0.75 });
  const accentMat = new THREE.MeshStandardMaterial({ color: accentColor, roughness: 0.65 });

  const body = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.38, 0.72), furMat);
  body.position.set(0, 0.36, 0);
  body.castShadow = true;
  bodyGroup.add(body);

  const head = new THREE.Mesh(new THREE.SphereGeometry(0.26, 14, 14), furMat);
  head.position.set(0, 0.62, 0.38);
  head.castShadow = true;
  bodyGroup.add(head);

  if (species === "cat") {
    const earGeo = new THREE.ConeGeometry(0.08, 0.22, 4);
    const earL = new THREE.Mesh(earGeo, accentMat);
    earL.position.set(-0.14, 0.9, 0.36);
    earL.rotation.z = 0.15;
    bodyGroup.add(earL);

    const earR = new THREE.Mesh(earGeo, accentMat);
    earR.position.set(0.14, 0.9, 0.36);
    earR.rotation.z = -0.15;
    bodyGroup.add(earR);

    const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.035, 0.045, 0.55, 8), furMat);
    tail.position.set(0, 0.55, -0.45);
    tail.rotation.x = -0.65;
    bodyGroup.add(tail);
  } else if (species === "dog") {
    const earGeo = new THREE.BoxGeometry(0.09, 0.22, 0.12);
    const earL = new THREE.Mesh(earGeo, accentMat);
    earL.position.set(-0.24, 0.58, 0.38);
    earL.rotation.z = 0.25;
    bodyGroup.add(earL);

    const earR = new THREE.Mesh(earGeo, accentMat);
    earR.position.set(0.24, 0.58, 0.38);
    earR.rotation.z = -0.25;
    bodyGroup.add(earR);

    const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.05, 0.28, 8), accentMat);
    tail.position.set(0, 0.55, -0.42);
    tail.rotation.x = 0.5;
    bodyGroup.add(tail);
  } else {
    const earGeo = new THREE.BoxGeometry(0.08, 0.36, 0.08);
    const earL = new THREE.Mesh(earGeo, furMat);
    earL.position.set(-0.1, 0.96, 0.36);
    earL.rotation.x = -0.1;
    bodyGroup.add(earL);

    const earR = new THREE.Mesh(earGeo, furMat);
    earR.position.set(0.1, 0.96, 0.36);
    earR.rotation.x = -0.1;
    bodyGroup.add(earR);

    const puffTail = new THREE.Mesh(new THREE.SphereGeometry(0.09, 10, 10), accentMat);
    puffTail.position.set(0, 0.36, -0.42);
    bodyGroup.add(puffTail);
  }

  const legGeo = new THREE.CylinderGeometry(0.065, 0.065, 0.22, 8);
  const legPositions = [
    [-0.15, 0.11, 0.22],
    [0.15, 0.11, 0.22],
    [-0.15, 0.11, -0.22],
    [0.15, 0.11, -0.22],
  ];
  const legs = legPositions.map(([lx, ly, lz]) => {
    const leg = new THREE.Mesh(legGeo, furMat);
    leg.position.set(lx, ly, lz);
    leg.castShadow = true;
    bodyGroup.add(leg);
    return leg;
  });

  scene.add(root);

  const initAngle = Math.random() * Math.PI * 2;
  root.rotation.y = initAngle;

  animals.push({
    species,
    root,
    bodyGroup,
    legs,
    dirX: Math.sin(initAngle),
    dirZ: Math.cos(initAngle),
    speed: species === "rabbit" ? 0.042 : 0.032,
    phase: Math.random() * Math.PI * 2,
    decisionTimer: 1.5 + Math.random() * 2.5,
  });
}

createAnimal("cat", -7.5, 4.0, 0xff9f1c, 0xe76f51);
createAnimal("cat", 7.8, -4.8, 0xadb5bd, 0x495057);
createAnimal("dog", -6.5, -4.5, 0xc68b59, 0x6f4518);
createAnimal("dog", 6.2, 14.5, 0xf8f9fa, 0x8d5524);
createAnimal("rabbit", -9.5, 15.2, 0xffffff, 0xffb3c6);
createAnimal("rabbit", 15.0, -4.5, 0xf1faee, 0xffb3c6);

/* ============================================================================
 * 9. 多位路人 NPC 生成與島上走動邏輯
 * ============================================================================ */
const npcs = [];

function createNpc({ x, z, shirtColor, pantsColor, skinColor = 0xffd1a9, hatColor = null }) {
  const root = new THREE.Group();
  root.position.set(x, 0, z);

  const npcLegLen = 0.62;
  const npcBodyH = 0.9;

  const torso = new THREE.Mesh(
    new THREE.BoxGeometry(0.8, npcBodyH, 0.48),
    new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.65 })
  );
  torso.position.y = npcLegLen + npcBodyH / 2;
  torso.castShadow = true;
  root.add(torso);

  const head = new THREE.Mesh(
    new THREE.SphereGeometry(0.4, 14, 14),
    new THREE.MeshStandardMaterial({ color: skinColor, roughness: 0.6 })
  );
  head.position.y = npcLegLen + npcBodyH + 0.42;
  head.castShadow = true;
  root.add(head);

  if (hatColor !== null) {
    const cap = new THREE.Mesh(
      new THREE.SphereGeometry(0.42, 14, 10, 0, Math.PI * 2, 0, Math.PI * 0.5),
      new THREE.MeshStandardMaterial({ color: hatColor, roughness: 0.55 })
    );
    cap.position.y = npcLegLen + npcBodyH + 0.46;
    root.add(cap);
  }

  const armGeo = new THREE.CylinderGeometry(0.12, 0.11, 0.68, 8);
  const armMat = new THREE.MeshStandardMaterial({ color: skinColor, roughness: 0.65 });

  const leftArm = new THREE.Group();
  leftArm.position.set(-0.52, npcLegLen + npcBodyH - 0.12, 0);
  const leftArmMesh = new THREE.Mesh(armGeo, armMat);
  leftArmMesh.position.y = -0.3;
  leftArmMesh.castShadow = true;
  leftArm.add(leftArmMesh);
  root.add(leftArm);

  const rightArm = new THREE.Group();
  rightArm.position.set(0.52, npcLegLen + npcBodyH - 0.12, 0);
  const rightArmMesh = new THREE.Mesh(armGeo, armMat);
  rightArmMesh.position.y = -0.3;
  rightArmMesh.castShadow = true;
  rightArm.add(rightArmMesh);
  root.add(rightArm);

  const legGeo = new THREE.CylinderGeometry(0.14, 0.13, npcLegLen, 8);
  const legMat = new THREE.MeshStandardMaterial({ color: pantsColor, roughness: 0.75 });

  const leftLeg = new THREE.Group();
  leftLeg.position.set(-0.2, npcLegLen, 0);
  const leftLegMesh = new THREE.Mesh(legGeo, legMat);
  leftLegMesh.position.y = -npcLegLen / 2;
  leftLegMesh.castShadow = true;
  leftLeg.add(leftLegMesh);
  root.add(leftLeg);

  const rightLeg = new THREE.Group();
  rightLeg.position.set(0.2, npcLegLen, 0);
  const rightLegMesh = new THREE.Mesh(legGeo, legMat);
  rightLegMesh.position.y = -npcLegLen / 2;
  rightLegMesh.castShadow = true;
  rightLeg.add(rightLegMesh);
  root.add(rightLeg);

  scene.add(root);

  const initAngle = Math.random() * Math.PI * 2;
  root.rotation.y = initAngle;

  npcs.push({
    root,
    leftArm,
    rightArm,
    leftLeg,
    rightLeg,
    dirX: Math.sin(initAngle),
    dirZ: Math.cos(initAngle),
    speed: 0.045 + Math.random() * 0.02,
    phase: Math.random() * Math.PI * 2,
    decisionTimer: 1.5 + Math.random() * 3.0,
  });
}

createNpc({ x: -1.5, z: 6.0, shirtColor: 0xff6b6b, pantsColor: 0x3d5a80, hatColor: 0xffd166 });
createNpc({ x: 1.4, z: -7.5, shirtColor: 0x4ecdc4, pantsColor: 0x2b2d42 });
createNpc({ x: -8.5, z: 0.5, shirtColor: 0xffbe0b, pantsColor: 0x4a4e69, hatColor: 0x8338ec });
createNpc({ x: 8.5, z: -1.2, shirtColor: 0x06d6a0, pantsColor: 0x1d3557 });
createNpc({ x: 3.5, z: 15.0, shirtColor: 0xf72585, pantsColor: 0x3a0ca3 });

/* ============================================================================
 * 10. 主角模型（方塊身體、球形頭、圓柱手腳、紅色帽子）
 * ============================================================================ */
const heroRoot = new THREE.Group();
heroRoot.position.set(2.5, 0, 12.5);
heroRoot.rotation.y = Math.PI;
scene.add(heroRoot);

const LEG_LEN = 0.65;
const BODY_H = 0.95;

const heroBodyRig = new THREE.Group();
heroRoot.add(heroBodyRig);

const torsoMesh = new THREE.Mesh(
  new THREE.BoxGeometry(0.85, BODY_H, 0.5),
  new THREE.MeshStandardMaterial({ color: 0x3a86ff, roughness: 0.6 })
);
torsoMesh.position.y = LEG_LEN + BODY_H / 2;
torsoMesh.castShadow = true;
heroBodyRig.add(torsoMesh);

const headMesh = new THREE.Mesh(
  new THREE.SphereGeometry(0.42, 16, 16),
  new THREE.MeshStandardMaterial({ color: 0xffd1a9, roughness: 0.6 })
);
headMesh.position.y = LEG_LEN + BODY_H + 0.44;
headMesh.castShadow = true;
heroBodyRig.add(headMesh);

const hatMat = new THREE.MeshStandardMaterial({ color: 0xe63946, roughness: 0.5 });
const hatDome = new THREE.Mesh(
  new THREE.SphereGeometry(0.45, 16, 12, 0, Math.PI * 2, 0, Math.PI * 0.55),
  hatMat
);
hatDome.position.set(0, LEG_LEN + BODY_H + 0.48, 0);
hatDome.castShadow = true;
heroBodyRig.add(hatDome);

const hatBrim = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.07, 0.35), hatMat);
hatBrim.position.set(0, LEG_LEN + BODY_H + 0.5, 0.34);
heroBodyRig.add(hatBrim);

const armGeo = new THREE.CylinderGeometry(0.13, 0.12, 0.72, 10);
const armMat = new THREE.MeshStandardMaterial({ color: 0xffd1a9, roughness: 0.65 });

const leftArmPivot = new THREE.Group();
leftArmPivot.position.set(-0.56, LEG_LEN + BODY_H - 0.12, 0);
const leftArmMesh = new THREE.Mesh(armGeo, armMat);
leftArmMesh.position.y = -0.32;
leftArmMesh.castShadow = true;
leftArmPivot.add(leftArmMesh);
heroBodyRig.add(leftArmPivot);

const rightArmPivot = new THREE.Group();
rightArmPivot.position.set(0.56, LEG_LEN + BODY_H - 0.12, 0);
const rightArmMesh = new THREE.Mesh(armGeo, armMat);
rightArmMesh.position.y = -0.32;
rightArmMesh.castShadow = true;
rightArmPivot.add(rightArmMesh);
heroBodyRig.add(rightArmPivot);

const legGeo = new THREE.CylinderGeometry(0.15, 0.14, LEG_LEN, 10);
const legMat = new THREE.MeshStandardMaterial({ color: 0x2b2d42, roughness: 0.75 });

const leftLegPivot = new THREE.Group();
leftLegPivot.position.set(-0.22, LEG_LEN, 0);
const leftLegMesh = new THREE.Mesh(legGeo, legMat);
leftLegMesh.position.y = -LEG_LEN / 2;
leftLegMesh.castShadow = true;
leftLegPivot.add(leftLegMesh);
heroBodyRig.add(leftLegPivot);

const rightLegPivot = new THREE.Group();
rightLegPivot.position.set(0.22, LEG_LEN, 0);
const rightLegMesh = new THREE.Mesh(legGeo, legMat);
rightLegMesh.position.y = -LEG_LEN / 2;
rightLegMesh.castShadow = true;
rightLegPivot.add(rightLegMesh);
heroBodyRig.add(rightLegPivot);

/* ============================================================================
 * 11. 自由調整視角控制（滑鼠拖曳旋轉 + 滾輪縮放 + 手機單指滑動轉視角）
 * ============================================================================ */
let camYaw = 0;
let camPitch = 0.62;
let camDistance = 10.5;

const MIN_PITCH = 0.18;
const MAX_PITCH = 1.28;
const MIN_DISTANCE = 4.5;
const MAX_DISTANCE = 22.0;

let isDraggingCamera = false;
let activeCamPointerId = null;
let lastPointerX = 0;
let lastPointerY = 0;

container.addEventListener("pointerdown", (e) => {
  if (gameState !== "exploring") return;
  if (activeCamPointerId !== null) return;

  activeCamPointerId = e.pointerId;
  isDraggingCamera = true;
  lastPointerX = e.clientX;
  lastPointerY = e.clientY;
  container.setPointerCapture(e.pointerId);
});

container.addEventListener("pointermove", (e) => {
  if (!isDraggingCamera || e.pointerId !== activeCamPointerId) return;
  if (gameState !== "exploring") return;

  const dx = e.clientX - lastPointerX;
  const dy = e.clientY - lastPointerY;
  lastPointerX = e.clientX;
  lastPointerY = e.clientY;

  const rotateSensitivity = 0.0065;
  camYaw -= dx * rotateSensitivity;
  camPitch = THREE.MathUtils.clamp(
    camPitch + dy * rotateSensitivity,
    MIN_PITCH,
    MAX_PITCH
  );
});

function releaseCameraPointer(e) {
  if (e.pointerId !== activeCamPointerId) return;
  isDraggingCamera = false;
  activeCamPointerId = null;
  if (container.hasPointerCapture(e.pointerId)) {
    container.releasePointerCapture(e.pointerId);
  }
}

container.addEventListener("pointerup", releaseCameraPointer);
container.addEventListener("pointercancel", releaseCameraPointer);

window.addEventListener(
  "wheel",
  (e) => {
    if (gameState !== "exploring") return;
    e.preventDefault();
    camDistance = THREE.MathUtils.clamp(
      camDistance + e.deltaY * 0.008,
      MIN_DISTANCE,
      MAX_DISTANCE
    );
  },
  { passive: false }
);

/* ============================================================================
 * 12. 輸入控制（鍵盤方向鍵 / WASD / E + F12 手機模式同步與觸控按鈕）
 * ============================================================================ */
const keysPressed = new Set();
const touchDirs = { up: false, down: false, left: false, right: false };
const mobileMediaQuery = window.matchMedia("(max-width: 900px)");

// 即時同步手機模式狀態（支援 F12 切換裝置模擬、窄螢幕與觸控裝置）
function syncMobileModeClass() {
  const viewportWidth = window.visualViewport ? window.visualViewport.width : window.innerWidth;
  const isTouch = "ontouchstart" in window || navigator.maxTouchPoints > 0;
  const isSmallScreen = viewportWidth <= 900 || mobileMediaQuery.matches;
  document.body.classList.toggle("mobile-mode", isTouch || isSmallScreen);
}
syncMobileModeClass();

if (typeof mobileMediaQuery.addEventListener === "function") {
  mobileMediaQuery.addEventListener("change", syncMobileModeClass);
} else if (typeof mobileMediaQuery.addListener === "function") {
  mobileMediaQuery.addListener(syncMobileModeClass);
}

if (window.visualViewport) {
  window.visualViewport.addEventListener("resize", syncMobileModeClass);
}

let gameState = "exploring";
let doorTargetAngle = 0;
let walkPhase = 0;
let celebrateTimer = 0;
let bannerTimeoutId = null;

const fadeOverlay = document.getElementById("fade-overlay");
const promptBox = document.getElementById("prompt-box");
const clearBanner = document.getElementById("clear-banner");
const gameFrameWrapper = document.getElementById("game-frame-wrapper");
const gameIframe = document.getElementById("game-iframe");

function getDistanceToDoor() {
  const dx = heroRoot.position.x - DOOR_WORLD_POS.x;
  const dz = heroRoot.position.z - DOOR_WORLD_POS.z;
  return Math.hypot(dx, dz);
}

function startEnterArcade() {
  if (gameState !== "exploring") return;
  if (getDistanceToDoor() > 2.0) return;

  gameState = "entering";
  isDraggingCamera = false;
  activeCamPointerId = null;
  promptBox.textContent = "正在開門走進 GAME 電玩店...";
  promptBox.classList.remove("highlight");

  doorTargetAngle = -Math.PI * 0.55;

  const targetX = ARCADE_POS.x;
  const targetZ = ARCADE_POS.z + 0.4;

  const walkIntoShop = () => {
    const dx = targetX - heroRoot.position.x;
    const dz = targetZ - heroRoot.position.z;
    const dist = Math.hypot(dx, dz);

    if (dist > 0.12) {
      const step = Math.min(dist, 0.08);
      heroRoot.position.x += (dx / dist) * step;
      heroRoot.position.z += (dz / dist) * step;
      heroRoot.rotation.y = Math.atan2(dx, dz);
      walkPhase += 0.25;
      animateLimbs(walkPhase, false);
      requestAnimationFrame(walkIntoShop);
    } else {
      fadeOverlay.classList.add("active");
      setTimeout(() => {
        gameState = "playing";
        gameFrameWrapper.classList.add("active");
        gameIframe.onload = () => {
          try {
            gameIframe.contentWindow.focus();
          } catch (_) {}
          gameIframe.focus();
        };
        gameIframe.src = "game/index.html";
      }, 360);
    }
  };

  setTimeout(walkIntoShop, 260);
}

window.addEventListener("keydown", (e) => {
  if (gameState === "playing") return;

  const code = e.code;
  if (
    ["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", "KeyW", "KeyA", "KeyS", "KeyD", "KeyE"].includes(
      code
    )
  ) {
    e.preventDefault();
  }

  keysPressed.add(code);

  if (code === "KeyE" && gameState === "exploring") {
    startEnterArcade();
  }
});

window.addEventListener("keyup", (e) => {
  keysPressed.delete(e.code);
});

window.addEventListener("blur", () => {
  keysPressed.clear();
  touchDirs.up = false;
  touchDirs.down = false;
  touchDirs.left = false;
  touchDirs.right = false;
  isDraggingCamera = false;
  activeCamPointerId = null;
});

document.querySelectorAll(".pad-btn").forEach((btn) => {
  const dir = btn.dataset.dir;

  const pressDir = (ev) => {
    ev.preventDefault();
    touchDirs[dir] = true;
    btn.classList.add("pressed");
  };

  const releaseDir = (ev) => {
    ev.preventDefault();
    touchDirs[dir] = false;
    btn.classList.remove("pressed");
  };

  btn.addEventListener("pointerdown", pressDir);
  btn.addEventListener("pointerup", releaseDir);
  btn.addEventListener("pointerleave", releaseDir);
  btn.addEventListener("pointercancel", releaseDir);
});

const btnInteract = document.getElementById("btn-interact");
btnInteract.addEventListener("pointerdown", (ev) => {
  ev.preventDefault();
  btnInteract.classList.add("pressed");
  if (gameState === "exploring") {
    startEnterArcade();
  }
});
btnInteract.addEventListener("pointerup", (ev) => {
  ev.preventDefault();
  btnInteract.classList.remove("pressed");
});
btnInteract.addEventListener("pointerleave", () => btnInteract.classList.remove("pressed"));
btnInteract.addEventListener("pointercancel", () => btnInteract.classList.remove("pressed"));

/* ============================================================================
 * 13. 接收 p5.js 遊戲過關 postMessage（{ type: "game-cleared", score }）
 * ============================================================================ */
window.addEventListener("message", (event) => {
  const data = event.data;
  if (!data || data.type !== "game-cleared") return;

  const score = typeof data.score === "number" ? data.score : 0;

  gameFrameWrapper.classList.remove("active");
  gameIframe.src = "about:blank";

  clearBanner.textContent = `闖關完成！得分 ${score} / 3`;
  clearBanner.classList.add("show");
  if (bannerTimeoutId) clearTimeout(bannerTimeoutId);
  bannerTimeoutId = setTimeout(() => {
    clearBanner.classList.remove("show");
  }, 4500);

  gameState = "exiting";
  camYaw = 0;
  camPitch = 0.62;
  doorTargetAngle = -Math.PI * 0.55;
  heroRoot.position.set(ARCADE_POS.x, 0, ARCADE_POS.z + 0.5);
  heroRoot.rotation.y = 0;
  fadeOverlay.classList.remove("active");

  const exitTargetZ = ARCADE_POS.z + ARCADE_D / 2 + 1.5;
  let reachedOutside = false;
  celebrateTimer = 0;

  const runOutStep = () => {
    if (gameState !== "exiting") return;

    if (!reachedOutside) {
      heroRoot.position.z += 0.09;
      walkPhase += 0.32;
      animateLimbs(walkPhase, false);

      if (heroRoot.position.z >= exitTargetZ) {
        reachedOutside = true;
        celebrateTimer = 0;
      }
      requestAnimationFrame(runOutStep);
      return;
    }

    celebrateTimer += 0.025;
    const jumpProgress = Math.min(celebrateTimer / 0.55, 1);
    const jumpHeight = Math.sin(jumpProgress * Math.PI) * 1.05;
    heroBodyRig.position.y = jumpHeight;

    leftArmPivot.rotation.x = -Math.PI * 0.88;
    rightArmPivot.rotation.x = -Math.PI * 0.88;
    leftLegPivot.rotation.x = 0;
    rightLegPivot.rotation.x = 0;

    if (celebrateTimer < 1.1) {
      requestAnimationFrame(runOutStep);
    } else {
      heroBodyRig.position.y = 0;
      leftArmPivot.rotation.x = 0;
      rightArmPivot.rotation.x = 0;
      doorTargetAngle = 0;
      gameState = "exploring";
    }
  };

  requestAnimationFrame(runOutStep);
});

/* ============================================================================
 * 14. 動物與路人 AI 走動、主角肢體動畫、自由相機與主迴圈
 * ============================================================================ */
function pickRandomDirection(entity) {
  const angle = Math.random() * Math.PI * 2;
  entity.dirX = Math.sin(angle);
  entity.dirZ = Math.cos(angle);
  entity.root.rotation.y = angle;
}

function updateAnimals(dt) {
  for (const animal of animals) {
    animal.decisionTimer -= dt;
    if (animal.decisionTimer <= 0) {
      pickRandomDirection(animal);
      animal.decisionTimer = 1.6 + Math.random() * 2.8;
    }

    const nextX = animal.root.position.x + animal.dirX * animal.speed;
    const nextZ = animal.root.position.z + animal.dirZ * animal.speed;

    if (!isBlocked(nextX, nextZ, 0.42)) {
      animal.root.position.x = nextX;
      animal.root.position.z = nextZ;
    } else {
      pickRandomDirection(animal);
    }

    animal.phase += animal.species === "rabbit" ? 0.28 : 0.18;
    const swing = Math.sin(animal.phase) * 0.55;
    animal.legs[0].rotation.x = swing;
    animal.legs[1].rotation.x = -swing;
    animal.legs[2].rotation.x = -swing;
    animal.legs[3].rotation.x = swing;

    if (animal.species === "rabbit") {
      animal.bodyGroup.position.y = Math.abs(Math.sin(animal.phase)) * 0.16;
    }
  }
}

function updateNpcs(dt) {
  for (const npc of npcs) {
    npc.decisionTimer -= dt;
    if (npc.decisionTimer <= 0) {
      pickRandomDirection(npc);
      npc.decisionTimer = 2.0 + Math.random() * 3.2;
    }

    const nextX = npc.root.position.x + npc.dirX * npc.speed;
    const nextZ = npc.root.position.z + npc.dirZ * npc.speed;

    if (!isBlocked(nextX, nextZ, 0.5)) {
      npc.root.position.x = nextX;
      npc.root.position.z = nextZ;
    } else {
      pickRandomDirection(npc);
    }

    npc.phase += 0.2;
    const swing = Math.sin(npc.phase) * 0.55;
    npc.leftLeg.rotation.x = swing;
    npc.rightLeg.rotation.x = -swing;
    npc.leftArm.rotation.x = -swing * 0.8;
    npc.rightArm.rotation.x = swing * 0.8;
  }
}

function animateLimbs(phase, isMoving) {
  if (!isMoving) {
    leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, 0.25);
    rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, 0.25);
    leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, 0.25);
    rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, 0.25);
    return;
  }

  const swing = Math.sin(phase) * 0.65;
  leftLegPivot.rotation.x = swing;
  rightLegPivot.rotation.x = -swing;
  leftArmPivot.rotation.x = -swing * 0.85;
  rightArmPivot.rotation.x = swing * 0.85;
}

function rotateHeroToward(targetAngle, factor = 0.24) {
  let diff = targetAngle - heroRoot.rotation.y;
  while (diff > Math.PI) diff -= Math.PI * 2;
  while (diff < -Math.PI) diff += Math.PI * 2;
  heroRoot.rotation.y += diff * factor;
}

function updateExploringMovement() {
  let rightInput = 0;
  let forwardInput = 0;

  if (keysPressed.has("ArrowUp") || keysPressed.has("KeyW") || touchDirs.up) forwardInput += 1;
  if (keysPressed.has("ArrowDown") || keysPressed.has("KeyS") || touchDirs.down) forwardInput -= 1;
  if (keysPressed.has("ArrowRight") || keysPressed.has("KeyD") || touchDirs.right) rightInput += 1;
  if (keysPressed.has("ArrowLeft") || keysPressed.has("KeyA") || touchDirs.left) rightInput -= 1;

  const isMoving = rightInput !== 0 || forwardInput !== 0;

  if (isMoving) {
    const fwdX = -Math.sin(camYaw);
    const fwdZ = -Math.cos(camYaw);
    const rightX = Math.cos(camYaw);
    const rightZ = -Math.sin(camYaw);

    let moveX = fwdX * forwardInput + rightX * rightInput;
    let moveZ = fwdZ * forwardInput + rightZ * rightInput;

    const len = Math.hypot(moveX, moveZ);
    if (len > 0) {
      moveX /= len;
      moveZ /= len;
    }

    const speed = 0.11;
    const tryX = heroRoot.position.x + moveX * speed;
    const tryZ = heroRoot.position.z + moveZ * speed;

    if (!isBlocked(tryX, heroRoot.position.z)) {
      heroRoot.position.x = tryX;
    }
    if (!isBlocked(heroRoot.position.x, tryZ)) {
      heroRoot.position.z = tryZ;
    }

    const targetYaw = Math.atan2(moveX, moveZ);
    rotateHeroToward(targetYaw, 0.24);

    walkPhase += 0.24;
    animateLimbs(walkPhase, true);
  } else {
    animateLimbs(0, false);
  }

  if (getDistanceToDoor() <= 2.0) {
    promptBox.textContent = "按 E 開門";
    promptBox.classList.add("highlight");
  } else {
    promptBox.textContent = "拖曳轉視角、滾輪縮放｜方向鍵/WASD 移動";
    promptBox.classList.remove("highlight");
  }
}

const camTargetPos = new THREE.Vector3();
const camLookTarget = new THREE.Vector3();

function computeOrbitCameraPosition(outVec) {
  const horizDist = Math.cos(camPitch) * camDistance;
  const vertDist = Math.sin(camPitch) * camDistance;

  outVec.set(
    heroRoot.position.x + Math.sin(camYaw) * horizDist,
    heroRoot.position.y + 1.2 + vertDist,
    heroRoot.position.z + Math.cos(camYaw) * horizDist
  );
}

function initCameraPosition() {
  computeOrbitCameraPosition(camTargetPos);
  camera.position.copy(camTargetPos);
  camera.lookAt(heroRoot.position.x, heroRoot.position.y + 1.2, heroRoot.position.z);
  camLookTarget.set(heroRoot.position.x, heroRoot.position.y + 1.2, heroRoot.position.z);
}

function updateCamera() {
  computeOrbitCameraPosition(camTargetPos);
  camera.position.lerp(camTargetPos, 0.25);

  camLookTarget.lerp(
    new THREE.Vector3(heroRoot.position.x, heroRoot.position.y + 1.2, heroRoot.position.z),
    0.3
  );
  camera.lookAt(camLookTarget);
}

let lastTime = performance.now();

function animate(now = performance.now()) {
  requestAnimationFrame(animate);
  const dt = Math.min((now - lastTime) / 1000, 0.1);
  lastTime = now;

  doorPivot.rotation.y = THREE.MathUtils.lerp(doorPivot.rotation.y, doorTargetAngle, 0.14);

  updateAnimals(dt);
  updateNpcs(dt);

  if (gameState === "exploring") {
    updateExploringMovement();
  }

  updateCamera();
  renderer.render(scene, camera);
}

window.addEventListener("resize", () => {
  syncMobileModeClass();
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

initCameraPosition();
animate();
```
:::
:::info
**style.css**
```css=
/* 全域重設與全螢幕鎖定 */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  user-select: none;
  -webkit-user-select: none;
  -webkit-touch-callout: none;
}

html,
body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  background-color: #141824;
  font-family: "Microsoft JhengHei", "PingFang TC", "Noto Sans TC", sans-serif;
}

/* 3D 場景全螢幕容器 */
#scene-container {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  cursor: grab;
  touch-action: none;
}

#scene-container:active {
  cursor: grabbing;
}

/* 進店／出店的黑幕過渡 */
#fade-overlay {
  position: fixed;
  inset: 0;
  background-color: #000000;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.35s ease;
  z-index: 20;
}

#fade-overlay.active {
  opacity: 1;
}

/* 畫面上方中央：闖關完成橫幅 */
#clear-banner {
  position: fixed;
  top: 24px;
  left: 50%;
  transform: translate(-50%, -140%);
  padding: 12px 28px;
  border-radius: 999px;
  background: linear-gradient(135deg, rgba(255, 45, 149, 0.95), rgba(112, 46, 255, 0.95));
  color: #ffffff;
  font-size: 20px;
  font-weight: 700;
  letter-spacing: 1px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45), 0 0 20px rgba(255, 45, 149, 0.6);
  opacity: 0;
  pointer-events: none;
  transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.3s ease;
  z-index: 15;
  white-space: nowrap;
}

#clear-banner.show {
  transform: translate(-50%, 0);
  opacity: 1;
}

/* 提示文字（預設：畫面下方中央） */
#prompt-box {
  position: fixed;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  padding: 10px 22px;
  border-radius: 12px;
  background-color: rgba(18, 20, 32, 0.82);
  border: 1px solid rgba(255, 255, 255, 0.22);
  color: #ffffff;
  font-size: 16px;
  font-weight: 600;
  letter-spacing: 0.5px;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
  z-index: 12;
  pointer-events: none;
  text-align: center;
  white-space: nowrap;
}

/* 互動提示強調樣式（例如靠近電玩店門口的「按 E 開門」） */
#prompt-box.highlight {
  background-color: rgba(255, 45, 149, 0.92);
  border-color: #ffd6eb;
  box-shadow: 0 0 20px rgba(255, 45, 149, 0.75);
}

/* 手機操作按鈕（預設隱藏，手機或窄螢幕 / 觸控模式顯示） */
#mobile-controls {
  display: none;
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 14;
}

.ctrl-btn {
  pointer-events: auto;
  border: 2px solid rgba(255, 255, 255, 0.45);
  background-color: rgba(20, 24, 38, 0.72);
  color: #ffffff;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.4);
  touch-action: none;
  transition: transform 0.08s ease, background-color 0.12s ease;
}

.ctrl-btn:active,
.ctrl-btn.pressed {
  transform: scale(0.93);
  background-color: rgba(255, 45, 149, 0.85);
}

/* 左下角方向鍵區塊 */
#dpad {
  position: fixed;
  left: 22px;
  bottom: 22px;
  width: 156px;
  height: 156px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(3, 1fr);
  gap: 6px;
}

.pad-btn {
  width: 100%;
  height: 100%;
  border-radius: 12px;
  font-size: 20px;
}

.pad-btn[data-dir="up"] {
  grid-column: 2;
  grid-row: 1;
}

.pad-btn[data-dir="left"] {
  grid-column: 1;
  grid-row: 2;
}

.pad-btn[data-dir="right"] {
  grid-column: 3;
  grid-row: 2;
}

.pad-btn[data-dir="down"] {
  grid-column: 2;
  grid-row: 3;
}

/* 右下角圓形 E 按鈕 */
.action-btn {
  position: fixed;
  right: 26px;
  bottom: 34px;
  width: 78px;
  height: 78px;
  border-radius: 50%;
  font-size: 26px;
  background-color: rgba(112, 46, 255, 0.85);
}

/* 手機模式樣式（JS 加上 .mobile-mode 時生效） */
body.mobile-mode #mobile-controls {
  display: block;
}

body.mobile-mode #prompt-box {
  top: 18px;
  bottom: auto;
  font-size: 14px;
  padding: 8px 16px;
}

body.mobile-mode #clear-banner {
  top: 64px;
  font-size: 16px;
  padding: 10px 20px;
}

/* 窄螢幕 / F12 手機模擬寬度（<= 900px）時也套用手機模式 */
@media (max-width: 900px) {
  #mobile-controls {
    display: block;
  }

  #prompt-box {
    top: 18px;
    bottom: auto;
    font-size: 14px;
    padding: 8px 16px;
  }

  #clear-banner {
    top: 64px;
    font-size: 16px;
    padding: 10px 20px;
  }
}

/* 遊戲全螢幕 iframe 遮罩層 */
#game-frame-wrapper {
  display: none;
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  background-color: #000000;
  z-index: 30;
}

#game-frame-wrapper.active {
  display: block;
}

#game-iframe {
  width: 100%;
  height: 100%;
  border: none;
  display: block;
}
```
:::
::::

![貼圖_3]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 15:26:23）

- [x] 有詢問 AI 的筆記紀錄（3 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
