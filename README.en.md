# Active Directory Threat Hunting Lab

[Español](README.md) · [English](README.en.md)

I built an Active Directory lab in VirtualBox to investigate LSASS access, Kerberos authentication, and SharpHound enumeration. I collected Windows telemetry in Splunk, wrote SPL searches and experimental Sigma rules, and documented what the hardening checks showed.

**Technologies** VirtualBox · Windows Server / AD DS · Windows 10 · Ubuntu Server · Splunk Enterprise / Universal Forwarder · Sysmon · SPL · Sigma

[Architecture](#architecture) · [Implementation](#implementation) · [Investigations](#investigations) · [Hardening](#hardening) · [Validation](#validation) · [Lessons](#lessons) · [Credits](#credits)

## Architecture

```mermaid
flowchart LR
    subgraph Lab["VirtualBox NAT Network · 10.10.10.0/24"]
        WS["Windows 10 Pro<br/>Workstation · 10.10.10.20"]
        DC["Windows Server 2022 Core<br/>DC01 · 10.10.10.10"]
        SOC["Ubuntu Server<br/>Splunk Enterprise · 10.10.10.30"]
        WS -->|"DNS · LDAP · Kerberos"| DC
        WS -->|"Sysmon + Windows logs · UF · TCP 9997"| SOC
        DC -->|"Windows logs · UF · TCP 9997"| SOC
    end
```

DC01 provides AD DS and DNS for `tecno.local`. Ubuntu-SOC hosts Splunk Enterprise **10.4.2**, Splunk Web on `8000`, and the `ad_lab` index. The diagram summarizes the main observed flows. The [topology notes](architecture/lab-topology.md) describe the scope of the design.

## Implementation

The [implementation guide](configs/README.en.md) follows eleven stages from VirtualBox and domain join through ingestion checks. It covers the `9997/TCP` receiver, DC01 inputs, and Sysmon setup.

**2,492 users · 547 groups · 223 OUs · 101 computers**

These are the observed directory totals. The notes and screenshots document population with BadBlood. Attributing each object to the script would require a pre-run baseline.

![Four Active Directory count queries in PowerShell](screenshots/01-infra-recuentos-directorio.png)

*The console preserves each command and the total for its object class.*

On DC01, the TCP test to Ubuntu-SOC returned `True`. The installer command shows the receiver, and the service appears as `Running`.

![DC01 console showing the TCP test, MSI command, and forwarder status](screenshots/18-telemetry-dc-receptor-tcp.png)

*This screenshot brings together the visible installation settings and the check on port 9997.*

![Splunk Search showing a Sysmon histogram and a table with 394 events](screenshots/14-telemetry-splunk-sysmon-394.png)

*This search filtered the Sysmon channel to EventCode=1. The guide retains the separate 61-match view and the 24,242-event inventory.*

The screenshots preserve continuous regions of the lab, which includes synthetic data generated with BadBlood. The author confirmed that the accounts shown in full are fictional. Opaque masks protect sensitive content and the operational options withheld from the screenshots.

## Investigations

I ran SharpHound and Rubeus from a standard domain session in the authorized lab. For the separate Mimikatz test, I switched to an administrative account I already controlled. The session change and source of privilege are recorded as author confirmation. Authentication material stayed private.

### LSASS process access

The [three-event search](screenshots/05-blueteam-sysmon-acceso-lsass.png) preserves the historical `EventCode=10` filter targeting `lsass.exe`. A separate search returned **29 results** with `SourceImage`, `TargetImage`, `GrantedAccess`, and `CallTrace` projected. Visible rows include `svchost.exe` and `Sysmon64.exe` targeting LSASS. Those fields support triage. Attributing the activity to a specific tool requires further evidence.

[Sigma](detections/lsass_process_access.yml) · [SPL](queries/lsass_access.spl) · [T1003.001](https://attack.mitre.org/techniques/T1003/001/)

![Splunk table showing source processes, LSASS targets, and access masks](screenshots/21-blueteam-lsass-campos-acceso.png)

*GrantedAccess values and the visible CallTrace segments provide context for individual accesses.*

### Kerberos

In the historical RC4-filtered sample, visible Security 4768 rows show `TicketEncryptionType=0x17`, `PreAuthType=0`, and `Status=0x0` together. The count of 332 belongs to the RC4-filtered search. The screenshot supports those field combinations only in the visible rows. The [separate AES256 reference](screenshots/02-blueteam-kerberos-referencia-aes256.png) shows `0x12` and `PreAuthType=2`. The difference between samples does not establish a downgrade.

[Sigma](detections/asrep_roasting_rc4.yml) · [SPL](queries/asrep_roasting.spl) · [T1558.004](https://attack.mitre.org/techniques/T1558/004/)

![Security 4768 results with RC4 and PreAuthType zero](screenshots/06-blueteam-kerberos-rc4-historico.png)

*The columns let readers check the values row by row. The counter belongs to the RC4 filter.*

### SharpHound

The historical search included `EventCode=1` and `11`. Its table projected one result with `SharpHound.exe` and omitted the event-code column. The current `_BloodHound.zip` file-creation branch still needs Sysmon 11 validation and can miss custom names. The historical console count of 3,603 was reported progress. The separate ZIP listing established seven JSON file types, with their contents awaiting verification.

[Sigma](detections/sharphound_enumeration.yml) · [SPL](queries/sharphound_enumeration.spl) · [T1087.002](https://attack.mitre.org/techniques/T1087/002/)

![Historical SharpHound result with process columns](screenshots/11-blueteam-sharphound-resultado-historico.png)

*The row preserves the SharpHound and PowerShell paths. The table omits the event code. The fictional account is visible, and the invocation options remain masked.*

## Hardening

Before the change, some accounts had `DoesNotRequirePreAuth` enabled. The later query for that property returned **zero** in the queried scope. A check against 4768 events after the change is still pending.

![Active Directory query returning account rows before the change](screenshots/24-remediation-preautenticacion-antes.png)

*The prompt identifies the lab's generic administrator account. The Name and SamAccountName columns show the authorized fictional accounts. The earlier output shows a populated list and reports no total.*

![Active Directory query with Count equal to zero after the change](screenshots/03-remediation-preautenticacion-recuento-posterior.png)

*The zero applies to the property check within the queried scope.*

The [configuration console](screenshots/04-remediation-lsa-runasppl-ajuste.png) records `RunAsPPL=1`. At a different point, the console showed access denied and Windows displayed a Microsoft Defender alert. The screenshot does not identify what triggered the alert, what action Defender took, or what caused the denial. Defender details for that attempt and WinInit 12 after restart remain pending. Credential Guard was outside the exercise. [LSA Protection](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) · [Defender events](https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-microsoft-defender-antivirus) · [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure).

![Command window showing access denied beside a Windows Security notification](screenshots/12-remediation-intento-posterior-denegado.png)

*The screenshot preserves the executable name, the denial, and the Defender notification. The alert lacks the detail needed to attribute the block. Extraction arguments are masked.*

## Validation

| Check | Documented result | Pending |
| --- | --- | --- |
| Ingestion | Workstation Sysmon and DC01 Security in `ad_lab`. The 394 events and 61 matches came from separate searches. | Effective forwarder setup, add-ons, and `useACK`. |
| Detections | Sigma CLI reported 0 rule or condition errors, 5 warnings, and 3 SPL conversions. | Test against representative events and confirm local field extractions, including the Sysmon 11 branch. |
| Sysmon | Installation screenshot and illustrative XML fragment. | Full effective XML, impact of the fragment, and coverage. |
| AD and LSA controls | Later count of zero, registry change, and observed denial. | Kerberos retest and cause of the denial. |

The [Sigma review](detections/README.md) explains the warnings and differences between the Windows conversion sources and the lab's manual searches. The [61-match view](screenshots/07-telemetry-splunk-sysmon-operational.png) is retained as separate evidence.

## Lessons

A reachable port and a running service are intermediate checks. The source inventory let me see which channels actually reached the index. Keeping the query and time window with the table also made it easier to distinguish counts. Attributing a block requires records of the effective control and the specific attempt.

## Credits

Original lab, documentation, and rules by **Fabricio Quesada Araya**. Implementation and background references: [Oracle VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html) · [Microsoft AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-) · [BadBlood by Secframe](https://secframe.com/docs/badblood/whatisbadblood/) · [Microsoft Sysinternals Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) · [SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config) · [Splunk Enterprise](https://help.splunk.com/en/splunk-enterprise/administer/install-and-upgrade/10.4/install-splunk-enterprise-on-linux-or-macos/install-on-linux). The [MIT license](LICENSE) covers the author's licensable original contributions. Third-party interfaces, screenshots, trademarks, references, and tools retain their applicable terms and rights.
