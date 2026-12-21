# Awesome Network Test & Visibility [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of traffic generators, protocol emulators, network emulators, visibility, and security test tools for validating networks, organized by OSI layer and by free vs. paid.

Validating a network takes more than running iperf. To answer "will this survive production?" you need the right traffic, at the right layer and scale, with repeatable automation and clear pass/fail criteria. This list is a starting point for picking the tool for the job, from a packet crafter on a laptop to a 1.6T hardware chassis, with special attention to **AI infrastructure and application testing**.

It is a community effort and it is certainly incomplete. If you know a tool that belongs here, or spot something wrong, please [contribute](#contributing).

**How the list is organized.** Each tool is placed at the layer where it mainly operates:

- **L1** - Physical layer: PHY, SerDes, optics, cables, FEC, BER, and timing.
- **L2-L3** - Ethernet and IP: packet generation, RFC 2544-style benchmarks, switching, routing, and control-plane emulation.
- **L4-L7** - Transport and application: stateful TCP/UDP, HTTP, TLS, DNS, voice, video, and realistic user traffic.

Within each layer, tools are split into **Free & Open Source** and **Commercial**. Tools that span layers appear where they are strongest, and are cross-listed when they are also widely used elsewhere.

**Legend:** `HW` hardware appliance or chassis · `SW` software you run · `VE` virtual or cloud edition · `SaaS` hosted service · `Container` container image · `Lib` library or SDK

## Contents

- [Layer 1 - Physical](#layer-1---physical)
- [Layer 2-3 - Ethernet and IP](#layer-2-3---ethernet-and-ip)
- [Layer 4-7 - Transport and Application](#layer-4-7---transport-and-application)
- [AI Infrastructure and Application Testing](#ai-infrastructure-and-application-testing)
  - [AI Training Fabrics](#ai-training-fabrics)
  - [AI Storage](#ai-storage)
  - [AI Inference Serving](#ai-inference-serving)
  - [AI Application Security](#ai-application-security)
- [Network Emulation and Impairment](#network-emulation-and-impairment)
- [Network Visibility](#network-visibility)
- [Network Security Testing](#network-security-testing)
  - [Security - Layer 2-3](#security---layer-2-3)
  - [Security - Layer 4-7](#security---layer-4-7)
  - [Protocol Fuzzing](#protocol-fuzzing)
  - [Breach and Attack Simulation](#breach-and-attack-simulation)
- [Test Automation and APIs](#test-automation-and-apis)
- [Methodologies and Standards](#methodologies-and-standards)
- [Selection Guide](#selection-guide)
- [Learning Resources](#learning-resources)
- [Contributing](#contributing)

---

## Layer 1 - Physical

Signal integrity, PHY and SerDes validation, optics and cable qualification, FEC and BER analysis, and time synchronization.

### Free & Open Source

- [ethtool](https://www.kernel.org/pub/software/network/ethtool/) - Linux utility to query and control NIC link settings, FEC mode, module EEPROM and DOM, and PHY statistics. `SW`
- [PyVISA](https://github.com/pyvisa/pyvisa) - Python bindings for VISA, the standard way to script BERTs, oscilloscopes, and other L1 instruments. `Lib`
- [linuxptp](https://linuxptp.sourceforge.net/) - IEEE 1588 PTP implementation for Linux, useful for basic timing and synchronization checks. `SW`

### Commercial

- [Keysight Interconnect and Network Performance Tester 1600GE](https://www.keysight.com/us/en/products/interconnect-test/interconnect-and-network-performance-test.html) - 1.6T and 800GE tester for copper and optical interconnects, with FEC and BER analysis and link training and auto-negotiation checks. `HW`
- [Keysight Multirate Test Systems (AresONE)](https://www.keysight.com/us/en/products/network-test/network-test-hardware.html) - Multi-speed 50GE to 800GE systems with PAM4 BER, RS-544 FEC statistics, and L1-L2 traffic. `HW`
- [Keysight M8040A High-Performance BERT](https://www.keysight.com/find/m8040a) - PAM4 and NRZ bit error ratio tester for receiver characterization of high-speed electrical and optical interfaces. `HW`
- [Keysight N1000A DCA-X](https://www.keysight.com/find/n1000a) - Wide-bandwidth sampling oscilloscope used for optical and electrical transmitter compliance such as TDECQ, with 224G IEEE 802.3dj transmitter test software and DCA-M modules for 1.6T optics. `HW`
- [Keysight Metronome Timing System](https://www.keysight.com/us/en/products/network-test/network-test-hardware.html) - Nanosecond-accurate timing synchronization across up to 48 test chassis for large-scale latency measurements. `HW`
- [Anritsu MP1900A Signal Quality Analyzer-R](https://www.anritsu.com/en-us/test-measurement/products/mp1900a) - PAM4 and NRZ BERT for high-speed SerDes, optics, and PCIe/Ethernet PHY test. `HW`
- [Teledyne LeCroy Xena Freya and Edun](https://xenanetworks.com/) - 800GE and 1.6T Ethernet testers with L1 signal integrity, PRBS, FEC analysis, and line-rate traffic. `HW`
- [Teledyne LeCroy SierraNet](https://teledynelecroy.com/protocolanalyzer/ethernet) - Ethernet and Fibre Channel protocol analyzers and jammers for link-level debugging. `HW`
- [VIAVI ONT-800](https://www.viavisolutions.com/en-uk/products/ont-800) - Optical Network Tester for 400G, 800G, and 1.6T optics, PHY, and FEC validation. `HW`
- [EXFO High-Speed Ethernet Test](https://www.exfo.com/en/products/lab-manufacturing-testing/) - Lab and manufacturing testers for transceivers, 400G/800G Ethernet, and optical transport. `HW`
- [Calnex Paragon-neo](https://calnexsol.com/product/paragon-neo/) - Timing and synchronization tester for PTP, SyncE, and time error validation. `HW`

---

## Layer 2-3 - Ethernet and IP

Packet crafting, line-rate generation, throughput and latency benchmarks, switching and routing, and control-plane protocol emulation.

### Free & Open Source

- [TRex](https://trex-tgn.cisco.com/) - DPDK-based stateless and stateful generator with Scapy-defined packets, client emulation (ARP, DHCP, IPv6 ND, IGMP), and a Python API. `SW`
- [Ixia-c Community Edition](https://github.com/open-traffic-generator/ixia-c) - Free, container-native traffic generator controlled through the Open Traffic Generator (OTG) API. `Container`
- [MoonGen](https://github.com/emmericp/MoonGen) - Lua-scriptable DPDK packet generator with hardware timestamping and precise rate control. `SW`
- [Pktgen-DPDK](https://github.com/pktgen/Pktgen-DPDK) - DPDK-based packet generator for raw throughput and PPS benchmarks. `SW`
- [Linux pktgen](https://docs.kernel.org/networking/pktgen.html) - In-kernel packet generator for baseline host and NIC testing. `SW`
- [Ostinato](https://ostinato.org/) - GUI and Python-driven stream-based packet generator; open source core with paid binaries and add-ons. `SW`
- [Scapy](https://scapy.net/) - Python library for crafting, sending, sniffing, and dissecting packets. `Lib`
- [tcpreplay](https://tcpreplay.appneta.com/) - Replays PCAP files at controlled rates, with tools to rewrite addresses. `SW`
- [packETH](https://github.com/jemcek/packETH) - GUI and CLI Ethernet packet generator. `SW`
- [BNG Blaster](https://github.com/rtbrick/bngblaster) - Emulates broadband subscribers (PPPoE, IPoE, L2TP) and routing protocols (BGP, IS-IS, OSPF, LDP) at scale. `SW`
- [GoBGP](https://github.com/osrg/gobgp) - BGP implementation in Go, often used to inject and scale routes in lab tests. `SW`
- [ExaBGP](https://github.com/Exa-Networks/exabgp) - Scriptable BGP speaker for route injection and control-plane testing. `SW`
- [iperf3](https://github.com/esnet/iperf) - Standard tool for TCP, UDP, and SCTP throughput between two hosts; listed here because it is the usual first L3 bandwidth check. `SW`

### Commercial

- [Keysight IxNetwork](https://www.keysight.com/us/en/products/network-test/protocol-load-test/ixnetwork.html) - L2-L3 traffic and protocol emulation of routing, switching, MPLS, segment routing, EVPN, and access protocols at scale, with REST and Python (RestPy) APIs. `SW` `VE`
- [Keysight Novus Load Modules and XGS Chassis](https://www.keysight.com/us/en/products/network-test/network-test-hardware/novus-load-modules.html) - 10GE to 100GE load modules and the 12-slot XGS chassis for multi-user labs. `HW`
- [Keysight Novus ONE PLUS](https://www.keysight.com/us/en/products/network-test/network-test-hardware.html) - Compact fixed appliance for L2-L7 switching, routing, and security testing. `HW`
- [Keysight AresONE](https://www.keysight.com/us/en/products/network-test/network-test-hardware.html) - High-density 400GE and 800GE test systems with protocol-accurate traffic and FEC validation. `HW`
- [Keysight AresONE Plus 1600GE](https://www.keysight.com/us/en/products/ethernet-traffic-emulation/hardware-accelerators-for-protocol-and-load-test/aresone-1600ge.html) - Eight-port 1.6T Ethernet test system in 2U for high-density switch fabric testing and AI workload emulation. `HW`
- [Keysight Switch and Edge Router Tester (SERT) 1600GE](https://www.keysight.com/us/en/product/941-0142/sert-1600ge-2-port-rhs.html) - 1.6T test platform for data center switch fabrics and edge routers. `HW`
- [Keysight Ultra-High Density Test Systems](https://www.keysight.com/us/en/products/network-test/network-test-hardware.html) - Space-efficient systems with up to 32x100GE or 16x400GE ports for open networking and cloud. `HW`
- [Keysight Elastic Network Generator (KENG)](https://www.keysight.com/us/en/products/network-test/protocol-load-test/keysight-elastic-network-generator.html) - Commercial OTG-based traffic and protocol engine for CI/CD, extending Ixia-c with protocol emulation and hardware support. `Container` `HW`
- [Keysight IxANVL](https://www.keysight.com/us/en/products/network-test/protocol-load-test/ixanvl.html) - Automated, standards-based conformance and interoperability tests for L2-L3 protocols. `SW`
- [Keysight IxVerify](https://www.keysight.com/us/en/products/ethernet-traffic-emulation/protocol-and-load-test-l2-3-emulation-software/ixverify.html) - Pre-silicon validation of Ethernet ASICs on simulation and hardware-emulation platforms. `SW`
- [VIAVI TestCenter](https://www.viavisolutions.com/en-us/products/testcenter) - L2-L3 traffic and protocol emulation platform; formerly Spirent TestCenter, now part of VIAVI. `HW` `VE`
- [Teledyne LeCroy Xena Valkyrie and Freya](https://xenanetworks.com/) - Ethernet traffic generation and analysis from 1GE to 800GE, with a free Python API (XOA). `HW`
- [EXFO Ethernet and transport testers](https://www.exfo.com/en/products/lab-manufacturing-testing/) - RFC 2544 and Y.1564 service testing for Ethernet and transport networks. `HW`
- [Anritsu Network Master](https://www.anritsu.com/en-us/test-measurement/products/mt1000a) - Portable Ethernet, OTN, and transport tester for field and lab. `HW`

---

## Layer 4-7 - Transport and Application

Stateful TCP and UDP sessions, connections per second, application mixes, HTTP and APIs, TLS, DNS, voice, video, and user experience.

### Free & Open Source

- [iperf3](https://github.com/esnet/iperf) - TCP, UDP, and SCTP throughput measurement between two endpoints. `SW`
- [netperf](https://github.com/HewlettPackard/netperf) - Request/response and bulk-transfer benchmarks for TCP and UDP. `SW`
- [TRex ASTF](https://trex-tgn.cisco.com/trex/doc/trex_astf.html) - TRex advanced stateful mode with a real TCP stack, for NAT, DPI, firewall, and load balancer testing. `SW`
- [WARP17](https://github.com/Juniper/warp17) - DPDK-based stateful TCP and HTTP traffic generator. `SW`
- [k6](https://github.com/grafana/k6) - Scriptable load testing for HTTP, WebSocket, and gRPC, built for CI/CD. `SW`
- [Apache JMeter](https://jmeter.apache.org/) - Long-standing load testing tool for HTTP, JDBC, LDAP, JMS, TCP, and FTP. `SW`
- [Locust](https://locust.io/) - Distributed load testing with user behavior written in Python. `SW`
- [Gatling](https://gatling.io/) - High-performance HTTP and WebSocket load testing; open source core with a commercial edition. `SW`
- [wrk2](https://github.com/giltene/wrk2) - Constant-throughput HTTP benchmark with accurate tail-latency recording. `SW`
- [Vegeta](https://github.com/tsenart/vegeta) - HTTP load testing CLI and library at a constant request rate. `SW`
- [Fortio](https://fortio.org/) - Constant-QPS HTTP, gRPC, and TCP load testing with latency histograms, popular for service mesh testing. `SW`
- [h2load](https://nghttp2.org/documentation/h2load-howto.html) - Benchmark tool for HTTP/2 and HTTP/3. `SW`
- [dnsperf](https://github.com/DNS-OARC/dnsperf) - DNS query performance and resolver capacity testing. `SW`
- [SIPp](https://github.com/SIPp/sipp) - SIP call-flow and RTP traffic generator for VoIP testing. `SW`

### Commercial

- [Keysight IxLoad](https://www.keysight.com/us/en/products/network-test/protocol-load-test/ixload.html) - Stateful L4-L7 emulation of realistic users and servers for web, video, voice, VPN, and application delivery. `SW` `VE`
- [Keysight CyPerf](https://www.keysight.com/us/en/products/network-test/cloud-test/cyperf.html) - Cloud-native, agent-based application and security traffic for hybrid, multi-cloud, SASE, and zero-trust networks. `SW` `VE`
- [Keysight IxChariot](https://www.keysight.com/us/en/products/network-test/ixchariot.html) - Distributed endpoint application emulation measuring throughput, latency, jitter, and MOS for voice, video, and data. `SW`
- [Keysight Hawkeye](https://www.keysight.com/us/en/products/network-visibility/hawkeye.html) - Active network monitoring with synthetic tests between endpoints to validate performance in production. `SW`
- [Keysight LoadCore](https://www.keysight.com/us/en/product/P8900S/loadcore-core-network-solutions.html) - Cloud-native 4G and 5G core network test, emulating subscribers and network functions. `SW`
- [Keysight CloudStorm Load Modules](https://www.keysight.com/us/en/products/network-test/network-test-hardware.html) - High-performance L4-L7 load modules for IxLoad and BreakingPoint in XGS chassis. `HW`
- [VIAVI Avalanche](https://www.viavisolutions.com/en-us/products/avalanche) - Stateful L4-L7 application and capacity testing; formerly Spirent, now part of VIAVI. `HW` `VE`
- [VIAVI CyberFlood](https://www.viavisolutions.com/en-us/products/cyberflood) - Application and security performance testing on appliances, virtual, and container form factors; formerly Spirent. `HW` `VE`
- [Teledyne LeCroy Xena Vulcan](https://xenanetworks.com/legacy/) - Stateful L4-L7 traffic generation and analysis; now listed by Xena as a legacy product. `HW`
- [Fortinet FortiTester](https://docs.fortinet.com/fortitester) - Network performance and security test appliance and VM. `HW` `VE`
- [Grafana Cloud k6](https://grafana.com/products/cloud/performance-load-testing-k6/) - Managed, distributed k6 execution. `SaaS`
- [BlazeMeter](https://www.blazemeter.com/) - JMeter-compatible load testing at cloud scale. `SaaS`
- [OpenText LoadRunner](https://www.opentext.com/products/professional-performance-engineering) - Enterprise performance testing with broad protocol support. `SW` `SaaS`
- [Tricentis NeoLoad](https://www.tricentis.com/products/performance-testing-neoload) - Performance testing for web, mobile, and enterprise apps. `SW` `SaaS`

---

## AI Infrastructure and Application Testing

AI clusters push networks harder than almost any other workload: lossless RoCEv2 fabrics, synchronized collective traffic, 400G to 1.6T links, and inference services where tail latency is the user experience. This section covers testing across that whole stack, from the training fabric up to the LLM application and its security controls.

### AI Training Fabrics

RDMA and RoCEv2, congestion control (ECN, PFC, DCQCN), collective communication patterns (all-reduce, all-to-all), and job completion time.

#### Free & Open Source

- [perftest](https://github.com/linux-rdma/perftest) - RDMA bandwidth and latency microbenchmarks such as ib_write_bw and ib_send_lat. `SW`
- [NCCL Tests](https://github.com/NVIDIA/nccl-tests) - Benchmarks for NCCL collective operations across GPUs and nodes. `SW`
- [RCCL Tests](https://github.com/ROCm/rccl-tests) - Collective benchmarks for AMD GPUs using RCCL. `SW`
- [OSU Micro-Benchmarks](https://mvapich.cse.ohio-state.edu/benchmarks/) - MPI, collective, and point-to-point latency and bandwidth benchmarks for HPC and AI clusters. `SW`
- [PARAM](https://github.com/facebookresearch/param) - Communication and compute microbenchmarks and trace replay for AI training workloads. `SW`
- [ASTRA-sim](https://github.com/astra-sim/astra-sim) - Simulator for distributed training systems and their network fabrics. `SW`
- [MLPerf Training](https://github.com/mlcommons/training) - Industry-standard end-to-end training benchmarks from MLCommons. `SW`

#### Commercial

- [Keysight AI Data Center Builder](https://www.keysight.com/us/en/products/network-test/protocol-load-test/kai-data-center-builder.html) - Emulates AI training workloads and collective operations on real network hardware to benchmark fabrics without a full GPU cluster. `SW` `HW`
- [Keysight Fabric Emulator](https://www.keysight.com/us/en/products/network-test/network-test-hardware.html) - Emulates a full Clos data center topology on one appliance to validate NICs, DPUs, and switches. `HW`
- [Keysight AresONE and AresONE Plus 1600GE](https://www.keysight.com/us/en/products/ethernet-traffic-emulation/hardware-accelerators-for-protocol-and-load-test/aresone-1600ge.html) - 400GE to 1.6T RoCEv2, congestion, and AI workload emulation testing with IxNetwork. `HW`
- [Keysight Interconnect and Network Performance Tester 1600GE](https://www.keysight.com/us/en/products/interconnect-test/interconnect-and-network-performance-test.html) - Validates 800G and 1.6T optics and cables used in AI back-end fabrics. `HW`
- [VIAVI AI Data Center Networking Test](https://www.viavisolutions.com/en-us/solutions/ai-data-center-networking-test) - TestCenter-based RoCEv2 and high-speed Ethernet testing for AI fabrics, including the TestCenter D2 1.6T appliance and Ultra Ethernet Transport emulation; formerly Spirent. `HW`
- [Teledyne LeCroy Xena Freya and Edun](https://xenanetworks.com/) - 800GE and 1.6T Ethernet testing with RoCEv2 and congestion scenarios. `HW`

### AI Storage

Checkpointing and data-loading traffic between GPUs and storage.

- [MLPerf Storage](https://github.com/mlcommons/storage) - MLCommons benchmark that emulates AI training I/O patterns against storage systems. `SW`
- [fio](https://github.com/axboe/fio) - Flexible I/O tester for block and file storage, including NVMe-oF and network file systems. `SW`
- [elbencho](https://github.com/breuner/elbencho) - Distributed storage benchmark for file, block, and S3, with GPU Direct Storage support. `SW`

### AI Inference Serving

Load and latency testing of LLM and model-serving endpoints: time to first token (TTFT), inter-token latency, tokens per second, and concurrency limits.

#### Free & Open Source

- [AIPerf](https://github.com/ai-dynamo/aiperf) - NVIDIA benchmarking tool for generative AI inference servers and OpenAI-compatible APIs; successor to GenAI-Perf. `SW`
- [GuideLLM](https://github.com/vllm-project/guidellm) - Load testing and SLO evaluation for LLM deployments. `SW`
- [vLLM benchmarks](https://github.com/vllm-project/vllm/tree/main/benchmarks) - Serving throughput and latency benchmarks included with vLLM. `SW`
- [Inference Perf](https://github.com/kubernetes-sigs/inference-perf) - Kubernetes SIG benchmarking tool for GenAI inference servers, with realistic load patterns and model-server metrics. `SW`
- [InferenceX](https://github.com/SemiAnalysisAI/InferenceX) - Open, vendor-neutral benchmark of LLM serving performance across accelerators and serving stacks, with public results. `SW`
- [LLMPerf](https://github.com/ray-project/llmperf) - Load and correctness testing for LLM APIs. `SW`
- [MLPerf Inference](https://github.com/mlcommons/inference) - Industry-standard inference benchmarks from MLCommons. `SW`
- [k6](https://github.com/grafana/k6) and [Locust](https://locust.io/) - General-purpose load tools that work well against OpenAI-compatible HTTP APIs. `SW`

#### Commercial

- [Keysight AI Inference Builder](https://www.keysight.com/us/en/products/ethernet-traffic-emulation/protocol-and-load-test-l4-7-emulation-software/kai-inference-builder.html) - Replays realistic prompt traffic at controlled load and correlates user-side metrics with server and GPU telemetry to find bottlenecks in inference stacks. `SW`
- [VIAVI CyberFlood AI Inference Testing](https://www.viavisolutions.com/en-us/literature/cyberflood-ai-inference-testing-data-sheet-en.pdf) - Emulates AI inference traffic to test the capacity and security of the infrastructure in front of models; formerly Spirent. `HW` `VE`

### AI Application Security

Prompt injection, jailbreaks, data leakage, and validation of AI guardrails and gateways.

#### Free & Open Source

- [garak](https://github.com/NVIDIA/garak) - NVIDIA LLM vulnerability scanner that probes for jailbreaks, prompt injection, leakage, and more. `SW`
- [PyRIT](https://github.com/Azure/PyRIT) - Microsoft framework for automated red teaming of generative AI systems. `Lib`
- [promptfoo](https://github.com/promptfoo/promptfoo) - LLM evaluation and red-teaming CLI with CI/CD integration. `SW`
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) - Reference list of the most critical LLM application risks, useful for building test plans.

#### Commercial

- [Keysight CyPerf](https://www.keysight.com/us/en/products/network-test/cloud-test/cyperf.html) - Includes LLM application traffic and prompt-injection and API-intercept attacks for validating AI guardrails and security gateways. `SW` `VE`
- [Keysight BreakingPoint](https://www.keysight.com/us/en/products/network-security/breakingpoint.html) - Application and Threat Intelligence updates include LLM prompt-injection strikes for testing inline security devices. `HW` `VE`

---

## Network Emulation and Impairment

Add latency, jitter, loss, reordering, and bandwidth limits to see how systems behave on real-world networks. These tools work on traffic in flight, mostly at L2-L3.

### Free & Open Source

- [netem](https://man7.org/linux/man-pages/man8/tc-netem.8.html) - Linux qdisc for delay, jitter, loss, duplication, corruption, and reordering. `SW`
- [Toxiproxy](https://github.com/Shopify/toxiproxy) - TCP proxy for injecting latency, bandwidth limits, and failures in application tests. `SW`
- [Pumba](https://github.com/alexei-led/pumba) - Chaos and network impairment for Docker containers, built on netem. `SW`

### Commercial

- [Keysight Network Emulator 3](https://www.keysight.com/us/en/products/network-test/network-test-hardware/network-emulator-3.html) - Line-rate hardware impairment of latency, jitter, loss, and bandwidth for lab replication of real networks. `HW`
- [Teledyne LeCroy Xena Chimera](https://xenanetworks.com/) - Ethernet network impairment emulator up to 100GE. `HW`
- [Calnex SNE and SNE-X](https://calnexsol.com/products/network-emulation/) - Network emulators for WAN, cloud, and timing impairments. `HW`
- [Apposite Netropy](https://www.apposite-tech.com/) - WAN emulators for latency, loss, and bandwidth impairment. `HW` `VE`

---

## Network Visibility

Test needs visibility. Taps, packet brokers, and capture tools let you see what traffic actually crossed the device under test, feed analyzers and security tools, and confirm results in production. Most of these work at L1-L2 (taps, bypass) or L2-L7 (packet brokers and analysis).

### Free & Open Source

- [Wireshark](https://www.wireshark.org/) - Packet capture and protocol analyzer with thousands of dissectors; TShark is its CLI. `SW`
- [tcpdump](https://www.tcpdump.org/) - Command-line packet capture built on libpcap. `SW`
- [Arkime](https://github.com/arkime/arkime) - Large-scale indexed full packet capture and search. `SW`
- [Zeek](https://zeek.org/) - Network analysis framework that turns traffic into rich protocol logs. `SW`
- [Suricata](https://suricata.io/) - IDS, IPS, and network security monitoring engine with protocol logging. `SW`
- [ntopng](https://github.com/ntop/ntopng) - Web-based traffic and flow analysis; open source core with commercial editions. `SW`
- [pmacct](https://github.com/pmacct/pmacct) - Collects and exports NetFlow, IPFIX, sFlow, and BGP and BMP data. `SW`
- [GoFlow2](https://github.com/netsampler/goflow2) - High-performance NetFlow, IPFIX, and sFlow collector. `SW`

### Commercial

- [Keysight Vision Network Packet Brokers](https://www.keysight.com/us/en/products/network-visibility/network-packet-brokers.html) - Vision series packet brokers (such as Vision 400 and Vision E400S) that filter, deduplicate, load-balance, and decrypt traffic for monitoring and security tools. `HW`
- [Keysight Vision NPB software stacks](https://www.keysight.com/us/en/products/network-visibility/network-packet-brokers.html) - Add-on feature sets: PacketStack (packet processing), AppStack (application intelligence), SecureStack (decryption and masking), NetStack, MobileStack, and TradeStack. `SW`
- [Keysight Vision Edge OS](https://www.keysight.com/us/en/product/LIC-NPBSW-1PX/vision-edge-os.html) - Packet broker operating system for Vision Edge hardware. `SW`
- [Keysight Vision Orchestrator](https://www.keysight.com/us/en/product/SUB-KVO-10D/keysight-vision-orchestrator.html) - Central management for fleets of Vision packet brokers. `SW`
- [Keysight Fabric Controller](https://www.keysight.com/us/en/products/network-visibility/network-packet-brokers/ifc-centralized-manager.html) - Centralized manager for multiple packet brokers operating as one visibility fabric. `SW`
- [Keysight Network Taps](https://www.keysight.com/us/en/products/network-visibility/network-taps.html) - Passive and active copper and optical taps for a complete, unaltered copy of link traffic. `HW`
- [Keysight iBypass Switches](https://www.keysight.com/us/en/products/network-visibility/bypass-switches.html) - External bypass switches that keep links up when inline security tools fail or are serviced. `HW`
- [Keysight Aggregators](https://www.keysight.com/us/en/products/network-visibility/aggregators.html) - Tap aggregation for feeding several links to fewer tools. `HW`
- [Keysight CloudLens](https://www.keysight.com/us/en/products/network-visibility/cloud-visibility/cloudlens-software-suite.html) - Packet-level visibility for public, private, and hybrid clouds and Kubernetes. `SW`
- [Keysight Hawkeye](https://www.keysight.com/us/en/products/network-visibility/hawkeye.html) - Active performance monitoring with synthetic endpoint tests. `SW`
- [Keysight TimeKeeper](https://www.keysight.com/us/en/products/network-visibility/trade-monitoring.html) - Precision clock synchronization and timestamping, used in trade monitoring. `SW`
- [Gigamon GigaVUE](https://www.gigamon.com/) - Packet brokers and a deep observability pipeline for physical, virtual, and cloud networks. `HW` `VE`
- [Arista DANZ Monitoring Fabric](https://www.arista.com/en/products/danz-monitoring-fabric) - Switch-based monitoring fabric for packet brokering and recording. `HW` `SW`
- [NETSCOUT nGenius](https://www.netscout.com/) - Packet flow switches and packet-based performance analysis. `HW` `SW`
- [cPacket](https://www.cpacket.com/) - Packet brokers, capture, and analytics for hybrid networks. `HW` `VE`
- [APCON](https://www.apcon.com/) - Network packet brokers and taps. `HW`
- [Garland Technology](https://www.garlandtechnology.com/) - Network taps, bypass, and packet brokers. `HW`
- [Profitap](https://www.profitap.com/) - Network taps and portable capture appliances. `HW`
- [Cubro](https://www.cubro.com/en/) - Network taps and packet brokers. `HW`
- [Niagara Networks](https://www.niagaranetworks.com/) - Taps, bypass switches, and packet brokers. `HW`

---

## Network Security Testing

Tools that validate security controls such as NGFWs, IPS and IDS, WAFs, DDoS mitigation, VPNs, and zero-trust enforcement. They mix legitimate traffic with attacks, malware, and evasions, fuzz protocol implementations, or run breach and attack simulation (BAS).

**Scope.** This section covers security traffic and attack emulation, protocol fuzzing, and BAS. General vulnerability scanners and penetration testing toolkits are out of scope. There is no separate L1 section, because physical-layer security testing is rare outside specialist labs.

> Use these tools only on systems you own or have written permission to test.

### Security - Layer 2-3

Volumetric DDoS, ACL and firewall rule validation, IPsec, and malformed-packet handling.

#### Free & Open Source

- [hping3](https://github.com/antirez/hping) - TCP/IP packet crafting for firewall rule, ACL, and rate-limit validation. `SW`
- [Scapy](https://scapy.net/) - Crafts malformed, fragmented, and spoofed packets for negative testing. `Lib`
- [TRex](https://trex-tgn.cisco.com/) - High-rate stateless traffic for SYN-flood and volumetric DDoS mitigation testing. `SW`
- [tcpreplay](https://tcpreplay.appneta.com/) - Replays attack PCAPs at controlled rates for IDS and IPS regression. `SW`
- [Yersinia](https://github.com/tomac/yersinia) - Layer 2 protocol attack framework for STP, CDP, DHCP, 802.1Q, and others. `SW`

#### Commercial

- [Keysight BreakingPoint](https://www.keysight.com/us/en/products/network-security/breakingpoint.html) - Combines application traffic, exploits, malware, DDoS, and evasions in one test, with IPsec and SSL/TLS at scale. `HW` `VE`
- [Keysight BreakingPoint Cloud](https://www.keysight.com/us/en/products/network-security/breakingpoint-cloud.html) - Hosted DDoS simulation to test mitigation services and on-premises defenses. `SaaS`
- [Keysight IxNetwork](https://www.keysight.com/us/en/products/network-test/protocol-load-test/ixnetwork.html) - Control-plane scale, MACsec, and IPsec emulation for validating secure transport. `SW` `HW`
- [VIAVI TestCenter](https://www.viavisolutions.com/en-us/products/testcenter) - L2-L3 security and DDoS traffic testing; formerly Spirent. `HW` `VE`

### Security - Layer 4-7

NGFW, IPS, WAF, SSL/TLS inspection, SASE, and zero-trust validation with mixed legitimate and malicious application traffic.

#### Free & Open Source

- [TRex ASTF](https://trex-tgn.cisco.com/trex/doc/trex_astf.html) - Stateful L7 profiles to stress NAT, DPI, and firewall session tables. `SW`
- [tmNIDS](https://github.com/3CORESec/testmynids.org) - Simple scripts that trigger well-known IDS signatures to confirm detections work. `SW`
- [GoTestWAF](https://github.com/wallarm/gotestwaf) - Sends attack payloads over HTTP, gRPC, and GraphQL to evaluate WAF and API gateway detection. `SW`
- [Metasploit Framework](https://github.com/rapid7/metasploit-framework) - Exploit framework for controlled IPS and endpoint validation; Metasploit Pro is the commercial edition. `SW`

#### Commercial

- [Keysight BreakingPoint](https://www.keysight.com/us/en/products/network-security/breakingpoint.html) - Large library of application protocols, attacks, and malware with Application and Threat Intelligence (ATI) updates. `HW` `VE`
- [Keysight BreakingPoint QuickTest](https://www.keysight.com/us/en/products/network-security/breakingpoint-quicktest.html) - Ready-made security and performance methodologies, including NetSecOPEN. `SW`
- [Keysight CyPerf](https://www.keysight.com/us/en/products/network-test/cloud-test/cyperf.html) - Mixes application and attack traffic across hybrid and cloud paths to test SASE, NGFW, and zero-trust controls. `SW` `VE`
- [Keysight IxLoad](https://www.keysight.com/us/en/products/network-test/protocol-load-test/ixload.html) - Stateful traffic through VPN gateways, firewalls, and TLS inspection at scale. `SW` `HW`
- [Keysight TrafficREWIND](https://www.keysight.com/us/en/products/network-security/trafficrewind.html) - Turns production traffic patterns into BreakingPoint test profiles. `SW`
- [VIAVI CyberFlood](https://www.viavisolutions.com/en-us/products/cyberflood) - Application, attack, and malware traffic for NGFW and security performance testing; formerly Spirent. `HW` `VE`
- [VIAVI Avalanche](https://www.viavisolutions.com/en-us/products/avalanche) - L4-L7 capacity testing of firewalls, VPNs, and proxies; formerly Spirent. `HW` `VE`
- [VIAVI TeraVM](https://www.viavisolutions.com/en-uk/literature/teravm-specifications-data-sheets-en.pdf) - Virtualized application and security test, including VPN client emulation and SASE and ZTNA performance testing. `VE`
- [Fortinet FortiTester](https://docs.fortinet.com/fortitester) - Security effectiveness and performance testing with CVE-based attack replay. `HW` `VE`

### Protocol Fuzzing

Sending malformed and unexpected input to protocol implementations to find crashes and vulnerabilities.

#### Free & Open Source

- [boofuzz](https://github.com/jtpereyda/boofuzz) - Python network protocol fuzzing framework, successor to Sulley. `Lib`
- [AFLNet](https://github.com/aflnet/aflnet) - Greybox fuzzer for stateful network protocol servers. `SW`
- [Scapy fuzz()](https://scapy.readthedocs.io/en/latest/usage.html#fuzzing) - Randomizes packet fields for quick fuzz campaigns. `Lib`

#### Commercial

- [Black Duck Defensics](https://www.blackduck.com/fuzz-testing.html) - Generational fuzzing with hundreds of protocol test suites. `SW`
- [Keysight BreakingPoint](https://www.keysight.com/us/en/products/network-security/breakingpoint.html) - Built-in protocol fuzzing alongside application and attack traffic. `HW` `VE`
- [Keysight IoT Security Assessment](https://www.keysight.com/us/en/products/network-security/iot-security-assessment.html) - Automated security testing of IoT and embedded devices, including protocol fuzzing. `SW`
- [Keysight Automotive Cybersecurity Penetration Test Platform](https://www.keysight.com/us/en/products/security-device-testing/automotive-cybersecurity-testing.html) - Security testing of in-vehicle networks and ECUs. `HW` `SW`

### Breach and Attack Simulation

Safe, continuous simulation of attacker behavior on production networks to verify that controls detect and block it. These tools span L3-L7.

#### Free & Open Source

- [MITRE Caldera](https://github.com/apache/caldera) - Automated adversary emulation mapped to MITRE ATT&CK. `SW`
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) - Library of small ATT&CK-mapped tests for detection engineering. `SW`
- [Infection Monkey](https://github.com/guardicore/monkey) - Open source BAS tool that tests lateral movement and segmentation. `SW`

#### Commercial

- [Keysight Threat Simulator](https://www.keysight.com/us/en/products/network-security/threat-simulator.html) - BAS platform with agents that safely run attacks across the network and map results to MITRE ATT&CK. `SaaS`
- [Keysight Cyber Training Simulator](https://www.keysight.com/us/en/products/network-test/keysight-cyber-training-simulator.html) - Cyber range for security team training and exercises. `SW`
- [AttackIQ](https://www.attackiq.com/) - BAS platform built around MITRE ATT&CK. `SaaS`
- [Cymulate](https://cymulate.com/) - Exposure validation and BAS platform. `SaaS`
- [Picus Security](https://www.picussecurity.com/) - Security control validation and BAS. `SaaS`
- [SafeBreach](https://www.safebreach.com/) - BAS with a large attack playbook. `SaaS`
- [Pentera](https://pentera.io/) - Automated security validation and penetration testing. `SW`

---

## Test Automation and APIs

- [Open Traffic Generator (OTG)](https://otg.dev/) - Vendor-neutral, model-driven API for traffic generators, so one test can run on software or hardware generators.
- [snappi](https://github.com/open-traffic-generator/snappi) - Python SDK for OTG.
- [gosnappi](https://github.com/open-traffic-generator/snappi/tree/main/gosnappi) - Go SDK for OTG.
- [OTG Examples](https://github.com/open-traffic-generator/otg-examples) - Ready-to-run OTG lab examples with Containerlab and CI.
- [Containerlab](https://containerlab.dev/) - Container-based network topologies for reproducible virtual labs.
- [ixnetwork_restpy](https://github.com/OpenIxia/ixnetwork_restpy) - Python client for the IxNetwork REST API.
- [TRex Python API](https://github.com/cisco-system-traffic-generator/trex-core) - Python automation for TRex stateless and stateful modes.
- [XOA Python API](https://github.com/xenanetworks/open-automation-python-api) - Python API for Teledyne LeCroy Xena testers.
- [pyATS](https://github.com/CiscoTestAutomation/pyats) - Python test framework for network devices.
- [pytest](https://docs.pytest.org/) - Python test framework with fixtures, assertions, and reporting.
- [Robot Framework](https://robotframework.org/) - Keyword-driven automation for readable test suites.

---

## Methodologies and Standards

- [RFC 2544](https://www.rfc-editor.org/rfc/rfc2544) - Benchmarking methodology for network interconnect devices.
- [RFC 2889](https://www.rfc-editor.org/rfc/rfc2889) - Benchmarking methodology for LAN switching devices.
- [RFC 3918](https://www.rfc-editor.org/rfc/rfc3918) - Multicast benchmarking methodology.
- [RFC 6349](https://www.rfc-editor.org/rfc/rfc6349) - Framework for TCP throughput testing.
- [RFC 9411](https://www.rfc-editor.org/rfc/rfc9411) - Benchmarking methodology for network security device performance.
- [ITU-T Y.1564](https://www.itu.int/rec/T-REC-Y.1564) - Ethernet service activation test methodology.
- [IETF BMWG](https://datatracker.ietf.org/wg/bmwg/about/) - The IETF Benchmarking Methodology Working Group.
- [NetSecOPEN](https://www.netsecopen.org/) - Open standards for network security device performance testing.
- [Ultra Ethernet Consortium](https://ultraethernet.org/) - Specifications for Ethernet in AI and HPC fabrics.

---

## Selection Guide

| If you need to test... | Free starting point | Commercial options |
|---|---|---|
| Optics, cables, PHY, FEC, BER | ethtool, PyVISA | Keysight INPT 1600GE and M8040A, Anritsu MP1900A, VIAVI ONT-800, Xena Freya and Edun |
| Switch or router PPS and throughput | TRex, Pktgen-DPDK, MoonGen | Keysight IxNetwork with AresONE or Novus, VIAVI TestCenter, Xena Valkyrie |
| Routing scale and convergence | BNG Blaster, GoBGP, ExaBGP | Keysight IxNetwork, VIAVI TestCenter |
| CI/CD and container labs | Ixia-c CE with snappi and Containerlab | Keysight KENG |
| Stateful L4-L7 capacity | TRex ASTF, WARP17 | Keysight IxLoad or CyPerf, VIAVI Avalanche or CyberFlood, Xena Vulcan |
| APIs and microservices | k6, Locust, Gatling, Fortio | Grafana Cloud k6, BlazeMeter, LoadRunner, NeoLoad |
| Seeing the traffic under test | Wireshark, tcpdump, Arkime | Keysight Vision packet brokers, taps, and CloudLens, Gigamon, Arista DMF, cPacket |
| WAN impairment | netem, Toxiproxy | Keysight Network Emulator 3, Calnex SNE, Xena Chimera, Apposite Netropy |
| NGFW, IPS, or DDoS validation | TRex, tcpreplay, tmNIDS | Keysight BreakingPoint or CyPerf, VIAVI CyberFlood, FortiTester |
| Protocol robustness | boofuzz, AFLNet | Black Duck Defensics, Keysight BreakingPoint |
| Security control validation in production | Caldera, Atomic Red Team | Keysight Threat Simulator, AttackIQ, Cymulate, Picus, SafeBreach |
| AI training fabric and RoCEv2 | perftest, NCCL Tests, PARAM | Keysight AI Data Center Builder and AresONE, VIAVI TestCenter, Xena |
| LLM inference capacity and latency | AIPerf, GuideLLM, vLLM benchmarks | Keysight AI Inference Builder, VIAVI CyberFlood |
| LLM application security | garak, PyRIT, promptfoo | Keysight CyPerf and BreakingPoint |

---

## Learning Resources

- [Open Traffic Generator documentation](https://otg.dev/) - OTG model, clients, and examples.
- [TRex documentation](https://trex-tgn.cisco.com/trex/doc/) - Stateless, stateful, and emulation guides.
- [Containerlab documentation](https://containerlab.dev/) - Lab topologies and examples.
- [NetSecOPEN test methodology](https://www.netsecopen.org/) - Security device test methodology and certification.

---

## Notes on Vendors

Commercial entries are described factually and in the same format for every vendor. Product names and ownership change; for example, VIAVI acquired Spirent's high-speed Ethernet, network security, and channel emulation business in 2025, so TestCenter, Avalanche, and CyberFlood now appear under VIAVI. Please open an issue or pull request if anything is out of date.

**Disclosure:** the maintainer works for Keysight Technologies. This is a personal project, and it is not endorsed by or affiliated with any vendor.

## Contributing

This list is maintained by people who test networks for a living, and no one knows every tool. Corrections, additions, and better descriptions are all welcome, and first-time contributors are very welcome too.

- **Add a tool:** open a pull request that adds one line in the right layer and the right Free or Commercial group.
- **Fix something:** if a link is broken, a product was renamed, or a description is wrong, a small pull request or an issue is perfect.
- **Not sure where it fits?** Open an issue and we can figure it out together.

Please read the [contribution guidelines](contributing.md) for the entry format. Vendors are welcome to submit their own products, as long as the description is factual.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
