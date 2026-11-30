# Papaver — decyzje architektoniczne (ADR)

Powiązane: [Architektura](architektura.md) · [Specyfikacja](../product/specyfikacja.md)

Jeden plik ze wszystkimi decyzjami. Każda decyzja ma numer, datę i status. Decyzji nie usuwamy: zmieniona decyzja dostaje status „zastąpiona przez ADR-NNN”, a nowa decyzja trafia na koniec.

| ADR | Decyzja | Status |
| --- | --- | --- |
| [001](#adr-001-python-jako-język-serwisów) | Python jako język serwisów | przyjęta |
| [002](#adr-002-kubernetes-z-knative) | Kubernetes z Knative | przyjęta |
| [003](#adr-003-rabbitmq-jako-kolejka-zdarzeń) | RabbitMQ jako kolejka zdarzeń | przyjęta |
| [004](#adr-004-postgresql-s3-i-modele-są-dostarczone) | PostgreSQL, S3 i modele są dostarczone | przyjęta |
| [005](#adr-005-bezstanowy-labeler-wynik-zdarzeniem) | Bezstanowy labeler, wynik zdarzeniem | przyjęta |
| [006](#adr-006-własny-ai-engine-na-oficjalnych-sdk) | Własny `ai-engine` na oficjalnych SDK | przyjęta |
| [007](#adr-007-własny-minimalny-gateway-i-keycloak) | Własny minimalny gateway i Keycloak | przyjęta |
| [008](#adr-008-context-jako-warstwa-funkcji-dowody-jako-zapisane-odpowiedzi) | `context` jako warstwa funkcji, dowody jako zapisane odpowiedzi | przyjęta |
| [009](#adr-009-deterministyczne-id-przebiegu) | Deterministyczne id przebiegu | przyjęta |
| [010](#adr-010-katalog-flag-w-yaml-poza-repo) | Katalog flag w YAML, poza repo | przyjęta |
| [011](#adr-011-bez-treści-korespondencji) | Bez treści korespondencji | przyjęta |
| [012](#adr-012-lokalnie-na-k3d-z-knative) | Lokalnie na k3d z Knative | przyjęta |
| [013](#adr-013-bez-bibliotek-na-licencji-agpl) | Bez bibliotek na licencji AGPL | przyjęta |
| [014](#adr-014-obrazy-i-chart-w-github-container-registry) | Obrazy i chart w GitHub Container Registry | przyjęta |

## ADR-001: Python jako język serwisów

**Data:** 25.11.2026 · **Status:** przyjęta

**Kontekst.** Większość pracy to dane i modele: pliki DOCX, XLSX i PDF, SDK dostawców modeli, konektory, agregacja i ewaluacja. Nad flagami i kalibracją pracują osoby od danych. Rozważaliśmy Go ze względu na zimny start i wydajność.

**Decyzja.** Wszystkie serwisy w Pythonie 3.12+:

| Obszar | Wybór |
| --- | --- |
| Serwisy HTTP | FastAPI na uvicornie: async, jeden worker na kontener, skalowanie przez instancje Knative |
| Modele danych i walidacja | Pydantic |
| Klient HTTP | httpx (async) |
| Modele językowe | oficjalne SDK: Anthropic, Google Gen AI, OpenAI |
| Pliki | python-docx, openpyxl, pypdf lub pdfplumber |
| Zależności i uruchamianie | `requirements.txt` i `venv` w katalogu serwisu |
| Kod współdzielony | biblioteka w `libs/` |

**Konsekwencje.** Jeden język dla całego zespołu. Zimny start obrazu Pythona (1–3 s) nie ma znaczenia przy ocenie trwającej minuty, a `gateway` ma `minScale: 1`. Go zostaje opcją dla pojedynczego komponentu, jeśli pomiar pokaże problem z wydajnością.

## ADR-002: Kubernetes z Knative

**Data:** 25.11.2026 · **Status:** przyjęta

**Kontekst.** System działa u klienta, często w klastrze bez internetu, i składa się z wielu małych serwisów wywoływanych zdarzeniami.

**Decyzja.** Kubernetes z Knative: Knative Serving uruchamia nasze serwisy, Knative Eventing dostarcza im zdarzenia. Komplet instaluje jeden Helm chart. Keycloak i RabbitMQ działają jako zwykłe wdrożenia, bo muszą działać stale.

**Konsekwencje.** Scale to zero dla rzadko używanych serwisów, rewizje do porównywania wersji promptów i modeli. Ocena sprawy (kilka minut) mieści się w żądaniu Knative przy jawnie ustawionym timeoucie. Klient musi mieć Knative w klastrze.

## ADR-003: RabbitMQ jako kolejka zdarzeń

**Data:** 25.11.2026 · **Status:** przyjęta

**Kontekst.** Rozważaliśmy Redpandę (API Kafki) ze względu na odtwarzanie zdarzeń z logu.

**Decyzja.** Prosta kolejka RabbitMQ z brokerem Knative Eventing, zdarzenia w formacie CloudEvents z wersją w typie (`case.created.v1`). Źródłem prawdy jest `case-manager`; ponowienie analizy to ponowna publikacja zdarzeń, a nieobsłużone zdarzenia trafiają do dead letter.

**Konsekwencje.** Prostsze utrzymanie u klienta. Kolejka ma krótką retencję i nie służy do odtwarzania historii. Odbiorcy muszą być idempotentni.

## ADR-004: PostgreSQL, S3 i modele są dostarczone

**Data:** 25.11.2026 · **Status:** przyjęta

**Decyzja.** PostgreSQL, S3 (np. MinIO) i modele są dostarczone i dostępne pod adresem URL. Nasz chart ich nie instaluje; dostaje adresy i dane dostępowe. Rezygnujemy z KServe i własnego serwowania modeli.

**Konsekwencje.** Nie zajmujemy się bazą, magazynem plików ani infrastrukturą modeli. Każdy komponent ma osobną bazę w dostarczonym PostgreSQL. Lokalnie używamy PostgreSQL i MinIO jako zamienników.

## ADR-005: Bezstanowy labeler, wynik zdarzeniem

**Data:** 25.11.2026 · **Status:** przyjęta

**Decyzja.** `labeler` niczego nie zapisuje: publikuje cały wynik w zdarzeniu `case.labeled`, a `case-manager` go odbiera i zapisuje. Tak samo bezstanowe są `ai-engine` i `context`.

**Konsekwencje.** Jeden właściciel danych sprawy. Zdarzenie wyniku jest większe, więc limit wiadomości w brokerze ustawiamy jawnie.

## ADR-006: Własny `ai-engine` na oficjalnych SDK

**Data:** 25.11.2026 · **Status:** przyjęta

**Kontekst.** Rozważaliśmy LiteLLM Proxy.

**Decyzja.** Własny serwis z jednym wewnętrznym API i adapterami na oficjalnych SDK (Anthropic, Gemini, API zgodne z OpenAI). Domyślnie aktywny jest jeden silnik, opcjonalnie inny per rola albo żądanie. Bezpiecznik `allow_external` blokuje wywołania poza klaster. Fallback tylko jako jawna opcja.

**Konsekwencje.** Pełna kontrola nad plikami, wywołaniami funkcji i structured output u każdego dostawcy; więcej własnego kodu niż przy gotowym proxy.

## ADR-007: Własny minimalny gateway i Keycloak

**Data:** 25.11.2026 · **Status:** przyjęta

**Kontekst.** Rozważaliśmy Envoy Gateway i Konga.

**Decyzja.** Własny gateway w FastAPI: tabela tras, weryfikacja JWT z Keycloaka, rola dla trasy, przelotka z nagłówkami tożsamości, zebrana dokumentacja API. Bez logiki domenowej. Tokeny i integrację z LDAP lub Active Directory daje Keycloak. Serwisy ufają nagłówkom z gatewaya; komunikacja service-to-service ma osobną weryfikację.

**Konsekwencje.** Jeden mały, testowalny komponent zamiast kontrolera z CRD. Gateway nie może rosnąć o logikę domenową.

## ADR-008: `context` jako warstwa funkcji, dowody jako zapisane odpowiedzi

**Data:** 25.11.2026 · **Status:** przyjęta

**Decyzja.** `context` wystawia definicje funkcji dla modelu i kieruje każde wywołanie do komponentu, który ma dane. Każda odpowiedź ma stan na dzień (`as_of`). `labeler` dołącza odpowiedzi do wyniku, a `case-manager` zapisuje je przy sprawie jako rekordy dowodowe. Przewidywalny kontekst `labeler` pobiera z góry (preloading).

**Konsekwencje.** Nowe źródło danych to nowa funkcja w `context`, bez zmian w `labeler`. Ocenę da się odtworzyć po latach, mimo że dane w komponentach się zmieniły.

## ADR-009: Deterministyczne id przebiegu

**Data:** 25.11.2026 · **Status:** przyjęta

**Decyzja.** Id przebiegu to hash z id sprawy, wersji manifestu, wersji katalogu i konfiguracji silnika. Przed wywołaniem modelu `labeler` sprawdza w `case-manager`, czy wynik już jest; `case-manager` przyjmuje pierwszy wynik dla danego id.

**Konsekwencje.** Ponowne doręczenie zdarzenia nie tworzy duplikatów ani nie płaci drugi raz za model. Nowa wersja katalogu albo silnika daje nowy wynik obok starego.

## ADR-010: Katalog flag w YAML, poza repo

**Data:** 24.11.2026 · **Status:** przyjęta

**Kontekst.** Rozważaliśmy jeden duży plik, bazę danych i protobuf.

**Decyzja.** Jeden plik YAML na flagę i indeks, który składa flagi w zestawy; walidacja modelami Pydantic, JSON Schema w `schemas/`. Definicja flagi: `code`, `version`, `flag_when`, `severity`, `instructions`. Zestaw to oferta branżowa. Katalog jest poza tym repo i jest montowany przy wdrożeniu.

**Konsekwencje.** Czytelne diffy i przegląd zmian w gicie. Silnik nie zawiera żadnej wiedzy o flagach.

## ADR-011: Bez treści korespondencji

**Data:** 25.11.2026 · **Status:** przyjęta

**Decyzja.** Treść maili i komunikatorów nie trafia do modelu ani do żadnego magazynu. Pliki korespondencji `case-manager` odrzuca. Z komunikacji używamy tylko metadanych w grafie komunikacji (`comm-graph`), domyślnie wyłączonym.

**Konsekwencje.** Mniejsze ryzyko prawne i prostsze wdrożenie. Treść komunikacji czyta wyłącznie człowiek w śledztwie, poza systemem.

## ADR-012: Lokalnie na k3d z Knative

**Data:** 25.11.2026 · **Status:** przyjęta

**Decyzja.** Lokalnie od początku działamy na k3d z Knative, z PostgreSQL i MinIO jako zamiennikami usług dostarczanych. Nie utrzymujemy osobnej konfiguracji Docker Compose. Testy uruchamiamy lokalnie; workflowy CI dla serwisu dodajemy dopiero, gdy ma realną implementację.

**Konsekwencje.** Lokalnie działa to samo co u klienta: usługi Knative, zdarzenia, te same obrazy.

## ADR-013: Bez bibliotek na licencji AGPL

**Data:** 24.11.2026 · **Status:** przyjęta

**Decyzja.** Repo jest na licencji Apache 2.0, więc nie używamy bibliotek na licencji AGPL. Do PDF wybieramy pypdf lub pdfplumber zamiast PyMuPDF.

## ADR-014: Obrazy i chart w GitHub Container Registry

**Data:** 30.11.2026 · **Status:** przyjęta

**Kontekst.** Silnik jest open source, a obrazy nie zawierają katalogu flag (montowany przy wdrożeniu). Część klientów ma klastry bez dostępu do internetu. Rozważaliśmy Docker Hub.

**Decyzja.**

- Obrazy serwisów publikujemy publicznie w `ghcr.io/papaverlabs/<serwis>`; Helm chart publikujemy tam jako artefakt OCI.
- Chart wskazuje obrazy po digeście (`@sha256:…`), nie po tagu. Rejestr jest parametrem chartu.
- Dla klastrów bez internetu częścią wdrożenia jest paczka offline: obrazy i chart w jednym archiwum z sumami kontrolnymi, do wgrania w rejestr klienta.
- Obrazy budujemy dla amd64 i arm64, tylko przy tagu wydania. Tagi: wersja i skrót commita, bez nadpisywania; `latest` nie używamy w chartach.
- Przy wydaniu: podpis obrazów cosignem (bez kluczy, przez OIDC GitHuba), SBOM i skan podatności.
- Lokalnie nie używamy rejestru: obraz budujemy i ładujemy do k3d przez `k3d image import`.

**Konsekwencje.** Jedno źródło obrazów i chartu, uprawnienia i publikacja z tego samego GitHuba co repo, bez limitów anonimowych pobrań Docker Huba. U klienta działa dokładnie to, co zbudowaliśmy. Minuty Actions zużywamy tylko na wydania.
