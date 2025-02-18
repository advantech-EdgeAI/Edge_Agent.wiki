Smoke and fire detection are crucial in public safety applications. This guide demonstrates how to use the VLM model to analyze image footage for smoke and fire presence. When detected, an alarm is triggered immediately.

_**Please load Smoke_alert_webrtc_advan/ Fire_alert_webrtc_advan in Presets for quick start.**_

![](https://github.com/advantech-EdgeAI/edge_agent/blob/main/images/media/image12.png)

![](https://github.com/advantech-EdgeAI/edge_agent/blob/main/images/media/image13.png)

### VideoSource

In the "Video" section of the toolbar, locate and select the "VideoSource Node." Configure the settings as follows:

- **Input**: Select the video file location (Smoke: `/data/videos/demo/Smoke_advan.mp4`, Fire: `/data/videos/demo/Fire_advan.mp4`). Ensure the video is stored in the `jetson-containers` folder.
- **Loops**: Set to `-1` for continuous playback.

### RateLimit

In the "Video" section of the toolbar, locate and select the "RateLimit Node." Configure the settings as follows:

- **Rate**: Set to `15` (processes 15 frames per second).
- **Chunk**: Leave empty (default value, no special configuration needed).
- **Drop inputs**: Set to `True` to retain only the latest frame while discarding older frames.

### AutoPrompt_ICL (Smoke)

In the "LLM" section of the toolbar, locate and select the "AutoPrompt_ICL Node." Configure the settings as follows:

- **Prompt**: The application determines smoke presence using the following prompt:
  
  ```
  <reset><image><image><image>Does the image show any smoke?
  Return "Yes" if you see any, or "No" if there is no visible smoke.
  ```
  - `<reset>` ensures that only the current frame’s results are retained.
  - `<image>` specifies the image location.
  
- **seq_replace_mode**: Set to `True`. This ensures each new input replaces the previous ones step by step.
- **Roi & Roi Coordinates**: Set `Roi` to `False` as we analyze the full image.

### AutoPrompt_ICL (Fire)

In the "LLM" section of the toolbar, locate and select the "AutoPrompt_ICL Node." Configure the settings as follows:

- **Prompt**: The application determines fire presence using the following prompt:
  
  ```
  <reset><image><image><image>Does the image show any fire?
  Return "Yes" if you see any, or "No" if there is no visible fire.
  ```
  
- **seq_replace_mode**: Set to `True`.
- **Roi & Roi Coordinates**: Set `Roi` to `False` as we analyze the full image.

### Llama-3-VILA-1.5-8B

In the "LLM" section of the toolbar, locate and select the "NanoLLM Node." Configure the settings as follows:

- **Model Selection**: `Efficient-Large-Model/Llama-3-VILA-1.5-8B`.
- **API Selection**: `MLC` (enhances inference speed).
- **Quantization Setting**: Use the default `q4f16_ft` quantization.
- **MaxContextLength**: Use the model’s default setting.
- **Drop inputs**: Set to `True` to process only the latest frame.
- **Chat Template**: Set to `llama-3`.
- **System Prompt**: `You are a helpful and friendly AI assistant.`

### VideoOverlay

In the "Video" section of the toolbar, locate and select the "VideoOverlay Node." Use the default settings. This node controls the font, typeface, and layout of text output rendered on images.

### VideoOutput

In the "Video" section of the toolbar, locate and select the "VideoOutput Node." Use the default settings. This node determines the output destination and encoding format for the processed video.

### One_Step_Alert

Configure the settings as follows:

- **Check Time**: Default is `5` seconds (time required to determine status).
- **Alert**: Set to `True` to enable alerts.
- **Alert Keyword**: Set to `yes` (triggers an alert when detected).
- **Normal Keyword**: Set to `no` (indicates normal status).
- **Warning Message Text**:
  - For smoke: `Warning: The smoke is rising.`
  - For fire: `Warning: The fire is rising.`
- **Drop inputs**: Set to `True` to process only the latest frame.

### PiperTTS

![](https://github.com/advantech-EdgeAI/edge_agent/blob/main/images/media/image8.png)

Right-click and select presets, then choose `PiperTTS` to activate the text-to-speech system.

### 10. TextStream

In the "LLM" section of the toolbar, locate and select the "TextStream Node."

### Node Connections

1. **Connect the VideoSource Node**:
   - Right interface of `VideoSource` → Left interface of `RateLimit`.

2. **Connect the RateLimit Node**:
   - Right interface of `RateLimit` → Left interface of `AutoPrompt_ICL`.

3. **Connect the AutoPrompt_ICL Node**:
   - Right interface of `AutoPrompt_ICL` → Left interface of `Llama-3-VILA-1.5-8B`.

4. **Connect the Llama-3-VILA-1.5-8B Node**:
   - **Partial Output** → Left interface of `VideoOverlay`.
   - **Final Output** → Left interface of `One_Step_Alert` and `TextStream`.

5. **Connect the One_Step_Alert Node**:
   - Right interface of `One_Step_Alert` → Left interface of `PiperTTS`.