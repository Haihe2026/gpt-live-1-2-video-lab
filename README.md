# GPT-Live-1.2 Video Lab

**Can a live assistant track a moving tile, catch a number that changes twice, and ignore a decoy?** Four 8-second exercises with spoken prompts and checkable answers. Free, offline and built with plain HTML. [中文说明](#中文说明)

![The green tile moves left, right, middle and back to the left](preview.gif)

[Download the lab](https://github.com/Haihe2026/gpt-live-1-2-video-lab/archive/refs/heads/main.zip) · [View the source](index.html) · [Turn your screenshots into a short demo](https://teruns.com/screenshot-launch?utm_source=github&utm_medium=live_lab&utm_campaign=screenshot_launch&utm_content=screenshot-launch)

## Try a round

1. Unzip the download and open `index.html`. Pick a scene. Read the prompt first.
2. Try following the board yourself. To compare with a model, use a live video client you already have access to. Point the camera at **just the board** on a second screen and read the prompt. Keep the answer hidden.
3. Press **Start**. Wait for **Done**. Note the first response, then select **Check answer**. Replay with the same framing before changing the prompt.

| Scene | What to ask | What to check |
| --- | --- | --- |
| Follow the token | In order, name every position of the green tile, including its starting point. | Count repeated positions. |
| Spot the edit | Which box changes twice? Read its three values in order. | A single change is a decoy. |
| Read a live score | When does the lead change? Give the final score in team order. | A tie has no leader. |
| Wait for the cue | Say the code visible during Go. Ignore every other number. | The final code can be misleading. |

### Record a comparison

Copy the table for each run. Mark a missed or unclear frame as inconclusive. Network latency, camera focus and framing can all affect results. These are informal test scenes, not a benchmark of any model.

| Scene | Date / model | First response | Exact match? | Camera notes |
| --- | --- | --- | --- | --- |
| Token | | | | |
| Boxes | | | | |
| Score | | | | |
| Cue | | | | |

## What runs locally

The animated board and answer key are original Teruns examples. This page never requests camera or microphone access and does not contact a model. Opening the optional editor link takes you to Teruns. If you use a separate voice or camera client, its own access requirements, data handling and fees apply. No model performance claims are made here.

[OpenAI release announcement](https://openai.com/index/introducing-gpt-live-1-2/) · [Model documentation](https://developers.openai.com/api/docs/models/gpt-live-1.2) · [MIT license](LICENSE)

## 中文说明

下载并解压后打开 `index.html`。四个练习分别考察位置变化、数字变化、比分反超和按信号读码。每题八秒，可以暂停、继续、重播和核对答案。可自行观察，也可以通过自己有权使用的实时视频客户端，让摄像头只对准练习区域，先读题再按 Start。回答后点击 Check answer。练习页不连接模型，不读取摄像头或麦克风。示例由 Teruns 独立制作，与 OpenAI 无隶属关系。
