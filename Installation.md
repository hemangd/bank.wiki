__Coming soon:__ There will soon be a public facing instance of this server to build and test against.

This project is built using `Go 1.6`, but may work against older versions.

### Software Dependencies:
- MySQL
- Redis

In order to develop against this project, clone it using `git clone https://github.com/ksred/bank.git`. Make sure you have all dependencies the project uses:

- `go get github.com/go-sql-driver/mysql`
- `go get github.com/satori/go.uuid`
- `go get gopkg.in/redis.v3`
- `go get github.com/gorilla/mux`
- `go get github.com/shopspring/decimal`

You can then `go build`.

## Install certs
Either create your own self-signed certs, or purchase them, and place them in the `certs/` directory. There is a script `generateCerts.sh` to assist with this. These certs must keep the same naming convention:

- `server.key`
- `server.pem`
- `client.key`
- `client.pem`

## Update config path

Edit [line 21](https://github.com/ksred/bank/blob/master/configuration/configuration.go#L21) in `configuration.go`
```
var configPath = "/Your/Absolute/File/Path"
```

## Running the server

Once built, you can run the server:

- Secure: `./bank server`
- Insecure: `./bank serverNoTLS`
- HTTPS REST API: `./bank http`

## Running the client

The program comes with a CLI client. A TLS client can only connect to a TLS server, so the modes must match. The server accepts commands from the CLI separated by new lines. _A detailed explanation will be placed in the wiki._

You can run the client:

- Secure: `./bank client`
- Insecure: `./bank clientNoTLS`