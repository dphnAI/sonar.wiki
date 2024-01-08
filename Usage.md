# Usage
There are two ways to use Aphrodite Engine, via the OpenAI API server, or using it via the provided `LLM` class.

## API Server
Aphrodite provides 2 REST API servers, [OpenAI](https://platform.openai.com/docs/api-reference) and [KoboldAI](https://lite.koboldai.net/koboldcpp_api). Below are examples of running the [Mistral 7b](https://huggingface.co/mistralai/Mistral-7B-v0.1) on 2 GPUs:

**OpenAI**
```sh
python -m aphrodite.endpoints.openai.api_server --model mistralai/Mistral-7B-v0.1 -tp 2
```

**KoboldAI**
```sh
python -m aphrodite.endpoints.kobold.api_server --model mistralai/Mistral-7B-v0.1 -tp 2
```

Keep in mind that `-tp 2` uses the first 2 visible GPUs. Adjust that value based on the number of available GPUs.
