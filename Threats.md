**OONI** • [[Threat-Model]] • [[Roles]] • [[Use-Cases]] • **Threats** • [[Impacts]] • [[Disclosure]]
- - -

**Contents**
 - [Threats](Threats#threats)
   + [Taxonomy](Threats#taxonomy)
     * [Bad Report Data](Threats#bad-report-data)
     * [Bad Non-Report Data](Threats#bad-non-report-data)
     * [Deanonymizing Data Correlation](Threats#deanonymizing-data-correlation)
     * [Resource Risks](Threats#resource-risks)


# Threats

This is part of OONI's [[Threat-Model]].

This document outlines hypothetical security risks for OONI's associated [[Roles]].  Each potential threat listed below is represented in the [[Impacts]] table.

Security vulnerabilities do not go here!  They should be tracked as [issue tickets](https://github.com/TheTorProject/ooni-probe/issues?state=open) or if they are sensitive, please see [[Disclosure]].

## Taxonomy

This taxonomy comes from a brainstorm of potential threats.  If you realize potential threats not covered here, or you propose a more useful organization, let [Nathan](Communication#nathan-wilcox-least-authority) or [Daira](Communication#daira-hopwood-least-authority) know.

### Bad Report Data

*Note:* These threats involve the production or consumption of report data itself.  An attacker may attempt to modify or influence report data, *or* they may use report data to compromise privacy.

*Note:* These threats are distinct from [Resource Abuse](Threats#resource-abuse) in which an attacker compromises OONI-related infrastructure, or other infrastructure for general abuse.

**Inaccurate Report Data** - which is inaccurate or elided leading to inaccurate analyses.

  - Inaccuracy due to Accident

    + <a id="accidentally-false-report-data" href="#wiki-accidentally-false-report-data">Accidentally False Report Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-accidentally-false-report-data) - incorrect due to bug in any part of system - client, oonib, server, pipeline, data compression algorithm, etc.
    + <a id="accidentally-bug-elided-report-data" href="#wiki-accidentally-bug-elided-report-data">Accidentally Bug-Elided Report Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-accidentally-bug-elided-report-data) - data loss due to a bug -- *e.g.* a bug in report file management overwrites a previous report.
    + <a id="accidentally-operationally-elided-report-data" href="#wiki-accidentally-operationally-elided-report-data">Accidentally Operationally-Elided Report Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-accidentally-operationally-elided-report-data) - data lost due to an accidental service outage, or infrastructure failure.
    + <a id="ill-specified-report-data" href="#wiki-ill-specified-report-data">Ill-Specified Report Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ill-specified-report-data) - Someone misconceives available tests to detect a particular kind of network interference, but the test actually does not detect that kind of interference.

  - Inaccuracy due to Malice

    + Malicious behavior from outside attackers leveraging bugs in OONI

      * <a id="maliciously-bug-falsified-report-data" href="#wiki-maliciously-bug-falsified-report-data">Maliciously Bug-Falsified Report Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-bug-falsified-report-data) - incorrect due to a successful attack on OONI software itself -- *e.g.* a collector bug allows overwriting specific fields in previously collected reports.
      * <a id="maliciously-bug-elided-report-data" href="#wiki-maliciously-bug-elided-report-data">Maliciously Bug-Elided Report Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-bug-elided-report-data) - a vulnerability allows removal of report data -- *e.g.* the collector allows an attacker to specify report file names, so they choose a colliding name to overwrite a target report.  *e.g.* a report aggregation acknowledgement protocol is exposed to an attacker, allowing them to cause reports to be removed from a local machine prior to copy to Data Publisher storage.

    + Malicious behavior from outside attackers leveraging operational vulnerabilities

      * <a id="maliciously-operationally-falsified-report-data" href="#wiki-maliciously-operationally-falsified-report-data">Maliciously Operationally-Falsified Report Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-operationally-falsified-report-data) - operational compromise leading to report modification -- *e.g.* DOS against a collector during a net-test run results in specific report field inaccuracies.
      * <a id="maliciously-operationally-elided-report-data" href="#wiki-maliciously-operationally-elided-report-data">Maliciously Operationally-Elided Report Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-operationally-elided-report-data) - operational compromise leading to report loss -- *e.g.* DOS against a collector during a net-test run.

    + Malicious behavior from outside attackers leveraging control of non-OONI-related network infrastructure

      * <a id="maliciously-network-falsified-report-data" href="#wiki-maliciously-network-falsified-report-data">Maliciously Network-Falsified Report Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-network-falsified-report-data) - incorrect due to target networks or hosts identifying and behaving exceptionally to OONI traffic.
      * <a id="maliciously-network-elided-report-data" href="#wiki-maliciously-network-elided-report-data">Maliciously Network-Elided Report Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-network-elided-report-data) - incorrect due to target networks or hosts identifying and behaving exceptionally to OONI traffic.

    + Malicious behavior from inside -- the attacker operates one or more components

      * <a id="maliciously-ooniprobe-falsified-reports" href="#wiki-maliciously-ooniprobe-falsified-reports">Maliciously ooniprobe-Falsified Reports</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-ooniprobe-falsified-reports) - Generated by a malicious ooniprobe Operator
      * <a id="maliciously-ooniprobe-elided-reports" href="#wiki-maliciously-ooniprobe-elided-reports">Maliciously ooniprobe Elided Reports</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-ooniprobe-elided-reports) - A ooniprobe Operator maliciously witholds report data from a collector.
      * <a id="maliciously-collector-falsified-reports" href="#wiki-maliciously-collector-falsified-reports">Maliciously Collector-Falsified Reports</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-collector-falsified-reports) - Reports are maliciously modified by a oonib Operator
      * <a id="maliciously-collector-elided-reports" href="#wiki-maliciously-collector-elided-reports">Maliciously Collector-Elided Reports</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-collector-elided-reports) - Reports are maliciously dropped or removed by a oonib Operator
      * <a id="maliciously-publisher-falsified-reports" href="#wiki-maliciously-publisher-falsified-reports">Maliciously Publisher-Falsified Reports</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-publisher-falsified-reports) - Reports are maliciously modified by a Publisher
      * <a id="maliciously-publisher-elided-reports" href="#wiki-maliciously-publisher-elided-reports">Maliciously Publisher-Elided Reports</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-publisher-elided-reports) - Reports are maliciously dropped or removed by a Publisher
      * <a id="maliciously-analyst-falsified-reports" href="#wiki-maliciously-analyst-falsified-reports">Maliciously Analyst-Falsified Reports</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-analyst-falsified-reports) - Reports are maliciously modified by an Analyst
      * <a id="maliciously-analyst-elided-reports" href="#wiki-maliciously-analyst-elided-reports">Maliciously Analyst-Elided Reports</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-maliciously-analyst-elided-reports) - Reports are maliciously elided by an Analyst

