FROM python:3.15-slim

WORKDIR /app
COPY . /app

RUN pip install --no-cache-dir -r requirements.txt

CMD ["kopf", "run", "--standalone", "operator.py"]