# Stage 1: Build environment
FROM python:3.12-slim-bookworm as build

LABEL maintainer="IDinsight"

# Define build arguments
ARG NAME=aaq_backend
ARG HOME_DIR=/usr/src/${NAME}
ARG WHISPER_MODEL_DIR=/whisper_models

# Set up the build environment
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc libpq-dev python3-dev dos2unix ffmpeg \
    && rm -rf /var/lib/apt/lists/*

# Set up the home directory and permissions
RUN useradd -ms /bin/bash -d ${HOME_DIR} container_user \
    && mkdir -p ${HOME_DIR} /tmp/prometheus \
    && chown -R container_user: ${HOME_DIR} /tmp/prometheus \
    && mkdir -p ${WHISPER_MODEL_DIR} \
    && chown -R container_user:container_user ${WHISPER_MODEL_DIR}

# Install Python dependencies from uv.lock into /opt/venv (outside HOME_DIR so
# the final stage can copy it on its own). --frozen fails the build if
# uv.lock is out of date with pyproject.toml instead of silently re-resolving.
COPY --from=ghcr.io/astral-sh/uv:0.11.26 /uv /bin/uv
ENV UV_PROJECT_ENVIRONMENT=/opt/venv \
    UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never
COPY pyproject.toml uv.lock /deps/
RUN cd /deps && uv sync --frozen --no-dev --no-install-project --no-cache

# Copy the application source code
COPY . ${HOME_DIR}

# Convert line endings
RUN find ${HOME_DIR} -type f -print0 | xargs -0 dos2unix

# Ensure startup script is executable
RUN chmod +x ${HOME_DIR}/startup.sh

# Stage 2: Final image
FROM python:3.12-slim-bookworm

# Define runtime arguments
ARG NAME=aaq_backend
ARG PORT=8000
ARG HOME_DIR=/usr/src/${NAME}
ARG WHISPER_MODEL_DIR=/whisper_models

# Install required shared libraries
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 ffmpeg \
    && rm -rf /var/lib/apt/lists/*

# Copy the virtualenv from the build stage. Its interpreter symlinks to
# /usr/local/bin/python3, which this identical base image also provides.
COPY --from=build /opt/venv /opt/venv

# Copy the application files and directories from the build stage
COPY --from=build ${HOME_DIR} ${HOME_DIR}
COPY --from=build /tmp/prometheus /tmp/prometheus
COPY --from=build ${WHISPER_MODEL_DIR} ${WHISPER_MODEL_DIR}

# Set environment variables
ENV PATH="/opt/venv/bin:${PATH}"
ENV PYTHONPATH="${PYTHONPATH}:${HOME_DIR}"
ENV PORT=${PORT}
ENV WHISPER_MODEL_DIR=${WHISPER_MODEL_DIR}

# Set working directory and expose the port
WORKDIR ${HOME_DIR}
EXPOSE ${PORT}

# Download cross-encoder model
RUN python -c "from transformers import AutoModel; AutoModel.from_pretrained('cross-encoder/ms-marco-MiniLM-L-6-v2')"

# Download sentence-transformers model
RUN python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')"

# Download whisper model for language detection
RUN python -c "from faster_whisper import WhisperModel; model = WhisperModel('tiny', download_root='${WHISPER_MODEL_DIR}')"

# Define the command to run the application

CMD ["./startup.sh"]
