# HyperApps Repository

HyperApps is an AMR application source for Youdao X5 (ARMv7 hard-float) devices.

## Repository layout

```
index.json
schema/app-entry.schema.json
apps/<app-id>/<version>.zip
apps/<app-id>/app.json
```

Files ending in `.zip` contain the original AMR package bytes. They are **not ZIP archives** and must not be extracted or recompressed.

## Index distribution

The application index is published as the `index.json` asset of the rolling GitHub Release/tag `APPS-INDEX`.

Clients should:
1. Fetch `index.json` from the `APPS-INDEX` release.
2. Filter entries for the supported platform and architecture.
3. Download the referenced package from this repository.
4. Verify the package size and SHA-256 before installation.
5. Pass the verified AMR file to the device's native AMR installer.

## Adding an application

1. Put the original AMR bytes at `apps/<app-id>/<version>.zip`.
2. Calculate SHA-256 and byte size from those exact bytes.
3. Add or update the app entry in `index.json`.
4. Publish the updated index as the `APPS-INDEX` Release asset.

Do not commit placeholder or fabricated AMR packages.