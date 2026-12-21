# FS-Nav: A Parallel Fast–Slow Dual-System Framework for Large-Model-Based Zero-Shot Object Navigation

This repository provides the ROS1 Noetic implementation of **System 1**, **System 2**, the **Asynchronous and Efficient Scene Graph (AESG)**, and the **Mode-Adaptive Coordinator (MAC)** for `bounded-recovery` evaluation on HM3D v0.1 and MP3D ObjectNav v1. Habitat-Lab and Habitat-Sim are both version 0.3.1. With the authorized datasets, the release assets, and the upstream perception and language-model weights, the complete fast–slow navigation evaluation can run end to end. The release includes the AESG checkpoint for inference. It does not include the original relation training data or the complete annotation and student-training pipeline.

Pattern Recognition, volume 185, article 115365, 2027. [Paper](https://doi.org/10.1016/j.patcog.2026.115365)

## 💾Dataset Preparation

### 1️⃣HM3D v0.1

```bash
mkdir -p /mnt/sdb/datasets/ApexNav/datasets/objectnav/hm3d
wget -O /tmp/objectnav_hm3d_v1.zip https://dl.fbaipublicfiles.com/habitat/data/datasets/objectnav/hm3d/v1/objectnav_hm3d_v1.zip
unzip /tmp/objectnav_hm3d_v1.zip -d /mnt/sdb/datasets/HabitatMatterPort3D/objectnav/hm3d
python -m habitat_sim.utils.datasets_download --username "$HM3D_TOKEN_ID" --password "$HM3D_TOKEN_SECRET" --uids hm3d_val_v0.1 --data-path /mnt/sdb/datasets/HabitatMatterPort3D
ln -s /mnt/sdb/datasets/HabitatMatterPort3D/objectnav/hm3d/objectnav_hm3d_v1 /mnt/sdb/datasets/ApexNav/datasets/objectnav/hm3d/v1
ln -s /mnt/sdb/datasets/HabitatMatterPort3D/scene_datasets/hm3d/val /mnt/sdb/datasets/ApexNav/scene_datasets/hm3d/val
```

Create a Matterport API token through the account developer settings and use the credentials only on the local machine. HM3D scene data and the ObjectNav package remain subject to the terms published by their providers. [HM3D access](https://matterport.com/habitat-matterport-3d-research-dataset) · [Habitat-Sim dataset instructions](https://github.com/facebookresearch/habitat-sim/blob/v0.3.1/DATASETS.md) · [HM3D ObjectNav v1](https://github.com/facebookresearch/habitat-lab/blob/v0.3.1/DATASETS.md)

### 2️⃣MP3D

```bash
mkdir -p /mnt/sdb/datasets/ApexNav/datasets/objectnav/mp3d
wget -O /tmp/objectnav_mp3d_v1.zip https://dl.fbaipublicfiles.com/habitat/data/datasets/objectnav/m3d/v1/objectnav_mp3d_v1.zip
unzip /tmp/objectnav_mp3d_v1.zip -d /mnt/sdb/datasets/MatterPort3D/objectnav/mp3d
python2 download_mp.py --task habitat -o /mnt/sdb/datasets/MatterPort3D
cp configs/mp3d.scene_dataset_config.json /mnt/sdb/datasets/MatterPort3D/mp3d/mp3d.scene_dataset_config.json
ln -s /mnt/sdb/datasets/MatterPort3D/objectnav/mp3d/v1 /mnt/sdb/datasets/ApexNav/datasets/objectnav/mp3d/v1
```

The Matterport download script is supplied through the official Matterport3D access process. Keep the requested MP3D scene IDs under `/mnt/sdb/datasets/MatterPort3D/mp3d/` and create scene links after download.

```bash
python2 /path/to/approved/Matterport/download_mp.py --task habitat -o /mnt/sdb/datasets/MatterPort3D
mkdir -p /mnt/sdb/datasets/ApexNav/scene_datasets/mp3d
cp configs/mp3d.scene_dataset_config.json /mnt/sdb/datasets/MatterPort3D/mp3d/mp3d.scene_dataset_config.json
for scene in /mnt/sdb/datasets/MatterPort3D/mp3d/*/; do ln -s "$scene" "/mnt/sdb/datasets/ApexNav/scene_datasets/mp3d/$(basename "$scene")"; done
```

The Habitat ObjectNav episodes and MP3D scans have separate terms. [Matterport3D access and download](https://niessner.github.io/Matterport/) · [Habitat-Lab MP3D ObjectNav v1](https://github.com/facebookresearch/habitat-lab/blob/v0.3.1/DATASETS.md)

### 3️⃣RoboTHOR

```bash
git clone https://github.com/allenai/robothor-challenge.git /mnt/sdb/datasets/robothor-challenge
cd /mnt/sdb/datasets/robothor-challenge
python3 -m pip install -r requirements.txt
python3 robothor_challenge/scripts/download_thor_build.py
```

The challenge repository documents the train, validation, and test episode files under `dataset/`. Obtain and retain those files through the official challenge release. The published release contains no RoboTHOR Unity build or episode data. [RoboTHOR 2021 ObjectNav Challenge](https://github.com/allenai/robothor-challenge) · [RoboTHOR](https://ai2thor.allenai.org/robothor/)

### 📂Dataset Layout

HM3D validation contains 2,000 episodes. MP3D validation contains 2,195 episodes.

```text
/mnt/sdb/datasets/
├── ApexNav/
│   ├── datasets/objectnav/
│   │   ├── hm3d/v1/val/val.json.gz
│   │   ├── hm3d/v1/val/content/
│   │   ├── mp3d/v1/val/val.json.gz
│   │   └── mp3d/v1/val/content/
│   └── scene_datasets/
│       ├── hm3d/val/
│       └── mp3d/<scene-id>/
├── HabitatMatterPort3D/
└── MatterPort3D/
```

## 🛠Install

The GPU runtime uses Python 3.12, PyTorch 2.8.0 with CUDA 12.8, Habitat-Lab 0.3.1, and Habitat-Sim 0.3.1. System 1 perception services use Transformers 4.43.2. System 2 uses Transformers 4.57.3 and Accelerate 1.12.0. ROS1 Noetic runs the C++ planner in a separate container.

### Download the FS-Nav release assets

The large Docker runtime snapshots and the project AESG checkpoint are hosted in a Hugging Face repository. Set `FSNAV_ASSET_REPO` to the repository ID used for the FS-Nav release assets. The command downloads each file into the paths expected by the scripts.

```bash
python3 -m pip install --user -U huggingface_hub
export FSNAV_ASSET_REPO="your-huggingface-username/fs-nav-assets"
hf download "$FSNAV_ASSET_REPO" \
    docker/images/ros1-noetic.rootfs.tar.gz \
    docker/images/system1-runtime.rootfs.tar.gz \
    docker/images/system2-packages.tar.gz \
    weights/aesg/edge-student.pt \
    --local-dir .
python3 scripts/verify.py --checksums
```

The repository ID above is an example value and should be replaced with the ID of the published FS-Nav asset repository. Dockerfiles and launch scripts remain part of this source repository. The external Qwen, CLIP, BERT, GroundingDINO, YOLOv7, MobileSAM, BLIP2, and EVA weights are downloaded from their model providers in the next section.

Import the runtime snapshots and build the ROS1 planner.

```bash
bash docker/load_images.sh
bash scripts/build.sh
```

The image snapshots provide the installed CPU and GPU dependencies offline. `Dockerfile.system1` builds the planner from the distributed source. `Dockerfile.system2` installs the System 2 package overlay. [Docker details](docs/DOCKER.md)

## 🧩Model Weights

The FS-Nav AESG edge-student checkpoint is a project release asset downloaded from Hugging Face in the previous step. The runtime also loads the external models below. Review each provider's model terms before downloading.

### Required for HM3D and MP3D evaluation

System 2 loads Qwen3-8B and CLIP. System 1 starts GroundingDINO, YOLOv7, MobileSAM, and BLIP2 services. GroundingDINO uses BERT-base-uncased, and BLIP2 uses the EVA visual encoder.

Install the Hugging Face command-line client, then download Qwen3-8B, CLIP ViT-B/32, and BERT-base-uncased.

```bash
python3 -m pip install --user -U huggingface_hub
hf download Qwen/Qwen3-8B --local-dir weights/system2/Qwen3-8B
hf download openai/clip-vit-base-patch32 --local-dir weights/aesg/clip-vit-base-patch32
hf download google-bert/bert-base-uncased --local-dir weights/system1/bert-base-uncased
```

Download the System 1 detector and segmentation checkpoints from their upstream releases.

```bash
mkdir -p weights/system1
wget -O weights/system1/groundingdino_swint_ogc.pth https://github.com/IDEA-Research/GroundingDINO/releases/download/v0.1.0-alpha/groundingdino_swint_ogc.pth
wget -O weights/system1/yolov7-e6e.pt https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7-e6e.pt
wget -O weights/system1/mobile_sam.pt https://raw.githubusercontent.com/ChaoningZhang/MobileSAM/master/weights/mobile_sam.pt
```

BLIP2 and EVA files are used by the BLIP2 service.

```bash
mkdir -p weights/system1/torch/hub/checkpoints
wget -O weights/system1/torch/hub/checkpoints/blip2_pretrained.pth https://storage.googleapis.com/sfr-vision-language-research/LAVIS/models/BLIP2/blip2_pretrained.pth
wget -O weights/system1/torch/hub/checkpoints/eva_vit_g.pth https://storage.googleapis.com/sfr-vision-language-research/LAVIS/models/BLIP2/eva_vit_g.pth
```

## 🎯Headless Evaluation

```bash
python3 scripts/fsnav.py --run hm3d up --gpu 4 --datasets /mnt/sdb/datasets
python3 scripts/fsnav.py --run hm3d evaluate --dataset hm3dv1 --scene 4ok3usBNeis --episode 0
```

Run the full HM3D validation set with resumable per-episode results.

```bash
python3 scripts/fsnav.py --run hm3d evaluate --dataset hm3dv1
```

Start an independent MP3D runtime on another available GPU.

```bash
python3 scripts/fsnav.py --run mp3d up --gpu 7 --datasets /mnt/sdb/datasets
python3 scripts/fsnav.py --run mp3d evaluate --dataset mp3d
```

Each `up` command starts isolated planner, System 1 model-service, and System 2 containers. Outputs are stored in `outputs/<run>/`, or in an external directory selected with `up --output /path/to/output`.

The default success-distance threshold is 0.1 m and each episode permits 500 steps. Use `--success-distance 0.2` to evaluate with the ApexNav threshold. Use a distinct run name and output directory for each evaluation setting. Available interaction modes are `mac`, `async`, `sync`, and `apex`.

```bash
python3 scripts/fsnav.py --run hm3d02 evaluate --dataset hm3dv1 --success-distance 0.2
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

We acknowledge the open-source projects that provide the navigation, simulation, perception, vision-language, and optimization components used by FS-Nav.

- [ApexNav](https://github.com/Robotics-STAR-Lab/ApexNav)
- [SG-Nav](https://github.com/bagh2178/SG-Nav)
- [Habitat-Lab](https://github.com/facebookresearch/habitat-lab)
- [Habitat-Sim](https://github.com/facebookresearch/habitat-sim)
- [GroundingDINO](https://github.com/IDEA-Research/GroundingDINO)
- [YOLOv7](https://github.com/WongKinYiu/yolov7)
- [MobileSAM](https://github.com/ChaoningZhang/MobileSAM)
- [LAVIS](https://github.com/salesforce/LAVIS)
- [CLIP](https://github.com/openai/CLIP)
- [OSQP](https://github.com/osqp/osqp)
