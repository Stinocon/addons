# Deliberately without a default, unlike the other add-ons in this repository.
#
# They can afford one: ialarm-mqtt uses a multi-arch manifest, so the same reference is right
# on both architectures, and reel2recipe is amd64-only. This add-on is the first here that is
# multi-arch on *architecture-specific* base images, and there a default is a trap: the builder
# action does not pass BUILD_FROM unless the workflow asks it to, so the default quietly wins
# and one of the two architectures gets the other one's base image. That is exactly what
# happened on the first build — an aarch64 base pulled on an x86 runner, failing at the first
# RUN with exit 255 and an error naming neither the architecture nor the image.
#
# With no default, a missing BUILD_FROM fails immediately and says the base name is empty.
# The value comes from build.yaml, passed per architecture by the workflow's `build-args`.
ARG BUILD_FROM
FROM ${BUILD_FROM}

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Debian and not Alpine: pyezvizapi pulls in `cryptography` and `pycryptodome`, which ship
# manylinux (glibc) wheels. On musl there are no binaries for either, and the build would
# compile Rust and C from source on every architecture.

# No default on purpose: a missing build-arg must fail the check below, not
# silently build as one architecture.
ARG BUILD_ARCH
# Pinned, not floating: 2.9.1 is the first 2.x line the bridge runs on. The 2.x line
# renamed the stream modules (pyezvizapi.streaming.*) and replaced the legacy push
# registration with the channel-99 worker, which the telemetry drives -- so an older
# release or an untested newer major is out. The assertions further down check the
# session driver is still importable under its new path and that the two signatures
# the session depends on are still there, because losing either would not fail at
# build time -- it would fail as a cloud session nobody can close, on a battery.
ARG PYEZVIZAPI_VERSION="2.9.1"
# The bridge, pinned to the commit this add-on version was released with -- not to a branch.
# Before 0.1.18 this was `main`, cloned when the image was built, so the same add-on version
# could carry different code depending on the day it was built, and rebuilding an old version
# shipped whatever main held then. A commit is immutable; the version check further down
# fails the build if this one does not carry the version config.yaml declares. Bump the two
# together.
ARG BRIDGE_REF="11e34b45c0e4dc2c198d880a554509b0c4074c08"

ENV \
    LANG="C.UTF-8" \
    VIRTUAL_ENV="/opt/venv" \
    PATH="/opt/venv/bin:/usr/local/bin:/usr/bin:/bin" \
    PIP_DISABLE_PIP_VERSION_CHECK="1" \
    PIP_NO_CACHE_DIR="1" \
    PIP_ROOT_USER_ACTION="ignore" \
    # Unbuffered, or the supervisor's log lines would sit in a pipe buffer and reach the
    # add-on log minutes late -- exactly when somebody is watching it to see what broke.
    PYTHONUNBUFFERED="1"

RUN \
    if [ "${BUILD_ARCH}" != "aarch64" ] && [ "${BUILD_ARCH}" != "amd64" ]; then \
        echo "Unsupported architecture: ${BUILD_ARCH}. See config.yaml." >&2; exit 1; \
    fi

# ffmpeg remuxes the camera payload into MPEG-TS with codec copy only -- it never
# transcodes, which is why this runs fine without a GPU.
RUN \
    apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        ffmpeg \
        python3 \
        python3-venv \
    && rm -rf /var/lib/apt/lists/*

# A virtual environment rather than Debian's system Python: pip refuses to touch an
# externally-managed interpreter, and --break-system-packages is a promise this image
# cannot keep across base-image updates.
RUN python3 -m venv "${VIRTUAL_ENV}"

RUN pip install "pyezvizapi==${PYEZVIZAPI_VERSION}"

# ---------------------------------------------------------------------------------------
# The bridge
# ---------------------------------------------------------------------------------------
# The source archive of exactly that commit; no git needed in the image. No cache-bust either,
# which `main` needed: a different commit is a different URL, so the layer is rebuilt exactly
# when the pinned code changes -- and the build no longer calls the GitHub API, whose
# unauthenticated rate limit could fail it.
RUN pip install "https://github.com/Stinocon/ezviz-stream-bridge/archive/${BRIDGE_REF}.tar.gz"

# The pinned commit has to be the release this add-on version names. BUILD_VERSION is the
# add-on version the builder passes in; a mismatch means BRIDGE_REF was not bumped with
# config.yaml (or was bumped alone), and an image labelled with one version would run another.
ARG BUILD_VERSION
RUN \
    if [ -n "${BUILD_VERSION}" ]; then \
        python3 -c "import sys, ezviz_stream_bridge as bridge; \
sys.exit(0 if bridge.__version__ == sys.argv[1] else \
f'bridge {bridge.__version__} at BRIDGE_REF, but the add-on is {sys.argv[1]}: bump BRIDGE_REF')" \
            "${BUILD_VERSION}"; \
    fi

# ---------------------------------------------------------------------------------------
# What the image promises, checked while it is still being built
# ---------------------------------------------------------------------------------------
# Every one of these is something the running add-on would otherwise discover on a user's
# machine: a missing command, a renamed flag, an ffmpeg without the encoders. Failing here
# costs a red build; failing there costs a restart loop and an unreadable log.
RUN \
    ezviz-stream-bridge --help > /dev/null \
    && python3 -c "import ezviz_stream_bridge; print(ezviz_stream_bridge.__version__)" \
    && python3 -m ezviz_stream_bridge.proxy --help > /dev/null \
    && python3 -m ezviz_stream_bridge.proxy --help | grep -q -- --first-video-timeout \
    && python3 -m ezviz_stream_bridge.proxy --help | grep -q -- --log-ffmpeg-stderr \
    && python3 -m ezviz_stream_bridge.proxy --help | grep -q -- --audio-window \
    && python3 -m ezviz_stream_bridge.proxy --help | grep -q -- --timeout-cooldown \
    && python3 -m ezviz_stream_bridge.proxy --help | grep -q -- --max-stream-duration \
    && python3 -m ezviz_stream_bridge.telemetry --help > /dev/null \
    && python3 -m ezviz_stream_bridge.telemetry --help | grep -q -- --mqtt-credentials-file \
    && ffmpeg -hide_banner -version > /dev/null \
    && python3 -c "from pyezvizapi.streaming.cloud.bootstrap import open_cloud_stream" \
    && python3 -c "from pyezvizapi.streaming.cloud.protocol import VtmChannel, rtp_payload" \
    && python3 -c "\
import inspect; \
from pyezvizapi.streaming.cloud.bootstrap import open_cloud_stream; \
from pyezvizapi.streaming.cloud.protocol import VtmStreamClient; \
assert 'socket_factory' in inspect.signature(open_cloud_stream).parameters; \
assert 'include_control' in inspect.signature(VtmStreamClient.iter_packets).parameters" \
    && python3 -c "from pyezvizapi.client import EzvizClient" \
    && python3 -c "from ezviz_stream_bridge.rtp import AacHbrDepacketizer, RtpDepacketizer, detect_codec"

COPY rootfs /

LABEL \
    io.hass.name="EZVIZ Stream Bridge" \
    io.hass.description="EZVIZ camera video as MPEG-TS for go2rtc and Frigate" \
    io.hass.arch="aarch64|amd64" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION}
