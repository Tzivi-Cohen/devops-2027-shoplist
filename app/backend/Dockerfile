FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .


RUN --mount=type=secret,id=extra_ca \
    if [ -s /run/secrets/extra_ca ]; then \
        cat /etc/ssl/certs/ca-certificates.crt /run/secrets/extra_ca > /tmp/ca.pem && \
        export PIP_CERT=/tmp/ca.pem; \
    fi && \
    pip install --no-cache-dir -r requirements.txt && \
    rm -f /tmp/ca.pem

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
