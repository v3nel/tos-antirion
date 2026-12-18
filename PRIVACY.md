# Privacy policy — Antirion for TerraMaster TOS 7

Last updated: 2026-12-17. This policy covers the TOS 7 package of Antirion published by Venel (https://github.com/v3nel/tos-antirion). The package runs the upstream application (https://github.com/eliasbiondo/antirion) on your own NAS.

## 1. Who is responsible

The package is self-hosted. You, the owner of the NAS, are the only controller of the data the application stores. The package author (Venel) does not run any server for this app and receives no data from your installation: no telemetry, no analytics and no crash reports are added by the package.

## 2. What is stored, and where

All data stays on your NAS, under the application data folder:

- Provider API keys (encrypted with the generated key), models, gateway API keys (hashed), users, budgets and the request log (metadata such as model, key, tokens, latency, cost, and request details shown in the console).
- DockerAppData/antirion/data (mounted at /var/lib/antirion): embedded store (providers, models, keys, request log), generated bootstrap-token and encryption key

## 3. Retention period

Data is kept on your NAS until you delete it in the application or remove the application data folder. Container logs are rotated automatically (3 files of 10 MB). Uninstalling the app keeps this folder unless you choose to delete the application data in the App Center; when you do, it is removed.

## 4. Your rights (access, correction, export, deletion)

Because the data is on your own device, you can exercise every right directly: read, copy or export the files in the application data folder with the TOS file manager, correct or delete records in the application itself, and erase everything by uninstalling the app with "delete data" (or by deleting the folder). If other people use your instance, you are responsible for answering their requests (GDPR articles 15 to 21 where they apply).

## 5. Security measures

- The containers run as a non-root user (UID:GID 65532:65532), with all Linux capabilities dropped and no-new-privileges set.
- No privileged mode, no host network, no Docker socket and no reserved TOS system port are used.
- The image is pulled from Docker Hub and pinned by digest (eliasbiondo/antirion:0.1.1).
- Admin access needs the generated bootstrap token or a user account; provider secrets are sealed with a generated 256-bit encryption key stored in the data folder.
- The image is distroless (no shell) and runs as UID 65532.
- Keep the NAS and this app updated, use strong passwords, and do not expose the port to the Internet without a reverse proxy with HTTPS.

## 6. Sharing with third parties

The package itself shares nothing. Network connections made by the application:

- Antirion forwards the requests your apps send to the model providers you configure (for example OpenAI or Anthropic); those providers receive the prompts and return completions under their own privacy policies.
- When you test a provider, it asks the provider for its model list.
- It periodically downloads the public model catalog and prices from models.dev (https://models.dev/api.json); no data about you or your requests is sent.
- Nothing is sent to the package author or to any analytics service.

## 7. Deletion channel and contact

- To delete all data: App Center → Antirion → Uninstall → choose to delete the application data, or delete the folder DockerAppData/antirion in the file manager.
- Questions about this package or this policy: open an issue at https://github.com/v3nel/tos-antirion/issues (no account data is needed; do not post personal data).
- Questions about the application itself: https://github.com/eliasbiondo/antirion/issues

## Résumé en français

Toutes les données restent sur votre NAS, dans le dossier DockerAppData/antirion. L'auteur du paquet ne reçoit aucune donnée (pas de télémétrie). Conservation : jusqu'à ce que vous les supprimiez. Vos droits (accès, rectification, export, suppression) s'exercent directement sur le NAS. Suppression : désinstaller l'app en choisissant de supprimer les données, ou supprimer le dossier. Contact : https://github.com/v3nel/tos-antirion/issues
