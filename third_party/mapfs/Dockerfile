# Builder to statically build mapfs
ARG GOLANG_IMAGE=golang:1.27
FROM ${GOLANG_IMAGE} AS builder

WORKDIR /app
COPY src/go.mod src/go.sum ./
RUN go mod download

COPY src/. ./
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -o mapfs_binary . && chmod 755 mapfs_binary

# Minimal distroless image carrying only the static /bin/mapfs binary
FROM gcr.io/distroless/static:nonroot

COPY --from=builder /app/mapfs_binary /bin/mapfs
