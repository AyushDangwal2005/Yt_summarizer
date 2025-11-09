# YouTube Video Summarizer

## Overview

This is a Python-based application that processes YouTube videos by extracting audio and transcribing it to text using OpenAI's Whisper API. The application handles various YouTube URL formats, downloads audio content, and converts it to text transcription. A text summarization feature is planned for future implementation.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Application Structure

**Single-Module Design**
- The application uses a class-based architecture (`YouTubeVideoSummarizer`) contained in a single `main.py` file
- This monolithic approach keeps all functionality centralized and easy to understand for a small-scale utility application
- Rationale: For a focused tool with limited scope, this simplifies deployment and maintenance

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
- Integrates with OpenAI's Whisper API for speech-to-text conversion
- Uses the official OpenAI Python client library for API communication
- Requires valid OpenAI API key for operation

**3. Configuration Management**
- Uses environment variables for sensitive configuration (API keys)
- Implements `python-dotenv` for local development environment setup
- Pattern: Separates configuration from code for security and flexibility

### Data Flow

1. User provides YouTube URL or video ID via command-line argument
2. Application extracts/validates the video ID using regex patterns
3. Audio is downloaded from YouTube and saved locally
4. Audio file is sent to OpenAI Whisper API for transcription
5. Transcription text is returned to the user

### Security Architecture

**API Key Management**
- OpenAI API key stored in `.env` file (excluded from version control via `.env.example` pattern)
- Key validation occurs at initialization to fail fast if misconfigured
- Rationale: Prevents accidental exposure of credentials while maintaining ease of local development

### File System Design

**Local Storage Strategy**
- Creates `audio_files/` directory for temporary audio storage
- Uses Python's `pathlib.Path` for cross-platform file path handling
- Directory created automatically if it doesn't exist

## External Dependencies

### Third-Party Services

**OpenAI Whisper API**
- Purpose: Audio-to-text transcription service
- Authentication: API key-based
- Integration point: OpenAI Python client library
- Required setup: API key from https://platform.openai.com/api-keys

### Python Libraries

**yt-dlp**
- Purpose: YouTube video/audio downloading
- Why chosen: Industry-standard tool for YouTube content extraction, actively maintained fork of youtube-dl
- Alternative considered: youtube-dl (less actively maintained)

**openai**
- Purpose: Official client for OpenAI API services
- Provides: Whisper API access for transcription

**python-dotenv**
- Purpose: Environment variable management for local development
- Pattern: Enables .env file loading for configuration

**ffmpeg**
- Purpose: Audio format conversion and processing
- Role: Used by yt-dlp for audio extraction from video containers
- Note: System-level dependency, not a Python package

### Future Dependencies

Text summarization feature (planned) will likely require:
- Additional OpenAI API calls (GPT models for summarization)
- Potential need for text chunking if transcriptions exceed token limits