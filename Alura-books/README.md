Projeto de estudos da [Alura](https://www.alura.com.br/): uma livraria virtual com front-end em **React** e uma API em **Node.js + Express**, que usa arquivos JSON para armazenar os dados.

> 🚧 **Status:** há pendências que impedem a execução do projeto neste momento. Veja [Pendências conhecidas](#-pendências-conhecidas).

## ✨ O que o projeto contém

- Cabeçalho com logo, menu e ícones
- Pesquisa de livros por nome, com dados vindos da API
- Seção de últimos lançamentos e card de recomendação
- Página de favoritos (`/favoritos`)
- API para consulta e cadastro de livros
- Controladores e serviços para listar, inserir e remover favoritos

## 🧠 Conceitos praticados

| Conceito | Onde ver |
|---|---|
| Componentes e props | `componentes/CardRecomenda` |
| Estilização com styled-components | `componentes/`, `rotas/` |
| Hooks `useState` e `useEffect` | `componentes/Pesquisa` |
| Navegação com React Router | `src/index.js` |
| Requisições HTTP com Axios | `src/servicos/` |
| Rotas, controladores e serviços | `alura-books-server/` |
| Leitura e escrita de arquivos com `fs` | `alura-books-server/servicos/` |

## 📁 Estrutura de pastas

```
Alura-books/
├── alura-books/              # Front-end (Create React App)
│   ├── public/
│   └── src/
│       ├── componentes/      # Header, Pesquisa, CardRecomenda etc.
│       ├── imagens/
│       ├── rotas/            # Home e Favoritos
│       ├── servicos/         # Chamadas à API (livros e favoritos)
│       └── index.js
└── alura-books-server/       # Back-end (Express)
    ├── controladores/
    ├── rotas/
    ├── servicos/
    ├── app.js
    ├── livros.json
    └── favoritos.json
```

## 🔌 API

Endereço base: `http://localhost:8000`

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/livros` | Lista todos os livros |
| `GET` | `/livros/:id` | Busca um livro pelo ID |
| `POST` | `/livros` | Cadastra um livro (campo `nome` obrigatório) |

Exemplo de cadastro:

```bash
curl -X POST http://localhost:8000/livros \
  -H "Content-Type: application/json" \
  -d '{"id": "9", "nome": "Meu livro", "src": "https://placehold.co/100x150"}'
```

## ▶️ Como executar

Pré-requisitos: [Node.js](https://nodejs.org/) (versão 20 ou superior) e npm.

```bash
git clone https://github.com/Ericao327/Alura-Node.Js.git
cd Alura-Node.Js/Alura-books
```

**Back-end** (porta 8000):

```bash
cd alura-books-server
npm install
node app.js
```

**Front-end** (porta 3000), em outro terminal, a partir de `Alura-books`:

```bash
cd alura-books
npm install
npm start
```

## 🐞 Pendências conhecidas

- [ ] `app.js` importa `./rotas/favorito`, mas esse arquivo não está no repositório
- [ ] `Pesquisa` importa `postFavorito`, mas o serviço exporta `postFavoritos`
- [ ] `postFavoritos` envia o ID no corpo da requisição, mas o controlador o lê de `req.params.id`
- [ ] A página de favoritos ainda não busca os dados na API

## 👤 Autor

**Eric** · [@Ericao327](https://github.com/Ericao327)
