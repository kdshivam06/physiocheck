# PhysioCheck

PhysioCheck is a local webcam prototype for exercise feedback. It uses OpenCV to capture frames, MediaPipe Pose to estimate landmarks, and joint-angle and visibility rules to evaluate repetitions. The exercise is selected manually.

## Supported exercises

| Key | Exercise |
| --- | --- |
| `1` | Bicep curl |
| `2` | Squat |
| `3` | Lateral arm raise |

Press lowercase `l` or `r` to select a side and `q` to quit. Exercise and side changes reset the counter. The app draws pose and form feedback and uses a background pyttsx3 worker for spoken cues.

## Run locally

Use a webcam, a desktop session, and a Python 3.11 environment on a supported MediaPipe platform. The requirements file includes a MediaPipe release that exposes the legacy `mediapipe.solutions.pose` API.

```sh
python -m pip install -r requirements.txt
python -c "import mediapipe as mp; print(mp.solutions.pose.Pose)"
python physio.py
```

The setup command above checks for a compatible MediaPipe API. Voice playback also requires a working system speech driver.

## Evaluation

A repetition counts when the selected exercise's state machine completes and its form checks pass. This is a rule-based prototype. Performance and counting accuracy depend on framing, camera angle, lighting, and hardware. Clinical use and clinical accuracy have not been validated.

Record pose-processing frame times and compare counts with manually labeled, consented clips before publishing FPS or counting accuracy. Report the clip count, resolution, hardware, and per-exercise errors alongside results.
