Convert your files to string following this https://github.com/jrichardsz/dataset-sound-collector/wiki/Use-files-as-base64

Then execute

```

docker build -t sound-collector .

export PRIVATE_KEY_ABSOLUTE_CONTENT=GFEb3FUeFhzS0tCYXk4Y0...
export CERTIFICATE_ABSOLUTE_CONTENT=FrQW9xRlhabHF4NWc4Ui...
export GOOGLE_DRIVE_SERVICE_ACCOUNT_FILE_CONTENT=ExxQUNVdFpIdXVRMk5k...

docker run -d -p 8080:80 \
-e PRIVATE_KEY_ABSOLUTE_CONTENT="$PRIVATE_KEY_ABSOLUTE_CONTENT"  \
-e CERTIFICATE_ABSOLUTE_CONTENT="$CERTIFICATE_ABSOLUTE_CONTENT"  \
-e GOOGLE_DRIVE_SERVICE_ACCOUNT_FILE_CONTENT="$GOOGLE_DRIVE_SERVICE_ACCOUNT_FILE_CONTENT"  \
sound-collector

```