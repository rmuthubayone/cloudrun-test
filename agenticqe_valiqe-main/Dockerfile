# BayOne VALIQE: one image, two roles (DEP-06). Not built or run in the repository's own checks.
#
#   docker build --build-context selfheal=../selfheal --target portal -t valiqe-portal .
#   docker build --build-context selfheal=../selfheal --target worker -t valiqe-worker .
#   Run from this folder; the required selfheal repository is in the sibling folder ../selfheal.
#
# The portal listens on Cloud Run's PORT (8080 by default), behind a reverse proxy (--behind-proxy, the portal stage below).
# Its first start needs two things, or it refuses to start and says which: the first administrator (sign-in on),
# made once with the create-admin command, and the proxy's address in QEIP_TRUSTED_PROXIES. docker-compose.yml shows
# both for a local trial; elsewhere put a TLS reverse proxy in front and name it (docs/DEPLOYMENT.md, Containers).
# The worker needs the browsers, so only it installs them; the portal's PDF export needs them too, so a portal
# that exports PDFs is built from the worker target (--target worker) with the portal command.

FROM python:3.14-slim AS base
ENV PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1 PYTHONPATH=/app/agent/intelligence QEIP_HOME=/data/home
WORKDIR /app
# the hashed lock: pip refuses any package whose file hash differs. No -c here: --require-hashes wants every package
# pinned in the file, and the lock already pins certifi and setuptools above the floors in pyproject.toml
# (a test checks that).
COPY requirements-lock-hashes.txt ./
RUN pip install --require-hashes -r requirements-lock-hashes.txt
COPY agent ./agent
COPY VERSION ./
# Temporarily omit self-healing to test the image build without that repository.
# Restore this copy when the selfheal source is available; the running app requires it:
# COPY --from=selfheal selfheal /selfheal/selfheal
RUN useradd --create-home valiqe && mkdir -p /data && chown valiqe /data
USER valiqe
VOLUME ["/data"]

FROM base AS portal
#EXPOSE 8080
# jobs are queued for workers: the portal does not run them itself
ENV QE_JOBS_RUN_HERE=0
# The container's network address over plain HTTP: allowed only behind a proxy named in QEIP_TRUSTED_PROXIES, with
# sign-in on (the start-up check; a test runs this command and docker-compose.yml's settings through it).
CMD ["sh", "-c", "exec python agent/intelligence/run_platform.py --host 0.0.0.0 --port \"${PORT:-8080}\" --data /data --behind-proxy"]

FROM base AS worker
USER root
RUN python -m playwright install --with-deps chromium
USER valiqe
ENV QE_JOBS_RUN_HERE=0
CMD ["python", "-m", "qeip", "worker", "--data", "/data"]
