# helm-chart for cnpg cluster managment

## Backup

Disabled by default (`backup.enabled: false`) — existing releases render unchanged.

Two methods (`backup.method`):

- `plugin` (default, recommended) — [Barman Cloud Plugin](https://cloudnative-pg.io/plugin-barman-cloud/).
  The plugin (and cert-manager) must be installed in the Kubernetes cluster. The chart creates an `ObjectStore`
  and adds `spec.plugins` to the `Cluster`.
- `barmanObjectStore` — in-tree `Cluster.spec.backup` (deprecated since CNPG 1.26).

S3 credentials: either `backup.s3Credentials.existingSecret` (keys `ACCESS_KEY_ID`, `ACCESS_SECRET_KEY`,
optional `ACCESS_REGION`) or an `ExternalSecret` `<cluster>-backup-s3` is created from Vault
(`<global.vaultSecretPath>/<cluster>-backup` by default).

```yaml
backup:
  enabled: true
  destinationPath: s3://backups/postgres
  endpointURL: https://minio.example.com
  scheduledBackups:
    - name: daily
      schedule: "0 0 2 * * *"
```

### Enabling on an existing cluster

- Enabling the plugin injects a sidecar into instance pods, so CNPG performs a rolling restart
  (switchover of the primary). Plan a maintenance window.
- `destinationPath` + `serverName` must be empty: barman refuses to archive WAL into a
  location that already holds WAL of another cluster. Set `backup.serverName` to a new value when reusing a bucket path.
- A switch between `barmanObjectStore` and `plugin` requires a manual migration, see the plugin docs.

## PostgreSQL parameters

`cluster.postgresql` is rendered as `Cluster.spec.postgresql` unchanged; empty by default
(existing releases render unchanged). Parameter values are strings.

```yaml
cluster:
  postgresql:
    parameters:
      max_connections: "300"
```

Parameters that require a restart (`max_connections`, `shared_buffers`, ...) make CNPG
restart the instances one by one, the primary last (switchover). With replicas,
`max_connections` must not be lower than on the primary.

## Image and extensions (v1.4.0)

`cluster.imageName` sets `Cluster.spec.imageName`; empty keeps the operator's default
image. `databases[].extensions` renders `Database.spec.extensions` (CNPG >= 1.26): the
operator creates the extension as superuser, so an application role does not need to be
one for extensions that are not trusted (pgvector). The extension must be in the image:
the CNPG `standard` images include pgvector.

```yaml
cluster:
  imageName: ghcr.io/cloudnative-pg/postgresql:17.12-202611230809-standard-trixie
databases:
  - name: backoffice-rag
    extensions:
      - name: vector          # ensure: present (default), version: optional
```

Both are optional: existing releases render unchanged.

## Monitoring

Disabled by default (`cluster.monitoring.enablePodMonitor: false`).

CloudNativePG includes a built-in Prometheus exporter and can automatically manage a Prometheus Operator `PodMonitor`:

```yaml
cluster:
  monitoring:
    enablePodMonitor: true
    # disableDefaultQueries: false
    # customQueriesConfigMap:
    #   - name: custom-queries-configmap
    #     key: queries
    # customQueriesSecret:
    #   - name: custom-queries-secret
    #     key: queries
```
