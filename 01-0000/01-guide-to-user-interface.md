<a name="idtop"></a><!-- 🟢TOP OF PAGE - MARKER  (BLANK LINE BELOW)   -->

# 1<!--         🟥H1🟥--><img width="105" height="1" src="https://psop.uk/wi-s" alt="Spacer">Guide to User Interface

The Advantech Edge Agent user interface is a web-based environment for building and managing AI pipelines. You can access it by opening https://IP_ADDRESS:8050 in a web browser like Chrome.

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
2. **Toolbar**: This menu contains different categories (like LLM, Speech, Video, Database, Tools, and Custom Functions) to add nodes to your pipeline.
3. **Agent Menu**: This menu provides options to manage your project:
    - New: Starts a new project. It will ask if you want to save or discard your current work.
    - Save: Saves your current pipeline as a JSON file.
    - Load: Opens previously saved pipelines or node groups.
    - Insert: Adds a saved node group into your current pipeline.
    - Clear Pipeline: Removes everything from the editor. This helps free up system memory.
4. **Audio Settings**: Allows you to select your input microphone and output speaker.
5. **Microphone and Speaker Icon**: Used to mute or unmute your audio.
6. **System Resource Monitor**: Shows real-time CPU usage, GPU usage, and memory status. This helps you track performance when adding or removing models.
7. **Terminal Panel**: Displays system logs and text outputs from your pipeline.

## 1.2<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">Interacting with Nodes

- **Adding Nodes**: You can add nodes from the top toolbar. You can also right-click anywhere in the editor to open a menu and place a node exactly where you clicked.
- **Removing Nodes**: Right-click on a node, then click the small X button that appears in the top-right corner.
- **Connecting Nodes**: Draw a line between the input of one node and the output of another. This shows how data moves through the pipeline.
- **Disconnecting Nodes**: Click the connection line, right-click to show the X button, and click it to remove the line.
- **Node Settings**: Based on different node's behaviors, double clicks a node to open its display panel or open its settings menu.

## 1.3<!--      🟥H2🟥--><img width="094" height="1" src="https://psop.uk/wi-s" alt="Spacer">Pipeline and Project Management

- **Saving Pipelines**: Use the Save option in the Agent menu to store your pipeline as a JSON file.
- **Loading Pipelines**: You can load a pipeline from the Agent menu, from the right-click menu in the editor, or by typing `--load` when starting the software.
- **Creating a New Project**: Select New in the Agent menu. The system will ask you to save or discard your current pipeline first.
- **Managing Memory**:
    - Models stay in the system memory even after you remove them from the editor. 
    - To free up memory, use the New or Clear Pipeline options.
    - You can also go to https://IP_ADDRESS:8050/reload in your browser. Wait about 15 seconds, then refresh the page to reset the memory. 
- **Crash Recovery**: If the system closes unexpectedly, it will automatically load your most recent pipeline the next time you start it.

<a name="idend"></a><!-- END OF PAGE – 🟥🟥🟥🟥🟥 MARKER 🔼🔼                      -->