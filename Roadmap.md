# aiomoto Roadmap

Last updated: 2026-01-04

## Project Goals

- Build `aiomoto`, an in-process adaptor that lets `aiobotocore`/`aioboto3`/`s3fs`
  interact with Moto backends without running `moto_server`.
- Support both sync (`boto3`/`botocore`) and async (`aiobotocore`/`aioboto3`)
  clients in the same Moto state so resources stay consistent.

## Server mode (incremental)

- ✅ Server-mode lifecycle: spin up a local Moto server, healthcheck, refcounted
  start/stop, and environment preservation.
- ✅ Auto-endpoint injection for boto3/aiobotocore/aioboto3/s3fs with
  `auto_endpoint=force|if_missing|disabled`.
- ✅ Pandas shim for S3 (optional, server mode).
- ⏳ Polars shim for S3 (optional, server mode).
- ⏳ Optional dependency groups and CI matrix for integrations.
- ⏳ Documentation wrap-up and limitations.
