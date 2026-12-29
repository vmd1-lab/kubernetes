# Redis Master-Replica HA Cluster (redis-operator)

This directory manages the High Availability (HA) Redis Cluster using [OT-CONTAINER-KIT/redis-operator](https://github.com/OT-CONTAINER-KIT/redis-operator).

## Overview

- **Redis Operator**: Installed via Helm chart `ot-helm/redis-operator` into namespace `redis-operator`.
- **Master/Replica Replication**: Defined via `RedisReplication` CR (`kind: RedisReplication`, `apiVersion: redis.redis.opstreelabs.in/v1beta2`).
- **Sentinel Monitoring**: Managed via `RedisSentinel` CR (`kind: RedisSentinel`, `apiVersion: redis.redis.opstreelabs.in/v1beta2`).
- **No LAN exposure**: Redis has no password, so there is no `LoadBalancer` (`redis-master-lb` on `XXX.XXX.XXX.XXX` was removed 2026-12-16). Clients are in-cluster and use `redis-master.redis.svc.cluster.local`. The `redis-haproxy` Deployment that fronted the LoadBalancer is still there, with no Service.
- **Metrics**: `redisExporter` sidecars enabled on `RedisReplication` and `RedisSentinel` CRs scraping metrics per pod for Prometheus.

## File Manifest

| File | Purpose |
| ---- | ------- |
| [operator.yaml](operator.yaml) | Declares the K3s HelmChart for `redis-operator` v0.27.0 in `redis-operator` namespace with rightsized resources. |
| [manifest.yaml](manifest.yaml) | Defines `RedisReplication` (with exporter sidecar), `RedisSentinel` (with exporter sidecar), and HAProxy LoadBalancer Service/Deployment. |
