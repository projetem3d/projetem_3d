# projetem_3d
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Minha Loja | Ofertas Especiais</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: #f4f6f8;
      color: #1f2937;
      line-height: 1.6;
    }

    /* Cabeçalho */
    header {
      background-color: #111827;
      color: #ffffff;
      padding: 1rem 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    header h1 {
      font-size: 1.5rem;
      letter-spacing: 0.5px;
    }

    header nav a {
      color: #d1d5db;
      text-decoration: none;
      margin-left: 1.5rem;
      font-size: 0.95rem;
    }

    header nav a:hover {
      color: #ffffff;
    }

    /* Banner Principal (Hero) */
    .hero {
      background: linear-gradient(135deg, #2563eb, #1d4ed8);
      color: #ffffff;
      text-align: center;
      padding: 4rem 1.5rem;
    }

    .hero h2 {
      font-size: 2.2rem;
      margin-bottom: 1rem;
    }

    .hero p {
      font-size: 1.1rem;
      max-width: 600px;
      margin: 0 auto 2rem;
      opacity: 0.95;
    }

    .btn-destaque {
      background-color: #10b981;
      color: #ffffff;
      padding: 0.9rem 2rem;
      border-radius: 8px;
      text-decoration: none;
      font-weight: bold;
      display: inline-block;
      transition: background 0.2s;
    }

    .btn-destaque:hover {
      background-color: #059669;
    }

    /* Vitrine de Produtos */
    .container {
      max-width: 1100px;
      margin: 3rem auto;
      padding: 0 1.5rem;
    }

    .titulo-secao {
      text-align: center;
      font-size: 1.8rem;
      margin-bottom: 2rem;
      color: #111827;
    }

    .grid-produtos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.5rem;
    }

    .card-produto {
      background: #ffffff;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
      display: flex;
      flex-direction: column;
      transition: transform 0.2s;
    }

    .card-produto:hover {
      transform: translateY(-4px);
    }

    .card-produto img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      background-color: #e5e7eb;
    }

    .card-info {
      padding: 1.25rem;
      display: flex;
      flex-direction: column;
      flex-grow: 1;
    }

    .card-info h3 {
      font-size: 1.2rem;
      margin-bottom: 0.5rem;
    }

    .card-info p {
      font-size: 0.9rem;
      color: #6b7280;
      margin-bottom: 1rem;
      flex-grow: 1;
    }

    .preco {
      font-size: 1.4rem;
      font-weight: bold;
      color: #111827;
      margin-bottom: 1rem;
    }

    .btn-comprar {
      background-color: #2563eb;
      color: #ffffff;
      text-align: center;
      padding: 0.75rem;
      border-radius: 8px;
      text-decoration: none;
      font-weight: 600;
      transition: background 0.2s;
    }

    .btn-comprar:hover {
      background-color: #1d4ed8;
    }

    /* Rodapé */
    footer {
      background-color: #111827;
      color: #9ca3af;
      text-align: center;
      padding: 2rem 1rem;
      margin-top: 4rem;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <header>
    <h1>SuaMarca</h1>
    <nav>
      <a href="#produtos">Produtos</a>
      <a href="#contato">Contato</a>
    </nav>
  </header>

  <section class="hero">
    <h2>Produtos selecionados com entrega rápida</h2>
    <p>Escolha seus itens favoritos abaixo e finalize seu pedido diretamente pelo WhatsApp com atendimento imediato.</p>
    <a href="#produtos" class="btn-destaque">Ver Ofertas</a>
  </section>

  <main class="container" id="produtos">
    <h2 class="titulo-secao">Destaques da Loja</h2>

    <div class="grid-produtos">
      <!-- Produto 1 -->
      <article class="card-produto">
        <img src="https://placehold.co" alt="Produto 1">
        <div class="card-info">
          <h3>Nome do Produto 1</h3>
          <p>Descrição curta destacando os principais benefícios e características deste item.</p>
          <div class="preco">R$ 89,90</div>
          <a href="https://wa.me" target="_blank" class="btn-comprar">Comprar no WhatsApp</a>
        </div>
      </article>

      <!-- Produto 2 -->
      <article class="card-produto">
        <img src="https://placehold.co" alt="Produto 2">
        <div class="card-info">
          <h3>Nome do Produto 2</h3>
          <p>Descrição curta destacando os principais benefícios e características deste item.</p>
          <div class="preco">R$ 129,90</div>
          <a href="https://wa.me" target="_blank" class="btn-comprar">Comprar no WhatsApp</a>
        </div>
      </article>

      <!-- Produto 3 -->
      <article class="card-produto">
        <img src="https://placehold.co" alt="Produto 3">
        <div class="card-info">
          <h3>Nome do Produto 3</h3>
          <p>Descrição curta destacando os principais benefícios e características deste item.</p>
          <div class="preco">R$ 59,90</div>
          <a href="https://wa.me" target="_blank" class="btn-comprar">Comprar no WhatsApp</a>
        </div>
      </article>
    </div>
  </main>

  <footer id="contato">
    <p>&copy; 2026 SuaMarca - Todos os direitos reservados.</p>
    <p>Atendimento via WhatsApp: (11) 99999-9999</p>
  </footer>

</body>
</html>

