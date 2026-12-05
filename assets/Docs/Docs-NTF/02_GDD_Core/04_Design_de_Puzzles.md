---
id_wbs: F1.2
status: "#em-desenvolvimento"
ultima_revisao: 2026-12-05
dependencia: F1.1
---

# Design de Puzzles Lógicos (Mini-Games)

Os puzzles são parte central da identidade de **Native from Country**. Este documento define as regras para que sejam lógicos, justos e integrados à cultura do jogo (Pilar 3 em [[01_Pilares_Inegociaveis]]).

---

## Princípios de Design (`#estabelecido`)
* **Lógica pura, zero tentativa e erro cega:** O jogador sempre tem pistas visuais ou regras dedutíveis para chegar à solução.
* **Integração temática:** Os mini-games parecem coisas que existem nesse mundo (ex.: padrões de tecelagem, alinhamento de astros/pedras, fluxo de água, rastros na mata, símbolos rituais) — nunca interfaces modernas fora de contexto.
* **Curva de aprendizado orgânica:** Cada família de puzzle começa com uma versão simples que ensina a regra sem paredes de texto, e evolui combinando variáveis.

---

## Categorias Candidatas de Puzzles (`#em-desenvolvimento`)
* **Padrões e Sequências:** Reconstruir padrões culturais, pinturas ou sequências sonoras/visuais.
* **Lógica Espacial / Fluxo:** Direcionar água, luz ou energia natural usando totens, pedras ou canais.
* **Dedução e Símbolos:** Combinar pistas encontradas no cotidiano da aldeia para decifrar um mecanismo ou rito.
* **Equilíbrio / Pesos:** Distribuir elementos naturais seguindo regras lógicas de equivalência.

---

## Estrutura de um Puzzle no Jogo
1. **Gatilho:** O jogador encontra o desafio no mapa isométrico.
2. **Apresentação:** Regra clara visualmente + botão de reiniciar estado do puzzle instantaneamente.
3. **Feedback:** Som e resposta visual imediata a cada movimento válido ou inválido.
4. **Recompensa:** Abertura de caminho, item especial, avanço narrativo ou recurso para a aldeia.

---

## `#em-aberto`
- [ ] Os puzzles acontecem em **tela dedicada (overlay de mini-game)**, **direto no mapa isométrico**, ou em formato **híbrido**?
- [ ] Haverá sistema de **dicas opcionais** (ex.: consultar um símbolo/ancião) para evitar que o jogador trave?
- [ ] Qual será o **primeiro puzzle** prototipado em greybox na tarefa `F2.3`?