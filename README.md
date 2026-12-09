# changedetection.io for LazyCat MicroServer

Automated LazyCat LPK v2 packaging for [changedetection.io](https://github.com/dgtlmoon/changedetection.io) (`ghcr.io/dgtlmoon/changedetection.io`).

- **Package ID**: `community.lazycat.app.changedetection`
- **Authentication**: Uses LazyCat deploy params (`lzc-deploy-params.yml`) + `stable_secret` at deployment time — no hardcoded credentials or personal domains in this repository.
- **Automation**: Daily scheduled check via [`ca-x/lazycat-github-action@v1`](https://github.com/ca-x/lazycat-github-action)
