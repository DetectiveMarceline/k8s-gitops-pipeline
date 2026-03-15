# Multi-stage build for a Go application
# Stage 1: Build
FROM golang:1.22-alpine AS builder

ARG BUILD_NUMBER=0
ARG GIT_COMMIT=unknown

WORKDIR /app

# Cache dependencies
COPY go.mod go.sum ./
RUN go mod download

# Build the binary
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build \
    -ldflags="-s -w -X main.Version=${BUILD_NUMBER} -X main.Commit=${GIT_COMMIT}" \
    -o /app/server ./cmd/server

# Stage 2: Runtime (minimal image)
FROM alpine:3.19

RUN apk --no-cache add ca-certificates tzdata && \
    addgroup -S appgroup && \
    adduser -S appuser -G appgroup

COPY --from=builder /app/server /usr/local/bin/server

USER appuser
EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s \
    CMD wget -qO- http://localhost:8080/health || exit 1

ENTRYPOINT ["server"]
