# VINORA HYBRID v0.4 — usable no-personal-API-key online image generation

## What changed
This build removes the mandatory custom API backend and uses the official Puter.js browser SDK:
- no personal OpenAI/Stability API keys required
- user signs in with a Puter account
- online image generation tries selected model first, then alternate models
- image preview and download
- clear offline notice and link to Draw Things for local image generation

## Important billing/usage note
Puter uses a User-Pays model. Users sign in with their own Puter account and use their own monthly free allowance; if it is exhausted, Puter may ask them to upgrade. This is not guaranteed unlimited free generation. Review the current usage/billing details in the Puter account before continuing if prompted.

## Run on iPhone
1. Host `Web/index.html` on an HTTPS static host. The SDK requires internet access.
2. Open the hosted page in Safari.
3. Tap **ورود / اتصال حساب رایگان Puter** and sign in.
4. Enter a prompt and tap **تولید تصویر**.
5. The app tries the selected model first, then fallback models; it shows the model that returned the image.
6. Use **ذخیره تصویر** to save the result.

Opening a local HTML file from Files may restrict some browser features. HTTPS hosting is recommended.

## Models in current fallback order
- GPT Image 2.6 Flare
- Gemini 3.1 Flash Image
- Cloudflare FLUX.1 Schnell
- GPT Image 2.6 Sunburst

Availability, pricing and free allowances are controlled by Puter and the underlying providers; models can be changed or removed by the service.

## Offline mode
The current web version cannot run a diffusion model offline. It links to Draw Things, which can download models once and generate locally without internet. The native Core ML integration into VINORA is not included yet.

## Brand workflow
The generated output is a clean image background. Keep Persian typography, VINORA logo, watermark, slide number and layout in the separate VINORA design renderer to preserve exact text and brand consistency.

## Official documentation
- Puter image generation: https://docs.puter.com/AI/txt2img/
- Puter authentication: https://docs.puter.com/Auth/
- Puter User-Pays model: https://docs.puter.com/user-pays-model/
- Draw Things iOS: https://apps.apple.com/app/id6444050820
