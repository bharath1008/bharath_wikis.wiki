Step 1:-

```
git clone https://github.com/ultralytics/yolov5.git 
cd yolov5
git checkout 459dd49c02afb6d252a1e20b2e56fd1c2dd1acd9
pip install -r requirements.txt
```

Step 2:- 

```
python export.py --weights yolov5s.pt --include onnx
```

Step 3:- 

```
trtexec --onnx=yolov5s.onnx --saveEngine=yolov5s.plan --fp16
```