# Features
* Multi-GPU/Node training (only after densification)
* Switch between diff-gaussian-rasterization and <a href="https://github.com/nerfstudio-project/gsplat">nerfstudio-project/gsplat</a>
* Multiple dataset types support
  * <a href="https://drive.google.com/drive/folders/1JDdLGDruGNXWnM1eqY1FNL9PlStjaKWi">Blender (nerf_synthetic)</a>
  * Colmap
  * <a href="https://github.com/google/nerfies?tab=readme-ov-file#datasets">Nerfies</a>
  * <a href="https://github.com/facebookresearch/NSVF?tab=readme-ov-file#dataset">NSVF (Synthetic only)</a>
  * <a href="https://city-super.github.io/matrixcity/">MatrixCity</a>
  * <a href="https://www.cs.ubc.ca/~kmyi/imw2020/data.html">PhotoTourism</a>
* <a href="#4-web-viewer">Interactive web viewer</a>
  * Load multiple models
  * Model transform
  * Scene editor
  * Video camera path editor
* Video renderer
* Load a large number of images without OOM
* Dynamic object mask
* Derived algorithms
  * Deformable Gaussians
    * <a href="#25-deformable-3d-gaussians">Deformable 3D Gaussians (2.5.)</a>
    * <a href="#43-load-model-trained-by-other-implementations">4D Gaussian (4.3.)</a> (Viewer Only)
  * <a href="#26-mip-splatting">Mip-Splatting (2.6.)</a>
  * <a href="#27-lightgaussian">LightGaussian (2.7.)</a>
  * <a href="#28-absgs--efficientgs">AbsGS / EfficientGS (2.8.)</a>
  * <a href="#29-2d-gaussian-splatting">2D Gaussian Splatting (2.9.)</a>
  * <a href="#210-segment-any-3d-gaussians">Segment Any 3D Gaussians (2.10.)</a>
  * Reconstruct a large scale scene with the partitioning strategy like <a href="https://vastgaussian.github.io/">VastGaussian</a> (see <a href="#211-reconstruct-a-large-scale-scene-with-the-partitioning-strategy-like-vastgaussian">2.11.</a> below)
  * <a href="#212-appearance-model">New Appearance Model (2.12.)</a>: improve the quality when images have various appearances
# Known issues
* Multi-GPU training can only be enabled after densification