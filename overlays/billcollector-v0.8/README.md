# BillCollector v0.8 recipe overlay

These three recipes target the official v0.8 image at revision
`a1c9d0c3cff45cc5cd88319d64c1a0600dec5022`. They preserve the service names,
the `data-bc-invoice-key` attribute and the collected key values. Free opens
all invoice years before it reads the billing months. Fulli reads the billing
months after it loads all pages. CC Genevois reads the invoice numbers and
binds the keys again when the page replaces the download controls.

The official engine reads this directory through `BC_RECIPE_EXTRA_DIR`.
It supplies its own schema. The fork catalog exporter still reads
`playwright/`. To roll back this overlay revision, revert its merge commit.

Mint Énergie requires an engine action that derives the invoice key, sets
the native form filters for each invoice and collects the ZIP. Keep Mint on
its currently qualified engine until the official engine supports this flow.
See [the Mint upstream issue](https://github.com/s-t-e-f-a-n/billcollector-recipes/issues/2).

## Synthetic verification

Run this command from the repository root with the image already available.
The container has no network access. The probe checks the official schema,
the persisted invoice keys and zero download clicks on the second run.

```sh
image=ghcr.io/s-t-e-f-a-n/billcollector@sha256:7bcf86a29695e8c68cebb8f93ae1db4a83ea0dd57cb1c10cc9525f5ab616a989
docker run --rm --pull=never --network none --log-driver none --shm-size=256m \
  --mount "type=bind,src=$PWD/tests,dst=/proof/tests,readonly" \
  --mount "type=bind,src=$PWD/overlays/billcollector-v0.8,dst=/proof/overlays/billcollector-v0.8,readonly" \
  --entrypoint python3 "$image" /proof/tests/unattended_engine_probe.py / --upstream-v08 --fulli-homepage
```
