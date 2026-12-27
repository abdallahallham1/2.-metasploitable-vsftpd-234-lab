# Metasploitable 2 - vsftpd 2.3.4 Backdoor Lab

A controlled penetration-testing exercise demonstrating the identification and exploitation of the vsftpd 2.3.4 backdoor associated with **CVE-2011-2523**.

## Result

- Identified `vsftpd 2.3.4` on TCP/21 with Nmap.
- Used the Metasploit module `exploit/unix/ftp/vsftpd_234_backdoor`.
- Opened Meterpreter Session 1 from Kali (`192.168.184.130`) to Metasploitable (`192.168.184.129`).
- Verified root-level access with `getuid`, `whoami`, and `id` (`uid=0(root) gid=0(root)`).

## Repository Contents

- [`REPORT.pdf`](REPORT.pdf) - formatted lab report.
- [`REPORT.md`](REPORT.md) - full Markdown version of the report.
- [`evidence/`](evidence/) - folder for terminal screenshots you add before publishing.

## Lab Scope

This work was performed in an isolated VMware training environment against an intentionally vulnerable Metasploitable 2 VM. The assessment focused on the FTP service on TCP/21. Additional services discovered by Nmap are documented but were not tested.

## Key Environment Details

| Role | Address / details |
|---|---|
| Kali Linux (attacker) | `192.168.184.130` |
| Metasploitable 2 (target) | `192.168.184.129` |
| Target OS | Ubuntu 8.04, Linux `2.6.24-16-server`, `i686` |
| Service | `vsftpd 2.3.4`, TCP/21 |
| CVE | `CVE-2011-2523` |

## Disclaimer

For education and authorized lab use only. Do not test systems without explicit permission.
