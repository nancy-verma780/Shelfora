<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0C7A68,100:2BB596&height=220&section=header&text=Shelfora&fontSize=80&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=See%20the%20shelf.%20Know%20what%20to%20refill.&descAlignY=58&descSize=22" width="100%" alt="Shelfora: See the shelf. Know what to refill."/>

<img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=600&size=22&duration=2800&pause=900&color=0C7A68&center=true&vCenter=true&width=600&lines=Your+CCTV+can+count+stock+%F0%9F%93%B7;Spot+empty+shelves+early+%F0%9F%95%B3%EF%B8%8F;Refill+fast+sellers+first+%E2%9A%A1" alt="Your CCTV can count stock. Spot empty shelves early. Refill fast sellers first."/>

<br/>

<a href="https://shelfora-peach.vercel.app"><img src="https://img.shields.io/badge/🚀_Try_It_Live-0C7A68?style=for-the-badge" alt="Live demo"/></a>
<a href="docs/shelfora-demo.mp4"><img src="https://img.shields.io/badge/▶_Watch_the_Demo-F2B33D?style=for-the-badge" alt="Demo video"/></a>

<br/><br/>

<img src="https://img.shields.io/badge/mAP50-99.4%25-0C7A68?style=flat-square" alt="mAP50 99.4%"/> <img src="https://img.shields.io/badge/Precision-99.6%25-2BB596?style=flat-square" alt="Precision 99.6%"/> <img src="https://img.shields.io/badge/Recall-99.8%25-F2B33D?style=flat-square" alt="Recall 99.8%"/>

<br/><br/>

**Shelfora turns the CCTV cameras a store already has into live shelf inventory.**<br/>
It counts every product, notices what's selling fast,<br/>
and tells the manager what to refill first.

<br/><br/>

<a href="docs/shelfora-demo.mp4"><img src="docs/shelfora-preview.svg" width="100%" alt="Illustration: a shelf is scanned, a gap appears and the manager gets an urgent alert"/></a>

<sub>Illustration of the idea. Click it to watch the demo video.</sub>

</div>

<div align="center">

