# Combat narrowphase gap: geometry to target_zone

Дата: 2026-12-27

## Текущий боевой путь

`ImpactIntentDTO` может нести явный `target_zone`. В `backend/app/services/combat/impact_engine.py::_resolve_target_zone()`:

1. если `intent.target_zone` задан — используется он;
2. иначе зона выбирается через RNG из `_ZONE_WEIGHTS`.

В production-коде на момент аудита не найден вызов `capsule_transforms()` или `locate_capsule_zone()` из rig-модуля, который вычислял бы `target_zone` по фактической точке попадания.

## Что уже есть в WIP

`rig_kinematics.py` содержит pure helpers:

- `capsule_transforms()`;
- `capsule_distance()`;
- `locate_capsule_zones()`;
- `locate_capsule_zone()`;
- `capsule_pair_clearance()` / `capsule_contacts()`.

Тесты подтверждают геометрию и tie-break, но не production call chain от боевого действия к narrowphase.

## Требуемый контракт интеграции

```text
attack/contact geometry
  → narrowphase query against defender rig
  → explicit hit point or deterministic closest-contact result
  → zone resolution
  → ImpactIntentDTO.target_zone
  → существующий ImpactEngine / InjuryDTO / StateApplicator pipeline
```

Rig не должен сам применять урон, мутировать NPCState или позиции. `target_zone` должен быть сформирован до `resolve_physical_impact()`, в слое, владеющем пространственной геометрией контакта.

## Совместимость

До отдельного решения о переходе нельзя удалять weighted fallback `target_zone`: существующие атаки и тесты могут не иметь spatial hit point. Требуются две явно разделённые ветви:

- geometry-backed hit → детерминированная зона из факта попадания;
- legacy/non-spatial hit → существующий контракт fallback.

Нельзя смешивать «зоны по вероятностным весам» с результатом реальной геометрии и выдавать одно за другое.

## Минимальные будущие тесты

- точка внутри каждой из семи частей возвращает соответствующую зону;
- стыковое перекрытие сохраняет кандидатов и детерминированный tie-break;
- miss не создаёт `target_zone`/урон защитнику;
- заданный `target_zone` сохраняет приоритет согласно утверждённому контракту;
- legacy intent без геометрии сохраняет старое поведение;
- повтор одного snapshot + hit point даёт тот же zone и replay совпадает.