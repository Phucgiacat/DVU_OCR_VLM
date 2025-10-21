# 📄 VietDoc-VLM
**Document Visual Understanding with OCR–Vision Language Models**

A multimodal AI system for **understanding and extracting information from Vietnamese documents** such as invoices, receipts, and forms.  
The model integrates **OCR**, **Vision-Language Models (VLMs)**, and **layout-aware reasoning** to perform structured extraction and question answering on real-world documents.

---

## 🚀 Overview

VietDoc-VLM aims to bridge the gap between **text recognition** and **semantic understanding** in Vietnamese documents.

Traditional OCR systems can only extract plain text, often missing spatial relationships or misinterpreting document layouts.  
VietDoc-VLM combines OCR outputs with a multimodal transformer (Donut / Qwen-VL) to **understand both text and layout**, enabling tasks like:
- Extracting key-value pairs (`Company Name`, `Total`, `Date`)
- Summarizing documents into structured JSON
- Answering natural-language queries about document contents

Example:
> **Input:** “Tổng tiền hóa đơn là bao nhiêu?”  
> **Output:** `1.250.000 VND`

---

## 🧠 System Architecture

### 1. OCR & Preprocessing
- Uses **PaddleOCR** to detect and recognize Vietnamese text regions.
- Applies **OpenCV** for image enhancement and layout segmentation.
- Produces structured outputs with bounding boxes and recognized tokens.

Input Image → OCR → [text, bbox, confidence]


### 2. Multimodal Model (Vision + Language)
- **Model backbone:** Donut or Qwen-VL (both support visual-text embedding).
- Input: Document image + OCR tokens.
- Output: Structured representation or textual answer.
- Fine-tuned for Vietnamese business forms and invoices.

### 3. Post-processing & Integration
- Cleans model outputs with **regex validation** and **value matching**.
- Converts answers into **JSON**, **Excel**, or **API response**.
- Can be integrated with ERP/CRM or inventory management systems.

---

## ⚙️ Tech Stack

| Component | Technology |
|------------|-------------|
| OCR | PaddleOCR, EasyOCR |
| Vision-Language Model | Donut, Qwen-VL, BLIP-2 |
| Pre/Post-processing | OpenCV, regex, jsonschema |
| Training | PyTorch, HuggingFace Transformers |
| Interface | Gradio / Streamlit |
| Deployment | FastAPI, Docker |

---

## 🔄 Workflow

1. Upload or scan a document image  
2. OCR module extracts text boxes and bounding boxes  
3. VLM backbone interprets layout + text content  
4. The model returns structured data or answers questions  
5. Export results to Excel/JSON or ERP dashboard  

[ Image Upload ]
↓
[ OCR Engine ]
↓
[ VLM Model ]
↓
[ Structured Output / Answer ]


---

## 💡 Example Use Cases

- Reading invoices and receipts automatically  
- Extracting supplier or total cost information  
- Digitizing paper-based contracts or shipping forms  
- Smart search and Q&A over scanned documents

---

## 🧪 Current Progress

- ✅ OCR module (PaddleOCR) integrated  
- ✅ Basic layout parser built with OpenCV  
- 🚧 Fine-tuning Donut and Qwen-VL for Vietnamese dataset  
- 🚧 Building semi-automatic labeling interface (Gradio)  
- 🚧 Designing API and frontend dashboard  

---

## 🎯 Future Plans

- [ ] Release fine-tuned Vietnamese Donut model  
- [ ] Build RAG-style document chatbot for multi-file Q&A  
- [ ] Support handwritten text recognition  
- [ ] Integrate with ERPNext / WOODA inventory system  
- [ ] Publish benchmark on Vietnamese DocVQA dataset  

---

## 🧩 Repository Structure
``` bash
vietdoc-vlm/
│
├── src/
│ ├── ocr/ # PaddleOCR + layout parsing
│ ├── model/ # Donut / Qwen-VL fine-tuning
│ ├── inference/ # OCR + VLM inference pipeline
│ └── utils/ # Preprocessing and postprocessing tools
│
├── data/
│ ├── raw/ # Original scanned documents
│ └── processed/ # Labeled OCR text & bounding boxes
│
├── app/
│ └── gradio_app.py # Demo interface
│
├── requirements.txt
└── README.md
```
---

## 📚 References

- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- [Donut: Document Understanding Transformer](https://github.com/clovaai/donut)
- [Qwen-VL](https://huggingface.co/Qwen/Qwen-VL)
- [LayoutLMv3](https://huggingface.co/docs/transformers/model_doc/layoutlmv3)

---
