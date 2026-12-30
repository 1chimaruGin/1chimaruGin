# Hi there 👋 I'm Kyi Thar Hein

**Senior AI Engineer · Perception & Computer Vision** · Tokyo, Japan

I build perception systems for vehicles, and AI applications. I have more than 6 years of experience in AI and have worked on many computer vision projects for clients in Japan.

I built the sensor fusion and data pipeline for cameras, CAN bus, IMU and GNSS/GPS on ROS2, in a system that ran end to end on a real vehicle. In my own projects, I now work on vision-language models for driving and on Burmese AI voices.

💼 **Open to interesting AI projects:** [kyitharhein.job@gmail.com](mailto:kyitharhein.job@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kyi-thar-hein/)

## 🔭 What I do

- 🚗 **Perception and sensor fusion:** multi-camera systems, CAN bus, IMU, GNSS/GPS, ROS2
- 👁️ **3D vision:** segmentation, depth, pose and 3D body from a single camera
- 🧠 **Vision-language models:** fine-tuning, adding new sensor inputs, controlled evaluation
- 🤖 **AI applications:** LLM pipelines, model training platforms, FastAPI and Django back ends
- 🗣️ **Voice AI:** text-to-speech fine-tuning, voice conversion, and training data from raw recordings

## 🚀 Featured projects

### [speedtrap-vlm](https://github.com/1chimaruGin/speedtrap-vlm)

A 2B vision-language model that answers driving questions from six cameras and the car's CAN bus (speed, acceleration, yaw rate and steering). I fine-tuned Qwen3.5-2B on DriveLM-nuScenes with LoRA.

<a href="https://github.com/1chimaruGin/speedtrap-vlm">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/speedtrap-dark.svg">
    <img src="assets/speedtrap-light.svg" width="640" alt="Exact-match accuracy on 388 held-out driving questions: 77% with cameras and CAN bus, 49% with CAN from another scene, 47% with cameras only">
  </picture>
</a>

Feeding the model CAN data from a different scene gives almost no gain, so the improvement comes from the signal itself. The README covers the method, all the experiments, the limits and one negative result.

`PyTorch` `Transformers` `PEFT / LoRA` `Qwen3.5` `nuScenes`

### [Lumina AI News](https://github.com/1chimaruGin/Lumina-AI-News) · [live site](https://1chimarugin.github.io/Lumina-AI-News/)

An AI news site that updates itself every three hours. It collects new models, papers and news, and Claude writes a short story for each one, daily and weekly briefings with small charts, and a Burmese version. For each open model, it reads the architecture and estimates whether the model fits on your GPU or Mac.

<a href="https://1chimarugin.github.io/Lumina-AI-News/">
  <img src="https://raw.githubusercontent.com/1chimaruGin/Lumina-AI-News/main/docs/assets/front-page.png" width="640" alt="The Lumina AI News front page: a lead story, top stories, a hot-news ticker and weekly counts">
</a>

`Python` `Claude API` `Hugging Face Hub` `GitHub Actions` `JavaScript`

### [Burmese AI voices](https://github.com/1chimaruGin/LuminaVideo/tree/main/services/voice)

Text-to-speech voices for Burmese, built for LuminaVideo by fine-tuning VoxCPM2 with LoRA. The pipeline cleans the recordings, lines each sentence up with its words, leaves out the unsure ones, then trains and serves the voice. I choose the final checkpoint by ear.

I measured two speech recognition models on Burmese and both made too many mistakes, so the voices train only on recordings with known words. I also tested voice conversion with Seed-VC, both zero-shot and fine-tuned, and decided not to use it.

`VoxCPM2` `LoRA` `Seed-VC` `Meta MMS aligner` `MelBand-RoFormer` `SpeechBrain ECAPA`

### More AI and computer vision

- [Pose-Estimation](https://github.com/1chimaruGin/Pose-Estimation): whole-body, body and hand pose on video, with YOLOv5 and MMPose
- [SimpleTracker](https://github.com/1chimaruGin/SimpleTracker): multi-object tracking with YOLOv5 and Norfair
- [EfficientDet](https://github.com/1chimaruGin/EfficientDet): training and inference on a custom detection dataset
- [LuminaVideo](https://github.com/1chimaruGin/LuminaVideo): web app that plans a short video and generates it with third-party AI models, built with a collaborator
- [BurmeseCorpus](https://github.com/1chimaruGin/BurmeseCorpus): plain-text Burmese sentences for language model training

## 💻 Languages

**Daily drivers**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)

**Also working with**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

## 🧠 AI / ML

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![JAX](https://img.shields.io/badge/JAX-888888?style=flat-square&logo=google&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![ROS2](https://img.shields.io/badge/ROS2-22314E?style=flat-square&logo=ros&logoColor=white)

## ⚙️ Back end and cloud

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

## 🛡️ Web3 and smart contract security

I also build real-time systems for crypto markets and study smart contract security.

![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)
![BNB Chain](https://img.shields.io/badge/BNB%20Chain-F0B90B?style=flat-square&logo=bnbchain&logoColor=black)
![Solana](https://img.shields.io/badge/Solana-9945FF?style=flat-square&logo=solana&logoColor=white)
![Hyperliquid](https://img.shields.io/badge/Hyperliquid-072723?style=flat-square)
![Foundry](https://img.shields.io/badge/Foundry-FE5000?style=flat-square)
![Slither](https://img.shields.io/badge/Slither-2C3E50?style=flat-square)

- [lumina-research](https://github.com/1chimaruGin/lumina-research): finds volume spikes on five exchanges and scores them with gradient boosting. Each strategy is tested on data the model has not seen, and the failures are written down too.
- [eth-mempool](https://github.com/1chimaruGin/eth-mempool): Rust listener for pending Ethereum transactions, with Prometheus metrics and replay
- [daily-web3-threat-briefing](https://github.com/1chimaruGin/daily-web3-threat-briefing): automated briefings on smart contract exploits

---

🌏 I speak English, Japanese (JLPT N4) and Burmese (native)
