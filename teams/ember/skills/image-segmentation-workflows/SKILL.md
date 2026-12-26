---
name: image-segmentation-workflows
description: Use image segmentation models for object masks, prompt-based segmentation, automatic mask generation, extraction, annotation, and deployment.
---


# Image segmentation workflows

Use this skill when the user needs object masks, interactive annotation, object extraction, zero-shot segmentation, segmentation training-data generation, or segmentation model deployment. The default model family covered here is Meta's Segment Anything Model (SAM), but the class-level workflow also applies to SAM 2, GroundingDINO+SAM, Mask2Former, YOLO segmentation, and Detectron-style pipelines.

## Choose the segmentation approach

| Need | Prefer |
| --- | --- |
| Segment arbitrary objects with points/boxes | SAM / SAM 2 |
| Segment by text prompt | GroundingDINO + SAM |
| Real-time class-aware detection/segmentation | YOLO or Detectron2 |
| Semantic/panoptic categories | Mask2Former or domain-trained models |
| Video object segmentation | SAM 2 or video-specific trackers |

## SAM quick workflow

1. Install SAM and optional image dependencies.
2. Choose a checkpoint based on resources: ViT-B for speed/low VRAM, ViT-L for balance, ViT-H for quality.
3. Load the image and convert BGR to RGB when using OpenCV.
4. Compute image embeddings once with `SamPredictor.set_image(image)`.
5. Run prompts:
   - foreground/background points for interactive selection,
   - bounding boxes for large objects,
   - previous mask logits for iterative refinement,
   - automatic mask generation for all-object proposals.
6. Select masks by score, predicted IoU, stability score, area, or downstream task fit.
7. Export masks as binary arrays, transparent RGBA extractions, or COCO RLE depending on the consumer.

## Practical guidance

- For out-of-memory errors, use ViT-B, reduce image size, reduce automatic-generation density, or clear CUDA cache between batches.
- For poor masks, combine box prompts with foreground/background points and use iterative refinement.
- For missed small objects, increase points-per-side in automatic mask generation but expect slower runtime.
- For deployment, consider ONNX export for the mask decoder and precomputed image embeddings.
- For medical/satellite/domain imagery, convert grayscale to RGB as needed and validate masks with domain-specific quality checks.

## Support files

- `references/segment-anything-advanced-usage.md` — batching, fine-tuning, integration, and advanced SAM patterns.
- `references/segment-anything-troubleshooting.md` — common SAM issues and solutions.
