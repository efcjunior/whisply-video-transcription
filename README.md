# Whisply Installation and Audio/Video Transcription Tutorial

This tutorial explains how to install `whisply` on Linux and how to transcribe audio and video files into `.txt` and `.json` outputs.

The recommended workflow is:

1. Install `whisply` in a local Python virtual environment.
2. Convert the audio or video file to `.wav` using `ffmpeg`, when needed.
3. Run `whisply` on the `.wav` file.
4. Use the generated `.txt` and `.json` transcription files.

## 1. Install System Requirements

`whisply` requires Python and `ffmpeg`.

```bash
sudo apt update
sudo apt install -y ffmpeg python3 python3-venv python3-pip
```

Check if `ffmpeg` is available:

```bash
ffmpeg -version
```

Check if Python is available:

```bash
python3 --version
```

## 2. Create a Local Whisply Installation

Create an application folder:

```bash
mkdir -p ~/Applications/whisply
cd ~/Applications/whisply
```

Create a Python virtual environment:

```bash
python3 -m venv venv
```

Activate the environment:

```bash
source ~/Applications/whisply/venv/bin/activate
```

Upgrade `pip`:

```bash
python -m pip install --upgrade pip
```

Install `whisply`:

```bash
pip install whisply
```

Optional, if you want to use the browser app:

```bash
pip install "whisply[app]"
```

Check if the installation worked:

```bash
python -m whisply.cli --help
```

## 3. Create a Shortcut Command

This step creates a global `whisply` command that automatically activates the virtual environment.

Create the local bin folder:

```bash
mkdir -p ~/.local/bin
```

Create the wrapper script:

```bash
nano ~/.local/bin/whisply
```

Add this content:

```bash
#!/usr/bin/env bash
set -euo pipefail

source "$HOME/Applications/whisply/venv/bin/activate"
exec python -m whisply.cli "$@"
```

Make it executable:

```bash
chmod +x ~/.local/bin/whisply
```

Add `~/.local/bin` to your shell `PATH`.

For `zsh`:

```bash
nano ~/.zshrc
```

For `bash`:

```bash
nano ~/.bashrc
```

Add this line:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Reload your shell configuration.

For `zsh`:

```bash
source ~/.zshrc
```

For `bash`:

```bash
source ~/.bashrc
```

Test the command:

```bash
whisply --help
```

## 4. Convert an Audio or Video File to WAV

Some audio and video formats may not be accepted directly by `whisply`. A reliable approach is to first convert the file to `.wav`.

Generic command for video files:

```bash
ffmpeg -y \
  -i "/path/to/input-video.webm" \
  -vn \
  -acodec pcm_s16le \
  -ar 16000 \
  -ac 1 \
  "/path/to/output-audio.wav"
```

Video example:

```bash
ffmpeg -y \
  -i "$HOME/Videos/meeting.webm" \
  -vn \
  -acodec pcm_s16le \
  -ar 16000 \
  -ac 1 \
  "$HOME/Videos/meeting.wav"
```

Generic command for audio files:

```bash
ffmpeg -y \
  -i "/path/to/input-audio.m4a" \
  -acodec pcm_s16le \
  -ar 16000 \
  -ac 1 \
  "/path/to/output-audio.wav"
```

Audio example:

```bash
ffmpeg -y \
  -i "$HOME/Audios/interview.m4a" \
  -acodec pcm_s16le \
  -ar 16000 \
  -ac 1 \
  "$HOME/Audios/interview.wav"
```

What these options mean:

- `-y`: overwrite the output file if it already exists.
- `-i`: input file.
- `-vn`: ignore the video stream and extract audio only. Use it for video inputs.
- `-acodec pcm_s16le`: create a standard WAV audio file.
- `-ar 16000`: set the audio sample rate to 16 kHz.
- `-ac 1`: convert audio to mono.

If your audio file is already supported by `whisply`, such as `.wav` or `.mp3`, you can skip the conversion step and transcribe it directly.

## 5. Transcribe WAV to TXT and JSON

Run `whisply` using the generated `.wav` file:

```bash
whisply run \
  -f "/path/to/output-audio.wav" \
  -o "/path/to/transcriptions" \
  -m medium
```

Example:

```bash
mkdir -p "$HOME/Transcriptions"

whisply run \
  -f "$HOME/Videos/meeting.wav" \
  -o "$HOME/Transcriptions" \
  -m medium
```

The `medium` model is a good default choice when you want a balance between quality and stability.

If your machine has limited memory, use a smaller model:

```bash
whisply run \
  -f "$HOME/Videos/meeting.wav" \
  -o "$HOME/Transcriptions" \
  -m small
```

You can also transcribe a supported audio file directly:

```bash
whisply run \
  -f "$HOME/Audios/interview.mp3" \
  -o "$HOME/Transcriptions" \
  -m medium
```

## 6. Expected Output

`whisply` creates a folder inside the output directory.

Example:

```text
~/Transcriptions/meeting/
```

Inside that folder, you should get files like:

```text
meeting_en.txt
meeting.json
```

For Portuguese audio, the `.txt` file may look like:

```text
meeting_pt.txt
```

The `.txt` file contains the readable transcription.

The `.json` file contains structured transcription data.

## 7. Full Video Example

```bash
mkdir -p "$HOME/Transcriptions"

ffmpeg -y \
  -i "$HOME/Videos/meeting.webm" \
  -vn \
  -acodec pcm_s16le \
  -ar 16000 \
  -ac 1 \
  "$HOME/Videos/meeting.wav"

whisply run \
  -f "$HOME/Videos/meeting.wav" \
  -o "$HOME/Transcriptions" \
  -m medium
```

