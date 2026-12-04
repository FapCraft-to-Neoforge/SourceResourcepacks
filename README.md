# SourceResourcepacks — Исходные ресурспаки FapCraft

Отсортированная коллекция исходных ресурспаков (скины и анимации), используемых в порте [FapCraft-1.21.1-Neoforge](https://github.com/FapCraft-to-Neoforge/FapCraft-1.21.1-Neoforge).

## Структура репозитория

В папке `ResourcePacks/` ресурсы сгруппированы по персонажам:

- `Allie/`, `Bee/`, `Bia/`, `Ellie/`, `Galath/`, `Goblin/`, `Jenny/`, `Kobold/`, `Luna/`, `Manglelie/`, `Slime/`
  - В корне папки каждого персонажа лежат его уникальные `.zip` скины и файл `skin_info_<Персонаж>.txt` с описанием каждого скина и пометкой о наличии собственных анимаций.
  - В подпапке `Animations/` лежат паки анимаций персонажа и файл `animations_info_<Персонаж>.txt`.
- `_Other/` — прочие ресурспаки, не относящиеся напрямую к моделям `sexmod` (`PleasureCraft/`, `Decoration_CEM/`, `HUD/`, `Misc/`).
