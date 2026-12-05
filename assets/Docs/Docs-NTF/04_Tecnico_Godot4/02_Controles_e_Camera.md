```markdown
---
id_wbs: F1.4
status: "#em-desenvolvimento"
ultima_revisao: 2026-12-05
dependencia: F1.2
---
```
# Controles e Câmera Isométrica

Regras de responsividade para garantir que a movimentação e a ação funcionem com precisão no espaço isométrico (Pilar 3 em [[01_Pilares_Inegociaveis]]).

---

## Movimentação Isométrica (`#em-desenvolvimento`)
* **Proporção de Velocidade:** Em projeção isométrica 2:1, o movimento vertical na tela (`Y`) percorre o dobro de distância visual no mundo em relação ao horizontal (`X`). O vetor de movimento deve ser normalizado e ajustado para a projeção (`velocity.y *= 0.5` quando projetado, ou movimentação em espaço cartesiano convertida para isométrico) para que andar para cima/baixo não pareça mais rápido do que para os lados.
* **Deslizamento em Quinas:** Usar `CharacterBody2D` com `move_and_slide()` e *hitbox* circular ou em losango suavizado nos pés do personagem para deslizar naturalmente por paredes diagonais.

---

## Mapeamento de Entrada (Input Map — Godot 4)

| Ação (`InputMap`) | Teclado (Padrão) | Controle (Gamepad) | Função |
| :--- | :--- | :--- | :--- |
| `move_up/down/left/right` | `WASD` / Setas | Analógico Esq. / D-Pad | Movimentação no mapa |
| `interact` | `E` / `Espaço` | Botão Sul (`A` / `X`) | Falar, coletar, abrir puzzle |
| `action_primary` | `J` / Clique Esq. | Botão Oeste (`X` / Quadrado) | Ação principal / ferramenta |
| `dodge_or_sprint` | `Shift` / `K` | Botão Leste (`B` / Círculo) | Esquiva ou corrida curta |
| `inventory` | `Tab` / `I` | Botão Norte (`Y` / Triângulo) | Abrir mochila/ofícios |
| `pause` | `Esc` | `Start` / `Options` | Pausar / sair do puzzle |

---

## Câmera (`Camera2D`)
* **Seguimento Suave:** `Position Smoothing` ativado com velocidade moderada para evitar enjoo visual em Pixel Art.
* **Limites:** Usar `Limit Left/Top/Right/Bottom` por área para não exibir o vazio fora do mapa.
* **Pixel Snapping:** Ativar `Snap 2D Transforms to Pixel` e `Snap 2D Vertices to Pixel` nas configurações do projeto para evitar tremor (*jitter*) nos pixels durante o movimento.

---

## `#em-aberto`
- [ ] O jogo terá suporte a **mouse** para clicar e resolver os mini-games de puzzle, ou tudo será 100% navegável por teclado e controle?
- [ ] Haverá opção de zoom suave da câmera (ex.: aproximar na aldeia, afastar em áreas de ação)?