<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para Tinega 💚</title>
<style>
  body {
    margin: 0;
    height: 100vh;
    overflow: hidden;
    background: radial-gradient(circle at center, #a8e6cf, #56b870);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: "Poppins", sans-serif;
  }

  /* Jacaré flutuante */
  #jacare {
    font-size: 80px;
    cursor: pointer;
    position: absolute;
    animation: flutuar 6s ease-in-out infinite;
    transition: transform 0.3s;
  }

  #jacare:hover {
    transform: scale(1.2);
  }

  @keyframes flutuar {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-25px); }
  }

  /* Pop-up da foto e mensagem */
  #popup {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: rgba(0, 0, 0, 0.7);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.6s ease;
  }

  #popup.active {
    opacity: 1;
    pointer-events: auto;
  }

  #popup img {
    width: 300px;
    height: 300px;
    object-fit: cover;
    border-radius: 20px;
    box-shadow: 0 0 25px rgba(255, 255, 255, 0.8);
    animation: aparecer 1s ease;
  }

  @keyframes aparecer {
    from { transform: scale(0.5); opacity: 0; }
    to { transform: scale(1); opacity: 1; }
  }

  #mensagem {
    color: #fff;
    font-size: 24px;
    margin-top: 20px;
    text-align: center;
    max-width: 80%;
    animation: fadeText 1.5s ease;
  }

  @keyframes fadeText {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  /* Botão de fechar */
  #fechar {
    margin-top: 25px;
    background: #fff;
    border: none;
    padding: 10px 20px;
    font-size: 16px;
    border-radius: 12px;
    cursor: pointer;
    transition: background 0.3s;
  }

  #fechar:hover {
    background: #e0e0e0;
  }
</style>
</head>
<body>

<div id="jacare">🐊</div>

<div id="popup">
  <img src="foto.jpg" alt="Foto de vocês">
  <div id="mensagem">Tinega, sou muito feliz com você e te amo mais que tudo 💚</div>
  <button id="fechar">Fechar</button>
</div>

<script>
  const jacare = document.getElementById('jacare');
  const popup = document.getElementById('popup');
  const fechar = document.getElementById('fechar');

  // movimento suave aleatório
  function moverJacare() {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 100);
    jacare.style.left = `${x}px`;
    jacare.style.top = `${y}px`;
  }

  setInterval(moverJacare, 3000);
  moverJacare();

  jacare.addEventListener('click', () => popup.classList.add('active'));
  fechar.addEventListener('click', () => popup.classList.remove('active'));
</script>

</body>
</html>
