# Active Directory Threat Hunting Lab

[Español](README.md) · [English](README.en.md)

In my own controlled, authorized Active Directory lab, I investigated three security signals in Splunk involving LSASS, Kerberos, and SharpHound. I built the environment in VirtualBox, configured log forwarding with Sysmon and Splunk Universal Forwarder, and wrote SPL searches and Sigma rules based on historical observations. The work covers log ingestion, Windows event triage, detection design, and hardening checks.

The screenshots were sanitized to protect sensitive data. The captions identify continuous crops, composites made from regions of the same screenshot, and the use of privacy masks.

## Lab architecture

```mermaid
flowchart LR
    subgraph Lab["VirtualBox NAT Network 10.10.10.0/24"]
        WS["Workstation<br/>10.10.10.20"]
        DC["DC01<br/>10.10.10.10"]
        SOC["Ubuntu-SOC<br/>10.10.10.30"]
        WS -->|"LDAP / Kerberos"| DC
        WS -->|"Sysmon via Universal Forwarder · TCP 9997"| SOC
        DC -->|"Windows Security via Universal Forwarder · TCP 9997"| SOC
    end
```

| Asset | IP | Documented role |
| --- | --- | --- |
| DC01 | `10.10.10.10` | Windows Server 2022 Core, AD DS and DNS for `tecno.local` |
| Workstation | `10.10.10.20` | Domain-joined Windows 10 Pro, Sysmon and Splunk Universal Forwarder |
| Ubuntu-SOC | `10.10.10.30` | Ubuntu Server, Splunk Enterprise, TCP receiver on `9997` and index `ad_lab` |

The NAT Network allows internal communication and can allow outbound traffic. The [architecture notes](architecture/lab-topology.md) describe the documented flows and their limits.

## 1. Infrastructure and BadBlood

After populating the directory with BadBlood, the counts showed 2,492 users, 547 groups, 223 organizational units, and 101 computers. These were the directory totals at that point. A breakdown by origin is pending.

![Active Directory counts for users, groups, organizational units, and computers](screenshots/01-infra-recuentos-directorio.png)

*Composite of four regions from a single screenshot of the directory counts.*

## 2. Ingestion and telemetry

Splunk Enterprise 10.4.2 received events from the workstation's Sysmon Operational channel and DC01's Security log in `ad_lab`. The 61 events are the results of the historical search in the screenshot, whose details include the Sysmon Operational channel. Forwarder versions, add-ons, and the effective `useACK` setting remain unconfirmed.

![Historical Splunk search showing 61 events and the Sysmon Operational channel](screenshots/07-telemetry-splunk-sysmon-operational.png)

*Composite of two regions from a single screenshot. The query and event details were excluded.*

![Sysmon installer showing schemas 4.50 and 4.91 and service startup messages](screenshots/08-telemetry-instalacion-sysmon.png)

*Continuous crop of the installation. It shows schema 4.50 for the loaded file, Sysmon schema 4.91, and driver and service startup.*

SwiftOnSecurity was the documented configuration baseline. The [Sysmon fragment](configs/sysmon_lsass_rule.xml) illustrates a `ProcessAccess` include rule. The [configuration notes](configs/README.md) cover the deployed XML and integration status.

## 3. Controlled emulation

During *Assume Breach* I used a standard domain session for SharpHound and Rubeus. For the separate Mimikatz test, I signed out and used a domain administrator account I had controlled since setting up AD. The session change and preexisting privileges are recorded as direct author confirmation. Historical evidence corroborates LDAP activity, AS-REP responses, and the elevated console used for the LSASS test. Authentication material remains private.

![SharpHound reports 3,603 processed objects and collection completion](screenshots/09-redteam-sharphound-salida-consola.png)

*Composite of two lines from the same console. The count is progress reported by SharpHound. Counting unique accounts or measuring coverage requires further evidence.*

![SharpHound ZIP listing with seven JSON file types](screenshots/10-redteam-sharphound-listado-zip.png)

*Continuous crop with a mask over filename prefixes. The listing establishes the seven file types. Their contents still need verification.*

## 4. Investigations and detections

