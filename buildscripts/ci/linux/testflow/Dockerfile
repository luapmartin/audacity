FROM ubuntu:24.04

LABEL org.opencontainers.image.source="https://github.com/audacity/audacity"

# The AppImage uses the host display, graphics drivers, fonts and audio libraries.
# PulseAudio's ALSA hook is removed: it would make PulseAudio the default device in both directions
# after ~/.asoundrc is read.
RUN apt-get -o APT::Update::Error-Mode=any update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        ca-certificates git \
        xvfb xauth openbox dbus-x11 \
        fonts-dejavu-core libfontconfig1 libfreetype6 libexpat1 \
        libegl1 libegl-mesa0 libgl1 libgl1-mesa-dri libglx-mesa0 libopengl0 \
        libx11-6 libx11-xcb1 libxcb1 libwayland-egl1 \
        libglib2.0-0t64 libgtk-3-0t64 libnspr4 libasound2t64 \
        pulseaudio pulseaudio-utils libasound2-plugins \
    && rm /etc/alsa/conf.d/99-pulse.conf \
    && rm -rf /var/lib/apt/lists/*
