# OASIS models

Model weights for [OASIS](https://oasis-ai-1syw.onrender.com). Weights only, no app code.
Files are split into chunks under 100 MB so browsers can download them straight from
`raw.githubusercontent.com` (which allows cross-origin requests).

## OASIS-Image-1 (`oasis-image-1/`)

OASIS's own photo model, used by OASIS Images on computers whose browser supports WebGPU.

| Part | File | Size |
| --- | --- | --- |
| Text encoder (CLIP ViT-L/14) | `text_encoder.onnx.*` | ~246 MB |
| UNet (text-to-image, image-to-image) | `unet.onnx.*` | ~1.72 GB |
| VAE decoder | `vae_decoder.onnx.*` | ~99 MB |
| VAE encoder (remix and magic edit) | `vae_encoder.onnx.*` | ~68 MB |
| Inpainting UNet (magic edit) | `inpaint_unet.onnx.*` | ~1.72 GB |

`manifest.json` lists every chunk with its size and each file's SHA-256. Concatenate a file's
chunks in order to rebuild it. Every file is ONNX (opset 17), with float16 weights and float32
inputs and outputs, made for onnxruntime-web on WebGPU.

### How it was made

- **Base:** [Realistic Vision V5.1](https://huggingface.co/SG161222/Realistic_Vision_V5.1_noVAE) (SG161222),
  a photoreal Stable Diffusion 1.5 model, plus its inpainting version, both under the
  **CreativeML Open RAIL-M** license, which allows commercial use as long as the use-based restrictions are passed on.
- **VAE:** [stabilityai/sd-vae-ft-mse](https://huggingface.co/stabilityai/sd-vae-ft-mse) (MIT).
- **Speed-up:** [latent-consistency/lcm-lora-sdv1-5](https://huggingface.co/latent-consistency/lcm-lora-sdv1-5)
  (CreativeML Open RAIL++-M), merged in so a picture takes 4 steps.
- **OASIS fine-tune:** a LoRA (rank 16 on the UNet attention layers, 400 steps, merged at 0.55) trained on a CPU on about 1,570
  public-domain and CC0 photos from [PD12M](https://huggingface.co/datasets/Spawning/PD12M) (Spawning,
  CDLA-Permissive-2.0 metadata; the images are CC0 or Public Domain Mark), merged into the weights. Its
  captions start with "OASIS photo,". No AI-generated images and no copyrighted images were used for training.
  The full list of training images (source URL, license, caption) is `oasis-image-1/dataset-manifest.json`.

### License and use restrictions

OASIS-Image-1 is a derivative of models under CreativeML Open RAIL-M (`LICENSE`) and CreativeML
Open RAIL++-M (`LICENSE-LCM-LoRA-OpenRAIL++-M.txt`). You may use it, including commercially, **only under those terms**.
In short, you may not use the model or its outputs to: break the law; exploit or harm minors; make or
spread verifiably false information meant to harm others; make or spread personal information that can harm
someone; defame, disparage or harass others; make fully automated decisions that hurt someone's legal rights;
discriminate against people or groups; exploit people's vulnerabilities; or give medical advice or medical
results interpretation (see Attachment A of the license for the full list). Anyone you share it with must accept the same rules.

The base models were trained by others on large web image sets. Pictures from any image model can
by chance resemble existing works or people. OASIS adds its own safety filter on top.
