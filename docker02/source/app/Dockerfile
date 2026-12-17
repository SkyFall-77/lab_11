# syntax=docker/dockerfile:1
FROM python:3.13-alpine@sha256:8451adc2cf05f2fb0c76ef80e3a9f9b6866b1d20137f6d39e9dc955c41cb7f56

WORKDIR /app
COPY requirements.txt ./
RUN --mount=type=secret,id=api_token,required=true \
    test -s /run/secrets/api_token \
    && pip install --no-cache-dir --no-compile --require-hashes -r requirements.txt

COPY app.py ./
USER 10001:10001
CMD ["python", "app.py"]
