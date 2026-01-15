# Eye-Controlled Mouse

A computer vision application that allows you to control your mouse cursor with your eyes using facial landmarks detection. This project leverages Google's MediaPipe and OpenCV to track eye movements in real-time.

## Features

- 👁️ **Eye Tracking**: Real-time eye position detection using facial landmarks
- 🖱️ **Cursor Control**: Move your mouse pointer by looking at different parts of your screen
- 🖱️ **Click Detection**:
  - **Left Click**: Blink with your left eye
  - **Right Click**: Blink with your right eye
- 📹 **Live Visualization**: Visual feedback showing detected eye landmarks on your webcam feed

## How It Works

The application uses MediaPipe's Face Mesh to detect 468 facial landmarks. It specifically tracks:

- **Iris/pupil position** (landmarks 474-477) to control cursor movement
- **Left eye blink** (landmarks 145, 159) for left-clicking
- **Right eye blink** (landmarks 374, 386) for right-clicking

## Requirements

- Python 3.7+
- Webcam
- Windows/Mac/Linux

## Installation

1. Clone the repository:

```bash
git clone https://github.com/adwaitpuntambekar/eye-controlled-mouse.git
cd eye-controlled-mouse
```

2. Install required packages:

```bash
pip install opencv-python mediapipe pyautogui
```

## Usage

Run the application:

```bash
python main.py
```

A window titled "Eye Controlled Mouse" will open showing your webcam feed with eye landmarks highlighted.

### Controls

- **Move cursor**: Look at different positions on your screen
- **Left click**: Blink your left eye
- **Right click**: Blink your right eye
- **Exit**: Press `Q` or close the window

## Dependencies

- **OpenCV** (`opencv-python`): Computer vision library for video capture and display
- **MediaPipe** (`mediapipe`): Google's framework for building perception pipelines
- **PyAutoGUI** (`pyautogui`): Python library for controlling mouse and keyboard

## Performance Tips

- Ensure good lighting for better eye detection accuracy
- Keep your face centered and clearly visible in the camera
- Maintain a reasonable distance from your webcam (30-60 cm recommended)
- The application includes 1-second delays after clicks to prevent accidental multiple clicks

## Customization

You can adjust the sensitivity and behavior by modifying these parameters in `main.py`:

- **Blink sensitivity**: Modify the threshold values `0.02` (left eye) and `0.018` (right eye) on lines 39 and 48
- **Landmark indices**: Change the eye landmark indices to track different facial features
- **Click delay**: Adjust `pyautogui.sleep()` duration to change the delay between clicks

## Troubleshooting

**Eyes not being detected:**

- Ensure your webcam is working and properly positioned
- Check lighting conditions
- Try adjusting your face angle or distance from the camera

**Jerky cursor movement:**

- This is normal due to natural eye movement variations
- You can apply smoothing algorithms to cursor position for better experience

**Clicks not registering:**

- Adjust the blink sensitivity thresholds
- Ensure blinks are clear and distinct

## Future Enhancements

- [ ] Cursor smoothing for reduced jitter
- [ ] Calibration mode for personalized accuracy
- [ ] Adjustable sensitivity settings
- [ ] Eye gaze estimation for more precise control
- [ ] Double-click support
- [ ] Drag and drop functionality

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Feel free to submit issues and pull requests.

## Disclaimer

This project is intended for educational and accessibility purposes. Please use responsibly and ensure you're in a safe environment while using eye-tracking features that control your computer.

---

**Made with ❤️ for accessibility and innovation**
