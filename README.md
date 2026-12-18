<h1 align="center">🪱 Deep Learning for <em>C. elegans</em> Behaviour Analysis</h1>

<p align="center">
  <img src="Images/banner.gif" width="100%" alt="Animation: grey worms crawl across a pale plate. As a purple scan line passes, each worm gains a bright colour, a number and a trail.">
</p>

<p align="center">
  Computer vision research for Parkinson's disease, carried out in the <a href="https://www.luthlab.org">Luth Lab</a> at Simmons University, May to December 2026.
</p>

<div align="center">

![23 lab videos tracked](https://img.shields.io/badge/23%20lab%20videos%20tracked-1565C0?style=for-the-badge)
![1.6 GB of body-position data](https://img.shields.io/badge/1.6%20GB%20of%20body--position%20data-6A1B9A?style=for-the-badge)
![3 tracking tools compared](https://img.shields.io/badge/3%20tracking%20tools%20compared-D35400?style=for-the-badge)

</div>

---

## 🔬 Overview

*C. elegans* is a tiny worm widely used to study **Parkinson's disease**, because changes in how it moves can point to changes in its nervous system. I used **computer vision** to turn microscopy videos of the worms into measurements of their movement.

> **🔒 Code and data:** This repository explains the research and shows selected images. The lab's code and data are not public.

---

## 👀 Can a computer tell a worm from a speck?

<p align="center">
  <img src="Images/three-views.gif" width="100%" alt="The same plate shown three ways: the original video, the earlier method with six labelled objects, and deep learning with 11 worms labelled">
</p>

Worms are thin, faint and easy to confuse with marks on the plate. Here is what each method labelled in these example frames:

| Method | Labels | Was the speck labelled? |
|---|:---:|---|
| 🟠 **wrMTrck**, the lab's earlier method | 6 | Yes, as number 3 |
| 🟢 **Deep-Worm-Tracker**, deep learning | 11 | No |

This is an example, not a measured accuracy test. I added the large number tags so that the labels are easy to read.

<details>
<summary><b>🖼️ See the three pictures one at a time</b></summary>
<br>

<img src="Images/1-original.png" width="100%" alt="The original video: a grey microscopy frame showing several thin, curved worms among dark specks">

<img src="Images/2-earlier-method.png" width="100%" alt="The earlier method, wrMTrck: a black and white frame with six labelled objects, one of which is a round speck">

<img src="Images/3-deep-learning.png" width="100%" alt="Deep-Worm-Tracker: the microscopy frame with 11 worms outlined in different colours and numbered">

</details>

---

## 🏆 What I did

- 🎥 **Ran the tracker on 23 lab videos** covering three groups of worms. It produced 1.6 GB of data describing each worm's body position in each frame where it was detected.
- 🐍 **Extended the tracker in Python.** [Deep-Worm-Tracker](https://github.com/knaticat/Deep-Worm-Tracker) is an existing open-source tool that uses YOLOv5 to detect worms and StrongSORT to follow them. I changed it to save clean data files with each worm's position, speed and body shape, along with time and scale settings.
- 🌊 **Studied movement rhythm** by applying Fourier analysis to each tracked worm, to find how often it repeats a movement.
- ⚖️ **Compared three tools:** wrMTrck, Deep-Worm-Tracker and, in the autumn, Tierpsy Tracker.
- 📊 **Presented my own poster** at STARS 2026 as first author: *Deep Learning in Parkinson's Research: Automated Worm Tracking and Behaviour Analysis*.

---

## 🔄 How it works

| Step | What happens | Method |
|---|---|---|
| 1️⃣ **Detect** | Find each worm in the microscopy video | YOLOv5 |
| 2️⃣ **Track** | Follow each worm from frame to frame | StrongSORT |
| 3️⃣ **Simplify** | Reduce the worm's body to a centre line | Skeletonisation |
| 4️⃣ **Measure** | Record its position, speed and body shape | Python |
| 5️⃣ **Find the rhythm** | Work out how often it repeats a movement | Fourier analysis |

---

## 🌊 Finding a worm's rhythm

<p align="center">
  <img src="Images/worm-rhythm.gif" width="100%" alt="Animation in three steps: a worm bends back and forth, its bends are drawn as a wave, and the strongest rhythm appears as the tallest bar">
</p>

A worm's bends repeat, a bit like a beat. **Fourier analysis** finds the strongest beat in that movement, so one worm's rhythm can be compared with another's. This drawing and the one at the top are illustrations, not lab data.

---

## 🛠️ Technologies

**Language and libraries**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-2C2D72?style=for-the-badge&logo=matplotlib&logoColor=white)

**Detection, tracking and analysis**

![YOLOv5](https://img.shields.io/badge/YOLOv5-6A1B9A?style=for-the-badge)
![StrongSORT](https://img.shields.io/badge/StrongSORT-D35400?style=for-the-badge)
![Fourier analysis](https://img.shields.io/badge/Fourier%20analysis-1565C0?style=for-the-badge)
![Tierpsy Tracker](https://img.shields.io/badge/Tierpsy%20Tracker-2E7D32?style=for-the-badge)
![wrMTrck](https://img.shields.io/badge/wrMTrck-A51C30?style=for-the-badge)

---

## ⚠️ Limitations

- The findings are **preliminary**. They do not show a biological or medical result.
- I have not measured tracking accuracy against hand-labelled video.
- The tracker still makes mistakes. In some videos it loses a worm for a moment, or labels a mark on the plate as a worm.
- The tracker sometimes gives the same worm a new number, especially when several worms are close together.
- It does not reliably tell a worm's head from its tail, so direction of movement needs a manual check.
- The lab's code and raw data cannot be shared, so the work cannot be reproduced from this repository.

---

## 👩‍🔬 Research team

I was accepted into STARS, Simmons' six-week summer research programme, for summer 2026. I continued the work during the autumn term.

| Role | Who |
|---|---|
| **Mentors** | [Dr Eric Luth](https://www.linkedin.com/in/eric-luth), [Dr Jared Deighton](https://www.linkedin.com/in/jared-deighton-phd-390362173) and [Dr Nicole Rockweiler](https://www.linkedin.com/in/nicole-rockweiler) |
| **Undergraduate biology researchers** | [Katie Mendez-Solano](https://www.linkedin.com/in/katie-mendez-solano-5a536421b/) and Rachel Beck |

---

## 📚 References

- Banerjee, S. C., Khan, K. A., & Sharma, R. (2023). Deep-worm-tracker: Deep learning methods for accurate detection and tracking for behavioral studies in *C. elegans*. *Applied Animal Behaviour Science*, 266, 106024. [doi.org/10.1016/j.applanim.2023.106024](https://doi.org/10.1016/j.applanim.2023.106024)
- Cooper, J. F., & Van Raamsdonk, J. M. (2018). Modeling Parkinson's disease in *C. elegans*. *Journal of Parkinson's Disease*, 8(1), 17–32. [Read the article](https://pmc.ncbi.nlm.nih.gov/articles/PMC5836411/)

---

<div align="center">

### 🧠 AI × Biology

**Turning biological movement into measurable data.**

[![Portfolio](https://img.shields.io/badge/Portfolio-6A1B9A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://janhavibeley.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/janhavibeley/)
[![GitHub](https://img.shields.io/badge/GitHub-1F3864?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JanhaviBeley)

</div>

