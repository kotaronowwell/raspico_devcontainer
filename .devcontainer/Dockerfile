# Development container for Raspberry Pi Pico (RP2040 / RP2350)
FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

ARG PICO_SDK_VERSION=2.3.0
ARG PICOTOOL_VERSION=2.3.0
# Use the Raspberry Pi OpenOCD fork for RP2350 support (branch or tag name)
ARG OPENOCD_REF=sdk-2.0.0
# RP2350 RISC-V (Hazard3) toolchain. Set INSTALL_RISCV=false to reduce image size if unused.
ARG INSTALL_RISCV=true
# If empty, select the official archive for TARGETARCH. Override the URL if needed.
ARG RISCV_TOOLCHAIN_URL
ARG TARGETARCH

ENV DEBIAN_FRONTEND=noninteractive

# --- Toolchains & build dependencies ------------------------------------
RUN printf '%s\n' \
        'Acquire::Retries "5";' \
        'Acquire::http::Timeout "300";' \
        'Acquire::https::Timeout "300";' \
        > /etc/apt/apt.conf.d/80-retries

# Keep downloaded packages across builds, including interrupted downloads.
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
    rm -f /etc/apt/apt.conf.d/docker-clean \
    && apt-get update && apt-get install -y --no-install-recommends \
        build-essential cmake ninja-build git python3 pre-commit codespell pkg-config ca-certificates curl \
        gcc-arm-none-eabi libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib \
        gdb-multiarch clangd clang-format \
        libusb-1.0-0-dev libhidapi-dev libjim-dev \
        autoconf automake libtool texinfo \
        usbutils minicom \
    && update-ca-certificates

# --- Pico SDK ------------------------------------------------------------
RUN git clone --depth 1 --branch ${PICO_SDK_VERSION} \
        --recurse-submodules --shallow-submodules \
        https://github.com/raspberrypi/pico-sdk.git /opt/pico-sdk
ENV PICO_SDK_PATH=/opt/pico-sdk

# --- picotool (also required for UF2 generation with SDK 2.x) -------------
RUN git clone --depth 1 --branch ${PICOTOOL_VERSION} \
        https://github.com/raspberrypi/picotool.git /tmp/picotool \
    && cmake -S /tmp/picotool -B /tmp/picotool/build -G Ninja \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/opt/picotool \
        -DPICOTOOL_FLAT_INSTALL=1 \
    && cmake --build /tmp/picotool/build \
    && cmake --install /tmp/picotool/build \
    && ln -s /opt/picotool/picotool/picotool /usr/local/bin/picotool \
    && rm -rf /tmp/picotool
# Let the SDK find the installed picotool instead of fetching its source each time.
ENV picotool_DIR=/opt/picotool/picotool

# --- OpenOCD (Raspberry Pi fork) ----------------------------------------
RUN git clone --depth 1 --branch ${OPENOCD_REF} --recurse-submodules --shallow-submodules \
        https://github.com/raspberrypi/openocd.git /tmp/openocd \
    && cd /tmp/openocd \
    && ./bootstrap \
    && ./configure --enable-cmsis-dap --disable-werror \
    && make -j"$(nproc)" \
    && make install \
    && rm -rf /tmp/openocd

# --- RISC-V toolchain (riscv32-unknown-elf) -------------------------------
ENV RISCV_TOOLCHAIN_PATH=/opt/riscv/riscv-toolchain-14
RUN set -eu; \
    if [ "${INSTALL_RISCV}" = "true" ]; then \
        toolchain_url="${RISCV_TOOLCHAIN_URL:-}"; \
        if [ -z "${toolchain_url}" ]; then \
            case "${TARGETARCH}" in \
                amd64) toolchain_arch=x86_64 ;; \
                arm64) toolchain_arch=aarch64 ;; \
                *) echo "Unsupported RISC-V toolchain host architecture: ${TARGETARCH}" >&2; exit 1 ;; \
            esac; \
            toolchain_url="https://github.com/raspberrypi/pico-sdk-tools/releases/download/v2.0.0-5/riscv-toolchain-14-${toolchain_arch}-lin.tar.gz"; \
        fi; \
        curl -fsSL "${toolchain_url}" -o /tmp/riscv-toolchain.tar.gz; \
        mkdir -p "${RISCV_TOOLCHAIN_PATH}"; \
        tar xzf /tmp/riscv-toolchain.tar.gz -C "${RISCV_TOOLCHAIN_PATH}"; \
        "${RISCV_TOOLCHAIN_PATH}/bin/riscv32-unknown-elf-gcc" --version; \
        rm /tmp/riscv-toolchain.tar.gz; \
    fi

# Groups for USB / serial access
RUN usermod -aG plugdev,dialout vscode

# Keep the CLI outside the mounted user configuration directory.
RUN curl -fsSL https://chatgpt.com/codex/install.sh -o /tmp/install-codex.sh \
    && CODEX_HOME=/opt/codex CODEX_INSTALL_DIR=/usr/local/bin sh /tmp/install-codex.sh \
    && rm /tmp/install-codex.sh \
    && install -d -m 0700 -o vscode -g vscode /home/vscode/.codex \
    && su - vscode -c 'codex --version'
