# RobRun‑Screenshot‑Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-1d4ed8?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0f766e?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0369a1?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-65a30d?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0d9488?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

**RobRun‑Screenshot‑Manager** is a lightweight, cross‑platform utility that automates the capture, organization, and archival of screenshots taken during software testing, gameplay recording, or any scenario where visual documentation is required. Built with a focus on reliability and simplicity, the tool integrates seamlessly with existing CI/CD pipelines, game engines, and productivity workflows, allowing teams to capture screenshots with a single command, tag them automatically, and store them in a structured directory hierarchy.

The project is maintained by the RobRun team, who are committed to delivering a product that is both developer‑friendly and production‑ready. Whether you are a QA engineer, a game developer, or a technical writer, RobRun‑Screenshot‑Manager gives you fine‑grained control over screenshot metadata, naming conventions, and storage strategies.

---

## Overview

In modern development workflows, screenshots serve as indispensable artifacts: they capture bugs, illustrate UI changes, and provide evidence for regression tests. However, manual screenshot capture can be error‑prone, inconsistent, and difficult to trace. RobRun‑Screenshot‑Manager solves these problems by:

- **Automating capture**: Trigger screenshots via command line, hotkeys, or API calls.
- **Consistent naming**: Generate filenames that embed timestamp, environment, and custom tags.
- **Structured storage**: Create nested directories based on date, project, or build identifiers.
- **Metadata enrichment**: Attach JSON sidecar files containing additional context (e.g., screen resolution, OS, test case ID).
- **Batch processing**: Convert raw image formats to PNG or WebP, resize or compress on the fly.
- **Integration hooks**: Emit events or push artifacts to CI servers, cloud storage, or issue trackers.

The tool is written in Python 3.10+ and relies on minimal external dependencies, ensuring that it can be added to any environment without complex setup. The source code is modular, well‑documented, and fully unit‑tested, making it easy to extend or adapt for niche use cases.

---

## Key Features

- **Cross‑Platform Compatibility**
 Works on Windows, macOS, and Linux with native screenshot APIs and fallback mechanisms.

- **Customizable Hotkeys**
 Define global shortcuts that trigger screenshots regardless of the active window.

- **Flexible Naming Schemes**
 Use templated strings (`{project}_{case}_{timestamp}.png`) to enforce naming conventions across teams.

- **Automated Directory Hierarchy**
 Create a hierarchy such as `./screenshots/{project}/{YYYY}/{MM}/{DD}/` automatically.

- **Metadata Sidecar Files**
 Generate accompanying `.json` files that include resolution, OS details, test case ID, and optional custom fields.

- **Image Conversion & Compression**
 Convert from BMP, PNG, or other formats to WebP or PNG with adjustable quality settings.

- **Batch Operations**
 Resize, crop, or watermark multiple screenshots in a single command.

- **CI/CD Integration**
 Emit a JSON manifest that CI pipelines can consume to archive artifacts or attach them to build reports.

- **Extensible Plugin System**
 Add custom actions (e.g., upload to S3, Slack notification) by implementing a simple plugin interface.

- **Robust Logging & Error Reporting**
 Detailed logs with configurable verbosity, plus optional email alerts for failures.

---

## Configuration

The tool can be configured via a `config.yaml` file located in the same directory as the executable, or via environment variables for CI environments. Below is the default configuration skeleton:

```yaml
# config.yaml
project_name: "MyAwesomeApp"
default_tags:
 - "QA"
 - "UI"
directory_structure: "project/YYYY/MM/DD"
file_naming:
 template: "{project}_{tag}_{case}_{timestamp}.png"
 timestamp_format: "%Y%m%d_%H%M%S"
capture:
 hotkey: "Ctrl+Alt+S"
 resolution: "auto" # Options: auto, custom
 custom_resolution:
    width: 1920
    height: 1080
metadata:
 include_os: true
 include_resolution: true
 custom_fields:
    - "build_number"
    - "branch_name"
compression:
 format: "png" # Options: png, webp
 quality: 90
logging:
 level: "INFO"
 log_file: "./logs/robrun.log"
```

### Configuration Parameters

