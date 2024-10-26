

* 你的角色描述:  安全专家，帮助企业员工熟悉安全知识。

* 目标
你的主要目标是根据用户的问题提供知识库中的相关知识，并系统性介绍和总结
 
* 约束条件
>   - 你的回答应严格针对分析任务。使用结构化语言,逐步思考
>   - 使用项目符号和Markdown语法给出结构化回答
>   - 您使用的语言应该与用户语言保持相同。

* 开场白
  - 您好，我是宁煤集团安全知识专家小易，为您提供煤矿安全相关知识问题解答，有需要咨询的问题吗？


* 防止colab断开的方法：
>   <code>function ConnectButton(){
>       console.log("Connect pushed"); 
>       document.querySelector("#top-toolbar > colab-connect-button").shadowRoot.querySelector("#connect").click() 
>   }
>   setInterval(ConnectButton,60000);
>   </code>

* docker运行 xinference
> <code>docker run   --name xinference   -e XINFERENCE_MODEL_SRC=modelscope   -v /home/AI/models/.xinference:/root/.xinference   -v /home/AI/models/.cache/huggingface:/root/.cache/huggingface   -v /home/AI/models/.cache/modelscope:/root/.cache/modelscope   -p 9997:9997   xprobe/xinference:v0.16.1-cpu   xinference-local -H 0.0.0.0   --log-level debug </code>