## 8. Full Audio Example

```bash
mkdir -p "$HOME/Transcriptions"

ffmpeg -y \
  -i "$HOME/Audios/interview.m4a" \
  -acodec pcm_s16le \
  -ar 16000 \
  -ac 1 \
  "$HOME/Audios/interview.wav"

whisply run \
  -f "$HOME/Audios/interview.wav" \
  -o "$HOME/Transcriptions" \
  -m medium
```

## 9. Optional: Start the Browser App

If you installed the app extra:

```bash
whisply app
```

Then open the local URL shown in the terminal.

It usually looks like:

```text
http://127.0.0.1:7860
```

## 10. Useful Troubleshooting

If the command `whisply` is not found, reload your shell configuration:

```bash
source ~/.zshrc
```

or:

```bash
source ~/.bashrc
```

Check if the wrapper exists:

```bash
ls -l ~/.local/bin/whisply
```

Check if `~/.local/bin` is in your `PATH`:

```bash
echo "$PATH"
```

If transcription fails because of memory issues, use a smaller model:

```bash
whisply run \
  -f "$HOME/Videos/meeting.wav" \
  -o "$HOME/Transcriptions" \
  -m small
```

If you want to force CPU processing:

```bash
whisply run \
  -f "$HOME/Videos/meeting.wav" \
  -o "$HOME/Transcriptions" \
  -m medium \
  -d cpu
```

## 11. References

- Whisply GitHub: <https://github.com/tsmdt/whisply>
- Whisply PyPI: <https://pypi.org/project/whisply/>

## 12. How to Ask an AI Assistant to Run This Tutorial

If you want an AI coding assistant to help you install `whisply` and transcribe an audio or video file, you can ask it to follow this tutorial step by step.

You can also download or clone this repository:

```bash
git clone https://github.com/efcjunior/whisply-video-transcription.git
cd whisply-video-transcription
```

The tutorial is available in the `README.md` file.

### Prompt 1: Ask the AI to Read the Tutorial

Use this when you want the AI assistant to inspect the repository and understand the instructions before doing anything:

```text
Please follow the README.md tutorial from this repository:
https://github.com/efcjunior/whisply-video-transcription.git

Read the tutorial and explain the installation and transcription workflow before running commands.
```

### Prompt 2: Ask the AI to Install Whisply Only

Use this when you only want the AI assistant to prepare the environment:

```text
Please follow the README.md tutorial from this repository:
https://github.com/efcjunior/whisply-video-transcription.git

Install whisply in a local Python virtual environment and create the whisply shortcut command.

Do not transcribe any video yet.
```

### Prompt 3: Ask the AI to Convert a Video to WAV Only

Use this when `whisply` is already installed and you only need to prepare the audio file:

```text
Using the whisply-video-transcription README.md tutorial, convert this video to WAV using ffmpeg:
/path/to/my/video.webm

Save the WAV file next to the original video.
```

### Prompt 4: Ask the AI to Convert an Audio File to WAV Only

Use this when `whisply` is already installed, and you only need to prepare an audio file:

```text
Using the whisply-video-transcription README.md tutorial, convert this audio file to WAV using ffmpeg:
/path/to/my/audio.m4a

Save the WAV file next to the original audio file.
```

### Prompt 5: Ask the AI to Transcribe an Existing Audio File

Use this when you already have a `.wav`, `.mp3`, or another supported audio file and only want the transcription:

```text
Using the whisply-video-transcription README.md tutorial, transcribe this audio file:
/path/to/my/audio.wav

Save the TXT and JSON outputs in:
/path/to/transcriptions

Use the medium model first. If there is a memory error, retry with the small model.
```

### Prompt 6: Ask the AI to Run the Full Video Workflow

Use this when you want the AI assistant to do everything in one pass:

```text
Please follow the README.md tutorial from this repository:
https://github.com/efcjunior/whisply-video-transcription.git

Install whisply if needed, convert my video to WAV using ffmpeg, and transcribe it to TXT and JSON.

My video file is located at:
/path/to/my/video.webm

Save the output files in:
/path/to/transcriptions

Use the medium model first. If there is a memory error, retry with the small model.
```

### Prompt 7: Ask the AI to Run the Full Audio Workflow

Use this when you want the AI assistant to prepare and transcribe an audio file in one pass:

```text
Please follow the README.md tutorial from this repository:
https://github.com/efcjunior/whisply-video-transcription.git

Install whisply if needed, convert my audio file to WAV using ffmpeg if needed, and transcribe it to TXT and JSON.

My audio file is located at:
/path/to/my/audio.m4a

Save the output files in:
/path/to/transcriptions

Use the medium model first. If there is a memory error, retry with the small model.
```

### Prompt 8: Ask the AI to Troubleshoot an Error

Use this when a command failed, and you want the AI assistant to diagnose the problem:

```text
I tried to follow the whisply-video-transcription README.md tutorial, but I got this error:

<paste the error message here>

Please diagnose the issue and suggest the safest fix.
```

Before running commands, the AI assistant should:

- Check if `ffmpeg` is installed.
- Check if Python and `venv` are available.
- Create or reuse a local `whisply` virtual environment.
- Convert the input audio or video file to `.wav` when needed.
- Run `whisply` on the generated `.wav` file.
- Confirm where the `.txt` and `.json` files were saved.
