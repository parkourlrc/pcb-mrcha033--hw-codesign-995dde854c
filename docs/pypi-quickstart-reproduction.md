# PyPI quickstart clean-platform reproduction

The public `hw-codesign[mcp]==0.1.4` quickstart passes in a disposable Linux
container. This run installed only the published PyPI distribution: the
container had no repository checkout or host directory mounted into it.

## Environment

| Field | Observed value |
|---|---|
| Run date | 2026-07-29 |
| Operating system | Debian GNU/Linux 13.6 (trixie) |
| Architecture | x86-64 (`x86_64`; Docker `amd64`) |
| Python | CPython 3.11.15 |
| pip | 24.0 |
| Container image | `python:3.11-slim` |
| Image digest | `sha256:db3ff2e1800a8581e2c48a27c3995339d47bdf046da21c7627accd3d51053a93` |
| Package source | PyPI |
| Package | `hw-codesign[mcp]==0.1.4` |

## Reproduction command

From a machine with Docker installed:

```bash
docker run --rm --pull=always python:3.11-slim sh -euxc '
cat /etc/os-release
uname -m
python --version
python -m pip --version
python -m pip install "hw-codesign[mcp]==0.1.4"
mkdir /tmp/my-hardware-workspace
cd /tmp/my-hardware-workspace
hw --root . create-project my_usb_board --template rp2040_usb_device
hw --root . validate-spec my_usb_board
'
```

The image was pulled immediately before the run. The digest above records the
exact image that the tag resolved to for this reproduction.

## Result

The install completed with `Successfully installed ... hw-codesign-0.1.4`.
The environment probes and two quickstart commands then returned:

```text
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
VERSION_ID="13"
DEBIAN_VERSION_FULL=13.6
x86_64
Python 3.11.15
pip 24.0 from /usr/local/lib/python3.11/site-packages/pip (python 3.11)

+ hw --root . create-project my_usb_board --template rp2040_usb_device
{
  "project_path": "/tmp/my-hardware-workspace/projects/my_usb_board",
  "status": "generated",
  "template": "rp2040_usb_device"
}
+ hw --root . validate-spec my_usb_board
{
  "artifacts": [],
  "backend": {},
  "failures": [],
  "gate": "spec_schema",
  "metrics": {
    "errors": 0,
    "warnings": 0
  },
  "status": "pass"
}
```

No Linux-specific installation or packaging friction was observed.

This result verifies installation, bundled template and schema discovery, and
typed-project activation. It does not generate a full hardware candidate or
qualify any design for fabrication.
