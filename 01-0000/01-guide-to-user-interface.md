<a name="idtop"></a><!-- 🟢TOP OF PAGE - MARKER  (BLANK LINE BELOW)   -->

# 1<!--         🟥H1🟥--><img width="105" height="1" src="https://psop.uk/wi-s" alt="Spacer">Guide to User Interface

The Advantech Edge Agent user interface is a web-based environment for building and managing AI pipelines. You can access it by opening https://IP_ADDRESS:8050 in a web browser like Chrome or Edge (the page uses a self-signed certificate: accept the warning the first time). The interface is in English.

## 1.1<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">Main Layout

<table name="f-01-01" align="center"><!-- FIGURE START🔽🔽(BLANK LINE ABOVE) -->
<!-- Figure row --> <tr><td>
<!-- LINK -->         <a href="./01-0000/02-images/figm-01-01.png" title="Use ctrl+click to open image in new tab">
<!-- FIGURE -->         <img width="850" src="./01-0000/02-images/figm-01-01.png" alt="Main layout of Edge Agent">
                    </a></td></tr>
<!-- CAPTION -->    <tr><th align="center"><sup>
<!-- CAPTION TEXT -->   Figure 1.1 &mdash; Main layout of Edge Agent
                    </sup></th></tr>
</table>                             <!-- FIGURE END  🔼🔼(BLANK LINE BELOW) -->

