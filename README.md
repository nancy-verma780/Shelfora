<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0C7A68,100:2BB596&height=220&section=header&text=Shelfora&fontSize=80&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=See%20the%20shelf.%20Know%20what%20to%20refill.&descAlignY=58&descSize=22" width="100%" alt="Shelfora: See the shelf. Know what to refill."/>

<img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=600&size=22&duration=2800&pause=900&color=0C7A68&center=true&vCenter=true&width=600&lines=Your+CCTV+can+count+stock+%F0%9F%93%B7;Spot+empty+shelves+early+%F0%9F%95%B3%EF%B8%8F;Refill+fast+sellers+first+%E2%9A%A1" alt="Your CCTV can count stock. Spot empty shelves early. Refill fast sellers first."/>

<br/>

<a href="https://shelfora-peach.vercel.app"><img src="https://img.shields.io/badge/🚀_Try_It_Live-0C7A68?style=for-the-badge" alt="Live demo"/></a>
<a href="docs/shelfora-demo.mp4"><img src="https://img.shields.io/badge/▶_Watch_the_Demo-F2B33D?style=for-the-badge" alt="Demo video"/></a>

<br/><br/>

**Shelfora turns the CCTV cameras a store already has into live shelf inventory.**<br/>
It counts every product, notices what's selling fast,<br/>
and tells the manager what to refill first.

<br/><br/>

<a href="docs/shelfora-demo.mp4"><img src="docs/shelfora-preview.svg" width="100%" alt="Illustration: a shelf is scanned, a gap appears and the manager gets an urgent alert"/></a>

<sub>Illustration of the idea. Click it to watch the demo video.</sub>

</div>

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

🤖 **Detect:** a YOLO11 model finds and counts products in each shelf zone

🕳️ **Find gaps:** a mapped zone with no products is flagged

⚡ **Prioritise:** fast-selling products are marked urgent

🔔 **Alert:** the manager gets the location, such as `Aisle 4, Shelf 2`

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

### 🧰 Built with

<div align="center">

<img src="https://skillicons.dev/icons?i=py,fastapi,opencv,react,ts,tailwind,vercel" alt="Python, FastAPI, OpenCV, React, TypeScript, Tailwind, Vercel"/>

<br/><br/>

<img src="https://img.shields.io/badge/YOLO11-Ultralytics-111F68?style=for-the-badge" alt="YOLO11"/>

</div>

<br/>

### 👨‍💻 Team

<div align="center">

Nancy Verma &nbsp;•&nbsp; Satyam &nbsp;•&nbsp; Bhaskar Pandey

<a href="https://www.linkedin.com/in/nancy-verma780/"><img src="https://img.shields.io/badge/Connect_with_Nancy-0A66C2?style=for-the-badge&logo=linkedin" alt="Connect with Nancy on LinkedIn"/></a>

<br/><br/>

⭐ **Like Shelfora? Give this repo a star!** ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0C7A68,100:2BB596&height=100&section=footer" width="100%" alt=""/>

</div>
