# aiomoto Wiki

## Quick links

- [Roadmap](./Roadmap.md)

## Server mode (Moto server)

aiomoto now supports an opt-in server mode that spins up a local Moto server and
optionally auto-injects endpoints for boto3/aiobotocore/aioboto3/s3fs.

- Enable with `mock_aws(server_mode=True)`.
- Control endpoint injection with `auto_endpoint=force|if_missing|disabled`.
- Server mode requires `moto[server]` (flask + flask-cors).
- When pandas + fsspec + s3fs are installed, server mode patches pandas S3 I/O to
  route `s3://` requests to the Moto server automatically.
- Moto proxy mode remains unsupported.
