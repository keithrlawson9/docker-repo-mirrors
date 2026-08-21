Docker Repository Mirrors

Utilities for mirroring the official Docker CE RPM repositories for offline and air-gapped environments.

The goal of this project is to provide simple scripts for creating transferable Docker CE repositories for supported RHEL versions.

Planned support

docker-repo-mirrors/
├── README.md
├── rhel10/
│   └── mirror_docker_rhel10.py
├── rhel9/
│   └── mirror_docker_rhel9.py
└── rhel8/
    └── mirror_docker_rhel8.py

Currently implemented:

- RHEL 10

Planned:

- RHEL 9
- RHEL 8

RHEL 10

The RHEL 10 script mirrors the official Docker CE stable RPM repository from:

https://download.docker.com/linux/rhel/10/

It downloads:

- Docker CE RPMs
- Repository metadata
- Docker's GPG signing key
- Docker's official repository configuration
- An offline ".repo" configuration
- SHA-256 checksums for the completed mirror

Requirements

Install Python 3 and the DNF reposync plugin.

sudo dnf install -y python3 dnf-plugins-core

Verify that reposync is available:

dnf reposync --help

Create a RHEL 10 mirror

For the default "x86_64" architecture:

sudo python3 rhel10/mirror_docker_rhel10.py \
    --output /mnt/usb/docker-rhel10

The resulting directory will look similar to:

docker-rhel10/
├── SHA256SUMS
├── docker-ce.repo
├── docker-rhel10-offline.repo
├── gpg
├── config/
│   └── docker-rhel10-online.repo
└── repository/
    └── docker-rhel10-stable/
        ├── Packages/
        └── repodata/

The exact layout can vary slightly depending on the installed version of "reposync".

Other architectures

The following architectures are supported by the script:

--arch x86_64
--arch aarch64
--arch s390x

Example:

sudo python3 rhel10/mirror_docker_rhel10.py \
    --arch aarch64 \
    --output /mnt/usb/docker-rhel10-aarch64

Mirror all Docker versions

By default, the script uses "--newest-only" so the offline repository contains only the latest available version of each package.

To retain all historical package versions:

sudo python3 rhel10/mirror_docker_rhel10.py \
    --all-versions \
    --output /mnt/usb/docker-rhel10

This will require significantly more storage.

Transfer to an offline system

Copy the entire generated directory to the offline RHEL system.

A suggested destination is:

/opt/repos/docker-rhel10

For example:

sudo mkdir -p /opt/repos

sudo cp -a docker-rhel10 \
    /opt/repos/docker-rhel10

Verify the transferred files

Run:

cd /opt/repos/docker-rhel10

sha256sum -c SHA256SUMS

All files should report:

OK

Configure the offline Docker repository

The mirror script automatically generates:

docker-rhel10-offline.repo

Copy it into the system repository directory:

sudo cp \
    /opt/repos/docker-rhel10/docker-rhel10-offline.repo \
    /etc/yum.repos.d/

Then rebuild the DNF cache using only the Docker mirror:

sudo dnf clean all

sudo dnf makecache \
    --disablerepo='*' \
    --enablerepo=docker-rhel10-offline

Install Docker offline

Install Docker CE:

sudo dnf install \
    --disablerepo='*' \
    --enablerepo=docker-rhel10-offline \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin

Enable and start Docker:

sudo systemctl enable --now docker

Verify:

docker version

You can also test the service directly:

sudo docker info

Important: RHEL dependencies

This project mirrors the Docker repository only.

Docker packages can depend on RPMs supplied by RHEL repositories such as:

BaseOS
AppStream

For a completely air-gapped system, those repositories must also be available locally or through an internal repository server.

This project does not currently mirror Red Hat repositories.

Updating an existing mirror

Run the script again using the same output directory:

sudo python3 rhel10/mirror_docker_rhel10.py \
    --output /mnt/usb/docker-rhel10

Existing packages remain in place and newly available packages and repository metadata are downloaded.

Future versions

The repository is intended to eventually provide separate scripts for:

rhel8/mirror_docker_rhel8.py
rhel9/mirror_docker_rhel9.py
rhel10/mirror_docker_rhel10.py

Keeping each RHEL release in its own directory makes the scripts easy to maintain independently as Docker changes repository layouts or package support.