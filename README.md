# 🧱 Minecraft API Explorer

Aplicação web desenvolvida em **React** (com **Vite**) para explorar **skins de jogadores** (avatar e corpo 3D) e monitorar o **status de servidores em tempo real** para **Minecraft Java Edition** e **Bedrock Edition**, com arquitetura modular e autenticação em memória durante a execução.

## ✨ Funcionalidades
- Autenticação em memória (login, cadastro com validação de duplicidade e conta demo)
- Consulta de skins (Java e Bedrock) com `Blob`, `URL.revokeObjectURL` e *fallback* para `mc-heads.net`
- Monitor de servidores via `api.mcstatus.io` (status, porta, ping, versão, jogadores e MOTD)

## 🏗️ Estrutura
```
projeto-react/projeto-react/
├── src/
│   ├── components/ (AuthScreen.jsx, Header.jsx, PlayerSkinCard.jsx, ServerMonitorCard.jsx)
│   ├── services/ (minecraftApi.js)
│   └── App.jsx
├── public/
├── index.html
├── vite.config.js
└── package.json
```

> ⚠️ **Nota:** o código-fonte do projeto está compactado em `Minecraft-API.zip`, dentro da pasta `projeto-react/projeto-react/`. Extraia o zip antes de instalar as dependências — rodar `npm install` na raiz do repositório não vai funcionar, pois não há `package.json` ali.

## 🚀 Como Rodar

unzip Minecraft-API.zip
cd projeto-react/projeto-react

npm install
npm run dev
```

O servidor de desenvolvimento do Vite sobe por padrão em `http://localhost:5173`.

### Outros scripts disponíveis
| Comando         | Descrição                          |
|-----------------|-------------------------------------|
| `npm run dev`   | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera a build de produção            |
| `npm run preview` | Pré-visualiza a build de produção |
| `npm run lint`  | Roda o lint (oxlint)                |

## 🧰 Tecnologias
- React 19
- Vite
- oxlint
