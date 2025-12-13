## 🔗 Prerequisites
Our Docker image uses the headless version. Habitat-sim version should be at least Habitat 3.0 for multi-agent support.

System Requirements
OS: Ubuntu 18.04+, macOS (WSL is not officially supported)
Python: Python >= 3.9
Build Tools: CMake >= 3.10
GPU Memory:
Mini Models: 6GB+ VRAM minimum
Full Models: 24GB+ VRAM recommended
Disk Space: ~80GB for full dataset and dependencies

## 📚 Dataset
This homework uses the subset of the Social-HM3D benchmark and provides:

Goal-driven Trajectories: Humans navigate with intent, avoiding random or repetitive paths
Natural Behaviors: Movement includes walking, pausing, and realistic avoidance via ORCA
Balanced Density: Human count is scaled to scene size, avoiding over- or under-crowding
Diverse Environments: Includes 844 scenes for Social-HM3D

You can download Everything from our Campus Server
You will need to be on campus network to download. The package is 30GB.
   ```
wget -c http://office.precognition.team/shares/aiaa4220_hw3_data_v2.tgz
   # when no one else is downloading it, 30GB should takes 5 minutes to download with 100MB/s
   # use tar -zxvf to decompress (You should ask GPT if you don't know this.)
   # move the data/ folder according to instructions below
```
### Expected File Structure
```
aiaa4220_hw3/Falcon/
└── data/
    ├── datasets/
    │   └── pointnav/
    │       └── social-hm3d/
    │           ├── train/               # Training split: use for model training
    │           │   ├── content/
    │           │   └── train.json.gz
    │           └── minival/             # Validation split: use for validation
    │               ├── content/
    │               └── val.json.gz
    │           └── val/                 # Test split (Private): intended for testing
    │               ├── content/
    │               └── val.json.gz
    ├── scene_datasets/
    │   └── hm3d/                        # Scene data supporting train and minival splits
    ├── robots/
    │   ├── hab_spot_arm/
    │   └── spot_data/
    │       └── spot_walking_trajectory.csv
    ├── humanoids/
    ├── versioned_data/
    └── hab3_bench_assets/
```
## 📥 Setup
This baseline is based on Falcon - "From Cognition to Precognition: A Future-Aware Framework for Social Navigation" ((https://github.com/Zeying-Gong/Falcon)
### Environment Setup
#### 1.Clone the Repository

```
git clone https://github.com/Zeying-Gong/aiaa4220_hw3.git 
cd aiaa4220_hw3/Falcon
```

#### 2.Docker Setup (Recommended)

We provide a standardized Docker environment to ensure consistency across submissions.
```
# Login to DockerHub
docker login
docker pull zeyinggong/robosense_socialnav:v0.7

# Alternative for network issues:
# docker login quay.io -u <your-quay-username>
# docker pull quay.io/zeyinggong/robosense_socialnav:v0.7
```
#### 3.Run the Container
```
docker run --name homework -it --gpus all --network host \
  --runtime=nvidia \
  --entrypoint /bin/bash \
  -w /app/Falcon \
  -v /path/to/your/data:/app/Falcon/data \
  -v /path/to/Falcon:/app/Falcon \
  zeyinggong/robosense_socialnav:v0.7
```
#### 4.Inside the Container; Activate the Environment
```
source activate falcon
```
### Training Commands
The baseline offers two model sizes:

Full version: ResNet50 + LSTM512 (requires 24GB+ VRAM)
Mini version: ResNet18 + LSTM128 (requires 6GB+ VRAM)

The pretrained models can be found in (https://drive.google.com/drive/folders/1Bx1L9U345P_9pUfADk3Tnj7uK01EpxZY).

#### Single-GPU Training
#### Mini Model:

The following config will finetune
```Falcon/pretrained_model/pretrained_mini.pth.```
For more, check my full running log here.
```
python -u -m habitat-baselines.habitat_baselines.run \
--config-name=social_nav_v2/falcon_hm3d_train_mini_junwei.yaml
```

#### Full Model: Need at least 24GB GPU to run it.
```
python -u -m habitat-baselines.habitat_baselines.run \
--config-name=social_nav_v2/falcon_hm3d_train.yaml
```
You can minitor the training processs with Tensorboard:
```
# Step 1: Install required dependencies (if not installed)
pip install six
pip install tensorboard

# Step 2: Launch TensorBoard and point to the log directory
tensorboard --logdir=/app/Falcon/training/falcon/hm3d/tb

# Step 3: Access the TensorBoard dashboard (after running Step 2)
# Open your browser and visit the URL displayed in the terminal (typically http://localhost:6006)
```

#### Training Commands
The baseline offers two model sizes:

Full version: ResNet50 + LSTM512 (requires 24GB+ VRAM)
Mini version: ResNet18 + LSTM128 (requires 6GB+ VRAM)
#### Single-GPU Training

#### Mini Model:

```
python -u -m habitat-baselines.habitat_baselines.run \
  --config-name=social_nav_v2/falcon_hm3d_train_mini_junwei.yaml
```

#### Full Model: Need at least 24GB GPU to run it.

```
python -u -m habitat-baselines.habitat_baselines.run \
  --config-name=social_nav_v2/falcon_hm3d_train.yaml
```

You can monitor the training process with Tensorboard:

```
# Step 1: Install required dependencies (if not installed)
pip install six
pip install tensorboard

# Step 2: Launch TensorBoard and point to the log directory
tensorboard --logdir=/app/Falcon/training/falcon/hm3d/tb

# Step 3: Access the TensorBoard dashboard (after running Step 2)
# Open your browser and visit the URL displayed in the terminal (typically http://localhost:6006)
```

