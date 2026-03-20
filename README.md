# Rahul.-
Create A website 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Birthday Cake Share</title>

<!-- 📸 html2canvas CDN -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>

<style>
body {
  margin: 0;
  background: linear-gradient(to top, #ffd6e7, #fff);
  height: 100vh;
  text-align: center;
  font-family: Arial;
}

h1 {
  color: #ff4081;
}

/* Buttons */
button {
  padding: 10px 15px;
  margin: 5px;
  border: none;
  border-radius: 20px;
  background: #ff4081;
  color: white;
  cursor: pointer;
}

/* 🎂 Cake Area (capture this) */
#capture {
  position: relative;
  margin-top: 20px;
}

/* Cake */
.cake {
  position: relative;
  margin: auto;
  width: fit-content;
}

/* Layers */
.layer {
  width: 240px;
  height: 60px;
  background: #ff80ab;
  border-radius: 10px;
  margin: 5px auto;
}

/* Gallery */
.photo-gallery {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-bottom: 10px;
}

.photo-gallery img {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid white;
}

/* Candle */
.candle {
  width: 10px;
  height: 40px;
  background: white;
  margin: auto;
  position: relative;
  cursor: pointer;
}

.flame {
  width: 10px;
  height: 20px;
  background: orange;
  border-radius: 50%;
  position: absolute;
  top: -20px;
  animation: flicker 0.3s infinite;
}

@keyframes flicker {
  50% { transform: scale(1.3); }
}

</style>
</head>

<body>

<h1 id="title">🎉 Happy Birthday 🎉</h1>

<input type="file" accept="image/*" multiple onchange="loadPhotos(event)">

<br>

<button onclick="downloadCake()">📥 Download</button>
<button onclick="shareWhatsApp()">📤 Share WhatsApp</button>

<!-- 🎂 Capture Area -->
<div id="capture">

  <div class="photo-gallery" id="gallery"></div>

  <div class="cake">
    <div class="candle" onclick="blowCandle()">
      <div class="flame" id="flame"></div>
    </div>

    <div class="layer"></div>
    <div class="layer"></div>
    <div class="layer"></div>
  </div>

</div>

<script>
/* 📸 Load Photos */
function loadPhotos(event) {
  const gallery = document.getElementById("gallery");
  gallery.innerHTML = "";

  const files = event.target.files;

  for (let i = 0; i < files.length; i++) {
    const img = document.createElement("img");
    img.src = URL.createObjectURL(files[i]);
    gallery.appendChild(img);
  }
}

/* 🎂 Blow Candle */
function blowCandle() {
  document.getElementById("flame").style.display = "none";
}

/* 📥 Download Cake */
function downloadCake() {
  html2canvas(document.querySelector("#capture")).then(canvas => {
    let link = document.createElement("a");
    link.download = "birthday_cake.png";
    link.href = canvas.toDataURL();
    link.click();
  });
}

/* 📤 WhatsApp Share */
function shareWhatsApp() {
  const text = "🎂 Check out this birthday cake I made!";
  const url = "https://wa.me/?text=" + encodeURIComponent(text);
  window.open(url, "_blank");
}
</script>

</body>
</html>
