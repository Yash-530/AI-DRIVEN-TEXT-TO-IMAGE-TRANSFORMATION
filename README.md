# 🎨 AI-Driven Text-to-Image Transformation with Character Consistency

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-ee4c2c.svg)
![Diffusers](https://img.shields.io/badge/HuggingFace-Diffusers-yellow.svg)
![Model](https://img.shields.io/badge/Model-SDXL%20%7C%20StoryMaker-green.svg)

An end-to-end generative AI pipeline developed as a B.Tech Computer Science & Engineering capstone project. It transforms single-line prompts (including multilingual inputs) and multi-line stories into coherent images while preserving character facial identity across scenes.

---

## ✨ Key Features
- **Single-Prompt & Multilingual Generation:** Translates non-English prompts (such as Hindi) into English and synthesizes high-detail images using Stable Diffusion.
- **Character-Consistent Story Generation:** Uses `StableDiffusionXLStoryMakerPipeline`, `IP-Adapter` + `LoRA` attention processors, and `InsightFace` (`buffalo_l`) facial embeddings with mask conditioning to keep character faces and outfits consistent across sequential story frames.
- **Quantitative Evaluation Pipeline:** Evaluates generated outputs across three dimensions:
  - **CLIP Score** — Text-to-image semantic alignment
  - **SSIM** — Structural visual similarity
  - **Cosine Similarity** — Reference vs. generated face embedding consistency

---

## 📊 Sample Results & Metrics

### Phase 2: Multi-Scene Story Generation (`examples/`)
| Story Scenario | Metrics Evaluated | Takeaways |
| :--- | :--- | :--- |
| **Single Character Story** *(Breakfast → Subway → Walking a dog)* | Face Cosine Similarity: **0.70 – 0.75**<br>SSIM: **0.55 – 0.72** | Strong facial identity preservation across changing backgrounds and actions. |
| **Two-Character Story** *(Train → Street walk → Taking photos)* | Character 1 Cosine Sim: **0.73 – 0.75**<br>Character 2 Cosine Sim: **0.67 – 0.71** | Maintains distinct identities for multiple subjects simultaneously in a sequence. |

> 💡 *Tip: Check the `examples/` folder in this repository for reference images, masks, and generated story outputs.*

---

## 🗂️ Repository Structure
```text
├── Consistency_code.ipynb      # Interactive notebook for multi-scene story generation
├── consistency_code.py         # Standalone Python script for character-consistent generation
├── pipeline_sdxl_storymaker.py # Custom SDXL StoryMaker diffusion pipeline
├── ip_adapter/                 # Attention processors, Perceiver resampler & LoRA modules
├── mp_dataset.py               # Dataset preparation & preprocessing utilities
├── train_storymaker.py         # Training script for StoryMaker adapter weights
├── train.sh                    # Shell script for launching training runs
└── examples/                   # Reference portraits, masks, and sample outputs

---

---

---

## ⚙️ Quick Setup & Usage

1. **Clone the repository**

   ```bash
   git clone [https://github.com/Yash-530/AI-DRIVEN-TEXT-TO-IMAGE-TRANSFORMATION.git](https://github.com/Yash-530/AI-DRIVEN-TEXT-TO-IMAGE-TRANSFORMATION.git)
   cd AI-DRIVEN-TEXT-TO-IMAGE-TRANSFORMATION
   ```

2. **Install dependencies** *(CUDA-enabled GPU recommended)*

   ```bash
   pip install torch torchvision diffusers transformers insightface onnxruntime-gpu opencv-python pillow numpy pandas scikit-image torchmetrics matplotlib
   ```

3. **Run inference**
   - Open `Consistency_code.ipynb` in Jupyter Notebook or Google Colab, **or**
   - Configure your reference image and mask image paths in `consistency_code.py`, then run:

     ```bash
     python consistency_code.py
     ```

---

## 👥 Project Credits

- **Author:** Chintada Yashwanth (`@Yash-530`) — Batch 6A, Department of CSE, MVGR College of Engineering (Autonomous), Vizianagaram (2024–2025)
- **Team Members:** Botta Harshitha, Benhur Babu Limma, Chinni Hemanth Kumar
- **Supervisor:** Mrs. K. Vindhya Rani, Assistant Professor, Dept. of CSE
