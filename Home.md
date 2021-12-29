CI: ![Build](https://github.com/kees-jan/scroom/actions/workflows/build_cmake.yml/badge.svg) ![clang-tidy](https://github.com/kees-jan/scroom/actions/workflows/static_analysis.yml/badge.svg)

# Welcome to the Scroom wiki

Scroom is a generic viewer for viewing 2D data. Plugins can be added easily to support new file formats. Currently, there only is a plugin available for viewing large TIFF files (tested up to 60 gigapixel, 1bpp), so it is also fair to say that Scroom is a viewer for large TIFF files.

Scroom is still pretty much in development. 
* Code is being hosted at [GitHub](http://github.com/kees-jan/scroom)
* Please [report issues](https://github.com/kees-jan/scroom/issues?state=open)
* Mailing lists are in the works. For now, you can go to [LaunchPad](https://answers.launchpad.net/scroom) for questions and answers

## Links 

* [Scroom PPA](https://launchpad.net/~kees-jan.dijkzeul/+archive/ubuntu/scroom)
* [Software documentation](https://kees-jan.github.io/scroom/)
* [[ReleaseChecklist]]
* [[Scroom in CLion]]
* [[Scroom on Windows]]
* [[Scroom in WSL]]
* [[Useful CMake flags]]

* [Debian version numbering](http://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Version)

### Development

* [[StaticInitializationOrderFiasco]]
* [[DoubleCheckedLockingIsBroken]]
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
