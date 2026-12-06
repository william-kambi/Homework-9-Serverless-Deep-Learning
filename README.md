# ML Zoomcamp 2026 – Homework 9: Serverless Deep Learning

Hair-type classifier (ONNX) served through an AWS Lambda-compatible handler, run locally and in a Docker Lambda container.

## Project structure

```
Hw09/
├── Dockerfile
├── asset_manifest.json
├── lambda_function.py
├── utils.py
├── smoke_test.py
├── requirements.txt
├── requirements-lambda.txt
├── hair_classifier_v1.onnx
├── hair_classifier_v1.onnx.data
├── sample.jpeg
└── homework.md / homework.yaml
```

## Setup

```bash
PREFIX="https://github.com/alexeygrigorev/large-datasets/releases/download/hairstyle"
curl -fL -o hair_classifier_v1.onnx.data "${PREFIX}/hair_classifier_v1.onnx.data"
curl -fL -o hair_classifier_v1.onnx "${PREFIX}/hair_classifier_v1.onnx"
curl -fL -o sample.jpeg "https://habrastorage.org/webt/yf/_d/ok/yf_dokzqy3vcritme8ggnzqlvwa.jpeg"

uv venv --python 3.13 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

## Docker

```bash
docker build -t mlzoomcamp-2026-serverless .
docker run --rm -p 9000:8080 mlzoomcamp-2026-serverless
```

## Answers

| Question | Answer |
|---|---|
| Q1 | `output` |
| Q2 | 200x200 |
| Q3 | -1.056 |
| Q4 | 0.728 |
| Q5 | `public.ecr.aws/lambda/python:3.13` |
| Q6 | 0.728 |
