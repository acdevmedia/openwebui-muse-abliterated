# Validation

Runpod Secure Cloud, A100 80 GB PCIe, 5 December 2026. vLLM 0.34.0, Open WebUI 0.13.5.

## Passed on the GPU

Model listing, streamed chat, a native tool call (`muse_glimmer` parser; the code was not executed), GPU memory used by vLLM only, administrator sign-in, chat through Open WebUI, DOCX upload with a cited answer, and web search.

This upload has no image-processor files, so it is served **text only** (`language_model_only: true`). These checks ran with that flag added by hand on the pod; the image built with it has not been run.
In one streamed answer the reasoning repeated the question several times before answering.

## Not tested

Image input, longer context, concurrent load, other GPU sizes, pod restart (tested on the Granite template, same base), remote database access (likewise), code execution terminal (off by default), and Runpod Hub deployment.
