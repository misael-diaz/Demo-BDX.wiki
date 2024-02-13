The following command was used to generate a ECDSA key that GitHub won't refuse in the HPC cluster. This was necessary because the SSH client is old (`OpenSSH_5.3p1, OpenSSL 1.0.1e-fips 11 Feb 2013`):

```
ssh-keygen -t ecdsa -b 521
```

After this we can clone whatever repository we want from GitHub