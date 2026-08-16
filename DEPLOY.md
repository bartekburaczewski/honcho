# Deploy tego forka na serwerze `ai-assistant`

Ten plik dotyczy wyłącznie forka. Reszta repozytorium jest upstreamowa - nie zmieniamy jej.

## Co ten fork dokłada

Jedna zmiana względem upstreamu:

- `docker-compose.yml.example` - host port serwisu `api` zmieniony z
  hardcoded `8000` na `${HONCHO_API_PORT:-8001}`, bo port 8000 na tym hoście
  zajmuje panel Coolify. Port wewnątrz kontenera zostaje 8000 (bez zmian) -
  to tylko host-side publish.
- ten plik

## Gałęzie

| Gałąź | Co to jest |
|---|---|
| `deploy` | **to, co jest wdrożone**: tag wydania upstreamu + nasza zmiana. Coolify śledzi tę gałąź. |
| `main` | gałąź `main` upstreamu, nietknięta. Nie deployujemy z niej. |

## Aktualizacja do nowego wydania

```bash
cd ~/dev/honcho
git fetch upstream --tags
git tag -l 'v*' --sort=-v:refname | head -5     # co jest nowego
git checkout deploy
git merge v3.X.X                                 # tag, nie main
git push
```

## Konfiguracja w Coolify

New Resource → Public Repository → `bartekburaczewski/honcho`, gałąź `deploy`,
Build Pack: **Docker Compose**, Docker Compose Location: `docker-compose.yml.example`.

- Ports Exposes: brak (wszystko binduje się na 127.0.0.1)
- Domains: brak

Zmienne środowiskowe - patrz `honcho.env` przygotowany dla tego wdrożenia
(klucze OpenAI do embeddingów, OpenRouter do reszty - `openai/gpt-oss-20b:free`
routowany przez `..._MODEL_CONFIG__OVERRIDES__API_KEY_ENV=LLM_OPENROUTER_API_KEY`).

## Integracja z Hermesem

Hermes (network_mode: host) łączy się do `http://127.0.0.1:8001` (nie 8000 -
patrz sekcja "Co ten fork dokłada" wyżej).

```bash
hermes memory setup   # wybierz "honcho", host: http://127.0.0.1:8001
```
