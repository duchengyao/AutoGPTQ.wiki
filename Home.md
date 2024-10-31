===========ORIGIN===========
Perplexity: 27.7188: 100%|████████████████████████| 4/4 [03:28<00:00, 52.16s/it]


===========Quantized int4===========
Perplexity: 31.4219: 100%|████████████████████████| 4/4 [03:29<00:00, 52.31s/it]


===========Load Quantized int4===========
INFO - You passed a model that is compatible with the Marlin int4*fp16 GPTQ kernel but use_marlin is False. We recommend using `use_marlin=True` to use the optimized Marlin kernels for inference. Example: `model = AutoGPTQForCausalLM.from_quantized(..., use_marlin=True)`.
INFO - The layer lm_head is not quantized.
Perplexity: 31.5312: 100%|████████████████████████| 4/4 [00:04<00:00,  1.24s/it]


===========Quantized NF4===========
Perplexity: 29.9688: 100%|████████████████████████| 4/4 [03:29<00:00, 52.33s/it]
