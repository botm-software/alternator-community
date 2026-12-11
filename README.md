# alternator community

**alternator** is a Sparkplug B edge node simulator. It stands in for the
edge nodes and devices on a plant floor, so you can build and test SCADA,
MES and other Sparkplug host applications without the real equipment.

This repository is where alternator's users report bugs, request features
and ask questions. It also publishes the documentation. alternator's
source code isn't public.

## Documentation

**https://botm-software.github.io/alternator-community/**

The same documentation is built into alternator: choose **Help** in the
web UI, or open `/help` on the server.

## Get alternator

```bash
docker run -p 8000:8000 ghcr.io/botm-software/alternator:<version>
```

Then open http://localhost:8000. See the
[quickstart](https://botm-software.github.io/alternator-community/getting-started/quickstart/)
for connecting a broker and creating your first node.

| What | Where |
|---|---|
| Web UI and backend in one image | `ghcr.io/botm-software/alternator` |
| Backend and web UI as separate images | `ghcr.io/botm-software/alternator-backend`, `ghcr.io/botm-software/alternator-web` |
| Helm chart | `oci://ghcr.io/botm-software/charts/alternator` |
| Python package for scripts | [`alternator-script`](https://pypi.org/project/alternator-script/) on PyPI |

## Getting help

- **Found a bug?** [Report it](https://github.com/botm-software/alternator-community/issues/new?template=bug.yml).
- **Want something alternator doesn't do?** [Request a feature](https://github.com/botm-software/alternator-community/issues/new?template=feature.yml).
- **Something wrong or missing in the docs?** [Tell us](https://github.com/botm-software/alternator-community/issues/new?template=docs.yml).
- **Have a question, or an idea to talk through?** Start a [discussion](https://github.com/botm-software/alternator-community/discussions).
- **Found a security problem?** Please don't open an issue: see [SECURITY.md](SECURITY.md).

Search the existing issues first: if yours is there, add a 👍 or a comment
with anything new. When a fix or feature ships, its issue is closed with the
release it's in.
