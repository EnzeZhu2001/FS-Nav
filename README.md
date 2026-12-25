# FS-Nav: A Parallel Fast–Slow Dual-System Framework for Large-Model-Based Zero-Shot Object Navigation

<p align="center">
  <a href="https://doi.org/10.1016/j.patcog.2026.115365" style="text-decoration: none;">
    <img
      src="https://img.shields.io/badge/Paper-Pattern%20Recognition-2B6CB0.svg"
      alt="Paper"
      style="display: inline-block; border: 0;"
    >
  </a>
  <a href="https://arxiv.org/abs/2612.34800" style="text-decoration: none;">
    <img
      src="https://img.shields.io/badge/arXiv-2612.34800-B31B1B.svg"
      alt="arXiv: 2612.34800"
      style="display: inline-block; border: 0;"
    >
  </a>
  <a href="https://huggingface.co/Xavier36/FS-Nav-Assets/tree/main" style="text-decoration: none;">
    <img
      src="https://img.shields.io/badge/Hugging%20Face-Weights%20%26%20Dockers-FFD21E.svg"
      alt="Hugging Face Assets"
      style="display: inline-block; border: 0;"
    >
  </a>
</p>

## 💾Dataset Preparation

Clone the repository and run the following commands from its root directory.

```bash
git clone https://github.com/EnzeZhu2001/FS-Nav.git
cd FS-Nav
export FSNAV_DATASETS=/mnt/sdb/datasets
mkdir -p "$FSNAV_DATASETS"
```

### 1️⃣HM3D v0.1

