# Cyber Attack & Defense Lab

> An isolated, authorized, Apple Silicon-first research environment for studying how network attacks emerge, how defensive controls detect and contain them, and how security outcomes can be measured reproducibly.

## Project status

This repository currently defines the lab's research scope, safety boundaries, target architecture, measurement model, and 15-sprint implementation roadmap. It does **not** contain attack automation, live-target instructions, captured third-party traffic, credentials, or production data.

## Purpose

The Cyber Attack & Defense Lab is an educational and research-oriented environment for controlled network-security experiments. Its purpose is to connect four questions that are often studied separately:

1. **Why do attacks happen?**  
   Examine the technical preconditions, misconfigurations, exposed services, trust assumptions, and operational gaps that make a simulated attack possible inside a closed lab.

2. **How are attacks detected?**  
   Observe authorized lab traffic and host/network telemetry, define indicators, evaluate Suricata rules and packet analysis, and measure how quickly defensive monitoring identifies expected events.

3. **How are attacks mitigated and systems recovered?**  
   Compare segmentation, filtering, hardening, alert triage, containment, restoration, and validation procedures without targeting any external system.

4. **How effective are the controls?**  
   Use repeatable scenarios and quantitative metrics to compare baseline behavior, monitored behavior, mitigated behavior, and recovery behavior.

The project favors reproducibility, evidence, and defensive learning over exploit breadth. Every scenario must have a written objective, an explicit authorization boundary, expected observable signals, a stop condition, and a cleanup/recovery procedure.

## Research questions

The lab is designed to answer questions such as:

- Which configuration weaknesses or trust assumptions enable a defined event in the isolated topology?
- Which packet, flow, protocol, or alert features distinguish the event from normal lab activity?
- How much time passes between event start, first observable signal, alert creation, analyst recognition, containment, and service recovery?
- Which Suricata rules or monitoring strategies provide useful detection without creating unacceptable false positives?
- How do segmentation and defensive controls affect packet loss, latency, throughput, and service availability?
- Can the same scenario be repeated with equivalent inputs and produce comparable measurements?
- Which evidence should be exchanged with a future telecom-network simulation without coupling the two repositories or sharing unsafe artifacts?

## Authorization and isolation requirements

All work in this repository is restricted to systems that are:

- owned by the lab operator or explicitly authorized in writing;
- created specifically for the experiment;
- isolated from production, campus, employer, ISP, cloud, and third-party networks;
- addressed with private lab ranges and documented in the scenario manifest;
- resettable through snapshots, disposable virtual machines, or reproducible configuration;
- monitored only with consent and without unrelated personal or third-party data.

### Prohibited activity

The following is out of scope and prohibited:

- scanning, probing, exploiting, flooding, intercepting, or testing public IP addresses;
- testing systems owned by other people, organizations, providers, or cloud tenants;
- targeting the host's normal LAN, Wi-Fi peers, ISP infrastructure, or internet services;
- using real credentials, production secrets, malware, persistence mechanisms, or destructive payloads;
- attempting to bypass provider controls, authentication, rate limits, or access restrictions;
- publishing weaponized instructions, live-target data, sensitive packet captures, or reusable credentials;
- bridging the attack segment directly to an external network;
- running a scenario when isolation, authorization, logging, stop conditions, or recovery controls are uncertain.

A scenario must stop immediately if traffic escapes the intended address space, an unexpected system responds, resource use threatens the host, or monitoring cannot establish what the scenario is doing.

## MacBook Air M4 / ARM64-first architecture

The primary development and execution platform is a MacBook Air with Apple Silicon (M4, ARM64). The architecture therefore prioritizes native ARM64 components, low overhead, deterministic resource use, and minimal reliance on x86 emulation.

### Design principles

- Prefer ARM64/aarch64 Linux images and native Python packages.
- Keep virtual-machine CPU, memory, and storage allocations conservative for a fanless laptop.
- Use host-only or isolated virtual networks for executable lab scenarios.
- Keep Cisco Packet Tracer designs as topology and protocol-learning artifacts; do not assume Packet Tracer is the packet source for the virtual monitoring plane.
- Capture only lab-owned traffic, minimize capture duration, and document retention.
- Use snapshots or rebuild scripts before every scenario.
- Treat x86-only tools as optional exceptions that require justification and performance notes.
- Keep the host operating system outside the simulated attacker/target trust boundary.

### Proposed logical components

| Component | Role | ARM64-first implementation |
|---|---|---|
| MacBook Air M4 | Host, orchestration, analysis, evidence storage | macOS on Apple Silicon |
| Topology model | Network design, addressing, routing, segmentation exercises | Cisco Packet Tracer |
| Virtualization | Runs isolated Linux nodes | UTM or VMware Fusion |
| Linux nodes | Client, service, monitoring, and controlled scenario roles | ARM64 Linux images |
| Sensor | Inspects authorized lab traffic and produces alerts/events | Suricata on ARM64 Linux |
| Packet analysis | Validates protocol behavior and evidence | Wireshark |
| Experiment tooling | Scenario manifests, traffic generation for benign baselines, metrics, reports | Python |
| Version control | Tracks configuration, documentation, rules, and results schemas | Git and GitHub |

