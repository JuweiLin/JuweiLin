# Juwei Lin

**Software engineering · Applied AI · Research software**

I build web applications, language technology, and tools that connect experiments, data, and devices.

<a href="https://juweilin.github.io/">
  <img src="https://juweilin.github.io/portfolio/hero.jpg" width="480" alt="Open Juwei Lin's interactive portfolio">
</a>

**[Explore my portfolio](https://juweilin.github.io/)** · [Public pull requests](https://github.com/search?q=is%3Apr+is%3Apublic+author%3AJuweiLin&type=pullrequests) · [LinkedIn](https://www.linkedin.com/in/juwei-lin/)

## Selected projects

### Reading & Audio Sync

A PsychoPy experiment that measures reading speed and uses it to pace sentence audio. It coordinates eye tracking, speech generation on a separate GPU service, and structured session logs. A dummy mode supports development without an eye tracker.

**Python · PsychoPy · EyeLink · F5-TTS**

[Repository and setup](https://github.com/JuweiLin/psychopy_synchronization#readme) · [Case study](https://juweilin.github.io/#reading-audio)

### Topic Shift Detection

An NLP pipeline for detecting when a conversation changes topics. It combines transformer sentence representations with configurable sequence classifiers and evaluates results using precision, recall, F1, and threshold sweeps.

**Python · PyTorch · Hugging Face Transformers**

[Repository](https://github.com/JuweiLin/Topic-Shifting-CNN) · [Training code](https://github.com/JuweiLin/Topic-Shifting-CNN/blob/main/train.py) · [Case study](https://juweilin.github.io/#topic-shift)

### AR Device Coordination

An asynchronous backend prototype that connects devices, a phone interface, and headsets. It routes commands, broadcasts device state, and sends task progress to headset clients.

**Python · asyncio · aiohttp · WebSockets**

[Repository](https://github.com/JuweiLin/ARProject) · [Service entry point](https://github.com/JuweiLin/ARProject/blob/main/main.py) · [Case study](https://juweilin.github.io/#ar-devices)
