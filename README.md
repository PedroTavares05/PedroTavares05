<%- include("../partials/header") %>

<main class="container mt-4">
  <div class="card">
    <div class="card-body">
      <h4 class="mb-3">Editar Produto #<%= produto.id %></h4>

      <!-- O action PRECISA levar o ID na URL e usar method="POST" -->
      <form action="/produtos/editar/<%= produto.id %>" method="POST">
        <div class="mb-3">
          <label for="codigo" class="form-label">Código</label>
          <input name="codigo" type="text" class="form-control" id="codigo" value="<%= produto.codigo %>" required>
        </div>

        <div class="mb-3">
          <label for="nome" class="form-label">Nome</label>
          <input name="nome" type="text" class="form-control" id="nome" value="<%= produto.nome %>" required>
        </div>

        <div class="mb-3">
          <label for="categoria" class="form-label">Categoria</label>
          <select name="categoria" class="form-select" id="categoria" required>
            <option value="fruta" <%= produto.categoria === 'fruta' ? 'selected' : '' %>>Fruta</option>
            <option value="legume" <%= produto.categoria === 'legume' ? 'selected' : '' %>>Legume</option>
            <option value="verdura" <%= produto.categoria === 'verdura' ? 'selected' : '' %>>Verdura</option>
          </select>
        </div>

        <div class="mb-3">
          <label for="preco" class="form-label">Preço</label>
          <input name="preco" type="number" step="0.01" min="0" max="99999" class="form-control" id="preco" value="<%= produto.preco %>" required>
        </div>

        <div class="mb-3">
          <label for="imagem" class="form-label">Imagem (URL)</label>
          <input name="imagem" type="text" class="form-control" id="imagem" value="<%= produto.imagem %>">
        </div>

        <div class="mb-3">
          <label for="status" class="form-label">Status</label>
          <select name="status" class="form-select" id="status" required>
            <option value="ativo" <%= produto.status === 'ativo' ? 'selected' : '' %>>Ativo</option>
            <option value="inativo" <%= produto.status === 'inativo' ? 'selected' : '' %>>Inativo</option>
          </select>
        </div>

        <button type="submit" class="btn btn-success">Salvar Alterações</button>
        <a href="/produtos/listar" class="btn btn-secondary">Cancelar</a>
      </form>
    </div>


<%- include("../partials/header") %>

<main class="container mt-4">
  <div class="card">
    <div class="card-body">
      <h4 class="mb-3">Cadastrar Produto</h4>

      <form action="/produtos/cadastrar" method="POST">
        <div class="mb-3">
          <label for="codigo" class="form-label">Código</label>
          <input name="codigo" type="text" class="form-control" id="codigo" placeholder="VER-01" required>
        </div>

        <div class="mb-3">
          <label for="nome" class="form-label">Nome</label>
          <input name="nome" type="text" class="form-control" id="nome" placeholder="Banana" required>
        </div>

        <div class="mb-3">
          <label for="categoria" class="form-label">Categoria</label>
          <select name="categoria" class="form-select" id="categoria" required>
            <option value="" selected disabled>Selecione uma categoria...</option>
            <option value="fruta">Fruta</option>
            <option value="legume">Legume</option>
            <option value="verdura">Verdura</option>
          </select>
        </div>

        <div class="mb-3">
          <label for="preco" class="form-label">Preço</label>
          <input name="preco" type="number" step="0.01" min="0" max="99999" class="form-control" id="preco" placeholder="15.60" required>
        </div>

        <div class="mb-3">
          <label for="imagem" class="form-label">Imagem (URL)</label>
          <input name="imagem" type="text" class="form-control" id="imagem" placeholder="https://...">
        </div>

        <div class="mb-3">
          <label for="status" class="form-label">Status</label>
          <select name="status" class="form-select" id="status" required>
            <option value="ativo" selected>Ativo</option>
            <option value="inativo">Inativo</option>
          </select>
        </div>

        <button type="submit" class="btn btn-success">Cadastrar</button>
      </form>
    </div>
  </div>
</main>

<%- include("../partials/footer") %>




<%- include("../partials/header") %>

<main class="container mt-4">
  <div class="d-flex justify-content-between align-items-center mb-3">
    <h3>Produtos Cadastrados</h3>
    <a href="/produtos/cadastrar" class="btn btn-primary">Novo Produto</a>
  </div>

  <table class="table table-striped table-hover align-middle">
    <thead>
      <tr>
        <th scope="col">ID</th>
        <th scope="col">Código</th>
        <th scope="col">Nome</th>
        <th scope="col">Categoria</th>
        <th scope="col">Preço</th>
        <th scope="col">Imagem</th>
        <th scope="col">Status</th>
        <th scope="col">Operações</th>
      </tr>
    </thead>
    <tbody>
      <% if (produtos.length === 0) { %>
        <tr>
          <td colspan="8" class="text-center">Nenhum produto ativo encontrado.</td>
        </tr>
      <% } else { %>
        <% produtos.forEach(p => { %>
          <tr>
            <td><%= p.id %></td>
            <td><%= p.codigo %></td>
            <td><%= p.nome %></td>
            <td><%= p.categoria %></td>
            <td>R$ <%= Number(p.preco).toFixed(2) %></td>
            <td>
              <% if (p.imagem) { %>
                <img src="<%= p.imagem %>" alt="<%= p.nome %>" style="width: 64px; height: 64px; object-fit: cover;">
              <% } else { %>
                <span class="text-muted">Sem foto</span>
              <% } %>
            </td>
            <td><%= p.status %></td>
            <td>
              <a href="/produtos/editar/<%= p.id %>" class="btn btn-outline-warning btn-sm">
                Editar
              </a>

              <form action="/produtos/excluir/<%= p.id %>" method="POST" class="d-inline" onsubmit="return confirm('Deseja desativar este produto?')">
                <button type="submit" class="btn btn-outline-danger btn-sm">
                  Excluir
                </button>
              </form>
            </td>
          </tr>
        <% }) %>
      <% } %>
    </tbody>
  </table>
</main>

<%- include("../partials/footer") %>

  </div>
</main>

<%- include("../partials/footer") %>



<h1 align="left">👋 Hi there, I'm Pedro Henrique!</h1>

###

<p align="left">🎓 I'm 18 years old, a high school student, and currently enrolled in two technical courses:  <br>- 💻 Web Development  <br>- 🖥️ Computer Science / IT  <br><br>🚀 Right now, I'm learning and practicing:  <br>- ⚡ Hardware Mobile  <br>- 🖥️ C#<br></p>

###

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="40" alt="javascript logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="40" alt="typescript logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="40" alt="react logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" height="40" alt="html5 logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" height="40" alt="css logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" height="40" alt="csharp logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" height="40" alt="mysql logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dotnetcore/dotnetcore-original.svg" height="40" alt="dotnetcore logo"  />
</div>

###

<img align="right" height="100" src="https://media.tenor.com/8QTiEfTe1RoAAAAj/niko-oneshot.gif"  />

###


<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PedroTavares05/PedroTavares05/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PedroTavares05/PedroTavares05/output/pacman-contribution-graph.svg">
  <img alt="pacman contribution graph" src="https://raw.githubusercontent.com/PedroTavares05/PedroTavares05/output/pacman-contribution-graph.svg">
</picture>

###
