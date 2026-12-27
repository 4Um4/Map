# Birth, loading and automatic generation status

Дата: 2026-12-27

## Entity Birth Contract уже существует

ENIGMA имеет зафиксированный `Entity Birth Contract` (ADR-O-201 / S85): каждый NPC на входе runtime должен иметь:

- `body_state`;
- `npc_id`.

Основной путь `load_npcs_merged()` нормализует static + runtime NPC. GameLoop имеет дополнительный guard. Это защищает симуляцию от NPC без физиологии и идентификатора.

**Важно:** Entity Birth Contract — контракт нормальной загрузки уже описанного NPC. Он не является фабрикой новых NPC-потомков и не создаёт `BodyCapabilities.body_parts` из species/возраста.

## Что уже умеет демография

`demographics.resolve_age_from_campaign()`:

1. читает ранее зафиксированный birth epoch кампании;
2. если его нет — вычисляет epoch по canonical birth/age input;
3. записывает birth epoch через `WorldStateStore`;
4. возвращает `age_years` и `life_stage` по `species.json`.

Для NPC, созданного в середине кампании, тестовый контракт закрепляет рождение от текущего времени кампании. Это готовая точка входа для будущего body builder.

Но текущий возрастной контур не вызывает `derive_body_parts`; `aging_curve` в `species.json` зарезервирована и не читается.

## Чего не найдено

Read-only поиск production-кода не нашёл отдельного контура, который:

- создаёт нового NPC-потомка из родителей/социального события;
- выдаёт новому NPC новую identity и canonical profile;
- регистрирует его через единый birth pipeline;
- вызывает body builder;
- добавляет его в runtime NPC cache и `npc_positions` через авторитетный путь;
- обеспечивает save/load и replay для нового NPC.

Найденные `spawn`-сервисы относятся к world objects, не к NPC population. `scene_factory` строит spatial projection из editor JSON, а не NPC lifecycle.

## Следствие для задачи

Будущая система должна разделять минимум три операции:

```text
Population / Character Birth Authority
  → canonical NPC authoring/profile + identity + birth provenance

Entity Birth Normalizer
  → body_state + npc_id + legacy compatibility

Body Builder
  → species + age/life_stage + approved body inputs
  → BodyCapabilities(body_parts=seven zones)
```

Нельзя маскировать отсутствие population factory тем, что Map Editor добавляет запись в `npc_positions`. Такая запись без canonical NPC state создаёт только пространственную проекцию.

## Следующий исследовательский шаг

Нужно найти каноническое место для `Character Birth Authority` в текущем roadmap/ветке LIFE и проверить его контракт с `WorldStateStore`, `NPCState`, `StateApplicator` и `LifeEngine`. До этого production builder не писать.