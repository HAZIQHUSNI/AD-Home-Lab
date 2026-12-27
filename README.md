# Active Directory Home Lab with Splunk

A small domain environment for learning how attacks appear in logs. Built by following the MyDFIR Active Directory project tutorial.

## Objective

- Set up a Windows domain and collect its logs in Splunk
- Run a brute force test from Kali Linux against my own lab machine
- Find the traces of that activity in Splunk

## Lab setup

Virtualisation: Oracle VirtualBox
Network: NAT network `AD-Project` (192.168.10.0/24)

| VM | Role |
| --- | --- |
| ADDC01 | Active Directory domain controller |
| Windows | Domain client (target) |
| Splunk | SIEM that collects the logs |
| Kali | Attacker machine |

![Network diagram of the lab](images/network-diagram.png)

## What I configured

- Domain `mydfir.local` on ADDC01, with HR and IT organisational units and a user in each
- Windows client joined to the domain
- Log forwarding from the Windows machines to Splunk (Splunk Universal Forwarder)

## Test and findings

**RDP brute force:** I used Crowbar on Kali with a small password list against the `jsmith` account on the Windows client (Machine-Target).

| What I searched in Splunk | What it showed |
| --- | --- |
| `index=endpoint EventCode=4625 jsmith` | Repeated failed logons for `jsmith` |
| `index=endpoint EventCode=4624 jsmith` | Successful network logon from `kali` (192.168.10.250) |

Many failures followed by a success from the same source is a strong sign of a brute force attack.

## Screenshots

### Lab virtual machines

![Lab virtual machines](images/01-virtual-machines.png)

### HR organisational unit

![HR organisational unit](images/02-ad-hr-ou.png)

### IT organisational unit

![IT organisational unit](images/03-ad-it-ou.png)

### Brute force test from Kali (password hidden)

![Brute force test from Kali (password hidden)](images/04-kali-bruteforce.png)

### Failed logons in Splunk (Event ID 4625)

![Failed logons in Splunk (Event ID 4625)](images/05-splunk-4625-failed.png)

### Successful logon from Kali (Event ID 4624)

![Successful logon from Kali (Event ID 4624)](images/06-splunk-4624-success.png)

## Next steps

- Run Atomic Red Team tests and check what Splunk detects

_All testing was done on my own isolated lab machines._
