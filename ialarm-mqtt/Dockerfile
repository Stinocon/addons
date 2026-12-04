
ARG BUILD_FROM=ghcr.io/hassio-addons/base:14.1.3
FROM $BUILD_FROM

# The bridge version this add-on ships. The clone below is master, so this test
# is what keeps a release honest: rebuilding an already-published tag after
# master moved on fails here, instead of silently shipping different code under
# the same version. Keep it in sync with the CHANGELOG's "Requires" line.
ARG BRIDGE_VERSION=0.15.25

ENV LANG=C.UTF-8

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

WORKDIR /tmp

# Install requirements for add-on. Node comes from the base image's Alpine
# release: base 12.x carried Alpine 3.16 and Node 16 (end of life since
# September 2023), base 14.x carries Alpine 3.18 and Node 18. No Home Assistant
# base image ships Node 20 or later yet.
RUN \
    apk add --no-cache \
        git \
        nodejs \
        npm

# clone version
WORKDIR  /app
# Record the exact commit the clone below will pick up. CI runners are cold, so
# the clone is always fresh there; the BRIDGE_VERSION test below is what actually
# protects a local `ha addons build` with a warm cache from shipping stale code.
# git ls-remote (smart HTTP) is used instead of the api.github.com REST endpoint:
# the REST API rate-limits unauthenticated requests from runner IPs and fails
# the build with 403.
RUN git ls-remote https://github.com/Stinocon/ialarm-mqtt.git refs/heads/master > /tmp/ialarm-source.txt
RUN git clone --depth 1 --branch master https://github.com/Stinocon/ialarm-mqtt.git

#install deps
WORKDIR  /app/ialarm-mqtt
# Fail the build outright if master is not the version this release claims to
# ship (see ARG BRIDGE_VERSION at the top).
RUN test "$(node -p "require('./package.json').version")" = "${BRIDGE_VERSION}"
# npm 9 (which ships with Node 18) dropped `unsafe-perm` and replaced
# `--only=production` with `--omit=dev`; the old spelling made the build fail
# outright rather than warn.
RUN npm install \
        --no-audit \
        --omit=optional \
        --no-update-notifier \
        --omit=dev \
    \
    && rm -fr \
        /root/.cache \
        /root/.npm \
        /root/.nrpmrc \
        /tmp/*        

COPY rootfs /