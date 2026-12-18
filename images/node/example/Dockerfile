# syntax=docker/dockerfile:1
# Based on https://docs.docker.com/language/nodejs/build-images/

ARG BUILDER=cgr.dev/chainguard/node:latest-dev
ARG BASE=cgr.dev/chainguard/node:latest@sha256:0bcd60beb93f4427c29cf3a669743caf58490e98ded4380c33c09f092734a6ab

FROM ${BUILDER} AS builder
WORKDIR /build-stage
COPY package*.json ./
ENV NODE_ENV=production

# Make sure the alternative package managers got installed in the -dev image
RUN corepack --version && \
    pnpm --version && \
    yarn --version

RUN npm ci --omit=dev
# Copy the files you need
COPY . ./
# npm run build or whatever you need to do to build your app

FROM ${BASE}
COPY --from=builder /build-stage/ .
ENTRYPOINT [""]
CMD ["dumb-init", "node", "server.js"]
