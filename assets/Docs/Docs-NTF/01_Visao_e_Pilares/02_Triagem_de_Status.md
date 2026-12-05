---
id_wbs: F1.1
status: "#estabelecido"
ultima_revisao: 2026-12-05
dependencia: nenhuma
---

# Despejo e Triagem de Status (Máquina de Estados)

Documento central para controlar o que está fechado, o que está em rascunho e o que precisa de decisão nas próximas tarefas.

---

## `#estabelecido`
* **Codename:** *Native from Country* (mantido como título provisório).
* **Engine:** Godot Engine 4.
* **Estilo Visual:** Pixel Art com projeção isométrica (2:1).
* **Gênero e Premissa:** RPG de ação e aventura apresentando a vida cotidiana de um povo nativo antes da colonização, mesclando realismo cultural com elementos fantásticos.
* **Objetivo Macro:** Proteger a terra e a aldeia de uma força ou desequilíbrio místico.
* **Matriz Cultural:** Inspirada em povos amazônicos e sul-americanos.
* **Pilares Inegociáveis:** 4 pilares aprovados em [[01_Pilares_Inegociaveis]].
* **Ação e Aventura:** Kit unificado contemplando combate direto, caça/rastreamento/coleta em áreas hostis, esquiva/furtividade/sobrevivência leve e perigos naturais.
* **Formato dos Puzzles:** Híbrido (puzzles ambientais direto no mapa isométrico + mini-games lógicos em tela dedicada em momentos-chave).
* **Escala e Equipe:** Solo dev, escopo enxuto — **1 aldeia + 2 a 3 biomas**, duração alvo de **2 a 4 horas**.

---

## `#em-desenvolvimento`
* **Core Loop e Progressão de RPG Leve:** Definir em `F1.2` ([[01_Core_Loop]] e [[03_Mecanicas_Cotidiano_e_Acao]]) como as 4 frentes de ação compartilham o mesmo kit enxuto de controles.
* **Bíblia Cultural e Narrativa:** Detalhar em `F1.3` ([[02_Narrativa_e_Cultura]]) a inspiração amazônica/sul-americana, o desequilíbrio místico e os biomas.
* **Escala Técnica e Pixel Art:** Definir em `F1.4` ([[01_Guia_Pixel_Art_Isometrico]] e [[01_Arquitetura_e_TileMap]]) o tamanho do tile (32x16 vs. 64x32) e resolução da viewport.

---

## `#em-aberto` (Próximas Etapas — F1.2 a F1.4)
*(Todos os itens do F1.1 foram resolvidos. Os novos checkboxes ficam nas notas específicas de F1.2, F1.3 e F1.4).*

---

## `#fora-de-escopo`
*(Espelhado em [[99_Icebox_Fora_de_Escopo]] — não entram no ProjectLibre)*

* Modo multiplayer ou cooperativo.
* Geração procedural infinita de mapas.
* Simulação punitiva de sobrevivência (múltiplas barras simultâneas de fome, sede, frio e doença).
* Árvores massivas de habilidades/atributos de RPG complexo ou múltiplos finais ramificados.
* Localização para mais de 2 idiomas antes do Vertical Slice.