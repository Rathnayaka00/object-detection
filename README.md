# Object Detection with Deep SORT

This project uses YOLOv8 for object detection and the [Deep SORT](https://github.com/nwojke/deep_sort) tracker for multi-object tracking.

## 1. Clone this project

```bash
cd object-detection
```

## 2. Clone the Deep SORT repository into this project

Deep SORT is used as a git subfolder and is **not** committed into this repository. After cloning this project, clone Deep SORT into the `deep_sort` folder at the project root:

```bash
# From the project root
cd object-detection

git clone https://github.com/nwojke/deep_sort.git deep_sort
```

This will create the following structure:

```text
object-detection/
  main.py
  tracker.py
  deep_sort/           # cloned from nwojke/deep_sort
    deep_sort_app.py
    ...
```

## 3. Create and activate a Python virtual environment (optional but recommended)

```bash
# From the project root
python -m venv myenv

# Windows (PowerShell)
myenv\\Scripts\\Activate.ps1

# Or Command Prompt
myenv\\Scripts\\activate.bat
```

## 4. Install dependencies

With the virtual environment active, install the required packages:

```bash
pip install -r requirements.txt
```

If Deep SORT has extra requirements, install them as well (from inside the `deep_sort` folder):

```bash
cd deep_sort
pip install -r requirements.txt  # if present in the Deep SORT repo
cd ..
```

## 5. Download / place model files

Ensure the YOLOv8 weights and Deep SORT ReID model files are in the expected locations (for example):

- `yolov8n.pt` in the project root
- `model_data/mars-small128.pb` and related files in `model_data/`

Adjust paths in `main.py` or `tracker.py` if you use different filenames.

## 6. Run the tracker

Run your main script from the project root:

```bash
python main.py
```

If you have additional entry points (for example video-specific scripts), document and run them similarly:

```bash
python tracker.py
```

## 7. Git ignore for Deep SORT

The `deep_sort/` folder is listed in `.gitignore`, so its contents will **not** be committed. Every developer using this project should run the clone command in step 2 after cloning this repo.
