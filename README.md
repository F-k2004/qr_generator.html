<!-- qr_generator.html -->
<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <title>📱 تولید QR کد</title>
  <style>
    body {
      font-family: sans-serif;
      background: #f9fafb;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      height: 100vh;
      text-align: center;
    }
    textarea {
      width: 300px;
      height: 80px;
      margin-bottom: 10px;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #ccc;
      font-size: 14px;
    }
    button {
      padding: 10px 20px;
      border: none;
      border-radius: 8px;
      background: #2563eb;
      color: white;
      cursor: pointer;
      margin: 5px;
      transition: 0.3s;
    }
    button:hover {
      background: #1d4ed8;
    }
    #qrcode {
      margin-top: 15px;
    }
  </style>
</head>
<body>
  <h1>📱 تولید QR کد</h1>
  <textarea id="text" placeholder="متن یا لینک را اینجا وارد کنید..."></textarea><br>
  <button onclick="generateQR()">تولید</button>
  <button onclick="clearQR()">پاک کردن</button>
  <div id="qrcode"></div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <script>
    let qr;
    function generateQR() {
      const text = document.getElementById("text").value.trim();
      if (!text) {
        alert("⚠️ لطفاً متنی وارد کنید!");
        return;
      }
      document.getElementById("qrcode").innerHTML = "";
      qr = new QRCode(document.getElementById("qrcode"), {
        text: text,
        width: 200,
        height: 200,
      });
    }
    function clearQR() {
      document.getElementById("qrcode").innerHTML = "";
      document.getElementById("text").value = "";
    }
  </script>
</body>
</html>
