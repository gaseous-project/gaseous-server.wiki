# Configuration File
When Gaseous-Server is started for the first time, it creates a configuration file at ~/.gaseous-server/config.json if it doesn't exist. Some values can be filled in using environment variables (such as in the case of using docker).

### DatabaseConfiguration
| Attribute | Environment Variable | Default Value |
| --------- | -------------------- | ------------- |
| HostName  | dbhost               | localhost     |
| UserName  | dbuser               | gaseous       |
| Password  | dbpass               | gaseous       |
| DatabaseName | dbname            | gaseous       |
| Port      | dbport               | 3306          |

### MetadataConfiguration
| Attribute | Environment Variable | Possible Values | Default Value |
| --------- | -------------------- | --------------- | ------------- |
| DefaultMetadataSource | metadatasource  | IGDB<br>TheGamesDB<br>None            | IGDB          |
| SignatureSource | signaturesource | LocalOnly<br>Hasheous     | LocalOnly     |
| HasheousHost | hasheoushost |     | https://hasheous.org/ |

#### Notes
* DefaultMetadataSource is reserved for future use - currently only IGDB is available
* SignatureSource governs where Gaseous will look for ROM hash signatures (typically from DATs):
  * LocalOnly (default): sets Gaseous to only look in the local database for DATs. You will need to import the DATs yourself (see: https://github.com/gaseous-project/gaseous-server/wiki/Signatures#local-signatures)
  * Hasheous: sets Gaseous to also refer to the Hasheous service when attempting to match a signature (see: https://github.com/gaseous-project/gaseous-server/wiki/Signatures#hasheous, and the Hasheous project: https://github.com/gaseous-project/hasheous)
* HasheousHost: sets the host that Gaseous will use for the Hasheous service (see: https://github.com/gaseous-project/gaseous-server/wiki/Signatures#hasheous)

### IGDBConfiguration
| Attribute | Environment Variable |
| --------- | -------------------- |
| ClientId  | igdbclientid         |
| Secret.   | igdbclientsecret     |
| UseHasheousProxy | igdbusehasheousproxy |

See https://github.com/gaseous-project/gaseous-server/wiki/Metadata#igdb for information on configuring these attributes.

### HttpsConfiguration
| Attribute | Environment Variable | Default Value |
| --------- | -------------------- | ------------- |
| Port | httpsport | 5199 |
| CertificatePath | httpscertificatepath | empty |
| PrivateKeyPath | httpsprivatekeypath | null |
| CertificatePassword | httpscertificatepassword | null |
| ChainPath | httpschainpath | null |
| RedirectHttp | httpsredirecthttp | false |

When `CertificatePath` is empty, Gaseous-Server listens on HTTP only. To enable HTTPS, mount a certificate into the container or server host and set `CertificatePath`.

* A `.pfx` or `.p12` certificate contains the private key and is enabled by setting `CertificatePath` (and, for an encrypted file, `CertificatePassword`). `PrivateKeyPath` is not required.
* A PEM certificate is enabled with both `CertificatePath` for the certificate and `PrivateKeyPath` for the private key. `CertificatePassword` is only needed for an encrypted PEM private key.
* `ChainPath` can point to a separate PEM certificate chain. The chain is optional.
* `RedirectHttp` redirects HTTP requests to the configured HTTPS port when HTTPS is enabled.
* The HTTPS port must be between 1 and 65535 and must not match the HTTP or local communication port.

See [HTTPS Configuration](HTTPS.md) for PEM and PKCS#12 examples.

## Example config.json
```json
{
  "DatabaseConfiguration": {
    "HostName": "localhost",
    "UserName": "gaseous",
    "Password": "gaseous",
    "DatabaseName": "gaseous",
    "Port": 3306
  },
  "MetadataConfiguration": {
    "MetadataSource": "IGDB",
    "SignatureSource": "LocalOnly",
    "MaxLibraryScanWorkers": 4,
    "HasheousHost": "https://hasheous.org/"
  },
  "IGDBConfiguration": {
    "ClientId": "<clientid>",
    "Secret": "<secret>"
  },
  "HttpsConfiguration": {
    "Port": 5199,
    "CertificatePath": "/certs/certificate.pem",
    "PrivateKeyPath": "/certs/private-key.pem",
    "CertificatePassword": "",
    "ChainPath": "/certs/chain.pem",
    "RedirectHttp": true
  },
  "LoggingConfiguration": {
    "DebugLogging": false,
    "LogRetention": 7,
    "AlwaysLogToDisk": false
  }
}

```