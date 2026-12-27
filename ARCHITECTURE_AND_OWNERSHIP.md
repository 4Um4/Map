# Архитектура, владение и причинная цепь

## Целевая цепь

```text
NPC authoring / species / birth
  → canonical body inputs
  → body profile builder
  → BodyCapabilities + seven BodyPart records
  → NPCState
  → persistence round-trip
  → local_position + body_heading + posture
  → pure capsule/AABB derivation on demand
  → narrowphase hit/contact query
  → target_zone / physical event
  → existing combat/event/state writers
```

## Владельцы

| Факт | Владелец | Запрет |
|---|---|---|
| Рождение, возраст, смерть | ENIGMA demographics/lifecycle | ART Pipeline не создаёт и не удаляет NPC |
| Игровые координаты | `scene_state["npc_positions"]` через существующий movement/SSM path | rig не пишет координаты |
| Навигационная огибающая | текущий `BodyCapabilities.radius/height` и LocalTraversalPlanner | семь частей не заменяют broadphase |
| Локальная геометрия частей | производный `body_parts` профиль NPC | визуальный меш не является SSOT |
| Контакты и попадания | существующий narrowphase/combat/event контур | `rig_kinematics` не должен становиться solver-ом |
| Визуальные ассеты | ART Pipeline | генерация не мутирует World State |
| Редакторские authoring-данные | Map Editor campaign/blueprint contract | UI не пишет backend domain напрямую |

## Канонический порядок физического трека

Из `PHYSICAL_AGENCY_BUILD_MAP.md` и `TZ_DL-01_Movement_Life_Plan.md`:

1. Movement Ownership.
2. Physical Substeps.
3. Locomotion.
4. Humanoid Collider Rig.
5. Physical Reactions.
6. Traversal.

Фаза 0 ETKE уже получила вердикт: физические подшаги и единый контроллер, без второго писателя координат. Collider Rig — режим A, кинематический. Сочленённая физика, ragdoll и физика мягких тканей отложены.

## Что нельзя делать

- Нельзя подключать rig к tick так, чтобы он стал вторым писателем `local_position`.
- Нельзя использовать размер визуальной модели как скрытый источник физики.
- Нельзя делать `body_parts` обязательным для legacy save до миграционного контракта.
- Нельзя выводить возраст локально в builder; использовать канонический demographics accessor.
- Нельзя добавлять отдельную сущность «стамина для rig»; физиология остаётся в `body_state.energy/fatigue`.
- Нельзя объявлять benchmark на 200 чистых ригов доказательством 200 полноценных NPC в тике.
- Нельзя подключать editor NPC placement как создание нового NPC: нынешний `AddNpcCommand` сохраняет `ref_id`, позицию и комнату.
- Нельзя исправлять `p20` визуально сейчас: владелец утвердил отложить проваливание яичка до physics of rigid bodies.

## Редакторская граница

Текущий путь Map Editor:

```text
selected_npc_id
  → AddNpcCommand
  → data_manager.add_npc()
  → location["npcs"] += {ref_id, position, room_id}
```

Это размещение ссылки. Для целевой игры нужен отдельный путь:

```text
Character Blueprint / NPC authoring
  → validated canonical NPC profile
  → compile to ENIGMA NPC input
  → body builder materializes rig
  → placement stores actor reference + spatial placement
```

Blueprint не должен копировать полную биографию или память NPC. Биография и знания проходят отдельные канонические контуры; тело получает только нужные физические и визуальные параметры.