Request HM3D access and create a Matterport API token. Download the ObjectNav v1 episodes below. The scene download command follows the Docker setup in the Install section. [HM3D access](https://matterport.com/habitat-matterport-3d-research-dataset) · [Habitat dataset instructions](https://github.com/facebookresearch/habitat-lab/blob/v0.3.1/DATASETS.md)

```bash
mkdir -p "$FSNAV_DATASETS/HabitatMatterPort3D/objectnav/hm3d" \
    "$FSNAV_DATASETS/ApexNav/datasets/objectnav/hm3d" \
    "$FSNAV_DATASETS/ApexNav/scene_datasets/hm3d"
wget -c -O "$FSNAV_DATASETS/objectnav_hm3d_v1.zip" \
    https://dl.fbaipublicfiles.com/habitat/data/datasets/objectnav/hm3d/v1/objectnav_hm3d_v1.zip
unzip -n "$FSNAV_DATASETS/objectnav_hm3d_v1.zip" \
    -d "$FSNAV_DATASETS/HabitatMatterPort3D/objectnav/hm3d"
ln -sfnT "$FSNAV_DATASETS/HabitatMatterPort3D/objectnav/hm3d/objectnav_hm3d_v1" \
    "$FSNAV_DATASETS/ApexNav/datasets/objectnav/hm3d/v1"
ln -sfnT "$FSNAV_DATASETS/HabitatMatterPort3D/scene_datasets/hm3d/val" \
    "$FSNAV_DATASETS/ApexNav/scene_datasets/hm3d/val"
```

### 2️⃣MP3D

Request Matterport3D access and obtain the official `download_mp.py` script. Download the Habitat-format scenes and ObjectNav v1 episodes, then create the scene links. [Matterport3D access](https://niessner.github.io/Matterport/) · [ObjectNav dataset instructions](https://github.com/facebookresearch/habitat-lab/blob/v0.3.1/DATASETS.md)

```bash
mkdir -p "$FSNAV_DATASETS/MatterPort3D/objectnav/mp3d" \
    "$FSNAV_DATASETS/ApexNav/datasets/objectnav/mp3d" \
    "$FSNAV_DATASETS/ApexNav/scene_datasets/mp3d"
wget -c -O "$FSNAV_DATASETS/objectnav_mp3d_v1.zip" \
    https://dl.fbaipublicfiles.com/habitat/data/datasets/objectnav/m3d/v1/objectnav_mp3d_v1.zip
unzip -n "$FSNAV_DATASETS/objectnav_mp3d_v1.zip" \
    -d "$FSNAV_DATASETS/MatterPort3D/objectnav/mp3d"
python2 /path/to/download_mp.py --task habitat -o "$FSNAV_DATASETS/MatterPort3D"
cp configs/mp3d.scene_dataset_config.json \
    "$FSNAV_DATASETS/MatterPort3D/mp3d/mp3d.scene_dataset_config.json"
ln -sfnT "$FSNAV_DATASETS/MatterPort3D/objectnav/mp3d/v1" \
    "$FSNAV_DATASETS/ApexNav/datasets/objectnav/mp3d/v1"
for scene in "$FSNAV_DATASETS/MatterPort3D/mp3d/"*/; do
    ln -sfnT "${scene%/}" "$FSNAV_DATASETS/ApexNav/scene_datasets/mp3d/$(basename "$scene")"
done
```

### 3️⃣RoboTHOR

Clone the official RoboTHOR ObjectNav Challenge repository to obtain the validation episodes. [RoboTHOR ObjectNav Challenge](https://github.com/allenai/robothor-challenge) · [RoboTHOR](https://ai2thor.allenai.org/robothor/)

```bash
git clone https://github.com/allenai/robothor-challenge.git "$FSNAV_DATASETS/robothor-challenge"
mkdir -p "$FSNAV_DATASETS/ApexNav/datasets"
ln -sfnT "$FSNAV_DATASETS/robothor-challenge/dataset" \
    "$FSNAV_DATASETS/ApexNav/datasets/robothor-objectnav"
```

The RoboTHOR `up` command downloads the challenge-pinned AI2-THOR 2.7.2 Unity build and caches it under `outputs/<run>/ai2thor-home` before starting the isolated ROS1 runtime.

### 📂Dataset Layout

HM3D validation contains 2,000 episodes, MP3D validation contains 2,195 episodes, and RoboTHOR validation contains 1,800 episodes. Keep the scene assets on the data volume and use the symlinks created above. Each dataset is distributed under its provider's license.

```text
/mnt/sdb/datasets/
├── ApexNav/
│   ├── datasets/objectnav/
│   │   ├── hm3d/v1/val/val.json.gz
│   │   ├── hm3d/v1/val/content/
│   │   ├── mp3d/v1/val/val.json.gz
│   │   └── mp3d/v1/val/content/
│   ├── datasets/robothor-objectnav/val/episodes/
│   └── scene_datasets/
│       ├── hm3d/val/
│       └── mp3d/<scene-id>/
├── HabitatMatterPort3D/
├── MatterPort3D/
└── robothor-challenge/
    └── dataset/
        └── val/episodes/
```

## 🛠Install

### Download Docker assets and the AESG checkpoint
The original local non-headless experiments used an RTX 4090 (24 GB). We recommend 32 GB for BF16 headless evaluation. With INT8, three headless smoke episodes peaked at 20.05 GiB on an RTX 6000 Ada with 24,000 MiB available.


Download the three runtime archives and the AESG student checkpoint into the repository root. [FS-Nav release assets](https://huggingface.co/Xavier36/FS-Nav-Assets/tree/main)

```bash
python3 -m pip install --user -U huggingface_hub
export PATH="$HOME/.local/bin:$PATH"
hf download Xavier36/FS-Nav-Assets \
    docker/images/ros1-noetic.rootfs.tar.gz \
    docker/images/system1-runtime.rootfs.tar.gz \
    docker/images/system2-packages.tar.gz \
    weights/aesg/edge-student.pt \
    --local-dir .
```

### Load images and build the planner

```bash
bash docker/load_images.sh
bash scripts/build.sh
```

Each navigation runtime starts a ROS1 container, a System 1 container, and a System 2 container. [Docker details](docs/DOCKER.md)

### Download HM3D validation scenes

Set `HM3D_TOKEN_ID` and `HM3D_TOKEN_SECRET` to your Matterport API credentials, then use the installed Habitat-Sim downloader inside Docker.

```bash
export HM3D_TOKEN_ID="your-token-id"
export HM3D_TOKEN_SECRET="your-token-secret"
docker run --rm \
    --user "$(id -u):$(id -g)" \
    -e HM3D_TOKEN_ID -e HM3D_TOKEN_SECRET -e FSNAV_DATASETS \
    -e PYTHONPATH=/fsnav/third_party/habitat-sim \
    -v "$PWD:/fsnav:ro" \
    -v "$FSNAV_DATASETS:$FSNAV_DATASETS" \
    --entrypoint bash fsnav:system1-runtime -c \
    'python -m habitat_sim.utils.datasets_download \
        --username "$HM3D_TOKEN_ID" --password "$HM3D_TOKEN_SECRET" \
        --uids hm3d_val_v0.1 \
        --data-path "$FSNAV_DATASETS/HabitatMatterPort3D"'
```

## 🧩Model Weights

Run the download commands from the repository root. Docker mounts this directory at `/fsnav` and loads models from the paths below.

### 1️⃣System 1 (Fast)

Download BERT for GroundingDINO and BLIP2, followed by the detector, segmentation, and image–text matching checkpoints.

```bash
hf download google-bert/bert-base-uncased --local-dir weights/system1/bert-base-uncased \
    --include '*.json' '*.txt' 'model.safetensors'
mkdir -p weights/system1/torch/hub/checkpoints
wget -c -O weights/system1/groundingdino_swint_ogc.pth \
    https://github.com/IDEA-Research/GroundingDINO/releases/download/v0.1.0-alpha/groundingdino_swint_ogc.pth
wget -c -O weights/system1/yolov7-e6e.pt \
    https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7-e6e.pt
wget -c -O weights/system1/mobile_sam.pt \
    https://raw.githubusercontent.com/ChaoningZhang/MobileSAM/master/weights/mobile_sam.pt
wget -c -O weights/system1/torch/hub/checkpoints/blip2_pretrained.pth \
    https://storage.googleapis.com/sfr-vision-language-research/LAVIS/models/BLIP2/blip2_pretrained.pth
wget -c -O weights/system1/torch/hub/checkpoints/eva_vit_g.pth \
    https://storage.googleapis.com/sfr-vision-language-research/LAVIS/models/BLIP2/eva_vit_g.pth
```

### 2️⃣System 2 (Slow)

```bash
hf download Qwen/Qwen3-8B --local-dir weights/system2/Qwen3-8B \
    --include '*.json' '*.safetensors' '*.txt' '*.model' '*.tiktoken'
hf download openai/clip-vit-base-patch32 --local-dir weights/aesg/clip-vit-base-patch32 \
    --include '*.json' '*.txt' '*.safetensors' 'pytorch_model.bin'
```

### 📂Weight Layout

```text
weights/
├── aesg/
│   ├── edge-student.pt
│   └── clip-vit-base-patch32/
├── system1/
│   ├── bert-base-uncased/
│   ├── groundingdino_swint_ogc.pth
│   ├── yolov7-e6e.pt
│   ├── mobile_sam.pt
│   └── torch/hub/checkpoints/
│       ├── blip2_pretrained.pth
│       └── eva_vit_g.pth
└── system2/
    └── Qwen3-8B/
```

## 🎯Headless Evaluation

System 2 uses Qwen3-8B in BF16 by default (`up --precision bf16`). Add `--precision int8` to the same `up` command for 8-bit inference. Use a separate `--run` name for each precision.

Start HM3D on an available GPU and run the full validation set.

```bash
python3 scripts/fsnav.py --run hm3d up --gpu 0 --datasets "$FSNAV_DATASETS"
python3 scripts/fsnav.py --run hm3d evaluate --dataset hm3dv1
```

Start MP3D on an available GPU and run the full validation set.

```bash
python3 scripts/fsnav.py --run mp3d up --gpu 0 --datasets "$FSNAV_DATASETS"
python3 scripts/fsnav.py --run mp3d evaluate --dataset mp3d
```

Run one RoboTHOR validation episode to check the Unity build and ROS1 MAC connection.

```bash
python3 scripts/fsnav.py --run robothor up --gpu 0 --datasets "$FSNAV_DATASETS"
python3 scripts/fsnav.py --run robothor evaluate --dataset robothor --scene FloorPlan_Val1_1 --episode 0
```

Run the full 1,800-episode RoboTHOR validation set with ROS1 MAC and the `bounded-recovery` planner. Success requires `Stop` with an AI2-THOR distance of at most 0.1 m to the nearest instance of the target category. SPL uses the official RoboTHOR shortest-path lengths.

```bash
python3 scripts/fsnav.py --run robothor evaluate --dataset robothor
```

Rerun the same command to resume. Completed episodes with matching settings are skipped. Stop the RoboTHOR runtime after evaluation.

```bash
python3 scripts/fsnav.py --run robothor down
```

For HM3D and MP3D, the default mode is `mac`, the success-distance threshold is 0.1 m, and the episode limit is 500 steps. Results are saved under `outputs/<run>/results/`. Rerun the same `evaluate` command to **resume**. Completed episodes with matching settings will be **skipped**. If the runtime was stopped, run `up` again with the same options before resuming.

Stop the runtimes after evaluation to release the GPU/GPUs.

```bash
python3 scripts/fsnav.py --run hm3d down
python3 scripts/fsnav.py --run mp3d down
```

## 🍀Citation

```bibtex
@article{zhu2027fsnav,
  title={FS-Nav: A parallel fast-slow dual-system framework for large-model-based zero-shot object navigation},
  author={Zhu, Enze and Liu, Xiaoxuan and Chen, Zhan and Li, Xuyang and Zhang, Peirong and Zhao, Yihao and Zhong, Liheng and Wang, Lei},
  journal={Pattern Recognition},
  volume={185},
  pages={115365},
  year={2027},
  doi={10.1016/j.patcog.2026.115365}
}
```

## ❤Acknowledgements

- [ApexNav](https://github.com/Robotics-STAR-Lab/ApexNav)
- [SG-Nav](https://github.com/bagh2178/SG-Nav)
- [Habitat-Lab](https://github.com/facebookresearch/habitat-lab)
- [Habitat-Sim](https://github.com/facebookresearch/habitat-sim)
- [RoboTHOR ObjectNav Challenge](https://github.com/allenai/robothor-challenge)
- [GroundingDINO](https://github.com/IDEA-Research/GroundingDINO)
- [YOLOv7](https://github.com/WongKinYiu/yolov7)
- [MobileSAM](https://github.com/ChaoningZhang/MobileSAM)
- [LAVIS](https://github.com/salesforce/LAVIS)
- [CLIP](https://github.com/openai/CLIP)
- [OSQP](https://github.com/osqp/osqp)
