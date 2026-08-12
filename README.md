# Lv<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Wahyu ❤️ Silvia</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      height: 100vh;
      overflow: hidden;
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .container {
      text-align: center;
      color: white;
      z-index: 2;
    }

    h1 {
      font-size: 42px;
      margin-bottom: 25px;
      text-shadow: 0 3px 10px rgba(0,0,0,0.3);
    }

    .running-text {
      width: 100vw;
      overflow: hidden;
      white-space: nowrap;
      background: rgba(255,255,255,0.2);
      padding: 15px 0;
    }

    .text {
      display: inline-block;
      font-size: 25px;
      font-weight: bold;
      animation: jalan 10s linear infinite;
    }

    @keyframes jalan {
      from {
        transform: translateX(100vw);
      }
      to {
        transform: translateX(-100%);
      }
    }

    .heart {
      position: absolute;
      bottom: -50px;
      font-size: 25px;
      animation: naik 6s linear infinite;
      opacity: 0.8;
    }

    @keyframes naik {
      0% {
        transform: translateY(0) rotate(0deg);
        opacity: 0;
      }
      20% {
        opacity: 1;
      }
      100% {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
      }
    }

    .love {
      font-size: 20px;
      margin-top: 20px;
    }
  </style>
</head>

<body>

  <div class="container">
    <h1>Wahyu ❤️ Silvia</h1>

    <div class="running-text">
      <div class="text">
        ❤️ I LOVE YOU SILVIA ❤️ I LOVE YOU SILVIA ❤️ I LOVE YOU SILVIA ❤️
      </div>
    </div>

    <div class="love">
      Selamanya bersama ❤️
    </div>
  </div>

  <script>
    function buatHati() {
      const hati = document.createElement("div");
      hati.className = "heart";
      hati.innerHTML = "❤️";

      hati.style.left = Math.random() * 100 + "vw";
      hati.style.animationDuration = (4 + Math.random() * 5) + "s";
      hati.style.fontSize = (15 + Math.random() * 25) + "px";

      document.body.appendChild(hati);

      setTimeout(() => {
        hati.remove();
      }, 9000);
    }

    setInterval(buatHati, 400);
  </script>

</body>
</html>
