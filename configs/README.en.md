# Lab implementation

[Español](README.md) · [English](README.en.md) · [Back to the project](../README.en.md)

This guide reconstructs the installation from lab notes, the diagram, and historical screenshots. Where a stage appears only in the notes, I flag it alongside what the screenshots show. Official links serve as implementation references. Screenshots preserve continuous regions and use opaque masks where needed.

1. [VirtualBox and virtual machines](#1-virtualbox-and-virtual-machines)
2. [Windows Server](#2-windows-server)
3. [Active Directory and DNS](#3-active-directory-and-dns)
4. [Windows 10 domain join](#4-windows-10-domain-join)
5. [BadBlood preparation and population](#5-badblood-preparation-and-population)
6. [Ubuntu Server](#6-ubuntu-server)
7. [Splunk Enterprise](#7-splunk-enterprise)
8. [Index and receiving port](#8-index-and-receiving-port)
9. [Splunk Universal Forwarder](#9-splunk-universal-forwarder)
10. [Sysmon](#10-sysmon)
11. [Connectivity telemetry and ingestion](#11-connectivity-telemetry-and-ingestion)

## 1. VirtualBox and virtual machines

Keep the three VMs on the same segment. The diagram records a **NAT Network** at `10.10.10.0/24` with DC01 at `10.10.10.10`, the workstation at `10.10.10.20`, and Ubuntu-SOC at `10.10.10.30`. This network mode can allow outbound access. Outbound access was not measured.

The screenshots show running VMs and a TCP test from DC01 to the SIEM. The notes use `Pre-BadBlood` for a pre-run checkpoint. The window with that label already shows 223 OUs and 101 computers, so its name cannot date the session or establish that a snapshot was restored. The Network Manager view, DHCP mode, NAT rules, and initial CPU and RAM allocations remain unavailable.

During telemetry setup, the notes record a NAT connectivity issue after the host resumed. The workflow shifted to downloading installers on the host and transferring them through a shared folder. No screenshot of that folder's configuration was retained.

![DC01 in VirtualBox with its historical Pre-BadBlood label and visible counts.](../screenshots/16-infra-virtualbox-dc-recuento.png)

*DC01 in VirtualBox with its historical Pre-BadBlood label and visible counts.*

[Oracle VirtualBox networking](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html).

## 2. Windows Server

Prepare the domain controller. The documentation identifies **Windows Server 2022 Core** on DC01. The historical console shows the `SConfig` notice and sessions used for AD and service administration. The diagram assigns the server `10.10.10.10`.

The later TCP test shows that address as its source. The setup wizard, ISO, exact edition, build, and initial configuration record were not recovered.

The [MSI preparation screenshot](../screenshots/22-telemetry-dc-descarga-forwarder.png) also shows the `SConfig` notice in the server console.

[Server console and TCP check](../screenshots/18-telemetry-dc-receptor-tcp.png)

[Install Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/install-windows-server) · [Server Core options](https://learn.microsoft.com/windows-server/get-started/install-options-server-core-desktop-experience).

## 3. Active Directory and DNS

Provide identity and name resolution for the lab. DC01 hosted AD DS and DNS for `tecno.local`. The preparation notes call for checking connectivity to the controller and resolving the domain before working with AD.

The cmdlets returned directory objects. Splunk's inventory includes Directory Service and DNS Server from DC01. The promotion record, functional levels, DNS zones and forwarders, and original SRV query output remain unavailable.

[Directory Service and DNS Server sources in Splunk](../screenshots/19-telemetry-splunk-inventario.png)

[Install AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-).

## 4. Windows 10 domain join

Prepare a member workstation and telemetry source. The diagram identifies **Windows 10 Pro** at `10.10.10.20`. The documentation records it as joined to `tecno.local`. The notes describe adding a 20 GB virtual disk for installers and telemetry after the original disk ran low on space.

The workstation address appears as the source in the reference 4768 sample, and Splunk retains workstation Sysmon data. The join screen, adapter settings, and effective client DNS were not recovered.

[Workstation telemetry in Splunk](../screenshots/14-telemetry-splunk-sysmon-394.png)

[Domain join troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/active-directory-domain-join-troubleshooting-guidance).

## 5. BadBlood preparation and population

Seed a synthetic directory in the test environment. The notes describe pre-run checkpoints and checks for DNS, permissions, and the AD module. One screenshot records download, extraction, and the presence of `Invoke-BadBlood.ps1`. A separate screenshot shows schema operations and progress creating objects.

PowerShell returned **2,492 users, 547 groups, 223 OUs, and 101 computers** as directory totals. Parameters on the execution screen describe the requested size. A pre-run baseline, full completion log, and object-level attribution to the tool remain unavailable.

![Downloaded ZIP and script present after extraction.](../screenshots/13-infra-badblood-preparacion.png)

*Downloaded ZIP and script present after extraction.*

![BadBlood console showing operations and population progress.](../screenshots/15-infra-badblood-poblacion.png)

*BadBlood console showing operations and population progress.*

[All four directory counts](../screenshots/01-infra-recuentos-directorio.png)

[BadBlood project overview](https://secframe.com/docs/badblood/whatisbadblood/).

## 6. Ubuntu Server

Prepare the SIEM host and its storage. The diagram identifies Ubuntu-SOC at `10.10.10.30`. The notes report that searches hit the limit of the 15 GB disk. A 30 GB disk was added and the LVM volume and filesystem were extended. The notes also record allowing SSH before enabling UFW.

The TCP test and Splunk interface corroborate the host's use. No installer, LVM, or UFW screenshot was located. The Ubuntu release, partition layout, and effective firewall rules remain unconfirmed.

[Connectivity check to Ubuntu-SOC](../screenshots/18-telemetry-dc-receptor-tcp.png)

[Install Ubuntu Server](https://ubuntu.com/server/docs/installation/).

## 7. Splunk Enterprise

Centralize receipt and analysis on Ubuntu-SOC. The Word notes record installing **Splunk Enterprise 10.4.2** from a `.deb` package, initial startup, and boot-start setup. They also describe running as root and troubleshooting a protocol error when opening Splunk Web. This is the historical record. For a rebuild, follow vendor guidance and review the service account, TLS, and network exposure.

The historical browser shows version 10.4.2. Notes and diagram record Splunk Web on `8000`. Installer output, persistent service state, and a verified inventory of add-ons and TLS settings remain unavailable.

[Splunk Web in use during searches](../screenshots/14-telemetry-splunk-sysmon-394.png)

[Install Splunk Enterprise on Linux](https://help.splunk.com/en/splunk-enterprise/administer/install-and-upgrade/10.4/install-splunk-enterprise-on-linux-or-macos/install-on-linux).

## 8. Index and receiving port

Receive Windows data in a dedicated index. The notes record `ad_lab` and `9997/TCP`. From DC01, `Test-NetConnection` to Ubuntu-SOC returned `TcpTestSucceeded : True`. Separately, Splunk's inventory shows Windows results in the index.

The TCP test establishes port reachability. The source inventory shows data in the captured search window. Effective receiver configuration and index retention policy remain unavailable.

![DC01 reaches TCP 9997 and SplunkForwarder appears in Running state.](../screenshots/18-telemetry-dc-receptor-tcp.png)

*DC01 reaches TCP 9997 and SplunkForwarder appears in Running state.*

[Enable a receiver](https://help.splunk.com/en/data-management/forward-data/universal-forwarder-manual/10.4/configure-the-universal-forwarder/enable-a-receiver-for-splunk-enterprise) · [Create event indexes](https://help.splunk.com/en/splunk-enterprise/administer/manage-indexers-and-indexer-clusters/10.4/manage-indexes/create-custom-indexes).

## 9. Splunk Universal Forwarder

Collect logs from both Windows machines. According to the notes, the workstation installer skipped the receiver screen, so `10.10.10.30:9997` was added manually. The notes also record an access error on the Sysmon channel. Ingestion was observed after switching the service to Local System and rebooting the VM. For a fresh installation, check the channel's required permissions first.

The DC01 console shows entries for Security, System, Application, Directory Service, and DNS Server with `renderXml = 1`, `index = ad_lab`, and `start_from = oldest`, plus the service in `Running` state. The visible inventory corroborates four of those channels for DC01 in the captured window. It does not show DC01 Application. Effective versions, final configuration, current service accounts, add-ons, and `useACK` remain unverified.

![DC01 event input configuration and SplunkForwarder service check.](../screenshots/17-telemetry-dc-forwarder-inputs.png)

*DC01 event input configuration and SplunkForwarder service check.*

On DC01, I downloaded the **10.4.2 x64 MSI**, checked its size, and ran a silent installation. The [visible command](../screenshots/18-telemetry-dc-receptor-tcp.png) specifies receiver `10.10.10.30:9997`, automatic service startup, and initial collection of Security, System, and Application. The screenshot establishes the downloaded package version. The effective version installed on each machine still needs verification.

![DC01 console showing the MSI download and file size](../screenshots/22-telemetry-dc-descarga-forwarder.png)

*The vendor URL identifies the 10.4.2 x64 package, and the console confirms the local file after download.*

![Workstation console showing the forwarder's active destination](../screenshots/20-telemetry-estacion-forwarder-activo.png)

*On the workstation, list forward-server shows 10.10.10.30:9997 as active and the service appears as Running.*

At a later check, the DC01 service was `Running`, although the first query for the destination failed to authenticate. The later query showed `10.10.10.30:9997` active and no configured inactive destinations. The screenshot documents that sequence. The reason the check subsequently succeeded remains unknown. The [DC01 Security search](../screenshots/23-telemetry-splunk-dc-security.png) independently verifies that events reached Splunk.

![DC01 console showing service status and the destination check](../screenshots/25-telemetry-dc-forwarder-active.png)

*The console shows the generic `admin` account, password prompts without visible values, the authentication failure, and the later destination check.*

[Install Universal Forwarder on Windows](https://help.splunk.com/en/data-management/forward-data/universal-forwarder-manual/10.4/install-the-universal-forwarder/install-a-windows-universal-forwarder) · [Windows event ingestion](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/9.4/get-windows-data/how-to-get-windows-data-into-your-splunk-deployment).

## 10. Sysmon

Generate process telemetry on the workstation. SwiftOnSecurity was the starting point. The console records Sysmon `v15.21`, loading `sysmonconfig-export.xml` with schema `4.50`, binary schema `4.91`, validation, and driver and service startup. The `Sysmon64` service appears in `Running` state.

Splunk received `Microsoft-Windows-Sysmon/Operational`. The [LSASS fragment](sysmon_lsass_rule.xml) is a `ProcessAccess` example with a `RuleGroup` root for use in `EventFiltering`. The full deployed XML, exact SwiftOnSecurity revision, include and exclude settings, and event-based testing of the fragment remain pending. Microsoft documents `sysmon64.exe -s` for checking the binary schema.

![Sysmon installation showing the version, schemas, and service state.](../screenshots/08-telemetry-instalacion-sysmon.png)

*Sysmon installation showing the version, schemas, and service state.*

[Sysmon on Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) · [SwiftOnSecurity configuration](https://github.com/SwiftOnSecurity/sysmon-config).

## 11. Connectivity telemetry and ingestion

Check name resolution, receiver reachability, and event availability separately. The historical inventory grouped by host, source, and sourcetype: **24,242 events and eight rows** for that window. It includes workstation Sysmon and DC01 Security. The historical `EventCode=1` search returned **394 events** in the last-24-hours window shown. The **61-event** view uses a separate real-time channel search without that filter.

A separate search restricted to `host=DC01` and `XmlWinEventLog:Security` returned **539 events**. That search ended at a different time from the aggregate inventory, which shows 533 DC01 Security events for its own window.

The [historical Kerberos 4768 check](../screenshots/26-blueteam-kerberos-validation.png) shows two events for the `krbtgt` service on DC01. The table omits the encryption type, and testing after the hardening change remains pending.

Sanitized exports, loss and latency measurements, and retests remain unavailable. The PowerShell commands are current reference examples. The SPL preserves the historical filter without setting a time range.

```powershell
Resolve-DnsName -Type SRV '_ldap._tcp.dc._msdcs.tecno.local'
Test-NetConnection 10.10.10.30 -Port 9997
```

```spl
index=ad_lab source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
```

![Historical source inventory in ad_lab.](../screenshots/19-telemetry-splunk-inventario.png)

*Historical source inventory in ad_lab.*

![DC01 Security event table showing 539 results](../screenshots/23-telemetry-splunk-dc-security.png)

*The filter combines the ad_lab index, the DC01 alias, and the XML source. Rows preserve time, host, and sourcetype.*

![Separate search showing 61 Sysmon channel matches.](../screenshots/07-telemetry-splunk-sysmon-operational.png)

*Separate search showing 61 Sysmon channel matches.*

[Historical view with 394 process creation events](../screenshots/14-telemetry-splunk-sysmon-394.png)

[Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname) · [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection) · [Windows event logs in Splunk](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/9.4/get-windows-data/how-to-get-windows-data-into-your-splunk-deployment).

## Hardening reference

This read-only query counts accounts with preauthentication disabled in the queried scope.

```powershell
Get-ADUser -Filter 'DoesNotRequirePreAuth -eq $true' -Properties DoesNotRequirePreAuth | Measure-Object
```

In the lab, the console recorded `RunAsPPL` as a `REG_DWORD` with value `1` under `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`. Interpreting the later denial requires verifying protected LSASS startup and looking up the Defender alert details. WinInit 12 and Defender events 1116/1117 are references for those checks. Those records were not recovered.

[LSA Protection](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) · [Defender events](https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-microsoft-defender-antivirus).
