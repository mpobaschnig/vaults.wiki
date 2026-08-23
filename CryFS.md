Vaults uses `fuse2` to mount encrypted folders, which is usually automatically installed if `flatpak` is installed on the system and most distributions shipped `fuse2` as dependency of `flatpak`. Recently, some distributions upgraded from `fuse2` to `fuse3` as dependency of `flatpak` and deprecated `fuse2` since it's quite old. However, `CryFS` still depends on it, ending up with a broken dependency and dysfunctional.

In case you want to use `CryFS`, you need to install it on the host. Usually it's called `fuse` or `libfuse` in the repository. In case the distribution removed the package, you need to either install it from a third-party repository, or build it yourself.

### Fedora/Red Hat (and distributions using `dnf` package manager)
```
$ sudo dnf install fuse
```
