# firewalld

A [fettle](https://fettleops.sh) package for firewalld, the firewall of Fedora
and of Red Hat Enterprise Linux and its rebuilds: the `firewall` role sets a
host's firewall up whole, and the kinds it is made of, `allowService`,
`allowPort`, `zone` and the others below, are there for roles that open a port
of their own.

firewalld keeps two configurations, the running one and the permanent one it
loads when it starts. Every resource here reads both and makes both as
declared, so a rule in only one of them shows in the plan as a change, and
nothing is lost at a reload or a reboot. A change that would shut out the SSH
login fettle works through is refused (see [The SSH login](#the-ssh-login)).

## Using it

Name the package in your project's `fettle.hocon`, and record it with
`fettle get`:

```hocon
dependencies {
  firewalld { git = "github.com/fettleops/firewalld", version = "0.1.0" }
}
```

```fettle
import firewalld.{allowService, firewall, ZoneRules}

/* The web server opens its own services, beside the firewall role's. */
role webServer()
  package "nginx"
  allowService "http"
  allowService "https"

group web
  host web1 at "203.0.113.10"

apply web as h ->
  firewall(
    closed = ["cockpit", "mdns"],
    // The monitoring network reaches the Prometheus node exporter.
    zones = [
      ZoneRules(
        "monitoring",
        sources = ["10.0.0.0/8"],
        allowed = ["9100/tcp"],
      ),
    ],
  )
  webServer()
```

The first run on web1 installs firewalld, lets SSH in through the `public`
zone, makes a zone for the monitoring network that lets it reach port 9100,
starts firewalld and enables it at boot, opens the web server's services, and
closes `cockpit` (the web console, which Rocky Linux and AlmaLinux leave open)
and `mdns` (which Fedora does). This example is the project in `examples/web`,
which uses the package from this repository with
`firewalld { path = "../.." }`; `fettle check` there checks it.

## The firewall role

```fettle
role firewall(
  allowed: [string] = [],
  closed: [string] = [],
  ssh: string? = "ssh",
  zone: string = "public",
  zones: [ZoneRules] = [],
  services: [ServicePorts] = [],
  present: bool = true,
)
```

| Parameter | Default | Meaning |
|---|---|---|
| `allowed` | `[]` | Services (`https`) and ports (`8080/tcp`) let in through `zone` |
| `closed` | `[]` | Services and ports taken out of `zone` |
| `ssh` | `"ssh"` | The service or port that keeps SSH open, added first; `none` adds none |
| `zone` | `"public"` | The default zone, which `allowed`, `closed` and `ssh` are rules of |
| `zones` | `[]` | Other zones, each with its sources, interfaces and rules |
| `services` | `[]` | Services of the host's own, for `allowed` to name |
| `present` | `true` | `false` stops the firewall |

An entry with a `/` is a port or a range of ports; any other is the name of a
service, as `firewall-cmd --get-services` lists them. What is dropped from
`allowed` stays open on the host: move it to `closed` to shut it. A service or
port that was never open is already closed.

`ZoneRules` is a zone beside the default one:

| Field | Default | Meaning |
|---|---|---|
| `name` | — | The zone, made if it is missing |
| `sources` | `[]` | Networks and addresses whose traffic it takes (`10.0.0.0/8`) |
| `interfaces` | `[]` | Network interfaces whose traffic it takes (`eth1`) |
| `allowed` | `[]` | Services and ports let in through it |
| `target` | `"default"` | What happens to other traffic (see `zone`) |
| `masquerade` | `false` | `true` turns masquerading on; `false` leaves it as it is |
| `description` | `none` | A description, one line |

`ServicePorts` is a service: its `name`, its `ports` and a `description`.

```fettle
firewall(
  allowed = ["https", "myapp"],
  services = [ServicePorts("myapp", ["9000/tcp"], "The app's own API")],
)
```

On every run, in this order, the role:

1. installs the `firewalld` package. Debian starts a service as its package is
   installed, before it has any rules, so there the unit is masked first, and
   unmasked in step 7; `netbase` is installed too, whose `/etc/protocols`
   firewalld needs;
2. defines `services` and `zones`, and reloads firewalld, once, if it is
   running and one of them is new or changed;
3. adds the `ssh` rule, then each of `allowed`;
4. adds each zone's rules, then binds its sources and interfaces to it;
5. makes `zone` the default zone;
6. checks, where firewalld is not running yet, that these rules let the SSH
   login in;
7. starts the `firewalld` service and enables it at boot;
8. takes out what `closed` names.

On a first run firewalld is not running, and steps 2 to 5 write its permanent
configuration with `firewall-offline-cmd`. It then starts with every rule in
place, so there is no moment when it runs without the one for SSH.

A plan does not foresee the reload of step 2, as it is only worked out once the
definitions are in place; the run reports it as `changed loaded definitions`.

With `present = false` the role stops and disables the `firewalld` service, so
the host filters nothing. The package and the configuration stay, and
`present = true` puts the same firewall back.

## The SSH login

Before each change, the package works out whether the firewall, with the change
made, still lets in the SSH connection fettle is using, by its source address
and the port sshd answers it on. A change that would close it is refused, with
nothing touched, and the resource fails:

```text
refused: the declared firewall would close port 22 to this SSH login, from 203.0.113.5 in zone public; allow it there first
```

The same check runs before every reload and before a stopped firewalld is
started. It finds the zone the login falls in (by its source, then its
interface, then the default zone), and reads that zone's target, services,
ports, protocols, port forwards and rich rules, ipsets included. It does not
read firewalld's policies, its direct rules, or rules on hardware addresses. A
run that does not come over SSH (`--local`) is not checked.

Where sshd listens on another port, give that port: `ssh = "2222/tcp"`. To move
sshd, let the new port in first, and close the old one in a later run, over a
login on the new port.

## The kinds

Every kind but `defaultZone`, `loaded` and `loginOpen` takes `present = false`,
which removes what the title names. A rule that gives no `zone` is a rule of
`public`, whatever the host's default zone is, and comes after the `zone`
resource of its zone where the program declares one.

### allowService, allowPort

```fettle
allowService "https"
allowPort "60000-61000/udp"
allowPort "5432/tcp"
  zone = "internal"
allowService "cockpit"
  present = false
```

| Field | Default | Meaning |
|---|---|---|
| title | — | A service's name; a port or a range with its protocol, `tcp`, `udp`, `sctp` or `dccp` |
| `zone` | `"public"` | The zone it is let in through |

firewalld joins ports into ranges, so `8081/tcp` is in place where the zone has
`8080-8090/tcp`. Removing it from a running firewalld splits the range.

### richRule

```fettle
richRule "rule family=ipv4 source address=192.0.2.7 drop"
```

| Field | Default | Meaning |
|---|---|---|
| title | — | A rule in firewalld's rich language (`firewalld.richlanguage(5)`) |
| `zone` | `"public"` | The zone it is a rule of |

### zoneSource, zoneInterface

```fettle
zoneSource "10.0.0.0/8"
  zone = "internal"
zoneInterface "eth1"
  zone = "internal"
```

| Field | Default | Meaning |
|---|---|---|
| title | — | An address, a network or an ipset (`ipset:name`); an interface's name |
| `zone` | — | The zone its traffic belongs to |

Each belongs to one zone: one bound to another is moved. Let in what the zone
needs before binding to it.

### masquerade

```fettle
masquerade "external"
```

The title is the zone. Traffic routed out through it leaves with the host's own
address.

### forwardPort

```fettle
forwardPort "443/tcp"
  toPort = "8443"
forwardPort "2222/tcp"
  toAddress = "10.0.0.20"
  toPort = "22"
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The port traffic comes in on, with its protocol |
| `toPort` | `""` | The port it is sent to; the same one where not given |
| `toAddress` | `""` | The host it is sent to; this one where not given |
| `zone` | `"public"` | The zone the traffic comes in through |

One of `toPort` and `toAddress` is needed. A port is forwarded to one place: a
changed `toPort` replaces the forward there was.

### defaultZone

```fettle
defaultZone "internal"
```

The zone of every source and interface bound to none. Let SSH in through it
first; a default zone that would shut the login out is refused.

### zone

```fettle
zone "internal"
  target = "DROP"
  description = "The private network"
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The zone, made if it is missing |
| `target` | `"default"` | What happens to traffic no rule matches: `default` (refused, pings answered), `ACCEPT`, `DROP` or `REJECT` |
| `description` | `none` | A description, one line; `none` leaves what there is |
| `reload` | `true` | `false` leaves the reload to `loaded` |

With `present = false` the zone is deleted, its rules with it. firewalld does
not delete the zones it ships (`public`, `internal`, `drop` and so on), and the
run then fails with its message.

### serviceDefinition

```fettle
serviceDefinition "myapp"
  ports = ["9000/tcp"]
  description = "The app's own API"
allowService "myapp"
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The service, made if it is missing |
| `ports` | `[]` | Its ports, with their protocols |
| `protocols` | `[]` | IP protocols without ports (`gre`) |
| `includes` | `[]` | Other services it takes in |
| `description` | `none` | A description, one line; `none` leaves what there is |
| `reload` | `true` | `false` leaves the reload to `loaded` |

The service has exactly the ports, protocols and includes declared: one taken
out of the program is taken out of it. Declare the service before the
`allowService` that names it.

### loaded

firewalld takes a new, changed or deleted zone or service into its running
configuration only by a reload, which keeps open connections. A `zone` or
`serviceDefinition` reloads firewalld itself when it changes something. Where a
program declares several, give each `reload = false`, and one `loaded` after
them, before the rules that name them, reloads once for all:

```fettle
val internal = zone "internal"
  reload = false
val myapp = serviceDefinition "myapp"
  ports = ["9000/tcp"]
  reload = false
loaded "definitions"
  on internal, myapp -> reload
allowService "myapp"
  zone = "internal"
```

It compares the two configurations and reloads only if they differ. The trigger
puts the reload in the plan, and covers a zone or service that is deleted, as
removals come after everything else. The title is only a name. A reload drops
rules that are only in the running configuration, such as those added by hand
without `--permanent`.

### loginOpen

```fettle
val login = loginOpen "ssh"
service "firewalld"
  running = true
  enabled = true
  after login
```

It changes nothing: where firewalld is stopped, it fails if the permanent
configuration does not let the SSH login in, and a service that comes `after`
it is then not started. The title is only a name. The `firewall` role has one.

## Distributions

Tested on Fedora 44 (firewalld 2.4), Rocky Linux 9 (1.3) and Debian 12 (1.3),
each with systemd and the nftables backend. Red Hat Enterprise Linux 9,
AlmaLinux 9 and CentOS Stream 9 have the packages Rocky Linux does. On Ubuntu,
whose own firewall is ufw, the role installs firewalld as on Debian, but it has
not been tested there; do not run both.

## License

ISC; see [LICENSE](LICENSE).
