This application utilizes the OwlVit detection model to assess whether clothing meets required standards. Users can customize detection items based on their specific scenarios. Additionally, the application can automatically issue voice alerts to inform users about missing equipment.

_**Please load Attire_det_webrtc_advan in Presets for quick start.**_

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image11.png)

### VideoSource

In the "Video" section of the toolbar, locate and select the "VideoSource Node." Configure the following settings:

- **Input:** Select the location of your video (`/data/videos/demo/Attire_det_advan.avi`). Ensure this video is stored under the same path in the `jetson-containers` folder.
- **Loops:** Set to `-1` to enable continuous video playback.

### RateLimit_1

In the "Video" section of the toolbar, locate and select the "RateLimit Node." Configure the following settings:

- **Set Rate to 30:** This processes 30 frames per second.
- **Leave Chunk empty:** Use the default value; no special configuration is needed.
- **Set Drop inputs to True:** Only the latest frame is retained while older frames are discarded.

### OwlVit_detector

In the "Tools" section of the toolbar, locate and select the "OwlVit_detector Node." Configure the following settings:

- **Owl JSON Path:** Enter the path to the configuration file. Default: `/opt/NanoLLM/nanoowl/owl.json`.
- **Set Drop inputs to True:** Only the latest frame is retained while older frames are discarded.
- **Activate to True:** Enables the OwlVit detector.
- **Return Copy to True:** Copies incoming frames to prevent loss of the original for other consumers.
- **Other detection parameters:** Set to `True` to enable detection based on the Owl JSON file. Setting them to `False` disables detection for specific items.

#### Configuring the Owl JSON File

```json
{
    "model": "owlv2",
    "MainObject": {
        "person": {
            "conf": 0.15,
            "minArea": 10000
        }
    },
    "Prompts": {
        "face shields": {
            "abbr": "face shields",
            "conf": 0.3,
            "minArea": 2000
        },
        "white glove": {
            "abbr": "glove",
            "conf": 0.2,
            "minArea": 2000,
            "pos": "LR"
        },
        "aluminized heat protection apron": {
            "abbr": "protection apron",
            "conf": 0.2,
            "minArea": 30000
        }
    },
    "Compl": ["palm"],
    "Camera": 0,
    "CheckPeriod": 5,
    "ValidChunkSize": 3,
    "ValidRatio": 0.5,
    "OKWaiting": 5,
    "NGWaiting": 10,
    "ROI": [0.4, 0.05, 0.75, 1.0]
}
```

- **MainObject and Prompts:** Specify the primary detection item (one item) and supplementary detection items (multiple entries). Each includes:
  - **conf:** Confidence threshold for detection.
  - **minArea:** Minimum object area required for detection.
- **Prompts' `pos` Parameter:** Set to `LR` for detection on both left and right sides, determined relative to the `MainObject`.
- **Compl Parameter:** Used to reduce misclassification. For example, adding `palm` helps distinguish between a palm and a glove, improving detection accuracy.
- **CheckPeriod, ValidChunkSize, and ValidRatio:** Implement a sliding window approach for detection validation.
  - Example: If `CheckPeriod=5s`, `ValidChunkSize=3`, and `ValidRatio=0.5`, then at least 1.5 detections per group of three must confirm an item is worn.
  - Setting `ValidRatio=1` ensures stricter detection, requiring the item to be present in every instance.
- **OKWaiting and NGWaiting:** Define the duration (in seconds) for maintaining `OK` and `NG` states. Setting them to `-1` keeps the state indefinitely.
- **ROI (Region of Interest):** Specifies the detection area within the frame using four values: `[top-left x, top-left y, bottom-right x, bottom-right y]` within the `[0,1]` range.

### VideoOutput

In the "Video" section of the toolbar, locate and select the "VideoOutput Node." Use the default settings. This node determines the output display and encoding settings if needed.

### PiperTTS

![](https://raw.githubusercontent.com/advantech-EdgeAI/edge_agent/refs/heads/main/images/media/image8.png)

The nodes used are listed above.

For text-to-speech integration, right-click, select `presets`, and choose `PiperTTS` to enable voice alerts.

### Node Connection Guide

1. **Connect the VideoSource node:**
   - Connect the right interface of `VideoSource` to the left interface of `RateLimit_1`.

2. **Connect the RateLimit_1 node:**
   - Connect the right interface of `RateLimit_1` to the left interface of `OwlVit_detector`.

3. **Connect the OwlVit_detector node:**
   - Connect the right interface's **Image** output of `OwlVit_detector` to the left interface of `VideoOutput`.
   - Connect the right interface's **Message** output of `OwlVit_detector` to the left interface of `PiperTTS`.

This setup ensures smooth detection, visualization, and voice alert functionality.