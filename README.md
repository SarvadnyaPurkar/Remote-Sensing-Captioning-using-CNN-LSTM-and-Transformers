# Remote Sensing Captioning using CNN-LSTM and Transformers

A deep learning based remote sensing image captioning framework built using CNN-LSTM and CNN-Transformer architectures on the RSICD dataset. The project explores multiple encoder-decoder combinations, feature extraction strategies, and explainability techniques for generating descriptive captions from satellite and aerial imagery.

---
**Paths to be provided for json and images**
```
json_path = <path to json files>
```
```
images_base_path = <path to RSCID images>
```
## Features

* CNN-LSTM based caption generation
* CNN-Transformer based caption generation
* ResNet18 and MobileNet feature extractors
* Feature caching for faster training
* Attention based sequence decoding
* Grad-CAM explainability visualizations
* Slice-wise performance analysis
* BLEU-4 and METEOR based evaluation
* Comparative architecture benchmarking

---

## Architectures Implemented

* LSTM Decoder
* LSTM + ResNet18
* Transformer + ResNet18
* LSTM + MobileNet
* Transformer + MobileNet
* LSTM + ResNet18 + Dropout

---

## Dataset

The project uses the RSICD (Remote Sensing Image Captioning Dataset) containing approximately 10.9k satellite and aerial images with human-annotated captions.

Dataset split:

* Training Set
* Validation Set
* Test Set

---

## Evaluation Metrics

| Model                   | BLEU-4 | METEOR |
| ----------------------- | ------ | ------ |
| LSTM + ResNet           | 0.249  | 0.547  |
| LSTM + MobileNet        | 0.245  | 0.529  |
| Transformer + ResNet    | 0.253  | 0.532  |
| Transformer + MobileNet | 0.258  | 0.536  |

---

## Analysis Performed

* Caption length distribution analysis
* Vocabulary coverage and OOV analysis
* Qualitative success/failure inspection
* Slice-based evaluation on difficult subsets
* Grad-CAM explainability analysis

---

## Tech Stack

* Python
* PyTorch
* Torchvision
* NumPy
* Pandas
* Matplotlib
* OpenCV

---

## Results

* Achieved BLEU-4 scores up to 0.258
* Achieved METEOR scores up to 0.547
* Transformer-MobileNet achieved the best BLEU-4 performance
* ResNet-LSTM achieved the best METEOR score

---

## Future Improvements

* Larger Transformer architectures
* Beam search decoding
* CLIP based visual encoders
* Vision-Language pretrained models
* Attention visualization dashboards

---

## Contributors

* Sarvadnya Purkar
