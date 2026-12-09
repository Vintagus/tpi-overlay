# TPI Overlay

Overlay de **Path of Exile 2** feito para a comunidade **TPI**. Price check estilo Exiled Exchange, guia da campanha com recompensas e cronômetro, regex prontos e montáveis, painel de trades, preços da poe.ninja e mais — tudo em português, inglês e espanhol.

**Criado por Vintagus** · [Discord da TPI](https://discord.gg/6gArrk8eht)

---

## Download e instalação

1. Baixe o **TPI-Overlay.exe** na página de [Releases](../../releases/latest). Não precisa instalar.
2. Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo** (o app não tem assinatura digital paga).
3. No jogo, use **Windowed Fullscreen** (Opções → Gráficos). Em tela cheia exclusiva o overlay não aparece por cima.
4. Na primeira vez, um passo a passo configura idioma, idioma do jogo e o log do jogo.

O app **se atualiza sozinho**: quando sai versão nova, aparece "Reiniciar e atualizar".

---

## O que tem

### 💰 Price check (estilo Exiled Exchange 2)
- **Ctrl+D** sobre um item no jogo abre a janela de preço ao lado do item.
- Escolha o que buscar: cada atributo com mínimo e máximo, **tier**, prefixo/sufixo e faixa de valores (cópia avançada do jogo).
- Atributos somados (pseudo): resistência elemental total, vida total, mana total.
- Filtros de categoria ou base, item level, corrompido e só online.
- Resultado com total, menor preço, mediana e os 20 mais baratos (vendedor, online, há quanto tempo).
- Botão **✉** escreve a mensagem de compra no chat do jogo.
- Currency e itens empilháveis: preço da poe.ninja + **troca em massa** (bulk).
- Únicos: preço da poe.ninja junto da busca.
- **Waystones:** mods perigosos em vermelho e bons em verde (você escolhe quais).
- Histórico das buscas recentes e cache de 3 min (economiza o limite do site de trade).
- Botões Wiki, PoE2DB e Craft of Exile. **Alt+W** abre o item direto na Wiki.

### 🗺️ Campanha
- **HUD de missões** separado: zona atual, o que fazer ali, missão da zona, **próximo mapa** da rota.
- **Recompensas permanentes** de todos os atos e interlúdios (24 pontos de passiva, 100 de Spirit, resistências, vida e escolhas), com aviso no HUD quando você chega na zona.
- **Cronômetro por ato** (só corre com o jogo aberto), tempo total de campanha e **recorde por ato**.
- Progresso salvo por personagem. Detecção automática de zona, ato e nível pelo log do jogo.
- Missões atualizáveis pelo GitHub sem versão nova do app.

### 🔎 Regex
- **Montador de vendedor/baú:** escolha o tipo de item, raridade e atributos; contador de tamanho (limite de 250 do jogo).
- **Montador de mapas (waystones):** marque o que evitar e o que quer entre os mods atuais, com mínimos de quantidade, raridade, pack size e mais.
- Regex **prontos** (essenciais e por tipo de arma) e **Meus regex** salvos.
- Versão para jogo em **inglês ou português**.
- **F7** abre um menu rápido e cola o regex direto na busca do vendedor/baú.

### 🤝 Trades
- **Painel de trades:** quando alguém manda whisper para comprar, aparece um card com item, preço e posição no baú, com som.
- Botões **Convidar, Trade, Ocupado, Obrigado, Kick, Vendido** e **@** (mensagens editáveis).
- O card fica verde quando o comprador chega na sua área.

### 💱 Economia e ferramentas
- **Currency** igual ao poe.ninja: todas as categorias (incluindo Únicos), gráfico de 7 dias, variação, volume e unidade (Auto, Divine, Exalted, Chaos). Busca em todas as categorias de uma vez.
- **Conversor de currency** com a cotação da poe.ninja.
- **Timers** com som e notificação do Windows.
- **Notas** que salvam sozinhas.

### ⌨️ Atalhos e conforto
- **Comandos de chat:** F5 `/hideout`, F6 `@last ty`, F9 `/exit` (editáveis, só com o jogo em foco).
- **Segure F1** para ver todos os atalhos.
- **Aguardar o jogo:** com o PoE2 fechado, o app espera no ícone perto do relógio e aparece sozinho quando o jogo abre.
- HUDs arrastáveis, travar (clique passa para o jogo), opacidade e posição salvas.
- Liga mais nova escolhida automaticamente (dá para fixar outra).

---

## Atalhos padrão

| Atalho | Ação |
|---|---|
| `Ctrl+D` | Price check do item sob o mouse |
| `F7` | Menu rápido de regex (cola na busca) |
| `Alt+W` | Abrir item na Wiki/PoE2DB |
| `F1` (segurar) | Folha de atalhos |
| `F5` / `F6` / `F9` | `/hideout` / `@last ty` / `/exit` |
| `Ctrl+Shift+T` | Mostrar/esconder o overlay principal |
| `Ctrl+Shift+M` | Mostrar/esconder o HUD de missões |
| `Ctrl+Shift+H` | Esconder tudo |
| `Ctrl+Shift+L` | Travar/destravar (clique passa para o jogo) |
| `Esc` | Fechar o price check |

Todos podem ser trocados em **Config → Atalhos**.

---

## Regras da GGG

O TPI segue as regras de ferramentas de terceiros da Grinding Gear Games:
- **Uma ação por tecla:** cada atalho faz uma única ação no jogo (copiar o item, mandar uma mensagem, colar uma busca).
- **Não lê nem altera a memória do jogo.** Usa só o que o próprio jogo oferece: o arquivo de log (Client.txt), a cópia de itens (Ctrl+C) e o chat.
- **Respeita o limite do site de trade** (espera quando a GGG pede).
- Atalhos de jogo só funcionam com o **PoE2 em foco**.

---

## Fontes e créditos

### Dados usados pelo app
| Fonte | Uso |
|---|---|
| [poe.ninja](https://poe.ninja/poe2/economy) | Preços de currency e únicos, ligas, cotação Divine/Exalted/Chaos |
| [Trade oficial da GGG](https://www.pathofexile.com/trade2) | Price check, troca em massa, ligas, lista de atributos e categorias |
| [PoE2 Wiki](https://www.poe2wiki.net) · [PoE2DB](https://poe2db.tw) · [Craft of Exile](https://www.craftofexile.com) | Links do item (abrem no navegador) |
| GitHub Releases | Atualização automática do app e das missões |
| Client.txt (log do jogo) | Zona, ato, nível, whispers de trade |

### Código e dados de terceiros (licença MIT)
| Projeto | O que foi aproveitado |
|---|---|
| [Guia do Exilado](https://github.com/zahduk/guia-do-exilado) | Geradores de regex de vendedor/baú e de waystones (classes, grupos de mods e padrões em inglês e português) |
| [Exile-UI](https://github.com/Lailloken/Exile-UI) (Lailloken) | Textos dos modificadores de waystone (via Guia do Exilado) |

Licenças completas em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

### Referências e inspiração (sem uso de código)
- [Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2) — modelo do price check (cópia avançada, filtros, pseudo).
- [Sidekick](https://github.com/Sidekick-Poe/Sidekick) — checagem de mods perigosos em mapas, comando `/hideout` no F5, Wiki por atalho.
- [SlimTrade](https://github.com/zmilla93/SlimTrade) e PoE2K — painel de trades recebidos.
- Recompensas permanentes da campanha conferidas em guias da comunidade ([expcarry](https://expcarry.com/poe-2-permanent-bonuses-guide) e [Mobalytics](https://mobalytics.gg/poe-2)).

### Bibliotecas
[Electron](https://www.electronjs.org) · [electron-builder](https://www.electron.build) · [uiohook-napi](https://github.com/SnosMe/uiohook-napi) (atalhos globais) · [Koffi](https://koffi.dev) (detectar a janela do jogo) — todas MIT.

---

Path of Exile é marca registrada da Grinding Gear Games. O TPI Overlay é um projeto da comunidade e **não é afiliado à GGG**.

## Para desenvolvedores

```bash
npm install
npm start          # roda o app
npm test           # testes do leitor de itens e do log
npm run dist       # gera dist/TPI-Overlay.exe + latest.json
```
Para publicar: crie um release no GitHub com a tag `vX.Y.Z` e anexe `TPI-Overlay.exe` e `latest.json`. As missões ficam em `data/quests.json` (suba também na raiz do repositório para atualizar todo mundo sem versão nova).
