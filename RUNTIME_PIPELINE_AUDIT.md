# Runtime pipeline audit: placement, loading and body materialization

Дата: 2026-12-27
Режим: read-only аудит; production Enigma не изменён.

## Доказанная цепь текущего NPC

```text
config/npc/individuals/*.json
  → npc_loader.load_npcs_merged(runtime_path)
  → LifeEngine cache / GameLoop._load_npcs_with_runtime
  → NPCStateAdapter.from_legacy при фазовых чтениях
  → npc_tick_pipeline передаёт state.body_capabilities в MacroMovementGoal
  → movement_engine использует broadphase BodyCapabilities
```

`BodyCapabilities.body_parts` восстанавливаются только если они уже присутствуют во входном persistence/config payload. Вызовов `derive_body_parts`, `capsule_transforms` или `part_world_boxes` из NPC loader, birth lifecycle или tick pipeline в текущем срезе не найдено.

## Доказанная цепь текущего Map Editor placement

```text
selected_npc_id
  → AddNpcCommand
  → data_manager.add_npc()
  → location JSON:
      {ref_id, position{x,y}, room_id}
  → scene_factory читает editor_data["npcs"]
  → scene_state["npc_positions"][ref_id]
```

`scene_factory` создаёт пространственную запись по `ref_id`, даже если редакторская запись не является отдельным каноническим NPC profile. Runtime NPC loader при этом продолжает загружать NPC из `config/npc/individuals` и runtime persistence.

## Следствие

Текущее действие «создать NPC» в UI фактически является **размещением ссылки на существующий NPC**. Оно не доказывает:

- создание новой identity;
- прохождение birth policy;
- регистрацию рождения в `WorldStateStore.npc_births`;
- materialization `BodyCapabilities.body_parts`;
- участие нового NPC в aging/death lifecycle;
- компиляцию Character Blueprint в runtime NPC.

Если `ref_id` не существует в canonical NPC source, spatial запись может появиться, но полноценный NPC state и тело не следуют автоматически. Это нужно закрыть валидатором или отдельным compile contract, а не молчаливым fallback.

## Возрастной контур

`demographics.resolve_age_from_campaign()` уже умеет:

- получить существующий birth epoch из `WorldStateStore`;
- иначе детерминированно вычислить и записать его;
- вернуть `age_years` и `life_stage` по `species.json`.

Этот контур сейчас используется, например, в disposition integration, но он не вызывает body builder. `species.json` содержит жизненные стадии, а `aging_curve` помечена зарезервированной и не читается.

## Игрок

Игрок инжектируется как actor-agnostic dict в `GameLoop._load_npcs_with_runtime`, включая `body_profile` из character profile. Это важная точка для единого будущего builder: игрок и NPC должны получать один и тот же body contract, но отдельный player avatar path нельзя обходить.

## Безопасная точка следующего проектирования

Сначала нужен read-only контракт входов для builder:

```text
canonical NPC profile
  + resolved age/life_stage
  + species profile
  + approved body profile / archetype
  + calibration version
  → pure body builder
  → BodyCapabilities(body_parts=...)
```

Builder нельзя ставить непосредственно в `scene_factory`: scene factory владеет проекцией пространственной позиции, а не жизненным циклом NPC. Builder нельзя ставить в renderer: renderer — presentation layer. Точка подключения должна находиться на канонической границе создания/загрузки NPC после разрешения physical movement seam и до формирования `MacroMovementGoal`.

## Нужный отрицательный тест позже

Editor JSON с новым `ref_id`, отсутствующим в canonical NPC source, должен либо пройти полноценный Character Blueprint compile, либо получить явную ошибку. Он не должен молча становиться только `npc_positions`-записью.