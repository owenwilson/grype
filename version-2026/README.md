# version 2026

## build 

- build with docker

```sh
docker build -t custom-grype:latest .
```

- build with podman

```sh
podman build -t grype-scan:latest .
```

## scan example

- docker

```sh
docker run --name grype-scan --rm -v /home/user/folder:/home -it custom-grpe:latest
```

- podman

```sh
podman run --rm --name grype-scan -v /home/user/folder:/home -it grype-scan:latest
```

```sh
grype folder
```
