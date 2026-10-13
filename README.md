# docker-volume-demo

A tiny Python CLI that asks for a name and saves it to `user_info.txt` — a minimal
example used to show why containerized apps need persistent storage.

## What it does

Run the script and:

1. It prompts for a name.
2. If you enter one, it appends the name to `user_info.txt`.
3. It then asks whether you want to see all saved names; if you say `y`, it prints
   the file contents.

There is no database, no config file, and no Docker setup in this repo itself. The
point of the example is the file it writes: `user_info.txt`. In a container, that
file disappears with the container unless you persist it with a volume.

## Quick run

```bash
python main.py
```

You can also just read the current file directly:

```bash
cat user_info.txt
```

## Why volumes matter here

A Docker container's filesystem is ephemeral by default. If you run this script in a
container, add a few names, and then remove the container, `user_info.txt` is gone
with it.

A Docker volume keeps that data alive outside the container:

- **Named volume:** Docker manages the storage location. Useful if you want the data
  to survive container recreate/removal without tying it to a specific host path.
- **Bind mount:** Maps a host directory into the container at the file's path. Useful
  if you want to inspect or back up the file directly on the host.

In both cases, the container still sees the file at the same path; the difference is
where the data actually lives and who manages it.

## Docker examples

These are illustrative. The repo does not include a Dockerfile or compose file.

**Named volume**

```bash
docker run --rm -it \
  -v docker-volume-demo-data:/data \
  -w /data \
  python:3-slim \
  python main.py
```

If `user_info.txt` is written under `/data`, the named volume `docker-volume-demo-data`
keeps it around for the next container that mounts the same volume.

**Bind mount**

```bash
docker run --rm -it \
  -v "$(pwd):/data" \
  -w /data \
  python:3-slim \
  python main.py
```

Here the current host directory is mounted at `/data`, so `user_info.txt` ends up on
your host and survives container removal.

## Files

- `main.py` — the demo script.
- `user_info.txt` — generated output; not committed to Git.
- `.gitignore` — ignores Python cache, virtual environments, and `user_info.txt`.

## License

MIT.