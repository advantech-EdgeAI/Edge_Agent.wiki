<a name="idtop"></a><!-- 🟢TOP OF PAGE - MARKER  (BLANK LINE BELOW)   -->

# 2<!--         🟥H1🟥--><img width="105" height="1" src="https://psop.uk/wi-s" alt="Spacer">Functional Node Descriptions

Edge Agent includes various functional nodes that you can connect to build AI systems. These nodes are designed to run smoothly on Advantech Jetson AGX Thor and AGX Orin systems.

## 2.1<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">Nodes from Agent Studio

Advantech Edge Agent is built on NVIDIA's Agent Studio. These nodes handle basic tasks like running language models, processing audio and video, and storing data.

### 2.1.1<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">LLM (Large Language Model) Nodes

- **NanoLLM_ICL**: This node runs language models and vision-language models. It supports In-Context Learning (ICL). It receives text or images and outputs generated text, chat history, or tool commands.
- **UserPrompt**: Allows you to type text using your keyboard or load text from a file. 
- **AutoPrompt_ICL**: Automatically formats your input using a template. For example, it can combine an image with a text question before sending it to the AI.
- **TextStream**: Displays the AI's text output on your screen.

### 2.1.2<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Speech Nodes

- **VAD Filter**: Detects human voice. It blocks background noise to make the speech-to-text conversion more accurate.
- **Whisper ASR**: Converts spoken audio into text in real-time.
- **PiperTTS**: Converts text into spoken audio.

### 2.1.3<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Audio Nodes

- **AudioRecorder**: Saves an audio stream to a WAV file on your device. 
- **WebAudioIn**: Receives audio from a web browser. 
- **WebAudioOut**: Sends audio to a web browser.

### 2.1.4<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Video Nodes

- **VideoSource**: Captures video from USB cameras, web streams, or local video files.
- **VideoOutput**: Sends video to a screen, a web stream, or saves it to a file.
- **VideoOverlay**: Displays text information on top of the video stream. 
- **RateLimit**: Controls the speed of video or audio data to keep the system stable.

### 2.1.5<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Database Nodes

- **NanoDB_Fashion**: A memory database that stores images and text. It helps the AI search for similar images or remember past information.

> [!NOTE]<!-- NOTE ALERT -->
> For more information of the core functionalities and the general Agent Studio environment, see the official documentation at https://www.jetson-ai-lab.com/archive/agent_studio.html.

## 2.2<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">Specific Nodes and Enhancements

These nodes are specific additions developed by Advantech. They focus on object detection, system alerts, data sharing, agents, event records, voice and datasets.

### 2.2.1<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Tools Nodes

- **OpenWord_detector**: Analyzes images to find specific objects. It outputs the detection results in JSON format.
- **OpenWord_FineTune**: Allows you to train the detection model using your own images. This improves accuracy for your specific objects.
- **One_Step_Alert**: Monitors data for specific keywords. It triggers an alarm if these keywords appear too often within a set time.
- **Two_Steps_Alert**: Similar to the one-step alert, but it has a recovery feature. After an alarm starts, it waits for a "normal" keyword to turn the alarm off.
- **Save_Pics**: Automatically saves images when alert keywords appear frequently. You can choose how many images to save. 
- **MQTT_Publisher**: Packages data (like detection results) into JSON format and sends it to an MQTT server. This lets other devices receive real-time updates.

### 2.2.2<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Agent Nodes

The agent nodes (the "harness") turn a vision-language model into an agent. The model does not only answer: it decides when it needs a tool, for example to look at a camera or to start tracking an object. The harness runs the tool and gives the result back, until the model has an answer.

#### How it works

```mermaid
flowchart LR
    Q["UserPrompt / WakeWord"] --> A["AgentLoop"]
    A -- "output 5: the conversation" --> V["vLLM"]
    V -- "answer or tool calls" --> A
    A -- "output 4: tools" --> T["Tools_Hub"]
    A -- "output 4" --> K["Skills_Hub"]
    A -- "output 4" --> S["SafetyReview"]
    C["VideoSource"] --> F["FrameCache"]
    F --> T
    A -- "output 2: final answer" --> O["TextStream / KokoroTTS"]
```

