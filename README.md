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

## OASIS-Image-1, phone build (`oasis-image-1-phone/`)

The **same model** (the same merged UNet, text encoder and 4-step sampler) packed for phones and tablets
(Safari on iOS 26+, Chrome on recent Android, with WebGPU and 16-bit shaders). Total ~813 MB in 20 self-contained
ONNX pieces (opset 21), each under 100 MB, so a phone can load and free them one at a time:

| Part | Files | Size |
| --- | --- | --- |
| Text encoder, 8-bit weights (per-channel), 2 pieces | `text_00.onnx`, `text_01.onnx` | ~162 MB |
| UNet: 4-bit weights for the 61 big convolutions (groups of 32, per-group min/max with the best clipping), 8-bit for everything else, unpacked on the GPU one layer at a time; self-attention in 512-query chunks; 16 pieces | `unet_00.onnx` ... `unet_15.onnx` | ~646 MB |
| [TAESD](https://huggingface.co/madebyollin/taesd) tiny autoencoder by Ollin Boer Bohan (MIT), instead of the full VAE | `taesd_decoder.onnx`, `taesd_encoder.onnx` | ~5 MB |

`manifest.json` lists each piece with its size, SHA-256 and the tensors it takes and gives to the next piece.
Side by side with the computer build (same prompts and seeds), the pictures are as photoreal; layout and small details can
differ a little because of the 4-bit weights. Magic edit on phones uses this UNet with blended latents (no separate
inpainting model). The license and use restrictions below apply to this build too (TAESD: `LICENSE-TAESD-MIT.txt`).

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
