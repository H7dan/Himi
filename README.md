# Himi — handbook for immigrants in Poland

Himi is an offline-first Android app (built with .NET MAUI) that helps immigrants in Poland find practical information: handbook articles, first-step checklists, emergency contacts and news. An optional local AI server adds a chat assistant and translation.

## Features

| Area | What it does |
|------|--------------|
| **Handbook** | Articles grouped by category, bundled in the app (works offline) |
| **Localization** | UI and content in Ukrainian (`ua`), Polish (`pl`) and Russian (`ru`), switchable in the app |
| **First steps** | Checklists; progress is saved on the device |
| **Contacts** | Emergency and useful contacts |
| **News** | Loads news from gov.pl sources and caches it for offline reading |
| **AI assistant** | Chat, questions about an article, and news translation through the local AI server |
| **Stub mode** | Toggle on the home screen: AI features return placeholder answers, so the app can be tried without the server |

## Tech stack

- **App:** .NET 10 MAUI, C#, XAML, MVVM, Markdig (Markdown rendering), AngleSharp (news parsing)
- **AI server (`ai-server/`):** Python, FastAPI, Ollama with the `qwen2.5:7b` model, Docker Compose
- **Storage:** content bundled with the app; news cache, chat history and checklist progress stored on the device

## Run the app on an Android emulator

Requirements: .NET 10 SDK, MAUI workload (`dotnet workload install maui`), Android SDK with an emulator (AVD), JDK.

```powershell
# 1) Start an emulator (use a name from `emulator -list-avds`)
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -avd Medium_Phone_API_36.0

# 2) Build, install and launch the app
cd HimiMaui
dotnet build -t:Run -f net10.0-android
```

The handbook, checklists and contacts work without the AI server. News needs internet access the first time.
Step-by-step guide with troubleshooting: [docs/getting-started/android.md](docs/getting-started/android.md).

## Run the AI server (optional)

Requires Docker.

```powershell
cd ai-server
docker compose up --build -d
docker exec -it ai-server-ollama-1 ollama pull qwen2.5:7b   # first time only
curl http://localhost:8000/health
```

The Android emulator reaches the server at `http://10.0.2.2:8000`. More details: [ai-server/README.md](ai-server/README.md).

## Tests and checks

- There are no automated unit tests yet.
- `tools/validate_content.ps1` checks handbook content (`index.json` and Markdown files). GitHub Actions runs it on every push and pull request to `main`:

  ```powershell
  powershell -ExecutionPolicy Bypass -File .\tools\validate_content.ps1
  ```

- Manual checklist before a release: [docs/testing/smoke-test.md](docs/testing/smoke-test.md).

## Project structure

| Path | Purpose |
|------|---------|
| [`HimiMaui/`](HimiMaui/) | .NET MAUI app: `Pages/` (screens), `ViewModels/`, `Services/`, `Models/` |
| [`HimiMaui/Content/`](HimiMaui/Content/) | Handbook content: `index.json` and Markdown articles |
| [`ai-server/`](ai-server/) | FastAPI orchestrator and Ollama (chat, article Q&A, translation) |
| [`docs/`](docs/README.md) | Architecture, setup guides, testing |
| [`tools/`](tools/) | Content validation script |
