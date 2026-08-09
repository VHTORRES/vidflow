# 🎥 VidFlow

Uma plataforma moderna para descobrir, organizar e assistir vídeos, desenvolvida com **HTML**, **CSS**, **JavaScript** e **Backend Node.js**.

**🌐 Link do projeto:** [vidflow-drab.vercel.app](https://vidflow-drab.vercel.app)  
**📦 Repositório:** [github.com/VHTORRES/vidflow](https://github.com/VHTORRES/vidflow)

## 📋 Sobre o Projeto

VidFlow é uma aplicação web completa que funciona como uma plataforma de vídeos, permitindo aos usuários descobrir, buscar e gerenciar conteúdo de vídeo de forma intuitiva e responsiva. O projeto combina frontend moderno com um backend robusto.

## 🎯 Funcionalidades

- ✅ **Catálogo de Vídeos** - Visualize uma grande variedade de conteúdo
- ✅ **Busca e Filtros** - Encontre facilmente o que procura
- ✅ **Interface Responsiva** - Perfeito em desktop, tablet e mobile
- ✅ **Backend Integrado** - API Node.js para gerenciar dados
- ✅ **Design Moderno** - UI/UX limpa e profissional
- ✅ **Performance Otimizada** - Carregamento rápido e fluido
- ✅ **Deploy em Produção** - Hospedado no Vercel

## 🛠️ Tecnologias Utilizadas

### Frontend
- **HTML5** - Estrutura semântica
- **CSS3** - Estilos e design responsivo
- **JavaScript (Vanilla)** - Lógica da aplicação
- **ESLint** - Qualidade de código

### Backend
- **Node.js** - Runtime JavaScript
- **Express** (provável) - Framework web
- **API RESTful** - Comunicação cliente-servidor

### Deploy
- **Vercel** - Plataforma de hospedagem

## 📁 Estrutura do Projeto

```
vidflow/
│
├── backend/            # Servidor Node.js e API
│   ├── routes/        # Rotas da API
│   ├── controllers/   # Lógica dos endpoints
│   └── server.js      # Configuração do servidor
│
├── css/               # Estilos da aplicação
│   └── styles.css
│
├── img/               # Imagens e assets
│
├── index.html         # Página principal
├── script.js          # JavaScript do frontend
├── package.json       # Dependências do projeto
├── .eslintrc.json    # Configuração do ESLint
└── .gitignore        # Arquivos ignorados pelo Git
```

## 🚀 Como Usar

### 1. **Acessar a aplicação em produção**
Visite diretamente: **[vidflow-drab.vercel.app](https://vidflow-drab.vercel.app)**

### 2. **Clonar e rodar localmente**

#### Pré-requisitos
- Node.js 14+ instalado
- npm ou yarn

#### Instalação
```bash
git clone https://github.com/VHTORRES/vidflow.git
cd vidflow
```

#### Instale as dependências
```bash
npm install
```

#### Inicie o servidor de desenvolvimento
```bash
npm start
# ou
npm run dev
```

O aplicativo estará disponível em `http://localhost:3000` (ou outra porta configurada)

#### Build para produção
```bash
npm run build
```

## 📖 Scripts Disponíveis

| Script | Descrição |
|--------|-----------|
| `npm install` | Instala todas as dependências |
| `npm start` | Inicia o servidor em produção |
| `npm run dev` | Inicia o servidor com nodemon (auto-reload) |
| `npm run build` | Cria a versão otimizada para produção |

## 🌐 Deploy no Vercel

O projeto está configurado para deploy automático no Vercel. Qualquer push para a branch `main` dispara um novo build e deploy automaticamente.

**Acessar em produção:** [vidflow-drab.vercel.app](https://vidflow-drab.vercel.app)

## 🔗 Estrutura Frontend-Backend

A aplicação segue a arquitetura cliente-servidor:

```
Frontend (HTML/CSS/JS)
    ↓ (requisições HTTP)
Backend API (Node.js)
    ↓ (responde com dados JSON)
Frontend (atualiza a UI)
```

## 💡 Conceitos Aprendidos

Este projeto consolidou conhecimentos sobre:
- Desenvolvimento Full Stack (Frontend + Backend)
- HTML5 semântico
- CSS3 responsivo
- JavaScript vanilla (DOM manipulation, fetch API, etc)
- Requisições HTTP (GET, POST, PUT, DELETE)
- RESTful API design
- Integração Frontend-Backend
- Node.js e Express
- Qualidade de código com ESLint
- Git e versionamento
- Deploy em produção


## 📄 Licença

Este projeto é educacional e foi desenvolvido como parte do aprendizado em desenvolvimento Full Stack.

## 👤 Autor

**[VHTORRES](https://github.com/VHTORRES)**

## 🤝 Contribuições

Sugestões e melhorias são bem-vindas! Sinta-se livre para abrir uma issue ou pull request.

---

**Desenvolvido com ❤️ para criar uma experiência incrível de vídeos**
