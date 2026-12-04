# SPDX-License-Identifier: AGPL-3.0-or-later
#
# Images "distroless" Teleport et tbot, calquées sur
# build.assets/charts/Dockerfile-distroless et Dockerfile-tbot-distroless du
# dépôt upstream, mais alimentées par les archives binaires produites par notre
# pipeline (dist/linux-<arch>/teleport-*-bin.tar.gz) au lieu d'un .deb.
#
# Cibles :
#   --target tbot      -> image tbot (Machine ID)
#   (par défaut)       -> image teleport
#
# Build multi-arch sans émulation : les étapes de préparation tournent sur la
# plateforme du runner ($BUILDPLATFORM), seule l'image finale est par arch.

ARG BASE_IMAGE=gcr.io/distroless/cc-debian13

# --- Dépendances runtime (dumb-init, PAM, audit) pour l'arch cible ----------
FROM --platform=$BUILDPLATFORM debian:13 AS staging
ARG TARGETARCH
RUN set -eux; \
    dpkg --add-architecture "${TARGETARCH}"; \
    apt-get update; \
    mkdir -p /opt/staging/root /opt/staging/status /tmp/debs; \
    cd /tmp/debs; \
    for pkg in dumb-init libpam0g libaudit1 libcap-ng0; do \
      apt-get download "${pkg}:${TARGETARCH}"; \
      dpkg-deb -R ${pkg}_*.deb "/tmp/x-${pkg}"; \
      cp "/tmp/x-${pkg}/DEBIAN/control" "/opt/staging/status/${pkg}"; \
      rm -rf "/tmp/x-${pkg}/DEBIAN"; \
      cp -a "/tmp/x-${pkg}/." /opt/staging/root/; \
    done

# --- Binaires Teleport ------------------------------------------------------
FROM --platform=$BUILDPLATFORM debian:13 AS binaries
ARG TARGETARCH
COPY dist/linux-${TARGETARCH}/ /tmp/dist/
RUN set -eux; \
    archive="$(ls /tmp/dist/teleport-v*-linux-${TARGETARCH}-bin.tar.gz | grep -v centos7 | head -n1)"; \
    tar -xzf "${archive}" -C /tmp; \
    mkdir -p /opt/staging/usr/local/bin /opt/staging/etc/teleport; \
    for bin in teleport tctl tsh tbot fdpass-teleport; do \
      if [ -f "/tmp/teleport/${bin}" ]; then install -m 0755 "/tmp/teleport/${bin}" /opt/staging/usr/local/bin/; fi; \
    done; \
    test -x /opt/staging/usr/local/bin/teleport

# --- Image tbot -------------------------------------------------------------
FROM ${BASE_IMAGE} AS tbot
COPY --from=binaries /opt/staging/usr/local/bin/tbot /opt/staging/usr/local/bin/fdpass-teleport /usr/local/bin/
ENTRYPOINT ["/usr/local/bin/tbot"]
CMD ["start"]

# --- Image teleport (cible par défaut, doit rester la dernière) --------------
FROM ${BASE_IMAGE} AS teleport
COPY --from=binaries /opt/staging /
COPY --from=staging /opt/staging/root /
COPY --from=staging /opt/staging/status /var/lib/dpkg/status.d
ENV TELEPORT_TOOLS_VERSION=off
# Arrêt gracieux, cf. https://goteleport.com/docs/reference/signals/
STOPSIGNAL SIGQUIT
ENTRYPOINT ["/usr/bin/dumb-init", "/usr/local/bin/teleport", "start", "-c", "/etc/teleport/teleport.yaml"]
