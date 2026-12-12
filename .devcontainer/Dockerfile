FROM mcr.microsoft.com/devcontainers/base:bookworm

ARG TYPST_VERSION=0.15.0
# The release's published SHA-256 digests for TYPST_VERSION. To upgrade, change the version and both
# digests (https://api.github.com/repos/typst/typst/releases/tags/vX.Y.Z lists them).
ARG TYPST_SHA256_X86_64=59b207df01be2dab9f13e80f73d04d7ff8273ffd46b3dd1b9eef5c60f3eeabea
ARG TYPST_SHA256_AARCH64=cdf50ffc7b8ba759ed02200632eda3d78eb8b99aacb6611f4f75684990647620
ARG LIBERTINUS_VERSION=7.051
# SHA-256 of Libertinus-$LIBERTINUS_VERSION.zip, taken from the download on 2026-12-12 (the release
# publishes no digest). Change it along with the version.
ARG LIBERTINUS_SHA256=4d9be29b5cb380c35af8ba967abcc752ad1e07be1f738a9789c33e0dd7478c92

RUN apt-get update && apt-get install -y --no-install-recommends \
        fonts-dejavu-core \
        fonts-dejavu-extra \
        fontconfig \
        unzip \
        vim \
        poppler-utils \
        imagemagick \
    && rm -rf /var/lib/apt/lists/*

# Make vim the default editor for git commits (e.g. `git commit` with no -m).
RUN git config --system core.editor vim

# Install the typst CLI, pinned to the compiler version in typst.toml.
# Detected via `uname -m` rather than Docker's $TARGETARCH build-arg, since
# that's only populated by BuildKit/buildx, not the legacy builder.
RUN case "$(uname -m)" in \
        x86_64) ARCH=x86_64 SHA256="$TYPST_SHA256_X86_64" ;; \
        aarch64) ARCH=aarch64 SHA256="$TYPST_SHA256_AARCH64" ;; \
        *) echo "Unsupported architecture: $(uname -m)" >&2 && exit 1 ;; \
    esac \
    && curl -fsSL "https://github.com/typst/typst/releases/download/v${TYPST_VERSION}/typst-${ARCH}-unknown-linux-musl.tar.xz" -o /tmp/typst.tar.xz \
    && echo "$SHA256  /tmp/typst.tar.xz" | sha256sum -c - \
    && tar -xf /tmp/typst.tar.xz -C /tmp \
    && install -m 755 "/tmp/typst-${ARCH}-unknown-linux-musl/typst" /usr/local/bin/typst \
    && rm -rf /tmp/typst*

# Install Libertinus Serif, used by src/elements/exam.typ.
# Not packaged for Debian stable/testing, so fetch it from upstream.
RUN curl -fsSL "https://github.com/alerque/libertinus/releases/download/v${LIBERTINUS_VERSION}/Libertinus-${LIBERTINUS_VERSION}.zip" -o /tmp/libertinus.zip \
    && echo "$LIBERTINUS_SHA256  /tmp/libertinus.zip" | sha256sum -c - \
    && mkdir -p /usr/local/share/fonts/libertinus \
    && unzip -j /tmp/libertinus.zip "Libertinus-${LIBERTINUS_VERSION}/static/OTF/*.otf" -d /usr/local/share/fonts/libertinus \
    && rm -rf /tmp/libertinus.zip \
    && fc-cache -f
