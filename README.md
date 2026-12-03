# PromptToVideo - AI Story Video Maker

Write one line and get a story video made of scenes, images, subtitles, music and voice. It runs entirely in the browser, in one `index.html` file.

**Live demo:** https://prompttovideo-basharat.netlify.app

## Features

- Turns a prompt into 6 scenes (1 minute) or 30 scenes (5 minutes)
- Timeline with zoom, seeking, and voice and music tracks
- Scene editor: text, duration, photo upload, AI image, microphone recording
- AI images through Pollinations (free or with your own key) or a custom image URL. Roman Urdu prompts are translated to English first.
- Three built-in music moods generated with the Web Audio API, or your own audio file
- Urdu read-aloud in Microsoft Edge, which has Pakistani Urdu voices
- Video export in the browser, as MP4 where supported and WebM otherwise
- Projects are saved in the browser with IndexedDB
- Works on phone-sized screens, with a Roman Urdu interface

## Good to know

- The story text comes from a built-in template, not a language model.
- Videos are photos with slow zoom, crossfades and subtitles, not generated motion.
- Export records in real time, so a 5 minute video takes 5 minutes.
- The read-aloud voice plays in the preview only. Microphone recordings are included in the exported video.
- The free image service is slow and adds a watermark.
- An API key you enter is stored in your own browser (localStorage).

## Run it

Open `index.html` in Chrome or Edge. There is no build step. An internet connection is needed for the styles, fonts and images.

## Built with

HTML, JavaScript, Tailwind CSS (CDN), Canvas, Web Audio API, MediaRecorder, Web Speech API, IndexedDB

Scene photos: [Lorem Picsum](https://picsum.photos). AI images: [Pollinations](https://pollinations.ai). Translation: [MyMemory](https://mymemory.translated.net).
