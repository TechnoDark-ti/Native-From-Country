---
id_wbs: F1.4
status: "#em-desenvolvimento"
ultima_revisao: 2026-12-05
dependencia: F1.2
---

# Arquitetura Técnica e TileMap Isométrico (Godot 4)

Especificação base para o setup do projeto na tarefa `F2.1` (Fase 2: Protótipo Cinza).

---

## Configurações Base do Projeto (`#estabelecido`)
* **Engine:** Godot Engine 4 (versão estável atual, usando `TileMapLayer`).
* **Linguagem:** GDScript.
* **Controle de Versão:** Git (`.gitignore` configurado para ignorar `.godot/`).
* **Renderização de Texturas:** `Default Texture Filter = Nearest` nas configurações do projeto.

---

## Estrutura de Pastas na Godot (`res://`)

```text
res://
├── assets/
│   ├── art/          # Sprites, tilesets e UI (.png)
│   └── audio/        # SFX, ambiência e música (.ogg / .wav)
├── scenes/
│   ├── world/        # Aldeia, biomas e mapas isométricos
│   ├── entities/     # Player, NPCs, criaturas e objetos interativos
│   ├── puzzles/      # Cenas independentes dos mini-games lógicos
│   └── ui/           # HUD, inventário, diálogos e menus
├── scripts/
│   ├── autoload/     # Singletons globais (GameManager, AudioManager, SaveManager)
│   └── resources/    # Custom Resources (.tres) para itens, receitas e dados de puzzles
```
## TileMap Isométrico e Ordenação de Profundidade (`Y-Sort`)

- **TileSet:** Configurar `Tile Shape = Isometric` e `Tile Layout = Stacked` (ou `Diamond Down`, manter um único padrão em todo o projeto).
    
- **Camadas (`TileMapLayer`):**
    
    1. `Ground_Layer` (chão, água, trilhas — sem Y-Sort com o player).
        
    2. `Decoration_Layer` (flores, pedrinhas planas, tapetes).
        
    3. `YSort_World` (Node2D com **Y-Sort Enabled = true**): contém `Walls_And_Trees_Layer`, `Player`, `NPCs` e `InteractiveObjects`.
        
- **Colisões:** Polígonos isométricos (losangos) alinhados à base dos objetos para evitar que o personagem trave em quinas.
    

## Arquitetura de Puzzles

- Cada mini-game lógico deve ser uma cena isolada em `res://scenes/puzzles/` que emite um sinal padrão: `signal puzzle_completed(puzzle_id: String, success: bool)`.
    
- Isso permite testar qualquer puzzle de forma independente sem carregar o mapa inteiro.
    

## `#em-aberto`

- [ ] Qual resolução base de viewport será usada (ex.: `320x180`, `480x270` ou `640x360` com `Stretch Mode = viewport` e `Aspect = keep`)?
    
- [ ] O sistema de save/load (`F4.2`) usará arquivos JSON ou `ResourceSaver` nativo da Godot?