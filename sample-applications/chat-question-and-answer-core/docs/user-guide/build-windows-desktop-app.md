# How to Build and Install the Windows Desktop App

This guide describes how the Chat Q&A Core sample application was packaged as a **native Windows desktop application** with an installer, and what was changed in the backend to make that possible. It builds on the native run described in [How to Run Natively on Windows](./run-natively-on-windows.md) and reuses the approach of the Smart Classroom Windows desktop app from [education-ai-suite](https://github.com/open-edge-platform/education-ai-suite).

The result is `ChatQnACore-<version>-setup.exe`: a per-user installer that puts an Electron app on the machine. The app shows the unmodified Chat Q&A Core web UI in its own window and supervises the Python backend as a child process; nothing opens in a browser.

The steps below were executed and verified on the following setup:

| Item | Value |
|---|---|
| OS | Windows 11 (x64) |
| CPU / GPU | Intel® Core™ Ultra X7 368H, Intel® Arc™ B390 (integrated), 64 GB RAM |
| Node.js / npm (build machine) | 26.15.1 / 11.21.3 |
| `uv` (build machine) | 0.14.0 |
| Electron / electron-builder | 43.10.1 / 26.18.0 |
| Python found on the target machine | 3.12.10, per-user install |
| Installer size | 110 MB |

> [!NOTE]
>
> - This is a developer workflow, not a supported deployment path. The supported deployment is `docker compose` on Ubuntu as described in [Get Started](./get-started.md).
> - Only the OpenVINO™ toolkit framework is wired up in the desktop app. The Ollama framework is not available through it.
> - The build is unsigned. Windows SmartScreen will warn when the installer is run.

## Design

### What is reused from Smart Classroom

The Smart Classroom Windows app (`smart-classroom/Windows/ui/electron/` in education-ai-suite) solves the same problem: a React UI in an Electron window, a Python backend started from bundled source, an NSIS installer, and a first-run step that builds the Python environment on the user's machine. The following were taken over, reduced to the single backend this application has:

| Smart Classroom piece | Used here as |
|---|---|
| `server.cjs` (Express static + proxy server) | [server.cjs](../../desktop/electron/server.cjs), serving `ui/dist` and proxying `/api/*` to the backend |
| `services/paths.cjs` (bundled vs. packaged home, `%LOCALAPPDATA%` data folder) | [paths.cjs](../../desktop/electron/services/paths.cjs) |
| `services/setup-runner.cjs` (Python discovery, winget install, venv, pip) | [setup.cjs](../../desktop/electron/services/setup.cjs), without the wizard UI, drivers and feature catalogue |
| `services/win-proc.cjs` (`taskkill /T`, port helpers) | [win-proc.cjs](../../desktop/electron/services/win-proc.cjs) |
| `services/process-manager.cjs` (spawn, health poll, kill) | [backend.cjs](../../desktop/electron/services/backend.cjs), for one process |
| `electron-builder.yml`, `build/installer.nsh` | [electron-builder.yml](../../desktop/electron-builder.yml), [installer.nsh](../../desktop/build/installer.nsh) (per-user NSIS, "delete user data?" page on uninstall) |

Not reused: the setup wizard pages, configuration schema, feature catalogue, multi-service registry and log store, all of which are specific to Smart Classroom.

### What is not changed

- **`ui/` is untouched.** The desktop build runs the normal `vite build` with `VITE_BACKEND_URL=/api`, so every request goes to the app's own loopback origin and is proxied to the backend. The backend port is chosen at run time and never baked into the bundle.
- **The backend runs from source.** The installer ships `app/`, `model_config/`, `pyproject.toml` and `uv.lock`. The Python environment is created on the user's machine (see [First run](#first-run)).

### Layout

```
desktop/
├── package.json             electron, electron-builder, express, http-proxy-middleware
├── electron-builder.yml     NSIS target; bundles ui/dist and the backend source as resources
├── build/
│   ├── installer.nsh        uninstall page: keep or delete %LOCALAPPDATA%\ChatQnACore
│   ├── icon.ico, icon.png   application icon
│   └── requirements.txt     generated from uv.lock at build time (git-ignored)
├── scripts/
│   ├── export-requirements.cjs   uv export --group openvino → build/requirements.txt
│   └── build-ui.cjs              vite build in ../ui with VITE_BACKEND_URL=/api
└── electron/
    ├── main.cjs             window, splash → setup → backend → UI, quit handling
    ├── preload.cjs          IPC bridge for the splash page only
    ├── splash.html          progress page (phases, live log, Retry / Open logs)
    ├── server.cjs           static ui/dist + /api proxy
    └── services/
        ├── paths.cjs        all locations (install folder vs. checkout, data folder)
        ├── setup.cjs        Python / winget / venv / pip / default config
        ├── backend.cjs      uvicorn child process and /health polling
        └── win-proc.cjs     process helpers
```

### Where things are stored

| | Location |
|---|---|
| Installed app | `%LOCALAPPDATA%\Programs\chatqna-core-desktop\` with `resources\ui` and `resources\backend` |
| Python environment | `%LOCALAPPDATA%\ChatQnACore\venv\` |
| Models (Hugging Face snapshots and OpenVINO™ IR) | `%LOCALAPPDATA%\ChatQnACore\model_cache\` |
| Uploaded documents, FAISS index | `%LOCALAPPDATA%\ChatQnACore\documents\`, `...\index\` |
| Model configuration | `%LOCALAPPDATA%\ChatQnACore\model_config\default_model.yaml` (a `config.yaml` next to it takes precedence) |
| Logs | `%LOCALAPPDATA%\ChatQnACore\logs\setup.log`, `backend.log` |

Upgrades replace only the install folder. The uninstaller asks whether to delete the data folder.

## Backend changes

Four changes were made in `app/` so that the backend can be relocated and behaves correctly on Windows. The defaults are unchanged, so the Docker deployment is not affected.

| File | Change |
|---|---|
| [config.py](../../app/config.py) | The `/tmp` locations can be overridden with environment variables: `CHATQNA_MODEL_CACHE_DIR`, `CHATQNA_DOCUMENTS_DIR`, `CHATQNA_DEFAULT_MODEL_CONFIG`, `CHATQNA_MODEL_CONFIG_PATH`. The desktop app sets them to the data folder above. |
| [chain.py](../../app/chain.py) | Document names are taken with `os.path.basename` instead of `split("/")[-1]`. On Windows the old code returned full paths from `GET /documents`, showed them in the UI's **Manage Context** table, and made delete-by-name fail. |
| [document.py](../../app/document.py) | `TextLoader` reads UTF-8 with encoding auto-detection as a fallback instead of the system code page. |
| [openvino_backend.py](../../app/openvino_backend.py) | The conversion step passes the same `cache_dir` as the download step to `from_pretrained`, so the model weights are no longer downloaded a second time into `~/.cache/huggingface`. This also applies to the Docker deployment. |

The existing unit tests were run on Windows: 36 of 38 pass. The two failures (`test_success_upload_and_create_embedding`, `test_upload_document_without_text_returns_clean_detail`) fail identically on the unmodified code because they keep a `NamedTemporaryFile` open while the server deletes it, which Windows does not allow.

## Building the installer

### Prerequisites on the build machine

- Node.js 20 or later
- [uv](https://github.com/astral-sh/uv), to export `uv.lock` as a requirements file
- The UI dependencies (`npm ci` in `ui/`; `build-ui.cjs` runs it when `ui/node_modules` is missing)
- Network access to npm, GitHub (Electron and NSIS downloads) and the UI build; set `HTTPS_PROXY` behind a corporate proxy

### Steps

```powershell
cd sample-applications\chat-question-and-answer-core\desktop
npm install
npm run dist
```

`npm run dist` performs:

1. `scripts/export-requirements.cjs`: `uv export --no-dev --group openvino --no-emit-project --no-hashes` → `build/requirements.txt` (109 pins, including `torch==2.13.0+cpu`).
2. `scripts/build-ui.cjs`: `npm run build` in `ui/` with `VITE_BACKEND_URL=/api`.
3. `electron-builder --win nsis` → `release\ChatQnACore-0.1.0-setup.exe`.

> [!NOTE]
>
> - Recent npm versions do not run package install scripts by default. If `node_modules\electron\dist\electron.exe` is missing after `npm install`, run `node node_modules\electron\install.js` once.
> - electron-builder requires an application icon of at least 256×256 pixels; the UI's `favicon.ico` is 32×32, so `build/icon.ico` is a separate file.

Other scripts: `npm start` (prepare assets and run unpackaged from the checkout), `npm run start:quick` (run unpackaged without rebuilding), `npm run pack` (unpacked app in `release\win-unpacked`, no installer).

## Installing

Run `ChatQnACore-<version>-setup.exe`. It installs for the current user without administrator rights and creates Start menu and desktop shortcuts. `/S` installs silently.

Uninstall from **Settings → Apps**. The uninstaller shows an extra page offering to delete `%LOCALAPPDATA%\ChatQnACore` (roughly 20 GB with the default models); leave it unchecked to keep the environment and models for a later installation.

## First run

The app opens a progress window and works through these phases; each line of output is shown in the window and written to `setup.log`.

1. **Python.** Looks for Python 3.12 or 3.11 through `py -0p`, `PATH` (ignoring the Microsoft Store stub) and `%LOCALAPPDATA%\Programs\Python`. If nothing suitable is found, runs `winget install -e --id Python.Python.3.12 --scope user`. On the test machine a per-user Python 3.12.10 already existed, so the winget step was not needed.
2. **Environment.** Creates `%LOCALAPPDATA%\ChatQnACore\venv` with that interpreter (recreated if it no longer runs).
3. **Dependencies.** `pip install -r requirements.txt --extra-index-url https://download.pytorch.org/whl/cpu`, about 1.5 GB. Skipped on later starts while the SHA-256 of the requirements file matches the last successful install and an import probe (`uvicorn, fastapi, openvino, openvino_genai, optimum.intel, langchain_huggingface, faiss`) succeeds. Took about 3.5 minutes on the test machine.
4. **Configuration.** Copies `model_config/sample/openvino_template.yaml` to the data folder if no configuration exists there.
5. **Backend and models.** Starts `python -m uvicorn app.server:app` on a free loopback port with the `CHATQNA_*` variables, `INDEX_DIR`, `HF_HOME` and `HF_HUB_DISABLE_SYMLINKS_WARNING=1` set, and polls `/health`. On the first start the backend downloads and converts the three models (about 8 GB), which takes 10–20 minutes depending on bandwidth; the backend's log lines stream into the window.

When `/health` answers, the window navigates to the UI. Later starts take 15–30 seconds. If a phase fails, the window shows the error and a hint, with **Retry**, **Open log folder** and **Quit** buttons.

The app inherits `HTTP_PROXY`/`HTTPS_PROXY` from the user's environment for pip and the Hugging Face downloads.

## Verification

What was checked on the test machine:

- **Unpackaged run** (`npm start` from the checkout): fresh venv and pip install, backend started, UI loaded in the window. Through the `/api` proxy: `/health` 200, a UTF-8 `.txt` with non-ASCII characters ingested, `GET /documents` returned the bare file name, delete-by-name returned 204, a RAG question was answered correctly.
- **Installer**: silent install to `%LOCALAPPDATA%\Programs\chatqna-core-desktop`, entry in **Apps & Features**. The installed app detected the packaged layout (`resources\backend`), reused the existing environment and models, and was ready in 26 seconds.
- **Shutdown**: closing the window terminated the backend process; no Python or Electron processes remained.

## Running from a checkout

`npm start` in `desktop/` runs the app against `app/` and `ui/dist` of the checkout but uses the same data folder as the installed app, so the environment and models are shared. `CHATQNA_USERDATA` selects a different data folder; `CHATQNA_HOME` points the app at another backend checkout.

## Known limitations

1. **Windows x64 only.** The Electron and Python parts are portable, but the installer, the Python discovery and the winget step are Windows-specific.
2. **Network required on first run** for pip and the model download; nothing is bundled beyond the source.
3. **Unsigned build.** Add `win.signtoolOptions` to `electron-builder.yml` when a signing service is available.
4. **Configuration changes need a restart.** The backend reads `default_model.yaml` only at start-up.
5. **The winget install path was not exercised** on the test machine because a suitable Python already existed. It runs the same command Smart Classroom uses.
