# ⚡ PowerCycle

> **Pedalando por um futuro mais verde.**

Site institucional de uma iniciativa fictícia de **aluguel de bicicletas que geram energia limpa**: cada pedalada é convertida em eletricidade para a comunidade. Projeto acadêmico desenvolvido em grupo na **FIAP** (2024), com foco em front-end com Next.js e no primeiro contato com rotas de API.

---

## ✨ Funcionalidades

- 🏠 **Home** com a proposta do projeto e chamadas para ação
- 🚲 **Produtos / Planos**: planos de aluguel (Básico, Intermediário e Avançado) e mapa com os pontos de retirada (Google Maps embed)
- 📝 **Cadastro** de usuário (nome, e-mail, CPF, data de nascimento e senha)
- 🔐 **Login** validando os dados cadastrados
- 👥 **Sobre nós** com a apresentação da equipe
- 🔌 **API interna** em `/api/base-usuario` (GET e POST) usando um arquivo JSON como "banco de dados" de estudo

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Framework | **Next.js 14** (App Router) |
| UI | **React 18** + CSS por página |
| Linguagem | **TypeScript** |
| Estado | Context API (`UserProvider`) |
| Back-end | Route Handlers do Next.js + `fs` (JSON local) |

---

## 📁 Estrutura

```text
src/
├── app/
│   ├── page.tsx              # Home
│   ├── Produtos/             # Planos + mapa
│   ├── Cadastro/             # Formulário de cadastro
│   ├── Login/                # Login
│   ├── Sobre/                # Equipe
│   └── api/base-usuario/     # GET/POST de usuários
├── components/               # Header e Footer
├── context/                  # Contexto do usuário logado
├── data/base.json            # Base de usuários fictícios
├── styles/                   # CSS de cada página
└── types.ts
```

---

## ▶️ Como rodar

```bash
git clone https://github.com/G-Souto/PowerCycle.git
cd PowerCycle
npm install
npm run dev
```

Acesse **http://localhost:3000**.

> As páginas de Cadastro e Login chamam a API em `http://localhost:3000`, então rode na porta padrão.

---

## 📚 O que aprendi

- Roteamento com o **App Router** e organização de páginas no Next.js
- Criação de **Route Handlers** (GET/POST) e leitura/escrita de arquivos no servidor
- Compartilhamento de estado com **Context API**
- Trabalho em equipe dividindo telas e responsabilidades

> ⚠️ Projeto de estudo: a "base de dados" é um JSON local com dados fictícios e as senhas não são criptografadas. Em produção o correto seria um banco de dados real, hash de senha e autenticação com token.

---

## 👨‍💻 Autor

**Gustavo Souto de Melo** — [LinkedIn](https://www.linkedin.com/in/gustavo-souto-melo) · [GitHub](https://github.com/G-Souto)
