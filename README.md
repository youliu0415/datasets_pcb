# datasets_pcb

PCB defect detection dataset and training setup for Ultralytics YOLO / RT-DETR.

## 1. Project structure

```text
datasets_pcb/
├── data.yaml
├── train/
│   ├── images/
│   └── labels/
├── val/
│   ├── images/
│   └── labels/
├── test/
│   ├── images/
│   └── labels/
├── .gitignore
└── README.md

conda create -n pcb python=3.10 -y
conda activate pcb
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install -r requirements.txt
pip install -U ultralytics

yolo train model=yolo26n.pt data=data.yaml epochs=100 imgsz=640 batch=8 workers=0 device=0

yolo train model=rtdetr-l.pt data=data.yaml epochs=100 imgsz=640 batch=8 workers=0 device=0

yolo val model=runs/detect/train/weights/best.pt data=data.yaml device=0

yolo predict model=runs/detect/train/weights/best.pt source=test/images device=0
