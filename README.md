# Strawberry Disease and Pest Detection Dataset

This repository provides the dataset for anonymous editorial verification.

## Dataset Overview

This dataset is used for strawberry disease and pest detection. It contains training and test images together with the corresponding annotation files.

The dataset is organized in YOLO annotation format.

## Dataset Structure

```text
strawberry-dataset/
├── images/
│   ├── train/
│   └── test/
├── labels/
│   ├── train/
│   └── test/
├── .gitattributes
└── README.md
```

## Dataset Size

| Split | Images | Annotation Files |
|---|---:|---:|
| Train | 5026 | 5026 |
| Test | 300 | 300 |
| Total | 5326 | 5326 |

There is no separate validation set in this repository. The dataset contains only the training set and the test set.

## Annotation Format

The annotation files are provided in YOLO format. Each image has a corresponding `.txt` label file with the same file name.

For example:

```text
images/train/example.jpg
labels/train/example.txt
```

Each line in a label file follows the format:

```text
class_id x_center y_center width height
```

All bounding-box coordinates are normalized to the range `[0, 1]`.

## Download Instructions

The image files in this repository are stored using Git LFS. Please use Git LFS to download the complete dataset.

### Step 1. Install Git LFS

```bash
sudo apt update
sudo apt install git-lfs -y
git lfs install
```

### Step 2. Clone the Repository

```bash
git clone https://github.com/dataset-review-2026/strawberry-dataset.git
cd strawberry-dataset
```

### Step 3. Pull the Git LFS Files

```bash
git lfs pull
```

Please do not use the "Download ZIP" button on GitHub, because it may download Git LFS pointer files instead of the actual image files.

## Verification Commands

After downloading the dataset with Git LFS, the following commands can be used to verify the dataset.

### Check Image and Label Counts

```bash
echo "Image count:"
find images -type f \( -iname "*.jpg" -o -iname "*.jpeg" -o -iname "*.png" -o -iname "*.bmp" -o -iname "*.webp" \) | wc -l

echo "Label count:"
find labels -type f -iname "*.txt" | wc -l
```

Expected output:

```text
Image count:
5326
Label count:
5326
```

### Check Each Data Split

```bash
for split in train test; do
    image_count=$(find "images/$split" -type f \( -iname "*.jpg" -o -iname "*.jpeg" -o -iname "*.png" -o -iname "*.bmp" -o -iname "*.webp" \) | wc -l)
    label_count=$(find "labels/$split" -type f -iname "*.txt" | wc -l)

    echo "$split: images $image_count, labels $label_count"
done
```

Expected output:

```text
train: images 5026, labels 5026
test: images 300, labels 300
```

### Check Whether the Images Are Real Image Files

```bash
file images/test/strawberry_disease_000005.jpg
```

The output should show that the file is a JPEG image, for example:

```text
JPEG image data
```

If the file contains text such as the following, it means that the Git LFS files have not been pulled correctly:

```text
version https://git-lfs.github.com/spec/v1
oid sha256:...
size ...
```

In that case, please run:

```bash
git lfs pull
```


### Check Image-Label Correspondence

```bash
python - <<'PY'
from pathlib import Path

root = Path(".")
image_exts = {".jpg", ".jpeg", ".png", ".bmp", ".webp"}

for split in ["train", "test"]:
    image_dir = root / "images" / split
    label_dir = root / "labels" / split

    images = {
        p.stem for p in image_dir.rglob("*")
        if p.is_file() and p.suffix.lower() in image_exts
    }

    labels = {
        p.stem for p in label_dir.rglob("*.txt")
        if p.is_file()
    }

    missing_labels = sorted(images - labels)
    missing_images = sorted(labels - images)

    print(f"\n========== {split} ==========")
    print(f"Images: {len(images)}")
    print(f"Labels: {len(labels)}")
    print(f"Images without labels: {len(missing_labels)}")
    print(f"Labels without images: {len(missing_images)}")
PY
```

Expected result:

```text
========== train ==========
Images: 5026
Labels: 5026
Images without labels: 0
Labels without images: 0

========== test ==========
Images: 300
Labels: 300
Images without labels: 0
Labels without images: 0
```

## Metadata Anonymization

Image metadata has been removed before release. The dataset does not retain camera model information, shooting time, GPS coordinates, device serial numbers, or author information in the image metadata.

The following command can be used to verify that sensitive image metadata is not present:

```bash
exiftool -r \
-Make -Model -DateTimeOriginal -CreateDate -ModifyDate \
-GPSLatitude -GPSLongitude -GPSPosition \
-Artist -Author -OwnerName -SerialNumber -Software \
-ext jpg -ext jpeg -ext png -ext bmp -ext webp \
images | grep -Ei "Make|Model|Date|GPS|Artist|Author|Owner|Serial|Software|samsung|Canon|SM-|EOS" | head -100
```

No output indicates that the checked sensitive metadata fields were not detected.

## Notes

This repository is provided for anonymous editorial verification. The dataset is intended for academic review and research verification only.
## Usage Statement

This repository is provided solely for anonymous editorial verification and academic review of the submitted manuscript.

The dataset may be accessed and downloaded by editors and reviewers for verification purposes only. Redistribution, republication, commercial use, or incorporation of this dataset into other public datasets, benchmarks, or derivative works is not permitted without explicit permission from the dataset owner.

If permission is granted for academic use in the future, users should properly cite the associated manuscript and acknowledge the source of the dataset.

No separate open-source license is granted for this dataset at this stage.

