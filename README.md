# AI Therapist

A multimodal emotion recognition system, built as a university team project in spring 2025. It reads emotion from a person's face, voice and words, then a language model answers out loud.

## Parts

| Folder | What it does |
|---|---|
| `src/facial/` | Facial emotion recognition. An EfficientFace-based model trained in PyTorch on RAF-DB, with 85.72% accuracy on the test set. Includes training (`main.py`), temperature calibration, error analysis, tests on still images and real-time detection from a webcam with OpenCV (`realtime_emotion.py`). |
| `src/voice/` | Voice emotion model. Audio features from YAMNet and librosa, trained with Keras (`train_neural_v2.py`), plus live inference (`live_neural_v2.py`). |
| `src/fuzion/` | The app that joins the parts: speech-to-text with Whisper, text features with BERT, the voice model, a language model for the reply and text-to-speech for the answer. |

## Who built what

Jason Nguyen ([@Blvckjs96](https://github.com/Blvckjs96), commits as `jason3896`) built the image and video part in `src/facial/`. The voice model and the fusion app are the work of the other team members; see the [contributors](https://github.com/Blvckjs96/AI_Therapist/graphs/contributors).

## Running the facial part

Setup steps for Windows are in [`src/facial/README.txt`](src/facial/README.txt). In short:

1. Put the RAF-DB dataset in `src/facial/RAF-DB/DATASET/`.
2. Run `setup.bat` to install the packages and download the face detection models.
3. Run `run_all.bat` and pick an option: train, calibrate, error analysis, test on images or real-time detection.

Trained checkpoints are in `src/facial/checkpoint/`.

## Running the fusion app

`src/fuzion/fuzion.py` needs your own accounts for its cloud services. Set `ELEVENLABS_API_KEY` in the environment before starting it, and sign in to Google Cloud for Vertex AI.

## Presentation

The final presentation is in [`AIFinalPresentation.pdf`](AIFinalPresentation.pdf).
