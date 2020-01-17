## Command

dolt creds check - Check authenticating with a credential keypair against a doltremoteapi.

## Synopsis

```sh
dolt creds check [--endpoint doltremoteapi.dolthub.com:443] [--creds <eak95022q3vskvumn2fcrpibdnheq1dtr8t...>]
```

## Description

Tests calling a doltremoteapi with dolt credentials and reports the authentication result.

## Options

--endpoint
API endpoint, otherwise taken from config.

--creds
Public Key ID or Public Key for credentials, otherwise taken from config.

