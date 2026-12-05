---
id_wbs: F1.2
status: "#em-desenvolvimento"
ultima_revisao: 2026-12-05
dependencia: F1.1
---

# Mecânicas: Cotidiano, Ação e Aventura

Detalhamento das ações do jogador no mapa isométrico, respeitando os Pilares 1, 3 e 4 de [[01_Pilares_Inegociaveis]] e a arquitetura técnica em [[01_Arquitetura_e_TileMap]].

---

## 1. Movimentação e Interação Base (`#em-desenvolvimento`)
* **Deslocamento:** Movimento fluido em projeção isométrica (4 ou 8 direções — a definir em [[02_Controles_e_Camera]]).
* **Interação Contextual:** Botão único de contexto para conversar, coletar, examinar objetos e iniciar puzzles.
* **Inventário Enxuto:** Capacidade focada em itens com uso claro (ferramentas, recursos de ofício, itens-chave de puzzle) para evitar microgerenciamento excessivo.

---

## 2. Mecânicas de Vida Cotidiana (`#em-desenvolvimento`)
*Objetivo: Criar imersão e preparar o jogador para a aventura sem virar tarefa burocrática.*

* **Coleta e Preparo:** Obter recursos da natureza (ervas, madeira, argila, frutos) e transformá-los em itens úteis na aldeia.
* **Ofícios e Ferramentas:** Criar ou aprimorar equipamentos que abrem novas possibilidades na exploração (ex.: arco, lança, tocha, corda, amuletos).
* **Rituais e Convivência:** Interações com a comunidade que revelam pistas do mundo, histórias locais ou benefícios temporários antes de sair em expedição.

---

## 3. Mecânicas de Ação e Aventura (`#em-desenvolvimento`)
*Objetivo: Entregar tensão, agilidade e leitura espacial precisa na câmera isométrica.*

* **Exploração e Travessia:** Desviar de perigos naturais, atravessar terrenos difíceis e descobrir atalhos.
* **Ação / Combate / Esquiva:** *(A definir conforme escopo)* — foco em posicionamento, tempo de reação e feedback visual claro (animação de telegrafia antes de ataques ou perigos).
* **Elementos Fantásticos na Ação:** Interação com flora/fauna mística ou forças naturais que alteram o ambiente ou ajudam o jogador.

---

## `#em-aberto`
- [ ] O sistema de ação terá **combate direto** (ataque corpo a corpo / à distância) ou foco em **esquiva, furtividade e armadilhas**?
- [ ] Haverá barra de vida/stamina tradicional ou um sistema mais enxuto (ex.: 3 a 5 pontos de vigor)?
- [ ] Quais são as **3 atividades cotidianas principais** que estarão presentes já no Vertical Slice (`F3.2`)?