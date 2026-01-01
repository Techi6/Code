<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Code Generator</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6f8;
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
    }
    .box {
      background: white;
      padding: 25px;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
      width: 280px;
    }
    .code {
      font-size: 32px;
      letter-spacing: 5px;
      margin: 15px 0;
      color: #2c3e50;
    }
    .countdown {
      font-size: 18px;
      color: #e67e22;
    }
  </style>
</head>
<body>

<div class="box">
  <h2>Your Random Code</h2>
  <div class="countdown" id="countdown">Click generate</div>
  <div class="code" id="code">------</div>
  <button onclick="start()">Generate Code</button>
</div>

<script>
  function vibratePhone() {
    if ("vibrate" in navigator) {
      navigator.vibrate(5000); // 📳 vibrate for 5 seconds
    }
  }

  function start() {
    let count = 3;
    document.getElementById("code").innerText = "------";
    document.getElementById("countdown").innerText = "Generating in " + count;

    let timer = setInterval(() => {
      count--;
      if (count > 0) {
        document.getElementById("countdown").innerText = "Generating in " + count;
      } else {
        clearInterval(timer);
        let fakeCode = Math.floor(100000 + Math.random() * 900000);
        document.getElementById("countdown").innerText = "Code generated";
        document.getElementById("code").innerText = fakeCode;
        vibratePhone(); // 📳 5-second vibration
      }
    }, 1000);
  }
</script>

</body>
</html>