**"Toxic" Report Data** - whose contents is a risk for someone, even when accurate.

  - Privacy-compromising (actual and perceived)
    + <a id="ooniprobe-operator-usage-exposure" href="#wiki-ooniprobe-operator-usage-exposure">ooniprobe Operator Usage Exposure</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-operator-usage-exposure) - Reports exposing that a ooniprobe Operator uses ooniprobe
    + <a id="ooniprobe-operator-personal-exposure" href="#wiki-ooniprobe-operator-personal-exposure">ooniprobe Operator Personal Exposure</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-operator-personal-exposure) - Reports exposing personal information of the ooniprobe Operator
    + <a id="oonib-operator-usage-exposure" href="#wiki-oonib-operator-usage-exposure">oonib Operator Usage Exposure</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-operator-usage-exposure) - Reports exposing that a oonib Operator uses ooniprobe
    + <a id="oonib-operator-personal-exposure" href="#wiki-oonib-operator-personal-exposure">oonib Operator Personal Exposure</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-operator-personal-exposure) - Reports exposing personal information of the oonib Operator
    + <a id="bystander-personal-exposure" href="#wiki-bystander-personal-exposure">Bystander Personal Exposure</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-bystander-personal-exposure) - Reports exposing personal information of arbitrary Bystanders -- *e.g.* a test measurement makes a request to a specific user's Facebook page and includes the result in a report.
    + <a id="private-infrastructure-exposure" href="#wiki-private-infrastructure-exposure">Private Infrastructure Exposure</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-private-infrastructure-exposure) - Reports exposing private infrastructure details -- *e.g.* a report includes traceroute output which reveals internal IP addresses near the ooniprobe Operator.
  - <a id="illegal-data" href="#wiki-illegal-data">Illegal Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-illegal-data) - Illegal data distinct from privacy exposing data -- *e.g.* child pornography
  - <a id="injection-attack-data" href="#wiki-injection-attack-data">Injection-Attack Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-injection-attack-data) - Data containing injection attacks -- *e.g.* XSS vectors which end up in published analysis websites.  *e.g.* Terminal escape vectors which compromise oonib Operators when viewing logs.  *e.g.* A maliciously crafted test deck compromises ooniprobe or a test helper due to parsing bugs or similar attack vectors.

