# Run AI on Your PC

A beginner's guide to running a chat AI on your own computer. Free, private, and it works without internet once it's set up.

You don't need to know how to code. Follow the steps in order.

## Contents

1. [What you're setting up](#1-what-youre-setting-up)
2. [Check your PC](#2-check-your-pc)
3. [Pick an app](#3-pick-an-app)
4. [Install it and get a model](#4-install-it-and-get-a-model)
5. [Choose a good model](#5-choose-a-good-model)
6. [Try an uncensored model](#6-try-an-uncensored-model)
7. [Chat](#7-chat)
8. [If something goes wrong](#8-if-something-goes-wrong)
9. [Words you'll see](#9-words-youll-see)
10. [Where to learn more](#10-where-to-learn-more)

## 1. What you're setting up

An AI chat like the ones online is two things:

- **A model.** One big file, usually 2 to 40 GB, that holds what the AI learned.
- **An app that runs it.** It loads the model into memory and lets you talk to it.

Online, both live on someone else's computer. Here, both live on yours. With the app this guide recommends, nothing you type leaves your PC.

The trade-off: your PC is smaller than a data center, so you'll run smaller models. They're still very useful for writing, explaining, summarizing, brainstorming and code.

## 2. Check your PC

What matters most is **memory**. The model has to fit in it.

### Find out what you have

**Windows:** press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Esc</kbd> to open Task Manager, then go to **Performance**.

- **Memory** shows your RAM, for example 16 GB.
- **GPU** shows your graphics card. Look for **Dedicated GPU memory** (VRAM), for example 8 GB.

**Mac:** open the Apple menu and choose **About This Mac**. It shows your memory, for example 16 GB. Macs with Apple Silicon (M1 and newer) share one pool of memory between the processor and the graphics, so there's no separate VRAM number. That shared memory works well for AI.

**Linux:** open a terminal and run:

```bash
free -h
```

The **Mem** line shows your RAM. If you have an NVIDIA card, run `nvidia-smi` to see its VRAM.

### Which number to use

- If you have a graphics card with 6 GB or more of VRAM, use the **VRAM**. It's much faster.
- On an Apple Silicon Mac, use your **memory minus about 6 GB**.
- Otherwise, use your **RAM minus about 4 GB** (your system needs the rest).

### What fits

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

Use [llama.cpp](https://github.com/ggml-org/llama.cpp). It's free, open source, and it doesn't go online unless you tell it to. Many other apps are built on top of it.

Here's how the popular apps compare on privacy, based on each one's own privacy policy and docs (checked December 2026):

| App | Code | When it goes online |
|---|---|---|
| **llama.cpp** | Open source | Only when you ask it to download a model. Add `--offline` and it won't connect at all. No accounts, no cloud. |
| Ollama | Open source | Downloads its own updates automatically. Its privacy policy says it may collect device and usage info, such as app version and request counts. It offers cloud models that run on Ollama's servers, and those receive your prompts. |
| LM Studio | Closed source | Checks for updates, which sends your app version, operating system and IP address. Model searches are sent too, anonymized. Paid cloud features send your prompts. Its code isn't public, so you can't check what it sends. |

Ollama and LM Studio both say your chats with **local** models stay on your PC, and that they don't keep the prompts sent to their cloud models. llama.cpp goes further. It has no background connections and no cloud models you could send a chat to by mistake. Its code is public, so anyone can check this.

Privacy policies can change. The links are in [Where to learn more](#10-where-to-learn-more) if you want to read them yourself.

**If you'd rather have an app with buttons:** LM Studio is the easiest to use, and [KoboldCpp](https://github.com/LostRuins/koboldcpp) is an open-source single-file option. If you use Ollama, you can switch off its cloud features by setting `OLLAMA_NO_CLOUD=1` (see its [FAQ](https://docs.ollama.com/faq)).

## 4. Install it and get a model

Do the steps for the app you picked.

### llama.cpp (recommended)

First install it. Follow the part for your computer, then go to [Run it](#run-it).

#### Windows

1. Open PowerShell (press <kbd>Win</kbd>, type **PowerShell**, press Enter) and install it:

   ```powershell
   winget install ggml.llamacpp
   ```

2. Close PowerShell and open it again, so it finds the new commands.

#### Mac

1. Install [Homebrew](https://brew.sh) if you don't have it. Its website shows a one-line command to copy.
2. Open Terminal (press <kbd>Cmd</kbd> + <kbd>Space</kbd>, type **Terminal**, press Enter) and install llama.cpp:

   ```bash
   brew install llama.cpp
   ```

#### Linux

Pick one:

- **Homebrew.** It works on Linux too. Install it from [brew.sh](https://brew.sh), then run:

  ```bash
  brew install llama.cpp
  ```

- **Ready-made files.** Download the Linux build from the [releases page](https://github.com/ggml-org/llama.cpp/releases) and unzip it.
- **Build it yourself.** Follow the [build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md).

#### Run it

These steps are the same on every computer. On Windows, type the commands in PowerShell. On Mac and Linux, use Terminal.

1. Pick a model on [Hugging Face](https://huggingface.co/models?library=gguf) (see step 5) and copy its name from the top of the page. It looks like `someone/model-name-GGUF`.
2. Start it. The first time, this downloads the model:

   ```bash
   llama-server -hf someone/model-name-GGUF:Q4_K_M --port 8080
   ```

3. Open `http://127.0.0.1:8080` in your browser and chat.

The model runs as long as that window stays open. Close it to stop.

**From now on, start it offline.** Once the model is downloaded, add `--offline` and llama.cpp won't connect to the internet at all:

```bash
llama-server -hf someone/model-name-GGUF:Q4_K_M --port 8080 --offline
```

More options: [llama-server guide](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md).

### Other apps

The steps below are for the alternatives from step 3. They're written for Windows.

#### LM Studio

Works on Windows, Mac and Linux.

1. Download it from [lmstudio.ai](https://lmstudio.ai) and install it.
2. Open it and go to the **Discover** (search) tab.
3. Search for a model, pick a size that fits your memory (step 2), and press **Download**.
4. When it finishes, go to the **Chat** tab, choose the model at the top, and start typing.

To use LM Studio with another chat app, open the **Developer** tab and turn the server on. Its address is `http://127.0.0.1:1234/v1`.

#### Ollama

Works on Windows, Mac and Linux. For Mac and Linux, get it from [ollama.com/download](https://ollama.com/download).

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

#### KoboldCpp

Works on Windows, Mac and Linux. Its releases page has a file for each.

1. Download `koboldcpp.exe` from its [releases page](https://github.com/LostRuins/koboldcpp/releases).
2. Download a model file ending in `.gguf` from [Hugging Face](https://huggingface.co/models?library=gguf) (see step 5).
3. Open `koboldcpp.exe`, choose the model file, and press **Launch**.
4. A chat page opens in your browser. Its address is `http://127.0.0.1:5001`.

## 5. Choose a good model

New models come out every month, so instead of a list, here's how to choose:

1. **Size first.** Pick the biggest one that fits your memory (step 2).
2. **Get the chat version.** Names with **Instruct**, **Chat** or **it** are made for conversation. "Base" models aren't.
3. **Q4_K_M is the safe choice.** It's the usual balance of quality and size. Higher numbers (Q5, Q6, Q8) are a bit better and bigger. Below Q4 gets noticeably worse.
4. **For pictures**, pick a **vision** model. It can read images you attach.
5. **"Thinking" or "reasoning" models** work through a problem before answering. Better for math and logic, slower for chat.

**Where to find models:**

- [Hugging Face](https://huggingface.co/models?library=gguf): the big public library, and where llama.cpp gets models. Look for **GGUF** files.
- [Ollama library](https://ollama.com/library), if you use Ollama
- LM Studio's built-in search, if you use LM Studio

**To compare them:** [LM Arena](https://lmarena.ai) ranks models by people's votes, and [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) talks about new ones daily.

## 6. Try an uncensored model

We recommend an **abliterated** model, also called **uncensored**.

It's a normal model with its built-in refusals removed. Most models are trained to turn down some questions. A technique called abliteration takes that behavior out, and the rest of the model stays the same. On Hugging Face, these usually have "abliterated" or "uncensored" in the name.

More and more AI tools are filtered. They decide what you're allowed to ask. A model on your own PC that answers you directly is worth having.

**What you get:**

- It doesn't lecture you or refuse normal questions about medicine, law, security, history, fiction and so on.
- You get answers instead of disclaimers.
- It's useful for writers and researchers who deal with dark or touchy topics.
- Nobody else's rules decide what you can ask.
- Because it runs on your PC, nobody sees what you ask either.

**What to watch for:**

- It can be a little less accurate than the original model.
- It will also answer things it shouldn't. You're responsible for how you use it.
- Quality depends on who made it. Some uploads are better than others.
- Stick to uploads that lots of people have downloaded.

**How to find one:** search [Hugging Face](https://huggingface.co/models?library=gguf) for `abliterated GGUF`. Pick a size that fits your memory (step 2), then run it the same way as in step 4.

## 7. Chat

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

## 8. If something goes wrong

| Problem | Fix |
|---|---|
| Very slow (a few words per second) | The model is too big, or it isn't using your graphics card. Try a smaller model, and update your [NVIDIA](https://www.nvidia.com/en-us/drivers/) or [AMD](https://www.amd.com/en/support/download/drivers.html) driver. |
| "Out of memory" or it crashes when loading | Pick a smaller model or a lower Q number. Close other big programs. |
| A chat app says "connection refused" | The server isn't running. Start the app (LM Studio server, Ollama, KoboldCpp or llama-server) and check the address. |
| A command "is not recognized" or "not found" | Close and reopen PowerShell or Terminal after installing. |
| Answers are nonsense or repeat forever | You may have a "Base" model. Get the Instruct/Chat version. |
| Disk is filling up | Models are big. Delete ones you don't use (`ollama rm`, or the My Models tab in LM Studio). |

## 9. Words you'll see

| Word | Meaning |
|---|---|
| **Model** | The AI file itself |
| **LLM** | Large language model: the kind of AI that writes text |
| **Parameters (B)** | The model's size, in billions. 8B = 8 billion. |
| **GGUF** | The file format most local apps use |
| **Quantization (Q4, Q8…)** | Shrinking a model to fit in less memory. Lower number = smaller file, lower quality. |
| **Abliterated** | A model with its built-in refusals removed. Also called uncensored. |
| **Token** | A piece of a word. Speed is measured in tokens per second (tok/s). |
| **Context** | How much of the conversation the model can see at once |
| **VRAM** | Your graphics card's memory. Fastest place to run a model. |
| **Server** | The part that runs the model and answers chat apps |
| **Port** | The number at the end of an address, like `11434`. Each app uses its own. |
| **Front end** | A chat window that talks to a server |
| **Prompt** | What you type to the model |
| **System prompt** | Instructions the model gets at the start of every chat |

## 10. Where to learn more

**Official guides**

- [LM Studio docs](https://lmstudio.ai/docs)
- [Ollama docs](https://docs.ollama.com), including [Windows](https://docs.ollama.com/windows) and [FAQ](https://docs.ollama.com/faq)
- [KoboldCpp wiki](https://github.com/LostRuins/koboldcpp/wiki)
- [llama.cpp](https://github.com/ggml-org/llama.cpp), its [server guide](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) and its [build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)

**Privacy policies** (read them yourself; they can change)

- [LM Studio desktop app privacy policy](https://lmstudio.ai/app-privacy)
- [Ollama privacy policy](https://ollama.com/privacy) and [how to turn off Ollama's cloud features](https://docs.ollama.com/faq)
- [llama.cpp `--offline` option](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)

**Models**

- [Hugging Face GGUF models](https://huggingface.co/models?library=gguf) and [what GGUF is](https://huggingface.co/docs/hub/gguf)
- [Ollama library](https://ollama.com/library)
- [LM Arena leaderboard](https://lmarena.ai)

**Community and learning**

- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/): the main community for running AI at home
- [Hugging Face LLM course](https://huggingface.co/learn/llm-course): free, if you want to understand how it works

**Install help**

- [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/): the Windows install command used above
- [Homebrew](https://brew.sh): the Mac and Linux install command used above
