# Cut-out model

| | |
|---|---|
| Model | BiRefNet-lite (Swin-T backbone), official weights from huggingface.co/ZhengPeng7/BiRefNet_lite |
| Format | ONNX, opset 19, native `DeformConv` (ONNX Runtime 1.32 or newer) |
| Input | `input_image`: 1 × 3 × 768 × 768, RGB / 255, ImageNet mean and std |
| Output | `output_image`: 1 × 1 × 768 × 768 logits (apply sigmoid) |
| Size | 185,314,637 bytes in three pieces: `.001` and `.002` are 64 MiB, `.003` is the rest |
| SHA-256 (joined) | `fbb372a06ae59fbca89e16bab6e61ebaea7ec5161b30597b7e7e83e6ff402068` |
| Licence | MIT, © 2024 ZhengPeng (see [LICENSE](LICENSE)) |

Join the pieces:

```
cat birefnet-lite-768.onnx.001 birefnet-lite-768.onnx.002 birefnet-lite-768.onnx.003 > birefnet-lite-768.onnx
sha256sum birefnet-lite-768.onnx
```

On ten real product photos it matches the full 1024 × 1024 model at a mean overlap (IoU) of 0.991,
and needs about 1.5 GB of memory with ONNX Runtime's arena and memory pattern turned off.
