# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>JS Drawing App</title>
<style>
  * { box-sizing: border-box; }
  body { margin: 0; font-family: "Segoe UI", Arial, sans-serif; background: linear-gradient(135deg, #667eea, #764ba2); min-height: 100vh; display: flex; flex-direction: column; align-items: center; padding: 20px; }
  h1 { color: #fff; margin: 0 0 14px; }
  .toolbar { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; justify-content: center; background: #fff; padding: 12px 16px; border-radius: 12px; box-shadow: 0 6px 20px rgba(0,0,0,.25); margin-bottom: 14px; }
  .group { display: flex; align-items: center; gap: 6px; padding-right: 12px; border-right: 1px solid #ddd; }
  .group:last-child { border: none; padding: 0; }
  button { border: 2px solid #667eea; background: #fff; color: #444; padding: 8px 12px; border-radius: 8px; cursor: pointer; font-size: 14px; transition: .15s; }
  button:hover { background: #eef0ff; }
  button.active { background: #667eea; color: #fff; }
  button.danger { border-color: #e74c3c; color: #e74c3c; }
  button.danger:hover { background: #e74c3c; color: #fff; }
  input[type=color] { width: 40px; height: 36px; border: none; background: none; cursor: pointer; }
  canvas { background: #fff; border-radius: 12px; box-shadow: 0 6px 20px rgba(0,0,0,.3); cursor: crosshair; max-width: 100%; touch-action: none; }
</style>
</head>
<body>
  <h1>🎨 JavaScript Drawing App</h1>
  <div class="toolbar">
    <div class="group">
      <button data-tool="pencil" class="active">✏️ Pencil</button>
      <button data-tool="line">📏 Line</button>
      <button data-tool="rect">▭ Rectangle</button>
      <button data-tool="circle">◯ Circle</button>
      <button data-tool="eraser">🧽 Eraser</button>
    </div>
    <div class="group">
      <label for="color">Color</label>
      <input type="color" id="color" value="#222222">
    </div>
    <div class="group">
      <label for="width">Width</label>
      <input type="range" id="width" min="1" max="40" value="4">
      <span id="widthVal">4</span>px
    </div>
    <div class="group">
      <button id="clear" class="danger">🗑️ Clear Canvas</button>
    </div>
  </div>
  <canvas id="canvas" width="900" height="500"></canvas>

<script>
  const canvas = document.getElementById("canvas");
  const ctx = canvas.getContext("2d");
  const colorInput = document.getElementById("color");
  const widthInput = document.getElementById("width");
  const widthVal = document.getElementById("widthVal");

  let tool = "pencil", drawing = false, startX = 0, startY = 0, snapshot = null;

  function fillWhite() { ctx.fillStyle = "#fff"; ctx.fillRect(0, 0, canvas.width, canvas.height); }
  fillWhite();

  function pos(e) {
    const r = canvas.getBoundingClientRect();
    return {
      x: (e.clientX - r.left) * (canvas.width / r.width),
      y: (e.clientY - r.top) * (canvas.height / r.height)
    };
  }

  function setStyle() {
    ctx.lineWidth = widthInput.value;
    ctx.lineCap = "round";
    ctx.lineJoin = "round";
    ctx.strokeStyle = tool === "eraser" ? "#fff" : colorInput.value;
  }

  canvas.addEventListener("pointerdown", e => {
    drawing = true;
    const p = pos(e);
    startX = p.x; startY = p.y;
    snapshot = ctx.getImageData(0, 0, canvas.width, canvas.height);
    setStyle();
    ctx.beginPath();
    ctx.moveTo(startX, startY);
    canvas.setPointerCapture(e.pointerId);
  });

  canvas.addEventListener("pointermove", e => {
    if (!drawing) return;
    const p = pos(e);
    if (tool === "pencil" || tool === "eraser") {
      ctx.lineTo(p.x, p.y);
      ctx.stroke();
      return;
    }
    ctx.putImageData(snapshot, 0, 0); // preview shape
    ctx.beginPath();
    if (tool === "line") {
      ctx.moveTo(startX, startY);
      ctx.lineTo(p.x, p.y);
    } else if (tool === "rect") {
      ctx.rect(startX, startY, p.x - startX, p.y - startY);
    } else if (tool === "circle") {
      const r = Math.hypot(p.x - startX, p.y - startY);
      ctx.arc(startX, startY, r, 0, Math.PI * 2);
    }
    ctx.stroke();
  });

  const stop = () => { drawing = false; ctx.beginPath(); };
  canvas.addEventListener("pointerup", stop);
  canvas.addEventListener("pointercancel", stop);

  document.querySelectorAll("[data-tool]").forEach(btn => {
    btn.addEventListener("click", () => {
      tool = btn.dataset.tool;
      document.querySelectorAll("[data-tool]").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
    });
  });

  widthInput.addEventListener("input", () => widthVal.textContent = widthInput.value);
  document.getElementById("clear").addEventListener("click", fillWhite);
</script>
</body>
</html>
```
## OUTPUT
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/7cffbe26-5d5a-4076-b994-d262403a66a7" />
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/92a0cff8-c232-4c01-8059-0b243b15632a" />

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
