---
tags: [cybersecurity, skills-inventory, reference, index, scripts, tools, agentskills, framework-mappings]
created: 2026-08-10
updated: 2026-08-10
aliases: [Skills Inventory, Scripts Index, Cybersecurity Skills, Skills Reference]
links: [README.md, index.json, CONTRIBUTING.md, validate-skill.py]
---

# 🔐 Anthropic Cybersecurity Skills - Complete Inventory

> **Latest Update:** August 10, 2026 | **Total Skills:** 817 | **Subdomains:** 46 | **Frameworks:** 6

*This is a comprehensive, Obsidian-optimized inventory of all available scripts, skills, tools, and framework mappings in the Anthropic Cybersecurity Skills repository.*

---

## 📑 Table of Contents

1. [[#executive-summary|Executive Summary]]
2. [[#repository-structure|Repository Structure]]
3. [[#available-scripts--tools|Available Scripts & Tools]]
4. [[#skills-inventory|Complete Skills Inventory]]
5. [[#framework-mappings--coverage|Framework Mappings & Coverage]]
6. [[#subdomains-reference|Subdomains Reference]]
7. [[#plugin-configuration|Plugin Configuration]]
8. [[#quick-reference|Quick Reference]]
9. [[#related-documents|Related Documents]]

---

## 🎯 Executive Summary

### Repository Overview

**Repository:** `Anthropic-Cybersecurity-Skills`  
**Location:** `/home/user/agent-Cybersecurity-Skills`  
**License:** Apache 2.0  
**Standard:** [agentskills.io](https://agentskills.io)  
**Owner:** [@mukul975](https://github.com/mukul975)

### Key Statistics

| Metric | Count |
|--------|-------|
| Total Skills | 817 |
| Security Subdomains | 46 |
| Framework Mappings | 6 |
| MITRE ATT&CK Skills | 805 |
| NIST CSF 2.0 Skills | 804 |
| MITRE ATLAS Skills | 0 |
| MITRE D3FEND Skills | 0 |
| NIST AI RMF Skills | 97 |
| MITRE F3 Skills | 94 |

### Supported Frameworks

1. [[#mitre-attacktrade-v191|MITRE ATT&CK v19.1]] — 805 skills mapped
2. [[#nist-csf-20|NIST CSF 2.0]] — 804 skills mapped
3. [[#mitre-atlas|MITRE ATLAS]] — 93 skills mapped
4. [[#mitre-d3fend|MITRE D3FEND]] — 139 skills mapped
5. [[#nist-ai-rmf|NIST AI RMF]] — 97 skills mapped
6. [[#mitre-fight-fraud-framework-f3|MITRE Fight Fraud Framework (F3)]] — 94 skills mapped

---

## 📁 Repository Structure

```
Anthropic-Cybersecurity-Skills/
│
├── .claude-plugin/                # [[.claude-plugin/|Claude Plugin Config]]
│   ├── plugin.json               # Plugin metadata (v1.3.0)
│   └── marketplace.json          # Marketplace listing
│
├── .github/                       # [[.github/workflows/|GitHub Workflows]]
│   ├── workflows/
│   │   ├── update-index.yml      # Auto-updates index.json
│   │   ├── validate-skills.yml   # Validates all skills on push
│   │   └── sync-marketplace-version.yml  # Version sync
│   └── ISSUE_TEMPLATE/
│
├── [[skills/|skills/]]                         # 817 cybersecurity skills
│   └── [skill-name]/SKILL.md    # Each skill's definition
│
├── [[tools/|tools/]]                           # Skill validation utilities
│   ├── validate-skill.py        # Single/batch skill validator
│   ├── validate-agentskills.py  # agentskills.io validator
│   └── agentskills-skill.schema.json
│
├── [[mappings/|mappings/]]                     # Framework coverage mappings
│   ├── mitre-attack/            # ATT&CK technique references
│   ├── nist-csf/                # NIST CSF alignment
│   ├── owasp/                   # OWASP reference
│   ├── attack-navigator-layer.json
│   └── README.md
│
├── [[docs/|docs/]]                             # Technical documentation
│   └── mitre-f3-mapping.md      # MITRE F3 schema
│
├── [[assets/|assets/]]                         # Images & visual assets
│
├── index.json                    # Auto-generated skill index
├── README.md                     # Main documentation
├── SECURITY.md                   # Security & legal guidelines
├── CONTRIBUTING.md               # Contribution guidelines
├── ATTACK_COVERAGE.md            # MITRE ATT&CK matrix
├── CITATION.cff                  # Citation metadata
├── CODE_OF_CONDUCT.md            # Community standards
└── LICENSE                       # Apache 2.0
```

### Directory Purposes

**[[skills/|skills/]]** — Main library containing 817 skill definitions, each in its own directory with a `SKILL.md` file and optional supporting materials.

**[[tools/|tools/]]** — Python validation utilities for ensuring skill quality and framework compliance.

**[[.github/workflows/|.github/workflows/]]** — GitHub Actions automation for index generation, skill validation, and version syncing.

**[[mappings/|mappings/]]** — Framework reference data and coverage matrices for MITRE ATT&CK, NIST CSF, and other frameworks.

**[[docs/|docs/]]** — Technical documentation including framework mapping schemas and conventions.

---

## 🛠️ Available Scripts & Tools

### Validation Tools

**Location:** `tools/`

#### 1. [[validate-skill.py|validate-skill.py]] — Skill Validator

A Python 3.8+ standalone validator (stdlib only, no external dependencies) that ensures all skills conform to the [[agentskills.io|agentskills.io]] standard.

**Usage:**
```bash
# Validate single skill
python tools/validate-skill.py skills/my-skill/

# Validate all skills
python tools/validate-skill.py --all
```

**Validation Checks:**
- ✓ `SKILL.md` file exists
- ✓ Valid YAML frontmatter (between `---` markers)
- ✓ All required fields present and valid
- ✓ Skill name is kebab-case (1–64 characters)
- ✓ Description meets minimum 50-character length
- ✓ Domain is set to "cybersecurity"
- ✓ Subdomain is from allowed list (see [[#subdomains-reference|Subdomains Reference]])
- ✓ Tags list has ≥2 items
- ✓ Framework IDs are valid and non-deprecated

**Required Frontmatter Fields:**
```yaml
name: skill-name-kebab-case
description: Clear description of what this skill does...
domain: cybersecurity
subdomain: red-teaming  # or other valid subdomain
tags: [tag1, tag2, tag3]
version: "1.0"
author: github-username
license: Apache-2.0
```

**Optional Framework Mappings:**
```yaml
mitre_attack: [T1055, T1059.001]  # MITRE ATT&CK technique IDs
nist_csf: [DE.CM-01, DE.AE-03]     # NIST CSF control IDs
mitre_atlas: [AML.T0001]           # MITRE ATLAS IDs
mitre_d3fend: [D3-NTA]             # MITRE D3FEND technique IDs
nist_ai_rmf: [GOVERN-1.1]          # NIST AI RMF control IDs
mitre_f3: [F1005.003, F1025.003]   # MITRE F3 fraud technique IDs
```

#### 2. [[validate-agentskills.py|validate-agentskills.py]] — agentskills.io Validator

Validates skills against the official [[agentskills.io|agentskills.io]] open standard.

**Location:** `tools/validate-agentskills.py`

#### 3. [[agentskills-skill.schema.json|agentskills-skill.schema.json]] — JSON Schema

Complete JSON Schema definition for skill validation.

**Location:** `tools/agentskills-skill.schema.json`

---

### GitHub Actions Workflows

**Location:** `.github/workflows/`

#### 1. [[update-index.yml|update-index.yml]] — Automatic Index Regeneration

Automatically updates `index.json` when skills change.

**Triggers:**
- Push to `main` branch (when `skills/` directory changes)
- Manual dispatch via GitHub Actions UI

**Actions:**
- Regenerates `index.json` with all 817 skills
- Updates skill count badges in `README.md`
- Syncs version to `marketplace.json`
- Auto-commits with message: `"chore: auto-update index.json and skill count"`

#### 2. [[validate-skills.yml|validate-skills.yml]] — Continuous Validation

Validates all skills on every pull request and push.

**Triggers:**
- Pull request to `main`
- Push to `main` or other branches

**Actions:**
- Runs `[[validate-skill.py|validate-skill.py]] --all`
- Prevents invalid skills from merging
- Reports validation errors in CI logs

#### 3. [[sync-marketplace-version.yml|sync-marketplace-version.yml]] — Version Synchronization

Keeps plugin version in sync across configuration files.

**Syncs:**
- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`
- `index.json`

---

## 🎓 Skills Inventory

*All 817 skills organized by subdomain.*


### Skills by Subdomain


#### [[ai-security|ai-security]] — 14 skills

#subdomain-ai-security #tag: ai-security

- `assessing-vector-and-embedding-weaknesses`
- `auditing-mcp-servers-for-tool-poisoning`
- `continuous-llm-red-teaming-with-promptfoo`
- `defending-llms-with-guardrails`
- `detecting-ai-model-prompt-injection-attacks`
- `detecting-data-and-model-poisoning`
- `detecting-indirect-prompt-injection`
- `detecting-model-extraction-attacks`
- `implementing-llm-guardrails-for-security`
- `orchestrating-llm-attacks-with-pyrit`
- `red-teaming-llms-with-garak`
- `securing-agentic-ai-tool-invocation`
- `testing-for-system-prompt-leakage`
- `testing-prompt-injection-in-rag-pipelines`


#### [[api-security|api-security]] — 28 skills

#subdomain-api-security #tag: api-security

- `detecting-api-enumeration-attacks`
- `detecting-broken-object-property-level-authorization`
- `detecting-shadow-api-endpoints`
- `exploiting-api-injection-vulnerabilities`
- `exploiting-broken-function-level-authorization`
- `exploiting-excessive-data-exposure-in-api`
- `exploiting-jwt-algorithm-confusion-attack`
- `implementing-api-abuse-detection-with-rate-limiting`
- `implementing-api-gateway-security-controls`
- `implementing-api-key-security-controls`
- `implementing-api-rate-limiting-and-throttling`
- `implementing-api-schema-validation-security`
- `implementing-api-security-posture-management`
- `implementing-api-security-testing-with-42crunch`
- `implementing-api-threat-protection-with-apigee`
- *... and 13 more skills in this subdomain*


#### [[application-security|application-security]] — 4 skills

#subdomain-application-security #tag: application-security

- `implementing-devsecops-security-scanning`
- `implementing-runtime-application-self-protection`
- `performing-fuzzing-with-aflplusplus`
- `performing-supply-chain-attack-simulation`


#### [[blockchain-security|blockchain-security]] — 2 skills

#subdomain-blockchain-security #tag: blockchain-security

- `analyzing-ethereum-smart-contract-vulnerabilities`
- `auditing-foundry-smart-contract-security`


#### [[cloud-security|cloud-security]] — 66 skills

#subdomain-cloud-security #tag: cloud-security

- `analyzing-cloud-storage-access-patterns`
- `analyzing-office365-audit-logs-for-compromise`
- `auditing-aws-s3-bucket-permissions`
- `auditing-azure-active-directory-configuration`
- `auditing-cloud-with-cis-benchmarks`
- `auditing-gcp-iam-permissions`
- `auditing-kubernetes-cluster-rbac`
- `auditing-terraform-infrastructure-for-security`
- `building-cloud-siem-with-sentinel`
- `conducting-cloud-penetration-testing`
- `detecting-aws-cloudtrail-anomalies`
- `detecting-aws-credential-exposure-with-trufflehog`
- `detecting-aws-guardduty-findings-automation`
- `detecting-aws-iam-privilege-escalation`
- `detecting-azure-lateral-movement`
- *... and 51 more skills in this subdomain*


#### [[compliance-governance|compliance-governance]] — 9 skills

#subdomain-compliance-governance #tag: compliance-governance

- `achieving-cmmc-level-2-compliance`
- `conducting-cyber-risk-assessment-with-nist-800-30`
- `executing-nist-rmf-authorization-to-operate`
- `implementing-gdpr-data-protection-controls`
- `implementing-hipaa-security-rule-safeguards`
- `implementing-iso-27001-information-security-management`
- `implementing-pci-dss-compliance-controls`
- `managing-third-party-vendor-risk`
- `performing-nist-csf-maturity-assessment`


#### [[container-security|container-security]] — 33 skills

#subdomain-container-security #tag: container-security

- `analyzing-kubernetes-audit-logs`
- `auditing-kubernetes-rbac-privilege-escalation`
- `benchmarking-kubernetes-with-kube-bench`
- `detecting-container-drift-at-runtime`
- `detecting-container-escape-attempts`
- `detecting-container-escape-with-falco-rules`
- `detecting-container-runtime-threats-with-falco`
- `detecting-privilege-escalation-in-kubernetes-pods`
- `escaping-containers-to-host`
- `hardening-docker-containers-for-production`
- `hardening-docker-daemon-configuration`
- `implementing-container-image-minimal-base-with-distroless`
- `implementing-container-network-policies-with-calico`
- `implementing-image-provenance-verification-with-cosign`
- `implementing-kubernetes-network-policy-with-calico`
- *... and 18 more skills in this subdomain*


#### [[cryptography|cryptography]] — 16 skills

#subdomain-cryptography #tag: cryptography

- `configuring-certificate-authority-with-openssl`
- `configuring-hsm-for-key-storage`
- `configuring-tls-1-3-for-secure-communications`
- `implementing-aes-encryption-for-data-at-rest`
- `implementing-digital-signatures-with-ed25519`
- `implementing-end-to-end-encryption-for-messaging`
- `implementing-envelope-encryption-with-aws-kms`
- `implementing-jwt-signing-and-verification`
- `implementing-rsa-key-pair-management`
- `implementing-zero-knowledge-proof-for-authentication`
- `migrating-to-post-quantum-cryptography`
- `performing-cryptographic-audit-of-application`
- `performing-hardware-security-module-integration`
- `performing-hash-cracking-with-hashcat`
- `performing-post-quantum-cryptography-migration`
- *... and 1 more skills in this subdomain*


#### [[data-protection|data-protection]] — 1 skills

#subdomain-data-protection #tag: data-protection

- `implementing-data-loss-prevention-with-microsoft-purview`


#### [[deception-technology|deception-technology]] — 6 skills

#subdomain-deception-technology #tag: deception-technology

- `deploying-active-directory-honeytokens`
- `deploying-cloud-deception-with-decoy-resources`
- `deploying-honeytokens-and-canarytokens`
- `designing-adversary-engagement-with-mitre-engage`
- `implementing-deception-based-detection-with-canarytoken`
- `implementing-network-deception-with-honeypots`


#### [[devsecops|devsecops]] — 18 skills

#subdomain-devsecops #tag: devsecops

- `building-devsecops-pipeline-with-gitlab-ci`
- `implementing-aqua-security-for-container-scanning`
- `implementing-code-signing-for-artifacts`
- `implementing-fuzz-testing-in-cicd-with-aflplusplus`
- `implementing-github-advanced-security-for-code-scanning`
- `implementing-infrastructure-as-code-security-scanning`
- `implementing-policy-as-code-with-open-policy-agent`
- `implementing-secret-scanning-with-gitleaks`
- `implementing-secrets-scanning-in-ci-cd`
- `implementing-semgrep-for-custom-sast-rules`
- `integrating-dast-with-owasp-zap-in-pipeline`
- `integrating-sast-into-github-actions-pipeline`
- `performing-container-image-hardening`
- `performing-sca-dependency-scanning-with-snyk`
- `performing-threat-modeling-with-owasp-threat-dragon`
- *... and 3 more skills in this subdomain*


#### [[digital-forensics|digital-forensics]] — 41 skills

#subdomain-digital-forensics #tag: digital-forensics

- `acquiring-disk-image-with-dd-and-dcfldd`
- `analyzing-browser-forensics-with-hindsight`
- `analyzing-disk-image-with-autopsy`
- `analyzing-docker-container-forensics`
- `analyzing-email-headers-for-phishing-investigation`
- `analyzing-linux-kernel-rootkits`
- `analyzing-linux-system-artifacts`
- `analyzing-lnk-file-and-jump-list-artifacts`
- `analyzing-mft-for-deleted-file-recovery`
- `analyzing-outlook-pst-for-email-forensics`
- `analyzing-prefetch-files-for-execution-history`
- `analyzing-slack-space-and-file-system-artifacts`
- `analyzing-usb-device-connection-history`
- `analyzing-windows-amcache-artifacts`
- `analyzing-windows-lnk-files-for-artifacts`
- *... and 26 more skills in this subdomain*


#### [[endpoint-security|endpoint-security]] — 17 skills

#subdomain-endpoint-security #tag: endpoint-security

- `configuring-host-based-intrusion-detection`
- `configuring-windows-defender-advanced-settings`
- `configuring-windows-event-logging-for-detection`
- `deploying-edr-agent-with-crowdstrike`
- `deploying-osquery-for-endpoint-monitoring`
- `detecting-evasion-techniques-in-endpoint-logs`
- `detecting-fileless-attacks-on-endpoints`
- `hardening-linux-endpoint-with-cis-benchmark`
- `hardening-windows-endpoint-with-cis-benchmark`
- `implementing-application-whitelisting-with-applocker`
- `implementing-disk-encryption-with-bitlocker`
- `implementing-endpoint-dlp-controls`
- `implementing-file-integrity-monitoring-with-aide`
- `implementing-memory-protection-with-dep-aslr`
- `implementing-usb-device-control-policy`
- *... and 2 more skills in this subdomain*


#### [[firmware-analysis|firmware-analysis]] — 1 skills

#subdomain-firmware-analysis #tag: firmware-analysis

- `performing-firmware-extraction-with-binwalk`


#### [[firmware-security|firmware-security]] — 1 skills

#subdomain-firmware-security #tag: firmware-security

- `analyzing-uefi-bootkit-persistence`


#### [[governance-risk-compliance|governance-risk-compliance]] — 1 skills

#subdomain-governance-risk-compliance #tag: governance-risk-compliance

- `performing-soc2-type2-audit-preparation`


#### [[hardware-firmware-security|hardware-firmware-security]] — 4 skills

#subdomain-hardware-firmware-security #tag: hardware-firmware-security

- `auditing-uefi-firmware-with-chipsec`
- `detecting-secure-boot-bypass`
- `hunting-bootkits-in-efi-system-partition`
- `validating-tpm-measured-boot-attestation`


#### [[identity-access-management|identity-access-management]] — 37 skills

#subdomain-identity-access-management #tag: identity-access-management

- `attacking-entra-id-with-roadtools`
- `attacking-oauth-with-device-code-phishing`
- `auditing-entra-id-with-aadinternals`
- `building-identity-federation-with-saml-azure-ad`
- `building-identity-governance-lifecycle-process`
- `building-role-mining-for-rbac-optimization`
- `configuring-active-directory-tiered-model`
- `configuring-ldap-security-hardening`
- `configuring-multi-factor-authentication-with-duo`
- `configuring-oauth2-authorization-flow`
- `detecting-anomalous-authentication-patterns`
- `implementing-aws-iam-permission-boundaries`
- `implementing-azure-ad-privileged-identity-management`
- `implementing-conditional-access-policies-azure-ad`
- `implementing-delinea-secret-server-for-pam`
- *... and 22 more skills in this subdomain*


#### [[identity-and-access-management|identity-and-access-management]] — 2 skills

#subdomain-identity-and-access-management #tag: identity-and-access-management

- `implementing-hardware-security-key-authentication`
- `implementing-privileged-access-workstation`


#### [[identity-security|identity-security]] — 1 skills

#subdomain-identity-security #tag: identity-security

- `analyzing-active-directory-acl-abuse`


#### [[incident-response|incident-response]] — 26 skills

#subdomain-incident-response #tag: incident-response

- `analyzing-linux-audit-logs-for-intrusion`
- `analyzing-network-traffic-for-incidents`
- `analyzing-security-logs-with-splunk`
- `building-incident-response-playbook`
- `building-incident-timeline-with-timesketch`
- `building-malware-incident-communication-template`
- `collecting-indicators-of-compromise`
- `collecting-volatile-evidence-from-compromised-host`
- `conducting-cloud-incident-response`
- `conducting-malware-incident-response`
- `conducting-memory-forensics-with-volatility`
- `conducting-phishing-incident-response`
- `conducting-post-incident-lessons-learned`
- `containing-active-breach`
- `detecting-email-account-compromise`
- *... and 11 more skills in this subdomain*


#### [[malware-analysis|malware-analysis]] — 39 skills

#subdomain-malware-analysis #tag: malware-analysis

- `analyzing-android-malware-with-apktool`
- `analyzing-bootkit-and-rootkit-samples`
- `analyzing-cobalt-strike-beacon-configuration`
- `analyzing-cobaltstrike-malleable-c2-profiles`
- `analyzing-command-and-control-communication`
- `analyzing-golang-malware-with-ghidra`
- `analyzing-heap-spray-exploitation`
- `analyzing-linux-elf-malware`
- `analyzing-macro-malware-in-office-documents`
- `analyzing-malicious-pdf-with-peepdf`
- `analyzing-malware-behavior-with-cuckoo-sandbox`
- `analyzing-malware-persistence-with-autoruns`
- `analyzing-malware-sandbox-evasion-techniques`
- `analyzing-memory-dumps-with-volatility`
- `analyzing-network-covert-channels-in-malware`
- *... and 24 more skills in this subdomain*


#### [[mobile-security|mobile-security]] — 13 skills

#subdomain-mobile-security #tag: mobile-security

- `analyzing-ios-app-security-with-objection`
- `detecting-mobile-malware-behavior`
- `exploiting-deeplink-vulnerabilities`
- `exploiting-insecure-data-storage-in-mobile`
- `implementing-mobile-application-management`
- `intercepting-mobile-traffic-with-burpsuite`
- `performing-android-app-static-analysis-with-mobsf`
- `performing-dynamic-analysis-of-android-app`
- `performing-ios-app-security-assessment`
- `performing-mobile-app-certificate-pinning-bypass`
- `reverse-engineering-ios-app-with-frida`
- `testing-android-intents-for-vulnerabilities`
- `testing-mobile-api-authentication`


#### [[network-security|network-security]] — 43 skills

#subdomain-network-security #tag: network-security

- `analyzing-network-flow-data-with-netflow`
- `analyzing-network-packets-with-scapy`
- `analyzing-network-traffic-with-wireshark`
- `conducting-man-in-the-middle-attack-simulation`
- `configuring-network-segmentation-with-vlans`
- `configuring-pfsense-firewall-rules`
- `configuring-snort-ids-for-intrusion-detection`
- `configuring-suricata-for-network-monitoring`
- `detecting-arp-poisoning-in-network-traffic`
- `detecting-command-and-control-over-dns`
- `detecting-dns-exfiltration-with-dns-query-analysis`
- `detecting-exfiltration-over-dns-with-zeek`
- `detecting-lateral-movement-in-network`
- `detecting-lateral-movement-with-zeek`
- `detecting-network-anomalies-with-zeek`
- *... and 28 more skills in this subdomain*


#### [[offensive-security|offensive-security]] — 2 skills

#subdomain-offensive-security #tag: offensive-security

- `implementing-attack-surface-management`
- `performing-binary-exploitation-analysis`


#### [[ot-ics-security|ot-ics-security]] — 28 skills

#subdomain-ot-ics-security #tag: ot-ics-security

- `detecting-anomalies-in-industrial-control-systems`
- `detecting-attacks-on-historian-servers`
- `detecting-attacks-on-scada-systems`
- `detecting-dnp3-protocol-anomalies`
- `detecting-modbus-command-injection-attacks`
- `detecting-modbus-protocol-anomalies`
- `detecting-stuxnet-style-attacks`
- `implementing-conduit-security-for-ot-remote-access`
- `implementing-dragos-platform-for-ot-monitoring`
- `implementing-ics-firewall-with-tofino`
- `implementing-iec-62443-security-zones`
- `implementing-nerc-cip-compliance-controls`
- `implementing-network-segmentation-for-ot`
- `implementing-ot-incident-response-playbook`
- `implementing-ot-network-traffic-analysis-with-nozomi`
- *... and 13 more skills in this subdomain*


#### [[ot-security|ot-security]] — 1 skills

#subdomain-ot-security #tag: ot-security

- `monitoring-scada-modbus-traffic-anomalies`


#### [[penetration-testing|penetration-testing]] — 21 skills

#subdomain-penetration-testing #tag: penetration-testing

- `conducting-api-security-testing`
- `conducting-external-reconnaissance-with-osint`
- `conducting-internal-network-penetration-test`
- `conducting-mobile-app-penetration-test`
- `conducting-network-penetration-test`
- `conducting-social-engineering-penetration-test`
- `conducting-wireless-network-penetration-test`
- `executing-active-directory-attack-simulation`
- `executing-phishing-simulation-campaign`
- `executing-red-team-exercise`
- `exploiting-sql-injection-vulnerabilities`
- `moving-laterally-with-netexec`
- `performing-active-directory-penetration-test`
- `performing-external-network-penetration-test`
- `performing-iot-security-assessment`
- *... and 6 more skills in this subdomain*


#### [[phishing-defense|phishing-defense]] — 15 skills

#subdomain-phishing-defense #tag: phishing-defense

- `analyzing-malicious-url-with-urlscan`
- `building-phishing-reporting-button-workflow`
- `detecting-business-email-compromise`
- `detecting-business-email-compromise-with-ai`
- `detecting-qr-code-phishing-with-email-security`
- `detecting-spearphishing-with-email-gateway`
- `implementing-anti-phishing-training-program`
- `implementing-dmarc-dkim-spf-email-security`
- `implementing-email-sandboxing-with-proofpoint`
- `implementing-google-workspace-phishing-protection`
- `implementing-mimecast-targeted-attack-protection`
- `implementing-proofpoint-email-security-gateway`
- `performing-adversary-in-the-middle-phishing-detection`
- `performing-dmarc-policy-enforcement-rollout`
- `performing-phishing-simulation-with-gophish`


#### [[privacy-compliance|privacy-compliance]] — 2 skills

#subdomain-privacy-compliance #tag: privacy-compliance

- `implementing-gdpr-data-subject-access-request`
- `performing-privacy-impact-assessment`


#### [[purple-team|purple-team]] — 1 skills

#subdomain-purple-team #tag: purple-team

- `performing-purple-team-atomic-testing`


#### [[ransomware-defense|ransomware-defense]] — 13 skills

#subdomain-ransomware-defense #tag: ransomware-defense

- `analyzing-ransomware-payment-wallets`
- `building-ransomware-playbook-with-cisa-framework`
- `deploying-decoy-files-for-ransomware-detection`
- `deploying-ransomware-canary-files`
- `detecting-ransomware-encryption-behavior`
- `detecting-ransomware-precursors-in-network`
- `implementing-anti-ransomware-group-policy`
- `implementing-honeypot-for-ransomware-detection`
- `implementing-immutable-backup-with-restic`
- `implementing-ransomware-backup-strategy`
- `implementing-ransomware-kill-switch-detection`
- `performing-ransomware-tabletop-exercise`
- `recovering-from-ransomware-attack`


#### [[red-team|red-team]] — 2 skills

#subdomain-red-team #tag: red-team

- `performing-active-directory-forest-trust-attack`
- `performing-red-team-with-covenant`


#### [[red-teaming|red-teaming]] — 33 skills

#subdomain-red-teaming #tag: red-teaming

- `abusing-dpapi-for-credential-access`
- `abusing-shadow-credentials-for-privesc`
- `building-c2-infrastructure-with-sliver-framework`
- `building-c2-redirector-infrastructure`
- `building-red-team-c2-infrastructure-with-havoc`
- `coercing-authentication-with-coercer-petitpotam`
- `conducting-domain-persistence-with-dcsync`
- `conducting-full-scope-red-team-engagement`
- `conducting-internal-reconnaissance-with-bloodhound-ce`
- `conducting-pass-the-ticket-attack`
- `conducting-social-engineering-pretext-call`
- `conducting-spearphishing-simulation-campaign`
- `executing-red-team-engagement-planning`
- `exploiting-active-directory-certificate-services-esc1`
- `exploiting-active-directory-with-bloodhound`
- *... and 18 more skills in this subdomain*


#### [[security-operations|security-operations]] — 28 skills

#subdomain-security-operations #tag: security-operations

- `analyzing-api-gateway-access-logs`
- `analyzing-azure-activity-logs-for-threats`
- `analyzing-memory-forensics-with-lime-and-volatility`
- `analyzing-powershell-script-block-logging`
- `analyzing-tls-certificate-transparency-logs`
- `analyzing-web-server-logs-for-intrusion`
- `detecting-beaconing-patterns-with-zeek`
- `detecting-insider-data-exfiltration-via-dlp`
- `detecting-sql-injection-via-waf-logs`
- `detecting-supply-chain-attacks-in-ci-cd`
- `extracting-memory-artifacts-with-rekall`
- `hunting-credential-stuffing-attacks`
- `implementing-canary-tokens-for-network-intrusion`
- `implementing-ebpf-security-monitoring`
- `implementing-endpoint-detection-with-wazuh`
- *... and 13 more skills in this subdomain*


#### [[soc-operations|soc-operations]] — 35 skills

#subdomain-soc-operations #tag: soc-operations

- `analyzing-dns-logs-for-exfiltration`
- `analyzing-windows-event-logs-in-splunk`
- `building-automated-malware-submission-pipeline`
- `building-detection-rule-with-splunk-spl`
- `building-detection-rules-with-sigma`
- `building-incident-response-dashboard`
- `building-soc-escalation-matrix`
- `building-soc-metrics-and-kpi-tracking`
- `building-soc-playbook-for-ransomware`
- `building-threat-intelligence-enrichment-in-splunk`
- `building-threat-intelligence-feed-integration`
- `building-vulnerability-scanning-workflow`
- `correlating-security-events-in-qradar`
- `detecting-entra-offensive-tools-in-graph-logs`
- `hunting-saas-sso-token-abuse`
- *... and 20 more skills in this subdomain*


#### [[social-engineering-defense|social-engineering-defense]] — 1 skills

#subdomain-social-engineering-defense #tag: social-engineering-defense

- `detecting-deepfake-audio-in-vishing-attacks`


#### [[supply-chain-security|supply-chain-security]] — 8 skills

#subdomain-supply-chain-security #tag: supply-chain-security

- `analyzing-sbom-for-supply-chain-vulnerabilities`
- `detecting-dependency-confusion`
- `detecting-malicious-npm-packages`
- `detecting-typosquatting-packages`
- `detecting-typosquatting-packages-in-npm-pypi`
- `generating-and-analyzing-sboms`
- `implementing-sigstore-for-software-signing`
- `verifying-build-provenance-with-slsa-sigstore`


#### [[threat-detection|threat-detection]] — 7 skills

#subdomain-threat-detection #tag: threat-detection

- `detecting-credential-dumping-techniques`
- `detecting-golden-ticket-forgery`
- `detecting-insider-threat-with-ueba`
- `detecting-living-off-the-land-attacks`
- `detecting-living-off-the-land-with-lolbas`
- `detecting-pass-the-ticket-attacks`
- `detecting-rdp-brute-force-attacks`


#### [[threat-hunting|threat-hunting]] — 58 skills

#subdomain-threat-hunting #tag: threat-hunting

- `analyzing-persistence-mechanisms-in-linux`
- `analyzing-powershell-empire-artifacts`
- `analyzing-ransomware-network-indicators`
- `building-threat-hunt-hypothesis-framework`
- `detecting-dcsync-attack-in-active-directory`
- `detecting-dll-sideloading-attacks`
- `detecting-email-forwarding-rules-attack`
- `detecting-golden-ticket-attacks-in-kerberos-logs`
- `detecting-insider-threat-behaviors`
- `detecting-kerberoasting-attacks`
- `detecting-lateral-movement-with-splunk`
- `detecting-malicious-scheduled-tasks-with-sysmon`
- `detecting-mimikatz-execution-patterns`
- `detecting-ntlm-relay-with-event-correlation`
- `detecting-pass-the-hash-attacks`
- *... and 43 more skills in this subdomain*


#### [[threat-intelligence|threat-intelligence]] — 52 skills

#subdomain-threat-intelligence #tag: threat-intelligence

- `analyzing-apt-group-with-mitre-navigator`
- `analyzing-campaign-attribution-evidence`
- `analyzing-certificate-transparency-for-phishing`
- `analyzing-cyber-kill-chain`
- `analyzing-indicators-of-compromise`
- `analyzing-malware-family-relationships-with-malpedia`
- `analyzing-ransomware-leak-site-intelligence`
- `analyzing-threat-actor-ttps-with-mitre-attack`
- `analyzing-threat-actor-ttps-with-mitre-navigator`
- `analyzing-threat-intelligence-feeds`
- `analyzing-threat-landscape-with-misp`
- `analyzing-typosquatting-domains-with-dnstwist`
- `auditing-tls-certificate-transparency-logs`
- `automating-ioc-enrichment`
- `building-adversary-infrastructure-tracking-system`
- *... and 37 more skills in this subdomain*


#### [[vulnerability-management|vulnerability-management]] — 25 skills

#subdomain-vulnerability-management #tag: vulnerability-management

- `building-patch-tuesday-response-process`
- `building-vulnerability-aging-and-sla-tracking`
- `building-vulnerability-dashboard-with-defectdojo`
- `building-vulnerability-exception-tracking-system`
- `exploiting-vulnerabilities-with-metasploit-framework`
- `implementing-attack-path-analysis-with-xm-cyber`
- `implementing-cloud-vulnerability-posture-management`
- `implementing-continuous-security-validation-with-bas`
- `implementing-epss-score-for-vulnerability-prioritization`
- `implementing-patch-management-workflow`
- `implementing-rapid7-insightvm-for-scanning`
- `implementing-vulnerability-management-with-greenbone`
- `implementing-vulnerability-remediation-sla`
- `implementing-vulnerability-sla-breach-alerting`
- `performing-active-directory-vulnerability-assessment`
- *... and 10 more skills in this subdomain*


#### [[web-application-security|web-application-security]] — 42 skills

#subdomain-web-application-security #tag: web-application-security

- `bypassing-authentication-with-forced-browsing`
- `exploiting-broken-link-hijacking`
- `exploiting-http-request-smuggling`
- `exploiting-idor-vulnerabilities`
- `exploiting-insecure-deserialization`
- `exploiting-mass-assignment-in-rest-apis`
- `exploiting-nosql-injection-vulnerabilities`
- `exploiting-oauth-misconfiguration`
- `exploiting-prototype-pollution-in-javascript`
- `exploiting-race-condition-vulnerabilities`
- `exploiting-server-side-request-forgery`
- `exploiting-sql-injection-with-sqlmap`
- `exploiting-template-injection-vulnerabilities`
- `exploiting-type-juggling-vulnerabilities`
- `exploiting-websocket-vulnerabilities`
- *... and 27 more skills in this subdomain*


#### [[wireless-security|wireless-security]] — 2 skills

#subdomain-wireless-security #tag: wireless-security

- `detecting-bluetooth-low-energy-attacks`
- `performing-bluetooth-security-assessment`


#### [[zero-trust|zero-trust]] — 1 skills

#subdomain-zero-trust #tag: zero-trust

- `implementing-zero-trust-with-beyondcorp`


#### [[zero-trust-architecture|zero-trust-architecture]] — 17 skills

#subdomain-zero-trust-architecture #tag: zero-trust-architecture

- `configuring-aws-verified-access-for-ztna`
- `configuring-identity-aware-proxy-with-google-iap`
- `configuring-microsegmentation-for-zero-trust`
- `configuring-zscaler-private-access-for-ztna`
- `deploying-cloudflare-access-for-zero-trust`
- `deploying-palo-alto-prisma-access-zero-trust`
- `deploying-software-defined-perimeter`
- `deploying-tailscale-for-zero-trust-vpn`
- `implementing-beyondcorp-zero-trust-access-model`
- `implementing-cisa-zero-trust-maturity-model`
- `implementing-device-posture-assessment-in-zero-trust`
- `implementing-identity-verification-for-zero-trust`
- `implementing-microsegmentation-with-guardicore`
- `implementing-zero-trust-dns-with-nextdns`
- `implementing-zero-trust-for-saas-applications`
- *... and 2 more skills in this subdomain*


---

## 📊 Framework Mappings & Coverage

### MITRE ATT&CK™ v19.1

**Coverage:** 805/817 skills mapped to 290 distinct techniques (146 parent + 144 sub-techniques) across 14/14 tactics

**Features:**
- Validates against official [[https://github.com/mitre-attack/attack-python|mitreattack-python]] library
- Zero revoked or deprecated technique IDs
- Reflects v19.1 Defense Evasion restructuring ([[Stealth|Stealth]] and [[Defense Impairment|Defense Impairment]])
- Covers Enterprise, ICS, and Mobile tactics

**Top Covered Techniques:**
1. [[T1059.001|T1059.001]] (PowerShell) — 26 skills
2. [[T1055|T1055]] (Process Injection) — 17 skills
3. [[T1053.005|T1053.005]] (Scheduled Task) — 16 skills
4. [[T1566.001|T1566.001]] (Spearphishing Attachment) — 15 skills
5. [[T1558.003|T1558.003]] (Kerberoasting) — 14 skills

**Related:**
- [[ATTACK_COVERAGE.md|Complete ATT&CK Coverage Matrix]]
- [[mappings/mitre-attack/coverage-summary.md|ATT&CK Technique Reference]]
- [[mappings/attack-navigator-layer.json|MITRE ATT&CK Navigator v4.5 Layer]]

### NIST CSF 2.0

**Coverage:** 804/817 skills mapped to NIST Cybersecurity Framework 2.0

**Framework Scope:**
- 6 functions (Govern, Protect, Detect, Respond, Recover, plus new [[Supply Chain Risk Management|Supply Chain Risk Management]])
- 22 categories
- 106 subcategories

**Related:**
- [[mappings/nist-csf/csf-alignment.md|NIST CSF Alignment Details]]

### MITRE ATLAS

**Coverage:** 93 skills mapped to AI/ML-specific threats

**Framework:** MITRE ATLAS (Adversarial Threat Landscape for Artificial-Intelligence Systems)  
**Version:** 2026.07  
**Scope:** 101 techniques + 77 sub-techniques for AI/ML adversarial threats

### MITRE D3FEND

**Coverage:** 139 skills mapped to defensive countermeasures

**Framework:** MITRE D3FEND (Detect, Deny, Disrupt, Degrade, Deceive)  
**Version:** v1.4.0  
**Scope:** 270+ defensive techniques

### NIST AI RMF

**Coverage:** 97 skills mapped to AI risk management

**Framework:** NIST AI Risk Management Framework  
**Version:** 1.0  
**Functions:** Govern, Map, Measure, Manage

### MITRE Fight Fraud Framework (F3)

**Coverage:** 94 skills mapped to cyber-enabled financial fraud TTPs

**Framework:** MITRE F3 (Fight Fraud Framework)  
**Version:** v1.1 (April 9, 2026)  
**Release:** Co-developed by MITRE CTID with JPMorganChase, Citigroup, Lloyds Banking Group, Standard Chartered, CrowdStrike, Verizon Business, FS-ISAC

**Unique Tactics:**
- [[FA0001|Positioning]] — data collection/manipulation and fraud prep
- [[FA0002|Monetization]] — converting stolen assets to usable funds

**Related:**
- [[docs/mitre-f3-mapping.md|MITRE F3 Mapping Schema]]

---

## 🏷️ Subdomains Reference

All 46 subdomains (including aliases) recognized by the validator and used to classify skills:


#### [[red-teaming|red-teaming]]
**Aliases:** `red-team`

Offensive security operations and adversary emulation

#subdomain-red-teaming #tag: red-teaming


#### [[penetration-testing|penetration-testing]]
**Aliases:** `offensive-security`

Authorized security testing and exploitation

#subdomain-penetration-testing #tag: penetration-testing


#### [[cloud-security|cloud-security]]

AWS, Azure, GCP hardening and threat detection

#subdomain-cloud-security #tag: cloud-security


#### [[threat-hunting|threat-hunting]]

Proactive hypothesis-driven threat detection

#subdomain-threat-hunting #tag: threat-hunting


#### [[threat-intelligence|threat-intelligence]]

Threat actor profiling, STIX/TAXII, intelligence feeds

#subdomain-threat-intelligence #tag: threat-intelligence


#### [[malware-analysis|malware-analysis]]

Static/dynamic analysis, reverse engineering, sandboxing

#subdomain-malware-analysis #tag: malware-analysis


#### [[digital-forensics|digital-forensics]]

Disk imaging, memory forensics, timeline analysis

#subdomain-digital-forensics #tag: digital-forensics


#### [[incident-response|incident-response]]

Breach containment, response playbooks, post-incident

#subdomain-incident-response #tag: incident-response


#### [[web-application-security|web-application-security]]
**Aliases:** `application-security`

OWASP Top 10, SQLi, XSS, SSRF, API security

#subdomain-web-application-security #tag: web-application-security


#### [[network-security|network-security]]

IDS/IPS, firewall rules, traffic analysis, segmentation

#subdomain-network-security #tag: network-security


#### [[identity-access-management|identity-access-management]]
**Aliases:** `identity-and-access-management`, `identity-security`

Entra ID, PAM, zero-trust identity

#subdomain-identity-access-management #tag: identity-access-management


#### [[container-security|container-security]]

Kubernetes RBAC, image scanning, container escapes

#subdomain-container-security #tag: container-security


#### [[api-security|api-security]]

GraphQL, REST, OWASP API Top 10, WAF bypass

#subdomain-api-security #tag: api-security


#### [[zero-trust-architecture|zero-trust-architecture]]
**Aliases:** `zero-trust`

BeyondCorp, CISA maturity, microsegmentation

#subdomain-zero-trust-architecture #tag: zero-trust-architecture


#### [[ot-ics-security|ot-ics-security]]
**Aliases:** `ot-security`

SCADA, Modbus, IEC 62443, historian defense

#subdomain-ot-ics-security #tag: ot-ics-security


#### [[vulnerability-management|vulnerability-management]]

Nessus, scanning workflows, CVSS prioritization

#subdomain-vulnerability-management #tag: vulnerability-management


#### [[soc-operations|soc-operations]]
**Aliases:** `security-operations`

SIEM correlation, alert triage, playbooks

#subdomain-soc-operations #tag: soc-operations


#### [[endpoint-security|endpoint-security]]

EDR, LOTL detection, fileless malware, persistence

#subdomain-endpoint-security #tag: endpoint-security


#### [[cryptography|cryptography]]

TLS, Ed25519, post-quantum, key management

#subdomain-cryptography #tag: cryptography


#### [[devsecops|devsecops]]

CI/CD security, IaC scanning, code signing, Trivy

#subdomain-devsecops #tag: devsecops


#### [[phishing-defense|phishing-defense]]
**Aliases:** `social-engineering-defense`

Email authentication, BEC detection, phishing IR

#subdomain-phishing-defense #tag: phishing-defense


#### [[ransomware-defense|ransomware-defense]]

Precursor detection, response, encryption analysis

#subdomain-ransomware-defense #tag: ransomware-defense


#### [[compliance-governance|compliance-governance]]
**Aliases:** `governance-risk-compliance`

NIST 800-30, CMMC, HIPAA, CIS benchmarks

#subdomain-compliance-governance #tag: compliance-governance


#### [[mobile-security|mobile-security]]

Android/iOS analysis, mobile pentesting, MDM forensics

#subdomain-mobile-security #tag: mobile-security


#### [[ai-security|ai-security]]

LLM red-teaming, prompt injection, MCP/agentic security

#subdomain-ai-security #tag: ai-security


#### [[supply-chain-security|supply-chain-security]]

SBOMs, dependency confusion, malicious packages, SLSA

#subdomain-supply-chain-security #tag: supply-chain-security


#### [[deception-technology|deception-technology]]

Honeytokens, canarytokens, breach detection

#subdomain-deception-technology #tag: deception-technology


#### [[hardware-firmware-security|hardware-firmware-security]]
**Aliases:** `firmware-analysis`, `firmware-security`

CHIPSEC, UEFI, Secure Boot, TPM, bootkit hunting

#subdomain-hardware-firmware-security #tag: hardware-firmware-security


#### [[threat-detection|threat-detection]]

Detection engineering, Sigma rules, Log4j/CVE detection

#subdomain-threat-detection #tag: threat-detection


#### [[blockchain-security|blockchain-security]]

Smart contract analysis, Web3 security, DeFi risks

#subdomain-blockchain-security #tag: blockchain-security


#### [[data-protection|data-protection]]

DLP, encryption, data governance, PII handling

#subdomain-data-protection #tag: data-protection


#### [[purple-team|purple-team]]

Adversary emulation and defense testing collaboration

#subdomain-purple-team #tag: purple-team


#### [[privacy-compliance|privacy-compliance]]

GDPR, CCPA, privacy impact assessments, compliance

#subdomain-privacy-compliance #tag: privacy-compliance


#### [[wireless-security|wireless-security]]

WiFi security, 802.11, Bluetooth, RF analysis

#subdomain-wireless-security #tag: wireless-security


---

## 🔌 Plugin Configuration

### Claude Plugin Setup

**Plugin Name:** `cybersecurity-skills`  
**Version:** 1.3.0  
**Status:** Compatible with Claude Code, GitHub Copilot, Cursor, Gemini CLI, and all [[agentskills.io|agentskills.io]]-compatible platforms

**Configuration Files:**
- [[.claude-plugin/plugin.json|.claude-plugin/plugin.json]] — Plugin metadata
- [[.claude-plugin/marketplace.json|.claude-plugin/marketplace.json]] — Marketplace listing

**Installation:**

```bash
# Option 1: Using npx (Recommended)
npx skills add mukul975/Anthropic-Cybersecurity-Skills

# Option 2: Direct Git Clone
git clone https://github.com/mukul975/Anthropic-Cybersecurity-Skills.git
cd Anthropic-Cybersecurity-Skills
```

**Plugin Features:**
- 817 structured cybersecurity skills
- 6 industry framework mappings
- Instant discovery (30 tokens per skill frontmatter)
- Progressive full-skill loading (500–2,000 tokens per skill)
- Support for 26+ AI platforms

---

## ⚡ Quick Reference

### Common Commands

**Validate all skills:**
```bash
python tools/validate-skill.py --all
```

**Validate a single skill:**
```bash
python tools/validate-skill.py skills/skill-name/
```

**Clone the repository:**
```bash
git clone https://github.com/mukul975/Anthropic-Cybersecurity-Skills.git
cd Anthropic-Cybersecurity-Skills
```

### Framework Coverage Statistics

| Framework | Mapped Skills | Technique Count |
|-----------|--------------|-----------------|
| MITRE ATT&CK v19.1 | 805 | 290+ techniques |
| NIST CSF 2.0 | 804 | 106 controls |
| MITRE ATLAS | 93 | 101 techniques |
| MITRE D3FEND | 139 | 270+ techniques |
| NIST AI RMF | 97 | 4 functions |
| MITRE F3 | 94 | 123 techniques |

### File Quick Links

| File | Purpose |
|------|---------|
| [[index.json|index.json]] | Master skill index (817 entries) |
| [[README.md|README.md]] | Main documentation & getting started |
| [[CONTRIBUTING.md|CONTRIBUTING.md]] | How to add new skills |
| [[SECURITY.md|SECURITY.md]] | Security & authorized-use guidelines |
| [[CODE_OF_CONDUCT.md|CODE_OF_CONDUCT.md]] | Community standards |
| [[ATTACK_COVERAGE.md|ATTACK_COVERAGE.md]] | Detailed MITRE ATT&CK mapping |
| [[tools/validate-skill.py|tools/validate-skill.py]] | Skill validation tool |
| [[docs/mitre-f3-mapping.md|docs/mitre-f3-mapping.md]] | MITRE F3 schema & conventions |

### Top Tags

Most-used skill tags (indicating popular technique areas):

1. #threat-hunting (75 skills)
2. #mitre-attack (65 skills)
3. #threat-intelligence (48 skills)
4. #cloud-security (46 skills)
5. #penetration-testing (45 skills)
6. #incident-response (42 skills)
7. #network-security (41 skills)
8. #red-team (38 skills)
9. #owasp (37 skills)
10. #forensics (35 skills)

---

## 📚 Related Documents

### Core Documentation

- [[README.md|Main README]] — Project overview, frameworks, quick start
- [[CONTRIBUTING.md|Contributing Guide]] — How to add skills, quality checklist
- [[SECURITY.md|Security & Legal]] — Authorized use, compliance, legal guidelines
- [[CODE_OF_CONDUCT.md|Code of Conduct]] — Community standards and expectations

### Technical References

- [[ATTACK_COVERAGE.md|MITRE ATT&CK Coverage]] — Detailed technique mapping (805 skills)
- [[docs/mitre-f3-mapping.md|MITRE F3 Mapping Schema]] — Fraud framework conventions
- [[mappings/README.md|Framework Mappings]] — How to use MITRE ATT&CK Navigator layers
- [[mappings/mitre-attack/coverage-summary.md|ATT&CK Technique Reference]] — Full technique index
- [[mappings/nist-csf/csf-alignment.md|NIST CSF Alignment]] — CSF control mappings
- [[tools/agentskills-skill.schema.json|Skills Schema]] — JSON Schema for validation

### Repository Resources

- [[.github/workflows/update-index.yml|Update Index Workflow]] — Auto-index generation
- [[.github/workflows/validate-skills.yml|Validation Workflow]] — CI/CD skill checks
- [[.github/workflows/sync-marketplace-version.yml|Version Sync Workflow]] — Marketplace sync
- [[.claude-plugin/plugin.json|Plugin Configuration]] — Claude plugin metadata
- [[.claude-plugin/marketplace.json|Marketplace Listing]] — Marketplace entry

### External Links

- [GitHub Repository](https://github.com/mukul975/Anthropic-Cybersecurity-Skills)
- [agentskills.io Standard](https://agentskills.io)
- [MITRE ATT&CK Framework](https://attack.mitre.org)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [MITRE ATLAS](https://atlas.mitre.org)
- [MITRE D3FEND](https://d3fend.mitre.org)
- [NIST AI Risk Management Framework](https://airc.nist.gov/AI_RMF)
- [MITRE Fight Fraud Framework (F3)](https://ctid.mitre.org/fraud/)

---

## 🔍 How AI Agents Use These Skills

Each skill costs **~30 tokens to scan** (frontmatter only) and **500–2,000 tokens to fully load** (complete workflow). This progressive disclosure architecture allows agents to:

1. **Scan all 817 skills** (~30 tokens each) to identify relevant ones by tags, description, domain, and framework mappings
2. **Load top matches** (~500–2,000 tokens each) for detailed workflows and step-by-step instructions
3. **Execute structured workflows** following real practitioner patterns, not generated summaries

**Example Agent Flow:**

```
User: "Analyze this memory dump for credential theft"

Agent Process:
  1. Scans 817 skill frontmatters (~30 tokens)
     → Identifies 12 relevant skills by matching tags/domain
  
  2. Loads top 3 matches:
     • performing-memory-forensics-with-volatility3
     • hunting-for-credential-dumping-lsass
     • analyzing-windows-event-logs-for-credential-access
  
  3. Executes Workflow sections step-by-step
     → Runs Volatility3 plugins, checks LSASS patterns, analyzes event logs
  
  4. Returns structured findings
```

---

## 📊 Project Statistics

- **Skills:** 817 production-grade cybersecurity procedures
- **Frameworks Mapped:** 6 (MITRE ATT&CK, NIST CSF 2.0, MITRE ATLAS, MITRE D3FEND, NIST AI RMF, MITRE F3)
- **Subdomains:** 46 cybersecurity specializations
- **Framework Coverage:** 805 ATT&CK, 804 NIST CSF, 139 D3FEND, 97 AI RMF, 94 F3, 93 ATLAS
- **Supported Platforms:** 26+ (Claude Code, Copilot, Cursor, Gemini CLI, etc.)
- **License:** Apache 2.0
- **Repository:** https://github.com/mukul975/Anthropic-Cybersecurity-Skills
- **Last Updated:** August 10, 2026

---

## 📝 How to Use This Document

### In Obsidian

This document is fully optimized for Obsidian:

- **Click any [[wikilink]]** to jump to related skills, tools, frameworks, or references
- **Use the [[Graph View]]** to visualize connections between skills, subdomains, and frameworks
- **Filter by tags** (#threat-hunting, #cloud-security, #mitre-attack, etc.)
- **Quick Open (Cmd+P)** to search and jump to specific skills or subdomains

### Key Navigation Patterns

- **By Subdomain:** Jump to [[red-teaming|Red Teaming]], [[cloud-security|Cloud Security]], [[digital-forensics|Digital Forensics]], etc.
- **By Framework:** Search for MITRE ATT&CK techniques (e.g., [[T1055|T1055]]), NIST CSF controls, or F3 fraud techniques
- **By Tool:** Find skills using Mimikatz, Volatility3, Kubernetes, GCP, etc. (linked in skill tags)
- **By Author:** Filter skills by author (e.g., #author:mahipal)

### Recommended Workflow

1. **Explore by subdomain** if you're new to a security area
2. **Search by framework ID** if you're responding to a specific ATT&CK technique
3. **Use graph view** to find connected skills across domains
4. **Follow wikilinks** to jump between related procedures and frameworks

---

## 🤝 Contributing

To add a new skill or improve existing ones, see [[CONTRIBUTING.md|Contributing Guide]].

**Skill Quality Checklist:**
- [ ] Name is lowercase kebab-case (1–64 characters)
- [ ] Description is clear and ≥50 characters
- [ ] Includes [[#required-frontmatter-fields|all required frontmatter fields]]
- [ ] Instructions are actionable with real commands
- [ ] Domain is set to `cybersecurity`
- [ ] Subdomain is from [[#subdomains-reference|allowed list]]
- [ ] Tags include ≥2 relevant items
- [ ] Framework IDs are valid (run `python tools/validate-skill.py`)

---

## 📄 License & Attribution

**License:** Apache 2.0  
**Repository:** [https://github.com/mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills)

This document is part of the Anthropic Cybersecurity Skills library and follows the same Apache 2.0 license.

---

**Last Updated:** August 10, 2026  
**Document Version:** 1.0  
**Status:** Complete & Obsidian-Optimized  

*Generated from repository index with full framework mapping coverage and Obsidian cross-linking for seamless navigation and knowledge discovery.*
