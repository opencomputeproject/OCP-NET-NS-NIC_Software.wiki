<img src="https://146a55aca6f00848c565-a7635525d40ac1c70300198708936b4e.ssl.cf1.rackcdn.com/images/260dcba97e3ed7052274dc53ac1e4d305315bc8e.png" width="125" alt="Networking project logo" />

# Welcome the OCP NIC Software subproject WIKI!

**NIC Software** is a subproject of [OCP Networking](https://github.com/opencomputeproject/OCP-NET-Networking/wiki).

Our goal is to bring together NIC vendors and hyperscaler and other users to spur discussion about relevant NIC features, and then define concrete unambiguous specifications for the API and behavior of each feature.

We aim to ensure that all vendor implementations support the true business requirements of large users. These requirements have historically often been underspecified or shared only with individual vendors (possibly under NDA). Which may lead to feature implementations that prove inapplicable, e.g., due to constraints on scale or lack of necessary telemetry.

For each feature, after reaching consensus, we publish a specification that covers both driver API and behavior in terms of metrics and their threshold values. We aim to share conformance tests that vendors can use to self-certify.

## Charter

The focus is on traditional NIC networking features.

Significant developments are taking place in SmartNICs. But features not strictly related to the core network transmit and receive path are out of scope for this venue. This includes on-board co-processors operating systems and control plane offload.

## Public

This Sub-Project is open to the public and we want to welcome all those who would like to be involved.

*Disclaimer: Please do not submit any confidential information to the Project Community. All presentation materials, proposals, meeting minutes and/or supporting documents are published by OCP and are open to the public in accordance to OCP's Bylaws and IP Policy. This can be found on the [OCP Policies](http://www.opencompute.org/about/ocp-policies/) page. If you have any questions please contact OCP.*

## Project Leadership

### Incubation Committee Representative

TBD

### Sub-Project Leads

* [Jakub Kicinski](mailto:kicinski@fb.com) (Meta)
* [Willem de Bruijn](mailto:willemb@google.com) (Google)

## Specs

* [Core Offloads version 1 PDF](https://www.opencompute.org/documents/ocp-server-nic-core-features-specification-ocp-spec-format-1-pdf)

## Presentations

*In reverse chronological order*

* **2023-07 OCP Incubation Committee Final Review**: overview for spec [v1.0 review](https://docs.google.com/presentation/d/1RnbO9Yrgl3nc-_0BvvpZ6V3-76reV1xl5AFAXsNamZs/edit?usp=sharing)
* **2023-03 OCP Networking Monthly Meeting**: status update on core offloads [slides](https://drive.google.com/file/d/1dUdjp44xvsZYIAtcxyvno_46hOaryjr-/view?usp=sharing)
* **2022 OCP Global Summit**: core offloads: **Hyperscale NICs: performance and features** [slides](https://fntech.sfo2.digitaloceanspaces.com/PresentationMediaUploads/40/2649/OCP-2022-NIC-foundational-offloads-67413e5b30eb9d78cad353bd9968ea63.pdf)
* **2022 OCP Tech Talks**: crypto offload deep dive: **Scalable NIC inline crypto for hyperscale workloads** [slides](https://146a55aca6f00848c565-a7635525d40ac1c70300198708936b4e.ssl.cf1.rackcdn.com/images/47c145a883e583f9d97ac7636bbf21956e9f9295.pdf)
* **2021 OCP Global Summit**: introducing the effort: **NICs for Hyperscale Deployments** [slides](https://fntech.sfo2.digitaloceanspaces.com/PresentationMediaUploads/31/1996/NICs-for-hyperscalers-submission-1-c24cc1465b868b21deb33aec8a5af4d6.pdf) | [video](https://2021ocpglobal.fnvirtual.app/a/event/1996)

## Topics

The area is open for innovation, and new topics are encouraged.

The current list of active topics are

### Telemetry

Define a standard set of network device and queue statistics, with standard names and unambiguous definition of each statistic's meaning.

For Linux based deployments, this builds on and extends the standard **rtnl_link_stats64** and replaces much of the free-form current driver interface exposed through **ethtool -S**.

### Traffic Engineering

Standardize state-of-the-art TE mechanisms.

Develop common support for stateless [generic tunneling offload](https://www.kernel.org/doc/html/latest/networking/segmentation-offloads.html#generic-segmentation-offload). Support TCP segmentation offload, an offload that is indispensible for many workloads, in combination with any tunnel protocols, as opposed to building an offload for each tunnel protocol. Hyperscalers may use protocols, protocol stacks and protocol variants --proprietary or not-- that the vendor cannot always anticipate. Generic tunneling is a requirement for deployment at scale.

Develop industry standard support for [Earliest Departure Time](https://legacy.netdevconf.info/0x12/session.html?evolving-from-afap-teaching-nics-about-time) (EDT) stateless rate limiting offload.

### Flow Steering

Device queues are the basis for scalable networking through load balancing (RSS), as well as task isolation and userspace network stacks.

Define:

1. A common interface for configuring devices queues and RSS groups, including dynamic addition and removal without link downtime.
2. A common interface for steering flows to queue (groups), including expectations on datapath performance and scalability of number of steering rules.

Additionally, define

1. A common queue interface for userspace network stacks like DPDK and [Google SNAP](https://research.google/pubs/pub48630/).

### Crypto

TLS, QUIC, IPSec and other cryptographic protocols cover a huge fraction of all traffic.

Hardware support for offload of these and other protocols is uneven.

Define key requirements, such as support for specific cryptographic algorithms like ChaCha2020-Poly1305, specific protocols such as QUIC and resulting requirements, such as framing and stream re-synchronization.

Current protocols under active work are

1. QUIC: [rfc 9000](https://www.rfc-editor.org/rfc/rfc9000.txt)
2. PSP: scalable tunnel and transport mode protocol developed at Google ([spec on github](https://github.com/google/psp/blob/main/doc/PSP_Arch_Spec.pdf))

### Time Measurement

Expand hardware capabilities from PTP to include high-rate, high-precision timestamps on every packet. Both Rx and Tx.

Accurate time measurement is essential to advanced congestion control (e.g., [Swift](https://dl.acm.org/doi/pdf/10.1145/3387514.3406591)), fleetwide latency SLO monitoring and even applications such as globally distributed databases ([Spanner](https://research.google/pubs/pub39966/)), among potentially others.

## Get Involved

* [Mailing List](https://ocp-all.groups.io/g/OCP-Networking)
* [Networking parent project](http://www.opencompute.org/projects/networking/)
* [Meetings Calendar](https://www.opencompute.org/projects/project-and-ic-meetings-calendar)

## Regular Project Calls

We join the monthly OCP Networking meetings, every second Monday of the month at 10am PT. See the [Meetings Calendar](https://www.opencompute.org/projects/project-and-ic-meetings-calendar) for more details.
