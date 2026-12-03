# SPM (Same Pc Messager)

## Local development with Docker

Open a shell in the Rust development environment:

```sh
docker compose -f docker/compose.yaml run --rm dev
```

The project is mounted at `/workspace`, and build artifacts are stored in a
Docker volume.

## Tests with Docker

Build and run the CI image:

```sh
docker build --file docker/Dockerfile.ci --tag spm-ci .
docker run --rm spm-ci
```

The image runs `cargo test --locked --workspace --all-targets`. The `CI`
workflow also builds and runs this image on pushes and pull requests.
