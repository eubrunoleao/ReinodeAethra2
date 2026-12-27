# Manifesto de Backup — Repositório 2
# Reino de Aethra — Arquivos Complementares (Assets)
# Repositório: https://github.com/eubrunoleao/ReinodeAethra2.git
# Branch: backup-completo-projeto
# Gerado em: 2026-12-27
# Total de arquivos: 2.755

## Conteúdo deste repositório
- assets/packs/ — todos os packs de assets do projeto:
    * medieval_village/ — kit medieval (casas, praças, props)
    * nature_stylized/ e nature_ultimate/ — vegetação, árvores, rochas, grama, flores
    * characters_fantasy_races/ — elfos, orcs e variações de textura
    * modular_outfits/ — roupas modulares (Ranger, Peasant, etc.)
    * universal_base_characters/ — corpos base, cabelos, barbas
    * bestiary/ — Imp e Puglin (monstros do território)
    * human_realm/ — heightmap, máscara de cobertura, config do reino humano
    * armas_kaykit/ — ícones e modelos de armas (9 famílias oficiais + cajado legado)
    * efeitos/ — VFX estilizados (shaders, partículas, trilhas)
    * ultimate_animals/ — 12 animais animados (pack Quaternius, CC0)
- animations/ — bibliotecas de animação universal UAL1 e UAL2
    * UAL1.res / UAL2.res e variantes Root Motion (UAL1_RM / UAL2_RM)
    * Modelos fonte .glb / .fbx (Unity e Unreal-Godot)

## O que NÃO está aqui (está no Repositório 1)
- Código-fonte GDScript, cenas .tscn, shaders, scripts de ferramenta, documentação,
  configuração project.godot, plugins do editor.

## Licenças dos assets
- Universal Base Characters, Fantasy Races, Modular Outfits, Bestiary, Animations:
  Quaternius Asset License (QAL) v1.0 — uso livre em jogos, proibido revender assets isolados.
- Nature kits, Medieval Village, Ultimate Animated Animals: CC0 1.0 (domínio público).
- Textos completos de licença estão dentro de cada pasta em assets/packs/.

## Como restaurar (veja RESTAURACAO.md)
1. Clone este repositório: git clone https://github.com/eubrunoleao/ReinodeAethra2.git
2. Copie as pastas assets/ e animations/ para dentro da pasta do Repositório 1
   (mesma raiz do projeto Godot).
3. Abra no Godot 4.7 com a cena principal res://world/world.tscn.

## Verificação de integridade
O arquivo CHECKSUMS.txt contém o SHA-256 de cada um dos 2.759 arquivos deste repositório.
Após baixar, compare com:
   Get-FileHash -Algorithm SHA256 <arquivo>   (PowerShell)
   sha256sum <arquivo>                        (Linux/macOS)
