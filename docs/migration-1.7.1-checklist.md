# Migrering 1.6.0 – GPT Byggaren 1.7.1

Källa: main 5de8642, release v1.5.2. Tidigare checklistan bevaras som historik.

1. [x] Inventering: befintlig modulär core, fyra Skills, Knowledge, kontrakt, tester, Engine och fem byggmål.
2. [x] Projektmodell: 1.6.0, sex peer-runtimes; Claude Plugin tillagd utan förändrad domänlogik. Inaktiv Custom GPT förblir historisk.
3. [x] Motor: installerad originalmotor 1.7.1, självtest PASS (63 filer; SHA-256, installation och smoke-build).
4. [x] Distributioner: sex runtime-ZIP, projekt-ZIP och valfri presentations-Engine ZIP. Claude Plugin start-router och fyra Skills kontrolleras av projektionstest.
5. [x] Dokumentation och filhygien: README, PROJECT, STATUS, utvecklingsplan, projektstatus, CI/release uppdaterade. Historiska rapporter behålls. Generell builder, modellbibliotek och distributionsvalidator ersatta av originalinstallern; projektspecifika validators, scripts och tester bevarade. Inga domänfiler borttagna.
6. [ ] Slutverifiering: lokal projektvalidering och 50 tester PASS; lint (0/0), hygiene, bygg, checksummor, leveransvalidering, runtime-projektion, OpenCode-verktyg samt Engine-selftest PASS. Lokalt CI-bygge från packad källa med version 0.0.0-ci PASS. GitHub CI, verklig värdacceptans, PPTX/PDF och cross-model-eval återstår; ingen stabil release utfäst.

Versionspolicy: release-taggen styr paketversion; motorversion 1.7.1 är separat och SHA-256-låst i CI/release.
