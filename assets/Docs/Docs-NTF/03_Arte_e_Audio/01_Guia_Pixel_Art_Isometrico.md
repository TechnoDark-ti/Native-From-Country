---
id_wbs: F1.4
status: "#em-desenvolvimento"
ultima_revisao: 2026-12-05
dependencia: F1.2
---

# Guia de Pixel Art Isométrico

Diretrizes visuais para manter consistência estética e garantir o **Pilar 4 (Legibilidade Acima de Detalhe)** de [[01_Pilares_Inegociaveis]].

---

## Projeção e Grid (`#estabelecido`)
* **Proporção Isométrica:** Padrão clássico **2:1** (cada 2 pixels na horizontal sobem/descem 1 pixel na vertical). É o padrão mais limpo para Pixel Art e nativo na Godot 4.
* **Regra de Legibilidade:** O chão deve ter menor contraste e saturação do que personagens, itens interativos e obstáculos.

---

## Escala e Sprites (`#em-desenvolvimento`)
* **Tamanho Base do Tile:** *(Escolher 1 padrão fixo antes da Fase 2)*
  * *Opção A (Enxuta / Recomendada para solo dev):* **32x16 px** (produção mais rápida, estética retrô limpa).
  * *Opção B (Detalhada):* **64x32 px** (mais espaço para detalhes culturais, exige mais tempo de arte).
* **Personagens:**
  * **Silhueta:** Cabeça e acessórios culturais bem marcados para leitura rápida no mapa.
  * **Direções de Animação:** 4 direções diagonais (NE, NO, SE, SO — espelhando esquerda/direita para cortar o trabalho pela metade) ou 8 direções.
* **Paleta de Cores:**
  * **Cotidiano / Natureza:** Tons terrosos, verdes orgânicos, argila, madeira e água.
  * **Elementos Fantásticos:** Cores de destaque (ex.: bioluminescência, dourado ritual, azul místico) reservadas exclusivamente para o sobrenatural e pontos de interação/puzzles.

---

## Regras de Exportação e Pipeline
* **Formato:** `.png` com transparência, sem compressão com perda.
* **Filtro na Engine:** `Nearest` (nunca `Linear`, para não borrar os pixels).
* **Pivô / Origem:** Todos os sprites de objetos e personagens devem ter o ponto de ancoragem (*offset*) alinhado à **base dos pés/chão** para o *Y-Sort* funcionar corretamente em [[01_Arquitetura_e_TileMap]].

---

## `#em-aberto`
- [ ] Qual será o tamanho base do tile: **32x16 px** ou **64x32 px**?
- [ ] Quantas direções de animação o protagonista terá no Vertical Slice (**4 diagonais** ou **8 direções**)?
- [ ] Qual software de Pixel Art será usado no pipeline (ex.: Aseprite, LibreSprite, Piskel)?
- [ ] Haverá contorno (*outline*) nos personagens (preto, colorido/sel-out, ou sem contorno)?