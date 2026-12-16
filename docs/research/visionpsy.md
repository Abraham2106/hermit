# VisionPsy2: Tether's on-device vision model, and what it means for Hermit

Read 2026-12-16 from the blog (https://huggingface.co/blog/qvac/visionpsy2-blog), the model cards (https://huggingface.co/qvac/VisionPsy2-850M-GGUF, https://huggingface.co/qvac/VisionPsy2-490M-GGUF) and the code (https://github.com/tether-ai-research/qvac-visionpsy2). The numbers are Tether's own; Hermit's evals check the ones that matter here.

## Facts

- **What:** VisionPsy2-850M is a full fine-tune of Qwen3.5-0.8B, the same base as BotPsy (about 750M language model and a 100M vision encoder). VisionPsy2-490M is a pruned and distilled version (16 layers). Released 2026-12-03. Apache 2.0.
- **Trained for:** questions about a single image, documents and charts, text in images, receipts and forms, several images at once, maths and science, help through the camera. **Not trained on app screens:** the blog lists reading screens as future work and reports no screen benchmark.
- **Scores (850M):** average 69.3 over 26 benchmarks (Qwen3.5-0.8B 59.7); DocVQA 95.6, OCRBench 87.5, MMBench 76.6, MathVista 68.7.
- **Languages:** "multilingual (full Qwen3.5 vocabulary)". Tether's own evals cover English and Chinese. **Spanish is not measured.**
- **Files (850M):** `q4_k_m-imat` 463.7 MB plus the vision projector `mmproj-VisionPsy2-850M-q8.gguf` 113.6 MB, about 577 MB together. The 490M is about 358 MB together.
- **Memory:** peak about 1.2 GB with a 512 px image and 1.4 GB at 2048 px (850M); 0.8 to 1.0 GB (490M).
- **Speed on a Galaxy S26+ (Q4_0, one 512 px image):** first token about 2.1 s, then 75 tokens per second (850M); 1.9 s and 120 tokens per second (490M).
- **Runtime:** llama.cpp with multimodal support (`llama-server --jinja`, thinking off through `--chat-template-kwargs '{"enable_thinking":false}'`), and the QVAC SDK 0.24 with `projectionModelSrc`. The SDK's defaults differ from Tether's evaluation (context 1024, image tokens 8 to 4096, repeat penalty 1.1), so Hermit sets them explicitly.
- **Prompting:** image before text, thinking off, greedy decoding. Its template has tool-call markup, but tool calling is not claimed or evaluated.

## What it means for Hermit

1. **A reader, not a second brain.** VisionPsy reads the image and writes what it sees as text. That text enters the turn as untrusted (FR-CAGE-04), the way a WhatsApp message or a web page does. BotPsy still chooses the skills, and the cage decides. An image cannot approve anything or add a trusted memory, and instructions written in an image are text someone else wrote.
2. **Optional, loaded on demand.** It downloads only when the user first attaches an image and agrees, with the size shown, and it loads only while an image is being read. The phone never holds both models' peak memory at once.
3. **On the phone only.** No image leaves the phone; it is read where it was attached.
4. **Three things to measure before it ships:**
   - Spanish: questions and answers about Spanish receipts, documents and signs (ASM-27).
   - Memory and speed on the S26 Ultra with BotPsy loaded (ASM-26).
   - 850M against 490M on the same cases: the smaller one wins if it passes the same bar.
5. **Not for operating apps.** Without screen training it is not a basis for phone control; that decision stays with SL-59.
