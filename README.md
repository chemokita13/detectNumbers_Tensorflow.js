# Handwritten Digit Recognition (`TensorFlow.js`)

Interactive web demo that classifies handwritten digits (`0–9`) **entirely in the browser** using a Convolutional Neural Network (CNN) trained on MNIST in Python/Keras and exported to TensorFlow.js.

**Live demo:** https://numbers.jmpahino.dev

## Features

- Freehand drawing canvas powered by Fabric.js.
- Client-side inference with TensorFlow.js (`model.json` + binary weights) — no backend required.
- Live `28×28` downsampled preview using a Hermite filter.
- Per-digit confidence bars (`0–9`).

## Model Architecture

Trained on the MNIST dataset (`tensorflow_datasets`) normalized to `[0, 1]` (`float32`):

1. `Conv2D(32, (3, 3), activation="relu", input_shape=(28, 28, 1))`
2. `MaxPool2D((2, 2))`
3. `Conv2D(64, (3, 3), activation="relu")`
4. `MaxPool2D((2, 2))`
5. `Dropout(0.5)`
6. `Flatten()`
7. `Dense(100, activation="relu")`
8. `Dense(10, activation="softmax")`

- **Optimizer:** Adam
- **Loss:** `SparseCategoricalCrossentropy`
- **Training:** `batch_size=32`, `epochs=100`, `steps_per_epoch=1875` (~99.8% training accuracy, loss ~0.006–0.009 by epochs 72–81).
- **Notebook:** [`numbers_ai.ipynb`](./numbers_ai.ipynb)

## Export to TensorFlow.js

```bash
pip install tensorflowjs
tensorflowjs_converter --input_format keras numbers_ai.h5 outputdir

```

## Run the web demo locally

Serve the folder with any static HTTP server (needed so `fetch("model.json")` works):

```bash
python -m http.server 8000

```

Then open `http://localhost:8000`.

