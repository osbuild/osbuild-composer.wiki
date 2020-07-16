Failures on the master branch for osbuild-composer (with pipeline numbers):

# [170](https://osbuildci.cloud.paas.psi.redhat.com/blue/organizations/jenkins/osbuild%2Fosbuild-composer/detail/master/170)

* **3x** curl error code 22 *(happened three times with different mirrors each time)*

# [169](https://osbuildci.cloud.paas.psi.redhat.com/blue/organizations/jenkins/osbuild%2Fosbuild-composer/detail/master/169/pipeline)

* useradd `mkdir /home/redhat` failed ([osbuild/osbuild-composer#816](https://github.com/osbuild/osbuild-composer/issues/816))
* `TestComposeCommands` failed with exit status 1
* **2x** curl error code 22

# [167](https://osbuildci.cloud.paas.psi.redhat.com/blue/organizations/jenkins/osbuild%2Fosbuild-composer/detail/master/167/pipeline)

* curl error code 28

# [166](https://osbuildci.cloud.paas.psi.redhat.com/blue/organizations/jenkins/osbuild%2Fosbuild-composer/detail/master/167/pipeline)

* python3-unbound [installation failed](https://osbuildci.cloud.paas.psi.redhat.com/job/osbuild/job/osbuild-composer/job/master/166/artifact/rhel8-image/rhel_8-x86_64-ami-boot.json.log)

# Appendix
[libcurl - Error codes](https://curl.haxx.se/libcurl/c/libcurl-errors.html)