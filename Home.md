
# :robot: GSOC 2023 - Web Based robotic simulator for the DIY robot kit for educators Wiki

![simple robot](./images/simple.png)

With this project, I have developed a web-based simulator for fossbot, utilizing the open-source game engine [Godot 3.5.2](https://godotengine.org/).

<div align="center">
    <img src="./images/godot.png" alt="godot logo" width="180">
</div>

The simulator represents a significant upgrade from the previous Coppelia simulator that I contributed to during its development [here](https://github.com/chronis10/fossbot-source). It includes all the methods available in the fossbot interface, which you can explore [here](https://github.com/chronis10/fossbot-source/wiki/2.-Robot-Interface). Moreover, it offers additional features such as the ability to control multiple fossbots and change the environment's obstacle terrain dynamically. This improved simulator provides a comprehensive and interactive experience for simulating and testing the capabilities of fossbot.

For communication, the simulator uses SocketIO with rooms, and a Flask-SocketIO server was also developed to support this functionality.

<div align="center">
    <img src="./images/socketio.png" alt="socketio logo" width="350" />
</div>

To execute the web simulator, I developed both a Python and JavaScript library. You can find more information about the Python library in the godot folder [here](https://github.com/chronis10/fossbot-source). Details for the JavaScript library are provided in the [Javascript Library section](6.-Javascript-library) of this wiki.

<div align="center">
<img src="./images/javascript.png" alt="js logo" width="150" />

<img src="./images/python.png" alt="python logo" width="150" />
</div>

**The source code for the web simulator can be found [here](https://github.com/eellak/fossbot-web-simulator).**

### Fossbot web simulator showcase video

[![](https://i.ytimg.com/vi/PzgRiEij-f4/hqdefault.jpg?sqp=-oaymwE1CKgBEF5IVfKriqkDKAgBFQAAiEIYAXABwAEG8AEB-AH-CYAC0AWKAgwIABABGA8gZShNMA8=\u0026rs=AOn4CLD1mxyoLkQj_b-rl-9ZMsYb6Pohqg)](https://youtu.be/PzgRiEij-f4 "")

## Complete instructions for the Fossbot Web Simulator.

The instructions separated into six chapters.

1. [Fossbot Godot Model](1.-Fossbot-godot-model)
2. [Foss Handler Node](2.-Foss-handler)
3. [Socketio Server](3.-Socketio-server)
4. [Stage Generation](4.-Stage-generation)
5. [User Tabs](5.-User-tabs)
6. [Javascript Library](6.-Javascript-library)

### Student

* [Manousos Linardakis](https://github.com/manouslinard)

### GSoC Mentors

* [Iraklis Varlamis](https://github.com/varlamis)
* [Christos Chronis](https://github.com/chronis10)

### Organization :  Open Technologies Alliance - GFOSS

[MIT License](https://github.com/eellak/fossbot-web-simulator/blob/main/LICENSE)