# Face / Feelings: Teachable Machine Test Project

A small browser-based experiment for training and testing an image classification model with [Google's Teachable Machine](https://teachablemachine.withgoogle.com/).

The project uses a webcam to classify facial expressions in real time. The page displays the model's confidence for every class with animated progress bars and highlights the expression with the highest confidence.

## Expression classes

The current model was trained to recognize these six classes:

- Happy face
- Sad
- Crying
- In love
- Angry
- Thinking

## Project structure

```text
.
|-- facial_expressions.html  # Webcam interface and prediction UI
|-- my_model/
|   |-- model.json            # TensorFlow.js model structure
|   |-- metadata.json         # Class labels and model metadata
|   `-- weights.bin           # Trained model weights
`-- README.md
```

## How the model was created

1. Open [Teachable Machine](https://teachablemachine.withgoogle.com/).
2. Create a new **Image Project**.
3. Add one class for each expression you want to recognize.
4. Capture or upload representative images for every class. Use varied lighting, backgrounds, angles, and people where possible.
5. Train the model and review its accuracy with images that were not used during training.
6. Export the model using **TensorFlow.js**.
7. Copy the exported model files into the `my_model` directory.
8. Keep the model labels in the same order as the classes used by the project.

## Run the demo

Because the page loads local model files and requests webcam access, serve the project through a local web server instead of opening the HTML file directly.

### Option 1: Python

From the project directory, run:

```bash
python -m http.server 5501
```

Then open:

```text
http://localhost:5501/facial_expressions.html
```

### Option 2: VS Code Live Server

1. Install the **Live Server** extension in VS Code.
2. Open `facial_expressions.html`.
3. Right-click the file and choose **Open with Live Server**.
4. Allow the browser to use the camera.

The workspace is already configured to use port `5501` for Live Server.

## How it works

The page loads the exported model and metadata from `./my_model/`. After camera access is granted, each webcam frame is passed to the model through the Teachable Machine image library.

Each prediction includes:

- `className`: the expression label
- `probability`: the model's confidence, represented as a value between `0` and `1`

The interface converts each probability into a percentage and updates the corresponding progress bar. The class with the highest probability is shown as the leading expression.

The TensorFlow.js and Teachable Machine libraries are loaded from jsDelivr in `facial_expressions.html`, so an internet connection is required when the page first loads.

## Notes and limitations

- This is an experiment for learning and demonstration, not a reliable emotion or mental-state assessment.
- Model results depend heavily on the images and conditions used during training.
- Camera access usually requires `localhost` or HTTPS.
- The model runs in the browser. Webcam frames are processed locally by the page and are not uploaded by this project.
- If you retrain the model with a different number of classes, the page will create the new number of confidence rows automatically from the model metadata.

## Possible next steps

- Add more varied training examples and compare model accuracy.
- Add a confidence threshold so low-confidence predictions are labeled as uncertain.
- Save prediction history locally for later review.
- Add support for uploading still images in addition to the webcam.
- Export the model's predictions to a CSV file for analysis.
