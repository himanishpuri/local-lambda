FROM python:3.13-slim

WORKDIR /app
COPY runtime.py ./

RUN pip install --no-cache-dir requests==2.34.2

CMD ["python", "runtime.py"]