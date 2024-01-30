# Aphrodite Engine
Aphrodite Engine is designed for serving LLMs at scale. It supports the majority of [HuggingFace](https://huggingface.co) models, including Llama, Mistral, and Mixtral.

Aphrodite also supports multiple weight quantization methods for not-at-scale use-cases. The currently supported quantization methods are [GPTQ](https://github.com/PanQiWei/AutoGPTQ), [AWQ](https://github.com/casper-hansen/AutoAWQ), [GGUF](https://github.com/ggerganov/llama.cpp), [QuIP#](https://github.com/Cornell-RelaxML/quip-sharp), [Marlin](https://github.com/IST-DASLab/marlin), and [SqueezeLLM](https://github.com/SqueezeAILab/SqueezeLLM). KV Cache quantization is supported (FP8 e5m2).

Please refer to the Installation page for instructions on how to use the engine.
