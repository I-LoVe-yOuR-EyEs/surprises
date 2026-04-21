<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>🎂 مفاجأة 🎂</title>

<style>
body {
  margin: 0;
  overflow: hidden;
  background: black;
  text-align: center;
  color: white;
  font-family: Arial;
}

button {
  margin-top: 40vh;
  padding: 15px 30px;
  font-size: 22px;
  border: none;
  border-radius: 12px;
  background: pink;
  cursor: pointer;
}

.heart {
  position: absolute;
  color: red;
  animation: float 4s linear infinite;
}

.message {
  position: absolute;
  top: 40%;
  width: 100%;
  font-size: 40px;
  opacity: 0;
  animation: fadeIn 3s forwards;
}

@keyframes float {
  0% {
    transform: translateY(0) scale(1);
    opacity: 1;
  }
  100% {
    transform: translateY(-800px) scale(2);
    opacity: 0;
  }
}

@keyframes fadeIn {
  to {
    opacity: 1;
  }
}
</style>
</head>

<body>

<button onclick="startHearts()">اضغطي هنا للمفاجأة 🎁</button>

<audio id="music" src="winner.mp3"></audio>

<script>
function startHearts() {
  document.querySelector("button").style.display = "none";

  // تشغيل الموسيقى
  document.getElementById("music").play();

  // ظهور النص
  let msg = document.createElement("div");
  msg.className = "message";
  msg.innerHTML = "انتي الفوز الحقيقي بحياتي ❤️";
  document.body.appendChild(msg);

  // القلوب
  setInterval(() => {
    let heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤️";

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (Math.random() * 30 + 20) + "px";

    document.body.appendChild(heart);

    setTimeout(() => {
      heart.remove();
    }, 4000);

  }, 200);
}
</script>

</body>
</html>
