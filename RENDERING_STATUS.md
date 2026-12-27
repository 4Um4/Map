# Текущий игровой рендер: игрок и NPC

Дата проверки: 2026-12-27

## Короткий вывод

Текущий вид игры — ожидаемый MVP/debug-рендер. Он не является физической моделью тела.

- Игрок рисуется большой ярко-синей стрелкой.
- NPC при наличии ассета рисуются спрайтами из `Deadbeat/deadbeat_b` через `SpriteRegistry`.
- NPC без найденного спрайта получают fallback-треугольник.
- `_preview` не подключён к текущему `SceneRenderer` как источник игрового спрайта.
- Collider Rig не выводится на экран и не зависит от формы этого placeholder-рендера.

## Игрок

`frontend/scene_renderer.py::_draw_player()` создаёт треугольник через `pygame.draw.polygon`.

Код использует `RENDER_COLORS["player_body"]`, сейчас это `(70, 170, 255)`, и светло-голубой контур. Стрелка показывает положение и направление взгляда игрока. Это не меш, не sprite тела и не физический collider.

## NPC

`SceneRenderer._draw_npcs()`:

1. ищет индивидуальный sprite в campaign cache;
2. разрешает ресурс через `sprite_registry`;
3. использует `get_entity_sprite(entity_id)` или `get_entity_sprite("person")`;
4. при отсутствии ресурса рисует fallback-треугольник.

Персональные mappings находятся в `frontend/map_editor/data/npc_data.py`, например:

```python
"merchant_goran": ("Deadbeat/deadbeat_b", 25, 21)
"tavern_keeper_tornin": ("Deadbeat/deadbeat_b", 23, 21)
"maid_lusya": ("Deadbeat/deadbeat_b", 23, 22)
```

Игровой fallback NPC задан в `frontend/constants.py` как `npc_body = (180, 140, 100)`. Зеленый оттенок конкретного NPC может быть цветом тайла, объектным индикатором, состоянием или другим визуальным слоем; базовый fallback сам по себе не зелёный.

## Каталог `_preview`

Путь существует:

```text
frontend/map_editor/pixels/_preview
```

В нём найдено 1392 PNG-файла и архив `_preview.rar`. Но прямых ссылок на `pixels/_preview` в Python/JSON/Markdown текущего проекта не найдено. `SpriteRegistry` по умолчанию разрешает ресурсы относительно:

```text
frontend/map_editor/pixels
```

а персональные NPC mappings указывают на `Deadbeat/deadbeat_b`, не на `_preview`.

## Архитектурная граница

```text
NPCState / npc_positions → координаты и состояние
SceneRenderer             → временная экранная проекция
BodyCapabilities / Rig    → физическая геометрия
ART Pipeline / p20        → будущие визуальные ассеты
```

Нельзя делать вывод «NPC физически являются кругами» по тому, что сейчас видно на экране. Текущий экранный символ и физическое тело — разные представления. Замена `p20` или будущего sprite не должна менять `BodyCapabilities`, `body_parts`, broadphase или координаты.

## Что должно измениться позже

Когда Character Blueprint и body builder будут подключены, renderer можно будет перевести с placeholder-стрелки/тайлов на производные visual assets. Это отдельная presentation-задача после доказательства runtime body contract. Нельзя использовать renderer как источник истины для collider rig.