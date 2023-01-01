## Config

Setting database name, username and password:
- Update DockerFile `db-docker-compose.yaml`
- Update the default connection string in WebUI `AppSettings.json`
- Update the default connection string in Integration Test `AppSettings.json`

## Local Initial Run:

Navigate to the directory root folder and execute:
`docker compose -f .\db-docker-compose.yml up`

## Implementation

The system creates a Postgres database for storage.