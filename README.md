<header>
  <h1>🎮 GAMING HUB</h1>
  <p>Твой игровой портал</p>
</header>

<main>
  <div class="game">
    <h2>GTA 6</h2>
    <p>Новая часть легендарной серии</p>
    <button onclick="showGame('GTA 6')">Открыть сайт</button>
  </div>

  <div class="game">
    <h2>GTA V</h2>
    <p>Криминальный мир Лос-Сантоса</p>
    <button onclick="showGame('GTA V')">Открыть сайт</button>
  </div>

  <div class="game">
    <h2>War Thunder</h2>
    <p>Военная техника и сражения</p>
    <button onclick="showGame('War Thunder')">Открыть сайт</button>
  </div>

  <div class="game">
    <h2>Battlefield 6</h2>
    <p>Масштабные сражения</p>
    <button onclick="showGame('Battlefield 6')">Открыть сайт</button>
  </div>

  <div class="game">
    <h2>Teardown</h2>
    <p>Разрушай и исследуй мир</p>
    <button onclick="showGame('Teardown')">Открыть сайт</button>
  </div>
</main>
body {
  margin: 0;
  background: #101018;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  text-align: center;
  padding: 35px;
  background: #19192b;
}

h1 {
  color: #00eaff;
}

main {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  padding: 25px;
}

.game {
  background: #202033;
  padding: 20px;
  border-radius: 15px;
  text-align: center;
  border: 1px solid #343450;
}

button {
  background: #00c8ff;
  color: #101018;
  border: none;
  padding: 12px 20px;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: white;
}
function showGame(name) {
  const games = {
    "GTA 6": "https://www.rockstargames.com/VI",
    "GTA V": "https://www.rockstargames.com/gta-v",
    "War Thunder": "https://warthunder.com/",
    "Battlefield 6": "https://www.ea.com/games/battlefield/battlefield-6",
    "Teardown": "https://store.steampowered.com/app/1167630/Teardown/"
  };

  if (games[name]) {
    window.open(games[name], "_blank");
  }
}