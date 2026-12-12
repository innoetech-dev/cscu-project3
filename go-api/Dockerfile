FROM --platform=arm64 golang:1.22-alpine AS build
WORKDIR /src
COPY go.mod ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o go-api

FROM --platform=arm64 scratch AS final
WORKDIR /app
COPY --from=build /src/go-api .
EXPOSE 9090
ENTRYPOINT ["./go-api"]

