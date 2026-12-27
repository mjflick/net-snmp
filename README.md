# net-snmp

Asks switches, routers, printers, power supplies and servers through SNMP from a [Strada](https://github.com/strada-lang/strada-lang) program:
versions 1, 2c and 3 (signed and encrypted), single values, tables, writing, traps and informs. After Perl's Net::SNMP. Nothing to install.

```bash
pacco add net-snmp
```

```strada
use lib "pacco_modules";
use Net::SNMP;

func main() int {
    my ($snmp, $error) = Net::SNMP->session(-hostname => "127.0.0.1", -version => "2c", -community => "public");
    if (!defined($snmp)) { die($error . "\n"); }
    my $names = $snmp->get_table(-baseoid => "1.3.6.1.2.1.2.2.1.2");     # the names of the interfaces
    if (!defined($names)) { say($snmp->error()); return 1; }
    foreach my str $oid ($snmp->var_bind_names()) { say($names->{$oid}); }
    return 0;
}
```

Version 3:

```strada
use lib "pacco_modules";
use Net::SNMP;

func main() int {
    my ($snmp, $error) = Net::SNMP->session(
        -hostname => "127.0.0.1", -version => 3, -username => "watcher",
        -authprotocol => "sha256", -authpassword => "correct horse",
        -privprotocol => "aes", -privpassword => "battery staple"
    );
    say(defined($snmp) ? "connected" : $error);
    return 0;
}
```

The comments at the top of `lib/Net/SNMP.strada` are the reference (`stradadoc lib/Net/SNMP.strada`); they also list the differences from Perl.

## Limits

- OIDs are numbers; there are no MIB files and no names.
- One request after the other (no callbacks); UDP only.
- It sends traps (versions 1 and 2c) and informs, and does not receive any.
- For version 3: MD5, SHA-1, SHA-2; DES and AES. No 3DES, and not the way some Cisco devices make AES keys of 192 and 256 bits.

## Tested against

Net-SNMP 5.9 (`snmpd` and `snmptrapd`): all three versions, all 30 combinations of hash and cipher, whole trees compared with `snmpwalk`.
No real network device was at hand. The tests do this again where `snmpd` is installed; the others need nothing.
