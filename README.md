# Underwater SSS image segmentation

Sonar imaging presents a uniquely challenging environment for computer vision. Factors such as low signal-to-noise ratios, speckle noise, acoustic shadows, complex seabed textures, and the inherently low-resolution nature of sonar returns often undermine the performance of traditional segmentation models. To address these challenges, this work introduces UnderWater SSS-Net, a segmentation framework purpose-built for sonar-based underwater scenes.

<img src='fig.png'>


# Train data
```
python train.py \
  --epochs 100 \
  --batch-size 4 \
  --learning-rate 1e-3 \
  --val-percent 10 \
  --n-classes 1 \
  --save-checkpoint \
  --amp \
  --weight-decay 1e-8 \
  --momentum 0.9 \
  --gradient-clipping 1.0 \
  --bilinear
```
  # Predict data
```
  python predict.py \
  --model model_epoch_50.pth \
  --input test.jpg \
  --output test_mask.png
```