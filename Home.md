<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Sprint 2 - ETEC Jacareí</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: #f5f7fa;
      color: #333;
      margin: 0;
      padding: 0 20px;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }

    header {
      text-align: center;
      padding: 40px 20px 20px;
    }

    header h1 {
      font-size: 2.8rem;
      margin-bottom: 10px;
      color: #2c3e50;
    }

    header p {
      font-size: 1.1rem;
      color: #7f8c8d;
      margin-top: 0;
    }

    main {
      max-width: 600px;
      margin: 20px auto 40px;
      background: white;
      padding: 30px 40px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.1);
      border-radius: 8px;
    }

    section {
      margin-bottom: 30px;
    }

    h2 {
      font-size: 1.8rem;
      color: #34495e;
      margin-bottom: 15px;
      border-bottom: 2px solid #3498db;
      padding-bottom: 8px;
    }

    a.button-link {
      display: inline-block;
      background-color: #3498db;
      color: white;
      text-decoration: none;
      padding: 12px 25px;
      border-radius: 5px;
      font-weight: 600;
      font-size: 1.1rem;
      transition: background-color 0.3s ease;
    }

    a.button-link:hover {
      background-color: #2980b9;
    }

    footer {
      text-align: center;
      padding: 20px 0 40px;
      color: #999;
      font-size: 0.9rem;
      border-top: 1px solid #ddd;
      margin-top: auto;
    }

  </style>
</head>
<body>

  <header>
    <h1>Sprint 2</h1>
    <p>Arquivos e recursos para download e visualização</p>
  </header>

  <main>
    <section>
      <h2>📦 Arquivo ZIP das Atividades 5S</h2>
      <a href="files/projeto.zip" download class="button-link">Baixar ZIP</a>
    </section>

    <section>
      <h2>🎨 Link do Jogo Interativo</h2>
      <a href="https://view.genially.com/68169d1a7306f160f7ca27f5/interactive-content-aplicando-o-5s-cooperativa" target="_blank" rel="noopener" class="button-link">Abrir Genially</a>
    </section>

    <section>
      <h2>📄 Cartilha em PDF</h2>
      <a href="files/documento.pdf" target="_blank" rel="noopener" class="button-link">Visualizar PDF</a>
    </section>
  </main>

  <footer>
    &copy; 2025 Seu Nome - Projeto Exemplo
  </footer>

</body>
</html>