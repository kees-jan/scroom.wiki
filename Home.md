Master: [![Build Status](https://travis-ci.org/kees-jan/scroom.svg?branch=master)](https://travis-ci.org/kees-jan/scroom) Next: [![Build Status](https://travis-ci.org/kees-jan/scroom.svg?branch=next)](https://travis-ci.org/kees-jan/scroom) Proposed updates: [![Build Status](https://travis-ci.org/kees-jan/scroom.svg?branch=pu)](https://travis-ci.org/kees-jan/scroom)
Experimental CMake build: ![CMake](https://github.com/kees-jan/scroom/workflows/CMake/badge.svg?branch=thuis)

# Welcome to the Scroom wiki

Scroom is a generic viewer for viewing 2D data. Plugins can be added easily to support new file formats. Currently, there only is a plugin available for viewing large TIFF files (tested up to 60 gigapixel, 1bpp), so it is also fair to say that Scroom is a viewer for large TIFF files.

Scroom is still pretty much in development. 
* Code is being hosted at [GitHub](http://github.com/kees-jan/scroom)
* Please [report issues](https://github.com/kees-jan/scroom/issues?state=open)
* Mailing lists are in the works. For now, you can go to [LaunchPad](https://answers.launchpad.net/scroom) for questions and answers

## Links 

* [Scroom PPA](https://launchpad.net/~kees-jan.dijkzeul/+archive/ubuntu/scroom)
* [Doxygen documentation](https://kees-jan.github.io/scroom/)
* [[ReleaseChecklist]]
* [[Scroom on Windows]]

* [Debian version numbering](http://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Version)

### Development

* [[StaticInitializationOrderFiasco]]
* [[DoubleCheckedLockingIsBroken]]
* [[MyFavoriteConfigurations]]
* [[Creating a build container]]

### Debian packaging

* [Basics of the Debian package management system](http://www.debian.org/doc/FAQ/ch-pkg_basics.en.html)
* [The New Maintainers Guide](http://www.debian.org/doc/manuals/maint-guide/index.en.html)
* [How to package for debian](http://wiki.debian.org/HowToPackageForDebian)

### Branches

| Name | Description |
|------|-------------|
| `master` | Current release + bugfixes (if any) |
| `next` | Next release, release candidates |
| `pu` | "Proposed updates" - Collection of anything that might one day go into next |
| Anything else | a topic branch |

Tips:
* Do not create a new branch of `pu` or a topic branch. They might get rebased, invalidating your history. Use `next` (for new features) or `master` (for bugs) instead.

### Design

![project dependencies in Scroom](libraries-generated.png)
