# Reality Client Launcher

Launcher desktop para Minecraft: Java Edition, feito em Electron. Suporta:

- Login **offline** (nickname) e login **Microsoft** real (cadeia completa Xbox Live → XSTS → Minecraft Services);
- Download automático de **versões vanilla** (via manifesto oficial da Mojang) e de **mods via Fabric**;
- Download de libraries, nativos (DLL/SO/dylib) e assets (texturas/sons);
- Tela de **Configurações** (RAM, resolução, pasta do jogo, Java customizado, argumentos extras da JVM);
- Console com log do jogo em tempo real.

> Este projeto não tem vínculo com a Mojang Studios ou Microsoft. Minecraft é marca registrada da Mojang Studios / Microsoft Corporation.

## 1. Instalar dependências

```bash
npm install
```

## 2. Configurar o login com conta Microsoft (obrigatório para essa parte funcionar)

O login Microsoft usa o fluxo "device code" e **exige um Client ID próprio**, registrado gratuitamente no Azure:

1. Acesse https://portal.azure.com → **Azure Active Directory** → **App registrations** → **New registration**.
2. Nome: o que quiser (ex: "Reality Client Launcher").
3. Em **Supported account types**, escolha **"Accounts in any organizational directory and personal Microsoft accounts"**.
4. Não precisa de Redirect URI para o fluxo device code. Clique em **Register**.
5. Na página do app, vá em **Authentication** → marque **"Allow public client flows"** = **Yes** → salve.
6. Copie o **Application (client) ID** gerado.
7. Abra `src/msAuth.js` e substitua:
   ```js
   const MS_CLIENT_ID = process.env.MS_CLIENT_ID || 'COLOQUE_SEU_CLIENT_ID_AQUI';
   ```
   pelo seu client ID (ou defina a variável de ambiente `MS_CLIENT_ID` antes de rodar).

Sem isso, apenas o **login offline** vai funcionar (opção 2 que você escolheu já cobre esse caso — o launcher funciona normalmente sem conta Microsoft configurada, só mostra um erro amigável se tentarem usar o botão "Entrar com Microsoft" antes do client ID ser configurado).

## 3. Rodar em desenvolvimento

```bash
npm start
```

## 4. Gerar o instalador/executável

```bash
npm run build         # detecta a plataforma atual
npm run build:win     # instalador .exe (NSIS)
npm run build:linux   # AppImage
npm run build:mac     # .dmg
```

Os arquivos finais aparecem em `dist/`.

## Estrutura do projeto

```
main.js              → processo principal do Electron, orquestra tudo via IPC
preload.js            → ponte segura (contextBridge) entre main e a UI
src/
  paths.js            → caminhos de dados do app
  store.js             → configurações persistidas (JSON)
  accounts.js          → contas offline + Microsoft salvas
  msAuth.js            → login Microsoft (device code) + cadeia Xbox Live/XSTS/Minecraft
  mojangApi.js          → lista de versões vanilla + metadados
  fabricApi.js          → versões e perfil de lançamento do Fabric
  downloader.js          → baixa client.jar, libraries, nativos e assets
  launcher.js             → monta o comando de lançamento e inicia o processo Java
  javaCheck.js             → detecta instalação do Java
renderer/
  index.html            → interface (mesma identidade visual: fundo escuro + laranja)
  style.css
  renderer.js
```

## Observações importantes

- **Java**: o launcher tenta detectar automaticamente o `java` do PATH. Se o usuário não tiver Java instalado, é preciso instalar (ex: Temurin/Adoptium) ou apontar o caminho manualmente em Configurações.
- **Primeira execução de uma versão** baixa vários GB de assets (texturas/sons) — isso é normal e só acontece uma vez por versão.
- **Mods além do Fabric** (Forge/NeoForge/Quilt) não estão implementados nesta versão — o código em `src/launcher.js` e `src/downloader.js` foi pensado para ser extensível caso queira adicionar depois.
- Este launcher **não inclui** funcionalidades de cheat/hack (kill-aura, fly, X-ray, etc.) — apenas login, download e execução do jogo.


## Auto-update

A partir da **1.0.1**, ao abrir o launcher:

1. Consulta o feed `/api/update` do backend
2. Se `latestVersion` for maior e `downloadUrl` apontar para o instalador `.exe`, **baixa sozinho**
3. Mostra banner com progresso
4. Usuário clica em **Instalar e reiniciar** → roda o NSIS em modo silencioso e fecha o app

Quem ainda está na 1.0.0 precisa instalar a 1.0.1 **uma vez** manualmente. Depois disso as próximas versões atualizam sozinhas.

Publicar nova versão:
```bash
npm run build:win
# hospede o .exe e atualize o manifesto:
curl -X POST https://SUA-URL/api/admin/launcher \
  -H "Content-Type: application/json" \
  -H "x-admin-token: SEU_TOKEN" \
  -d '{"latestVersion":"1.0.2","downloadUrl":"https://link-do-exe","notes":"Correções"}'
```
