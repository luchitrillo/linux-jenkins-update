<<<<<<< HEAD
# Linux Jenkins Core Update

Check the installed Jenkins core version, compare it with the latest stable release, and update the Jenkins WAR files on a Linux host.

## Introduction

This repository contains a Bash script that reads the installed Jenkins version from `/var/lib/jenkins/config.xml`, retrieves the latest stable core version from Jenkins update services, stops Jenkins, backs up existing WAR files, downloads the new stable WAR, and starts Jenkins again.

The script is intended for Linux hosts that manage Jenkins through the `jenkins` system service and use the standard `/usr/share/jenkins` and `/usr/share/java` WAR locations.

> [!CAUTION]
> This script stops Jenkins, replaces two Jenkins WAR files, and restarts the service. Run it only during an approved maintenance window and after validating backups and the target Jenkins environment.

## Key Features

- Reads the installed Jenkins core version from the Jenkins configuration file.
- Retrieves the latest stable Jenkins version from `updates.jenkins.io`.
- Compares installed and stable versions.
- Stops and restarts the Jenkins service.
- Creates `.bkp` copies of existing WAR files.
- Downloads the selected stable Jenkins WAR to both standard locations.
- Checks and prints the version after startup.

> [!IMPORTANT]
> The script requires `sudo` privileges and assumes Jenkins is installed in the standard paths used by the commands.

## Architecture and Execution Flow

```mermaid
flowchart TD
    A[Start Bash script] --> B[Read installed version]
    B --> C[Fetch latest stable version]
    C --> D{Versions match}
    D -->|Yes| E[Exit without changes]
    D -->|No| F[Stop Jenkins service]
    F --> G[Back up existing WAR files]
    G --> H[Download stable Jenkins WAR]
    H --> I[Start Jenkins service]
    I --> J[Print installed version]
```

The script obtains version data from local and remote sources, stops Jenkins if an update is required, moves the existing WAR files to backup names, downloads the stable WAR twice, restarts Jenkins, and reads the locally recorded version again.

## Installation and Setup

### Prerequisites

- Linux
- Bash
- `sudo`
- `curl`
- `wget`
- `find`
- `ls`
- A Jenkins service named `jenkins`
- Jenkins WAR files at:
  - `/usr/share/jenkins/jenkins.war`
  - `/usr/share/java/jenkins.war`
- Jenkins configuration at `/var/lib/jenkins/config.xml`

### Install and Run

1. Place the script on the Jenkins host.
2. Confirm the standard Jenkins paths exist.
3. Make the script executable.
4. Run it during a maintenance window.

```bash
cd linux-jenkins-update
chmod +x linux-jenkins-update.sh
./linux-jenkins-update.sh
```

The script does not accept command-line arguments or require source-file configuration.

> [!WARNING]
> The script downloads from Jenkins' public stable update endpoints and replaces WAR files in system directories. Network access and sufficient disk space are required.

## Project Structure

| Path | Description |
|---|---|
| [`linux-jenkins-update.sh`](linux-jenkins-update.sh) | Bash script that compares and updates the Jenkins core WAR |
| [`.git`](.git) | Local Git metadata |

<details>
<summary>Repository scope</summary>

The repository folder contains only the executable Bash script and Git metadata.

</details>

## Core Functionality

| Operation | Behavior |
|---|---|
| `grep version /var/lib/jenkins/config.xml \| tail -n1 \| cut -d\> -f2 \| cut -d\< -f1` | Extracts the installed Jenkins version |
| `curl -L --max-redirs 2 https://updates.jenkins.io/stable/latestCore.txt` | Retrieves the latest stable core version |
| `sudo service jenkins stop` | Stops the Jenkins service |
| `sudo mv -f ...jenkins.war ...jenkins.war.bkp` | Creates or replaces backup WAR files |
| `sudo wget -O .../jenkins.war https://get.jenkins.io/war-stable/<version>/jenkins.war` | Downloads the target stable WAR |
| `sudo service jenkins start` | Starts the Jenkins service |

### Example

```bash
./linux-jenkins-update.sh
```

Expected output includes the installed version, latest stable version, update or no-update status, backup locations, service status, and final installed version.

When both versions match, the script prints:

```text
# Jenkins current version is the latest stable
```

When they differ, it reports the target stable version and proceeds with the backup and update flow.

## Troubleshooting and FAQ

<details>
<summary>The script cannot read the Jenkins version</summary>

Confirm that `/var/lib/jenkins/config.xml` exists and that the current user can read it. Verify that the file contains a Jenkins `version` value.

```bash
grep version /var/lib/jenkins/config.xml | tail -n1
```

</details>

<details>
<summary>The installed and stable versions cannot be compared</summary>

Confirm internet access and DNS resolution for Jenkins update services.

```bash
curl -L --max-redirs 2 https://updates.jenkins.io/stable/latestCore.txt
```

</details>

<details>
<summary>The Jenkins service does not stop or start</summary>

The script uses `sudo service jenkins stop` and `sudo service jenkins start`. Confirm that `jenkins` is the service name and that `sudo` can execute service commands.

```bash
sudo service jenkins status
```

</details>

<details>
<summary>The WAR files are missing or downloads fail</summary>

Check both target directories and `wget` connectivity. The script writes to `/usr/share/jenkins/jenkins.war` and `/usr/share/java/jenkins.war`.

```bash
ls -l /usr/share/jenkins/jenkins.war /usr/share/java/jenkins.war
```

</details>

<details>
<summary>Jenkins does not start after the update</summary>

The script creates `.bkp` files for the previous WARs. Inspect Jenkins service logs and restore a backup with care if required.

</details>

## Contributing

Contributions should preserve Bash compatibility, retain explicit maintenance safeguards, and test changes on a non-production Jenkins host before use in production.

## License

No license specified.
=======
# linux-jenkins-update
BASH SCRIPT TO UPDATE JENKINS INTO LINUX SERVER
>>>>>>> 5b06445184ab44d13b4af182cf1bf58ce3a70968