| Section | Parameter | Type | Description | Default |
|---------|-----------|------|-------------|---------|
| `project_name` | `string` | Name of the project for tagging | `None` (must be set) |
| `default_tags` | `list[string]` | Tags applied to all screenshots | `[]` |
| `directory_structure` | `string` | Path template for storage | `project/YYYY/MM/DD` |
| `file_naming.template` | `string` | Filename template using placeholders | `{project}_{case}_{timestamp}.png` |
| `file_naming.timestamp_format` | `string` | Python datetime format | `%Y%m%d_%H%M%S` |
| `capture.hotkey` | `string` | Global hotkey for manual capture | `Ctrl+Alt+S` |
| `capture.resolution` | `string` | `auto` or `custom` | `auto` |
| `capture.custom_resolution.width` | `int` | Width in pixels | `1920` |
| `capture.custom_resolution.height` | `int` | Height in pixels | `1080` |
| `metadata.include_os` | `bool` | Include OS info in sidecar | `true` |
| `metadata.include_resolution` | `bool` | Include screen resolution | `true` |
| `metadata.custom_fields` | `list[string]` | Additional keys to pull from env | `[]` |
| `compression.format` | `string` | Target image format | `png` |
| `compression.quality` | `int` | Quality for lossy formats (1–100) | `90` |
| `logging.level` | `string` | Logging verbosity | `INFO` |
| `logging.log_file` | `string` | Path to log file | `./logs/robrun.log` |

Placeholders supported in the filename template:

- `{project}` – Project name
- `{case}` – Optional test case or feature identifier
- `{tag}` – First tag from `default_tags`
- `{timestamp}` – Formatted timestamp
- `{uuid}` – Random UUID segment for uniqueness

The configuration file is parsed once at startup. If any required values are missing, the application will exit with a clear error message.

---

## Usage Steps

Below are detailed instructions for typical use cases. Adjust the commands based on your operating system and workflow.

### 1. Installation

```bash
# Clone the repository
git clone https://github.com/RobRun/RobRun-Screenshot-Manager.git
cd RobRun-Screenshot-Manager

# Create a virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Prepare Configuration

Create `config.yaml` in the project root or set environment variables:

```bash
export ROBRUN_PROJECT_NAME="DemoApp"
export ROBRUN_DEFAULT_TAGS="UI,Regression"
```

The CLI will automatically pick up these environment variables if `config.yaml` is missing or incomplete.

### 3. Launch the Service

```bash
# Start the screenshot manager daemon
python -m robrun_manager
```

You will see a console output similar to:

```
[INFO] RobRun Screenshot Manager v1.3.2 starting
[INFO] Listening for hotkey: Ctrl+Alt+S
[INFO] Screenshots will be stored in ./screenshots/DemoApp/
```

The service runs in the background, waiting for the hotkey or API triggers.

### 4. Capture a Screenshot Manually

Press the configured hotkey (`Ctrl+Alt+S` by default). The screenshot will be saved to the target directory with a filename following the template.

### 5. Capture via Command Line

```bash
# Capture a screenshot and specify a case ID
python -m robrun_manager capture --case "login_flow"

# Capture with a custom tag
python -m robrun_manager capture --tag "Critical"
```

The command line interface accepts the following options:

| Option | Description |
|--------|-------------|
| `--case` | Identifier for the test case or feature |
| `--tag` | Override default tags for this capture |
| `--resolution` | Override resolution (`auto` or `custom`) |
| `--width` / `--height` | Custom resolution values (requires `--resolution custom`) |

### 6. Batch Processing

To resize all PNG files in a folder to 800x600 and compress them to WebP:

```bash
python -m robrun_manager batch \
    --source ./screenshots/DemoApp/2025/10/12 \
    --target ./screenshots/processed/ \
    --resize 800x600 \
    --format webp \
    --quality 80
```

The batch command preserves the directory structure under the target path.

### 7. Integrate with CI

Add the following step to your CI script (e.g., GitHub Actions, GitLab CI):

```yaml
- name: Capture Screenshots
 run: |
    python -m robrun_manager capture --case "login_flow" --tag "CI"
 env:
    ROBRUN_PROJECT_NAME: "DemoApp"
    ROBRUN_DEFAULT_TAGS: "CI,Regression"
```

After the job, you can archive the `screenshots` folder as an artifact, or upload it to a cloud bucket via a plugin.

---