| Investigation | Documented activity | Observed events or results | Structural validation and conversion | Pending empirical test |
| --- | --- | --- | --- | --- |
| LSASS · [T1003.001](https://attack.mitre.org/techniques/T1003/001/) | Separate exercise with preexisting administrative privileges | Historical search showing `EventCode=10` and three events | [Experimental Sigma](detections/lsass_process_access.yml) · SPL generated | Test the rule and the [lab SPL](queries/lsass_access.spl) against events with process access fields |
| AS-REP Roasting · [T1558.004](https://attack.mitre.org/techniques/T1558/004/) | AS-REP responses from the standard session | Security 4768 and separate RC4 and AES256 samples | [Experimental Sigma](detections/asrep_roasting_rc4.yml) · SPL generated | Test the rule and the [lab SPL](queries/asrep_roasting.spl) with RC4 and `PreAuthType=0` on the same event |
| SharpHound · [T1087.002](https://attack.mitre.org/techniques/T1087/002/) | LDAP collection and output file listing | A visible `SharpHound.exe` row in the historical Sysmon 1 search | [Experimental Sigma](detections/sharphound_enumeration.yml) · SPL generated | Test the rule and the [lab SPL](queries/sharphound_enumeration.spl), including the new Sysmon 11 branch |

Sigma CLI reported zero rule or condition errors and five warnings. Four concern specific Sysmon sources and one concerns the numeric string in `PreAuthType`. It converted all three rules to SPL. The [detection notes](detections/README.md) explain those decisions, the local filters, and the coverage limits.

### LSASS process access

The crop retains the event code and visible result count. Identifying the target process or attributing the events to Mimikatz requires additional fields. Windows and security software also generate legitimate access to LSASS.

![Splunk search showing EventCode 10 and three events](screenshots/05-blueteam-sysmon-acceso-lsass.png)

*Composite of two regions from the same screenshot. It retains the visible filter and result count.*

### Kerberos

The screenshots show separate samples. One shows `PreAuthType=2` and AES256 `0x12`. The other shows RC4 `0x17`. Confirming RC4 together with `PreAuthType=0`, or establishing a downgrade, requires additional evidence.

![Kerberos sample with PreAuthType 2 and AES256 encryption 0x12](screenshots/02-blueteam-kerberos-referencia-aes256.png)

*Continuous crop of two columns from the reference sample.*

![TicketEncryptionType column with RC4 0x17 rows](screenshots/06-blueteam-kerberos-rc4-historico.png)

*Continuous crop of the RC4 sample, separate from the AES256 reference.*

### SharpHound

The row retains a visible `SharpHound.exe` match in `CommandLine`. The event code is outside the crop. The Sysmon 11 branch requires file creation telemetry and can miss custom filenames.

![Historical Splunk result with SharpHound.exe visible in CommandLine](screenshots/11-blueteam-sharphound-resultado-historico.png)

*Composite of regions from a single screenshot, with masks over the path and other values.*

## 5. Hardening

After the AD change, the query returned zero users with `DoesNotRequirePreAuth` in the queried scope. Verification against subsequent 4768 events is pending.

![Query showing a zero count for DoesNotRequirePreAuth after the change](screenshots/03-remediation-preautenticacion-recuento-posterior.png)

*Composite of regions from one screenshot showing the queried property and the count.*

The evidence records a change of `RunAsPPL` to `1` and an access-denied message in a later attempt. Linking that failure to LSA Protection requires verifying that LSASS started protected and checking the attempt context, for example with WinInit 12. Credential Guard was outside this Windows 10 exercise. [LSA Protection](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) · [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure)

![RunAsPPL registry value set to 1 with confirmation of the operation](screenshots/04-remediation-lsa-runasppl-ajuste.png)

*Composite of regions from one screenshot showing the value and confirmation.*

![Console showing access denied in a later Mimikatz attempt](screenshots/12-remediation-intento-posterior-denegado.png)

*Continuous crop with masks over the path and arguments. The cause of the denial remains unverified.*

## Lessons from the lab

The available channel and fields determine what a search can detect. SPL conversion helps check the logic, but source differences and local field extractions need to be checked against real events. Evaluating a hardening control calls for evidence of both the effective control state and a comparable follow-up attempt.

## Credits and license

Original lab, rules, and documentation by **Fabricio Quesada Araya**. The environment uses VirtualBox, Windows, BadBlood, Sysmon, and Splunk. The SwiftOnSecurity configuration is credited as a reference. The [MIT license](LICENSE) covers the author's licensable original contributions. Third-party screenshots, interfaces, trademarks, references, and tools remain subject to their applicable rights and licenses.
