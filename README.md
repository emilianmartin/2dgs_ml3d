# 2dgs_ml3d

Team project for **Machine Learning for 3D Geometry** (TUM, WS 26/27, Emilian Martin Denkov, Teodor Kirilov).

We build on [2D Gaussian Splatting](https://github.com/hbb1/2d-gaussian-splatting) (Huang et al., SIGGRAPH 2024),
reproduce it on DTU, and extend it for indoor scenes from ScanNet++ with:

- **Exposure optimization:** a learned color transform per image
- **Monocular depth and normal priors:** supervision for walls and floors
- **Floater and scale regularization:** fewer floating and oversized Gaussians

The original 2DGS README is in [`README_2DGS.md`](README_2DGS.md).

## Setup

Linux with an NVIDIA GPU (tested on an RTX 3090).

```bash
git clone --recursive git@github.com:emilianmartin/2dgs_ml3d.git
cd 2dgs_ml3d
conda create -n surfel python=3.10 -y
conda activate surfel
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
conda install -c nvidia/label/cuda-11.8.0 cuda-toolkit -y
export CUDA_HOME=$CONDA_PREFIX
export TORCH_CUDA_ARCH_LIST="8.6"
pip install ninja plyfile tqdm opencv-python-headless open3d trimesh mediapy lpips scikit-image scikit-learn scipy gdown
pip install --no-build-isolation submodules/simple-knn submodules/diff-surfel-rasterization
```

## Data

Not included in this repository.

- **DTU training data:** `dtu.tar.gz` from the [2DGS authors' Drive folder](https://drive.google.com/drive/folders/1SJFgt8qhQomHX55Q4xSvYE2C6-8tFll9)
- **DTU ground truth:** `SampleSet.zip` and `Points.zip` from the [DTU website](https://roboimagedata.compute.dtu.dk/?page_id=36)
- **ScanNet++:** request access at [scannetpp.mlsg.cit.tum.de](https://scannetpp.mlsg.cit.tum.de)

## Run (DTU, one scan)

```bash
python train.py -s <dtu>/scan24 -m <output>/scan24 -r 2 --depth_ratio 1 --lambda_dist 1000
python render.py -s <dtu>/scan24 -m <output>/scan24 -r 2 --depth_ratio 1 --skip_test --skip_train --num_cluster 1 --voxel_size 0.004 --sdf_trunc 0.016 --depth_trunc 3.0
python scripts/eval_dtu/evaluate_single_scene.py --input_mesh <output>/scan24/train/ours_30000/fuse_post.ply --scan_id 24 --output_dir <output>/scan24/eval --mask_dir <dtu> --DTU <dtu_ground_truth>
```

## Results

| DTU scan | Chamfer distance (ours) | Paper |
|---|---|---|
| 24 (2DGS-15k) | 0.504 mm | 0.48 mm |
| 24 (2DGS-30k) | 0.487 mm | 0.48 mm |
