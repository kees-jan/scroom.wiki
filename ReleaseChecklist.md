# Release Checklist

When doing a release, please remember to
* Tag the release with a [[NewVersionnumber]]
* Push the tag to [github](https://github.com/kees-jan/scroom)
* Create a tarball
* Create a new bugfix milestone
* Mark the current milestone complete, migrating any remaining tickets to the new milestone
* Add the new version number to the Trac ticket system

# Debian packaging
* Switch to the `debian-packaging` branch for my packaging scripts
* Review the `debian/changelog` file
* Execute `./package <name of tar.gz>`
* Wait for the build to complete
  * Check that _all_ builds have succeeded
* Upload to the [scroom ppa](https://launchpad.net/~kees-jan.dijkzeul/+archive/scroom)
  * precise, trusty, vivid, wily, xenial and yakkety `.changes` file (don't forget to sign it)
  * They are located in `build/precise`, `build/trusty`, `build/vivid`, `build/wily`, `build/xenial` and `build/yakkety` respectively
* Upload to the Mutracx repo
  * amd64 `.changes` file (includes source code) (don't forget to sign it) (find it in `build/pbuilder/mutracx-amd64/result`)
  * i386 `.changes` file (don't forget to sign it) (find it in `build/pbuilder/mutracx-i386/result`)

# Adding a new Ubuntu version to the build system 

 * Don't forget to add the new version to `~/.pbuilderrc`
 * `sudo ARCH=amd64 DIST=<new one> pbuilder --create`
 * `sudo ARCH=i386 DIST=<new one> pbuilder --create`
 * Add the new distribution to `package-helper.in` and possibly to `update-base-tgzs`
 * Add the new distribution to the checklist, above.

## Adding the scroom ppa to apt

First:
```
for a in amd64 i386 ; do sudo DIST=<new one> ARCH=$a pbuilder --login --save-after-login ; done
```

Then (twice):
```
. /etc/lsb-release
cat <<EOF > /etc/apt/sources.list.d/scroom-ppa.list
deb http://ppa.launchpad.net/kees-jan.dijkzeul/scroom/ubuntu $DISTRIB_CODENAME main 
deb-src http://ppa.launchpad.net/kees-jan.dijkzeul/scroom/ubuntu $DISTRIB_CODENAME main 
EOF
apt-key add - <<EOF
-----BEGIN PGP PUBLIC KEY BLOCK-----
Version: GnuPG v1.4.11 (GNU/Linux)

mI0ETOGkGgEEALogHqAzTa0fasgbdloFoqtcLRjFoLuoMVW1JaR2YU7H0Vmiyolc
3IM/cZvoGEZxKvOBINHtQoaiHUkmUmguQt7c3KqmtcXBkte5bPGcrfEh1aDRw5tJ
031RXpwD+tX/bMXCEoaqVr+yMrwmljPAKFGXfUetPUQdOZk8cetb5F3fABEBAAG0
I0xhdW5jaHBhZCBQUEEgZm9yIEtlZXMtSmFuIERpamt6ZXVsiLgEEwECACIFAkzh
pBoCGwMGCwkIBwMCBhUIAgkKCwQWAgMBAh4BAheAAAoJEPhvutpQMBs7xLwD+wdl
4HdXBIvkrpLDrtSgyPWfPD6VBDPWvS+4zGwTkX3HnzxjiGCwGIRFGS1Rv5cqxKsc
qDFYIA7TJ2VsnnHVFlAni3A7wDpZUbuCwm/hxFMXlKELpLhVI1sjQ0fI83EoFIzV
XuEtzIBu1rZtUYKyc8Ukfqs0DDqfPM/VrHiWxfTF
=4+Hw
-----END PGP PUBLIC KEY BLOCK-----
EOF
apt-get update
exit 0
```

## Additionally

 * Don't forget to add the new distribution to the `reprepro` config, files `distributions` and `incoming`
 * Don't forget [[Creating a build container]] for Jenkins


