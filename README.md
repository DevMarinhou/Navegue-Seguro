# 🛡️ Navegue Seguro — Guia de Segurança Digital

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![Acessibilidade](https://img.shields.io/badge/Acessibilidade-Alto%20contraste-0f7b4f?style=flat-square)](#acessibilidade)
[![GitHub Pages](https://img.shields.io/badge/Demo-GitHub%20Pages-222?style=flat-square&logo=githubpages&logoColor=white)](https://devmarinhou.github.io/Navegue-Seguro/)

Landing page **acessível** que ensina segurança digital para a terceira idade: os golpes mais comuns no WhatsApp, telefone e SMS, o que fazer se a vítima cair em um golpe, e onde procurar ajuda — com **alto contraste**, **texto ajustável** e um **teste interativo** no final.

> 🌐 **Demonstração:** [devmarinhou.github.io/Navegue-Seguro](https://devmarinhou.github.io/Navegue-Seguro/)

## 📋 Conteúdo

| Seção | O que aborda |
|---|---|
| **Os golpes mais comuns** | Falso parente no WhatsApp, falso funcionário do banco, links perigosos em SMS/e-mail |
| **Cai num golpe. E agora?** | Passo a passo: avisar o banco, avisar a família, registrar Boletim de Ocorrência |
| **Telefones e locais de ajuda** | 190, 181 (Disque Denúncia), 151 (PROCON) e atendimento presencial em Palmas/TO (DEAI, Procon Tocantins) |
| **Teste rápido** | Pergunta interativa com feedback imediato (certo/errado) |

## ✨ Acessibilidade

- **Ajuste de texto:** botões `A+` / `A-` alteram o tamanho da fonte entre 14px e 30px (variável CSS `--tamanho-fonte`).
- **Alto contraste:** texto escuro sobre fundo claro, cartões com cores semânticas (dica, alerta, ajuda).
- **Layout sem distrações:** sem pop-ups, sem animações chamativas, hierarquia clara com `h2`/`h3`.
- **Responsivo:** viewport configurado e leitura confortável no celular.

## 🛠️ Tecnologias

Projeto **sem dependências externas** — HTML5 semântico, CSS3 com variáveis e JavaScript puro:

- `index.html` — estrutura e conteúdo (seções, cartões, teste)
- `style.css` — variáveis de tema, cartões e controle de tamanho de fonte
- `script.js` — `A+`/`A-` e validação do teste de segurança

## ▶️ Como executar

**Online:** acesse [a demonstração no GitHub Pages](https://devmarinhou.github.io/Navegue-Seguro/).

**Localmente:** não há instalação — basta abrir o `index.html` em qualquer navegador (Chrome, Edge, Firefox):

```bash
git clone https://github.com/DevMarinhou/Navegue-Seguro.git
cd Navegue-Seguro
# abra index.html no navegador (duplo clique ou `start index.html` no Windows)
```

## 📁 Estrutura

```
Navegue-Seguro/
├── index.html   # conteúdo e semântica da página
├── style.css    # tema, cartões e variável --tamanho-fonte
├── script.js    # ajuste de fonte e teste interativo
└── SECURITY.md  # política de segurança do repositório
```

## 📄 Licença e segurança

Este é um projeto **acadêmico de divulgação** (FASEC — Palmas/TO). Veja [SECURITY.md](SECURITY.md) para a política de segurança do repositório.

---

*Projeto criado com foco na inclusão digital e na segurança de pessoas da terceira idade.*
