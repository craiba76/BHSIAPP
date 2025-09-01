<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sistema BHSI</title>
  <style>
    body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin:0; padding:20px; background:#f8f9fa; }
    header { text-align:center; padding:20px; background:#0069d9; color:white; border-radius:8px; margin-bottom:20px; }
    h1,h2 { margin:0 0 10px; }
    .form-container { background:#fff; padding:20px; border-radius:10px; margin-bottom:20px; box-shadow:0 4px 10px rgba(0,0,0,0.1); max-width:400px; margin-left:auto; margin-right:auto; }
    .form-container input, .form-container button { width:100%; padding:10px; margin:8px 0; border-radius:6px; }
    .form-container input { border:1px solid #ccc; }
    .form-container button { background:#28a745; color:white; font-size:16px; border:none; cursor:pointer; }
    .form-container button:hover { background:#218838; }
    .product-list { display:grid; grid-template-columns:repeat(auto-fit,minmax(240px,1fr)); gap:20px; }
    .product-card { background:white; padding:15px; border-radius:10px; box-shadow:0 2px 6px rgba(0,0,0,0.1); text-align:center; transition:transform 0.2s ease; }
    .product-card:hover { transform:translateY(-4px); }
    .product-card img { max-width:100%; height:160px; object-fit:cover; border-radius:6px; margin-bottom:10px; }
    .product-card h3 { margin:10px 0 5px; color:#333; }
    .product-card p { font-size:16px; font-weight:bold; color:#0069d9; }
    .delete-btn { margin-top:10px; padding:8px 12px; background:#dc3545; color:white; border:none; border-radius:6px; cursor:pointer; }
    .delete-btn:hover { background:#c82333; }
    .add-btn { margin-top:10px; padding:8px 12px; background:#007bff; color:white; border:none; border-radius:6px; cursor:pointer; }
    .add-btn:hover { background:#0056b3; }
    .pedido-container, .historico-container { max-width:600px; margin:20px auto; padding:20px; background:#fff; border-radius:10px; box-shadow:0 4px 10px rgba(0,0,0,0.1); }
    .pedido-container ul { list-style:none; padding:0; }
    .pedido-container li { padding:8px; border-bottom:1px solid #ddd; }
    .historico-container div { padding:10px; margin-bottom:10px; background:#f1f1f1; border-radius:6px; }
  </style>
</head>
<body>
<header>
  <h1>📦 Sistema BHSI</h1>
</header>

<!-- Login e Cadastro -->
<div class="form-container" id="loginDiv">
  <h2>Login</h2>
  <input type="text" id="loginNome" placeholder="Usuário" required>
  <input type="password" id="loginSenha" placeholder="Senha" required>
  <small id="loginErro" style="color:red; display:none;"></small>
  <button id="btnLogin">Entrar</button>
  <p>Não tem cadastro? <a href="#" id="linkCadastro">Clique aqui</a></p>
</div>
<div class="form-container" id="cadastroDiv" style="display:none;">
  <h2>Cadastro</h2>
  <input type="text" id="cadNome" placeholder="Nome de usuário" required>
  <input type="password" id="cadSenha" placeholder="Senha" required>
  <input type="tel" id="cadPhone" placeholder="Celular (DDD + número)" required>
  <small id="cadErro" style="color:red; display:none;"></small>
  <button id="btnCadastrar">Cadastrar</button>
  <p>Já tem cadastro? <a href="#" id="linkLogin">Faça login aqui</a></p>
</div>

<!-- Catálogo -->
<div id="catalogoDiv" style="display:none;">
  <div class="form-container">
    <h2>Novo Produto</h2>
    <input type="text" id="nome" placeholder="Nome do produto" required>
    <input type="number" id="preco" placeholder="Preço (R$)" required>
    <input type="file" id="imagem" accept="image/*">
    <button onclick="adicionarProduto()">Cadastrar Produto</button>
  </div>
  <div class="product-list" id="listaProdutos"></div>
</div>

<!-- Pedido -->
<div id="pedidoDiv" style="display:none;" class="pedido-container">
  <h2>🛒 Meu Pedido</h2>
  <ul id="listaPedido"></ul>
  <h3>Total: R$ <span id="totalPedido">0.00</span></h3>
  <button onclick="finalizarPedido()">Finalizar Pedido no WhatsApp</button>
</div>

<script>
let usuarios = JSON.parse(localStorage.getItem("usuarios")) || [];
let usuarioLogado = null;
let produtos = JSON.parse(localStorage.getItem("produtos")) || [];
let pedido = [];

document.getElementById("btnLogin").addEventListener("click", fazerLogin);
document.getElementById("btnCadastrar").addEventListener("click", cadastrarUsuario);
document.getElementById("linkCadastro").addEventListener("click", ()=>{ document.getElementById("loginDiv").style.display="none"; document.getElementById("cadastroDiv").style.display="block"; });
document.getElementById("linkLogin").addEventListener("click", ()=>{ document.getElementById("cadastroDiv").style.display="none"; document.getElementById("loginDiv").style.display="block"; });

function cadastrarUsuario(){
  const user = document.getElementById("cadNome").value.trim();
  const pass = document.getElementById("cadSenha").value.trim();
  const phone = document.getElementById("cadPhone").value.trim();
  const erro = document.getElementById("cadErro");
  erro.style.display="none";
  if(!user || !pass || !phone){ erro.innerText="⚠️ Preencha todos os campos!"; erro.style.display="block"; return; }
  if(!/^\d{10,13}$/.test(phone)){ erro.innerText="⚠️ Número inválido. Ex: 14996269554"; erro.style.display="block"; return; }
  if(usuarios.some(u=>u.user===user)){ erro.innerText="⚠️ Usuário já cadastrado!"; erro.style.display="block"; return; }
  usuarios.push({user, pass, phone});
  localStorage.setItem("usuarios", JSON.stringify(usuarios));
  alert("✅ Usuário cadastrado com sucesso!");
  document.getElementById("cadNome").value="";
  document.getElementById("cadSenha").value="";
  document.getElementById("cadPhone").value="";
  document.getElementById("cadastroDiv").style.display="none";
  document.getElementById("loginDiv").style.display="block";
}

function fazerLogin(){
  const user = document.getElementById("loginNome").value.trim();
  const pass = document.getElementById("loginSenha").value.trim();
  const erro = document.getElementById("loginErro");
  erro.style.display="none";
  const usuario = usuarios.find(u=>u.user===user && u.pass===pass);
  if(!usuario){ erro.innerText="⚠️ Usuário ou senha inválidos!"; erro.style.display="block"; return; }
  usuarioLogado = usuario;
  document.getElementById("loginDiv").style.display="none";
  document.getElementById("cadastroDiv").style.display="none";
  document.getElementById("catalogoDiv").style.display="block";
  document.getElementById("pedidoDiv").style.display="block";
  renderizarProdutos();
  renderizarPedido();
}

function adicionarProduto(){
  const nome = document.getElementById("nome").value;
  const preco = parseFloat(document.getElementById("preco").value);
  const imagemInput = document.getElementById("imagem");
  if(!nome || !preco){ alert("Preencha nome e preço!"); return; }
  let reader = new FileReader();
  reader.onload = function(e){
    produtos.push({nome, preco, imagem: e.target.result});
    localStorage.setItem("produtos", JSON.stringify(produtos));
    renderizarProdutos();
    document.getElementById("nome").value="";
    document.getElementById("preco").value="";
    imagemInput.value="";
  };
  if(imagemInput.files[0]) reader.readAsDataURL(imagemInput.files[0]);
  else { produtos.push({nome, preco, imagem: ''}); localStorage.setItem("produtos", JSON.stringify(produtos)); renderizarProdutos(); document.getElementById("nome").value=""; document.getElementById("preco").value=""; }
}

function renderizarProdutos(){
  const lista = document.getElementById("listaProdutos");
  lista.innerHTML="";
  produtos.forEach((p,i)=>{
    lista.innerHTML += `<div class="product-card">
      <img src="${p.imagem || 'https://via.placeholder.com/200'}" alt="${p.nome}">
      <h3>${p.nome}</h3>
      <p>R$ ${p.preco.toFixed(2)}</p>
      <button class="delete-btn" onclick="excluirProduto(${i})">Excluir</button>
      <button class="add-btn" onclick="adicionarAoPedido(${i})">Adicionar ao Pedido</button>
    </div>`;
  });
}

function excluirProduto(i){ produtos.splice(i,1); localStorage.setItem("produtos",JSON.stringify(produtos)); renderizarProdutos(); }

function adicionarAoPedido(i){ pedido.push(produtos[i]); renderizarPedido(); }

function renderizarPedido(){
  const lista = document.getElementById("listaPedido");
  lista.innerHTML="";
  let total=0;
  pedido.forEach((p,i)=>{ lista.innerHTML+=`<li>${p.nome} - R$ ${p.preco.toFixed(2)}</li>`; total+=p.preco; });
  document.getElementById("totalPedido").innerText=total.toFixed(2);
}

function finalizarPedido(){
  if(pedido.length===0){ alert("O pedido está vazio!"); return; }
  const items = pedido.map(p=>`${p.nome} - R$ ${p.preco.toFixed(2)}`).join('%0A');
  const total = pedido.reduce((acc,p)=>acc+p.preco,0).toFixed(2);
  const msg = `Olá, ${usuarioLogado.user}!%0ASeu pedido:%0A${items}%0ATotal: R$ ${total}`;
  const url = `https://wa.me/${usuarioLogado.phone}?text=${msg}`;
  window.open(url, '_blank');
  pedido=[];
  renderizarPedido();
}
</script>
</body>
</html>
