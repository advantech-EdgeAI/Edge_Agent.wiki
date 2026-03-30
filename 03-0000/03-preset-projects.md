<a name="idtop"></a><!-- 🟢TOP OF PAGE - MARKER  (BLANK LINE BELOW)   -->

# 3<!--         🟥H1🟥--><img width="105" height="1" src="https://psop.uk/wi-s" alt="Spacer">Preset Projects

Edge Agent provides ready-to-use preset projects. These examples show how to build object detection, language model applications, and automated alerts. Loading a preset helps you quickly learn how to set up your own AI system.

## 3.1<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">Overview of Preset Project Features

The table below explains the key features of each preset project.

<table>
  <thead>
    <tr>
      <th>Project Name</th>
      <th>Main AI Model</th>
      <th>Key Task</th>
      <th>Features</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Factory Outfit Detection</strong></td>
      <td>OpenWord (OwlV2)</td>
      <td>Check if workers are wearing the right safety gear.</td>
      <td>Detects specific items like face shields and gloves. Plays voice warnings if items are missing.</td>
    </tr>
    <tr>
      <td><strong>Smoke and Fire Detection</strong></td>
      <td>VLM (Llama-3-VILA1.5-8B)</td>
      <td>Look for smoke and fire in the video feed.</td>
      <td>Uses a vision model to answer if smoke and fire is visible. Triggers an immediate voice alert.</td>
    </tr>
    <tr>
      <td><strong>Clearance Space Detection</strong></td>
      <td>VLM (VILA1.5-13B)</td>
      <td>Make sure a restricted area stays clear.</td>
      <td>Uses In-Context Learning (ICL). It compares a reference picture of an empty zone to the live video inside a specific area (ROI).</td>
    </tr>
    <tr>
      <td><strong>Opened Door Detection</strong></td>
      <td>VLM (VILA1.5-3b) & NanoDB</td>
      <td>Check if a door is open or closed.</td>
      <td>Uses a two-step alert to reduce false alarms. Automatically saves pictures of the open door to a database.</td>
    </tr>
    <tr>
      <td><strong>Adaptive Door Status Detection</strong></td>
      <td>VLM & NanoDB (CLIP)</td>
      <td>Improve door detection accuracy over time.</td>
      <td>Uses past data from the database to help the AI make better decisions.</td>
    </tr>
    <tr>
      <td><strong>OpenWord FineTune</strong></td>
      <td>OpenWord (OwlV2)</td>
      <td>Improve the object detector's accuracy.</td>
      <td>Trains the AI model using your own labeled images.</td>
    </tr>
  </tbody>
</table>

## 3.2<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">How to Run Preset Projects

Follow these steps to load and run a preset project:

1. **Check Requirements:**:

- Make sure Edge Agent is running on your Jetson device.
- Open your web browser and go to https://IP_ADDRESS:8050.
- Ensure you have downloaded the required demo videos and images. 
    
> [!NOTE]<!-- NOTE ALERT -->
> If you follow the installation guide from this repository's `README.md`, then all the data will be properly downloaded and placed.

2. **Load a Preset**:

- Go to the Agent menu in the top-right corner and click Load.
- Choose a project from the list.
- You can also right-click anywhere in the Node Editor and select Presets to add specific parts of a project.
    
3. **Run the Project**:

- The nodes and lines will appear on your screen. The project usually starts automatically.
- Check the VideoOutput window to see the video feed, bounding boxes, or text results.
- Listen for voice alerts from your speaker.
- Read the Terminal window to check for system messages or errors.

<a name="idend"></a><!-- END OF PAGE – 🟥🟥🟥🟥🟥 MARKER 🔼🔼                      -->