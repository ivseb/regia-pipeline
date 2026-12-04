# regia-pipeline

Workflow riusabili di GitHub Actions che mandano a [Regia](https://github.com/ivseb/regia) quello che serve per governare le vulnerabilità: l'elenco dei componenti (SBOM) e le vulnerabilità trovate, della versione rilasciata.

## `vulnerabilita.yml`: SBOM e vulnerabilità

Genera l'SBOM CycloneDX con [syft](https://github.com/anchore/syft) e lo analizza con [grype](https://github.com/anchore/grype). Analizza un'immagine pubblicata oppure, senza immagine, il sorgente del repository. Poi invia a Regia l'SBOM (`POST /api/v1/devsecops/sboms`) e il report (`POST /api/v1/devsecops/vuln-reports`).

Lo stesso job copre tre casi:

- **dopo un rilascio**: la versione appena pubblicata;
- **ogni settimana**: le CVE scoperte dopo il rilascio, sulla versione in produzione;
- **«Rilancia l'analisi» da Regia**: Regia avvia il workflow con `regia_operation` e il job le dice quando parte e com'è finita.

### Cosa serve

1. In Regia, **Profilo → Token API**: un token con il permesso «Inviare i dati delle pipeline» (`devsecops.write`), creato nell'organizzazione giusta.
2. Nel repository, **Settings → Secrets and variables → Actions**: il segreto `REGIA_TOKEN` con quel token.
3. Il workflow qui sotto in `.github/workflows/regia-vulnerabilita.yml`.

### Esempio

```yaml
name: Vulnerabilità (Regia)

on:
  # Dopo la pubblicazione dell'immagine di un rilascio (tag v…).
  workflow_run:
    workflows: ["Docker Build and Push"]
    types: [completed]
  # Ogni settimana, la versione in produzione.
  schedule:
    - cron: "41 6 * * 1"
  # A mano, o da Regia («Rilancia l'analisi»): gli input sono quelli che Regia manda.
  workflow_dispatch:
    inputs:
      regia_operation: { type: string, required: false }
      cve: { type: string, required: false }
      package: { type: string, required: false }
      fix_branch: { type: string, required: false }
      environment: { type: string, required: false }

permissions:
  contents: read

jobs:
  vulnerabilita:
    if: >-
      github.event_name != 'workflow_run' ||
      (github.event.workflow_run.conclusion == 'success' &&
       github.event.workflow_run.event != 'pull_request' &&
       startsWith(github.event.workflow_run.head_branch, 'v'))
    uses: ivseb/regia-pipeline/.github/workflows/vulnerabilita.yml@main
    with:
      service: shop
      regia-url: https://regia.example.org
      image: docker.io/acme/shop
      version: ${{ github.event_name == 'workflow_run' && github.event.workflow_run.head_branch || '' }}
      regia-operation: ${{ inputs.regia_operation }}
    secrets:
      regia-token: ${{ secrets.REGIA_TOKEN }}
```

Per ora si usa `@main`: è la versione aggiornata, con tutti gli input qui sotto. Quando ci saranno rilasci con un tag stabile, basterà sostituire `@main` con il tag.

### Input

| Input | Obbligatorio | Cosa |
|---|---|---|
| `service` | sì | il nome del servizio in Regia |
| `regia-url` | sì | l'indirizzo di Regia |
| `image` | no | l'immagine senza tag; il tag è la versione. Vuoto: si analizza il sorgente, al tag (o al commit) della versione |
| `version` | no | la versione, anche col prefisso (`v2.8.1`); vuoto: la sceglie `version-from` |
| `version-from` | no | `releases` (predefinito): l'ultimo rilascio pubblicato il cui tag corrisponde a `tag-pattern`; `tags`: il tag più alto che corrisponde (per chi tagga senza fare rilasci); `commit`: l'ultimo commit del ramo principale, versione `git-1a2b3c4` (per chi non tagga) |
| `tag-pattern` | no | i tag dei rilasci veri, come glob (`v[0-9]*`) |
| `tag-prefix` | no | il prefisso da togliere dal tag (`v`) |
| `environment` | no | l'ambiente in cui gira la versione analizzata (`prod`), quando lo si sa: per esempio l'analisi settimanale della produzione. Se Regia non ha mai visto deploy del servizio lì, l'analisi fa da dichiarazione; se li ha visti valgono quelli. Un nome diverso da quelli di Regia si collega con gli alias (Prepara → «Ambienti e rami») |
| `branch` | no | il ramo, per le analisi dei rami (`develop`, `release/2.6`): in Regia sono «in arrivo», senza scadenze e fuori dai numeri; nella matrice compaiono solo i rami duraturi |
| `regia-operation` | no | la richiesta di Regia (`OP-12`) |
| `runner` | no | dove gira il job: `ubuntu-latest` (predefinito) o l'etichetta di un runner self-hosted |

Il riepilogo dell'esecuzione mostra quante vulnerabilità ci sono per gravità. Un errore di Regia (token, rete) fa fallire il job: così si vede subito.

### «Rilancia l'analisi» da Regia

In Regia, **Configurazione → Vulnerabilità → Azioni consentite**: azione «Rilancia l'analisi», motore GitHub Actions, file `.github/workflows/regia-vulnerabilita.yml`, ramo `main`. La sicurezza approva il contenuto del file; Regia lo avvia con la GitHub App «azioni», oppure con un token che può solo avviare i workflow.

## Gitea Actions

Per i repository su Gitea c'è [`gitea/vulnerabilita.yml`](gitea/vulnerabilita.yml): un workflow da copiare in `.gitea/workflows/` e adattare in `SERVIZIO` e `REGIA_URL`. Analizza il sorgente al commit di `main` (versione `git-1a2b3c4`) a ogni push, ogni settimana e quando lo chiede Regia. Manda anche il ramo analizzato e, quando l'analisi la chiede Regia per un ambiente, quell'ambiente. Il segreto `REGIA_TOKEN` si può mettere una volta sola per l'utente o l'organizzazione di Gitea, invece che in ogni repository.
