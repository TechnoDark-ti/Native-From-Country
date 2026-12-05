---
id_wbs: F1.4
status: "#em-desenvolvimento"
ultima_revisao: 2026-12-05
dependencia: F1.2
---

# Direção Sonora (Música, Ambiência e SFX)

O áudio tem papel duplo em **Native from Country**: construir a imersão da terra pré-colonial e dar feedback tátil imediato nas sequências de ação e nos puzzles ([[04_Design_de_Puzzles]]).

---

## Pilares Sonoros (`#em-desenvolvimento`)
* **Ambiência Viva (Camada Base):** Sons naturais contínuos que mudam por bioma (vento nas folhas, pássaros, água corrente, fogo da aldeia, insetos).
* **Instrumentação Orgânica:** Percussão de madeira/couro, flautas, chocalhos, cordas naturais e vozes/cantos sutis — evitando sintetizadores modernos ou orquestra épica genérica.
* **Feedback Claro de Jogabilidade:**
  * *Cotidiano:* Passos diferenciados por terreno (terra, grama, água, madeira), som de coleta e ofícios.
  * *Ação:* Telegrafia sonora antes de perigos/ataques, impacto e esquiva.
  * *Puzzles:* Cliques orgânicos (pedra, madeira, água) ao mover peças e harmonia curta ao acertar a lógica.

---

## Estrutura de Buses na Godot 4
* `Master`
  * `Music` (trilhas e temas da aldeia/exploração)
  * `Ambience` (loops de natureza)
  * `SFX` (passos, ação, interações, puzzles)
  * `UI` (menus e notificações)

---

## `#em-aberto`
- [ ] A trilha sonora será composta internamente, feita com pacotes *royalty-free* editados, ou contratada futuramente?
- [ ] O protagonista e NPCs terão vozes curtas estilizadas (grunhidos/sílabas rítmicas ao falar) ou apenas som de texto/silêncio?