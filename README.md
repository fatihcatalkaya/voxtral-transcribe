# Voxtral-Transcribe

This project produces transcripts of audio files using the
[Mistral Voxtral v2](https://mistral.ai/news/voxtral-transcribe-2) model. To use
this script, create a `.env` file with an Mistral API key:

```env
MISTRAL_API_KEY=ABC123
```

## Installation

```sh
uv venv
source .venv/bin/activate
uv sync
```

## Usage

```sh
python main.py <path to audio> <path to transcript>
```
