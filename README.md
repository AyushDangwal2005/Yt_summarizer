# YouTube Video Summarizer

A Python application that extracts audio from YouTube videos and transcribes them to text using Google Gemini API.

## Features

- ✅ Extract YouTube video ID from various URL formats
- ✅ Download and extract audio from YouTube videos
- ✅ Convert audio to text using Google Gemini API
- ✅ Automatic file cleanup after transcription
- 🔄 Text summarization (coming soon)

## Project Structure

```
.
├── src/
│   └── youtube_summarizer/
│       ├── __init__.py
│       ├── summarizer.py      # Main summarizer class
│       └── utils.py            # Utility functions
├── main.py                     # Application entry point
├── app.json                    # Application metadata
├── app.env                     # Environment variables template
├── .env.example                # Environment variables example
├── .gitignore                  # Git ignore rules
├── pyproject.toml              # Project dependencies
├── requirements.txt            # Pip requirements
└── README.md                   # This file
```

## Installation

### Prerequisites

- Python 3.11 or higher
- ffmpeg (for audio processing)

### Setup

1. Clone or download this project

2. Install dependencies:
```bash
pip install -r requirements.txt
```

Or using uv (recommended):
```bash
uv sync
```

3. Set up your Google Gemini API key:
   - Copy `app.env` to `.env`
   - Get your API key from https://aistudio.google.com/apikey
   - Add your API key to the `.env` file:
   ```
   GEMINI_API_KEY=your_actual_api_key_here
   ```

## Usage

Run the application with a YouTube URL or video ID:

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
5. **Cleanup**: Automatically removes uploaded files from Gemini storage

## Dependencies

- **yt-dlp**: YouTube video/audio downloading
- **google-genai**: Gemini audio transcription API
- **python-dotenv**: Environment variable management
- **ffmpeg**: Audio format conversion (system dependency)

## Configuration

Edit `app.json` to customize:
- Audio quality settings
- Output directory
- Model selection

## API Key

Get your free Gemini API key:
1. Visit https://aistudio.google.com/apikey
2. Sign in with your Google account
3. Create a new API key
4. Copy it to your `.env` file

## Output

- Transcribed text is displayed in the console
- Audio files are cached in the `audio_files/` directory for reuse

## Future Features

- Text summarization using Gemini
- Save transcripts to files (TXT, JSON, PDF)
- Web interface using Streamlit
- Batch processing for multiple videos
- Custom summary length and style options

## License

MIT License

## Support

For issues or questions, please check the project documentation or contact support.
