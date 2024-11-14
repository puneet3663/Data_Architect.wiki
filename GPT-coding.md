![image](https://github.com/user-attachments/assets/fa550183-5d75-4539-aa4c-5dd468a8098a)

![image](https://github.com/user-attachments/assets/3918ba50-a93f-4167-b95b-6426c8e3b0e8)

from gpt4all import GPT4All

rift_model = GPT4All(r"/home/pslearner/LLM_models/rift-coder-v0-7b-q4_0.gguf")


with rift_model.chat_session(system_prompt=""):
    response = rift_model.generate(prompt= "", max_tokens=50, temp=0.1, streaming=False)
    for x in rift_model.current_chat_session:
        print(x)
