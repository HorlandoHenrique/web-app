<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <title>Formulário com Eventos DOM</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      padding: 30px;
    }

    .container {
      max-width: 500px;
      margin: auto;
      background: #fff;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }

    input, button {
      width: 100%;
      padding: 8px;
      margin: 6px 0;
    }

    ul {
      margin-top: 20px;
      padding: 0;
      list-style: none;
    }

    li {
      background: #e9e9e9;
      padding: 10px;
      margin-bottom: 5px;
      border-radius: 4px;
    }

    .limpar {
      background: #ff4d4d;
      color: white;
      border: none;
      margin-top: 10px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>📄 Cadastro de Usuários</h2>

    <form id="formulario">
      <input type="text" id="usuario" placeholder="Nome de usuário" />
      <input type="password" id="senha" placeholder="Senha" />
      <input type="tel" id="telefone" placeholder="Telefone" />
      <input type="date" id="nascimento" />
      <input type="email" id="email" placeholder="E-mail" />

      <button type="submit">Enviar</button>
    </form>

    <ul id="listaUsuarios"></ul>

    <button class="limpar" id="limparLista">Limpar Lista</button>
  </div>

  <script>
    const formulario = document.querySelector("#formulario");
    const lista = document.querySelector("#listaUsuarios");
    const botaoLimpar = document.querySelector("#limparLista");

    formulario.addEventListener("submit", function (event) {
      event.preventDefault(); 

      const usuario = document.querySelector("#usuario").value.trim();
      const senha = document.querySelector("#senha").value.trim();
      const telefone = document.querySelector("#telefone").value.trim();
      const nascimento = document.querySelector("#nascimento").value;
      const email = document.querySelector("#email").value.trim();

      if (!usuario || !senha || !telefone || !nascimento || !email) {
        console.error("Erro: Preencha todos os campos!");
        return;
      }

      const li = document.createElement("li");
      li.innerHTML = `
        <strong>Usuário:</strong> ${usuario}<br>
        <strong>Telefone:</strong> ${telefone}<br>
        <strong>Nascimento:</strong> ${nascimento}<br>
        <strong>Email:</strong> ${email}
      `;

      lista.appendChild(li);

      formulario.reset();
    });

    botaoLimpar.addEventListener("click", () => {
      lista.innerHTML = "";
    });
  </script>
</body>
</html>
