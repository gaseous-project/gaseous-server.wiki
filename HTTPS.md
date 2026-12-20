# HTTPS Configuration

Gaseous-Server can terminate HTTPS directly with a `.pfx`/`.p12` certificate or a PEM certificate and private key. If no certificate path is configured, the server starts over HTTP only.

## JSON configuration

Add an `HttpsConfiguration` section to `~/.gaseous-server/config.json`:

```json
{
  "HttpsConfiguration": {
    "Port": 5199,
    "CertificatePath": "/certs/certificate.pem",
    "PrivateKeyPath": "/certs/private-key.pem",
    "CertificatePassword": "",
    "ChainPath": "/certs/chain.pem",
    "RedirectHttp": true
  }
}
```

Certificate requirements:

| Certificate format | Required settings |
| ------------------ | ----------------- |
| PKCS#12 (`.pfx` or `.p12`) | `CertificatePath`; `CertificatePassword` if the file is encrypted |
| PEM | `CertificatePath` and `PrivateKeyPath`; `CertificatePassword` if the private key is encrypted |

`ChainPath` is optional and can identify a separate PEM certificate chain.

`Port` defaults to `5199`. It must be valid and must differ from the HTTP port (default `5198`) and local communication port (default `5197`). Set `RedirectHttp` to `true` to enable HTTP-to-HTTPS redirection.

## Docker Compose

Mount the certificate directory read-only and configure the certificate paths through environment variables:

```yaml
services:
  gaseous-server:
    ports:
      - "5198:5198"
      - "5199:5199"
    volumes:
      - gs:/home/gaseous/.gaseous-server
      - ./certs:/certs:ro
    environment:
      - httpsport=5199
      - httpscertificatepath=/certs/certificate.pem
      - httpsprivatekeypath=/certs/private-key.pem
      - httpscertificatepassword=
      - httpschainpath=/certs/chain.pem
      - httpsredirecthttp=true
```

For a PKCS#12 certificate, do not set `httpsprivatekeypath`:

```yaml
    environment:
      - httpsport=5199
      - httpscertificatepath=/certs/certificate.pfx
      - httpscertificatepassword=change-me
      - httpsredirecthttp=true
```

The corresponding environment variable names are:

| JSON property | Docker environment variable |
| ------------- | --------------------------- |
| `Port` | `httpsport` |
| `CertificatePath` | `httpscertificatepath` |
| `PrivateKeyPath` | `httpsprivatekeypath` |
| `CertificatePassword` | `httpscertificatepassword` |
| `ChainPath` | `httpschainpath` |
| `RedirectHttp` | `httpsredirecthttp` |

Restart the container after changing the certificate or HTTPS settings. Keep certificate private keys and certificate passwords restricted to the server and mounting users; do not commit them to the repository.

## Source deployment

For a source deployment, place the certificate files on the server and use absolute or application-readable paths in `config.json`:

```json
"HttpsConfiguration": {
  "Port": 5199,
  "CertificatePath": "/etc/gaseous/certificate.pem",
  "PrivateKeyPath": "/etc/gaseous/private-key.pem",
  "RedirectHttp": true
}
```

Ensure the process user can read the certificate and private key. Open the HTTPS port in the host firewall and publish it through any reverse proxy or load balancer that fronts Gaseous-Server.
