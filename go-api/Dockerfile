FROM golang:1.22-alpine AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /go-api .

FROM alpine:3.20
COPY --from=build /go-api /go-api
EXPOSE 9090
ENTRYPOINT ["/go-api"]
