<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Valentine Proposal</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #ffe6f2;
      text-align: center;
      padding: 40px;
      overflow: hidden;
    }
    .card {
      background: white;
      padding: 30px;
      border-radius: 20px;
      width: 90%;
      max-width: 500px;
      margin: auto;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
      animation: fadeIn 1.5s ease;
    }
    button {
      padding: 12px 25px;
      font-size: 18px;
      margin: 10px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
    button:hover {
      transform: scale(1.1);
      box-shadow: 0 0 15px rgba(255, 0, 120, 0.4);
    }
    .yes { background: #ff4da6; color: white; }
    .no { background: #ccc; }/* Floating Hearts */
.heart {
  position: fixed;
  color: #ff4da6;
  font-size: 25px;
  animation: floatUp 4s linear infinite;
  opacity: 0.7;
}
@keyframes floatUp {
  0% { transform: translateY(0) scale(1); opacity: 1; }
  100% { transform: translateY(-800px) scale(1.5); opacity: 0; }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

  </style>
</head>
<body>
  <div class="card" id="content">
    <h2>Payel, will you be my Valentine? 💖</h2>
    <button class="yes" onclick="firstYes()">YES</button>
    <button class="no" onclick="firstNo()">NO</button>
  </div>  <script>
    function firstYes() {
      document.getElementById('content').innerHTML = `
        <h3>On this special day, I just want to say…</h3>
        <p>You make my world brighter, my days happier, and my heart calmer.<br>
        If you allow, I want to walk this journey of life with you — hand in hand, today and always.</p>
        <h3>Will you be mine, Payel? 💕</h3>
        <button class='yes' onclick='finalYes()'>YES</button>
        <button class='no' onclick='finalNo()'>NO</button>
      `;
    }

    function firstNo() {
      alert("You cannot escape! Try again 😄");
    }

    function finalYes() {
      document.getElementById('content').innerHTML = `
        <h2>A lot of love from your Aditya 😘😘</h2>
        <button class='yes' onclick='restart()'>Use Again</button>
      `;
    }

    function finalNo() {
      alert("No is not allowed! Choose YES 😘");
    }

    function restart() {
      location.reload();
    }
  </script><audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_0f028e8a3b.mp3?filename=love-110241.mp3" type="audio/mpeg">
  </audio>  <script>
    function createHeart() {
      const heart = document.createElement('div');
      heart.classList.add('heart');
      heart.innerHTML = '💖';
      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.animationDuration = (3 + Math.random() * 3) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 5000);
    }
    setInterval(createHeart, 500);
  </script></body>
</html>
