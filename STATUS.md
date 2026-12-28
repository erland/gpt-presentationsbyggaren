# Status – Presentationsbyggaren 1.6.0

## GPT Byggaren 1.7.1

Migrerad från main vid 5de8642 (release v1.5.2). Fyra befintliga modulära Skills med oförändrad canonical core, Skill-behavior och Knowledge; sex peer-distributioner inklusive Claude Plugin med `/presentationsbyggaren:start`. Separat projektspecifik Engine ZIP behålls.

## Verifiering

Lokal originalmotor-selftest, projektvalidering, 50 deterministiska tester, bygg- och distributionskontroll samt projektspecifik Engine-selftest. Lint 0/0, hygiene, checksummor, leveransvalidering och lokalt CI-bygge från projekt-ZIP (0.0.0-ci) PASS. Se migrationschecklistan för status. CI på GitHub med 1.7.1 och funktionell hostacceptans är ännu inte körda.

## Kvar

- Granska migreringen och kör GitHub CI före merge.
- Praktiskt testa tvåstegsbildflödet, explicit slidegodkännande, PPTX/PDF-renderbarhet och Claude start-router i verklig host.
- Cross-model-kvalificering och release-workflow.

Historik från tidigare migrering: `docs/migration-1.6.28-checklist.md`. Aktuell: `docs/migration-1.7.1-checklist.md`.
