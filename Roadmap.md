# aiomoto Research Notes — Moto & aiobotocore

Last updated: 2025-11-28

## Project Goals

- Build `aiomoto`, an in-process adaptor that lets `aiobotocore`/`aioboto3`/`s3fs`
  interact with Moto backends without running `moto_server`.
- Support both sync (`boto3`/`botocore`) and async (`aiobotocore`/`aioboto3`)
  clients in the same Moto state so resources stay consistent.

---
