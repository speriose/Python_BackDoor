# Malware Analysis — Educational Lab (Sanitized)

> **Warning / Legal & Ethical Notice:**  
> This repository is intended **only** for educational, defensive, and research purposes. It contains analysis notes and sanitized examples derived from malware-like samples. **Do not** use any code or material for unauthorized access, intrusion, data theft, or other malicious activity. Always obtain explicit written permission before testing on systems you do not own. The author is not responsible for misuse.

## Project Overview

This repository is an **educational analysis and detection exercise**. It documents the behavior, artifacts, and defensive countermeasures for a remote-access / monitoring sample studied in a controlled lab environment. All operational scripts have been removed or replaced with sanitized pseudo-code to avoid enabling malicious use.

Goals:
- Provide a clear, defensible write-up of observed behaviours and indicators-of-compromise (IoCs).
- Demonstrate safe static and dynamic analysis techniques.
- Offer detection and mitigation guidance for system administrators and defenders.
- Share reproducible, *non-malicious* test cases for defensive tooling.

## Contents


> **Note:** Dangerous operational code is intentionally not included. If you plan to publish analysis artifacts derived from real samples, sanitize strings, IPs, and remove code that could be executed as-is.

## Legal / Ethical Disclaimer

- **Do not** deploy samples or reproduce live malware on production systems or on networks connected to the Internet.  
- Use **isolated virtual machines**, offline networks, and snapshots. Revert snapshots after testing.  
- Only perform testing in environments you control or where you have explicit permission.  
- Follow responsible disclosure practices if you discover vulnerabilities or active threats.

## Safe Lab Setup (high-level)

Suggested safe configuration for analysis (details in `docs/lab_setup.md`):
- Use two virtual machines on a host with networking disabled or on an internal isolated virtual network:
  - **Analysis VM** (Windows or Linux) — the sample is executed here.
  - **Observation VM** (host) — collect network traffic with a separate appliance like Zeek/tshark.
- Take a full snapshot of each VM before running anything.
- Ensure no shared folders/mounts to the host or other VMs.
- Use offline tools or export logs out-of-band after the VM is reverted.

## Analysis Approach (non-actionable)

A responsible analysis workflow includes:
1. **Static analysis** (inspect strings, imports, metadata; do not execute).
2. **Dynamic analysis in isolated lab** (monitor process creation, network connections, file system changes).
3. **Network observation** (capture pcap, detect beaconing or unusual connections).
4. **Artefact collection** (file names, registry keys, mutexes) — sanitize before publishing.
5. **Detection & mitigation** (write YARA, Sigma rules, update EDR policies).

For more information and step-by-step safe procedures see `docs/analysis.md`.

## Indicators of Compromise (IoCs)

IoCs in this repository are **sanitized** and intended only as example formats. Do NOT treat them as actionable threat intelligence. See `docs/iocs.md` for examples of how to document IoCs safely (hashes, filenames, sanitized IPs).

## Detection & Mitigation Guidance

High-level mitigations:
- Keep OS and software patched.
- Enforce least privilege for user accounts and services.
- Monitor outbound connections from endpoints and alert on suspicious patterns.
- Use endpoint detection and response (EDR) solutions with behavior monitoring.
- Educate users to avoid executing unknown attachments or enabling macros.

Example defensive artifacts (non-actionable):
- YARA rules that match suspicious strings (placed in `detection/yara_rules/`) — **do not** include patterns that enable offensive reuse.
- Sigma rules to detect odd CLI usage or suspicious process spawn patterns.

## Benign Test Samples

This repo includes small, **benign** test utilities for defenders:
- `benign-samples/keylogger-sim/`: A harmless, local-only keyboard event logger used to test detection rules. It does **not** transmit data off the host. Use only in isolated environments.
- `benign-samples/screenshot-test/`: A script that saves a screenshot to disk for validating file-write detection.

These are provided so defenders can test monitoring pipelines without risk.

## Contributing

If you contribute:
- Do **not** submit live malware or any code that attempts exfiltration, persistence, or remote control.
- Sanitize any artifacts (IPs, domain names, credentials) prior to submission.
- Include a clear description, test data that is safe, and steps to reproduce analysis results in an isolated lab.

## Responsible Disclosure & Coordination

If your research uncovers a vulnerability or active campaign, coordinate disclosure with affected vendors and CERTs. Follow the Responsible Disclosure guidelines appropriate for your region.

## References & Further Reading

(Provide neutral, defensive resources — books, vendor detection guides, and academic papers.)

## License

Choose an appropriate license (e.g., MIT) that matches your intent. This repository is provided for education and defensive research only.

---

