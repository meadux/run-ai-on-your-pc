# Run AI on Your PC

A beginner's guide to running a chat AI on your own computer. Free, private, and it works without internet once it's set up.

You don't need to know how to code. Follow the steps in order.

## Contents

1. [What you're setting up](#1-what-youre-setting-up)
2. [Check your PC](#2-check-your-pc)
3. [Pick an app](#3-pick-an-app)
4. [Install it and get a model](#4-install-it-and-get-a-model)
5. [Choose a good model](#5-choose-a-good-model)
6. [Chat](#6-chat)
7. [If something goes wrong](#7-if-something-goes-wrong)
8. [Words you'll see](#8-words-youll-see)
9. [Where to learn more](#9-where-to-learn-more)

## 1. What you're setting up

An AI chat like the ones online is two things:

- **A model.** One big file, usually 2 to 40 GB, that holds what the AI learned.
- **An app that runs it.** It loads the model into memory and lets you talk to it.

Online, both live on someone else's computer. Here, both live on yours. Nothing you type leaves your PC.

The trade-off: your PC is smaller than a data center, so you'll run smaller models. They're still very useful for writing, explaining, summarizing, brainstorming and code.

## 2. Check your PC

What matters most is **memory**. The model has to fit in it.

**Find out what you have.** Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Esc</kbd> to open Task Manager, then go to **Performance**.

- **Memory** shows your RAM, for example 16 GB.
- **GPU** shows your graphics card. Look for **Dedicated GPU memory** (VRAM), for example 8 GB.

**Which number to use:**

- If you have a graphics card with 6 GB or more of VRAM, use the **VRAM**. It's much faster.
- If not, use your **RAM minus about 4 GB** (Windows needs the rest).

**What fits:**

| Memory for the model | Try models up to |
|---|---|
| 4 GB | 3B |
| 8 GB | 8B |
| 12 GB | 14B |
| 16 GB | 20B |
| 24 GB | 32B |
| 48 GB | 70B |

"8B" means 8 billion parameters. Bigger is smarter but slower and needs more memory. You'll see this number in every model's name.

> **Rule of thumb:** a model's file takes about **0.6 GB per billion parameters** at the usual quality setting (Q4). Leave 1 to 2 GB extra for the conversation itself.

**Graphics cards:** NVIDIA cards are the easiest. AMD and Intel cards work too, best in LM Studio and llama.cpp. No graphics card is fine; it's just slower.

## 3. Pick an app

All of these are free. If you're unsure, pick **LM Studio**.

| App | Best for | How it works |
|---|---|---|
| [LM Studio](https://lmstudio.ai) | Total beginners | One app with buttons: search for a model, download it, chat. |
| [Ollama](https://ollama.com) | Simple and light | Runs in the background. You type short commands to get models. |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | Stories and roleplay | One file you download and open. No install. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | People who want full control | The engine most of the others are built on. Commands only. |

All four also work on Mac and Linux. This guide shows Windows.

## 4. Install it and get a model

Do the steps for the app you picked.

### LM Studio

1. Download it from [lmstudio.ai](https://lmstudio.ai) and install it.
2. Open it and go to the **Discover** (search) tab.
3. Search for a model, pick a size that fits your memory (step 2), and press **Download**.
4. When it finishes, go to the **Chat** tab, choose the model at the top, and start typing.

To use LM Studio with another chat app, open the **Developer** tab and turn the server on. Its address is `http://127.0.0.1:1234/v1`.

### Ollama

1. Install it. Either download it from [ollama.com/download](https://ollama.com/download/windows), or open PowerShell and run:

   ```powershell
   winget install Ollama.Ollama
   ```

2. Find a model in the [Ollama library](https://ollama.com/library). Each page shows the command to get it.
3. Open PowerShell and run it, using the model's name:

   ```powershell
   ollama run <model-name>
   ```

   The first time, it downloads the model. Then you can chat right there. Type `/bye` to leave.

Handy commands:

| Command | What it does |
|---|---|
| `ollama list` | Shows the models you've downloaded |
| `ollama ps` | Shows what's loaded right now |
| `ollama rm <model-name>` | Deletes a model to free up space |

Ollama keeps running in the background (look for its icon by the clock). Its address for other apps is `http://127.0.0.1:11434/v1`.

### KoboldCpp

1. Download `koboldcpp.exe` from its [releases page](https://github.com/LostRuins/koboldcpp/releases).
2. Download a model file ending in `.gguf` from [Hugging Face](https://huggingface.co/models?library=gguf) (see step 5).
3. Open `koboldcpp.exe`, choose the model file, and press **Launch**.
4. A chat page opens in your browser. Its address is `http://127.0.0.1:5001`.

### llama.cpp

1. Open PowerShell and install it:

   ```powershell
   winget install ggml.llamacpp
   ```

2. Close and reopen PowerShell, then start a model straight from Hugging Face:

   ```powershell
   llama-server -hf <user>/<model>-GGUF:Q4_K_M --port 8080
   ```

   Replace `<user>/<model>-GGUF` with the name shown at the top of the model's Hugging Face page.

3. Open `http://127.0.0.1:8080` in your browser to chat.

More options: [llama-server guide](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md).

## 5. Choose a good model

New models come out every month, so instead of a list, here's how to choose:

1. **Size first.** Pick the biggest one that fits your memory (step 2).
2. **Get the chat version.** Names with **Instruct**, **Chat** or **it** are made for conversation. "Base" models aren't.
3. **Q4_K_M is the safe choice.** It's the usual balance of quality and size. Higher numbers (Q5, Q6, Q8) are a bit better and bigger. Below Q4 gets noticeably worse.
4. **For pictures**, pick a **vision** model. It can read images you attach.
5. **"Thinking" or "reasoning" models** work through a problem before answering. Better for math and logic, slower for chat.

**Where to find models:**

- [Ollama library](https://ollama.com/library), if you use Ollama
- LM Studio's built-in search
- [Hugging Face](https://huggingface.co/models?library=gguf): the big public library. Look for **GGUF** files.

**To compare them:** [LM Arena](https://lmarena.ai) ranks models by people's votes, and [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) talks about new ones daily.

## 6. Chat

You can chat inside the app you installed. If you'd like a nicer chat window that saves your conversations, connect a separate chat app to its address:

| App | Address to enter |
|---|---|
| LM Studio | `http://127.0.0.1:1234/v1` |
| Ollama | `http://127.0.0.1:11434/v1` |
| KoboldCpp | `http://127.0.0.1:5001/v1` |
| llama.cpp | `http://127.0.0.1:8080/v1` |

Free chat apps that work this way include [Jan](https://jan.ai) and [Open WebUI](https://openwebui.com).

**Tips for better answers:**

- Say what you want and how long: "Explain this in 3 short bullet points."
- Give it the text to work on instead of asking it to remember things.
- Small models can be confidently wrong. Double-check facts that matter.
- Start a new chat when you change topics. Long chats slow down and lose focus.

## 7. If something goes wrong

| Problem | Fix |
|---|---|
| Very slow (a few words per second) | The model is too big, or it isn't using your graphics card. Try a smaller model, and update your [NVIDIA](https://www.nvidia.com/en-us/drivers/) or [AMD](https://www.amd.com/en/support/download/drivers.html) driver. |
| "Out of memory" or it crashes when loading | Pick a smaller model or a lower Q number. Close other big programs. |
| A chat app says "connection refused" | The server isn't running. Start the app (LM Studio server, Ollama, KoboldCpp or llama-server) and check the address. |
| A command "is not recognized" | Close and reopen PowerShell after installing. |
| Answers are nonsense or repeat forever | You may have a "Base" model. Get the Instruct/Chat version. |
| Disk is filling up | Models are big. Delete ones you don't use (`ollama rm`, or the My Models tab in LM Studio). |

## 8. Words you'll see

| Word | Meaning |
|---|---|
| **Model** | The AI file itself |
| **LLM** | Large language model: the kind of AI that writes text |
| **Parameters (B)** | The model's size, in billions. 8B = 8 billion. |
| **GGUF** | The file format most local apps use |
| **Quantization (Q4, Q8…)** | Shrinking a model to fit in less memory. Lower number = smaller file, lower quality. |
| **Token** | A piece of a word. Speed is measured in tokens per second (tok/s). |
| **Context** | How much of the conversation the model can see at once |
| **VRAM** | Your graphics card's memory. Fastest place to run a model. |
| **Server** | The part that runs the model and answers chat apps |
| **Port** | The number at the end of an address, like `11434`. Each app uses its own. |
| **Front end** | A chat window that talks to a server |
| **Prompt** | What you type to the model |
| **System prompt** | Instructions the model gets at the start of every chat |

## 9. Where to learn more

**Official guides**

- [LM Studio docs](https://lmstudio.ai/docs)
- [Ollama docs](https://docs.ollama.com), including [Windows](https://docs.ollama.com/windows) and [FAQ](https://docs.ollama.com/faq)
- [KoboldCpp wiki](https://github.com/LostRuins/koboldcpp/wiki)
- [llama.cpp](https://github.com/ggml-org/llama.cpp) and its [server guide](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)

**Models**

- [Hugging Face GGUF models](https://huggingface.co/models?library=gguf) and [what GGUF is](https://huggingface.co/docs/hub/gguf)
- [Ollama library](https://ollama.com/library)
- [LM Arena leaderboard](https://lmarena.ai)

**Community and learning**

- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/): the main community for running AI at home
- [Hugging Face LLM course](https://huggingface.co/learn/llm-course): free, if you want to understand how it works

**Windows help**

- [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/): the install command used above
