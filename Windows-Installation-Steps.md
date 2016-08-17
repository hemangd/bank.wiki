# #Installation - Windows

1. Make sure you have both git(https://git-scm.com/download/win) and go(https://golang.org/dl/) installed.

2. Ensure the Go binaries (found in C:\Go\bin) are in your Path system environment variables. To check click System, Advanced system settings, Environment Variables... and open Path under System variables:

3. An easy way to confirm is to open the command line and type go version: You should see "go version 1.6 windows/amd64"

4. Setup your Go workspace. C:\work\src\github.com\bvnk

5. Create the GOPATH environment variable and reference your Go workspace path. To add, click System, Advanced system     settings, Environment Variables... and click New... under System variables: Set the variable name to GOPATH and value to   your Go workspace path (e.g. C:\work):
You can quickly check to ensure your path has been set by opening the command line and typing `echo %GOPATH%` and check the output: should return "C:\work\"

6. Clone bank source files to C:\work\src\github.com\bnvk
   cd %GOPATH%\src\github.com\bvnk\
   git clone https://github.com/ksred/bank.git

7. Make sure you have all dependencies the project uses
   *  ``go get github.com/go-sql-driver/mysql``
   *  ``go get github.com/satori/go.uuid``
   *  ``go get gopkg.in/redis.v3``
   *  ``go get github.com/gorilla/mux``
   *  ``go get github.com/pzduniak/argon2``
   *  ``go get github.com/paulmach/go.geo``
   *  ``go get github.com/ksred/apns``
   *  ``go get github.com/shopspring/decimal``

8. Go to config.sample.json file and update mysql credentials and change the file name to config.json
9. GO to server.go and update line 38 with your server cert names 
   `(cert, err := tls.LoadX509KeyPair("certs/server.pem", "certs/server.key"))`
10. Go to configuration/configuration.go and change line 28 to absolute path: `var configPath = "\work\src\github.com\bnvk\bank\config.json"`
11. Open httpApi.go and uncomment line 33 and comment line 34. Now it should be `err = http.ListenAndServeTLS(":8443", "certs/server.pem", "certs/server.key", router)`
12. Go to C:\work\src\github.com\bnvk\bank
    `go build`

13. Run the server:    `bank http```
14. You will need to run redis server on windows - follow this https://github.com/ServiceStack/redis-windows
    default redis ip is 127.0.0.1 and port is 6379. If it's a different port, update in config.json

Now you should be able to run api calls. Reference: https://www.getpostman.com/collections/23c9be3db52743d99c3f

API flow goes: accountcreate, authcreate, authlogin
