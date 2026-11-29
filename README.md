# Jenkins and Ansible Integration

This repository contains a small Spring Boot application and a Jenkins pipeline
that connects to an Ansible control server. The pipeline copies the Ansible
configuration and playbook to that server, optionally installs its prerequisites,
and runs the playbook against AWS EC2 instances.

> **Current deployment scope:** `ansible/deploy-docker.yaml` installs and starts
> Docker and installs the Docker Compose CLI plugin on the target instances.
> The application deployment tasks in that playbook are currently commented out,
> so the pipeline does not build or deploy this Spring Boot application.

## Repository contents

| Path | Purpose |
| --- | --- |
| `Jenkinsfile` | Copies Ansible files to the control server, prompts whether to install prerequisites, then runs the playbook. |
| `pre-req-installs.sh` | Installs Ansible and `python3-boto3` on an Ubuntu/Debian control server. |
| `ansible/ansible.cfg` | Configures the inventory, AWS EC2 inventory plugin, SSH user, and private-key path. |
| `ansible/inventory_aws_ec2.yaml` | Discovers EC2 hosts in `ap-south-1`. |
| `ansible/deploy-docker.yaml` | Installs Docker and Docker Compose on discovered hosts. |
| `src/` and `pom.xml` | Spring Boot application source and Maven configuration. |

## Requirements

- Jenkins with Pipeline, SSH Agent, SSH Steps, and Credentials Binding support.
- An SSH-accessible Ansible control server. The optional prerequisite script
  uses `apt`, so that server must be Ubuntu/Debian-based if you select **Yes**.
- AWS credentials available to Ansible on the control server, preferably through
  an instance role with permission to describe EC2 instances in `ap-south-1`.
- Network access from the control server to the target EC2 instances over SSH,
  and permission to install packages on those instances.
- Java 17 and Maven to build or run the Spring Boot application locally.

## Jenkins setup

1. Create a Pipeline job that uses this repository and its `Jenkinsfile`.
2. Add these Jenkins SSH private-key credentials:
   - `ansible-server-key`: connects to the Ansible control server. The SSH
     username is taken from this credential.
   - `ec2-server-key`: the key Ansible uses to connect to the target EC2 hosts.
3. Ensure the Jenkins agent has `scp` installed and can reach the control server.
4. Update `ANSIBLE_SERVER` in the `Jenkinsfile` if the control server address
   changes.
5. Run the job and answer the prerequisite-installation prompt. Selecting **No**
   skips `pre-req-installs.sh`; the playbook still runs.

The pipeline copies the EC2 key to `/root/MyKpCLI.pem` on the control server.
Keep that server restricted to trusted administrators, and do not commit private
keys or credentials to this repository. The Ansible inventory plugin also needs
the AWS SDK and the `amazon.aws` collection available to Ansible on the control
server.

## Run the application locally

```bash
mvn test
mvn spring-boot:run
```

The homepage is served at `http://localhost:8080/`, and the status endpoint is
available at `http://localhost:8080/api/status`.

