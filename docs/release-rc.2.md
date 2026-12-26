# v1.0.0-rc.2 release notes

This candidate adds optional retention controls to `InMemoryPiiVaultStorage`.
Existing configurations keep their behavior. Node 22 or newer and a compatible
Genkit 1.x installation (`^1.42.0`) are required. Genkit remains a peer dependency.

## Upgrading from rc.1

No configuration change is required. To limit local storage, set
`pii.vault.storage` to a shared instance of
`new InMemoryPiiVaultStorage({ ttlSeconds: 3600, maxEntries: 10000 })`.
Choose limits for your workload. The example counts scope/token pairs across
the instance. It does not cap bytes. A write refreshes only the written pair.
Expired entries are removed on the next vault operation. Set the TTL long
enough for restoration across turns, since expired tokens can remain masked.

At capacity the vault rejects new pairs and preserves existing mappings.
The guard reports `VAULT_UNAVAILABLE`. Earlier writes can remain in place.
Avoid automatically retrying tools with side effects.

Redis and its fallback mirror are unchanged. See the [rc.1 migration notes](./release-rc.1.md)
for Redis TTL adapter requirements, configuration validation and failure handling.

## Local validation

The full suite and packed consumer passed on Node 22.22.1 and 24.22.2,
each with Genkit 1.42.0 and 1.45.0. Redis 8.10.2 passed live recovery and
expiry checks. The independent app passed all seven checks with Genkit 1.45.0.
The runtime audit reported zero findings. The full audit reported 59 moderate
and six high findings classified as Genkit-only under the existing policy.

The independent consumer and public npm dry run with tag `rc` used archives
with matching integrity. Verify this digest before publication.

```text
sha512-WAvXhzsR79dsAd1iIDup89ArGNG5pv+h2sMKBsEvgNzmoa8zV9JYL9ti1w9S3ECCbWN57SxwcXtB5HVxVtKV7A==
```

## Limits of the evidence

The [rc.1 benchmark](./benchmarks.md) recorded RSS growth with Redis fallback
disabled. These local storage controls do not resolve that observation.
The memory exception applied only to the measured rc.1 run. Sustained memory
stability and the representative 24-hour workload remain open for
[stable v1](./stable-readiness.md).
