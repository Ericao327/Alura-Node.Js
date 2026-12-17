# Alura - Node.js

Repositório com os projetos que desenvolvi durante meus estudos de Node.js na [Alura](https://www.alura.com.br/).

## 📂 Projetos

| Projeto | Descrição | Principais tecnologias |
|---|---|---|
| [Biblioteca Node.js](./Node-Js-Alura) | Ferramenta de linha de comando que identifica palavras repetidas em cada parágrafo de um texto | Node.js, `fs`, Commander, Chalk |
| [API com Express e MongoDB](./API%20com%20Express%20e%20MongoDB) | API REST de livros e autores, com busca, paginação e tratamento de erros | Express, MongoDB, Mongoose |
| [Alura Books](./Alura-books) | Livraria virtual com front-end e API própria, usando arquivos JSON como armazenamento | React, Express, Axios, styled-components |

> 🚧 Este é um repositório de estudos. A **API com Express e MongoDB** e o **Alura Books** têm pendências que impedem sua execução no momento.

## 🚀 Como começar

Pré-requisitos: [Node.js](https://nodejs.org/) (versão 20 ou superior) e npm.

```bash
git clone https://github.com/Ericao327/Alura-Node.Js.git
cd Alura-Node.Js
```

Cada projeto é independente e tem suas próprias dependências. Entre na pasta desejada e execute `npm install`.

### Exemplo: biblioteca de palavras repetidas

```bash
cd Node-Js-Alura
npm install
node src/cli.js -t arquivos/texto-web.txt -d resultados
```

O resultado é salvo em `resultados/resultado.txt`.

## 🧠 O que pratiquei

- Leitura e escrita de arquivos com o módulo `fs`
- Criação de ferramentas de linha de comando
- Construção de APIs REST com Express
- Modelagem e persistência de dados com MongoDB
- Middlewares, paginação e tratamento de erros
- Integração entre React e uma API em Node.js

## 👤 Autor

Desenvolvido por [Eric](https://github.com/Ericao327).
