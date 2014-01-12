## Instructions for configuring a Debian repository
https://wiki.debian.org/HowToSetupADebianRepository

## Adding or updating packages to deb.ooni.nu
Inside the root of the deb mirror, run the following command:
`reprepro --ask-passphrase -Vb . includedeb wheezy <PATH_TO_DEB>`