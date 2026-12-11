# Arabic Dialect Phone STT

Open speech-to-text (ASR) model for **Egyptian and Gulf Arabic phone calls**, built and released openly by [Echolytics](https://echolytics.tech) (Cairo, Egypt).

## Why

Most open ASR models are trained on clean, wideband, Modern Standard Arabic. Real customer-service calls in Egypt and the Gulf are dialectal, code-switched with English, noisy, and narrowband (8 kHz). Word error rates on this audio are still high, and there is no strong open model for it.

## Plan

1. Base model: fine-tune an open multilingual ASR model (Whisper large-v3 / turbo class) with LoRA and full fine-tuning experiments.
2. Data: public dialectal Arabic speech corpora (Egyptian + Gulf), resampled and augmented to simulate telephony (8 kHz, codecs, line noise).
3. Evaluation: open benchmark of dialectal phone-call audio, reporting WER/CER per dialect against current open baselines.
4. Release: model weights, training code, evaluation scripts and results under Apache-2.0, plus a write-up of what worked.

## Status

Early stage. Training code, data recipes and benchmarks will be published here as work progresses.

## Compute

We are an early-stage, self-funded team. GPU compute grants are what make this project possible, and supporters will be credited here.

## License

Apache-2.0
