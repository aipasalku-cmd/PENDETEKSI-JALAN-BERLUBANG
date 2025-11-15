# Deteksi Jalan Berlubang (Prototype)

Tujuan:
- Prototype deteksi jalan berlubang menggunakan YOLO (contoh: YOLOv8) untuk lomba.

Langkah singkat:
1. Siapkan dataset dalam format YOLO/COCO.
2. Buat file data.yaml (contoh ada di folder data).
3. Install dependency (`pip install -r requirements.txt`).
4. Latih model:
   - `python src/train.py --data data/data.yaml --model yolov8n.pt --epochs 50`
5. Jalankan inference:
   - `python src/inference_yolo.py --weights runs/train/weights/best.pt --source video.mp4`

Catatan:
- Gunakan train/val split representatif.
- Evaluasi pakai mAP@0.5, precision, recall.
- Untuk deployment, convert model ke ONNX/TFLite/quantized model.
- 