1. `UserPrompt` (or `WakeWord`) sends a question to `AgentLoop`.
2. `AgentLoop` sends the conversation and the list of available tools to `vLLM`.
3. If the model calls a tool, `AgentLoop` checks it with `SafetyReview`, runs it in `Tools_Hub` or `Skills_Hub`, and adds the result (text or an image) to the conversation.
4. Steps 2 and 3 repeat until the model gives a final answer, which leaves `AgentLoop` on output 2.

`AgentLoop` outputs:

| Output | Content | Typical use |
|---|---|---|
| 2 | the final answer | `TextStream`, `KokoroTTS` |
| 3 | the chat history | logging |
| 4 | the tool providers | `Tools_Hub`, `Skills_Hub`, `SafetyReview` |
| 5 | the model backend | `vLLM` |
| 6 | the live timeline (thinking, tool calls, tool images) | the chat panel and the display page |

#### The nodes

- **AgentLoop**: Runs the conversation loop and shows it in its chat panel: the answers, a one-line card for each tool call, and a status bar. From 4.2.0, each card has an expandable **Result** with the tool's whole output, and the status bar shows the round (**Round N**) and keeps counting after a page reload. Markdown tables in answers are shown as tables (from 4.2.0). Type `/reset` (or `/clear`) in `UserPrompt` to start a new conversation. Main settings:
  - **System Prompt**: Your instructions to the model. The camera list and the tool rules are added automatically from the nodes; do not type camera names here.
  - **Thinking**: `auto`, `on` or `off`. The camera presets use `off` for faster answers.
  - **Max Output Tokens**: The longest answer per model call.
  - **Max Rounds**: A safety limit on model calls per question.
  - **Keep Images**: How many of the newest tool images stay in the conversation (default `2`). Older images are dropped, so answers do not slow down as the conversation grows.
  - **Compact At / Compact To**: When the conversation fills `85%` of the context, older parts are summarized down to `60%`, so a long conversation keeps going.
  - **Save Conversation** (from 4.2.0, off by default): On keeps the conversation when Edge Agent restarts or the same preset is loaded again. Images are not kept, and confirmations are asked again. `/reset` deletes it.
  - Long tool results (from 4.2.0): the model gets the beginning and the end with a note of what was left out; the whole result is kept, and the model can read the rest with `read_tool_output`, a tool that appears only after a result was shortened.
- **vLLM**: Runs the model with vLLM on the Jetson. The **Model** list holds the models tested with Edge Agent. **Endpoint** (from 4.2.0): the address of another service that has already loaded a model (for example AI Support's, `http://127.0.0.1:8051`); the node then uses that model instead of loading a second copy. From 4.2.0 you can also add other HuggingFace models: choose **+ Add a HuggingFace model…** at the bottom of the list (its search box only searches the list), enter the name as `org/name` (for example `Qwen/Qwen3-VL-4B-Instruct`), press **Add**, then **Okay**; the model downloads the first time the node starts. In the node's settings, **Verify this model** asks it five short questions (English, Chinese, an image, a tool call, thinking), and **My models** lists the models you added with **Delete** (files of a model still in use are deleted once no node uses it). A model whose repository ships its own Python code asks for your permission before it loads. Downloads show their progress every minute, and a model that cannot load says why in plain words (for example an architecture vLLM does not support, or not enough memory). The first load compiles the model and keeps the result in `data/vllm_cache`, so later loads are faster.
  - **GPU Memory (GB)** (from 4.3.0): the memory for the model and its cache, in GB, the same number on every Jetson. It replaces **GPU Memory Utilization**: presets saved before 4.3.0 keep working (on Jetson AGX Orin their fraction is converted to the same GB as on Jetson AGX Thor), and the old setting still works in 4.x and will be removed in a future 5.0.0 release. A value below what the model was tested with, or more than this Jetson can give, shows a warning and loads anyway.
  - Qwen4 (from 4.3.0): the list adds `nvidia/Qwen4-35B-A3B-FP4-Local` and `Qwen/Qwen4-35B-A3B-FP8`. **Ngram Table On Disk** keeps the model's n-gram table in its files and reads only the rows it needs: about 11 GB less memory (FP4 build), answers come as fast, a long question takes about 10% longer to read. With it on, the FP4 build runs at 38.4 GB, also on a 64 GB Jetson AGX Orin (there an answer sometimes pauses for about 30 seconds; the cause is still being investigated).
  - **Answer Choices** (from 4.3.0, for example `Yes,No`): every answer to the node's own input (for example a detection preset's question about each frame) is one of these words. Write them exactly as the prompt asks for them, capitals included. Conversations through `AgentLoop` are not limited.
  - **Use Finetune Model** and **Project Name**: load an adapter trained with `vLLM_FineTune` (chapter 3.15).