[📖 Story](#-the-story)&nbsp;&nbsp; [🎮 Play](#-can-you-spot-the-empty-shelf)&nbsp;&nbsp; [💡 How it works](#-how-it-works)&nbsp;&nbsp; [🎞️ Pitch](#%EF%B8%8F-the-pitch)&nbsp;&nbsp; [📊 Results](#-model-results)&nbsp;&nbsp; [🚀 Run it](#-run-it-yourself)

</div>

> [!NOTE]
> Shelfora is a working prototype. The hosted demo runs on **simulated store data**.

<br/>

### 📖 The story

Meet Elena the shopper, Leo the store associate and Maya the manager.

<img src="docs/comic-1.jpg" width="100%" alt="Comic page 1: Elena finds her cereal out of stock, and Maya explains that billing software cannot see the shelf"/>

<details>
<summary><b>📚 Turn the page: how Maya's team fixes it (4 more pages)</b></summary>
<br/>

<img src="docs/comic-2.jpg" width="100%" alt="Comic page 2: existing CCTV captures the shelf and OpenCV prepares the image"/>
<img src="docs/comic-3.jpg" width="100%" alt="Comic page 3: YOLO boxes the visible products and the empty space stands out"/>
<img src="docs/comic-4.jpg" width="100%" alt="Comic page 4: the backend records shelf status and fast sellers are refilled first"/>
<img src="docs/comic-5.jpg" width="100%" alt="Comic page 5: the shelf is restocked and Elena finds her cereal"/>

</details>

<br/>

### 🎮 Can you spot the empty shelf?

Pick a shelf and click to check it.

<details>
<summary>🥛 🥛 🥛 🥛 &nbsp; <b>Shelf 1</b></summary>
<br/>

✅ Fully stocked. No action needed.

</details>

<details>
<summary>🧃 🧃 ⬜ 🧃 &nbsp; <b>Shelf 2</b></summary>
<br/>

🚨 **Gap found!** If juice sells fast, this goes to the top of the refill list.

</details>

<details>
<summary>🍪 🍪 🍪 🍪 &nbsp; <b>Shelf 3</b></summary>
<br/>

✅ Fully stocked. No action needed.

</details>

<br/>

### 💡 How it works

```mermaid
flowchart LR
    A(["📷 Watch"]) ==> B(["🤖 Detect"]) ==> C(["🕳️ Find gaps"]) ==> D(["⚡ Prioritise"]) ==> E(["🔔 Alert"])
    classDef step fill:#0C7A68,stroke:#2BB596,color:#ffffff
    class A,B,C,D,E step
```

<details>
<summary><b>👀 See each step</b></summary>
<br/>

📷 **Watch:** reads video from the store's existing CCTV

🤖 **Detect:** a YOLO11 model finds products, which are counted slot by slot

🕳️ **Find gaps:** each shelf slot is compared with how many products it holds when full

⚡ **Prioritise:** fast-selling products are marked urgent

🔔 **Alert:** the manager gets the location, such as `Aisle 4, Shelf 2`

</details>

<br/>

**🧮 What gets refilled first?**

```mermaid
pie showData title Refill priority score
    "Stock level" : 50
    "Selling speed" : 30
    "Time to empty" : 20
```

<details>
<summary><b>🧠 Explore the mind map</b></summary>
<br/>

```mermaid
mindmap
  root((Shelfora))
    Problem
      Empty shelves
      Periodic manual checks
    Solution
      Existing CCTV
      YOLO detection
      FastAPI dashboard
    Challenges
      Hidden products
      Lighting
      Camera angle
      Similar packaging
```

</details>

<br/>

### ✨ Features

📷 **No new hardware** · works with the cameras already installed

🔢 **Live counts** · see what is physically on the shelf

🕳️ **Gap detection** · catch empty slots during the day

⚡ **Smart priority** · refill what matters most first

📍 **Exact location** · walk straight to the right shelf

```diff
- Before: manual walk-throughs, late stock counts, guesswork
+ After:  automatic alerts, live stock, fast sellers first
```

<br/>

### 🎞️ The pitch

<div align="center">
<img src="docs/deck.gif" width="100%" alt="Five slides: Shelfora title, the empty shelf problem, the gap between data and reality, a comparison with traditional systems, and known limits"/>
</div>

> **Shelfora doesn't replace your inventory software. It gives it eyes.**

<br/>

### 📊 Model results

The included YOLO11n model was trained for 12 rounds on 354 shelf photos and tested on 53 it had not seen.

```text
mAP50      ████████████████████  99.4%
mAP50-95   ███████████████░░░░░  74.3%
Precision  ████████████████████  99.6%
Recall     ████████████████████  99.8%
```

<details>
<summary><b>🔍 Read this before trusting the numbers</b></summary>
<br/>

- The photos are mostly tobacco displays in Turkish shops, so expect lower scores in a new store.
- The included model finds products. It does not detect empty gaps or name items by itself.
- The dataset is licensed for research only.
- Fine-tune with frames from your own cameras before real use.

</details>

<br/>

### 🚀 Run it yourself

No camera or GPU needed: the demo mode simulates a shop.

**Backend**

```bash
git clone https://github.com/nancy-verma780/Shelfora.git
cd Shelfora/vision-server
pip install fastapi "uvicorn[standard]" pyyaml numpy opencv-python-headless
uvicorn shelfora.api:app --port 8000
```

**Dashboard** (in a second terminal, from the `Shelfora` folder)

```bash
cd dashboard
npm install
npm run dev
```

Then open **Settings → Connect your store** and enter `http://localhost:8000`.

<br/>

### 🤔 Quick quiz

<details>
<summary><b>Why can't billing software spot an empty shelf?</b></summary>
<br/>
It records what was sold, not what is physically on the shelf.
</details>

<details>
<summary><b>Two shelves are low. Which gets refilled first?</b></summary>
<br/>
The one with the higher priority score, based on stock level, selling speed and time to empty.
</details>

<details>
<summary><b>What can fool the camera?</b></summary>
<br/>
Products hidden behind others, poor lighting, bad camera angles and look-alike packaging.
</details>

<br/>

### 🧰 Built with

<div align="center">

<img src="https://skillicons.dev/icons?i=py,fastapi,opencv,react,ts,tailwind,vercel" alt="Python, FastAPI, OpenCV, React, TypeScript, Tailwind, Vercel"/>

<br/><br/>

<img src="https://img.shields.io/badge/YOLO11-Ultralytics-111F68?style=for-the-badge" alt="YOLO11"/>

</div>

<br/>

### 👨‍💻 Team

<div align="center">

Nancy Verma &nbsp;•&nbsp; Satyam Pandey &nbsp;•&nbsp; Bhaskar Pandey



⭐ **Like Shelfora? Give this repo a star!** ⭐
<a href="https://www.linkedin.com/in/nancy-verma780/"><img src="https://img.shields.io/badge/Connect_with_Nancy-0A66C2?style=for-the-badge&logo=linkedin" alt="Connect on LinkedIn"/></a>

<br/><br/>
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0C7A68,100:2BB596&height=100&section=footer" width="100%" alt=""/>

</div>
