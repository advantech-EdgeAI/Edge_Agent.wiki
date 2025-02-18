The door detection system triggers an alarm when a door remains open beyond a specified duration. If the door remains open for an extended period without closing, the alarm continues. Additionally, another node captures images of individuals opening the door. Using the NanoDB model, the system analyzes clothing attributes to identify individuals based on keyword-based attire searches.

_**Please load Door_alert_webrtc_advan in Presets for quick start.**_

![](https://github.com/advantech-EdgeAI/edge_agent/blob/main/images/media/image7.png)

## **VideoSource**  

In the **"Video"** section of the toolbar, locate and select the **"VideoSource Node"**. Configure it as follows:

- **Input**: Specify the location of your video (`/data/videos/demo/Door_advan.mkv`). Ensure the video is stored in the **jetson-containers** folder under the same path.
- **Loops**: Set to `-1` to enable continuous playback.

## **RateLimit_1**  

In the **"Video"** section of the toolbar, locate and select the **"RateLimit Node"**. Configure it as follows:

- **Rate**: Set to `1` (processes only one frame per second).
- **Chunk**: Leave empty (default setting).
- **Drop Inputs**: Set to `True` (only the latest frame is retained, discarding older ones).

## **Autoprompt_ICL**  

In the **"LLM"** section of the toolbar, locate and select the **"Autoprompt_ICL Node"**. Configure it as follows:

- **Prompt Format**:  
  Our application determines the status of a safety door. The prompt format is:  
  `"⟨reset⟩⟨image⟩Check the current status of the door. Is it open or closed?"`  

  - `⟨reset⟩`: Ensures only the results from the current frame are retained.  
  - `⟨image⟩`: Specifies the input image.  
  - The remaining text is the query for the model.  

- **seq_replace_mode**: Set to `True`. This enables step-by-step replacement of new inputs, preventing buffer overflow.  
- **ROI & ROI Coordinates**: Set **ROI** to `False` (as the full image is analyzed).

## **VILA1.5-3b**  

In the **"LLM"** section of the toolbar, locate and select the **"NanoLLM_ICL Node"**. Configure it as follows:

- **Model Selection**: `Efficient-Large-Model/VILA1.5-3b`
- **API Selection**: `MLC` (enhances inference speed for faster responses).
- **Quantization Setting**: `q4f16_ft` (reduces computational load while maintaining performance).
- **Max Context Length**: `256` (sufficient for determining door status).
- **Drop Inputs**: Set to `True` (processes only the latest frame).
- **Chat Template**: `llava-v1` (ensures compatibility with the model's retraining process).
- **System Prompt**:  
  `"A chat between a curious human and an artificial intelligence assistant. The assistant provides helpful, detailed, and polite answers."`

## **VideoOverlay**  

In the **"Video"** section of the toolbar, locate and select the **"VideoOverlay Node"**. Use the default settings. This node formats the model's output text when overlaid on images.

## **VideoOutput**  

In the **"Video"** section of the toolbar, locate and select the **"VideoOutput Node"**. Use the default settings. This node determines where and how the processed images are displayed.

## **Two_Steps_Alert**  

This module ensures that if the door remains open after an initial check, a message is sent to the next stage of the alarm system. If it stays open beyond a second check, an alert message is triggered.  

In the **"Tool"** section of the toolbar, locate and select the **"Two_Steps_Alert Node"**. Configure it as follows:

- **First Check**: `5` seconds (initial assessment time).
- **Second Check**: `1` second (re-evaluation time).
- **Alert**: Set to `True`.
- **Alert Keyword**: Set to `"open"` (triggers alert when detected).
- **Normal Keyword**: Set to `"close"` (if the door closes after the first check, the system resets).
- **Warning Message Text**: `"Warning, The door is opened."`
- **Drop Inputs**: Set to `True` (ensures only the latest frame is processed).

## **PiperTTS**  

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image8.png)  

Right-click, select **"Presets"**, and choose **"PiperTTS"** to enable the text-to-speech system.

## **RateLimit_2**  

In the **"Video"** section of the toolbar, locate and select the **"RateLimit Node"**. Configure it as follows:

- **Rate**: Set to `1` (processes one frame per second).
- **Chunk**: Leave empty.
- **Drop Inputs**: Set to `True` (retains only the latest frame).

## **AutoPrompt_ICL_1**  

In the **"LLM"** section of the toolbar, locate and select the **"AutoPrompt_ICL Node"**. Configure it as follows:

- **Template**: `"⟨text⟩⟨image⟩"` (input is passed as a text string and an image).
- **seq_replace_mode**: Set to `False` (buffer clears automatically when full).
- **ROI & ROI Coordinates**: Set **ROI** to `False` (saves the full image to the database).

## **Save_Pics**  

In the **"Tool"** section of the toolbar, locate and select the **"Save_Pics Node"**. Configure it as follows:

- **Check Time**: `1` second (captures images 1 second after detecting an open door).
- **Save Frames**: `3` (captures three images per event).
- **Save Pics Folder**: `/data/nanodb/images` (default storage path).
- **Alert**: Set to `True`.
- **Alert Keyword**: `"open"` (triggers image storage).
- **Drop Inputs**: Set to `True` (only the latest frame is processed).

## **NanoDB_Fashion**  

In the **"Database"** section of the toolbar, locate and select the **"NanoDB_Fashion Node"**. Configure it as follows:

- **Path**: `/data/nanodb/images`
- **Model**: `patrickjohncyh/fashion-clip` (default embedding model).
- **Dtype**: `16-bit floating point`
- **Reserve**: `1024 MB` (allocated memory for vector storage).
- **Top K**: `10` (returns the top 10 results).
- **Crop**: Enabled (recommended for CLIP).
- **Drop Inputs**: Set to `True`.
- **Search Time Format**: `YYYY/MM/DD`
- **RAG Sample Size & RAG Threshold**: Not required for this application.

Once **NanoDB_Fashion** is set up, select data from the specified date via **Save_Pics** to create a database. The right panel allows feature input for searches, displaying results ranked by similarity.

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image9.png)
![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image10.png)

## **Node Connections**  

1. **VideoSource** → `RateLimit_1`, `VideoOverlay`, `RateLimit_2`  
2. **RateLimit_1** → `AutoPrompt_ICL`  
3. **AutoPrompt_ICL** → `VILA1.5-3b`  
4. **VILA1.5-3b** → `VideoOverlay` (partial output)  
5. **VILA1.5-3b** → `Two_Steps_Alert`, `AutoPrompt_ICL_1` (final output)  
6. **RateLimit_2** → `AutoPrompt_ICL_1`  
7. **AutoPrompt_ICL_1** → `Save_Pics`  
8. **VideoOverlay** → `VideoOutput`  
9. **Two_Steps_Alert** → `PiperTTS`  