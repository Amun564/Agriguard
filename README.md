<div align="center">

# 🥭 AgriGuard
### AI-Powered Mango Leaf Disease Detection — Offline, Bilingual, In Your Pocket

*Bringing accessible plant health diagnostics to rural farmers in Pakistan.*

![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-blue)
![Built with Flutter](https://img.shields.io/badge/built%20with-Flutter-02569B?logo=flutter)
![Powered by TensorFlow Lite](https://img.shields.io/badge/ML-TensorFlow%20Lite-FF6F00?logo=tensorflow)
![Offline First](https://img.shields.io/badge/mode-fully%20offline-success)
![Language](https://img.shields.io/badge/language-Urdu%20%7C%20English-critical)

</div>

---

> *"Give a farmer a diagnosis, and they treat one leaf. Give a farmer a plant pathologist in their pocket, and they save the harvest."*

## 📖 About the Project

Mango is one of Pakistan's most economically important crops, yet the farmers who grow it often have little access to timely plant pathology expertise. A leaf disease that goes unnoticed for even a few days can spread through an orchard, cutting into a season's yield and a family's income. Agricultural extension officers are stretched thin, and many rural areas have unreliable or no internet access — ruling out cloud-based diagnostic tools.

**AgriGuard** was built to close that gap. It's a mobile application that turns a farmer's smartphone into an on-the-spot plant pathologist — capable of identifying mango leaf disease, gauging how severe it is, and recommending treatment, entirely offline.

The app was designed around a simple idea: diagnostic AI is only useful to the people who need it most if it works without an internet connection, in their own language, and in a way that matches how they actually walk through their orchard.

---

## 🧠 How It Works

A farmer photographs a mango leaf, and two AI models work together behind the scenes:

- 🔍 A **classification model (MobileNetV3-Large)** identifies which disease, if any, is present — tuned to run quickly even on modest, low-end Android hardware.
- 🎯 A **segmentation model (Attention U-Net)** maps out exactly which parts of the leaf are affected, giving a visual and quantitative sense of how far the disease has progressed.

Together, these outputs feed into a **severity-based dosage engine**, which converts the diagnosis into a concrete, actionable treatment recommendation rather than just a label.

Every part of this pipeline runs **on-device via TensorFlow Lite**, so the app works fully offline in the field. The entire interface is **bilingual in Urdu and English**, making it usable by the communities it's actually built for.

---

## 🔲 Nine-Cell Grid Canopy Scanning

A single leaf only tells part of the story — disease severity often varies across a tree. So instead of a one-shot photo, AgriGuard guides the farmer through a **structured 3×3 grid scan** of the entire canopy, treating the tree like nine distinct zones rather than one blur of leaves:

```
        LEFT           CENTER          RIGHT
      ┌───────────┬───────────┬───────────┐
 TOP  │  Cell 1   │  Cell 2   │  Cell 3   │
      ├───────────┼───────────┼───────────┤
 MID  │  Cell 4   │  Cell 5   │  Cell 6   │
      ├───────────┼───────────┼───────────┤
 BOT  │  Cell 7   │  Cell 8   │  Cell 9   │
      └───────────┴───────────┴───────────┘
```

- Each of the 9 cells corresponds to a **specific region of the canopy** (top/middle/bottom × left/center/right), so no part of the tree is skipped or over-sampled.
- The farmer captures one photo per cell, and AgriGuard runs the **full classification + segmentation pipeline independently on each one** — meaning each zone gets its own disease label and severity score.
- The nine individual results are then **aggregated into a single whole-tree health report**, highlighting which specific zones are worst-affected — so treatment can be targeted (e.g. "disease concentrated in the bottom-left of the canopy") rather than applied blindly to the entire tree.
- This turns a vague "the tree looks sick" impression into a **spatial, data-backed map of exactly where the problem is worst** — genuinely useful for deciding where to prioritize spraying or pruning.

---

## 🎯 Why It Matters

Early, accurate disease detection is one of the highest-leverage interventions available to smallholder farmers — it's the difference between treating a problem early and losing part of a harvest. By making that diagnostic capability free, offline, and locally accessible, AgriGuard aims to lower the barrier between a farmer noticing something is wrong and knowing exactly what to do about it.

---

## ✨ At a Glance

| | |
|---|---|
| 🌿 **Detects** | Multiple mango leaf disease classes |
| 📊 **Measures** | Severity via pixel-level segmentation |
| 🔲 **Scans** | Full canopy via 3×3 grid, not just one leaf |
| 💊 **Recommends** | Severity-matched treatment dosage |
| 📡 **Runs** | 100% offline, on-device |
| 🗣️ **Speaks** | Urdu & English |

---

## 🛠️ Tech Stack

| Layer                  | Technology                          |
|-------------------------|--------------------------------------|
| Frontend                | Flutter (Dart)                      |
| Classification Model     | MobileNetV3-Large                   |
| Segmentation Model       | Attention U-Net                     |
| On-device Inference      | TensorFlow Lite                     |
| Localization             | Urdu / English (i18n)               |

---

## 📈 Model Performance

| Model                          | Metric      | Score       |
|--------------------------------|-------------|-------------|
| MobileNetV3-Large (Classification) | Accuracy    | **91.83%**  |
| Attention U-Net (Segmentation)     | Accuracy    | **96.86%**  |

---

## 👥 Team

Developed as an academic research project by a small team, spanning model development, mobile engineering, and field-usability design for rural deployment contexts.

---

## 📬 Contact

For questions, collaboration inquiries, or access to the research paper, reach out to **Amun** at **amunbinyamin@gmail.com**.

---

<div align="center">

*Built to give every farmer a plant pathologist in their pocket.* 🌱

</div>
