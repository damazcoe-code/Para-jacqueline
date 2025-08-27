<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Para Jacqueline 💌</title>
  <style>
    body {
      font-family: "Segoe UI", sans-serif;
      background: #ffeaf4;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      flex-direction: column;
      text-align: center;
    }
    .card {
      background: white;
      padding: 20px 30px;
      border-radius: 15px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
      max-width: 300px;
      display: none;
      animation: fadeIn 0.6s ease forwards;
    }
    button {
      margin-top: 20px;
      padding: 10px 20px;
      border: none;
      border-radius: 10px;
      background: #ff6fa5;
      color: white;
      font-size: 16px;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      background: #ff4f8c;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: scale(0.9); }
      to { opacity: 1; transform: scale(1); }
    }
  </style>
</head>
<body>
  <div id="step1" class="card" style="display:block;">
    <p>💌 Tengo algo para ti...</p>
    <button onclick="showStep(2)">Abrir</button>
  </div>

  <div id="step2" class="card">
    <p>Te amo Jacqueline ❤️</p>
    <button onclick="showStep(3)">💗</button>
  </div>

  <div id="step3" class="card">
    <p>Amo a Jacqueline,<br>atte: EMI 💕</p>
  </div>

  <script>
    function showStep(step) {
      document.querySelectorAll('.card').forEach(el => el.style.display = 'none');
      document.getElementById('step' + step).style.display = 'block';
    }
  </script>
</body>
</html>
