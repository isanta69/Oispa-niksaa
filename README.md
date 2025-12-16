# Oispa-niksaa
Yhdistele niksoja ja pääse viimeiseen greatest gold dry
<!DOCTYPE html>
<html lang="fi">
<head>
  <meta charset="UTF-8">
  <title>Oispa niksaa</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      background: #0f0f0f;
      color: white;
      font-family: Arial, sans-serif;
      text-align: center;
      margin: 0;
      padding: 40px 10px;
    }

    h1 {
      font-size: 3em;
      margin-bottom: 10px;
    }

    #status {
      font-size: 1.2em;
      margin-bottom: 30px;
      opacity: 0.9;
    }

    img {
      width: 220px;
      max-width: 80%;
      cursor: pointer;
      transition: transform 0.1s;
    }

    img:active {
      transform: scale(0.9);
    }

    .stats {
      margin-top: 20px;
      font-size: 1.2em;
    }

    button {
      margin-top: 25px;
      padding: 12px 20px;
      font-size: 16px;
      background: #222;
      color: white;
      border: 1px solid #555;
      cursor: pointer;
    }

    button:hover {
      background: #333;
    }

    footer {
      margin-top: 50px;
      font-size: 0.8em;
      opacity: 0.5;
    }
  </style>
</head>
<body>

  <h1>Oispa niksaa</h1>
  <div id="status">Elämä on vaikeeta.</div>

  <!-- <img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/9e868df1-e41f-42e8-8b74-c6278b012303" />
 -->
  <img src="niksaa.png" alt="niksaa" onclick="clickNiksa()">

  <div class="stats">
    <div>Pisteet: <span id="score">0</span></div>
    <div>+<span id="perClick">1</span> / klikki</div>
  </div>

  <button onclick="buyUpgrade()">Osta lisää niksaa (10)</button>

  <footer>
    tehty koska oispa niksaa
  </footer>

  <script>
    let score = Number(localStorage.getItem("score")) || 0;
    let perClick = Number(localStorage.getItem("perClick")) || 1;

    updateUI();
    updateText();

    function clickNiksa() {
      score += perClick;
      save();
      updateUI();
      updateText();
    }

    function buyUpgrade() {
      if (score >= 10) {
        score -= 10;
        perClick++;
        save();
        updateUI();
      } else {
        alert("Hirveet niksat 😔");
      }
    }

    function updateUI() {
      document.getElementById("score").textContent = score;
      document.getElementById("perClick").textContent = perClick;
    }

    function updateText() {
      const status = document.getElementById("status");

      if (score < 10) status.textContent = "Oispa niksaa...";
      else if (score < 50) status.textContent = "Niksaa vähän jo.";
      else if (score < 100) status.textContent = "Tää alkaa toimia.";
      else if (score < 250) status.textContent = "Elämä hymyilee 😎";
      else status.textContent = "NIKSAA ON LIIKAA (ei oikeesti)";
    }

    function save() {
      localStorage.setItem("score", score);
      localStorage.setItem("perClick", perClick);
    }
  </script>

</body>
</html>
