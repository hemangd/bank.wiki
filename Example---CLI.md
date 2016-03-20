The following illustrates an example flow for using the server through the CLI client.

### Create account
```
0~acmt~1~Kyle~Redelinghuys~19700101~197001011234098~55512340987~~email@domain.com~Physical Address 1~~~1000
```

This call responds with the `user_id`:
```
1~52d27bde-9418-4a5d-8528-3fb32e1a5d69
```

###Create account login
```
0~appauth~3~52d27bde-9418-4a5d-8528-3fb32e1a5d69~TestPassword
```

###Log into account
```
0~appauth~2~52d27bde-9418-4a5d-8528-3fb32e1a5d69~TestPassword
```

This responds with a token:
```
1~cb485f9d-0a24-4385-a358-61ea0d44fdea
```

This token is valid for 60 minutes by default.

###Make a payment, here the payment amount is 20
```
cb485f9d-0a24-4385-a358-61ea0d44fdea~pain~1~52d27bde-9418-4a5d-8528-3fb32e1a5d69@~137232cc-142e-474c-aaaa-43393f9b7c4c@~20
```
