FROM python:3.13-slim
WORKDIR /app
ENV PYTHONUNBUFFERED=1
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --create-home appuser
USER appuser
EXPOSE 8080
# CHANGE ME: this expects a FastAPI object called "app" in main.py, with uvicorn in requirements.txt.
# For Flask, add gunicorn to requirements.txt and use:
#   CMD ["gunicorn", "--bind", "0.0.0.0:8080", "main:app"]
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
