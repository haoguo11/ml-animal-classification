# Convolutional neural network (CNN)-based approaches to identify and classify animals in the wild

## Author
Dr. Hao Guo (DPZ)
---

## Image classification tasks

**Monkey species classification (10 classes)**
- Dataset publicly available on Kaggle [Link](https://www.kaggle.com/slothkong/10-monkey-species/home)
- Cleaned and reorganized the data into 969 training, 200 validation, and 200 test images. 
- Achieved **99%** classification accuracy on the test set.

**Marine animal classification (5 categories)**
- Dataset publicly available on Kaggle [Link](https://www.kaggle.com/datasets/ananya12verma/marine-image-dataset-for-classification)
- Achieved **96%** test accuracy, outperforming previous benchmarks.

---

## Methods
- Use deep transfer learning backbone techniques.
- Apply **Grad-CAM overlays** on images to verify the trained model focuses on the animal rather than the background.

---

## Results
![Monkey species classification](results/monkey_v2s.png "Use Efficientnetv2s")

![Monkey species classification](results/monkey_b4.png "Use Efficientnetb4")

![Marine animal classification](results/marine_b4.png "Use Efficientnetb4")
# ml-animal-classification
