# Stage 1: Build
FROM golang:1.22-alpine AS build
WORKDIR /src

COPY go.mod .
RUN go mod download

COPY main.go .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/go-api .

# Stage 2: Runtime
FROM alpine:3.22 AS runtime
WORKDIR /app

COPY --from=build /app/go-api .

EXPOSE 9090
CMD ["./go-api"]