### Bad Non-Report Data

**"Toxic" Non-Report Data** - This potential data gathered "out of band" represents a risk to various roles.

*Note:* This is distinct from [Bad Report Data](Threats#bad-report-data).  In the case of Bad Report Data, an attacker manipulates the storage/publication of the data, *or* they use the publicly available report data to subvert privacy assumptions.  In this section, an attacker relies on non-report data such as web server logs, proxy logs, etc...

  - Privacy-compromising (actual and perceived)
    + <a id="ooniprobe-operator-usage-exposure-from-traffic" href="#wiki-ooniprobe-operator-usage-exposure-from-traffic">ooniprobe Operator Usage Exposure From Traffic</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-operator-usage-exposure-from-traffic) - Network traffic exposing that a ooniprobe Operator uses ooniprobe -- *e.g.* An HTTP Net-Test has an identifiable signature gathered from the target web server.  *e.g.* An SSL Net-Test has an identifiable signature gathered from passive traffic recording of a handshake.
    + <a id="ooniprobe-operator-usage-exposure-from-local-forensics" href="#wiki-ooniprobe-operator-usage-exposure-from-local-forensics">ooniprobe Operator Usage Exposure From Local Forensics</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-operator-usage-exposure-from-local-forensics) - A forensic examination of a ooniprobe Operator's host reveals the use and history of `ooniprobe` operation.
    + <a id="ooniprobe-operator-personal-exposure-from-traffic" href="#wiki-ooniprobe-operator-personal-exposure-from-traffic">ooniprobe Operator Personal Exposure From Traffic</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-operator-personal-exposure-from-traffic) - Network traffic exposing personal information of the ooniprobe Operator -- *e.g.* Net-Test traffic includes filesystem paths, revealing the user name.
    + <a id="oonib-operator-usage-exposure-from-traffic" href="#wiki-oonib-operator-usage-exposure-from-traffic">oonib Operator Usage Exposure From Traffic</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-operator-usage-exposure-from-traffic) - Network hardware may passively log connections to a test helper, collector, Directory Service, or any other relevant infrastructure, revealing that the oonib Operator runs those services.
    + <a id="oonib-operator-personal-exposure-from-traffic" href="#wiki-oonib-operator-personal-exposure-from-traffic">oonib Operator Personal Exposure From Traffic</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-operator-personal-exposure-from-traffic) - Network hardware may passively log connections to a test helper, leading to identification of the oonib Operator -- *e.g.* An `http` test helper includes operating system fingerprints in response headers.
    + <a id="bystander-personal-exposure-from-traffic" href="#wiki-bystander-personal-exposure-from-traffic">Bystander Personal Exposure From Traffic</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-bystander-personal-exposure-from-traffic) - Network traffic exposes personal information of arbitrary Bystanders, for example, due to net test inputs supplied to a test deck. *e.g.* A ooniprobe Operator provides the URL for a specific Facebook user to ooniprobe, and a search over passive network logs matches that particular FaceBook account.
    + <a id="private-infrastructure-exposure-from-traffic" href="#wiki-private-infrastructure-exposure-from-traffic">Private Infrastructure Exposure From Traffic</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-private-infrastructure-exposure-from-traffic) - Network traffic exposing private infrastructure details -- *e.g.* an `HTTP` net test passes through a Bystander's transparent proxy which adds a header with its IP address.

  - Injection attacks:
    + <a id="injection-attacks-through-traffic-data" href="#wiki-injection-attacks-through-traffic-data">Injection Attacks Through Traffic Data</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-injection-attacks-through-traffic-data) - Network traffic which contains injection attacks -- *e.g.* an `HTTP` net test includes injection attacks against the `less` command, such that a Bystander web server operator is compromised when viewing web server logs.

