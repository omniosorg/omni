<img src="https://omnios.org/OmniOSce_logo.svg" height="128">

# Building OmniOSce

This package contains scripts to help set up and build a copy of
OmniOSce on your own server or within a non-global zone.

Each version of OmniOS can only be built on the same version so if you want
to build bloody, you need a machine running up-to-date bloody and the same
for a stable branch such as r151060 - you will need a machine running the
same release version.

More background can be found in the
[OmniOS build instructions](https://omnios.org/dev/build_instructions).


### Quick start (building in global zone)

> It can be useful to create a dedicated ZFS filesystem for the build
> area (as shown below) but this step is optional.

```
# zfs create -o mountpoint=/build rpool/build
# chown <builduser> /build

# su - <builduser>

% pkg install git
% git clone https://github.com/omniosorg/omni.git
% cd omni
```

> Alternatively, install the `ooce/developer/omni` package from the
> `extra.omnios` repository and use `/opt/ooce/omni/setup` and
> `/opt/ooce/bin/omni` in place of the commands below.

If you just want to build then you can check out the code directly from the
_omniosorg_ GitHub repository - just pass the build directory as an argument
to the setup script:

```
% ./setup /build
```

However, if you want to do any development then you will also need a GitHub
account and to have forked the `illumos-omnios`, `omnios-build`, and `kayak`
repositories before proceeding. The username for your github account must be
provided as an argument to the setup script.

```
% ./setup /build <github username>
```

Then you can kick off an update and a build.

```
% omni update_world
% omni build_world
```

To build media, use the `build_media` target:

```
% omni build_media
```

### The illumos build environment

The setup script creates an `omnios.env` file in the build directory. This is
the environment file used when building `illumos-omnios`. It takes its
settings, including the choice of primary and shadow compilers, from the
`usr/src/tools/env` directory of the `illumos-omnios` clone, so it follows
the branch that is being built. Local overrides can be added to the end of
the file.

### Building for aarch64

On releases which provide the aarch64 cross-build tools, currently only
bloody, the setup script offers to install them. OmniOS can then be built
for aarch64 with:

```
% omni build_braich
```

### Example build zone setup

Building within a zone also works well with a couple of additional privileges
over the default set as shown in the example below. The two read-only `lofs`
mounts are needed in order to build the `kayak-kernel` package. It is however
not possible to generate release media from within a zone.

To create a zone suitable for building:

```
# dladm create-vnic -l igb0 omni0

# zonecfg -z omni
omni: No such zone configured
Use 'create' to begin configuring a new zone.
zonecfg:omni> create
zonecfg:omni> set brand=lipkg
zonecfg:omni> set zonepath=/data/zone/omni
zonecfg:omni> set fs-allowed=ufs
zonecfg:omni> set limitpriv=default,dtrace_user,dtrace_proc
zonecfg:omni> set ip-type=exclusive
zonecfg:omni> add net
zonecfg:omni:net> set physical=omni0
zonecfg:omni:net> end
zonecfg:omni> add fs
zonecfg:omni:fs> set dir=/boot
zonecfg:omni:fs> set special=/boot
zonecfg:omni:fs> set type=lofs
zonecfg:omni:fs> add options [ro]
zonecfg:omni:fs> end
zonecfg:omni> add fs
zonecfg:omni:fs> set dir=/platform/i86pc/kernel/amd64
zonecfg:omni:fs> set special=/platform/i86pc/kernel/amd64
zonecfg:omni:fs> set type=lofs
zonecfg:omni:fs> add options [ro]
zonecfg:omni:fs> end
zonecfg:omni> verify
zonecfg:omni> commit
zonecfg:omni> exit

# zoneadm -z omni install
A ZFS file system has been created for this zone.
Sanity Check: Looking for 'entire' incorporation.
       Image: Preparing at /data/zone/omni/root.

   Publisher: Using omnios (https://pkg.omnios.org/r151060/core/).
...

# zoneadm -z omni boot
# zlogin omni

# ipadm create-if omni0
# ipadm create-addr -T static -a local=x.x.x.x/y omni0/v4
# echo x.x.x.x > /etc/defaultrouter
# echo 'nameserver 80.80.80.80' > /etc/resolv.conf
# cp /etc/nsswitch.{dns,conf}
# svcadm restart routing-setup

# zfs create -o mountpoint=/build data/zone/omni/ROOT/build

```

The process for then building illumos-omnios and OmniOS itself is the
same as in the global zone.

