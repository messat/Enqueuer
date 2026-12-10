# Enqueuer

A .NET 10 console app that starts the nightly security scan of every repository in an Azure DevOps organisation. It runs as an Azure Container Apps job at 02:00 UTC, and each night it:

- **lists** every repository in the organisation through the Azure DevOps REST API,
- **skips** the ones with nothing to scan: disabled, in maintenance, or empty,
- **queues** one scan request per remaining repository on `scan-nightly`, an Azure Storage queue, each with its own correlation ID,
- **logs** a summary of the run, so a night that failed or queued nothing can be found in Log Analytics.

It is one part of Code Repo Analysis. [RepoScanner](https://github.com/messat/RepoScanner)'s scanner takes each request from the queue, clones the repository and scans it for hard-coded secrets, vulnerable NuGet packages and insecure code patterns, and the [Code Repo Analysis Dashboard](https://github.com/messat/Dashboard) shows what it found. The decisions behind the enqueuer are in [docs/adr](docs/adr/README.md), and each Issue's design is in [docs/design](docs/design).

## Demo

<a href="https://www.youtube.com/watch?v=RfSHf4KlVD0"><img src="https://img.youtube.com/vi/RfSHf4KlVD0/maxresdefault.jpg" alt="Code Repo Analysis Dashboard demo video" width="640"></a>

The enqueuer has no screen of its own, so the video shows the Code Repo Analysis Dashboard, where the results of the scans it queues each night appear.

## About this repository

This GitHub repository is a copy of the working repository in Azure DevOps, with its full history: every commit, every feature branch and every pull request merge, from the first commit on 2026-10-08. That's why the docs and commit messages refer to Azure DevOps:

- Numbers such as `#84` or `#117` are work items on the project's Azure Boards. Issues 1 to 6 are `#79` to `#84`, one `feature/` branch each.
- `Merged PR 27` and the like are pull requests in Azure DevOps. `develop` holds the finished work; `main` received it as a release in PR 29.
- `ENQ-ADR-001` and `ENQ-ADR-002` are this repository's decision records. `RepoScanner ADR-0nn` and `RepoScanner Issue n` refer to the [RepoScanner repository](https://github.com/messat/RepoScanner).

## How it works

```mermaid
flowchart LR
    ADO[("Azure DevOps<br/>organisation")]
    KV[("Key Vault<br/>PAT")]

    subgraph JOB["Enqueuer (this repo)<br/>Container Apps job, 02:00 UTC"]
        LIST["List repositories"]
        SELECT["Skip disabled,<br/>in maintenance and empty"]
        SEND["Send one scan request<br/>per repository"]
    end

    Q[["scan-nightly<br/>Azure Storage queue"]]

    subgraph CRA["Code Repo Analysis"]
        SCAN["RepoScanner scanner<br/>clone + scan"]
        DB[("Azure SQL<br/>scan runs + findings")]
        DASH["Dashboard"]
    end

    KV -.->|secret reference| JOB
    ADO -- "REST API, PAT" --> LIST
    LIST --> SELECT --> SEND
    SEND -- "JSON request +<br/>correlation ID" --> Q
    Q --> SCAN
    SCAN --> DB
    DB --> DASH
```

1. **Listing.** The job starts with its settings from environment variables and the PAT from Key Vault, and lists the organisation's repositories through the Azure DevOps REST API. A failed call is retried up to 3 times over at most 2 minutes; a refused PAT stops it at once.
2. **Choosing.** Disabled repositories, those in maintenance and empty ones (no default branch) are skipped, each with a log line giving the reason. Forks are queued like any other.
3. **Queuing.** Each remaining repository gets one scan request, a small JSON message with its project, name, ID, default branch and a new correlation ID, sent to `scan-nightly` with the job's managed identity. Contract tests here and in RepoScanner both read the same example message, [docs/contracts/scan-request.example.json](docs/contracts/scan-request.example.json), so the two apps agree on its format (ENQ-ADR-001).
4. **Reporting.** The run ends with one summary line: how many repositories were listed, skipped by reason, sent and not sent, and how the run ended. In Azure every line is JSON, so one correlation ID follows a request from the enqueuer's `Queued` line through every one of the scanner's lines (see [Logs](#logs)).

## Tech stack

- .NET 10 console app on the .NET Generic Host, with every setting checked at start-up
- The Azure DevOps REST API through `HttpClient`, with `Microsoft.Extensions.Http.Resilience` for retries
- Azure Storage Queues (`Azure.Storage.Queues`), signed in with a managed identity through `Azure.Identity`, or Azurite locally
- Serilog, writing text in Development and one compact JSON object per line everywhere else
- NUnit, with coverlet enforcing 80% line coverage
- Docker: a two-stage image on the .NET 10 runtime, running as a non-root user
- Azure Pipelines, Azure Container Apps Jobs, Azure Container Registry and Key Vault

## Project structure

```text
Enqueuer/
|-- Enqueuer.sln
|-- Dockerfile                 Two-stage image: build with the SDK, run on the runtime
|-- azure-pipelines.yml        Build and test, push the image, deploy the job
|-- deploy/                    Deploy-EnqueuerJob.ps1, which creates or updates the job
|-- scripts/                   test-container.ps1, the end-to-end container checks
|-- docs/
|   |-- adr/                   Decision records for this repository
|   |-- design/                One design per Issue
|   `-- contracts/             The scan request example both apps test against
|-- src/Enqueuer/
|   |-- AzureDevOps/           Lists the repositories through the REST API
|   |-- Repositories/          Chooses which to queue, and why the rest are skipped
|   |-- Queue/                 The scan request, and sending it to the queue
|   |-- Configuration/         Settings, checked when the app starts
|   |-- Logging/               Text or JSON log lines
|   |-- EnqueueOrchestrator.cs One run, from listing to the summary
|   `-- Program.cs             Host, start-up checks and exit codes
`-- tests/Enqueuer.Tests/      NUnit tests, with fakes for Azure DevOps and the queue
```

## Build and test

Needs the .NET 10 SDK, at the version `global.json` sets.

```
dotnet build Enqueuer.sln
dotnet test Enqueuer.sln
```

The tests need no network, no PAT and no Azurite: fakes stand in for Azure DevOps and the queue. `dotnet test` fails if line coverage of the `Enqueuer` project drops below 80%. The pipeline runs the same tests after every merge into `develop`; nothing runs them on a pull request, so run them before completing one.

## Run locally

The enqueuer lists the repositories in Azure DevOps, so it needs a network connection and a personal access token (PAT) with **Code: Read**, the same one the scanner uses. It puts the scan requests on `scan-nightly` in Azurite, the local storage emulator.

1. Save the PAT as a user environment variable, never in an appsettings file, then open a new terminal so it sees it:

   ```
   setx Enqueuer__AzureDevOps__Pat "<your PAT>"
   ```

2. Start Azurite in a terminal of its own:

   ```
   npm install -g azurite
   azurite --location c:\azurite_data
   ```

3. Create the queue, and the scanner's poison queue, once. The enqueuer never creates queues: in Azure it may only add messages.

   ```powershell
   "scan-nightly", "scan-nightly-poison" | ForEach-Object { az storage queue create --name $_ --connection-string "UseDevelopmentStorage=true" --only-show-errors --output none }
   ```

4. Run it. It lists the repositories, queues the requests and exits:

   ```
   dotnet run --project src/Enqueuer
   ```

`dotnet run` uses the `Development` settings in `appsettings.Development.json`, which name the organisation `BlacklightInternalsMo`. To list your own, set `Enqueuer__AzureDevOps__OrganizationUrl`.

### Follow a request into the scanner

Run the enqueuer, then RepoScanner's scanner from its own folder (set up as in its [Quick start](https://github.com/messat/RepoScanner#quick-start) and [Scan from the queue locally](https://github.com/messat/RepoScanner#scan-from-the-queue-locally)), both writing JSON to a file:

```
dotnet run --project src/Enqueuer -- --Enqueuer:Logging:Format Json | Tee-Object -FilePath $env:TEMP\enqueuer.log
```

```
dotnet run --project src/RepoScanner.Scanner -- --Scanner:Logging:Format Json | Tee-Object -FilePath $env:TEMP\scanner.log
```

Then take a correlation ID from one of the enqueuer's `Queued` lines and find it in both logs. The enqueuer's `Queued` line comes first, then every one of the scanner's lines for that scan:

```powershell
Get-Content $env:TEMP\enqueuer.log, $env:TEMP\scanner.log | Where-Object { $_.StartsWith('{') } | ForEach-Object { $_ | ConvertFrom-Json } | Where-Object CorrelationId -eq '<id>' | Select-Object '@t', SourceContext, '@m'
```

## Run in a container

The image is what Azure runs: built with the .NET 10 SDK, then shipped on the .NET 10 runtime with no SDK and no git, as the non-root user `app`, writing JSON log lines ([containerisation design](docs/design/2026-10-10-containerisation.md)). It needs Docker Desktop with Linux containers.

1. Copy `.env.example` to `.env`, which git ignores, and fill in Azurite's well-known account key and the PAT. One `NAME=value` per line, with no quotes, saved as UTF-8. `.env.example` already names Azurite as `host.docker.internal:10001`, because `UseDevelopmentStorage=true` would point at the container itself.
2. Build and run it:

   ```
   docker build -t enqueuer:v1 .
   docker run --rm --env-file .env enqueuer:v1
   ```

`scripts/test-container.ps1` checks the image, its settings and a real run end to end, and exits 0 when every check passes. It needs Docker Desktop, Azurite, the Azure CLI, a complete `.env` and an empty `scan-nightly`.

## Deployment

In Azure the enqueuer runs as `job-enqueuer-dev`, an Azure Container Apps job on a schedule, in the `code-reposcanner-dev` environment. It was first deployed on 2026-10-19 (Issue 6). After every merge into `develop`, `azure-pipelines.yml` runs three stages on Microsoft-hosted Linux agents:

1. **Build and test:** build, and `dotnet test` with the coverage gate.
2. **Image:** build the Dockerfile and push the image to the `enqreposcannerdev` container registry, tagged with the build ID, never `latest`.
3. **Deploy:** `deploy/Deploy-EnqueuerJob.ps1` checks the image is in the registry, then creates the job or updates it and puts every setting back, so only the pipeline changes it.

The pipeline signs in to Azure through a service connection that uses Workload Identity Federation, so Azure DevOps holds no secret. To roll back, re-run the Deploy stage of the run that built the earlier image.

| Job setting | Value |
|---|---|
| Schedule | `0 2 * * *`: 02:00 UTC every night |
| Timeout | 600 seconds |
| Retries | 1 |
| CPU and memory | 0.25 CPU, 0.5 GiB |
| Identity | The user-assigned managed identity `id-scanner`, shared with the scanner. It pulls the image, reads the PAT and adds messages to `scan-nightly` |
| Queue | `Enqueuer__Queue__ServiceUri`, with the managed identity, not a connection string |
| PAT | A Key Vault secret reference to `azure-devops-pat`, never in the pipeline or the image |

On 2026-12-10 Azure listed the job's last 20 runs, one a night from 2026-11-21, all `Succeeded`, on image `enqueuer:7`.

## Logs

The enqueuer logs one line per skipped repository with its reason, one `Queued` line per scan request with its correlation ID, and one summary line at the end. A completed run's summary says `Completed` and ends `0 not sent`. A failed run's summary is a warning ending with the error, followed by one `FTL` line. For example, a run against a misspelt queue name on 2026-10-10:

```
[17:25:57 WRN] Enqueuer.EnqueueOrchestrator: Enqueue run Failed in 330 ms: 5 listed in https://dev.azure.com/BlacklightInternalsMo, 5 to queue, 0 skipped {"Disabled": 0, "InMaintenance": 0, "Empty": 0}, 0 sent to scan-missing-zz9q1, 5 not sent. Error: The queue scan-missing-zz9q1 does not exist. Create it, or correct Enqueuer:Queue:Name.
[17:25:57 FTL] Enqueuer.Program: Queue missing, enqueuer stopped: The queue scan-missing-zz9q1 does not exist. Create it, or correct Enqueuer:Queue:Name.
```

That is Development's text. Everywhere else each line is one JSON object, with the correlation ID and every count as a property of its own, so a search can filter on it (ENQ-ADR-002). The PAT is never logged.

### Searching in Log Analytics

Container Apps keeps each line in the `Log` column of `ContainerAppConsoleLogs` as text, so a search first unpacks it with `parse_json`. Each search here was run against the dev workspace on 2026-12-10.

One request, from the enqueuer to the end of its scan, with the ID from a `Queued` line:

```kusto
ContainerAppConsoleLogs
| extend e = parse_json(Log)
| where tostring(e.CorrelationId) == "<id>"
| project Time = todatetime(e["@t"]), Source = tostring(e.SourceContext), Message = tostring(e["@m"])
| order by Time asc
```

Nights that failed or queued nothing, in the last week. A run that completed but sent nothing logs no warning, so this search is the way to find it:

```kusto
ContainerAppConsoleLogs
| where TimeGenerated > ago(7d)
| extend e = parse_json(Log)
| where isnotempty(tostring(e.EnqueueRunStatus))
| where tostring(e.EnqueueRunStatus) != "Completed" or toint(e.SentCount) == 0
| project TimeGenerated, Status = tostring(e.EnqueueRunStatus), Listed = toint(e.ListedCount), Sent = toint(e.SentCount), Error = tostring(e.ErrorMessage)
```

A rejected PAT. The scanner logs the same first words, so RepoScanner's [rejected-PAT search](https://github.com/messat/RepoScanner#alerts) finds both apps:

```kusto
ContainerAppConsoleLogs
| extend e = parse_json(Log)
| where tostring(e["@l"]) == "Fatal" and tostring(e["@m"]) startswith "Azure DevOps refused the token"
| project TimeGenerated, ContainerGroupName, Message = tostring(e["@m"])
```

These searches have found a real outage. From 2026-11-11 to 2026-11-15 Azure DevOps refused the job's PAT, and every night's run failed within seconds. A new PAT went into Key Vault on 2026-11-15, and every night since has completed.

## Configuration

Settings are read from appsettings files, then environment variables, then the command line. They are checked when the app starts, so a missing or wrong setting stops it with one line and exit code 2. As environment variables, `:` becomes `__`, for example `Enqueuer__Queue__Name`.

| Setting | Required | Development value | Notes |
|---|---|---|---|
| `Enqueuer:Queue:Name` | Yes | `scan-nightly` | 3 to 63 lowercase letters, numbers and hyphens |
| `Enqueuer:Queue:ConnectionString` | One of these two | `UseDevelopmentStorage=true` | Local only (Azurite) |
| `Enqueuer:Queue:ServiceUri` | One of these two | | Azure only, with the job's managed identity. Such as `https://<account>.queue.core.windows.net` |
| `Enqueuer:AzureDevOps:OrganizationUrl` | Yes | `https://dev.azure.com/BlacklightInternalsMo` | The organisation to list, the same one the scanner clones from |
| `Enqueuer:AzureDevOps:Pat` | Yes | | Locally the user environment variable `Enqueuer__AzureDevOps__Pat`; in Azure a Key Vault secret reference. Never in an appsettings file |
| `Enqueuer:Logging:Format` | No | (not set) | `Text` or `Json`. Not set: text in Development, JSON everywhere else (ENQ-ADR-002) |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Every listed repository was queued, or there was nothing to queue |
| 1 | Azure DevOps refused the PAT, Azure DevOps or the queue could not be reached, a send failed, or something else went wrong |
| 2 | A setting is missing or invalid, so the enqueuer did not start, or the queue is missing |

A run that fails once it has started logs its summary as a warning, then one `FTL` line giving the reason. A run stopped by the start-up settings check logs only one `FTL` line, starting `Invalid configuration`.

## Known limitations

- The PAT acts as the person who created it: a repository they cannot see is not listed, and nothing says so unless no repository at all is listed.
- One organisation per enqueuer deployment, as for the scanner.
- After a failed send, the requests already sent stay on the queue, and a re-run sends every repository again. Some repositories may then be scanned twice, which is harmless: the scanner matches findings by fingerprint rather than adding them again.
- Nothing runs the tests on a pull request: the pipeline runs only after a merge into `develop`, as the build validation policy its comments describe was never added in Azure DevOps.
- There is one environment, dev (`job-enqueuer-dev`), and no production job.
- The PAT has an expiry date, and once it passes the job fails every night, as from 2026-11-11 to 2026-11-15. A renewed PAT goes into Key Vault as a new version of `azure-devops-pat`, and into `.env` if you run the container.