UTM and VMware Fusion are alternatives, not simultaneous requirements. The selected hypervisor must support an isolated virtual network that does not route to external systems.

## High-level topology

```mermaid
flowchart LR
    H[MacBook Air M4 Host\nOrchestration and analysis]
    MGMT[Isolated Management Plane]
    GEN[Authorized Lab Client /\nScenario Generator]
    SEG[Virtual Router / Firewall\nSegmentation and policy]
    SVC[ARM64 Linux\nLab Service]
    MON[ARM64 Linux Sensor\nSuricata]
    PCAP[Wireshark / PCAP Review]
    MET[Python Metrics and\nExperiment Reports]
    PT[Cisco Packet Tracer\nTopology Model]

    H --> MGMT
    PT -. design and addressing contract .-> SEG
    MGMT --> GEN
    MGMT --> SVC
    MGMT --> MON
    GEN -->|lab-only traffic| SEG
    SEG --> SVC
    SEG -. mirrored or observable traffic .-> MON
    MON -->|alerts and event logs| MET
    MON -->|authorized packet evidence| PCAP
    PCAP --> MET
    SVC -->|service and recovery telemetry| MET
```

The executable plane must remain on private, isolated virtual networking. Any optional package-update path must be disabled during scenarios and separated from scenario interfaces and routes.

## Defensive monitoring flow

1. **Define** — Record authorization, topology, assets, address ranges, normal workload, scenario hypothesis, expected signals, stop conditions, and recovery steps.
2. **Baseline** — Measure clean traffic and service performance before introducing the authorized scenario.
3. **Instrument** — Verify timestamps, packet visibility, Suricata logging, service telemetry, and capture filters.
4. **Execute in isolation** — Run only the approved lab event against disposable lab nodes.
5. **Detect** — Correlate Suricata alerts, packet evidence, flow metadata, and service logs.
6. **Triage** — Classify the event, record confidence and false-positive candidates, and preserve only necessary evidence.
7. **Mitigate** — Apply the predefined segmentation, filtering, hardening, or containment change.
8. **Recover** — Restore the service or snapshot and verify integrity and availability.
9. **Measure** — Calculate detection, performance, and recovery metrics against the baseline.
10. **Review** — Document limitations, unexpected observations, safety checks, and changes required before repetition.

## Proposed toolchain

### Cisco Packet Tracer

Used for high-level network design, address planning, routing, VLAN, ACL, and segmentation exercises. Packet Tracer artifacts should document intended topology and defensive policy but remain separate from real or virtual third-party networks.

### Wireshark

Used to inspect lab-owned traffic, validate protocol assumptions, confirm sensor visibility, and support evidence-based analysis. Capture filters and retention rules must minimize unrelated data.

### UTM or VMware Fusion

Used to run disposable ARM64 Linux nodes. The chosen hypervisor must provide isolated networking, snapshots or reproducible rebuilds, and clear separation between lab and host/external interfaces.

### ARM64 Linux

Used for the lab service, sensor, client, and other authorized roles. Images should be minimal, patched for the intended baseline, documented by version, and reproducible.

### Python

Used for safe orchestration, configuration validation, benign baseline traffic, timestamp normalization, metric calculation, result aggregation, and report generation. Scenario code must enforce allowed private address ranges and fail closed when a target is outside the manifest.

### Suricata

Used as the primary network intrusion detection sensor. Rules, configuration, alert schemas, and tuning decisions must be versioned. Alerts are research observations, not proof by themselves; packet and service evidence should be used for validation.

### Git

Used to version topology definitions, configuration, rules, manifests, schemas, documentation, and sanitized results. Do not commit credentials, private keys, sensitive captures, VM disks, or external-system data.

## Experiment lifecycle and evidence

Each experiment should eventually include:

- a unique scenario identifier and version;
- authorization and owner;
- topology and asset inventory;
- allowed source/destination ranges;
- baseline workload and expected service behavior;
- scenario hypothesis and expected observables;
- monitoring configuration and clock reference;
- stop conditions and maximum duration;
- mitigation and recovery procedure;
- raw-data retention classification;
- derived metrics and limitations;
- a reproducibility result.

Suggested result states are: `planned`, `safety-reviewed`, `baseline-complete`, `executed`, `contained`, `recovered`, `evaluated`, and `archived`.

## Metrics

| Metric | Definition | Measurement intent |
|---|---|---|
| Detection time | Time from scenario start to the first valid defensive signal; optionally separate sensor alert and analyst recognition times | Measures monitoring responsiveness |
| False-positive rate | False alerts divided by all alerts during labeled baseline and scenario windows | Measures alert precision and tuning cost |
| Packet loss | Expected packets minus observed packets, divided by expected packets, measured at defined observation points | Detects overload, capture gaps, or mitigation impact |
| Latency | Distribution of request/response or flow completion delay, reported with median and tail percentiles | Measures service and control overhead |
| Throughput | Successfully delivered bytes, packets, or completed transactions per unit time | Measures capacity before, during, and after controls |
| Recovery time | Time from containment or failure declaration to verified restoration of the defined service objective | Measures operational resilience |

