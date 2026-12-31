# Licences

These files are shared under the Apache License 2.0. Its text is in LICENSE-Apache-2.0.txt.

- **det.onnx, rec.onnx:** from PP-OCRv6 small, Copyright PaddlePaddle Authors, Apache License 2.0. Changed: letters outside the Latin script removed from rec.onnx, weights of both stored as 16-bit numbers.
- **food.onnx:** from ViT S/16 (AugReg, ImageNet-21k) by Google, github.com/google-research/vision_transformer, Apache License 2.0. Changed: a new last layer, trained on pictures from Open Images, and weights stored as 8-bit numbers.
- **food2.onnx:** from the picture half of SigLIP 2 B/32 (256 px) by Google, github.com/google-research/big_vision, Apache License 2.0. Changed: a new last layer that started from the food names and was trained on the pictures below, most weights stored as 4-bit numbers and the rest as 16-bit.
- **Training pictures for food2.onnx, beside Open Images:** YFCC100M (Yahoo Flickr Creative Commons 100M), only pictures listed there as CC BY 2.0.
- **Training pictures:** Open Images by Google, storage.googleapis.com/openimages/web/index.html. The pictures are listed there as CC BY 2.0 and the labels as CC BY 4.0. No pictures are in this repository.

- smart/expert-1.bin: Universal Sentence Encoder lite by Google, Apache License 2.0, numbers stored smaller. The words in it were written for CoachMate.
