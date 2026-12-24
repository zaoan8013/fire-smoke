# GSC-A4D

Repository for **GSC-A4D** in the manuscript:

> *Multiscale feature enhancement for small flame and smoke detection in UAV imagery of construction sites*

## Contents

- `configs/GSC-A4D.yaml`: Official model configuration of the proposed GSC-A4D detector.

This repository provides the YAML configuration file. Custom modules (GSConv, Attention4D, and the P2-pathway implementation) are not included here. To run the model, these custom components must be integrated into a modified Ultralytics codebase. The modified source code is available from the corresponding authors upon reasonable request.

## Environment

The experimental environment used in this study:

- Python: 3.11+
- PyTorch: 2.13.0 (built with CUDA 13.0)
- ultralytics: 8.4.2
- NVIDIA GPU with a driver compatible with CUDA 13.0

Dependencies should be installed following the official instructions of PyTorch and Ultralytics.

## Reproduction

The hyperparameters are consistent with the settings reported in the manuscript: 200 training epochs, batch size of 4, `lr0 = 0.01`, `weight_decay = 0.0005`, mixed precision enabled, early stopping disabled, and training initialized with the official YOLO26 pretrained weights.

```bash
yolo train cfg=configs/GSC-A4D.yaml data=fire_smoke.yaml epochs=200 batch=4 lr0=0.01 weight_decay=0.0005 amp=True patience=0 pretrained=yolo26.pt
yolo val cfg=configs/GSC-A4D.yaml data=fire_smoke.yaml
```

`fire_smoke.yaml` is the dataset configuration file and is not hosted in this repository.

## Data

The raw custom fire-smoke UAV images cannot be publicly redistributed due to project constraints. Qualified researchers may contact the corresponding authors to request authorized access to the annotated dataset. The VisDrone benchmark dataset should be downloaded from its official repository: <https://github.com/VisDrone/VisDrone-Dataset>.

## Code and Data Availability

The GSC-A4D model configuration supporting this study is publicly available at <https://github.com/zaoan8013/fire-smoke>. Because of project constraints, the modified source code implementing GSConv, Attention4D, and the P2 detection pathway, as well as the custom UAV fire-smoke dataset and its dataset configuration, are available from the corresponding authors upon reasonable request; qualified researchers should contact the corresponding authors at the email addresses below for authorized access. The VisDrone benchmark dataset is publicly available from its official repository at <https://github.com/VisDrone/VisDrone-Dataset>.

## License

This work is built upon the Ultralytics YOLO framework and follows the corresponding open-source license.

## Contact

Corresponding authors:

- Jin Zhou: 611250111005@mails.cqjti.edu.cn
- Jialiang Liu: lujialiang@cqjti.edu.cn
