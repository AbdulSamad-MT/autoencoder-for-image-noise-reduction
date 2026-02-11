# image noise reduction

autoencoder that removes noise from images

## what it does

takes noisy images → outputs clean images

compresses 784 pixels down to 16 numbers then rebuilds it

## how to use

```bash
pip install -r requirements.txt
```

then open any notebook:
- `image_denoising.ipynb` - complete tutorial
- `train.ipynb` - training only
- `test_image.ipynb` - test your own images

## files

- `autoencoder_model.ipynb` - the model architecture
- `utils.ipynb` - helper functions
- `train.ipynb` - training script
- `test_image.ipynb` - test custom images
- `image_denoising.ipynb` - full tutorial

## settings

change these in train.py:
- LATENT_DIM (16) - bottleneck size
- NOISE_LEVEL (0.5) - how much noise
- EPOCHS (15) - training time

## thats it

outputs go to `outputs/` folder
