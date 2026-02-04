[# LiDAR-IMU SLAM Pipeline
![SLAM Output](slam_output.png)
StrayScanner 데이터셋을 사용한 실시간 LiDAR-IMU SLAM 및 데이터 후처리 파이프라인입니다.

## 📁 Project Root

```
SLAM-Pipeline/
├── LiDAR_IMU_SLAM.py      # SLAM
├── post_processor.py      # pre-processing
└── data/                 # stray scanner data
    ├── rgb.mp4         
    ├── camera_matrix.csv 
    ├── odometry.csv      
    ├── imu.csv         
    ├── depth/           # Depth
    │   ├── 000000.npy
    │   ├── 000001.npy
    │   └── ...
    └── confidence/      # Depth confidence 
        ├── 000000.png
        └── ...
```

## 🚀 Setup & Run

### Environment Setup
```bash
# Create conda environment
conda create -n slam-pipeline python=3.9
conda activate slam-pipeline

# Install dependencies
pip install -r requirements.txt
# or
pip install -e .
```

### SLAM Execution
```bash
python LiDAR_IMU_SLAM.py data/
```

### Data Pre-Processing
```bash
python post_processor.py data/ --integrate
```
](https://qrcodecreator.com/dashboard/builder/url/6636658/design)
