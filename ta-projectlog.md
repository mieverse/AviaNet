## Block 1 — Dataset Structure

- Explored the CUB-200-2011 dataset and its folder structure.
- Identified that the dataset contains 11,788 bird images from 200 species.
- Learned how image IDs connect images with species labels.
- Identified the purpose of the main metadata files:
  - `images.txt`: Image paths.
  - `image_class_labels.txt`: Class IDs.
  - `classes.txt`: Species names.
  - `train_test_split.txt`: Official train/test split.
  - `bounding_boxes.txt`: Bird location coordinates.
- Found that segmentation masks are stored separately as PNG files.
- Understood the basic relationship between images, labels, and masks.