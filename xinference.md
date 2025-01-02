----------------------------------------------------
conda create -n xinference python=3.11.7
conda activate xinference
conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch -c nvidia
conda install -c conda-forge pynini=2.1.5
conda install -c conda-forge ffmpeg=6
pip install "xinference[all]"
pip install matplotlib
pip install --upgrade Pillow
xinference-local --host 127.0.0.1 --port 9997
xinference launch --model-name CosyVoice-300M-SFT --model-type audio --gpu-idx 0
xinference launch --model-name SenseVoiceSmall --model-type audio --gpu-idx 0
-------------------------------------------------



docker run -d   --name xinference   -e XINFERENCE_MODEL_SRC=modelscope   -v /home/AI/models/.xinference:/root/.xinference   -v /home/AI/models/.cache/huggingface:/root/.cache/huggingface   -v /home/AI/models/.cache/modelscope:/root/.cache/modelscope   -p 9997:9997   xprobe/xinference:v0.16.1-cpu   xinference-local -H 0.0.0.0   --log-level debug 


XINFERENCE_MODEL_SRC=modelscope xinference launch --model-name SenseVoiceSmall --model-type audio
XINFERENCE_MODEL_SRC=modelscope xinference launch --model-name CosyVoice-300M --model-type audio
XINFERENCE_MODEL_SRC=modelscope xinference launch --model-engine transformers --model-name qwen2.5-instruct --size-in-billions 1_5 --model-format pytorch --quantization none
XINFERENCE_MODEL_SRC=modelscope xinference launch --model-name bge-m3 --model-type embedding
XINFERENCE_MODEL_SRC=modelscope xinference launch --model-name bge-reranker-v2-m3 --model-type rerank




CosyVoice-300M


xinference launch --model-engine Transformers --model-name qwen2.5-instruct --size-in-billions 1_5 --model-format pytorch --quantization none 
!xinference launch --model-name ChatTTS --model-type audio


curl -X 'POST' \
  'http://127.0.0.1:9997/v1/chat/completions' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen2.5-instruct",
    "messages": [
        {
            "role": "system",
            "content": "You are a helpful assistant."
        },
        {
            "role": "user",
            "content": "What is the largest animal?"
        }
    ]
  }'



docker tag  registry.cn-hangzhou.aliyuncs.com/xprobe_xinference/xinference:v1.1.0-cpu  xinference:v1.1.0-cpu


!xinference launch --model-name CosyVoice-300M-Instruct --model-type audio


  docker run \
  -p 9997:9997 \
  xinference:v1.1.0-cpu \
  xinference-local -H 0.0.0.0\


curl -X 'POST' \
  'http://127.0.0.1:9997/v1/audio/speech' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "CosyVoice-300M-Instruct",
    "input": "<The text to generate audio for>",
    # ['中文女', '中文男', '日语男', '粤语女', '英文女', '英文男', '韩语女']
    "voice": "中文女"
  }'



  model = client.get_model("CosyVoice-300M-Instruct")



from xinference.client import Client

client = Client("http://127.0.0.1:9997")
model = client.get_model("CosyVoice-300M-Instruct")

response = model.speech(
    "在面对挑战时，他展现了非凡的<strong>勇气</strong>与<strong>智慧</strong>。",
    voice="中文男"
)

curl -X 'POST' \
  'http://192.168.253.140:9997/v1/audio/speech' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "CosyVoice-300M-Instruct",
    "input": "在面对挑战时，他展现了非凡的<strong>勇气</strong>与<strong>智慧</strong>。",
    "voice": "中文男"
  }'




from xinference_client import RESTfulClient as Client
client = Client("http://127.0.0.1:9997")
model = client.get_model("qwen2.5-instruct")
response = model.chat(
  messages=[{"role": "system","content": "You are a helpful assistant."},{"role": "user","content": "介绍下江苏溧阳这个城市"}],  generate_config={"max_tokens": 1024, "stream": True}
)
for chunk in response:
    print(chunk)
