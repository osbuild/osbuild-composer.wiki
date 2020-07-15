The CI system for osbuild-composer runs on a Jenkins deployment commonly called *Schutzbot*. There's a long story behind the name, but *schutz* is a German word for protection (or sometimes "safety") and we thought it would work well for the name of a CI system.

# Jenkins and its agents

Jenkins has an extensive agent system where jobs can run on various systems. Our Jenkins implementation runs on two sets of agents:

* **PSI OpenStack:** A deployment of OpenStack on Red Hat's internal network. The agents are x86_64 only.
* **AWS EC2:** We can build instances on EC2 and run tests there on aarch64 and x86_64.

On both clouds, we start with a cloud base image provided by the Fedora project or Red Hat Enterprise Linux. The images are stripped down to the most minimal components. Jenkins builds these instances on demand (when new jobs start that need an agent) and tears them down when the jobs are complete.

Jenkins connects to these instances via SSH and runs various tests depending on what the pipeline (`schutzbot/Jenkinsfile`) specifies. Jenkins needs Java on the agents and that is taken care of with an agent init script (on PSI OpenStack) or cloud-init scripts (on AWS). These scripts ensure that required packages, such as `git` and `openjdk`, are installed. They also ensure that RHEL instances are properly registered with RHN.

# Testing pipeline

Jenkins pipelines are Groovy scripts that define what should be run and where it should be run. Our pipelines are [declarative pipelines](https://www.jenkins.io/doc/book/pipeline/syntax/#declarative-pipeline). These are easier for humans to parse and this is the recommended practice from the Jenkins community.

The pipeline contains several important sections for testing.

## Mock build

The first step in the pipeline is building the RPMs in mock. The `schutzbot/mockbuild.sh` script ensures that we can build RPMs from the latest osbuild-composer master branch or from a proposed change in a pull request.

The script does the following:

* Installs tools to build RPMs and a dnf repository
* Registers the instance with RHN (if it is a RHEL instance)
* Builds source RPMs
* Uses mock to compile those source RPMs into binary RPMs (also enables `--with=tests` to build the test package)
* Creates a dnf repository from the RPMs
* Uploads the dnf repository to AWS S3
* Stashes a copy of the repo file that points to the dnf repository (used for deployment later)

**Why use mock?** Using mock ensures that the dependencies set in the RPMs are done correctly and it provides a clean method for building RPMs. Building without mock may cause you to miss RPM build errors since you have customized the system.

Credentials for uploading to AWS S3 are provided via the pipeline itself. The AWS credentials are stored in Jenkins as a credential and Jenkins exports the credentials as well-known environment variables for `s3cmd` to use for uploading.

## Base tests

Base tests are the most basic tests that ensure low-level pieces of the software are working. This includes tests for `dnf-json`, the weldr API, and various `composer-cli` commands. They run on all distributions and architectures.

## Image tests

Image tests ensure that osbuild-composer can provide an image build manifest to osbuild and get a valid result. The tests run multiple steps:

* Provide a pre-built image manifest to osbuild for building
* Verifying that the image built has the right components inside (`image-info`)
* Booting the instance locally (with `qemu`) or in a cloud (this step is optional)

💣 **Virtualization capabilities are required.** These tests must run on a system where KVM virtualization is accelerated. This could be a bare metal host with virtualization support of a VM with nested virtualization support enabled. These tests are currently restricted to PSI OpenStack since AWS has very limited nested virtualization options.

## Integration tests

Integration tests try to simulate the customer experience using customer-facing tools, such as `composer-cli`. These tests build images and attempt to boot them with libvirt. For AWS images, the tests use osbuild-composer's built-in upload feature to send the image to S3, import it into a snapshot, and register it as an AMI.

These tests can run without virtualization support, but they will be slower. We allow them to run in PSI OpenStack and AWS.

# FAQ

## How do I access an instance that is running a test?

First, ensure that your ssh key is present in the `schutzbot/team_ssh_keys.txt` file. Make a pull request to add your key.

Next, find which agent is running the job. Each pipeline stage has a step that dumps the CI machine information using the `schutzbot/ci_details.sh` script. The IP address for the instance is provided in the output. Use the private (`10.x`) address for any systems in PSI OpenStack and the public address for AWS systems.

For Fedora systems, use the `fedora` user. For RHEL systems, use the `ec2-user` user.

## How long are tests allowed to run?

Although there are no limits for individual tests or test stages, there is a 3 hour limit on the entire pipeline.