# 🧱 Minecraft API Explorer

Aplicação web desenvolvida em **React** para explorar **skins de jogadores** (avatar e corpo 3D) e monitorar o **status de servidores em tempo real** para **Minecraft Java Edition** e **Bedrock Edition**, com arquitetura modular e autenticação em memória durante a execução.

## ✨ Funcionalidades
- Autenticação em memória (login, cadastro com validação de duplicidade e conta demo)
- Consulta de skins (Java e Bedrock) com `Blob`, `URL.revokeObjectURL` e *fallback* para `mc-heads.net`
- Monitor de servidores via `api.mcstatus.io` (status, porta, ping, versão, jogadores e MOTD)

## 🏗️ Estrutura
src/
├── components/ (AuthScreen.jsx, Header.jsx, PlayerSkinCard.jsx, ServerMonitorCard.jsx)
├── services/ (minecraftApi.js)
└── App.jsx

## 🚀 Como Rodar
git clone https://github.com/Juraci-Neto/Minecraft-API.git
cd Minecraft-API
npm install
npm run dev
