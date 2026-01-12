<!DOCTYPE html>
<html lang="sk">
<head>
    <meta charset="UTF-8">
    <title>Web hry</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #0f172a;
            color: #e5e7eb;
            margin: 0;
            padding: 0;
        }
        header {
            background: #020617;
            padding: 20px;
            text-align: center;
        }
        h1 {
            margin: 0;
            font-size: 2rem;
        }
        main {
            max-width: 900px;
            margin: auto;
            padding: 20px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        .game {
            background: #020617;
            border-radius: 12px;
            padding: 16px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.3);
        }
        .game h2 {
            margin-top: 0;
        }
        .game p {
            font-size: 0.9rem;
            color: #cbd5f5;
        }
        .game a {
            display: inline-block;
            margin-top: 10px;
            padding: 10px 14px;
            background: #38bdf8;
            color: #020617;
            text-decoration: none;
            border-radius: 8px;
            font-weight: bold;
        }
        .game a:hover {
            background: #0ea5e9;
        }
        footer {
            text-align: center;
            padding: 20px;
            font-size: 0.8rem;
            color: #94a3b8;
        }
    </style>
</head>
<body>

<header>
    <h1>🎮 Web hry</h1>
    <p>Výber hier, ktoré si môžeš zahrať priamo v prehliadači</p>
</header>

<main>
    <div class="game">
        <h2>Minecraft Classic</h2>
        <p>Pôvodná verzia Minecraftu hrateľná v prehliadači.</p>
        <a href="https://classic.minecraft.net" target="_blank">Spustiť hru</a>
    </div>

    <div class="game">
        <h2>Slither.io</h2>
        <p>Online hadia hra pre viacerých hráčov.</p>
        <a href="https://slither.io" target="_blank">Spustiť hru</a>
    </div>

    <div class="game">
        <h2>Krunker</h2>
        <p>Rýchla FPS strieľačka v prehliadači.</p>
        <a href="https://krunker.io" target="_blank">Spustiť hru</a>
    </div>

    <div class="game">
        <h2>Vlastná hra</h2>
        <p>Tvoja vlastná webová hra.</p>
        <a href="#">Spustiť hru</a>
    </div>
</main>

<footer>
    © 2026 • Tvoja webstránka
</footer>

</body>
</html>
