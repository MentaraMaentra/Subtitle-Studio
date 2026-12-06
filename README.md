# Subtitle Studio

Subtitle Studio is a Windows desktop application for transcribing audio, identifying speakers, editing subtitle cues, and exporting SubRip (`.srt`) files. The UI follows the dark, orange-accented Maentra Media Downloader visual style found in the workspace.

## First run

1. Install Python 3.10 or later and FFmpeg (both `ffmpeg` and `ffprobe` on `PATH`).
2. Open a terminal in this folder and run `python -m pip install -c constraints.txt -r requirements.txt`.
3. Run `python main.py`. The first transcription downloads the WhisperX `large-v3` and language alignment models from Hugging Face; allow several GB of disk space and an internet connection. Later runs use the cached models offline.
4. Choose an audio file, select language/device and subtitle options, then choose **Generate Subtitles**.
5. Rename speakers or edit cue text/timing in the preview, then export an SRT.

The **Install AI Components** button installs WhisperX into the active Python environment from source runs. Use it instead of the pip command in step 2 if you already launched the app. A packaged build already contains WhisperX; its model download remains a first-run operation.

## Capabilities and notes

- Supports MP3, WAV, M4A, FLAC, AAC, OGG, WMA, and OPUS when FFmpeg can decode them.
- WhisperX performs speech recognition, word alignment, and optional Pyannote diarization. To identify speakers, use **Set up token** to accept the gated Pyannote segmentation and speaker-diarization model terms and save a Hugging Face Read token. Subtitle Studio protects the token with Windows DPAPI. The first diarization run downloads the Pyannote models. You can rename detected speakers in the preview; exported entries use `Name: dialogue` formatting.
- The Windows installer includes CUDA 12.8-enabled PyTorch. `Auto` selects CUDA when compatible NVIDIA drivers and hardware are available, otherwise CPU. The PyTorch CUDA runtime is bundled; users still need a compatible NVIDIA driver. CPU transcription is slower.
- The subtitle formatter runs locally and deterministically. Punctuation/sentence boundaries, pauses, speaker changes, readable line length and duration guide splits. Its language heuristics are general-purpose rather than a full syntactic parser, so review and edit the preview for production deliverables.
- Audio recognition and model downloads are background work. Cancellation is checked between pipeline stages; a model inference already in progress may take time to finish before cancellation takes effect.

## Tests

From this directory run `python -m unittest discover -s tests -v`. Tests do not download AI models.

## Build a Windows executable

On Windows, install Python 3.10 and Inno Setup 6, then run `build_windows.bat`. It builds the app with PyInstaller and creates the single-file `SubtitleStudio-Installer.exe` in this folder. The installer includes PyTorch with CUDA 12.8 and FFmpeg. Expect roughly 2.3 GB for the installer and about 5.5 GB installed; Whisper speech and alignment models download on first use.

Application preferences and logs belong under `%APPDATA%\Subtitle Studio`. Model files are managed in the standard Hugging Face cache.
