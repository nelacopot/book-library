FROM python:3.12-slim-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 \
    PATH=/usr/lib/jvm/java-17-openjdk-amd64/bin:$PATH \
    PYSPARK_PYTHON=python \
    PYSPARK_DRIVER_PYTHON=python \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PYARROW_IGNORE_TIMEZONE=1

RUN apt-get update \
    && apt-get install -y --no-install-recommends openjdk-17-jre-headless ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*

RUN python -m pip install --no-cache-dir \
    pyspark==4.1.1 \
    jupyterlab==4.4.10 \
    pandas==2.3.3 \
    pyarrow==26.0.1 \
    fastavro==1.13.1 \
    cramjam==2.14.0 \
    "dlt[filesystem,pyiceberg]>=1.16.0" \
    "pymongo[zstd]>=4.4,<5" \
    "sqlalchemy>=2.0.18"

WORKDIR /home/jovyan/work
EXPOSE 8888

CMD ["jupyter", "lab", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--allow-root"]
