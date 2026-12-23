FROM python:3.11.9-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    TESSERACT_CMD=/usr/bin/tesseract

WORKDIR /app

# Install Tesseract OCR engine and English traineddata for JPEG/PNG resume OCR
RUN apt-get update && apt-get install -y --no-install-recommends \
    tesseract-ocr \
    tesseract-ocr-eng \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --upgrade pip && pip install -r requirements.txt

# Download NLP models & initialize intent classifier at build time
RUN python -m spacy download en_core_web_sm \
    && python -m nltk.downloader punkt punkt_tab stopwords wordnet averaged_perceptron_tagger \
    && python -c "import os; os.makedirs('/app', exist_ok=True)"

COPY . .

RUN python -m chatbot.download_model

EXPOSE 8000

CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port ${PORT:-8000}"]
