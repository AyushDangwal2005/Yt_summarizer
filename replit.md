# YouTube Video Summarizer

## Overview

This is a Python-based application that processes YouTube videos by extracting audio and transcribing it to text using Google Gemini's multimodal API. The application handles various YouTube URL formats, downloads audio content, and converts it to text transcription. A text summarization feature is planned for future implementation.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Application Structure

**Modular Package Design**
- The application uses a structured package architecture organized in `src/youtube_summarizer/`
- Main components:
  - `summarizer.py`: Core `YouTubeVideoSummarizer` class
  - `utils.py`: Helper functions (video ID extraction)
  - `__init__.py`: Package initialization and exports
- Entry point: `main.py` in the root directory
- Rationale: Organized structure allows for easy testing, maintenance, and future expansion

### Core Components

**1. YouTube Video Processing**
- Uses `yt-dlp` library as the video download engine
- Supports multiple URL formats through regex pattern matching:
  - Standard YouTube URLs (`youtube.com/watch?v=`)
  - Short URLs (`youtu.be/`)
  - Embed URLs (`youtube.com/embed/`)
  - Direct video IDs (11-character alphanumeric strings)
- Audio files are stored in a dedicated `audio_files/` directory to keep the workspace organized

**2. Audio Transcription**
- Integrates with Google Gemini API for speech-to-text conversion using multimodal AI capabilities
- Uses the official Google GenAI Python client library for API communication
- Requires valid Gemini API key for operation

**3. Configuration Management**
- Uses environment variables for sensitive configuration (API keys)
- Implements `python-dotenv` for local development environment setup
- Pattern: Separates configuration from code for security and flexibility

### Data Flow

1. User provides YouTube URL or video ID via command-line argument
2. Application extracts/validates the video ID using regex patterns
3. Audio is downloaded from YouTube and saved locally
4. Audio file is uploaded to Google Gemini API
5. Gemini processes the audio using its multimodal capabilities and returns transcription
6. Transcription text is displayed to the user and uploaded file is cleaned up

### Security Architecture

**API Key Management**
- Gemini API key stored in `.env` file (excluded from version control via `.env.example` pattern)
- Key validation occurs at initialization to fail fast if misconfigured
- Rationale: Prevents accidental exposure of credentials while maintaining ease of local development

### File System Design

**Local Storage Strategy**
- Creates `audio_files/` directory for temporary audio storage
- Uses Python's `pathlib.Path` for cross-platform file path handling
- Directory created automatically if it doesn't exist

## External Dependencies

### Third-Party Services

**Google Gemini API**
- Purpose: Audio-to-text transcription service using multimodal AI
- Authentication: API key-based
- Integration point: Google GenAI Python client library
- Required setup: API key from https://aistudio.google.com/apikey

### Python Libraries

**yt-dlp**
- Purpose: YouTube video/audio downloading
- Why chosen: Industry-standard tool for YouTube content extraction, actively maintained fork of youtube-dl
- Alternative considered: youtube-dl (less actively maintained)

**google-genai**
- Purpose: Official client for Google Gemini API services
- Provides: Multimodal AI capabilities including audio transcription

**python-dotenv**
- Purpose: Environment variable management for local development
- Pattern: Enables .env file loading for configuration

**ffmpeg**
- Purpose: Audio format conversion and processing
- Role: Used by yt-dlp for audio extraction from video containers
- Note: System-level dependency, not a Python package

### Future Dependencies

Text summarization feature (planned) will likely require:
- Additional Gemini API calls (using the same multimodal model for summarization)
- Potential need for text chunking if transcriptions exceed token limits