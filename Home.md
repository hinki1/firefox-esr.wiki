This is a modified version of Mozilla's Firefox Browser, based on Debian's firefox-esr git repository git://anonscm.debian.org/pkg-mozilla/iceweasel.git

This Firefox allows to define exceptions for ANY certificate.

### Why?
About 300 CAs are hard coded. Disabling them excludes you from all major web sites, since HSTS and HKPK prevent certificate exceptions.

### Modifications
- ignore HSTS and HKPK