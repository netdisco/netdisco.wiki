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

## What gets changed

Every column in the catalogue gets one fixed treatment. A column or table that nobody has classified is scrubbed or dropped by default, so site-local tables, `custom_fields` and future schema changes are covered.

Identifiers use keyed one-to-one mappings, not hashes, so two different values can never collide and the output still looks like real data. Each value maps the same way wherever it appears, so `device.ip`, `device_ip.alias`, `node.switch` and `topology` still join.

| Treatment | Applies to |
| --- | --- |
| IP addresses: Crypto-PAn, which keeps subnet relationships | Every `inet` and `cidr` column |
| MAC addresses: a keyed 48-bit permutation that outputs valid MACs | Every `macaddr` column |
| Identifiers stored as text: a keyed permutation keeping length and shape | `device.serial`, `device_module.serial`, `chassis_id`, `remote_id`, `remote_serial`, `snmp_engineid`, `admin.device_key` |
| DNS names: each part between the dots mapped the same way everywhere | All `dns` columns and `remote_dns` |
| Free text: embedded IPs and MACs mapped as above, every other word replaced the same way everywhere, keeping its shape | Device names, locations, contacts and descriptions; port and VLAN names; SSIDs; NetBIOS names and 802.1X usernames; logs |
| Blanked: secrets | SNMP communities, password hashes, API tokens |
| Dropped tables | `device_browser`, `snmp_object`, `sessions` |
| Kept as is | Interface names, port types and speeds, models, vendors, OS versions, lookup tables |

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
6. **Is an `xt/` test acceptable** that fails whenever a schema migration adds a column without classifying it? It's the main thing keeping the export safe over time.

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
