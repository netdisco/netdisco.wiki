# Anonymised database export for Netdisco

Oct 19, 2026 · @ollyg

Proposal: a command that turns a copy of a user's Netdisco database into one they can safely send to a developer, with every IP address, MAC address, serial number and free-text identifier replaced consistently. Feedback wanted: is it worth building?

## Why

When a user hits a bug that depends on their data, the fastest fix is often a copy of their database. Today they can't send one without handing over end users' MAC and IP addresses, hostnames, usernames and SNMP communities.

The scenario this proposal covers:

- The user runs one command on their own Netdisco server and gets an anonymised dump file.
- Their live database is never modified, and the secret key never leaves their server.
- The developer restores the dump read-only, to browse it in the web UI or query it. It is never used for discovery or polling.

Success means the developer can reproduce data-dependent bugs (joins, topology, reports, port sorting, rendering) while the dump holds nothing that identifies a person or exposes a credential.

## Is it anonymous?

On the user's server the output is pseudonymised data, but in the developer's hands it can count as anonymous, provided the developer never gets the key and the free-text fields are scrubbed too.

- **For the user it stays personal data.** The mapping is consistent and keyed, so whoever holds the key can rebuild it. The ICO says pseudonymised data "is personal data in the hands of someone who holds the additional information".
- **For the developer it may not be.** The ICO also says that pseudonymised data shared without the additional information "may be anonymous information in their hands". The EU Court of Justice took the same view in EDPS v SRB (C-413/23 P, 4 September 2025): strongly pseudonymised data can be personal data for the sender but not for a recipient who has no reasonable means to re-identify.

The people being protected are those on the user's network. The developer will know which organisation sent the dump, and that's fine.

## How it would work

It is a one-off export on the user's server, not a store-phase worker hook.

1. On first run, generate a random 256-bit key and save it in the user's Netdisco home. It never goes into the dump.
2. Read the Postgres catalogue to find every table and column, and look up each one's treatment.
3. Stream each table out with `COPY ... TO STDOUT`, rewrite the values in transit, and write them out alongside the `pg_dump --schema-only` output as one dump file.
4. The user sends the file. The developer restores it into an empty database.

The same key gives the same output on every run, so a user can send a fresh dump later and it lines up with the last one. Another installation, with its own key, produces completely different values.

## Phase 1: IP, MAC and serial

Each mapping is a keyed one-to-one permutation, not a hash. Two different inputs can never produce the same output, so collisions can't happen, and the output still looks like real data.

A truncated hash would not work. The `inet` type forces IPv4 output down to 32 bits, where there is a 50% chance of a collision by about 77,000 distinct addresses, and each collision silently merges two hosts.

| Value | Mapping | Keeps |
| --- | --- | --- |
| IPv4 / IPv6 | Crypto-PAn (Xu, Fan, Ammar, Moon, 2002), the standard keyed scrambler for anonymising network traces | Prefix relationships: two addresses sharing their first *k* bits still share exactly *k* bits, so subnets, device aliases and the nodes behind each router still line up. For `cidr` values, map the network address and zero the host bits. |
| MAC | 48-bit keyed permutation (an HMAC-SHA256 Feistel network, or NIST FF1) | A valid MAC. Optionally the vendor prefix (OUI) and the multicast and locally-administered bits. Special values pass through: all zeros, broadcast, VRRP and HSRP. |
| Serial number | Keyed permutation per character class | Length and shape: digits stay digits, letters stay letters, punctuation stays put. For example, `FOC1234X5YZ` could become `KTR8071B2QM`. |

The phase 1 mappings are applied to every `inet`, `cidr` and `macaddr` column found in the catalogue (about 27 tables today), plus `device.serial` and `device_module.serial`. A value maps the same way wherever it appears, so `device.ip`, `device_ip.alias`, `node.switch`, `topology` and `admin.device` all still join.

## Phase 2: every other column

Phase 2 doesn't try to recognise names inside text. Every text column, about 150 today, gets a fixed treatment, and any column or table nobody has classified is scrubbed or dropped by default.

Because the classification is read from the live catalogue, site-local tables, `custom_fields` and future schema changes are covered automatically. An `xt/` test fails when a migration adds a column without classifying it.

| Treatment | Columns (examples) |
| --- | --- |
| Drop the table | `device_browser` (raw SNMP walks, where IPs and MACs can be stored as hex or raw bytes), `snmp_object` (very large, and can be rebuilt locally), `sessions` |
| Blank: secrets | `community.*`, `device.snmp_comm`, `users.password`, `users.token` |
| Phase 1 mapping, stored as text | `device.chassis_id`, `device_port.remote_id`, `device_port_properties.remote_serial`, `device.snmp_engineid`, `admin.device_key`, IP keys in `node_ip.seen_on_router_*` |
| Map each part of a DNS name | All `dns` columns and `remote_dns`. Each part between the dots maps the same way everywhere, so `bobs-laptop.hr.example.ac.uk` keeps its structure and hosts in one domain still share a suffix. |
| Scrub free text, keeping its shape | `device.name`, `location`, `contact`, `description`; `device_port.name`; `device_vlan.description`; all `ssid` columns; `vtp_domain`; `node_nbt.*`; `pae_authsess_user`; `users.fullname`, `note`; `node_monitor.why`, `cc`; `log`, `details`, `subaction` |
| Keep: technical values | `port`, `type`, `duplex`, `speed`, `model`, `vendor`, `os`, `os_ver`, power and PoE status; lookup tables `oui`, `manufacturer`, `product`, `statistics` |