### Deanonymizing Data Correlation

This category represents a risk to privacy due to correlation from multiple data sources, including report and non-report data.

  - <a id="ooniprobe-operator-usage-exposure-from-correlation" href="#wiki-ooniprobe-operator-usage-exposure-from-correlation">ooniprobe Operator Usage Exposure From Correlation</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-operator-usage-exposure-from-correlation) - The fact that a ooniprobe Operator ran `ooniprobe` can be deduced by correlating multiple data source -- *e.g.* Timing information in published reports and router logs are analyzed together to determine a ooniprobe Operator was running `ooniprobe`
  - <a id="ooniprobe-operator-personal-exposure-from-correlation" href="#wiki-ooniprobe-operator-personal-exposure-from-correlation">ooniprobe Operator Personal Exposure From Correlation</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-operator-personal-exposure-from-correlation) - Personal details about a ooniprobe Operator can be deduced by correlating multiple data source -- *e.g.* Timing information in published reports, router logs, and video recordings from an internet cafe are analyzed together to determine the face or identity of a ooniprobe Operator.
  - <a id="oonib-operator-usage-exposure-from-correlation" href="#wiki-oonib-operator-usage-exposure-from-correlation">oonib Operator Usage Exposure From Correlation</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-operator-usage-exposure-from-correlation) - The fact that a oonib Operator runs `oonib` can be deduced from multiple data sources -- *e.g.* The uptime of a collector's hidden service is correlated with a known outage of a oonib Operator's infrastructure to deduce they operator a collector.
  - <a id="oonib-operator-personal-exposure-from-correlation" href="#wiki-oonib-operator-personal-exposure-from-correlation">oonib Operator Personal Exposure From Correlation</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-operator-personal-exposure-from-correlation) - Personal details about a oonib Operator can be deduced from multiple data sources -- *e.g.* The `IP` address of a test helper, reverse `DNS`, and `whois` are all queried together to determine a physical address of a oonib Operator.
  - <a id="bystander-personal-exposure-from-correlation" href="#wiki-bystander-personal-exposure-from-correlation">Bystander Personal Exposure From Correlation</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-bystander-personal-exposure-from-correlation) - Multiple data sources are correlated to deduce personal information about a Bystander -- *e.g.* Timing information from published reports along with censoring firewall policy change time correlation reduce the `IP` search space to a small set and all users of an ISP are investigated.
  - <a id="private-infrastructure-exposure-from-correlation" href="#wiki-private-infrastructure-exposure-from-correlation">Private Infrastructure Exposure From Correlation</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-private-infrastructure-exposure-from-correlation) - Data correlation reveals details about private infrastructure -- *e.g.* A report includes reverse `DNS` lookups with associated timing information, which is correlated to `DNS` server logs to deduce details about the ooniprobe Operator's `DNS` configuration.

