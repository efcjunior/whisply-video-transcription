# Whisply Installation and Video Transcription Tutorial

This tutorial explains how to install `whisply` on Linux and how to transcribe video files into `.txt` and `.json` outputs.

The recommended workflow is:

1. Install `whisply` in a local Python virtual environment.
2. Convert the video file to `.wav` using `ffmpeg`.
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

## 4. Convert a Video File to WAV

Some video formats may not be accepted directly by `whisply`. A reliable approach is to first convert the video to `.wav`.

Generic command:

```bash
ffmpeg -y \
  -i "/path/to/input-video.webm" \
  -vn \
  -acodec pcm_s16le \
  -ar 16000 \
  -ac 1 \
  "/path/to/output-audio.wav"
```

Example:

```bash
ffmpeg -y \
  -i "$HOME/Videos/meeting.webm" \
  -vn \
  -acodec pcm_s16le \
  -ar 16000 \
  -ac 1 \
  "$HOME/Videos/meeting.wav"
```

What these options mean:

- `-y`: overwrite the output file if it already exists.
- `-i`: input file.
- `-vn`: ignore the video stream and extract audio only.
- `-acodec pcm_s16le`: create a standard WAV audio file.
- `-ar 16000`: set the audio sample rate to 16 kHz.
- `-ac 1`: convert audio to mono.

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

## 7. Full Example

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

## 8. Optional: Start the Browser App

If you installed the app extra:

```bash
whisply app
```

Then open the local URL shown in the terminal.

It usually looks like:

```text
http://127.0.0.1:7860
```

## 9. Useful Troubleshooting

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

## 10. References

- Whisply GitHub: <https://github.com/tsmdt/whisply>
- Whisply PyPI: <https://pypi.org/project/whisply/>
