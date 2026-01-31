# Html.player
index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport"
content="width=device-width, height=device-height, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">

<title>Game Runner</title>

<style>
html, body {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: #000;
  touch-action: none;
}

/* FULLSCREEN GAME AREA */
#game {
  position: fixed;
  inset: 0;
  background: #111;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
}

/* CODE PANEL */
#panel {
  position: fixed;
  top: 0;
  left: -80%;
  width: 80%;
  height: 100%;
  background: #1e1e1e;
  z-index: 10;
  transition: 0.3s ease;
  padding: 10px;
}

#panel textarea {
  width: 100%;
  height: 75%;
  background: black;
  color: #0f0;
  font-size: 14px;
}

/* RUN BUTTON */
#run {
  width: 100%;
  padding: 14px;
  background: #2979ff;
  color: white;
  border: none;
  font-size: 18px;
}

/* OPEN STATE */
#panel.open {
  left: 0;
}
</style>
</head>

<body>

<div id="panel">
  <textarea id="code">
document.getElementById("game").innerHTML = "🚆 GAME RUNNING";
  </textarea>
  <button id="run">▶ RUN</button>
</div>

<div id="game">
  Swipe from left → to open code
</div>

<script>
/* RUN CODE */
document.getElementById("run").onclick = () => {
  document.getElementById("panel").classList.remove("open");
  eval(document.getElementById("code").value);
  fullscreen();
};

/* FULLSCREEN */
function fullscreen() {
  let d = document.documentElement;
  if (d.requestFullscreen) d.requestFullscreen();
  if (d.webkitRequestFullscreen) d.webkitRequestFullscreen();
}

/* SWIPE CONTROL */
let startX = 0;

document.addEventListener("touchstart", e => {
  startX = e.touches[0].clientX;
});

document.addEventListener("touchmove", e => {
  let x = e.touches[0].clientX;
  if (startX < 30 && x - startX > 80) {
    document.getElementById("panel").classList.add("open");
  }
  if (startX > window.innerWidth - 30 && startX - x > 80) {
    document.getElementById("panel").classList.remove("open");
  }
});

/* FORCE LANDSCAPE */
screen.orientation?.lock("landscape").catch(()=>{});
</script>

</body>
</html>
