<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cho mình hỏi xíu nha</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #fff0f5;
      padding: 20px;
      overflow: hidden;
    }

    .card {
      background: #ffffff;
      border: 3px solid #ff758f;
      border-radius: 24px;
      padding: 28px 24px;
      max-width: 420px;
      width: 100%;
      text-align: center;
      box-shadow: 0 12px 30px rgba(255, 117, 143, 0.2);
      position: relative;
      z-index: 2;
    }

    .cute-img {
      width: 210px;
      max-width: 100%;
      height: auto;
      border-radius: 16px;
      margin-bottom: 18px;
      object-fit: cover;
    }

    h1 {
      color: #c9184a;
      font-size: 1.5rem;
      margin-bottom: 22px;
      line-height: 1.35;
    }

    .btn-group {
      display: flex;
      gap: 14px;
      justify-content: center;
      align-items: center;
      min-height: 54px;
      position: relative;
    }

    button {
      padding: 12px 24px;
      font-size: 1rem;
      font-weight: 700;
      border: none;
      border-radius: 999px;
      cursor: pointer;
      transition: transform 0.15s ease, background-color 0.2s ease;
    }

    #yesBtn {
      background-color: #ff4d6d;
      color: #fff;
    }

    #yesBtn:hover {
      background-color: #e03150;
      transform: scale(1.05);
    }

    #noBtn {
      background-color: #f1f3f5;
      color: #495057;
    }

    .message {
      margin-top: 18px;
      font-size: 1.1rem;
      font-weight: 600;
      color: #a4133c;
      min-height: 28px;
    }
  </style>
</head>
<body>
  <div class="card">
    <!-- Dán link ảnh GIF khác vào src="..." nếu bạn muốn đổi ảnh -->
    <img
      class="cute-img"
      src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExNGRsNmZ5b3B6eHR6b3B6eHR6b3B6eHR6b3B6eHR6b3B6eHR6/3o7abKhOpu0NwenH3O/giphy.gif"
      alt="Ảnh động dễ thương"
    />
    <h1 id="question">Làm người yêu mình nhé?</h1>

    <div class="btn-group" id="btnGroup">
      <button id="yesBtn">Đồng ý</button>
      <button id="noBtn">Không nha</button>
    </div>

    <div class="message" id="msg"></div>
  </div>

  <script>
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");
    const msg = document.getElementById("msg");
    const question = document.getElementById("question");
    const btnGroup = document.getElementById("btnGroup");

    let yesCount = 0;
    const yesTexts = [
      "Đồng ý",
      "Thật hả?",
      "Đừng chạy mà",
      "Bấm thử đi",
      "Chốt luôn đi!"
    ];

    function moveYesButton() {
      yesCount++;
      yesBtn.textContent = yesTexts[Math.min(yesCount, yesTexts.length - 1)];

      const maxX = Math.max(80, window.innerWidth - 140);
      const maxY = Math.max(80, window.innerHeight - 100);
      const randomX = Math.floor(Math.random() * maxX);
      const randomY = Math.floor(Math.random() * maxY);

      yesBtn.style.position = "fixed";
      yesBtn.style.left = randomX + "px";
      yesBtn.style.top = randomY + "px";
    }

    yesBtn.addEventListener("mouseenter", moveYesButton);
    yesBtn.addEventListener("touchstart", (e) => {
      e.preventDefault();
      moveYesButton();
    });

    noBtn.addEventListener("click", () => {
      question.textContent = "Hả? Không luôn hả :(";
      msg.textContent = "Buồn nhẹ một xíu nha!";
      btnGroup.style.display = "none";
    });
  </script>
</body>
</html>
