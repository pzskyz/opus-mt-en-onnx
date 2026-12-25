# OPUS-MT Japanese, Korean and Chinese to English, ONNX int8

Unofficial conversion for [ONNX Runtime](https://onnxruntime.ai) of three translation models by the [Language Technology Research Group at the University of Helsinki](https://huggingface.co/Helsinki-NLP). It is not affiliated with or endorsed by them. All credit for the models goes to their authors.

| Original | Revision | License |
|---|---|---|
| [opus-mt-ja-en](https://huggingface.co/Helsinki-NLP/opus-mt-ja-en) | `0770961a39ba6bd66305b149c3f4110bcafca2e6` | [Apache-2.0](LICENSE-APACHE-2.0.txt) |
| [opus-mt-ko-en](https://huggingface.co/Helsinki-NLP/opus-mt-ko-en) | `e42d1f41b66194e6d10512f8a27bebc1f4f5097e` | [Apache-2.0](LICENSE-APACHE-2.0.txt) |
| [opus-mt-zh-en](https://huggingface.co/Helsinki-NLP/opus-mt-zh-en) | `cf109095479db38d6df799875e34039d4938aaa6` | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) |

Each conversion is shared under the license of its original. If you redistribute one, credit the original authors.

Download the files from [Releases](https://github.com/pzskyz/opus-mt-en-onnx/releases). Each language needs its encoder and its decoder, about 140 MB together.

## Changes from the originals

- Exported the PyTorch weights to ONNX with Optimum.
- Quantized to 8 bits, dynamically and per channel. No retraining or fine-tuning.
- Moved the cross-attention keys and values from the decoder to the encoder, so one decoder file does every step.

## Usage

- **Encoder:** takes `input_ids` and `attention_mask`, and returns `past_key_values.N.encoder.key` and `.value`.
- **Decoder:** takes those unchanged at every step, plus `encoder_attention_mask`, the last token as `input_ids`, and `past_key_values.N.decoder.*`. Start the latter empty, with shape `[1, 8, 0, 64]`, then pass back the `present.N.decoder.*` outputs.
- **Tokens:** the padding token starts the output (60715 for Japanese, 65000 for Korean and Chinese) and must never be picked as output. Token 0 ends both the input and the output.
- **Tokenizer:** use the files of the original models.
