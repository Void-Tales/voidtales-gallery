# gallery-api: likes and comments, served by Traefik under gallery.voidtales.win/api/.
# No npm install - the service only uses Node built-ins.
# No digest: the weekly build then picks up the security updates of node:24-alpine.
FROM node:24-alpine
WORKDIR /app
COPY server.js schema.sql ./
# /data holds gallery.db and the nightly VACUUM INTO copy under backup/.
RUN mkdir -p /data && chown node:node /data
# npm, corepack and yarn are never used here and brought 22 of 25 open Trivy findings.
RUN rm -rf /usr/local/lib/node_modules /opt/yarn-*
USER node
VOLUME /data
ENV NODE_ENV=production PORT=3000 NODE_NO_WARNINGS=1
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://127.0.0.1:3000/api/health >/dev/null || exit 1
CMD ["node", "server.js"]
