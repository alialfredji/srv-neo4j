# srv-neo4j

Docker Compose setup to run Neo4j on a remote Ubuntu server, with its data on a separate disk.

- For anyone running their own Neo4j on a cloud VM (written for AWS EC2 with an EBS volume).
- Uses Docker Compose, Make and [humble-cli](https://github.com/marcopeg/humble-cli) (a Docker Compose wrapper).
- Runs the `neo4j:4.1.1` image, with the Graph Data Science plugin in `plugins/`.

Status: old (2020), not maintained. Versions and install steps are out of date.

Before you start:
- The server needs a static IP.
- Turn on termination protection for the EC2 instance.

## Quick start

1. Prepare the server: Docker, Docker Compose, humble-cli and Make. See [docs/server-setup.md](docs/server-setup.md).
2. Clone the repo:
   ```
   git clone https://github.com/alialfredji/srv-neo4j.git
   cd srv-neo4j
   ```
3. Create `.env.local` with your own settings. Use `.env` as the example.
4. Check if the data disk is initialized:
   ```
   make status
   ```
5. Get more info about the disk. Set `INSTANCE_DISK_PATH` to the right disk path:
   ```
   make info
   ```
6. Mount the disk to `/docker-data`:
   ```
   make mount-disk
   ```
7. Start Neo4j:
   ```
   make run-neo4j
   ```

Important: set up automatic snapshots or a backup container so you don't lose data.

## Usage

- `make run-neo4j`: (re)create the Neo4j container and follow the logs.
- `make stop-neo4j`: stop and remove the Neo4j container.
- `make status`, `make info`: show disk info.
- `make mount-disk`, `make unmount-disk`: mount or unmount the data disk.
- `make resize-disk`: grow the filesystem after resizing the volume.

### Resize the EBS volume

1. In your cloud console, edit the volume to the new size.
2. When disk initialization is done, log in to the server and run:
   ```
   make info
   make resize-disk
   ```

## Docs

- [docs/server-setup.md](docs/server-setup.md): install Docker and the other tools on Ubuntu.
