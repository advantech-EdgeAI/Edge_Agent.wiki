The primary purpose of this application is to improve the accuracy and adaptability of visual question-answering (QA) models when dealing with image-related queries. By integrating Visual Language Models (VLM) with Retrieval-Augmented Generation (RAG) technology, we have developed a workflow that automatically learns and optimizes over time.

Specifically, when the model provides unsatisfactory answers to image-related questions, these "poorly answered" images are analyzed and tagged with additional information (e.g., core content, context, or object descriptions). The tagged images are then stored in an intelligent database. Later, when the system processes new questions accompanied by images, it retrieves similar images and their associated tags from the database to enhance the model's contextual understanding and improve response accuracy. This approach effectively overcomes the limitations of traditional QA models in image interpretation.

* Step 1: Error Tagging and Labeling
* Step 2: Database Learning and Enrichment
* Step 3: Intelligent Retrieval and Answer Optimization

_**Please load Forbidden_zone_alert_webrtc_advan in Presets for quick start.**_

### Step 1: Error Tagging and Labeling

The application we are developing is for door status detection. The entire pipeline will proceed as follows:

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image15.png)

#### VideoSource

In the "Video" section of the toolbar, locate and select the "VideoSource Node." Then, configure the following settings:

- **Input**: Select the location of your video (`/data/videos/demo/Door_RAG_advan.mp4`). This video should be located under the same path in the `jetson-containers` folder.
- **Loops**: Set to `-1` to enable continuous playback of the video.

#### RateLimit

In the "Video" section of the toolbar, locate and select the "RateLimit Node." Then, configure the following settings:

- **Rate**: Set to `15`. This means 15 frames are processed per second.
- **Chunk**: Leave empty; use the default value (no special configuration required).
- **Drop inputs**: Set to `True`. This means only the latest frame will be retained, while older frames will be discarded and not saved.

#### AutoPrompt_ICL

In the "LLM" section of the toolbar, locate and select the "AutoPrompt_ICL Node." Then, configure the following settings:

- **Prompt**: To inform the model about whether the door is open or closed, set the prompt to `<reset><image>Check the current status of the door. Is it open or closed?`.
- **seq_replace_mode**: Set to `True`. This feature ensures that each new input replaces older ones step by step. If disabled, the input buffer will automatically clear itself when full.
- **Roi & Roi Coordinates**: These represent the region of the incoming image we want to focus on. In this case, we are focusing on the full image, so this feature does not need to be enabled. Simply set **Roi** to **false**.

#### VILA-1.5-13B

In the "LLM" section of the toolbar, locate and select the "NanoLLM_ICL Node." Then, configure the following settings:

- **Model Selection**: We chose the Efficient-Large-Model/VILA-1.5-13B.
- **API Selection**: We selected MLC as the API, which enhances inference speed, allowing the system to respond more quickly.
- **Quantization Setting**: We used the default `q8f16_ft` quantization, a compression technique that reduces computational load while maintaining model performance.
- **MaxContextLength**: Use the default setting, inherited from the model.
- **Drop inputs**: Set to `True` to ensure that only the latest frame is processed by the model, discarding older frames.
- **Chat Template**: Select `llava-v1` as the foundational setting for the model’s chat system. Choosing a compatible chat template is crucial for maintaining model performance.
- **System Prompt**: Use the following description: "A chat between a curious human and an artificial intelligence assistant. The assistant gives helpful, detailed, and polite answers to the human's questions."

#### VideoOverlay

In the "Video" section of the toolbar, locate and select the "VideoOverlay Node." Then, configure the following settings:

Use the default settings. This node controls the font, typeface, and layout of the text output from the model when rendered on an image.

#### VideoOutput

In the "Video" section of the toolbar, locate and select the "VideoOutput Node." Then, configure the following settings:

Use the default settings. This node determines where the output image should be projected and whether any related settings, such as encoding the image into a specific format, need adjustment.

As shown in the image above, the door appears slightly open, but the model incorrectly identifies it as being closed. Therefore, we need to explore ways to improve the model and enhance its performance.

### Step 2: Database Learning and Enrichment

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image16.png)

We begin by creating three nodes.

#### VideoSource

In the "Video" section of the toolbar, locate and select the "VideoSource Node." Then, configure the following settings:

- **Input**: Select the location of your video (`/data/videos/demo/Door_RAG_advan.mp4`). This video should be located under the same path in the `jetson-containers` folder.
- **Loops**: Set to `-1` to enable continuous playback of the video.

#### VideoOutput

In the "Video" section of the toolbar, locate and select the "VideoOutput Node." Then, configure the following settings:

Use the default settings. This node determines where the output image should be projected and whether any related settings, such as encoding the image into a specific format, need adjustment.

#### NanoDB_Fashion

In the "Database" section of the toolbar, locate and select the "NanoDB_Fashion Node." Then, configure the following settings:

- **Path**: The default is `/data/nanodb/images`. This setting defines the directory where the NanoDB database will either be created or loaded from.
- **Model**: The default is `openai/clip-vit-large-patch14-336`. This parameter specifies the embedding model to be used, either CLIP or SigLIP. You can choose a model from HuggingFace or provide a local path for a custom model.
- **Dtype**: The default is 16-bit floating point. This determines whether the embeddings will be computed and stored as 16-bit or 32-bit floating point numbers.
- **Reserve**: The default is 1024 MB. This reserves a specific amount of memory (in MB) for the database vectors.
- **Top K**: The default is the top 16 results. This setting specifies how many search results or the top K similar entries will be returned when performing a search query. You can adjust this to return more or fewer results based on your needs.
- **Crop**: The default is enabled. This parameter controls whether image cropping should be enabled or disabled. CLIP was trained with image cropping, so enabling it is recommended for CLIP. SigLIP does not require cropping.
- **Drop Inputs**: The default is `True`. If enabled, only the latest message from the input queue will be used; older messages are discarded.
- **Search Time**: The format is Year/Month/Day. This specifies the format for time-based searches. Provide the time in the format `YYYY/MM/DD` for date-specific queries (e.g., `2024/12/30`).
- **RAG Sample Size and RAG Threshold**: These parameters are not used in this application. They represent the number of samples defined by the Sample Size and the threshold value, which are used to provide qualifying image tags to the node connected downstream of the RAG connection.

