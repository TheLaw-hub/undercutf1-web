FROM justaman62/undercutf1:latest

# Packages nécessaires pour le terminal web
RUN apt-get update && \
    apt-get install -y --no-install-recommends ttyd bash ca-certificates curl && \
    rm -rf /var/lib/apt/lists/*

# Dossier de données partagé
VOLUME ["/data"]

# Variables UndercutF1 (API/Swagger actifs + chemins)
ENV UNDERCUTF1_APIENABLED=true \
    UNDERCUTF1__APIENABLED=true \
    UNDERCUTF1__SWAGGERENABLED=true \
    UNDERCUTF1_DATADIRECTORY=/data \
    UNDERCUTF1_LOGDIRECTORY=/data/logs

# Lancer ttyd (terminal web) qui exécute UndercutF1
# - Auth basique via TTYD_USER / TTYD_PASS (env du compose)
CMD ["sh","-lc","ttyd -p 7681 -c ${TTYD_USER:-TheLaw}:${TTYD_PASS:-motdepasseFort} /bin/bash -lc 'undercutf1'"]