### Resource Risks

*Note:* This section is about abusing resources (whether intentional or inadvertant) independent of report data or non-report data privacy issues.  Threats involving report or non-report data often also involve resource abuse, so these are distinct, but non-overlapping categories of threat.

**Direct Compromise**

  - <a id="ooniprobe-compromise-via-net-test" href="#wiki-ooniprobe-compromise-via-net-test">ooniprobe Compromise via Net-Test</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-compromise-via-net-test) - A vulnerability in a Net-Test allows the network or measurement target hosts to compromise the ooniprobe host.
  - <a id="ooniprobe-compromise-via-collector" href="#wiki-ooniprobe-compromise-via-collector">ooniprobe Compromise via Collector</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-compromise-via-collector) - A vulnerability in the Collector lookup mechanism, or Collector client allows a malicious lookup service (such as `mlab-ns`) or collector to compromise the ooniprobe host.
  - <a id="oonib-compromise-via-test-helper" href="#wiki-oonib-compromise-via-test-helper">oonib Compromise via Test Helper</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-compromise-via-test-helper) - A vulnerability in a test helper allows a remote attacker to compromise the oonib host.
  - <a id="oonib-compromise-via-collector" href="#wiki-oonib-compromise-via-collector">oonib Compromise via Collector</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-compromise-via-collector) - A vulnerability in the collector allows a remote attacker to compromise the oonib host.
  - <a id="directory-service-compromise-via-client" href="#wiki-directory-service-compromise-via-client">Directory Service Compromise via client</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-directory-service-compromise-via-client) - A vulnerability in the Directory Service allows a remote attacker to compromise the Directory Service host.

**Direct Denial of Service** <a id="direct-denial-of-service"></a>

*Note:* This section excludes DOS against non-OONI infrastructure which is leveraged by OONI infrastructure.  See [Leveraged Attacks](Threats#wiki-leveraged-attacks) below.

  - <a id="ooniprobe-dos" href="#wiki-ooniprobe-dos">ooniprobe DOS</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-dos) - Resource usage patterns of ooniprobe allow remote attackers to incapacitate the host it runs on. *e.g.* An `HTTP` net test reads and stores an HTTP response of arbirarily large size, and a malicious web server consumes all disk on the ooniprobe host.
  - <a id="test-helper-dos" href="#wiki-test-helper-dos">Test Helper DOS</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-test-helper-dos) - Resource usage patterns of a test helper allow remote attackers to incapacitate the host it runs on. *e.g.* An `HTTP` test helper reads and stores an HTTP request of arbirarily large size, and a malicious web server consumes all disk on the test helper host. *e.g.* A test helper performs reverse DNS lookups based on an incoming request, and the time or other cost of the DNS lookup is larger than the initial malicious client's request; meanwhile an unlimited number of client requests are accepted and honored.
  - <a id="collector-dos" href="#wiki-collector-dos">Collector DOS</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-collector-dos) - Resource usage patterns of a collector allow remote attackers to incapacitate the host it runs on. *e.g.* Recording an infinitely long report fills up the disk, preventing other reporting.
  - <a id="publisher-dos" href="#wiki-publisher-dos">Publisher DOS</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-publisher-dos) - Resource usage patterns of Publisher infrastructure allow remote attackers to incapacitate that infrastructure -- *e.g.* Report aggregation decompresses data in reports and a malicious report contains a compression bomb, leading to DOS of space or memory in Publisher infrastructure.
  - <a id="directory-service-dos" href="#wiki-directory-service-dos">Directory Service DOS</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-directory-service-dos) - Resource usage patterns of Directory Service allow remote attackers to incapacitate the host it runs on. *e.g.* Malicious clients open and hold a large number of `TCP` connections without making a request until the Directory Service host runs out of available sockets, preventing legitimate requests.

**Leveraged Attacks** <a id="leveraged-attacks"></a>

