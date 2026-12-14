# Epos AI Agent

<p align="center">
  <img src="docs/assets/epos-agent-header.png" alt="Epos AI Agent — European Plate Observing System" width="100%">
</p>

## Installation

With Git installed, open a terminal in the folder where you want to keep the agent. Clone the repository and enter the checkout.

```text
git clone https://github.com/EPOS-ERIC/epos-ai-agent.git
cd epos-ai-agent
```

### Windows

On Windows 10 or 11, run the installer from the checkout in Windows PowerShell 5.1 or PowerShell 7.

```powershell
.\install.ps1
```

If PowerShell says script execution is disabled, use the command below to run the installer in a separate session with a temporary execution policy. Organization-managed Group Policy still applies. [PowerShell execution policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

The installer requires Node.js **22.19.0 or newer**, `npm.cmd`, and Python **3.11 or newer**. It uses `winget` to install or upgrade Node.js and install Python when needed. If `winget` is unavailable, install Microsoft App Installer or install Node.js with npm and Python yourself, then rerun the installer. [Microsoft WinGet setup](https://learn.microsoft.com/en-us/windows/package-manager/winget/#install-winget)

### macOS and Linux

Run the Bash installer from the checkout.

```bash
bash ./install.sh
```

The installer requires Node.js **22.19.0 or newer**, npm, and Python **3.11 or newer**. On macOS, it asks before using Homebrew to install missing prerequisites. On Linux, it uses `apt-get`, `dnf`, or `pacman`. If your distribution's packages are older, put compatible versions on your `PATH` before rerunning the installer. Creating the global launcher may prompt for your computer password.

Open a new terminal and run `epos-agent`.

## Sign in and choose a model

Inside `epos-agent`, run `/login` and select your AI provider. Pi shows the sign-in methods available for that provider. After signing in, use `/model` to choose a model that supports tool calling. Press `Ctrl+S` in the model picker to save it as the startup default.

**Browser or device sign-in.** Pi opens a browser or gives you a code to authorize access through your provider account. A supported subscription can cover usage if your provider allows it.

**API key.** Create a key in your provider's developer console and paste it into Pi when prompted. The provider applies that API account's billing, credits, and usage limits. Pi saves credentials entered through `/login` locally in `config/pi-agent/auth.json`. You can also supply keys through provider environment variables or the installation's `config/profile.env`. [Provider configuration template](config/profile.env.example)

### Local models

Start Ollama or the LM Studio local API server. Copy the model template to `config/pi-agent/models.json`, or merge the desired provider into the existing file. Set the exact model ID reported by the server's `/v1/models` endpoint and configure the context and output limits to match your local server. Then open `/model` and select a model that supports tool calling. Model inference runs locally. Catalogue searches and scientific data downloads still contact the relevant services. [Local model template](config/models.json.example)

## Updates

On Windows and macOS, the launcher checks the latest published stable GitHub release at interactive startup and asks before installing a newer version. Use the commands below to see what is installed, check for an update, or apply it. You can browse version tags and download assets for a specific version from GitHub. [Releases](https://github.com/EPOS-ERIC/epos-ai-agent/releases)

```text
epos-agent --version
epos-agent update --check
epos-agent update
```

Close other agent sessions before updating. Release updates preserve your configuration, credentials, sessions, and workspace. On Windows and macOS, continue using the release updater for the installed checkout.

### Recovery and uninstall

If an interrupted update blocks startup, close any running installers, updaters, and agent sessions before running `epos-agent recover-update`. If the launcher itself is unavailable, run `node tools/updater/update.cjs recover .` from the installation folder.

**`epos-agent uninstall` permanently deletes the entire installation folder**, including studies, downloaded data, sessions, credentials, configuration, and any Git checkout in that folder. Back up files you want to keep outside the installation folder and close all agent sessions before confirming.

## What Epos AI Agent is

Epos AI Agent is a terminal assistant for discovering solid-Earth datasets and services through the European Plate Observing System (EPOS), acquiring data, and building a study you can rerun. It uses the Pi coding-agent harness for model connections, authentication, sessions, and tool calling. An EPOS extension coordinates the study, loads the tools needed at each step, and connects to the bundled Model Context Protocol (MCP) services. [Pi coding-agent harness](https://github.com/earendil-works/pi)

## How a study runs

**Discover sources.** The agent starts with your scientific question and asks for essential details such as the study area or time range when they are missing. It searches the EPOS Platform catalogue through the EPOS MCP and reads the selected distributions' metadata to identify available formats, parameters, and operations. [EPOS MCP](services/mcp-epos/README.md)

**Plan and acquire data.** The `epos-execute` skill prepares requests to EPOS distributions using their declared parameters and formats. For earthquake event searches and event details, the `epos-fdsn-earthquakes` skill uses the FDSN event MCP, which starts on demand. The agent shows the planned sources and parameters and requests one approval before running the batch. It then reports what was downloaded and flags partial results, unavailable sources, and requests that returned no data. [EPOS execution skill](skills/epos-execute/SKILL.md) · [FDSN earthquake skill](skills/epos-fdsn-earthquakes/SKILL.md) · [FDSN event MCP](services/mcp-fdsnws-event/README.md)

**Inspect and visualize.** Once usable data are saved, the `epos-plot` skill guides local inspection of formats, fields, and spatial or temporal coverage, then suggests plots that fit the data and the question. The bundled Python tools generate the selected figures. Static geographic maps default to satellite imagery and fall back to a coordinate grid if the imagery is unavailable. [Plotting skill](skills/epos-plot/SKILL.md) · [Visualization tools](tools/visualization/README.md)

**Deliver and verify.** The standard workflow runs the reusable Python analysis, creates a Jupyter notebook, and executes the notebook on a copy of the study bundle to check that it reproduces the analysis in the current Python environment. Each study lives in `workspace/<study>-<timestamp>/` under the installation folder and contains the downloaded data, figures, analysis code, notebook, and provenance describing the sources, acquisition outcomes, and file hashes.

## License and attribution

See the [FDSN event service license](services/mcp-fdsnws-event/LICENSE) and its [service documentation](services/mcp-fdsnws-event/README.md).
