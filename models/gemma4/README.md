# Gemma 4

Google's Gemma 4 text models for on-device inference via Core AI.

## Supported Models

| Model          | Parameters | macOS | iOS |
| -------------- | ---------- | ----- | --- |
| Gemma 4 E2B-it | 2.6B       | No    | Yes |
| Gemma 4 E4B-it | 4.8B       | No    | Yes |

## Setup to export models

If you haven't installed `uv`, install it by

```bash
brew install uv
```

## Export models

```bash
# Gemma-4 E2B iOS (default compression: 4-bit palettized group32)
uv run coreai.llm.export gemma-4-e2b-it --platform iOS

# Gemma-4 E4B iOS
uv run coreai.llm.export gemma-4-e4b-it --platform iOS
```

**Options:**

```bash
# Full precision
uv run coreai.llm.export gemma-4-e2b-it --platform iOS --compression none

# Custom output directory
uv run coreai.llm.export gemma-4-e2b-it --platform iOS --output-dir ./my-models/

# Truncate to N layers (for debugging)
uv run coreai.llm.export gemma-4-e2b-it --platform iOS --num-layers 1 --compression none

# Preview resolved config without exporting
uv run coreai.llm.export gemma-4-e2b-it --platform iOS --dry-run
```

## Run a Core AI Language Model

### In your iOS and macOS applications via Foundation Models

```swift
import FoundationModels
import CoreAILanguageModels

let model = try await CoreAILanguageModel(resourcesAt: modelURL)

let session = LanguageModelSession(model: model)

let response = try await session.respond(to: "What is quantum computing?")

print(response)
```

### On your Mac using built-in Command Line Tool

```bash
swift run -c release llm-runner --model path/to/exported_model_folder --prompt "Hello"
```

## Benchmark a Core AI Language Model

```bash
swift run -c release llm-runner --model path/to/exported_model_folder
```

Defaults: 512 prompt tokens, 1024 generation tokens, 5 trials. Override with `-p`, `-g`, and `-n`.

## Evaluation

Perplexity score on the [`WikiText-2`](https://huggingface.co/datasets/EleutherAI/wikitext_document_level) dataset computed using the [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/wikitext/README.md) with the Core AI PyTorch models.

| Model          | Compression                     | Bits Per Weight (BPW) | Platform | Perplexity Score |
| -------------- | ------------------------------- | --------------------- | -------- | ---------------- |
| Gemma 4 E2B-it | none (`float16`)                | 16.00                 | iOS      | TBD              |
| Gemma 4 E2B-it | 4-bit palettized (group32)      | ~4.50                 | iOS      | TBD              |
| Gemma 4 E4B-it | none (`float16`)                | 16.00                 | iOS      | TBD              |
| Gemma 4 E4B-it | 4-bit palettized (group32)      | ~4.50                 | iOS      | TBD              |

[presets-info]: ../README.md#quantization-options
