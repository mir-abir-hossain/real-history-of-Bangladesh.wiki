## General Idea:
We want to feed RAG the best quality data because garbage in garbage out. So it requires some steps to get data in desired format and quality.

## Challenges:
We want to feed RAGs with content (text) from different books. Unfortunately, not all the books are standard text pdf (easy to parse). Some of them are scanned, so they are in image format. It will require OCR (ex: pytesseract) to parse text from images.

On top of books being in image format, some books have watermarks on images. In this scenario, some ML models to remove watermarks can help to get better quality text with OCR.

## High-level Architecture:

![image](https://github.com/user-attachments/assets/6e03011c-bd0e-48a3-a1c3-e80f3c57e696)

Diagram link: [Architecture Diagram](https://excalidraw.com/#json=yvlgmfxBIwRAlswjWoRC1,65b8qOXqpe5iZzky2HF4Tw)
