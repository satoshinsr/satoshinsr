# Omar

**Computer Engineering Lecturer & Systems Builder**

I teach computer engineering and build the tools I want to use, mostly for Windows PCs and small lab networks. I like software that runs on your own machine and tells you what it can't do.

The work here is a mix of systems engineering, local-first automation, IoT and networking labs, and teaching material.

## Projects

### Networking, Security & Lab Tooling

- **[pcap-triage](https://github.com/satoshinsr/pcap-triage)** reads a saved packet capture offline and reports who talked to whom, what crossed the wire in plaintext, and which DNS or TCP traffic deserves a closer look. Python, scapy.
- **[ssh-honeypot-replay](https://github.com/satoshinsr/ssh-honeypot-replay)** reads saved SSH login logs, in `auth.log` or Cowrie JSON format, and reports who was guessing passwords, which usernames they tried, and whether anyone got in. It prints suggested firewall rules and never runs them. Python.
- **[pi-net-baseline](https://github.com/satoshinsr/pi-net-baseline)** is a read-only audit for Raspberry Pi OS and other Debian-family hosts. It checks SSH, the firewall, listening TCP ports, Mosquitto, automatic updates and failed logins, and gives a command to fix each problem. Python.
- **[mqtt-anomaly-watch](https://github.com/satoshinsr/mqtt-anomaly-watch)** replays a log of MQTT messages, or listens to a live broker, and reports clients without TLS or a login, publish bursts, over-wide subscriptions, bad payloads and sensors that went quiet. Python.
- **[segmented-lab-kit](https://github.com/satoshinsr/segmented-lab-kit)** is a Docker Compose lab for teaching network segmentation with a small MQTT system. Learners compare a plaintext broker with a TLS one, and test what a host on another subnet can reach.
- **[lab-topology-linter](https://github.com/satoshinsr/lab-topology-linter)** checks a lab network described in JSON before anyone builds it. It finds overlapping subnets, duplicate addresses, wrong gateways, VLAN mismatches and plaintext management on untrusted links. Python.
- **[iot-networking-labs](https://github.com/satoshinsr/iot-networking-labs)** has the labs I teach with: ESP8266 screens driven over MQTT from a Raspberry Pi, and a branch office network built in Packet Tracer.
- **[endpoint-hygiene-ps](https://github.com/satoshinsr/endpoint-hygiene-ps)** is five report-only PowerShell scripts for Windows. They cover local admins, firewall profiles, listening ports and unused user profiles, plus a snapshot of all four.
- **[win-net-diag](https://github.com/satoshinsr/win-net-diag)** is five read-only PowerShell scripts for Windows network faults. They cover adapters, DNS, routes and TCP reachability, plus a bundle of all four.

### Education & Assessment Engineering

- **[evidence-review-pipeline](https://github.com/satoshinsr/evidence-review-pipeline)** checks coursework against a rubric, confirms that quotes are really in the files, and leaves the decision to a person. The sample learners are made up. Python.
- **[rubric-schema-validator](https://github.com/satoshinsr/rubric-schema-validator)** checks an assessment plan before delivery. It finds criteria that no task covers, tasks that point at criteria that don't exist, criteria assessed too often, and gaps in the grading descriptors. Python.
- **[subnet-drill](https://github.com/satoshinsr/subnet-drill)** writes practice sheets on subnetting, VLSM and fault finding, each with a worked answer key. Use the same seed and settings to get the same sheet again. Python.

### Local-First Apps & Media Tooling

- **[clip-finder](https://github.com/satoshinsr/clip-finder)** is a local FastAPI dashboard for downloading long videos, finding the moments worth keeping and exporting them as short clips. Claude Code picks the clips, guided by a playbook. Python, FFmpeg, Remotion.
- **[pdf-to-word](https://github.com/satoshinsr/pdf-to-word)** converts PDFs and scans to editable Word files in batches, from the command line or a small window. It still works where Windows policy blocks the usual library. Python, Tesseract.
- **[video-remotion](https://github.com/satoshinsr/video-remotion)** makes short narrated explainers from a JSON script, with diagrams that move when the word is spoken. TypeScript, Remotion, Python.

## How I write these up

Look in `docs/HOW_IT_WORKS.md` for the design and `docs/BUILD_LOG.md` for what was tested and what wasn't. Limitations go in the README, so you see them before you install anything.