Where labels permit, the project may also report true-positive rate/recall, precision, alert volume, mean time to acknowledge, mean time to contain, resource utilization, and scenario reproducibility rate.

### Measurement rules

- Synchronize clocks or record known offsets before collecting time-based metrics.
- Define the start and end event used by every duration metric.
- Record tool versions, rule versions, VM resources, and topology revision.
- Separate sensor performance from network/service performance.
- Report sample size, aggregation method, and uncertainty where appropriate.
- Preserve both the unmitigated baseline and mitigated result for comparison.
- Do not interpret missing alerts as proof of safety; validate sensor visibility and capture completeness.

## 15-sprint roadmap

| Sprint | Theme | Planned outcomes |
|---:|---|---|
| 01 | Lab charter and safety model | Finalize purpose, research questions, authorization template, prohibited actions, stop conditions, and evidence policy |
| 02 | ARM64 platform validation | Select UTM or VMware Fusion; validate ARM64 Linux images, resource budgets, snapshots, and host compatibility |
| 03 | Topology and addressing design | Create Packet Tracer topology, private address plan, trust zones, VLAN/ACL concepts, and interface inventory |
| 04 | Isolated virtual network | Build the executable host-only topology; prove that scenario networks have no unintended external route |
| 05 | Reproducible node baselines | Define minimal client, service, and sensor images; document versions, hardening baseline, and rebuild process |
| 06 | Monitoring foundation | Install and configure Suricata; define EVE JSON handling, timestamps, logging, rotation, and health checks |
| 07 | Packet-analysis workflow | Establish Wireshark capture points, filters, evidence naming, retention, and sensor-visibility validation |
| 08 | Python experiment framework | Create safe manifests, private-range validation, orchestration boundaries, metric schemas, and fail-closed checks |
| 09 | Benign traffic baseline | Define normal workloads and measure clean alert volume, latency, throughput, packet loss, and resource use |
| 10 | Controlled scenario design | Specify authorized, non-destructive lab scenarios with hypotheses, observables, duration limits, and recovery plans |
| 11 | Detection engineering | Develop and tune Suricata rules against labeled lab evidence; document assumptions and expected blind spots |
| 12 | Mitigation and segmentation | Evaluate firewall, ACL, service-hardening, and segmentation changes; compare security and performance effects |
| 13 | Recovery and resilience | Validate snapshots, rebuilds, service restoration checks, recovery-time measurement, and evidence integrity |
| 14 | Telecom integration contract | Define sanitized topology, event, and metric interfaces compatible with the separate Telecom Network Simulation project without modifying or coupling its repository |
| 15 | Final evaluation | Run approved evaluation matrices, analyze detection and performance metrics, document limitations, and publish the final research report inside this repository |

Sprint boundaries are planning units, not permission to execute a scenario. Every executable experiment still requires its own safety review and authorization record.

## Compatibility with Telecom Network Simulation

This project is intentionally separate from the **Telecom Network Simulation** repository. Future integration should use documented, sanitized interfaces rather than shared runtime state or cross-repository modification.

Potential integration artifacts include:

- versioned topology and address-plan schemas;
- abstract asset and link identifiers;
- synthetic event timelines;
- sanitized Suricata event fields;
- aggregate performance and recovery metrics;
- scenario IDs and experiment metadata;
- explicit compatibility versions.

Integration must not export credentials, VM images, sensitive packet captures, real subscriber/customer data, public targets, or attack automation. The telecom repository remains independently versioned and is not modified by this setup.

## Proposed repository structure

```text
.
├── README.md
├── docs/
│   ├── architecture/
│   ├── safety/
│   ├── experiments/
│   └── reports/
├── topologies/
│   ├── packet-tracer/
│   └── schemas/
├── config/
│   ├── suricata/
│   └── lab/
├── scripts/
│   ├── validation/
│   ├── metrics/
│   └── orchestration/
├── tests/
└── results/
    └── sanitized/
```

This is a proposed structure for later sprints. Directories should be added only when they contain reviewed, useful artifacts.

## Contribution and review expectations

Before merging a lab change:

- confirm the change stays within the authorization and isolation model;
- verify that no secrets, real targets, sensitive captures, or third-party data are included;
- document ARM64 compatibility or an explicit exception;
- include validation steps and expected defensive evidence;
- update relevant metrics, topology, and scenario documentation;
- obtain review for changes that affect network isolation, scenario boundaries, or evidence handling.

## Disclaimer

This repository is for lawful, authorized, isolated defensive research and education. It does not grant permission to test any external system. The operator is responsible for obtaining authorization, maintaining isolation, protecting data, and complying with applicable law, policy, and institutional requirements.
