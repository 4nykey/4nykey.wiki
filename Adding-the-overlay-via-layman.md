# Adding the overlay via layman

## Preparation

  * Emerge _app-portage/layman_, make sure '_git_' use flag is set.
  * [Read Up](http://layman.sourceforge.net) on its configuration and usage

## Examples


### Adding the repo
  * `layman --overlays=https://raw.githubusercontent.com/4nykey/overlay/master/4nykey.xml --fetch --add 4nykey`
  * or put [4nykey.xml](https://github.com/4nykey/overlay/blob/master/4nykey.xml) to _/etc/layman/overlays/_, i.e.

    `wget -P /etc/layman/overlays/ https://raw.githubusercontent.com/4nykey/overlay/master/4nykey.xml`

### Staying in sync
In the unlikely event of xml file being changed remotely, modify '_overlays_' section of _/etc/layman/layman.cfg_, so it looks like

    overlays  : http://www.gentoo.org/proj/en/overlays/repositories.xml
                https://raw.githubusercontent.com/4nykey/overlay/master/4nykey.xml

to stay in sync.