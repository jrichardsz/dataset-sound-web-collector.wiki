If you don't want to use files, you could use variables.

Just convert the files to base 64 with:

```
cat /foo/private.pem | base64 -w 0
cat /foo/cert.pem | base64 -w 0
cat /foo/service_account.json | base64 -w 0
```

And export them as env variables

```
export PRIVATE_KEY_ABSOLUTE_CONTENT=****
export CERTIFICATE_ABSOLUTE_CONTENT=****
export GOOGLE_DRIVE_SERVICE_ACCOUNT_FILE_CONTENT=****
```