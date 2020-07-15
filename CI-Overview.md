The CI system for osbuild-composer runs on a Jenkins deployment commonly called *Schutzbot*. There's a long story behind the name, but *schutz* is a German word for protection (or sometimes "safety") and we thought it would work well for the name of a CI system.

# Jenkins and its agents

Jenkins has an extensive agent system where jobs can run on various systems. Our Jenkins implementation runs on two sets of agents:

* **PSI OpenStack:** A deployment of OpenStack on Red Hat's internal network. The agents are x86_64 only.
* **AWS EC2:** We can build instances on EC2 and run tests there on aarch64 and x86_64.