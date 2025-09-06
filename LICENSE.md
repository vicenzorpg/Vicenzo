<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vicenzo Rurik Dimitriev</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&display=swap" rel="stylesheet">
  <style>
    /* Estilo Geral */
    body {
      margin: 0;
      font-family: 'Playfair Display', serif;
      background-color: #0a0a0a;
      color: #f5f5f5;
    }
    a { color: #b38f00; text-decoration: none; }
    a:hover { color: #e5c100; }

    header {
      background-color: #111;
      text-align: center;
      padding: 60px 20px;
    }
    header h1 {
      font-size: 48px;
      color: #d40000;
      margin-bottom: 10px;
    }
    header p {
      font-size: 20px;
      color: #f5c6aa;
    }

    nav {
      display: flex;
      justify-content: center;
      gap: 30px;
      background-color: #111;
      padding: 15px 0;
      position: sticky;
      top: 0;
      z-index: 100;
    }
    nav a { font-weight: bold; font-size: 16px; }

    section {
      padding: 60px 20px;
      max-width: 1000px;
      margin: auto;
    }

    h2 {
      font-size: 36px;
      color: #d40000;
      border-bottom: 2px solid #b38f00;
      display: inline-block;
      margin-bottom: 30px;
    }

    .timeline {
      border-left: 3px solid #b38f00;
      padding-left: 20px;
      margin-left: 10px;
    }
    .timeline div {
      margin-bottom: 40px;
      position: relative;
    }
    .timeline div::before {
      content: '';
      width: 15px;
      height: 15px;
      background-color: #d40000;
      border-radius: 50%;
      position: absolute;
      left: -9px;
      top: 0;
    }

    .collections {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }
    .collection-card {
      background-color: #111;
      border: 2px solid #b38f00;
      padding: 20px;
      border-radius: 10px;
      transition: transform 0.3s;
    }
    .collection-card:hover { transform: scale(1.05); }

    footer {
      text-align: center;
      padding: 40px 20px;
      background-color: #111;
      color: #888;
      font-size: 14px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Vicenzo Rurik Dimitriev</h1>
    <p>"Diamantes são eternos. Assim como meu legado."</p>
  </header>

  <nav>
    <a href="#sobre">Sobre</a>
    <a href="#biografia">Biografia</a>
    <a href="#samtavro">Samtavro</a>
    <a href="#colecoes">Coleções</a>
    <a href="#timeline">Linha do Tempo</a>
  </nav>

  <section id="sobre">
    <h2>Sobre Vicenzo</h2>
    <p>Vicenzo Rurik Dimitriev, 34 anos, é um magnata russo-georgiano, fundador da joalheria de luxo Samtavro e Dom da máfia Dimitriev. Imponente e estratégico, ele controla um império que transita entre o luxo internacional e o submundo europeu.</p>
  </section>

  <section id="biografia">
    <h2>Biografia</h2>
    <p>Filho de famílias históricas da Rússia e da Geórgia, Vicenzo assumiu o império mafioso aos 20 anos após a morte do pai. Viúvo de Elisaveta Markova, transformou a Samtavro em um império de joias exclusivas e símbolo de seu poder e legado.</p>
  </section>

  <section id="samtavro">
    <h2>Samtavro Joaillerie</h2>
    <p>A Samtavro Joaillerie, fundada em Genebra, é referência mundial em joias exclusivas. Inspirada na herança do Mosteiro de Samtavro, combina tradição, luxo e sofisticação, conquistando a elite internacional.</p>
  </section>

  <section id="colecoes">
    <h2>Coleções</h2>
    <div class="collections">
      <div class="collection-card">
        <h3>Dynastia</h3>
        <p>Inspirada em coroas e brasões, simboliza poder eterno e legado familiar.</p>
      </div>
      <div class="collection-card">
        <h3>Arcanum</h3>
        <p>Safiras profundas e ametistas, representando segredos e alianças discretas.</p>
      </div>
      <div class="collection-card">
        <h3>Noctem</h3>
        <p>Joias negras que evocam mistério e força, homenagem ao luto e vingança.</p>
      </div>
      <div class="collection-card">
        <h3>Imperium</h3>
        <p>Peças monumentais, inspiradas em impérios históricos, para magnatas e líderes.</p>
      </div>
      <div class="collection-card">
        <h3>Sanguis</h3>
        <p>Rubis intensos e ouro rosado, simbolizando paixão e intensidade.</p>
      </div>
      <div class="collection-card">
        <h3>Eterna</h3>
        <p>Diamantes e pérolas, homenagem à memória de Elisaveta e à eternidade do legado.</p>
      </div>
    </div>
  </section>

  <section id="timeline">
    <h2>Linha do Tempo</h2>
    <div class="timeline">
      <div><strong>1991:</strong> Nascimento em Moscou.</div>
      <div><strong>1995:</strong> Família se muda para Tbilisi, Geórgia.</div>
      <div><strong>2008:</strong> Fundada Samtavro Joaillerie.</div>
      <div><strong>2011:</strong> Assume o trono da máfia aos 20 anos.</div>
      <div><strong>2016:</strong> Assassinato de Elisaveta Markova.</div>
      <div><strong>2025:</strong> Consolidado como Dom e magnata mundial.</div>
    </div>
  </section>

  <footer>
    © 2025 Samtavro Joaillerie | Todos os direitos reservados
  </footer>

</body>
</html>
