# Adding the overlay via layman

## Preparation

  * Emerge _app-portage/layman_, make sure '_git_' use flag is set.
  * [Read Up](http://layman.sourceforge.net) on its configuration and usage

## Adding the repo
  * use this quickie command line:
```
  layman -fo https://raw.githubusercontent.com/4nykey/overlay/master/4nykey.xml -a 4nykey
```

  * or install it with `layman -a 4nykey`, but first
    * either put [4nykey.xml](https://github.com/4nykey/overlay/blob/master/4nykey.xml) to _/etc/layman/overlays/_, f.e. 
`wget -P /etc/layman/overlays/ https://raw.githubusercontent.com/4nykey/overlay/master/4nykey.xml`

    * or modify '_overlays_' section of _/etc/layman/layman.cfg_, so it looks like this:
```
      overlays  : http://www.gentoo.org/proj/en/overlays/repositories.xml
                  https://raw.githubusercontent.com/4nykey/overlay/master/4nykey.xml
```