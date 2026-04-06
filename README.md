# index.html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ぽこポケ設計図ビューア</title>

<style>
body {
  margin:0;
  font-family:sans-serif;
  background:#0f172a;
  color:white;
  text-align:center;
}

header {
  padding:10px;
  background:#1e293b;
  font-size:18px;
}

.controls {
  margin:10px;
}

button {
  padding:10px 15px;
  margin:5px;
  border:none;
  border-radius:8px;
  background:#38bdf8;
  color:white;
  font-size:16px;
}

.grid {
  display:grid;
  justify-content:center;
  margin:10px auto;
}

.cell {
  width:18px;
  height:18px;
  border:1px solid rgba(255,255,255,0.1);
}

.S { background:#d6b38c; }
.P { background:#f9a8d4; }
.B { background:#7dd3fc; }
.C { background:#22d3ee; }
.W { background:#ffffff; }
</style>
</head>

<body>

<header>🌊 マーメイド設計図ビューア</header>

<div class="controls">
  <button onclick="prevLayer()">⬇ 下の層</button>
  <span id="layerText">Y=0</span>
  <button onclick="nextLayer()">⬆ 上の層</button>
</div>

<div id="grid" class="grid"></div>

<script>

const sizeX = 41;
const sizeZ = 31;

let currentLayer = 0;

// 簡易データ（例）
const layers = [];

// 全層初期化
for(let y=0;y<=25;y++){
  let layer = [];
  for(let z=0;z<sizeZ;z++){
    let row = [];
    for(let x=0;x<sizeX;x++){
      row.push("S");
    }
    layer.push(row);
  }
  layers.push(layer);
}

// ▼ カスタム配置（ここに設計図入れる）

// 貝殻（中心）
for(let y=3;y<=10;y++){
  let radius = 8 - (y-3);
  for(let x=0;x<sizeX;x++){
    for(let z=0;z<sizeZ;z++){
      let dx = x-20;
      let dz = z-18;
      if(dx*dx + dz*dz <= radius*radius){
        layers[y][z][x] = (y>8) ? "W" : "C";
      }
    }
  }
}

// 波建築
for(let y=3;y<=9;y++){
  for(let x=10;x<=20;x++){
    for(let z=10;z<=20;z++){
      if(Math.abs(x-15)+Math.abs(z-15) < 10-(y-3)){
        layers[y][z][x] = (y%2==0) ? "B" : "C";
      }
    }
  }
}

// 描画
function render(){
  document.getElementById("layerText").innerText = "Y=" + currentLayer;

  const grid = document.getElementById("grid");
  grid.innerHTML = "";
  grid.style.gridTemplateColumns = `repeat(${sizeX}, 18px)`;

  for(let z=0;z<sizeZ;z++){
    for(let x=0;x<sizeX;x++){
      let cell = document.createElement("div");
      cell.className = "cell " + layers[currentLayer][z][x];
      grid.appendChild(cell);
    }
  }
}

function nextLayer(){
  if(currentLayer < layers.length-1){
    currentLayer++;
    render();
  }
}

function prevLayer(){
  if(currentLayer > 0){
    currentLayer--;
    render();
  }
}

render();

</script>

</body>
</html>
