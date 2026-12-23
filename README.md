# GSC‑A4D

Repository for **GSC‑A4D** in the manuscript *Multiscale feature enhancement for small flame and smoke detection in UAV imagery of construction sites*.

## Contents

- `configs/GSC‑A4D.yaml`: proposed model configuration
- `requirements.txt`: dependencies
- `splits/`: dataset split lists (if provided)

## Environment

- Python 3.11+
- PyTorch 2.13.0
- ultralytics 8.4.2
- CUDA 13.0

```
pip install -r requirements.txt
```

## Reproduction

```
yolo train cfg=configs/GSC‑A4D.yaml data=fire_smoke.yaml epochs=200 batch=4 lr0=0.01 weight_decay=0.0005 amp=True patience=0 pretrained=yolo26.pt
yolo val cfg=configs/GSC‑A4D.yaml data=fire_smoke.yaml
```

## Data

The raw custom fire‑smoke images are not publicly redistributed. Split files and access instructions are provided. Qualified researchers may contact the corresponding author for authorized access. VisDrone should be downloaded from its official source.

## Code and Data Availability

The configuration for reproducing the reported results is available at [https://github.com/zaoan8013/fire](https://github.com/zaoan8013/fire)‑smoke 

## License

Based on Ultralytics YOLO26 under AGPL‑3.0.

## Contact

Jin Zhou: 611250111005@mails.cqjti.edu.cn
Jialiang Liu: lujialiang@cqjti.edu.cn
