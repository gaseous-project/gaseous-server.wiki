# Requirements
* MariaDB 11.1.2 (preferred) or MySQL Server 8+
  * These are the database versions Gaseous has been tested and developed against. Your mileage may vary with earlier versions.
  * MariaDB is the preferred database server, while MySQL will continue to be supported for existing users.
  * Note that due to the earlier database schema using MySQL specific features, moving to MariaDB from MySQL will require rebuilding your database from scratch. The "Library Scan" background task can be used to re-import all titles.
* FFMpeg
  * FFMpeg is used to process some video and GIF's into more space efficient codecs

# Optional Requirements
* Internet Game Database API Key. See: https://github.com/gaseous-project/gaseous-server/wiki/Metadata#igdb

# Discord Server
https://discord.gg/Nhu7wpT3k4

# Build and Release
* [Build behaviour and Docker CI refresh policy](Build-Behaviour.md)

# Configuration
* [HTTPS configuration](HTTPS.md)