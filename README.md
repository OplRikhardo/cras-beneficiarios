<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<title>Cadastro CRAS com Pesquisa e CRUD Completo</title>
<style>
  body { font-family: Arial, sans-serif; margin: 20px; background: #f9f9f9; }
  h1 { text-align: center; color: #333; }
  form { max-width: 500px; margin: auto; background: white; padding: 15px; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
  label { display: block; margin-top: 10px; }
  input, select, button { width: 100%; padding: 8px; margin-top: 5px; box-sizing: border-box; }
  button { cursor: pointer; border: none; border-radius: 4px; }
  button#submitBtn { background: #28a745; color: white; margin-top: 10px; }
  button#submitBtn:hover { background: #218838; }
  #busca { margin-top: 20px; padding: 8px; width: 100%; box-sizing: border-box; border: 1px solid #ccc; border-radius: 4px; }
  table { width: 100%; border-collapse: collapse; margin-top: 10px; background: white; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
  th, td { border: 1px solid #ddd; padding: 8px; text-align: center; }
  th { background: #007bff; color: white; }
  button.edit-btn { background: #ffc107; color: black; padding: 5px; margin-right: 5px; }
  button.edit-btn:hover { background: #e0a800; }
  button.delete-btn { background: #dc3545; color: white; padding: 5px; }
  button.delete-btn:hover { background: #b02a37; }
</style>
</head>
<body>

<h1>Cadastro de Beneficiários - CRAS</h1>

<form id="form">
  <input type="hidden" id="ID" />
  
  <label>Nome:</label>
  <input type="text" id="Nome" required />

  <label>Telefone:</label>
  <input type="text" id="Telefone" />

  <label>NIS:</label>
  <input type="text" id="NIS" />

  <label>Idade:</label>
  <input type="number" id="Idade" />

  <label>CPF:</label>
  <input type="text" id="CPF" />

  <label>Endereço:</label>
  <input type="text" id="Endereco" />

  <label>Sexo:</label>
  <select id="Sexo">
    <option value="">Selecione</option>
    <option>Masculino</option>
    <option>Feminino</option>
    <option>Outro</option>
  </select>

  <label>Grupo de Convivência:</label>
  <input type="text" id="Grupo" />

  <button type="submit" id="submitBtn">Cadastrar</button>
</form>

<label for="busca">Pesquisar:</label>
<input type="text" id="busca" placeholder="Digite nome, CPF, NIS ou grupo" />

<table id="tabela">
  <thead>
    <tr>
      <th>Nome</th>
      <th>Telefone</th>
      <th>NIS</th>
      <th>Idade</th>
      <th>CPF</th>
      <th>Endereço</th>
      <th>Sexo</th>
      <th>Grupo</th>
      <th>Ações</th>
    </tr>
  </thead>
  <tbody></tbody>
</table>

<script>
  const scriptURL = "https://script.google.com/macros/s/AKfycbwzu3IRA3mHZAyK1wHNpxlo4fktDo9WWJ3eaIjX0RF0wLApCV6IhuJvJlOVdE4vYPAW/exec";
  const form = document.getElementById("form");
  const tabela = document.querySelector("#tabela tbody");
  const campoBusca = document.getElementById("busca");

  let editMode = false;

  form.addEventListener("submit", e => {
    e.preventDefault();

    let dados = new URLSearchParams({
      ID: document.getElementById("ID").value,
      Nome: document.getElementById("Nome").value,
      Telefone: document.getElementById("Telefone").value,
      NIS: document.getElementById("NIS").value,
      Idade: document.getElementById("Idade").value,
      CPF: document.getElementById("CPF").value,
      Endereco: document.getElementById("Endereco").value,
      Sexo: document.getElementById("Sexo").value,
      Grupo: document.getElementById("Grupo").value,
      acao: editMode ? "editar" : "cadastrar"
    });

    fetch(scriptURL, { method: "POST", body: dados })
      .then(res => res.text())
      .then(() => {
        alert(editMode ? "Registro atualizado!" : "Cadastro realizado!");
        form.reset();
        document.getElementById("ID").value = "";
        document.getElementById("submitBtn").textContent = "Cadastrar";
        editMode = false;
        carregarDados();
      })
      .catch(console.error);
  });

  function carregarDados() {
    fetch(scriptURL)
      .then(res => res.json())
      .then(dados => {
        tabela.innerHTML = "";
        for (let i = 1; i < dados.length; i++) {
          const linha = dados[i];
          const tr = document.createElement("tr");
          tr.innerHTML = `
            <td>${linha[1]}</td>
            <td>${linha[2]}</td>
            <td>${linha[3]}</td>
            <td>${linha[4]}</td>
            <td>${linha[5]}</td>
            <td>${linha[6]}</td>
            <td>${linha[7]}</td>
            <td>${linha[8]}</td>
            <td>
              <button class="edit-btn" onclick="editar('${linha[0]}','${linha[1]}','${linha[2]}','${linha[3]}','${linha[4]}','${linha[5]}','${linha[6]}','${linha[7]}','${linha[8]}')">Editar</button>
              <button class="delete-btn" onclick="excluir('${linha[0]}')">Excluir</button>
            </td>
          `;
          tabela.appendChild(tr);
        }
        filtrarTabela();
      });
  }

  function editar(id, nome, tel, nis, idade, cpf, endereco, sexo, grupo) {
    document.getElementById("ID").value = id;
    document.getElementById("Nome").value = nome;
    document.getElementById("Telefone").value = tel;
    document.getElementById("NIS").value = nis;
    document.getElementById("Idade").value = idade;
    document.getElementById("CPF").value = cpf;
    document.getElementById("Endereco").value = endereco;
    document.getElementById("Sexo").value = sexo;
    document.getElementById("Grupo").value = grupo;

    document.getElementById("submitBtn").textContent = "Salvar Alterações";
    editMode = true;
  }

  function excluir(id) {
    if (confirm("Confirma exclusão deste beneficiário?")) {
      let dados = new URLSearchParams({ ID: id, acao: "excluir" });
      fetch(scriptURL, { method: "POST", body: dados })
        .then(() => {
          alert("Registro excluído!");
          carregarDados();
          if (editMode && document.getElementById("ID").value === id) {
            form.reset();
            document.getElementById("submitBtn").textContent = "Cadastrar";
            editMode = false;
          }
        })
        .catch(console.error);
    }
  }

  function filtrarTabela() {
    const filtro = campoBusca.value.toLowerCase();
    const linhas = tabela.getElementsByTagName("tr");

    for (let i = 0; i < linhas.length; i++) {
      const colunas = linhas[i].getElementsByTagName("td");
      if (colunas.length > 0) {
        const nome = colunas[0].textContent.toLowerCase();
        const nis = colunas[2].textContent.toLowerCase();
        const cpf = colunas[4].textContent.toLowerCase();
        const grupo = colunas[7].textContent.toLowerCase();

        if (nome.includes(filtro) || cpf.includes(filtro) || nis.includes(filtro) || grupo.includes(filtro)) {
          linhas[i].style.display = "";
        } else {
          linhas[i].style.display = "none";
        }
      }
    }
  }

  campoBusca.addEventListener("input", filtrarTabela);

  carregarDados();
</script>

</body>
</html>
