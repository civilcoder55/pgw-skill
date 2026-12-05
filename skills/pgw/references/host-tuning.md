# Tune the host for many devices

From the pgw docs at https://docs.pgw.sipmicro.services.

## Contents

- [Tune the host for many devices](#tune-the-host-for-many-devices) (https://docs.pgw.sipmicro.services/tune-the-host)
  - [Raise the open-file limit](#raise-the-open-file-limit)
  - [Raise the UDP receive buffer](#raise-the-udp-receive-buffer)
  - [Keep the path to the PBX open](#keep-the-path-to-the-pbx-open)

## Tune the host for many devices

*Set the open-file limit, the UDP receive buffer, and the keepalive that pgw depends on when it serves many devices.*

A default Linux host runs pgw well for a few thousand devices. Beyond that, pgw usually reaches a limit of the host or the network before it runs out of CPU or memory: the open-file limit, the UDP receive buffer, or an idle timeout on the path to the PBX. Each one has a symptom that you can check for, so change only the setting whose symptom you see.

### Raise the open-file limit

Every app with an open connection takes one open file, and Linux limits how many a process can have. When the limit is reached, new apps can't connect. pgw tells you at startup when the limit is lower than `app_max_connections` plus 1,000:

```text
time=2026-11-16T02:53:19.853+03:00 level=WARN msg="open-file limit below app_max_connections; raise LimitNOFILE or lower app_max_connections" limit=61440 app_max_connections=250000 headroom=1000
```

**Step 1. Set the limit in the unit**

Set the limit in the `[Service]` section of the systemd unit. The unit in [Run pgw under systemd](https://docs.pgw.sipmicro.services/deploy/systemd) already has this line.

```ini
LimitNOFILE=1048576
```

**Step 2. Restart pgw**

```bash
sudo systemctl daemon-reload
sudo systemctl restart pgw
```

**Step 3. Check the limit**

```bash
grep 'open files' /proc/$(pidof pgw)/limits
```

The log no longer shows the warning.

### Raise the UDP receive buffer

From a PBX that uses UDP, pgw receives every call and every registration answer on one socket. A burst, such as when the PBX restarts and many devices register again, can overflow that socket's buffer, and the kernel silently drops what doesn't fit. The symptom is calls and registrations that time out during busy moments.

A PBX that uses TCP doesn't have this problem, so you can set the upstream's `transport` to `tcp` instead of doing these steps.

**Step 1. Check for drops**

```bash
netstat -su | grep -i 'receive buffer errors'
```

A count that grows means that the buffer is too small.

**Step 2. Raise the buffer**

Set the default and the maximum receive buffer. Start with 4 MiB.

```bash
printf 'net.core.rmem_default = 4194304\nnet.core.rmem_max = 4194304\n' | sudo tee /etc/sysctl.d/90-pgw.conf
sudo sysctl --system
```

**Step 3. Restart pgw**

pgw's socket gets the new default when pgw starts.

```bash
sudo systemctl restart pgw
```

### Keep the path to the PBX open

Firewalls and NAT devices forget a connection that stays silent. Typical limits are 30 seconds for UDP through a NAT, and several minutes for TCP through a cloud firewall. If a firewall or NAT device forgets the path between pgw and the PBX, the PBX's next call doesn't arrive, and nothing in either log says why.

pgw prevents this by itself. It sends each upstream an OPTIONS request every `keepalive_seconds`, 30 by default, which keeps the path open. The answer also feeds the metric `pgw_upstream_up`, so you see when the PBX stops responding. Follow these rules for `keepalive_seconds`:

- Keep the keepalive on when a NAT, a firewall, or a cloud network sits between pgw and the PBX.
- Set `keepalive_seconds` below the shortest idle limit on the path.
- Set it to `0` only when pgw and the PBX share a network without such devices, or when you don't want the PBX to log every OPTIONS.