These threats involve abusing OONI infrastructure to attack other systems.

*Note:* This includes DOS against external services, in contrast to [Direct Denial of Service](Threats#wiki-direct-denial-of-service) above.

  - <a id="ooniprobe-localhost-leveraged-attack" href="#wiki-ooniprobe-localhost-leveraged-attack">ooniprobe localhost Leveraged Attack</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-localhost-leveraged-attack) - A vulnerability in ooniprobe allows a remote attacker to attack other processes on the ooniprobe host. *e.g.* A user is running a service which accepts connections only from localhost, and a malicious test input causes ooniprobe to reflect an attack vector to that internal third-party service.
  - <a id="ooniprobe-extra-host-leveraged-attack" href="#wiki-ooniprobe-extra-host-leveraged-attack">ooniprobe Extra-Host Leveraged Attack</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-ooniprobe-extra-host-leveraged-attack) - A vulnerability in `ooniprobe` allows a remote attacker to attack other hosts via the ooniprobe process. *e.g.* A malicious input causes ooniprobe to forward a remote expoit to a vulnerable third party web server.
  - <a id="oonib-localhost-leveraged-attack" href="#wiki-oonib-localhost-leveraged-attack">oonib localhost Leveraged Attack</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-localhost-leveraged-attack) - A vulnerability in oonib allows an attacker to leverage an attack on other resources on the same virtual machine. *e.g.* A single VM hosts both oonib and an unrelated service, and a test helper provides a proxy service which is used to connect to the other service through `localhost`.
  - <a id="oonib-shared-hardware-leveraged-attack" href="#wiki-oonib-shared-hardware-leveraged-attack">oonib Shared Hardware Leveraged Attack</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-shared-hardware-leveraged-attack) - A vulnerability in an oonib VM allows compromise of a service on a separate VM on the same hardware. *e.g.* The virtualization on a hardware host insufficiently protects resources between VMs, and an oonib vulnerability allows a remote attacker to consume so many resources as to DOS the other VMs. *e.g.* The virtualization has a vulnerability allowing a compromised oonib VM to compromise other VMs or the base OS.
  - <a id="oonib-extra-host-leveraged-attack" href="#wiki-oonib-extra-host-leveraged-attack">oonib Extra-Host Leveraged Attack</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-oonib-extra-host-leveraged-attack) - A vulnerability in oonib allows an attacker to leverage an attack on other hosts.
  - <a id="directory-service-localhost-leveraged-attack" href="#wiki-directory-service-localhost-leveraged-attack">Directory Service localhost Leveraged Attack</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-directory-service-localhost-leveraged-attack) - A vulnerability in the Directory Service allows a remote attacker to compromise other processes on the same host.
  - <a id="directory-service-extra-host-leveraged-attack" href="#wiki-directory-service-extra-host-leveraged-attack">Directory Service Extra-Host Leveraged Attack</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-directory-service-extra-host-leveraged-attack) - A vulnerability in the Directory Service allows a remote attacker to compromise other processes on different hosts. *e.g.* A network vulnerability in the Directory Service allows a remote attacker to forward traffic to another host on the same internal network. *e.g.* A vulnerability in the Directory Service allows an attacker to supply malicious test helper or collector addresses to `ooniprobe` to leverage a DOS or other attack.

**Collateral Infrastructure Damage** <a id="collateral-infrastructure-damage"></a>

These threats involve OONI tests denying service to, or otherwise harming, other infrastructure accidentally.

  - <a id="unintentional-dos" href="#wiki-unintentional-dos">ooniprobe Unintentional DOS</a> [&#x5b;impact&#x5d;](Impacts#wiki-impact-of-unintentional-dos) - A test causes `ooniprobe` or a test helper to unintentionally disrupt external infrastructure. *e.g.* An out-of-spec `HTTP` request line causes a web server or proxy to crash. (See [Ticket #133](https://github.com/TheTorProject/ooni-probe/issues/133)).
