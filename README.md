# F5-TTS with SRT Subtitle Export

This is a fork of [F5-TTS](https://github.com/SWivid/F5-TTS) with added SRT subtitle export functionality for the Gradio inference interface.

## New Features

✨ **SRT Subtitle Export** - Automatically generate SubRip (SRT) subtitle files alongside your audio output!

### What's Added

- **Basic TTS Interface**: Download SRT files with automatically timed subtitles based on your generated text
- **Multi-Style TTS Interface**: Get SRT files with segment-accurate timestamps for multi-speaker/multi-emotion generation
- **Google Colab Ready**: Perfect for Colab notebooks - download both audio and subtitles with one click

## Usage in Google Colab

```python
# Clone this repository
!git clone https://github.com/arunarun58/f5tts_srt_export.git
%cd f5tts_srt_export

# Install dependencies
!pip install -e .

# Run the Gradio interface
!python src/f5_tts/infer/infer_gradio.py --share
```

### Using the SRT Export

1. **Basic TTS Tab**:
   - Upload reference audio
   - Enter text to generate
   - Click "Synthesize"
   - Download both audio and SRT file

2. **Multi-Speech Tab**:
   - Set up speech types with reference audio
   - Enter text with markers (e.g., `{Happy} Hello!`)
   - Click "Generate Multi-Style Speech"
   - Download audio and SRT with accurate segment timestamps

## SRT File Format

The generated SRT files follow the standard SubRip format:

```
1
00:00:00,000 --> 00:00:03,500
Hello, this is a test.

2
00:00:03,500 --> 00:00:07,000
This is the second sentence.
```

## Changes from Original F5-TTS

- Added `generate_srt()` utility function for SRT file generation
- Added `format_timestamp()` for proper SRT timestamp formatting
- Modified Basic TTS interface to include SRT output
- Modified Multi-Style TTS interface with segment-based timestamps
- All changes are in `src/f5_tts/infer/infer_gradio.py`

## Credits

- Original F5-TTS: [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS)
- SRT Export Feature: Added for Google Colab usage

## License

Same as the original F5-TTS project.