1. **Node Editor**: This is the main workspace. Here, you can visually build AI pipelines by adding, connecting, and setting up nodes.
2. **Node Menus**: The categories of nodes you can add: LLM, Speech, Plugins, Events, Audio, Video, Database, Tools, Harness and Custom func.
3. **Version**: The Edge Agent version that is running.
4. **Display Mode**: Opens a full-screen demo page of the loaded preset (https://IP_ADDRESS:8050/kiosk?screen=auto) with the camera, the pipeline and a card for each kind of node. Press **L** on that page to switch between Chinese and English.
5. **Agent Menu**: This menu provides options to manage your project:
    - New: Starts a new project. It will ask if you want to save or discard your current work.
    - Save: Saves your current pipeline as a JSON file.
    - Load: Opens a saved pipeline (preset). Edge Agent restarts and loads it.
    - Insert: Adds a saved node group into your current pipeline.
    - Clear-Pipeline: Restarts Edge Agent with an empty pipeline. This frees the memory used by the models.
6. **Audio Settings**: Allows you to select your input microphone and output speaker.
7. **Video Settings**: Allows you to select the camera that the browser sends to the pipeline (for nodes such as WebVideoIn).
8. **Microphone, Camera and Speaker Buttons**: Turn the browser microphone, the browser camera and the speakers on or off.
9. **System Resource Monitor**: Shows real-time CPU usage, GPU usage, and memory status. This helps you track performance when adding or removing models.
10. **Terminal Panel**: Displays system logs and text outputs from your pipeline.

## 1.2<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">Interacting with Nodes

- **Adding Nodes**: You can add nodes from the top toolbar. You can also right-click anywhere in the editor to open a menu and place a node exactly where you clicked.
- **Removing Nodes**: Right-click on a node, then click the small X button that appears in the top-right corner.
- **Connecting Nodes**: Draw a line between the input of one node and the output of another. This shows how data moves through the pipeline.
- **Disconnecting Nodes**: Click the connection line, right-click to show the X button, and click it to remove the line.
- **Node Settings**: Based on different node's behaviors, double clicks a node to open its display panel or open its settings menu. Changing a setting while a preset runs sends only the fields you changed, and the node applies it once it finishes its current input (from 4.2.0). From 4.3.0, the window for adding a node shows each setting's unit and range, an ⓘ with its full description, and recommendations for this Jetson and model in orange or red with **Apply recommended**; a setting marked **Own input only** works only on what is wired into that node. The settings window of a running node shows the settings it was loaded with, read-only.
- **Node Status**: Each node shows a short status under its name, such as the resolution and frames per second of a camera. A long line ends with … ; hover over it to read the whole text. Nodes developed by Advantech carry an **Advantech** label.
- **Adding a Camera**: When you add a `VideoSource` node, its Input list shows the USB cameras that are connected now. A camera with several sensors, such as an Intel RealSense, has one video device per sensor (depth, infrared, colour); Edge Agent switches to the colour one of the same camera and shows a notice (from 4.1.1).

## 1.3<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">Pipeline and Project Management

- **Saving Pipelines**: Use the Save option in the Agent menu to store your pipeline as a JSON file.
- **Loading Pipelines**: Use Load in the Agent menu. Loading restarts Edge Agent, so the previous pipeline's models are released first. To load a preset when Edge Agent starts, run `EDGE_AGENT_LOAD=<preset name> bash start.sh`.
- **Creating a New Project**: Select New in the Agent menu. The system will ask you to save or discard your current pipeline first.
- **Managing Memory**: New (discard), Clear-Pipeline and loading another preset all restart Edge Agent, which frees the memory of the models. You can also open https://IP_ADDRESS:8050/reload in your browser, wait about 15 seconds, then refresh the page.
- **Automatic Recovery**: If Edge Agent stops responding or a node fails, it restarts by itself and loads the last preset again. If that keeps failing, it starts with an empty pipeline and shows the reason.
- **Working Offline**: When huggingface.co cannot be reached, Edge Agent starts offline and uses only the models already downloaded to the `data` folder. From Edge Agent 4.2.0, a missing HuggingFace token no longer means offline: public models still download, and only gated models need the token.


## 1.4<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">AI Support

*From Edge Agent 4.2.0.* Press **AI Support** in the top bar and describe what the system should do, in Chinese or English. A local model reads the node documentation, builds a **draft** pipeline and checks it. The draft is drawn read-only in the node editor's **Draft (AI Support)** tab; the pipeline that is running is not changed.

<table name="f-01-02" align="center"><!-- FIGURE START🔽🔽(BLANK LINE ABOVE) -->
<!-- Figure row --> <tr><td>
<!-- LINK -->         <a href="./01-0000/02-images/figm-01-02.png" title="Use ctrl+click to open image in new tab">
<!-- FIGURE -->         <img width="850" src="./01-0000/02-images/figm-01-02.png" alt="AI Support sidebar with a draft">
                    </a></td></tr>
<!-- CAPTION -->    <tr><th align="center"><sup>
<!-- CAPTION TEXT -->   Figure 1.2 &mdash; AI Support: the draft in the node editor and the sidebar
                    </sup></th></tr>
</table>                             <!-- FIGURE END  🔼🔼(BLANK LINE BELOW) -->

- **Start**: Opening the sidebar loads nothing. **Start** loads AI Support's own model: from 4.3.0 Qwen4-35B-A3B with thinking (about 5 minutes on Jetson AGX Thor, 38.4 GB of memory); the menu next to **Start** can choose Qwen3.8-27B instead (thinking off). It stops when you press **Close AI Support**, or after 15 minutes without use.
- **Checks**: Check 1 (nodes and settings) and check 2 (connections) run after every change. For check 3, AI Support asks your permission, then runs a copy of the draft in Edge Agent for a few minutes, watches every connection and loads your pipeline again.
- **Save as preset** writes `presets/<name>.json` (it asks before replacing one); **Run it** saves the draft and loads it.
- **Loading a preset while AI Support is idle** first asks: Close AI Support and load / Load anyway / Cancel. A second model loading next to AI Support's can take many minutes.
- When something cannot be done with the existing nodes (for example sending LINE messages), AI Support says so and suggests the closest option.

<a name="idend"></a><!-- END OF PAGE – 🟥🟥🟥🟥🟥 MARKER 🔼🔼                      -->
