# 📄 PDF Text Extractor

A Python-based PDF Text Extractor that reads multi-page PDF documents, extracts text and tables, cleans the extracted content, and saves the processed data into a structured JSON file. The project also exports detected tables as CSV files for further analysis.

---

## 📌 Project Overview

This project demonstrates how to process PDF documents using Python. It can:

- Read multi-page PDF files
- Extract text from every page
- Extract tables from PDF pages
- Clean and preprocess extracted text
- Save processed data into a JSON file
- Export tables into CSV files
- Search for words in the extracted text
- Display the most frequent words

---

## 🚀 Features

- 📄 Multi-page PDF reading
- 📝 Text extraction using **PyPDF**
- 📊 Table extraction using **pdfplumber**
- 🧹 Text cleaning using Regular Expressions
- 💾 JSON export
- 📁 CSV export for extracted tables
- 🔍 Word search functionality
- 📈 Most frequent words analysis

---

## 🛠️ Technologies Used

- Python
- PyPDF
- pdfplumber
- Pandas
- JSON
- Regular Expressions (re)

---

## 📂 Project Structure

```
PDF-Text-Extractor/
│
├── pdf_extractor.ipynb
├── World Bank Group Annual Report 2025.pdf
├── output.json
├── requirements.txt
├── README.md
├── .gitignore
│
└── tables/
    ├── table_1_page_9.csv
    ├── table_2_page_15.csv
    └── ...
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/PDF-Text-Extractor.git
```

Move into the project directory

```bash
cd PDF-Text-Extractor
```

Install the required libraries

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

1. Open **pdf_extractor.ipynb** in Jupyter Notebook or JupyterLab.
2. Place your PDF inside the project folder.
3. Update the PDF filename in the notebook if needed.
4. Run all notebook cells.
5. The extracted data will be saved as:
   - `output.json`
   - CSV files inside the `tables/` folder.

---

## 📖 Workflow

```
PDF Document
      │
      ▼
Read PDF
      │
      ▼
Extract Text
      │
      ▼
Extract Tables
      │
      ▼
Clean Text
      │
      ▼
Generate Statistics
      │
      ▼
Export JSON & CSV
```

---

## 📊 Output

The project generates:

- Clean extracted text
- Page-wise extracted content
- Extracted tables
- JSON file
- CSV files for each detected table

---

## 📦 Sample JSON Structure

```json
{
    "metadata": {},
    "summary": {},
    "pages": [],
    "tables": []
}
```

---

## 🎯 Learning Outcomes

Through this project, I learned:

- PDF processing in Python
- Reading multi-page documents
- Extracting structured and unstructured data
- Table extraction techniques
- Text preprocessing for NLP
- Working with JSON files
- Exporting structured data using Pandas

---

## 🔮 Future Improvements

- Streamlit Web Application
- OCR support for scanned PDFs
- Image extraction
- Keyword highlighting
- Automatic document summarization
- AI-powered Question Answering over PDFs

---

## 👨‍💻 Author

**Kunal Walunj**

B.Tech – Artificial Intelligence & Data Science

---

## ⭐ If you found this project useful, consider giving it a Star!