Scrubbing works in two passes:

1. IPs, MACs and serials found inside the text get the same phase 1 mapping, so `uplink to 10.1.1.1` still points at the right device.
2. Every remaining word becomes a keyed substitute of the same length and character types, keeping the punctuation. The same word always maps to the same substitute, so a VLAN name repeated across 200 switches still matches.

## Implementation notes

The proposal is to write it in Python, in the existing `share/python/netdisco` package, which already depends on `sqlalchemy`, `psycopg` 3, `cryptography` and `pyyaml`. No new dependencies are needed.

- **Config:** a small `bin/` Perl launcher loads `App::Netdisco::Configuration`, which already exports the resolved `PG*` environment variables, then runs the Python code. That reuses the existing handling of `deployment.yml`, the `NETDISCO_DB_*` overrides, the port folded into the host, tenants and old-style `plugins.DBIC` connection strings, rather than reparsing YAML in Python.
- **Crypto-PAn:** about 30 lines on top of AES from `cryptography`, extended to 128 bits for IPv6. The Python [yacryptopan](https://pypi.org/project/yacryptopan) package is a reference to check output against. There is also a Perl port, [IP::Anonymous](https://metacpan.org/pod/IP::Anonymous), but it is IPv4-only and dates from 2005.
- **Short values:** NIST FF1 requires a domain of at least 1,000,000 values, which a short serial number doesn't have. An HMAC-based Feistel network with cycle-walking handles any length.
- **Speed:** Crypto-PAn costs 32 AES operations per IPv4 address and 128 per IPv6 address. The other permutations cost about 8 HMACs per value. Each mapping is calculated once and then reused (values repeat heavily across tables), so even a large install should take minutes at most.
- **Why stream rather than update in place:** updating a copy with `UPDATE` would hit primary and unique keys mid-permutation, because Postgres checks a non-deferrable unique constraint row by row. Rewriting the `COPY` stream avoids that and never writes to the live database.

## Limits

The tool protects the people on the user's network. It does not hide the organisation, and it can't protect against a user who sends their key along with the dump.

- **What's kept leaks a little.** Keeping prefix relationships shows the network's shape. A developer who knows some of the user's real addresses, such as a public range, could line up prefixes. Keeping the MAC vendor prefix reveals which vendors are in use.
- **The network's shape stays.** Device counts, models, VLAN numbers, topology and timestamps are untouched. That is deliberate, since they're what makes the dump useful.
- **Technical-looking columns can hold custom text.** Some sites write their own text into `device.description` (sysDescr) or `device_port.descr`. Scrubbing those costs debugging value, so it's a judgement call.
- **Some text bugs get harder to reproduce.** A bug in how port descriptions are parsed or rendered (Unicode, odd characters) may disappear once the text is scrubbed. Keeping length and character types reduces this but won't remove it.
- **IPv6 support is less mature.** Crypto-PAn's IPv6 extensions are implemented in several libraries, but I found no formal security analysis of them.

## Questions for Netdisco developers

Please answer in comments on this doc.

1. **Is it worth building?** Have you wished you had a user's database to debug a problem? Roughly how often?
2. **What would you debug with it?** Joins and topology, reports, port sorting, text rendering or something else? The answer decides which borderline columns stay readable.
3. **Should the MAC vendor prefix stay readable?** It helps with vendor-specific bugs but reveals what hardware the user runs.
4. **What happens to the `users` table?** One option is to drop every row and add one known dummy admin, so the developer can log in to the web UI.
5. **Where should the command live?** As a `netdisco-do` action, or as its own script in `bin/`?
6. **Is an `xt/` test acceptable** that fails whenever a schema migration adds a column without classifying it? It's the main thing keeping phase 2 safe over time.

## Sources

- [ICO: Introduction to anonymisation](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/anonymisation/introduction-to-anonymisation/)
- [ICO: Pseudonymisation](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/anonymisation/pseudonymisation/)
- [Bird & Bird: The SRB decision](https://cm.twobirds.com/en/insights/2025/eu-the-srb-decision-a-new-era-for-personal-data-and-data-processing-agreements)
- [Jones Day: CJEU clarifies scope of personal data in EDPS v SRB](https://www.jonesday.com/de/insights/2025/09/cjeu-clarifies-scope-of-personal-data-in-edps-v-srb-decision)
- [Crypto-PAn (Wikipedia)](https://en.wikipedia.org/wiki/Crypto-PAn)
- [cryptopANT (USC/ISI)](https://ant.isi.edu/software/cryptopANT/man.html)
- [yacryptopan (PyPI)](https://pypi.org/project/yacryptopan)
- [IP::Anonymous (MetaCPAN)](https://metacpan.org/pod/IP::Anonymous)
- [Crypt::FPE::FF1 (MetaCPAN)](https://metacpan.org/dist/Crypt-FPE-FF1/view/README.md)
