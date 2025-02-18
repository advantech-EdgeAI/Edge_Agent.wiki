This application monitors areas marked with red lines where placing items is prohibited. The model continuously observes these areas, and if any items remain there for a specified duration, an alarm is triggered.

Please load Forbidden_zone_alert_webrtc_advan in Presets for quick start.

![](https://github.com/advantech-EdgeAI/edge_agent/blob/main/images/media/image14.png)

### VideoSource

In the "Video" section of the toolbar, find and select the "VideoSource Node." Configure it as follows:

- **Input**: Set the location of your video to `/data/videos/demo/Forbidden_zone_advan.mp4`. Ensure the video is placed in the same path within the `jetson-containers` folder.
- **Loops**: Set to `-1` to enable continuous playback of the video.

### RateLimit

In the "Video" section of the toolbar, find and select the "RateLimit Node." Configure it as follows:

- **Rate**: Set to `10`, meaning 10 frames per second will be processed.
- **Chunk**: Leave empty (default value, no special configuration required).
- **Drop inputs**: Set to `True`, ensuring only the latest frame is kept while older frames are discarded.

### 3. AutoPrompt_ICL

In the "LLM" section of the toolbar, find and select the "AutoPrompt_ICL Node." Configure it as follows:

- This node formats the input prompt to monitor the red-lined area and detect any objects placed above it.
- The prompt should be written as:
  
  ```
  <reset>
  '''/data/images/forbidden_zone/forbidden_zone2.png'''
  In the above image, there is a red X-shaped area marked with tape on the ground. In the following image, check if any part of the red X shape is obstructed by an object, even partially. In the below image:
  <image>
  Can you see the entire X shape pattern?
  ```
  - `<reset>`: A special token that ensures only the results from the current frame are retained, preventing historical data accumulation.
  - The file path inside `'''` is the reference image used for In-Context Learning (ICL).
  - `<image>` represents the real-time image being processed.

- **seq_replace_mode**: Set to `True`. This enables step-by-step replacement of inputs, ensuring the model does not accumulate old inputs.
- **ROI & ROI Coordinates**: Enable the ROI feature and set coordinates to `0.75, 0.25, 1, 0.73` to focus on the red-marked restricted area.

### VILA-1.5-13B

In the "LLM" section of the toolbar, find and select the "NanoLLM_ICL Node." Configure it as follows:

- **Model Selection**: Choose `Efficient-Large-Model/VILA-1.5-13B`.
- **API Selection**: Select `MLC`, which improves inference speed and response time.
- **Quantization Setting**: Use `q4f16_ft` to reduce computational load while maintaining model performance.
- **MaxContextLength**: Use the default setting inherited from the model.
- **Drop inputs**: Set to `True` to process only the latest frame and discard older frames.
- **Chat Template**: Select `llava-v1` to align with the model's training format, ensuring optimal performance.
- **System Prompt**:
  
  ```
  A chat between a curious human and an artificial intelligence assistant. The assistant gives helpful, detailed, and polite answers to the human’s questions.
  ```

### VideoOverlay

In the "Video" section of the toolbar, find and select the "VideoOverlay Node." This node controls the font, typeface, and layout of text output on the image. The default settings can be used.

### VideoOutput

In the "Video" section of the toolbar, find and select the "VideoOutput Node." Configure it as follows:

- **ROI**: Set to `True`.
- **ROI Coordinates**: Set to `0.75, 0.25, 1, 0.73` to focus on the red-lined prohibited area.

### One_Step_Alert

- **Check Time**: Set to `5` seconds. This is the duration required to confirm an alert.
- **Alert**: Set to `True` to enable the alert functionality.
- **Alert Keyword**: Set to `no`, indicating that this keyword triggers an alert.
- **Normal Keyword**: Set to `yes`, meaning this keyword signifies a normal condition.
- **Warning Message Text**: Set to `"Warning: Stacking things in forbidden zone."` (Ensure the period is included at the end).
- **Drop inputs**: Set to `True` to process only the latest frame and discard previous ones.

### PiperTTS

![](https://github.com/advantech-EdgeAI/edge_agent/blob/main/images/media/image8.png)

For text-to-speech functionality, right-click, select "presets," and choose "PiperTTS."

### Node Connection Guide

Follow these steps to connect the nodes:

1. **Connect the VideoSource node:**
   - Connect the right interface of `VideoSource` to the left interface of `RateLimit`.

2. **Connect the RateLimit node:**
   - Connect the right interface of `RateLimit` to the left interface of `AutoPrompt_ICL`.

3. **Connect the AutoPrompt_ICL node:**
   - Connect the right interface of `AutoPrompt_ICL` to the left interface of `VILA-1.5-13B`.

4. **Connect the VILA-1.5-13B node:**
   - Connect the **partial output** of `VILA-1.5-13B` to the left interface of `VideoOverlay`.
   - Connect the **final output** of `VILA-1.5-13B` to the left interface of `One_Step_Alert`.

5. **Connect the One_Step_Alert node:**
   - Connect the right interface of `One_Step_Alert` to the left interface of `PiperTTS`.