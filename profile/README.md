<p align="center"><img src="https://raw.githubusercontent.com/go-wasmcontainers/brand/main/social/go-wasmcontainers.png" alt="go-wasmcontainers" width="720"></p>

# go-wasmcontainers

🌐 **[Website](https://go-wasmcontainers.github.io)** · 📚 **[Documentation](https://go-wasmcontainers.github.io/docs/)**

**A container engine whose containers are WASI modules, with an API compatible with a subset of the Docker Engine API, in pure Go (CGO=0), with an in-browser playground for cloud and container training labs.**

A container here is a `wasip1/wasm` module: the image is an OCI image with
`os=wasip1` and `arch=wasm`, and the engine runs it with
[wazero](https://wazero.io) instead of a Linux kernel. The engine is the
`wctrd` daemon and its command line is `wctr`; `wctrd` listens on
`/var/run/wctr.sock` by default (`-H` changes that, and `WCTR_HOST` points
`wctr`, not the daemon, at it) and serves a subset of the
Docker Engine API, which other API clients can use. The same engine runs inside
a browser tab, which makes a lab a web page rather than a virtual machine to
provision: **[try it in your browser](https://go-wasmcontainers.github.io/playground/)**.

## Status

The engine is released ([releases](https://github.com/go-wasmcontainers/engine/releases))
and the playground is live ([releases](https://github.com/go-wasmcontainers/playground/releases)).

`wctr` has `pull`, `images`, `run` (with `-i`/`-t`, `-p` published ports,
`--restart` policies and `--health-*` checks), `attach`, `port`, `ps`, `logs`,
`exec`, `rm`, `rmi`, `inspect`, `kill`, `start`, `stop`, `restart`, `diff`,
`events`, `stats`, `volume`, `network`, `commit`, `tag`, `system df`,
`system prune`, `completion` and, built in, `build` and `compose`. The engine
has networking (sockets, DNS by container name, networks with aliases, several
networks per container, a class network through the relay) and the WASIX
process subset behind `sh`, pipelines and shell-form `RUN`.

`wctr` is a module of its own, so install it and the daemon with two `go
install` commands (Go 1.27.4 or later), with `$(go env GOPATH)/bin` on your
`PATH`, then start the daemon. The default socket, in `/var/run`, fails with
"permission denied" for an ordinary user (on macOS too), so pass `-H` a path
you can write:

```sh
go install github.com/go-wasmcontainers/engine/cmd/wctr@latest
go install github.com/go-wasmcontainers/engine/cmd/wctrd@latest
export WCTR_HOST=unix://$HOME/wctr.sock
wctrd -H "$WCTR_HOST" &
```

Once it prints `listening on`, run a container:

```sh
wctr run --rm ghcr.io/go-wasmcontainers/shell:latest sh -c 'echo hello | cat'
```

Upgrading from v0.53.3 or earlier? Stop the running `wctrd` first and wait
until it has exited: see [One `wctrd` per data root](https://go-wasmcontainers.github.io/docs/latest/commands/#one-wctrd-per-data-root).
More in [Getting started](https://go-wasmcontainers.github.io/docs/latest/getting-started/).

The playground runs a dashboard and `wctr` in a tab with no server, with
networking, Join class, wasi-nn, GPU surfaces, WASIX and a shell image. It
works offline and keeps its images and containers across reloads.

What is planned and not shipped is on the
[roadmap](https://go-wasmcontainers.github.io/docs/latest/roadmap/).

## Repositories

| Repo | What it is |
|------|------------|
| [**engine**](https://github.com/go-wasmcontainers/engine) | the `wctrd` daemon and `wctr` command: a container engine for WASI (wasip1) workloads, pure Go |
| [**playground**](https://github.com/go-wasmcontainers/playground) | in-browser container playground: the dashboard and a `wctr` terminal running WASI containers, [live](https://go-wasmcontainers.github.io/playground/) |
| [**relay**](https://github.com/go-wasmcontainers/relay) | the classroom relay and firewall (`wctr-relay`), security groups modelled on OpenStack Neutron |
| [**build**](https://github.com/go-wasmcontainers/build) | `wctr build`: images from a Containerfile, with shell-form `RUN`; built into `wctr` |
| [**compose**](https://github.com/go-wasmcontainers/compose) | `wctr compose`: multi-container applications from Compose files in YAML, JSON or HCL2, with service-name networking, published ports, restart policies and health checks; built into `wctr` |
| [**shell**](https://github.com/go-wasmcontainers/shell) | a POSIX shell for WASI containers and its base image with the coreutils |
| [**gpu**](https://github.com/go-wasmcontainers/gpu) | wasi-nn on the CPU and on WebGPU; wasi:webgpu compute and rendering to surfaces, in the browser |
| [**llm**](https://github.com/go-wasmcontainers/llm) | a small-LLM inference library in Go for WASI containers |
| [**dashboard**](https://github.com/go-wasmcontainers/dashboard) | a graphical dashboard for the engine (containers, images, volumes, networks and a `wctr` terminal), built with go-widgets, in the browser; [live demo](https://go-wasmcontainers.github.io/dashboard/) |
| [**docs**](https://github.com/go-wasmcontainers/docs) | the documentation site (Hugo + Hextra), served at [/docs/](https://go-wasmcontainers.github.io/docs/) |
| [**go-wasmcontainers.github.io**](https://github.com/go-wasmcontainers/go-wasmcontainers.github.io) | the landing page (Hugo) |
| [**brand**](https://github.com/go-wasmcontainers/brand) | logo, icons and social images |

go-wasmcontainers belongs to the systems family of the go-* ecosystem, with
[go-filesystems](https://github.com/go-filesystems),
[go-volumes](https://github.com/go-volumes) and
[go-virtio](https://github.com/go-virtio).
