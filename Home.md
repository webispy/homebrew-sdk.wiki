## SDK with DBus

### Install

```sh
brew tap webispy/sdk
brew install webispy/sdk/nugu-daemon
brew install webispy/sdk/mdbus2
```

### Run dbus-daemon

```sh
/opt/homebrew/opt/dbus/bin/dbus-daemon \
    --nofork --session --print-address \
    --address=unix:path=/opt/homebrew/var/run/nugu_dbus_daemon.sock &
```

### Run nugu-daemon

```sh
export DBUS_SESSION_BUS_ADDRESS=unix:path=/opt/homebrew/var/run/nugu_dbus_daemon.sock
/opt/homebrew/bin/nugu_daemon &
```

### Test with mdbus2

```sh
$ export DBUS_SESSION_BUS_ADDRESS=unix:path=/opt/homebrew/var/run/nugu_dbus_daemon.sock
$ /opt/homebrew/bin/mdbus2
com.sktnugu.nugud
org.freedesktop.DBus
```
