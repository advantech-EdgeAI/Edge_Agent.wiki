This page introduces the functions of each node in the Edge Agent (v1.1.0) toolbar.

The information in this page is largely adapted from [Nvidia's Agent Studio tutorial page](https://www.jetson-ai-lab.com/agent_studio.html). The features implemented by Advantech are placed under "Tools" section of the toolbar. Tools include:

- OwlVit object detection model
- One step alert
- Two step alert
- Save pictures from alert
- MQTT publisher

## LLM

### **NanoLLM_ICL**
Loads a quantized LLM/VLM using MLC (for speed), AWQ (for quality), or HF Transformers (for compatibility).
Also supports ICL (In-Context Learning).

**Inputs:**
- `str`, `list[str]`, `np.ndarray`, `torch.Tensor`, `cudaImage`, `PIL.Image`

**Commands:**
- `/reset`, `/refresh`, `/generate` (these inputs control the chat)

**Outputs:**
- `delta`: The latest detokenized text generated
- `partial`: All generated text in the response so far
- `final`: The complete response at the end of the request
- `words`: Similar to `delta`, but with at least one word at a time
- `history`: A list of messages in the chat history (as dictionaries)
- `tools`: Enables the bot to call functions in connected plugins

### **AutoPrompt_ICL**
Automatically applies a template when new data arrives. For example, the template `"<image> Describe the image"` tags each incoming image with a text prompt, typically for use with VLMs. AutoPrompt can generate structured messages referencing previous inputs, such as `Image 1: <image> Image 2: <image>` or using `<text>` for the last received text. These recent inputs follow a last-in, first-out (LIFO) sequence.

AutoPrompt_ICL also supports In-Context Learning (ICL). Users can input images as ICL inputs by enclosing the image path in triple quotes (`'''my_image.png'''`).

Users can also determine whether to use ROI and set the ROI region with coordinates.

### **UserPrompt**
Allows text input via keyboard, either through the terminal or a text box in the UI. Additionally, it can load prompts from text or JSON files, which can reference other files for loading.

### **Textstream**
A basic plugin for displaying any system text stream in a UI text box. For ASR or LLM sources, it can highlight partial and final responses in different colors.

## Speech

### **WhisperASR**
Whisper-based streaming speech-to-text using TensorRT ([GitHub repo](https://github.com/NVIDIA-AI-IOT/whisper_trt)). Supports `tiny` (39M), `base` (74M), and `small` (244M) Whisper models.

**Inputs:**
- `audio bytes`, `list[int]`, `np.ndarray`, `torch.Tensor` (int16, float32)

**Outputs:**
- `final`: The complete text transcript of the spoken segment
- `partial`: Rolling transcript of words spoken so far

### **PiperTTS**
Piper-based text-to-speech using CUDA and onnxruntime ([GitHub repo](https://github.com/rhasspy/piper)). Populates a list of available Piper models for download, including speaker voices for multi-speaker models. The default model is `en_US-libritts-high`. Includes controls for voice speed.

**Inputs:**
- `str` (individual words, sentences, or entire passages for synthesis)

**Outputs:**
- `audio`: `np.ndarray` (int16), sampled at 16kHz (low quality) or 22.5kHz (medium/high quality)

### **VAD Filter**
A voice activity detection model using Silero. Filters incoming audio unless it exceeds the VAD threshold, reducing spurious transcripts from background noise.

**Inputs:**
- `audio bytes`, `list[int]`, `np.ndarray`, `torch.Tensor` (int16, float32)

**Outputs:**
- `audio`: `np.ndarray` or `torch.Tensor` (only when VAD confidence > threshold)

## Audio

### [**AudioRecorder**](https://github.com/dusty-nv/NanoLLM/blob/main/nano_llm/plugins/audio/audio_output.py)
Saves an audio stream to a WAV file on the server.

### [**WebAudioIn**](https://github.com/dusty-nv/NanoLLM/blob/main/nano_llm/plugins/audio/web_audio.py)
Receives audio samples streamed from the client over WebSockets.

### [**WebAudioOut**](https://github.com/dusty-nv/NanoLLM/blob/main/nano_llm/plugins/audio/web_audio.py)
Transmits audio samples to the client over WebSockets.

## Video

### **VideoSource**
Captures images from a camera (V4L2/CSI), network streams (RTP, RTSP), or video files (MP4, MKV, AVI, FLV).

### **VideoOutput**
Outputs H264/H265-encoded video to a network stream (RTP, RTSP, WebRTC), ROI, display, or saves it to a file (MP4, MKV, AVI, FLV).

### **VideoOverlay**
Overlays text on video streams for a HUD or OSD-style display.

### **RateLimit**
Limits transmission speed to a specified rate, applicable to both video and audio.

## Database

### **NanoDB_Fashion**
An optimized in-memory multimodal vector database for text-to-image (txt2img) and image-to-image (img2img) similarity searches and image tagging. Simply place images in a folder, and a tailored database is generated instantly. Supports insert/delete operations and retrieval-augmented generation (RAG) searches.

## Tools

### **OwlVit_detector**
Uses TensorRT-accelerated OWLv2 for detection tasks.

**Inputs:** `cudaImage`, `PIL.Image`

**Outputs:**
- `image`: The detection visualized output
- `message`: The detection status output
- `MQTT`: The detection JSON result for MQTT

### **One_Step_Alert**
Triggers alerts based on keyword frequency within a specified time window.

### **Two_Steps_Alert**
Monitors alert keywords. If an alert is triggered, it checks for a "normal" keyword within a set timeframe. If found, the alert resets; otherwise, the alarm continues.

### **Save_Pics**
Monitors alert keywords and saves images if the frequency exceeds a set threshold. Users can configure the number of images to store.

### **MQTT_Publisher**
An MQTT publisher that receives Python dictionary messages, packages them, and sends them to a predefined broker under a specified topic.

## Tips & Tricks

### **UI**
- Add elements to the agent pipeline via the title bar menus or by right-clicking inside the editor.
- Right-click to place new elements precisely at the cursor’s location.
- Right-click a component and click the small **X** button in the top-right corner to remove it.
- Click a node in the graph to open its grid widget; click again to open the settings dialog.

### **Save & Load**
- Click **Save** under the **Agent** menu to store the current pipeline as JSON.
- Presets are stored in `jetson-containers/data/nano_llm/presets`.
- Preconfigured subgraphs (ASR, TTS, video VLM) are available for quick use.

### **Memory & Performance**
- Monitor CPU/GPU usage in the top-right corner.
- Use the **RateLimiter** plugin to manage data flow.
- To free memory, use **New** in the **Agent** menu or add `/reload` to the URL.

## Create a New Project

1. Click **Agent** in the top-right corner.
2. Select **New** to create a new project.
   
   ![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image5.png)

- Click **Save As** to save the current project under a new name.
- Click **Discard** to proceed without saving.

   ![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image6.png)

