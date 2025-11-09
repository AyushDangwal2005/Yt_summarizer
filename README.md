# YouTube Video Summarizer

A Python application that extracts audio from YouTube videos and transcribes them to text using Google Gemini API.

## Features

- ✅ Extract YouTube video ID from various URL formats
- ✅ Download and extract audio from YouTube videos
- ✅ Convert audio to text using Google Gemini API
- 🔄 Text summarization (coming next)

## Installation

The required packages are already installed:
- `yt-dlp` - For downloading YouTube videos
- `google-genai` - For Gemini audio transcription API
- `python-dotenv` - For environment variable management
- `ffmpeg` - For audio processing

## Setup

1. Set up your Google Gemini API key:
   - Copy `.env.example` to `.env`
   - Add your Gemini API key to the `.env` file

2. Get a Gemini API key from https://aistudio.google.com/apikey

## Usage

Run the script with a YouTube URL or video ID:

```bash
python main.py <youtube_url_or_video_id>
```

### Examples:

```bash
# Using full YouTube URL
python main.py https://www.youtube.com/watch?v=dQw4w9WgXcQ

# Using short URL
python main.py https://youtu.be/dQw4w9WgXcQ

# Using just the video ID
python main.py dQw4w9WgXcQ
```

## How It Works

1. **Video ID Extraction**: Parses the YouTube URL to extract the unique video ID
2. **Audio Download**: Uses yt-dlp to download the video and extract audio as MP3
3. **Transcription**: Uploads the audio to Google Gemini and uses the multimodal AI to transcribe it
4. **Output**: Displays the transcribed text in the console

## Output

The transcribed text will be displayed in the console after processing. Audio files are saved in the `audio_files/` directory for future use.

## Next Steps

- Add text summarization using Gemini
- Save transcripts to files
- Add web interface
- Batch processing support