- **Tools_Hub**: The tool box. Each group of tools can be switched on or off in its dialog (double-click the node):
  - Camera: `list_camera_sources`, `read_camera_frame`.
  - Object tracking: `start_tracking`, `track_object_in_frame`, `stop_tracking`, `get_tracked_objects`; tick **Show the object tracking panel** to show the panel. From 4.1.0, `start_tracking` can keep only the objects that match a description (for example people wearing a hat): connect `Tools_Hub` output 3 (judge) to the `vLLM` node, which checks the candidates, and a box shows once the match is confirmed. The camera presets are wired this way; their vLLM node is set to `max_num_seqs` 2 so that checking does not hold up the answers.
  - Files and commands: `read_file`, `write_file`, `edit_file`, `run_command` (writing, editing and running a command ask for confirmation).
- **FrameCache**: Keeps the latest frame of one camera for the camera tools. Connect `VideoSource` → `FrameCache`. Its **Description** tells the model what the camera is (for example "USB camera above the desk"), not what it sees today.
- **Skills_Hub**: A library of skills, each a `SKILL.md` file with instructions for a longer task. The model sees a short list of skills and loads one with `load_skill` when it needs it.
- **SafetyReview**: Each tool declares a risk level. A risky call waits in the chat panel for **Confirm**, **Deny** or **Allow for this conversation**, and the model cannot approve its own calls.

#### Building your own agent

The easiest start is the preset `Harness-Chat-Vision-USB` ([3.9](03.09-preset-projects)). To build one from scratch:

1. Add `VideoSource` → `FrameCache` for each camera (and `VideoOutput` to watch it). Give each `FrameCache` a name and a description.
2. Add `UserPrompt` → `AgentLoop`.
3. Connect `AgentLoop` output 4 to `Tools_Hub`, `Skills_Hub` and `SafetyReview`, and output 5 to `vLLM`.
4. Connect `AgentLoop` output 2 to `TextStream` (or `KokoroTTS` for spoken answers).
5. Write your instructions in the `AgentLoop` system prompt, and switch on only the tools the agent needs in `Tools_Hub`.

#### Adding your own tools and skills

| You want the agent to… | Add a | Where |
|---|---|---|
| **do** something new: read a sensor, call a service, control a device | **tool** (a Python function) | `nano_llm/plugins/harness/tools/<name>.py` |
| **use its tools better** for one kind of request: the steps, the order, the usual mistakes | **skill** (a `SKILL.md` file) | `nano_llm/plugins/harness/skills/<name>/SKILL.md` |

A skill adds no ability: it is instructions. If the agent cannot do the job with the tools it has, write a tool. Both templates below are also in `nano_llm/plugins/harness/templates/` (`my_tool.py.example`, `SKILL.md.example`, and a `README.md` with the details).

**Add a tool**

1. Save this file as `nano_llm/plugins/harness/tools/disk_usage.py` (any name that ends in `.py` and does not start with `_`):
   ```python
   import os
   import shutil

   from nano_llm.plugins.harness.tool_contract import ToolError, ToolOutput, register_tool


   def get_disk_usage(path: str = "/data"):
       """Return the used and free space of the disk that holds a folder. Use it when the
       user asks how much storage is left. It does not list files or folder sizes.

       Args:
           path: absolute path of any folder on the disk, /data by default.
       """
       if not os.path.isdir(path):
           raise ToolError(f"no such folder: '{path}'.")
       usage = shutil.disk_usage(path)
       used, free = usage.used / 1024 ** 3, usage.free / 1024 ** 3
       return ToolOutput(text=f"{path}: {used:.1f} GB used, {free:.1f} GB free.")


   register_tool(get_disk_usage, risk="low", refetchable=True, parallel_safe=True)
   ```
2. Load the preset again (**Agent → Load**). The new tool is listed in `Tools_Hub` (double-click it) and is **switched on in every agent preset**: untick it where it should not be used.
3. Ask, for example, "How much space is left on /data?". The chat panel shows a card for the tool call and its result.

The model chooses a tool only from its function name, its docstring and its arguments, so the docstring says what the tool does, when to use it and what it cannot do, and every argument has a type (`str`, `int`, `float`, `bool`) and a line under `Args:`. Raise `ToolError` for an expected failure: the message goes back to the model and the conversation goes on.

