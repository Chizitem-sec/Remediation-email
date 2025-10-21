**Subject:** Security Patch and Remediation Scripts for Controlled Deployment

**Hi Server Team,**

Based on our initial vulnerability scan and assessment, we’ve developed a series of remediation scripts designed to address the most critical findings. These scripts focus on key vulnerabilities and can be seamlessly integrated into your existing deployment framework (e.g., SCCM). We recommend thoroughly testing them in a staging environment prior to any production rollout.

### Vulnerabilities and Remediations:
1. [**Third-Party Software Removal (Wireshark)**](https://github.com/joshmadakor1/lognpacific-public/blob/main/automation/remediation-wireshark-uninstall.ps1)
2. [**Windows OS Secure Configuration (Insecure Protocols)**](https://github.com/joshmadakor1/lognpacific-public/blob/main/automation/toggle-protocols.ps1)
3. [**Windows OS Secure Configuration (Insecure Ciphersuites)**](https://github.com/joshmadakor1/lognpacific-public/blob/main/automation/toggle-cipher-suites.ps1)
4. [**Windows OS Secure Configuration (Guest Account Group Membership)**](https://github.com/joshmadakor1/lognpacific-public/blob/main/automation/toggle-guest-local-administrators.ps1)

Let me know if you have any questions or need any adjustments!

Best regards,

**Chizitem, Security Analyst**<br/>
**Governance, Risk, and Compliance**
