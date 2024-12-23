`
> from xinference_client import RESTfulClient as Client
> client = Client("http://127.0.0.1:9997")


> ######################################################
> # step1: 语音-文字
> ######################################################
> model = client.get_model("SenseVoiceSmall")
> with open("speech.mp3", "rb") as audio_file:
>     model.transcriptions(audio=audio_file.read())



> ######################################################
> # step2: 文字-文字应答
> ######################################################
> from xinference_client import RESTfulClient as Client
> client = Client("http://127.0.0.1:9997")
> model = client.get_model("qwen2.5-instruct")
> response = model.chat(
>   messages=[{"role": "system","content": "You are a helpful assistant."},{"role": "user","content": "介绍下江苏溧阳这个城市"}],  generate_config={"max_tokens": 1024, "stream": True}
> )
> for chunk in response:
>     print(chunk)


> ######################################################
> # step3:  文字-语音
> ######################################################
> model = client.get_model("CosyVoice-300M-Instruct")
> response = model.speech(input="在他讲述那个荒诞故事的过程中，他突然停下来，因为他自己也被逗笑了", voice="中文男", stream=True)
> with open("speech.mp3", "wb") as file_writer:
>     for chunk in response:
>         file_writer.write(chunk)

`