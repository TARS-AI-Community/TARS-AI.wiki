# XTTS2 Installation Instructions

## XTTS with Voice Cloning

### Prerequisites
Before installing XTTS2, ensure you have the following:

- **Miniconda** installed.
- **(Windows only)** Visual C++ Build Tools installed.
- **WAV files** with voice clips to clone from (~10 seconds per file).  
  - File requirements: **PCM, Mono, 22050Hz, 16-bit** (convert via Audacity).
- **Folder setup**: Create a folder with `speakers` and `output` subdirectories. Place WAV files in the `speakers` folder.

**Example folder structure:**
```
C:\xtts
  ├── speakers
  │    ├── TARS.wav
  ├── output
```

---

## Installation

A user named **daswer123** has developed an API server for running XTTSv2 locally, allowing API-based interaction.

These instructions use **Miniconda**, but you can adapt them for **venv**. Open the **Anaconda Prompt** and follow these steps:

---

## Getting the Server Up and Running

### 1. Navigate to Your XTTS Folder  
Move into the directory created in the prerequisites.

```sh
cd C:\xtts
```

### 2. Create a New Conda Environment  
Create a new environment called `xtts`.

```sh
conda create -n xtts
```

### 3. Activate the Environment  

```sh
conda activate xtts
```

### 4. Install Python 3.10  
When prompted, confirm with `y`.

```sh
conda install python=3.10
```

### 5. Install the XTTS Server and Dependencies  

```sh
pip install xtts-api-server pydub
```

### 6. Install PyTorch  
This step may take some time. If you **do not** need GPU acceleration, remove the `--index-url` part.

```sh
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

### 7. Start the XTTS Server  
The default host and port will be **http://localhost:8020/**.

```sh
python -m xtts_api_server
```

On the **first startup**, the model (~2GB) will be downloaded automatically.

---

## Updating the XTTS Server

To update to the latest version:

```sh
conda activate xtts
pip install xtts-api-server --upgrade
```

---

## Enabling XTTS Streaming in SillyTavern

Enable the **"Streaming" XTTS extension** setting inside **SillyTavern**.

---

## Troubleshooting

### Choppy Audio?
- Try **increasing the "chunk size"** setting.
- Example: **A chunk size of 200 on an RTX 3090** can produce uninterrupted audio at the cost of **slightly increased latency**.

### Best Performance Tip:
- Host the **TTS API** on your **PC over the local network**.
- Don’t forget to specify the **host and port** when doing so.

---

This guide ensures a clean and easy-to-read format for GitHub Wiki pages. Let me know if you need further refinements!