| `register_tool` setting | Meaning |
|---|---|
| `risk="low"` / `"high"` | `high` waits for **Confirm** in the chat panel (needs `SafetyReview`): use it for tools that write, delete, move hardware or run commands |
| `refetchable=True` | an old result may be dropped when a long conversation is compacted |
| `parallel_safe=True` | it only reads, so it may run at the same time as other tool calls |

A tool call stops after 120 seconds (`AgentLoop` **Tool Timeout**).

**Add a skill**

1. Save this file as `nano_llm/plugins/harness/skills/check_storage/SKILL.md`:
   ```markdown
   ---
   name: check_storage
   description: The user asks whether the storage is full or how much space is left.
   ---

   ## Steps

   1. Call `get_disk_usage` for the folder the user asks about (`/data` when they do not say).
   2. If less than 10 % is free, say so first and suggest deleting old event clips in the Event Log.
   3. Give the free space in GB, rounded to one decimal.

   ## Common mistakes

   - Do not guess a number: call the tool every time, the free space changes.
   ```
2. Load the preset again. The skill is listed in `Skills_Hub`.

Only `name` (the folder name) and `description` are always in the model's prompt; the model reads the rest when it calls `load_skill`, so the description says which requests the skill is for. Other files in the skill folder are listed for the model to read with `read_file`.

Files you add stay when you update Edge Agent with `git pull`.

### 2.2.3<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Event Nodes

These nodes keep a record of alerts. Wiring: `VideoSource` → `EventRecorder`; the alert node → `EventRecorder`; `EventRecorder` → `EventSummarizer` → `EventLog`, and `EventSummarizer` → `vLLM`.

- **EventRecorder**: Saves a video clip and a thumbnail of each alert, including a few seconds before it started.
- **EventSummarizer**: Sends frames of the clip to a vision-language model and receives a summary, the steps and the outcome.
- **EventLog**: Shows the latest events as cards; click one to play its clip.

### 2.2.4<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Voice Nodes

- **WakeWord**: Passes a sentence to the agent only after the wake word, and lets you follow up for a few seconds without it. It filters the echo of the spoken answers. **Follow Up Seconds** (from 4.1.0) sets how long after an answer a question needs no wake word; `0` means every question needs it, which suits a crowded place where nearby talk would otherwise be taken as a question.
- **WakeWordFeedback**: Tells `WakeWord` what is being said and played, so the follow-up window and the echo filter work.
- **KokoroTTS**: Converts text into natural Chinese and English speech.

### 2.2.5<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Dataset and Generation Nodes

- **AutoLabeler**: Labels images with YOLO-World from a list of class names.
- **DatasetLoader**: Uploads a folder of images from your browser and sends them one by one.
- **PromptBuilder** and **VLMLabelParser**: Ask a vision-language model for boxes and read the boxes from its answer.
- **DatasetCollector**: Collects labeled images and exports them as a COCO, YOLO or VOC dataset for download.
- **Cosmos3Generator**: Generates pictures and short videos with NVIDIA Cosmos3-Nano.
- **Image_Input**: Uploads a picture from your browser, for example as the first frame of a generated video.

### 2.2.6<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Performance Monitoring

- **PerformanceMonitor**: A dashboard for edge inference, in the Plugins menu. It works with any preset and needs no wires; it is not part of the agent nodes. The compact tab shows the model, the last response time and speed, GPU load and power. The detail tab shows, per question, the time to first token, the decode and prefill speed and the tool calls, plus 10-minute GPU, power and memory charts.
  - What it shows depends on the preset: GPU load, power and memory for every preset; Whisper and Kokoro times for the voice presets; the per-question figures for the agent presets (`Harness-Chat-Vision-*`).
  - The same figures are collected without the node at `https://IP_ADDRESS:8050/api/metrics?turns=20&history=0`.

### 2.2.7<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Custom_func Nodes

You can create your own custom nodes using Python to add new features to your pipeline.

  1. To make a custom plugin, write a Python file and place it in the `custom_func` folder.
  2. Your code must inherit from the standard `Plugin` class. 
  3. The system includes an example called `RecDetRes`. This example takes complex JSON detection results and converts them into a simple text string.

  <a name="idend"></a><!-- END OF PAGE – 🟥🟥🟥🟥🟥 MARKER 🔼🔼                      -->