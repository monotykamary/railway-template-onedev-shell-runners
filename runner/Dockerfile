FROM docker.io/1dev/agent@sha256:a21342ab2be92f588002c7bda8b4c88b912a58f7ce43e4ae93f5b4284f253082

USER root
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
      build-essential ca-certificates curl git git-lfs libpq-dev libsqlite3-dev \
      libvips-dev nodejs npm postgresql-client python3 python3-pip ruby-full sqlite3 \
    && npm install --global yarn@1.22.22 \
    && rm -rf /var/lib/apt/lists/*

COPY entrypoint.sh /usr/local/bin/railway-onedev-agent
RUN chmod 0555 /usr/local/bin/railway-onedev-agent
ENTRYPOINT ["/usr/local/bin/railway-onedev-agent"]
