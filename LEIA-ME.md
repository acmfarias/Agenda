# Painel de Demandas — instalar no Dock do MacBook

O app precisa ser servido por **https** para virar aplicativo. Abrir o arquivo direto
(`file://`) não funciona: o Safari não oferece "Adicionar ao Dock" e o service worker é bloqueado.
Você já tem GitHub, então esse é o caminho mais curto.

## 1. Publicar (uma vez, ~10 minutos)

1. No GitHub, crie um repositório público chamado `agenda`.
2. Envie os arquivos desta pasta para a **raiz** do repositório:
   `index.html`, `manifest.json`, `sw.js`, `icone-192.png`, `icone-512.png`, `icone-512-maskable.png`.
3. No repositório: `Settings` → `Pages` → em *Source*, escolha `Deploy from a branch` →
   branch `main`, pasta `/ (root)` → `Save`.
4. Espere 1–2 minutos. O endereço será:
   **https://acmfarias.github.io/agenda/**

## 2. Colocar no Dock

**Safari** (mais integrado ao macOS)
Abra o endereço → menu `Arquivo` → `Adicionar ao Dock` → confirme o nome.
Vira um app com janela própria, ícone no Dock e no Launchpad, e aparece no `⌘+Tab`.

**Chrome**
Abra o endereço → ícone de instalação na barra de endereço (ou `⋮` → `Transmitir, salvar e compartilhar` → `Instalar página como app`).

## 3. No iPad (GoodNotes não some, mas isso complementa)

Safari → botão de compartilhar → `Adicionar à Tela de Início`. Funciona offline depois da primeira abertura.

---

## Limite que você precisa conhecer antes de investir nisso

**Os dados NÃO sincronizam entre dispositivos.** O painel grava no armazenamento local
de cada navegador. O que você lançar no MacBook não aparece no iPad, e vice-versa.
Cada instalação é uma agenda independente.

Isso é consequência de não haver servidor por trás — e resolver exigiria backend,
autenticação e banco de dados, o que é desproporcional para uma agenda pessoal.

**Se você só usa o MacBook:** este caminho está ótimo. Faça o backup `.json` semanal.

**Se você precisa lançar demanda pelo celular ou consultar no iPad:** este caminho não serve,
e o Notion é a resposta certa — o app dele já existe para Mac, iPad e iPhone, sincroniza
sozinho e tem histórico de versões. O `guia-notion.md` tem a estrutura pronta.

## Atualizar o app depois

Trocou o `index.html`? Suba o novo arquivo e **incremente o número em `sw.js`**
(`const CACHE = "demandas-v2"`). Sem isso, o service worker continua servindo a versão antiga.
