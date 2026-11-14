# Build stage
FROM python:slim AS base

WORKDIR /app

COPY pingboard .




# Runtime stage
FROM python:slim

WORKDIR /app

COPY --from=base /app .

RUN pip install --upgrade pip && \
pip install -r requirements.txt


EXPOSE 8000

CMD  ["python", "app.py"]
