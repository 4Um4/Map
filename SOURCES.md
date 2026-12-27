# Источники аудита

## ENIGMA code

- `backend/app/domain/traversal.py` — `BodyPart`, `BodyCapabilities`.
- `backend/app/domain/humanoid_rig_profile.py` — WIP species/body morph derivation.
- `backend/app/services/body/rig_kinematics.py` — WIP pure capsule/AABB/contact calculations.
- `backend/app/models/npc_state.py` — body parts persistence round-trip.
- `backend/app/services/chronicle/demographics.py` — birth epoch, current age, life stage.
- `backend/app/services/world/world_state.py` — campaign birth registry.
- `frontend/map_editor/tools/interaction.py` — NPC placement tool.
- `frontend/map_editor/core/commands.py` — `AddNpcCommand`.
- `frontend/map_editor/data_manager.py` — NPC placement record and presets.
- `frontend/map_editor/data/npc_data.py` — existing NPC catalog loader.
- `config/npc/species.json` — life-cycle profiles; aging curve reserved and unused.

## ENIGMA documents

- `docs/ПРОТОКОЛ_РАБОТЫ.md`
- `docs/ЗАКОНЫ_ENIGMA.md`
- `docs/СПРАВОЧНИК_ИНСТРУМЕНТОВ.md`
- `docs/ENIGMA_ROADMAP_v4_12_WPS.md`
- `docs/Почти Актуальные TZ/Движение НПС/PHYSICAL_AGENCY_ARCHITECTURE_AUDIT.md`
- `docs/Почти Актуальные TZ/Движение НПС/PHYSICAL_AGENCY_BUILD_MAP.md`
- `docs/Почти Актуальные TZ/Движение НПС/TZ_DL-01_Movement_Life_Plan.md`

## ART Pipeline

- `ENIGMA_ART/docs/ART_PIPELINE_ENVIRONMENT.md`
- `ENIGMA_ART/docs/ART_PHYSICAL_COLLIDER_RIG_CONTRACT.md`
- `ENIGMA_ART/docs/ART_PIPELINE_NPC_LIFECYCLE_REQUIREMENTS.md`
- approved visual state: `strannik_walk_p20_preview.blend` (owner-approved; source local to ART workspace, not copied here).

## Evidence

- Profiled rig tests: 37 passed on 2026-12-27.
- Saved synthetic benchmark artifact: 200 actors × 7 parts; 1400 capsules; 0.0047 s build, 0.0272 s internal contact pass, 0.0319 s total in the saved JSON. Values are hardware/run observations, not acceptance thresholds.
- ENIGMA working tree contained unrelated and parallel WIP. No existing ENIGMA files were changed by the handoff audit.