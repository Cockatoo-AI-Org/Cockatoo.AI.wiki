<General Language Usage>

* [TheBloke/Mixtral-8x7B-Instruct-v0.1-GGUF](https://huggingface.co/TheBloke/Mixtral-8x7B-Instruct-v0.1-GGUF) (2023.12 released)

   |__ mistralai/Mixtral-8x7B-v0.1

   |__ mistralai/Mixtral-8x7B-Instruct-v0.1

> The Open Source Expert Model (Newest):

> Tested: Good at English. Is able to speak Chinese but easy to recover reply back by English. 
> Might need some alg setup or force setup?


* [housearch/Llama2_Traditional_Chinese_13b_Chat](https://huggingface.co/housearch/Llama2_Traditional_Chinese_13b_Chat)
   
   |__ Llama2 Chinese Version

* ChatGPT4-Turbo (API)

====================================================

<Extra: Code Usage>

1. CodeLLaMA 7b (2023)

2. [Stable-code 3B](https://stability.ai/news/stable-code-2024-llm-code-completion-release) (2024.01)

> Smaller than CodeLlama but has almost same performance as CodeLLaMA 7b that are 2.5x larger.

> Operates offline even without a GPU on common laptops such as a MacBook Air.

> 18 types of Programming Languages:
C、CPP、Java、JavaScript、CSS、Go、HTML、Ruby、Rust、Markdown、Shell、Php、Sql、R、Typescript、Python、Jupyter-Clean、RestructuredText

> ![image](https://github.com/Cockatoo-AI-Org/Cockatoo.AI/assets/27907938/277fe767-5e03-48d4-89b2-c2c0ceb6d84e)
Stable Code 3B整體架構類似LLaMA，是僅解碼器模型，使用Flash Attention 2演算法。
其中包括支援中間填補（FIM）等新功能，並使用RoPE （旋轉位置嵌入）方法，將上下文長度從16000 token拉長至100000 token。

[1][https://huggingface.co/stabilityai/stable-code-3b](https://link.zhihu.com/?target=https%3A//huggingface.co/stabilityai/stable-code-3b)

[2][https://twitter.com/StabilityAI](https://link.zhihu.com/?target=https%3A//twitter.com/StabilityAI/status/1747348018884493623)


