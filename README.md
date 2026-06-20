# national-id-tax-ocr

AI-powered Vision‑Language tax assistant that extracts the **Iranian National ID (کد ملی)** from ID card images and performs **automated tax calculations** through an interactive **Gradio web interface**.

This project combines **Vision AI, OCR, and workflow automation** to build a practical AI tool for identity extraction and tax processing.

---

# Features

• Extract Iranian **National ID (10‑digit code)** from ID card images  
• Supports **Persian, Arabic, and English digits**  
• Uses **Vision‑Language AI models** for robust OCR  
• **Few‑shot prompting** to improve extraction accuracy  
• **Automatic National ID validation**  
• **Tax calculation workflow** using a graph-based pipeline  
• Interactive **Gradio UI for image upload and processing**  
• Error handling for API responses and invalid inputs  

---

# Project Architecture

The system follows a modular architecture:

Image Upload → OCR Service → National Code Extraction → Validation → Tax Calculation → Result Display

Core workflow is orchestrated through a **graph pipeline**.

---

# Project Structure
