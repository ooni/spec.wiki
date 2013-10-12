**OONI** • [[Threat-Model]] • **Roles** • [[Use-Cases]] • [[Threats]] • [[Impacts]] • [[Disclosure]]
- - -

**Contents**
 - [Roles](Roles#roles)
   + [What is a role?](Roles#what-is-a-role?)
   + [Role Definitions](Roles#role-definitions)
     * [Analyst](Roles#analyst)
     * [oonib operator](Roles#oonib-operator)
     * [Bystanders](Roles#bystanders)
     * [Core Developer](Roles#core-developer)
     * [Net-Test Developer](Roles#net-test-developer)
     * [Directory Service Operator](Roles#directory-service-operator)
     * [ooniprobe Operator](Roles#ooniprobe-operator)
     * [Publisher](Roles#publisher)
     * [Reader](Roles#reader)


# Roles

This page defines general roles associated with OONI's development and operation.  The [[Use-Cases]], [[Threat-Model]], [[Threats]], [issue tickets](https://github.com/TheTorProject/ooni-probe/issues?page=1&state=open), and other documentation can refer to these roles for clarity and specificity.

Whenever any feature, bug, security vulnerability, or conversation refers to a role that's not on this page, please add it.

## What is a role?

A **role** represents a distinct set of behaviors and interests with respect to OONI's operation.

Roles are abstract, and do not refer to individuals or organizations.  A particular individual or organization may have overlapping roles in their interaction with OONI.  The division is not perfect: there may be individuals or organizations which only exhibit a subset of the behaviors or interests defined here.

## Role Definitions

This section defines roles and has details about what features and security properties each role relies on.  (*Note:* Feature and security property reliance is not complete; see [Ticket 135](https://github.com/TheTorProject/ooni-probe/issues/135)

The potential security risk for each role is represented as a column in the [Impacts](Threats#impacts) table.

### Analyst

**Behavior:** An Analyst examines OONI data and publishes their analysis.

**Responsiblity:** To publish accurate analyses.

**Reliances:** An Analyst relies on:

 - The [Publisher](Roles#publisher) to provide accurate, complete data.
 - The [Net-Test Developer](Roles#net-test-developer) to provide accurate descriptions of test specifications.
 - The [Publisher](Roles#publisher) and [Net-Test Developer](Roles#net-test-developer) to provide report data that:
   + protects the privacy of [ooniprobe Operator](Roles#ooniprobe-operator) and [Bystander](Roles#bystander), including both personal information as well as private network infrastructure data.
   + is free from injection attack vectors (such as [XSS](https://en.wikipedia.org/wiki/Cross-site_scripting) vectors).
   + is free from illegal data such as child pornography.

### oonib operator

**Behavior:** A oonib Operator runs `oonib` and maintains the required infrastructure to support that.

**Responsibilities:** To ensure `oonib` provides test helpers and collects reports from `ooniprobe`

**Reliances:** The oonib Operator relies on:
 - The [ooniprobe Operator](Roles#ooniprobe-operator) to deliver accurate report data.
 - The [Publisher](Roles#publisher) to aggregate and report data and make it public.
 - The [Directory Service Operator](Roles#directory-service-operator) to ensure their `oonib` instance connection details are distributed to `ooniprobe` instances.

### Bystanders

**Behavior:** A Bystander is anyone who could be harmed or impacted by ooniprobe's operation.

This is distinct from all other roles.  For example, a vulnerability in `oonib` could allow an attacker to compromise a oonib Operator, but in that case the oonib Operator is not considered a Bystander.

**Responsibilities:** None.

**Reliances:** Bystanders rely on all other roles to prevent abuse.

### Core Developer

**Behavior:** A Core Developer develops the `ooniprobe` and `oonib` core software.

**Responsibilities:**
 - Precisely document OONI's design so that other roles understand its operation and risks.
 - Implement `ooniprobe` and `oonib` according to the documentation.
 - Notice discrepencies between documentation and implementation.
 - Evaluate the impact of newly discovered security risks.

**Reliances:** Core Developers rely on:
 - The [Publisher](Roles#publisher) to vet specifications such that they can assume liability for published data.

### Net-Test Developer

**Behavior:** A Net-Test Developer develops Net-Tests which measure specific network behavior.

This role is distinct from Core Developer because we anticipate Net-Test contributions from a wider community.

**Responsibilities:**
 - Precisely document the design of particular net-tests so that other roles understand what it measures, its operational characteristics, and risks in running the particular net-tests.
 - Implement net tests according to the documentation.
 - Notice discrepencies between documentation and implementation.

**Reliances:**
 - The [Publisher](Roles#publisher) to vet specifications such that they can assume liability for published data.

### Directory Service Operator

**Behavior:** The Directory Service Operator maintains and operates the some service that links the OONI client to a server hosting oonib.

*Note:* For the M-Lab use case, this would be the operator of `mlab-ns`, which should not to be confused with `DNS`.

**Responsibilities:** Ensure Directory Service correctly distributes connection details for `oonib` instances.

**Reliances:** The Directory Service Operator relies on:
 - The [oonib Operator](Roles#oonib-operator) to configure `oonib` to correctly register connection details.
 - The [Core Developer](Roles#core-developer) to document operational risks to the Directory Service and to reduce the designed impact when possible.

### ooniprobe Operator

**Behavior:** A ooniprobe Operator runs `ooniprobe` and typically examines test results, as well as publishing them to a collector.

**Responsibilities:**
 - Have a general understanding of the potential operational impact of `ooniprobe` and the net-tests involved in the selected test deck.
 - Execute `ooniprobe` in relevant network locations to generate report data.

**Reliances:** The ooniprobe Operator relies on:
 - The [Directory Service Operator](Roles#directory-service-operator) to configure a Directory Service to return appropriate `oonib` connection details.
 - The [oonib Operator](Roles#oonib-operator) to configure `oonib` to return appropriate test decks.  (*Note:* This assumes a use case of non-probe-operator-specified inputs.)
 - The [Core Developer](Roles#core-developer) to document operational risks, including forensic risk if that is a concern for a particular ooniprobe Operator.

### Publisher

**Behavior:** A Publisher stores and makes the collected OONI data available to the public.

**Responsibilities:**
 - The provide OONI report data for [Analysts](Roles#analyst).
 - To assume liability associated with publishing data.
 - To vet test specifications in order to evaluate the liability they imply.
 - To vet test decks in order to evaluate the liability particular inputs imply.

**Reliances:** A Publisher relies on:
 - The [Net-Test Developer](Roles#net-test-developer) to document potential liability data collected from particular net-tests.
 - The [Core Developer](Roles#core-developer) to document operational risks related to collecting data from `oonib`.

### Reader

**Behavior:** A Reader accesses published OONI data or an Analysis thereof.  An Analyst is therefore also a Reader.

**Responsibilities:** To read and learn from analyses.

**Reliances:** A Reader relies on:
 - The [Analyst](Roles#analyst) to provide accurate analyses.
 - The [Publisher](Roles#publisher) and/or [ooniprobe Operator](Roles#ooniprobe-operator) to select relevant test inputs, such that analyses are biased as little as possible.
