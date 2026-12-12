

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>背景透過アプリ</title>
<style>
body {
  margin: 0;
  padding: 20px;
  font-family: sans-serif;
  background: #f2f5fa;
  color: #222;
  text-align: center;
}
h1 { font-size: 25px; }
.panel {
  background: white;
  padding: 18px;
  border-radius: 18px;
  margin-top: 15px;
}
canvas {
  max-width: 100%;
  margin-top: 15px;
  background-color: white;
  background-image: conic-gradient(#ddd 25%, white 0 50%, #ddd 0 75%, white 0);
  background-size: 20px 20px;
  border-radius: 10px;
  touch-action: none;
}
button, .upload {
  border: none;
  border-radius: 12px;
  padding: 13px;
  margin: 5px;
  background: #2878ed;
  color: white;
  font-size: 15px;
}
.upload { display: inline-block; }
input[type=range] { width: 90%; }
</style>
</head>
<body>

<h1>背景透過アプリ</h1>
<p>写真の背景を透明にしよう！</p>

<div class="panel">
<label class="upload">
写真を選択
<input type="file" id="file" accept="image/*" hidden>
</label>
<br>
<canvas id="canvas"></canvas>
<p>指でなぞって消したい部分を選択</p>

<label>消す範囲</label><br>
<input type="range" id="size" min="5" max="100" value="30">
<br>

<button onclick="setMode('erase')">消す</button>
<button onclick="setMode('restore')">復元</button>
<button onclick="undo()">元に戻す</button>
<button onclick="saveImage()">PNG保存</button>
</div>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
let original = null;
let history = [];
let mode = "erase";
let drawing = false;

function setMode(m) {
  mode = m;
}

document.getElementById("file").onchange = e => {
  const file = e.target.files[0];
  if (!file) return;

  const img = new Image();
  img.onload = () => {
    const scale = Math.min(1000 / img.width, 1000 / img.height, 1);
    canvas.width = img.width * scale;
    canvas.height = img.height * scale;
    ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
    original = new Image();
    original.src = canvas.toDataURL();
    history = [];
  };
  img.src = URL.createObjectURL(file);
};

function saveHistory() {
  history.push(ctx.getImageData(0, 0, canvas.width, canvas.height));
  if (history.length > 20) history.shift();
}

function undo() {
  if (history.length) {
    ctx.putImageData(history.pop(), 0, 0);
  }
}

function position(e) {
  const r = canvas.getBoundingClientRect();
  return {
    x: (e.clientX - r.left) * canvas.width / r.width,
    y: (e.clientY - r.top) * canvas.height / r.height
  };
}

canvas.addEventListener("pointerdown", e => {
  if (!canvas.width) return;
  drawing = true;
  saveHistory();
  canvas.setPointerCapture(e.pointerId);
  draw(e);
});

canvas.addEventListener("pointermove", e => {
  if (drawing) draw(e);
});

canvas.addEventListener("pointerup", () => drawing = false);
canvas.addEventListener("pointercancel", () => drawing = false);

function draw(e) {
  const p = position(e);
  ctx.save();
  ctx.globalCompositeOperation =
    mode === "erase" ? "destination-out" : "source-over";

  if (mode === "restore" && original) {
    const img = new Image();
    img.onload = () => {
      ctx.drawImage(
        img,
        p.x - Number(document.getElementById("size").value)/2,
        p.y - Number(document.getElementById("size").value)/2,
        Number(document.getElementById("size").value),
        Number(document.getElementById("size").value)
      );
    };
    img.src = original.src;
  } else {
    ctx.beginPath();
    ctx.arc(p.x, p.y,
      Number(document.getElementById("size").value)/2,
      0, Math.PI*2);
    ctx.fill();
  }
  ctx.restore();
}

function saveImage() {
  if (!canvas.width) return alert("先に写真を選択してね！");
  const a = document.createElement("a");
  a.href = canvas.toDataURL("image/png");
  a.download = "背景透過.png";
  a.click();
}
</script>
</body>
</html>
