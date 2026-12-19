# Artem Nazemtsev

[**Kaggle · @anazemcev**](https://www.kaggle.com/anazemcev) &nbsp; · &nbsp; [Telegram](https://t.me/artemnazemtsev) &nbsp; · &nbsp; [По-русски](https://github.com/nazemcevartem)

I compete in mathematics and AI olympiads. In **computer vision**, I’m interested in real-time face recognition and estimating crowd density from images. On Kaggle, I check whether model improvements hold up across different validation splits.

I’m exploring **reinforcement learning** and **language models**. I’m particularly interested in how transformers learn from examples in context and when we can speed up generation without sacrificing quality.

## Olympiads and hackathons · 2026

| Result | Competition |
| --- | --- |
| **National winner** | [All-Russian School Olympiad in Informatics](https://olimpiada.ru/vos2026/iikt), Artificial Intelligence track |
| **Second prize** | [All-Russian Olympiad in Artificial Intelligence](https://ai.edu.gov.ru/2026) |
| **Top 30** | [Northern Eurasia Olympiad in Artificial Intelligence (NEOAI)](https://cu.ru/olympiad/events/neoai) |
| **2nd place** | [Formula of Choice ML Hackathon](https://ai-academy.ru/events/selection-formula/), Advanced track |
| **National finalist** | [All-Russian School Olympiad in Mathematics](https://olimpiada.ru/vos2026/math) |
| **Finalist** | [National Technology Olympiad](https://ntcontest.ru/tracks/nto-school/proekt-po-iskusstvennomu-intellektu/iskusstvennyy-intellekt/), Artificial Intelligence track, 2025–26 season |

<details>
<summary>Mathematics and informatics · 2025</summary>

- Regional prize winner, All-Russian School Olympiad in Informatics.
- Prize winner, Leonhard Euler and Phystech mathematics olympiads.
- Prize winner, Open School Olympiads in Mathematics and Informatics.

</details>

## Kaggle

[**Competitions Expert** · **Notebooks Expert**](https://www.kaggle.com/anazemcev)

- 🥈 **Silver** · [Enveda CASMI 2026](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra) — identifying molecules from mass spectra.
- 🥈 **Silver** · [Google Gemma 4 Developer Agent](https://www.kaggle.com/competitions/gemma-4-developer-agent) — building an agent to solve programming tasks.
- 🥉 **Bronze** · [RSNA Knee Abnormality Detection](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection) — detecting knee abnormalities in medical images.

## Selected projects

**[Real-time face recognition for attendance tracking](https://github.com/nazemcevartem/RealTime-FaceRec-Attendance-System)** · main project  
I built an attendance system in Python with OpenCV and InsightFace. It matches face embeddings from a live camera feed against reference embeddings using cosine similarity. After seven matches, it logs the name and timestamp in Google Sheets, once per person per session.

**[Counting people with density maps](https://github.com/nazemcevartem/crowd-density-counter)**  
I trained a model with a VGG16 encoder on ShanghaiTech Part A to predict crowd density maps. The loss accounts for errors in both the per-pixel density and the total count.

**[From LunarLander to fine-tuning Qwen](https://github.com/nazemcevartem/rl-from-lander-to-llm)**  
A learning notebook covering PPO and DQN in Gymnasium, plus DPO and GRPO for Qwen2.5. For GSM8K, I wrote separate reward functions for answer formatting and correctness.

**[Predicting book ratings · National Technology Olympiad](https://github.com/nazemcevartem/Solution-NTO-AI-2026-)**  
For the individual round, I combined embeddings of book descriptions with reader, book and author features. I trained a LightGBM model and evaluated it on later interactions.

---

`Python` · `C++` · `PyTorch` · `Transformers` · `LightGBM` · `scikit-learn` · `TensorFlow` · `OpenCV`
