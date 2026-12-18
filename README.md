# Antirion for TerraMaster TOS 7

Antirion is a fast open-source AI gateway: one Rust binary with a built-in admin console that sits between your apps and model providers (OpenAI, Anthropic and compatible APIs). Manage providers, models, API keys, budgets and routing, and see every request with tokens, latency and cost.

TOS 7 App Center package (Docker, x86_64 and aarch64) of [Antirion](https://github.com/eliasbiondo/antirion), published by Venel.

- Help and privacy policy (config.ini help link): https://v3nel.github.io/tos-antirion/
- Privacy policy: [PRIVACY.md](PRIVACY.md)
- Web interface after install: http://<NAS-IP>:18081/ui/

## Features

- OpenAI- and Anthropic-compatible gateway (/v1 API) in front of your model providers
- Built-in admin console: providers, models, API keys, projects, budgets, routing and fallbacks
- Request log with tokens, latency and cost; playground
- Embedded store: no database to install; secrets sealed with a generated encryption key

## How to use

1. Read the admin token in data/data/bootstrap-token in the app data folder (DockerAppData/antirion) with the TOS file manager.
2. Open the console at http://&lt;NAS-IP&gt;:18081/ui/ and paste it into Admin token. From there you can invite users with their own accounts.
3. Providers → Add provider: choose OpenAI or Anthropic and paste its API key, then Models → Add model and API keys → Create key.
4. Point your apps or SDKs at the data plane http://&lt;NAS-IP&gt;:18080/v1 (OpenAI SDKs) or http://&lt;NAS-IP&gt;:18080 (Anthropic SDKs) with that key. The console shows localhost in its examples: replace it with your NAS address.
5. Email (invitations, password resets) is not configured by default; sign-in with the admin token always works.

## Package details

| Item | Value |
|---|---|
| App ID | antirion |
| Package version | 0.1.1 |
| Image | eliasbiondo/antirion:0.1.1 (Docker Hub) |
| Multi-arch index digest | sha256:d4617950bd053770b93892f733932924f61d56a92acd67012dbeb0d36994db90 |
| x86_64 digest | sha256:08d451d2b13fcb36918b17d0351185e43b46b11f1f68c85c332e8e1594904058 |
| aarch64 digest | sha256:525aa5e84f6436f89c25d1caecfc16e908f6f934bcf6b3d9dcc1b1c53cb3d910 |
| User | 65532:65532 (non-root) |

Ports (NAS → container):

| NAS | Container | Use |
|---|---|---|
| 18081 | 8081 | web interface (http) |
| 18080 | 8080 | data plane: OpenAI/Anthropic-compatible /v1 API for your apps |

Data folders:

| NAS | Container | Content |
|---|---|---|
| `DockerAppData/antirion/data` | `/var/lib/antirion` | embedded store (providers, models, keys, request log), generated bootstrap-token and encryption key |

Archives (dist/):

~~~
8010129f70dd247c77f035617ad20bfdc58b9f682ad10069714d5170c1ed18e3  antirion_x86_64.tar.gz
7489306d53bdb233064e38aa5011010640aff989b07474d6d3c489ae35a3ec80  antirion_aarch64.tar.gz
~~~

## Build and test

~~~sh
make build   # regenerate package/ and dist/ from tos7-spec.json + image-lock.json
make test    # static checks, official TOSAppSelfTestingTool, live Docker smoke test
~~~

No timezone is set: the containers use the NAS timezone. No root, no privileged mode, no host network, no reserved TOS port.

## License

Packaging files: MIT, see [LICENSE](LICENSE). Antirion itself: Apache-2.0, see [NOTICE](NOTICE).
