# Map Editor: проверка совместимости создания NPC

## Фактически найдено

Map Editor читает список существующих индивидуалов из `config/npc/individuals/*.json`. Инструмент NPC требует `selected_npc_id`; затем создаёт `AddNpcCommand`. Команда вызывает `data_manager.add_npc()` и пишет в локацию:

```json
{
  "ref_id": "existing_npc_id",
  "position": {"x": 0.0, "y": 0.0},
  "room_id": "..."
}
```

Редактор имеет `NPC_PRESETS` для отображения архетипов и `NPC_SPRITE_MAP` для визуализации, но это не найденный production-контракт генерации тела.

## Что это означает для игры

Пользователь может разместить известного NPC. Из этого не следует, что пользователь может:

- создать нового NPC с новым identity;
- задать species и возрастную политику;
- задать физические параметры;
- получить автоматически материализованный collider rig;
- проверить, что NPC войдёт в birth/aging/death pipeline;
- скомпилировать authoring profile в runtime NPC без ручного кода.

Поэтому до Character Blueprint v1 размещение NPC нельзя объявлять совместимым с целевой механикой рождения новых NPC.

## Требуемый сквозной сценарий

1. В редакторе выбрать `Create Character`, а не только `Place Existing NPC`.
2. Задать имя/identity policy, species, birth input и разрешённые body parameters.
3. Валидатор проверяет профиль вида, диапазоны и совместимость компонентов.
4. Компилятор создаёт canonical NPC authoring record.
5. Игра создаёт NPC через единый lifecycle path.
6. Body builder создаёт семь частей и broadphase из тех же канонических входов.
7. Save/load сохраняет actor identity, profile version и производный body contract.
8. Замена визуала `p20` или другого asset не меняет body contract.
9. Aging пересчитывает тело только по каноническому времени и данным вида.
10. E2E проверяет, что NPC участвует в симуляции без ручного обработчика.

## Отрицательные сценарии

- unknown species → error;
- negative/non-finite height or mass → error;
- body profile outside calibrated range → error;
- incomplete seven-zone rig → error;
- unknown blueprint field → error;
- placement without compiled NPC identity → error or explicit decorative-only mode;
- visual asset without body contract → warning/error according to blueprint policy, но не silent fallback для gameplay NPC;
- changing sprite/model → body checksum unchanged;
- save/load → body checksum unchanged;
- age transition → identity unchanged, profile version/provenance visible.

## Roadmap status

Родительский `ENIGMA_ROADMAP_v4_12_WPS.md` ссылается на дочерний `frontend/map_editor/ENIGMA_MAP_EDITOR_ROADMAP_v1_4.md` и перечисляет этап 05: Character Blueprint, editor, biography ≠ memory, spawn, compile to NPC contour и S-ME5. В текущем checkout сам дочерний roadmap и документы `Редактор кампаний` по этим ссылкам не найдены. Это нельзя считать доказательством, что этапы выполнены или не выполнены; нужен актуальный checkout/источник этих документов.