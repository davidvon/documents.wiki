docker run -d   --name xinference   -e XINFERENCE_MODEL_SRC=modelscope   -v /home/AI/models/.xinference:/root/.xinference   -v /home/AI/models/.cache/huggingface:/root/.cache/huggingface   -v /home/AI/models/.cache/modelscope:/root/.cache/modelscope   -p 9997:9997   xprobe/xinference:v0.16.1-cpu   xinference-local -H 0.0.0.0   --log-level debug 


XINFERENCE_MODEL_SRC=modelscope xinference launch --model-name SenseVoiceSmall --model-type audio
XINFERENCE_MODEL_SRC=modelscope xinference launch --model-name CosyVoice-300M --model-type audio
XINFERENCE_MODEL_SRC=modelscope xinference launch --model-engine transformers --model-name qwen2.5-instruct --size-in-billions 1_5 --model-format pytorch --quantization none