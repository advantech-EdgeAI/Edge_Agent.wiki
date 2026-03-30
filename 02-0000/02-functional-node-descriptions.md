<a name="idtop"></a><!-- 🟢TOP OF PAGE - MARKER  (BLANK LINE BELOW)   -->

# 2<!--         🟥H1🟥--><img width="105" height="1" src="https://psop.uk/wi-s" alt="Spacer">Functional Node Descriptions

Edge Agent includes various functional nodes that you can connect to build AI systems. These nodes are designed to run smoothly on the Advantech MIC-733ao.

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
> For more information on the core functionalities and the general Agent Studio environment, see the official documentation at https://www.jetson-ai-lab.com/archive/agent_studio.html.

## 2.2<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">Specific Nodes and Enhancements

These nodes are specific additions developed by Advantech. They focus on object detection, system alerts, and data sharing.

### 2.2.1<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Tools Nodes

- **OpenWord_detector**: Analyzes images to find specific objects. It outputs the detection results in JSON format.
- **OpenWord_FineTune**: Allows you to train the detection model using your own images. This improves accuracy for your specific objects.
- **One_Step_Alert**: Monitors data for specific keywords. It triggers an alarm if these keywords appear too often within a set time.
- **Two_Steps_Alert**: Similar to the one-step alert, but it has a recovery feature. After an alarm starts, it waits for a "normal" keyword to turn the alarm off.
- **Save_Pics**: Automatically saves images when alert keywords appear frequently. You can choose how many images to save. 
- **MQTT_Publisher**: Packages data (like detection results) into JSON format and sends it to an MQTT server. This lets other devices receive real-time updates.

### 2.2.2<!--   🟥H3🟥--><img width="082" height="1" src="https://psop.uk/wi-s" alt="Spacer">Custom_func Nodes

You can create your own custom nodes using Python to add new features to your pipeline.

  1. To make a custom plugin, write a Python file and place it in the `custom_func` folder.
  2. Your code must inherit from the standard `Plugin` class. 
  3. The system includes an example called `RecDetRes`. This example takes complex JSON detection results and converts them into a simple text string.

  <a name="idend"></a><!-- END OF PAGE – 🟥🟥🟥🟥🟥 MARKER 🔼🔼                      -->