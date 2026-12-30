# Ai-auto-captions

Auto Captions – AI Subtitle Studio

Auto Captions is a browser-based subtitle creation and video captioning tool designed to generate, edit, synchronize, and export subtitles for video content.

The application uses the browser's Web Speech API to recognize spoken English while a video plays. Users can review and edit automatically generated captions, adjust their timestamps, export subtitles in SRT format, or produce a video with captions burned directly into the footage.

Features

- Video Upload: Import video files in supported browser formats, including MP4, WebM, and MOV.
- Automatic Speech Recognition: Generate captions using the Web Speech API.
- Real-Time Transcription: Capture spoken words while the video plays.
- Caption Editing: Edit generated subtitle text directly.
- Timestamp Editing: Adjust the start and end times of individual captions.
- Manual Caption Creation: Add subtitle lines manually.
- Caption Deletion: Remove unwanted subtitle entries.
- Video Preview: Watch footage with synchronized caption overlays.
- Interactive Timeline: Navigate through the video using the playback scrubber.
- Waveform Visualization: View a visual progress indicator during playback.
- Active Caption Highlighting: Identify the transcript line currently displayed in the video.
- SRT Export: Download subtitles in the standard ".srt" format.
- Burned-In Captions: Export a WebM video with subtitles permanently embedded.
- Progress Indicator: Monitor the burned-in video export process.
- Responsive Interface: Designed for desktop and mobile browser environments.

Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JavaScript)
- Bootstrap 5.3.3
- Web Speech API
- HTML5 Video API
- HTML5 Canvas API
- MediaRecorder API
- MediaStream API
- Google Fonts:
  - Bebas Neue
  - Inter
  - JetBrains Mono

Getting Started

1. Download or Clone the Project

Clone the repository:

git clone YOUR_REPOSITORY_URL

Alternatively, download the project files directly.

2. Open the Application

Locate the main HTML file and open it in a modern web browser.

For the best experience, use the latest desktop version of Google Chrome or Microsoft Edge.

Note: An internet connection is required to load Bootstrap and Google Fonts from their CDNs.

Some browser features, particularly speech recognition and media recording, may require a secure context such as HTTPS or localhost.

How to Use

Step 1: Upload a Video

- Click the video upload area.
- Select a video file from your device.
- Wait for the video to load in the preview stage.

Step 2: Generate Captions

- Click Generate Captions.
- The application starts speech recognition.
- Play the video with its audio audible to the device microphone.
- Recognized speech is automatically added to the transcript panel.

Step 3: Review and Edit

- Review the generated subtitle lines.
- Edit incorrect words or sentences.
- Adjust the start and end timestamps.
- Add new caption lines manually if necessary.
- Delete unwanted captions.

Step 4: Preview Captions

Play or scrub through the video to see captions displayed at their corresponding timestamps.

Step 5: Export Subtitles

Click Download .SRT to download the subtitle file.

The exported file can be used with compatible video players and editing applications.

Step 6: Export Captioned Video

Click Burn & Export Video to render the video with subtitles permanently embedded.

The resulting video is exported in WebM format.

Keep the browser tab open until rendering is complete.

Supported Export Formats

Export| Format
Subtitle file| SRT
Captioned video| WebM

Browser Compatibility

Browser| Expected support
Google Chrome (desktop)| Recommended
Microsoft Edge (desktop)| Recommended
Firefox| Limited; speech recognition may be unavailable
Safari| Limited; speech recognition support varies
Mobile browsers| Limited; API availability varies

The Web Speech API is not supported consistently across all browsers.

How Speech Recognition Works

The application uses the browser's built-in Web Speech API to recognize spoken English.

The recognition configuration includes:

- Language: English (United States).
- Continuous recognition: Enabled.
- Interim results: Enabled.

Recognized final speech results are converted into caption entries with approximate video timestamps.

Important: The application listens through the device microphone while the video plays. It does not directly extract or analyze the video's audio track for transcription. Consequently, transcription accuracy depends on microphone quality, speaker volume, background noise, and browser speech recognition support.

Project Structure

Auto-Captions/
│
├── index.html       # Main application and functionality
└── README.md        # Project documentation

Privacy

The application does not require user registration or an account.

Video files are loaded locally in the browser using object URLs.

However, the Web Speech API may rely on browser-provider speech recognition services, meaning recognized audio may be processed externally depending on the browser implementation.

Users should review their browser's privacy settings before transcribing sensitive recordings.

Known Limitations

- Speech recognition is primarily configured for English (United States).
- Speech recognition accuracy depends on audio and microphone conditions.
- Automatically generated timestamps are approximate.
- Browser support for speech recognition varies.
- Burned-in video export depends on MediaRecorder and captureStream support.
- Burned-in exports use WebM rather than MP4.
- The video must remain loaded and the browser tab open during export.
- Advanced subtitle styling and multiple language tracks are not currently supported.

Author

Lona Matshingana

Republic of South Africa

License

This project is available for personal and educational use. Contact the author for permission regarding commercial redistribution or other licensing arrangements.

---

Auto Captions – AI-powered subtitle creation, editing, and video captioning in your browser.
