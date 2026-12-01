# Security Policy — XP Paint

## Reporting
Do not include private artwork, personal data, credentials or exploitable details in public Issues. If private vulnerability reporting is enabled in the Security tab, use it; otherwise begin with a non-sensitive summary.

## Local-first data
Drawings are intended to remain on the device unless the user exports or shares them. Do not introduce uploads, analytics or remote storage without clear user consent and documentation.

## Native bridge
Changes to Capacitor plugins, Android file saving, URI handling or JavaScript bridge methods should be reviewed and tested on a real device. Validate file names, MIME types and destination paths.

## Scope
CI build success does not replace physical-device testing or a formal security audit.