Next, we need to add tags for specific images from the video into the database.

Pause the video by clicking the "Stop" button at the bottom left. This will stop the video and allow you to add tags to store the image in the database. For example, for the image with the "slightly open" tag, the image will be saved to the database with the "slightly open" tag.

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image17.png)

Follow the same process to add several photos into the database, and complete the construction of our database.

- Tag: Slightly open

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image18.png)

- Tag: Close

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image19.png)

- Tag: Close

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image20.png)

- Tag: Open

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image21.png)

- Tag: Open

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image22.png)

### Step 3: Intelligent Retrieval and Answer Optimization

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image23.png)

The final step is to enhance the model’s response capability by expanding the database with nanoDB, following the settings below.

#### VideoSource

In the "Video" section of the toolbar, locate and select the "VideoSource Node." Then, configure the following settings:

- **Input**: Select the location of your video (`/data/videos/demo/Door_RAG_advan.mp4`). This video should be located under the same path in the `jetson-containers` folder.
- **Loops**: Set to `-1` to enable continuous playback of the video.

#### RateLimit

In the "Video" section of the toolbar, locate and select the "RateLimit Node." Then, configure the following settings:

- **Rate**: Set to `15`. This means only one frame is processed per second.
- **Chunk**: Leave empty; use the default value (no special configuration required).
- **Drop Inputs**: Set to `True`.

#### NanoDB_Fashion

In the "Database" section, select the "NanoDB_Fashion Node" and configure the following:

- **Path**: Default is `/data/nanodb/images`, specifying where the NanoDB database will be created or loaded from.
- **Model**: Default is `openai/clip-vit-large-patch14-336`. You can choose from CLIP or SigLIP, or use a custom model from HuggingFace or a local path.
- **Dtype**: Default is `16-bit floating point`, which determines the precision of embeddings.
- **Reserve**: Default is `1024 MB`, the amount of memory reserved for the database vectors.
- **Top K**: Default is `top 16 results`, which defines how many search results will be returned. Adjust this for more or fewer results.
- **Crop**: Default is enabled, especially recommended for CLIP, which was trained with cropping.
- **Drop Inputs**: Default is `True` to process only the latest input.
- **Search Time**: Use the `YYYY/MM/DD` format for time-based searches (e.g., `2024/12/30`).
- **RAG Sample Size and RAG Threshold**: Set the Sample Size to `1` and the Threshold to `90`, and pass the result as a string to the downstream node.

#### Autoprompt_ICL

In the "LLM" section, select the "Autoprompt_ICL Node" and configure the following:

- Set the prompt to: `<reset><text><image>Check the current status of the door. Is it open or closed?`
- **seq_replace_mode**: Set to `True` to replace old inputs with new ones as they arrive. When disabled, the input buffer clears automatically when full.
- **Roi & Roi Coordinates**: As we are focusing on the full image, set **Roi** to `False` (no cropping needed).

#### VILA-1.5-13B

In the "LLM" section, select the "NanoLLM_ICL Node" and configure the following:

- **Model Selection**: Choose `Efficient-Large-Model/VILA-1.5-13B`.
- **API Selection**: Use `MLC` for faster inference speed.
- **Quantization Setting**: Use the default `q8f16_ft` for computational efficiency while maintaining model performance.
- **MaxContextLength**: Leave at the default setting.
- **Drop Inputs**: Set to `True` to ensure that only the latest frame is processed.
- **Chat Template**: Choose `llava-v1`, which aligns with the model’s retraining process.
- **System Prompt**: Use the following prompt: *A chat between a curious human and an artificial intelligence assistant. The assistant provides helpful, detailed, and polite answers to the human’s questions.*

#### VideoOverlay

In the "Video" section, select the "VideoOverlay Node" and configure the following:

- You can use the default settings, as this node controls the font, typeface, and layout of text displayed on the video.

#### VideoOutput

In the "Video" section, select the "VideoOutput Node" and configure the following:

- The default settings apply here. This node determines the destination and encoding settings for the output image.

### Node Connections

To connect the nodes as described:

1. **Connect the VideoSource Node**:
    - Connect the right interface of **VideoSource** to the left interface of **RateLimit** and **VideoOverlay**.

2. **Connect the RateLimit Node**:
    - Connect the right interface of **RateLimit** to the left interface of **Autoprompt_ICL** and **NanoDB_Fashion**.

3. **Connect the Autoprompt_ICL Node**:
    - Connect the right interface of **Autoprompt_ICL** to the left interface of **VILA1.5-13B**.

4. **Connect the NanoDB_Fashion Node**:
    - Connect the right interface of **NanoDB_Fashion** to the left interface of **Autoprompt_ICL**.

5. **Connect the VILA1.5-13B Node**:
    - Connect the partial output of **VILA1.5-13B** to the left interface of **VideoOverlay**.

6. **Connect the VideoOverlay Node**:
    - Connect the right interface of **VideoOverlay** to the left interface of **VideoOutput**.