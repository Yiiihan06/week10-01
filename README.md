# Gesture Music Controller

An interactive web application that allows users to control music generation using hand gestures through their webcam.

## Features

- **Genre Selection**: Choose from 6 music genres (EDM, Hip-Hop, Rock, Soul, Jazz, Classical)
- **Hand Tracking**: Uses MediaPipe Hands for real-time hand gesture recognition
- **Gesture Controls**:
  - Index finger pointing (3-second hold) to select genres
  - Pinch gesture (thumb + index finger) to play/control sound
- **Dynamic Sound Generation**: Web Audio API generates different waveforms based on selected genre
- **Visual Feedback**:
  - Hand skeleton visualization
  - Sound wave animation during playback
  - Loading ring for selection confirmation
  - Frequency display

## Usage

1. Open `index.html` in a modern web browser (Chrome/Edge recommended)
2. Click "Start Experience" and grant camera permissions
3. Use your index finger to point at a genre for 3 seconds to select it
4. Pinch your thumb and index finger together to play sound
5. Move your pinched hand up/down to change pitch/frequency

## Genre Settings

Each genre has unique audio characteristics:
- **EDM**: Sawtooth wave, 100-900 Hz
- **Hip-Hop**: Sine wave, 60-460 Hz
- **Rock**: Square wave, 80-680 Hz
- **Soul**: Sine wave, 120-620 Hz
- **Jazz**: Triangle wave, 150-850 Hz
- **Classical**: Sine wave, 200-1200 Hz

## Technologies

- MediaPipe Hands for gesture recognition
- Web Audio API for sound synthesis
- Canvas API for visualizations
- Pure vanilla JavaScript (no framework dependencies)