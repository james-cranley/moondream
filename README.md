# Moondream

Lightweight model which has a semantic understanding of images. Website [here](https://moondream.ai). This implementation is for 'Apple Silicon' (M-series) macs.

## Installation

Create and activate a conda environment

```bash
conda create --name mooondream python=3.11 -yq
```

Use pip to install packages (as per https://developer.apple.com/metal/pytorch/)

```bash
pip install --pre torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/nightly/cpu
pip install transformers pillow einops pyvips-binary pyvips accelerate matplotlib jupyter
```

Notebook use

```bash
python -m ipykernel install --user --name moondream
jupyter lab
```

## Usage

See the notebook for worked examples.

```python
# Load your image

image = Image.open("path/to/your/image.jpg")

# 1. Image Captioning

print("Short caption:")
print(model.caption(image, length="short")["caption"])

print("Detailed caption:")
for t in model.caption(image, length="normal", stream=True)["caption"]:
print(t, end="", flush=True)

# 2. Visual Question Answering

print("Asking questions about the image:")
print(model.query(image, "How many people are in the image?")["answer"])

# 3. Object Detection

print("Detecting objects:")
objects = model.detect(image, "face")["objects"]
print(f"Found {len(objects)} face(s)")

# 4. Visual Pointing

print("Locating objects:")
points = model.point(image, "person")["points"]
print(f"Found {len(points)} person(s)")
```