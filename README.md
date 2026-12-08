<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8e0e00,100:f7971e&height=180&section=header&text=FlareGuard&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Real-time%20fire%20detection%20monitor&descAlignY=58" alt="FlareGuard" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)

**[🚀 Live demo](https://nirban-roy.github.io/FlareGuard/)**

</div>

A single-page monitor that listens to smoke and flame sensors and shows the status live.

> A learning and demo project, not a certified fire alarm.

## ✨ Features

| | |
|---|---|
| 💨 **Smoke** | Reads the MQ-2 topic `fireDetection/mq2` |
| 🔥 **Flame** | Reads `fireDetection/flame` |
| 🔁 **Broker fallback** | Tries another broker if one fails |

## 🔄 How it works

```mermaid
flowchart LR
    A(["MQ-2 smoke"]):::input --> C["MQTT"]:::process
    B(["Flame sensor"]):::input --> C
    C --> D["Status check"]:::process
    D --> E[/"Live status"/]:::output
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

```bash
git clone https://github.com/Nirban-Roy/FlareGuard.git
```

Then open `index.html` in a web browser.

## 🗂️ Directory structure

```text
FlareGuard/
└── index.html
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
