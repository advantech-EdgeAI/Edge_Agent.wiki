<a name="idtop"></a><!-- 🟢TOP OF PAGE - MARKER  (BLANK LINE BELOW)   -->

<!-- p align="center"><a href="https://github.com/advantech-EdgeAI/edge_agent/wiki/edge_agent_wiki.pdf" download><img height="30" src="https://img.shields.io/badge/Download_the_pdf_version_of_this_Wiki-1F883D"></a></p -->

# <!--       🟥H1🟥-->Advantech Edge Agent

Advantech Edge Agent is an easy-to-use tool for building edge AI applications. You can use it to quickly create smart assistants and automation systems. It is based on NVIDIA NanoLLM and Agent Studio.

The software combines several AI features in one place:

- Large Language Models (LLMs)
- Voice and image recognition
- Data storage for AI memory
- Connections to live cameras and sensors

It runs directly on Advantech Jetson AGX Thor and AGX Orin systems. Because it processes data locally, it provides fast results without delay.

**System Requirements**

To install and run Edge Agent, your system must have the following:

- **Hardware**: MIC-742-AT / MIC-743-AT (Jetson AGX Thor), or MIC-733AO (Jetson AGX Orin 64GB)
- **Operating System**: NVIDIA JetPack 7.2 (Thor and Orin)
- **Storage**: Thor: pre-installed 1TB SSD. Orin: NVMe SSD with at least 256 GB
- **Camera**: Standard USB web camera, such as Logitech C270
- **Network**: Internet connection is needed during installation

# <!--       🟥H1🟥-->What does this guide cover?

This guide details the usage of Edge Agent and provides preset projects ideal for quick demonstrations. As Edge Agent's features continuously grow, this guide offers updated information, enabling users to effectively utilize its services and developers to create custom functionalities.

<table name="l-00-01" align="center">  <!-- LIST START🔽🔽(BLANK LINE ABOVE) -->
<colgroup><col width="50"><col width="52"><col width="600"></colgroup>
<!-- MAIN LIST - START --><tr><td></td><!-- first cell is empty (spacer) -->
<!-- MAIN LIST - NUMBER --> <td colspan="2"><ol start="1">
<li>&emsp;&emsp;<!-- TEXT -->Guide to User Interface</li>
<li>&emsp;&emsp;<!-- TEXT -->Functional Node Descriptions</li>
<li>&emsp;&emsp;<!-- TEXT -->Preset Projects</li>
<!-- END OF MAIN LIST --> </ol></td></tr>
<!-- SUB LIST - START --> <tr><td colspan="2"></td><td><ul><!-- Entry in third column -->
<li>&emsp;&emsp;<!-- TEXT -->Factory Outfit Detection</li>
<li>&emsp;&emsp;<!-- TEXT -->Clearance Space Detection</li>
<li>&emsp;&emsp;<!-- TEXT -->Smoke and Fire Detection</li>
<li>&emsp;&emsp;<!-- TEXT -->Opened Door Detection</li>
<li>&emsp;&emsp;<!-- TEXT -->Adaptive Door Status Detection</li>
<li>&emsp;&emsp;<!-- TEXT -->OpenWord FineTune</li>
<li>&emsp;&emsp;<!-- TEXT -->Camera Agent with Tool Calling</li>
<li>&emsp;&emsp;<!-- TEXT -->Voice Agent with Wake Word</li>
<li>&emsp;&emsp;<!-- TEXT -->Event Log</li>
<li>&emsp;&emsp;<!-- TEXT -->PCB Inspection Scene Description</li>
<li>&emsp;&emsp;<!-- TEXT -->Auto-Labeling</li>
<li>&emsp;&emsp;<!-- TEXT -->Cosmos3 Video Generation</li>
<li>&emsp;&emsp;<!-- TEXT -->vLLM FineTune</li>
<!-- END OF SUB LIST -->  </ul></td></tr>
<!-- MAIN LIST - START --><tr><td></td><!-- first cell is empty (spacer) -->
<!-- MAIN LIST - NUMBER --> <td colspan="2"><ol start="4">
<li>&emsp;&emsp;<!-- TEXT -->🚧 Functional Nodes in Detail</li>
<li>&emsp;&emsp;<!-- TEXT -->🚧 Developer Guide for Customized Nodes</li>
<li>&emsp;&emsp;<!-- TEXT -->🚧 Past Versions</li>
<!-- END OF MAIN LIST --> </ol></td></tr>
</table>                               <!-- LIST END  🔼🔼(BLANK LINE BELOW) -->

# <!--       🟥H1🟥-->A note by the team

Edge Agent is being actively developed by the Advantech engineering team. You can always find the most up-to-date information on the project's Wiki. For questions or to track issues, we highly recommend creating an issue on this repository's Issues page using your GitHub account. We will respond to your submission as soon as possible after we receive it.