# Go 1.25 以上を使用
FROM golang:1.25 AS builder

WORKDIR /app

# go.mod のみコピー
COPY go.mod .

RUN go mod download || true

COPY . .

RUN go build -o server main.go

FROM gcr.io/distroless/base
COPY --from=builder /app/server /server
CMD ["/server"]
