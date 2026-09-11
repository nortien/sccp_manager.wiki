# Updating

The module and the driver are updated separately. A module upgrade never replaces `chan_sccp.so`, and a driver update never touches the module.

## Update the module

**From the release tarball.** Admin → Module Admin → Upload Modules → *Download (From Web)*, paste the link and upload. The module then shows an *Upgrade* action under Manage Local Modules; run it and press Process.

```
https://github.com/nortien/sccp_manager/releases/latest/download/sccp_manager.tar.gz
```

**From the update feed.** The module publishes its own update feed (`updateurl` in `module.xml`), so Module Admin → Check Online lists a new release next to the installed version. From a shell:

```bash
fwconsole ma upgrade sccp_manager
```

**From a git checkout** (if the module was installed by `install-sccp-stack.sh` or by hand):

```bash
cd /var/www/html/admin/modules/sccp_manager
git pull origin stable
fwconsole chown
fwconsole ma install sccp_manager
fwconsole reload
```

The installer migrates the database schema and keeps your settings, devices, lines and softkey sets. Phone configuration files are regenerated the next time you save a device.

## Update the driver

The release tarball carries the current driver binaries in `drivers/`. After a module upgrade from the tarball, run the driver installer again; it prefers the bundled binary, then the newest [chan-sccp release](https://github.com/nortien/chan-sccp/releases), then a source build:

```bash
sudo bash /var/www/html/admin/modules/sccp_manager/scripts/install-chan-sccp-driver.sh
```

It ends with a full `fwconsole restart`, so plan for a minute of downtime. Phones re-register on their own.

From a source checkout:

```bash
cd chan-sccp
git pull origin stable
./configure --enable-conference --enable-advanced-functions \
  --enable-distributed-devicestate --enable-video
make -j"$(nproc)"
sudo make install
sudo fwconsole restart
```

Never copy a new `chan_sccp.so` over the loaded one and then `module unload` it: Asterisk still maps the old file and crashes. `fwconsole restart` is the only safe way to activate a new driver.

## Check what is running

```bash
asterisk -rx "sccp show version"
fwconsole ma list | grep sccp_manager
```

The *SCCP info* tab under Server Config shows the same driver version as seen by the module.

## Version pairing

| Module | Driver | Notes |
|---|---|---|
| 17.1.0 | 4.4.0 | current; `useRedialMenu` default and the provisioner switch need this pair |
| 17.0.1 | 4.3.5 (fork build) | previous release line |

Older module releases (15.x, 14.x) were made for other driver builds and are not supported with 4.4.0.

---
**See also:** [Release notes](Release-Notes) for what each version changed, [Installation](Installation) for the steps a fresh box needs.
