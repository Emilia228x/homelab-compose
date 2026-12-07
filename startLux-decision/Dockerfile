# ---- build-стадия: нужна только для git ----
FROM python:3.12-slim AS builder

RUN apt-get update \
    && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

# /install — отдельный префикс, чтобы потом перенести в чистый образ
RUN pip install --no-cache-dir --prefix=/install \
        "git+https://github.com/StartLuxLabs/StartLux-Decision.git@main#egg=startlux-decide" \
        jinja2
# ---- финальный образ: slim, без git ----
FROM python:3.12-slim

WORKDIR /opt/startlux

COPY --from=builder /install /usr/local

RUN useradd -r -u 10001 startlux && mkdir -p /models && chown startlux /models
USER startlux

EXPOSE 8090

ENTRYPOINT ["startlux-decide"]
CMD ["serve", "--model", "/models/StartLux-Decision-v1.1-2B-Instant", \
     "--backend", "llamacpp", "--llamacpp-url", "http://llama-server:8080", \
     "--port", "8090"]
