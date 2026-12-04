# Vaccination

Self-hosted health records, vaccination history and medication plans for humans and animals. Based on [PetDiary v0.0.7](https://github.com/Skoun181/PetDiary/tree/c740b3dd739830c6ae30c5e7c3d829539137360a), preserving its design and local Flask/SQLite architecture.

**Status: development preview; not released.** Only `develop` contains the implementation. Do not deploy real human health data before tests and access/privacy review. No published Docker image is configured.

## Local development

```bash
git clone --branch develop https://github.com/Skoun181/Vaccination.git
cd Vaccination
docker compose -f compose.develop.yaml up -d --build
```

Open http://localhost:8083. The application uses port 8080 internally and an isolated `vaccination-develop-data` volume. The future stable stack uses host port 8082 and a separate volume. Use a private HTTPS reverse proxy for real deployments. Do not reuse the PetDiary volume. The setup token is stored in the container's data directory (see [setup](docs/SETUP_TOKEN.md)).

## Features in development

- Animal profiles and person profiles, separate profile cards, private vaccination records, reminders and medication calendar.
- Local database, PDFs, attachments and backups inherited from PetDiary.
- Import portable PetDiary ZIP backups (format v1, database schemas 1–4) directly in Settings → Backups. Import replaces all existing profile and health records; destination credentials and API token remain unchanged. A local safety snapshot is created before replacement.
- Human product suggestions currently come only from previously documented human records. This is **not a complete or authoritative human medicine/vaccine database**. A full catalogue requires a defined country/market, reliable licensed data and an update process. Manual entry remains available.
- [Home Assistant](docs/HOME_ASSISTANT.md): token-protected reminder and medication APIs, plus `/api/v1/vaccinations` with optional `profile_type=person`, `profile_id` and `days`. See [example YAML](examples/home-assistant-vaccinations.yaml).
- [authentik / OIDC](docs/AUTHENTIK.md): optional HTTPS single-admin group configuration via `VACCINATION_OIDC_*` environment variables. All allowed group members currently have access to all profiles; persons are records, not independent logins. Do not grant the group broadly.

Vaccination documents dates and products entered by the user; it does not calculate immunisation status, recommend drugs or replace an official vaccination certificate.

## Branch policy

- `develop`: all changes and validation.
- `stable`: release only after the repository owner's explicit approval, by pull request from `develop`.
- No auto-merge, no automatic stable release. The upstream publishing workflow files are archived inactive in `docs/upstream-workflows/`.
- Repository owner still needs to set `stable` as default, remove the original `main`, and configure protection/rulesets to enforce the policy.

## Tests

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

The upstream test suite and a person/vaccination API test are included. Passing test results and a live authentik/Home Assistant deployment have not yet been verified.
