# AI Assistance Disclosure

The final project brief permits and expects the use of AI assistants, and requires
that we disclose where they were used. We own every line submitted.

## Where AI assistance was used

- **Code scaffolding and debugging.** AI assistance was used while writing parts of
  the notebook — the EMNIST loader and transpose correction, the segmentation
  routine, the character-normalization function, the evaluation harness, and the
  Gradio interface — and while diagnosing errors during development.
- **Written deliverables.** AI assistance was used in drafting and editing the
  approach document, results summary, business note, and this repository's README.
- **Analysis review.** AI assistance was used to check the arithmetic in the
  threshold and cost analysis and to sanity-check our interpretation of the gap
  between character-level and plate-level accuracy.

## Where it was not used

- No AI-generated model was used as the classifier. The CNN architecture,
  training loop, and inference path are ours, implemented in PyTorch. No
  off-the-shelf OCR engine (Tesseract, EasyOCR, PaddleOCR, or any cloud OCR API)
  appears anywhere in the recognition path.
- All reported numbers come from executing our own code. No figure in any
  deliverable was estimated, predicted, or produced by an AI assistant.

## Ownership

Each team member can explain any part of the submitted code from memory. Where AI
assistance produced a first draft, we reviewed, tested, and corrected it, and we
take responsibility for the result.
