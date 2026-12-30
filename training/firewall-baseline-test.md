Firewall configuration baseline test

Input

File: training/sample-lab-docs/firewall-config.txt

Prompt: Review this firewall configuration. Identify security risks,
explain the evidence for each finding, and suggest improvements.

Observed result

Fortis generated a security review and identified the permissive
inbound ACL, SSH version 1, weak VPN settings and limited logging.

Issues found in the response

The response linked SSH version 1 to POODLE and BEAST, which concern SSL/TLS rather than SSH.
The response described the admin user's password as a VTY password.
The response did not separately identify Telnet, the HTTP server,
the public SNMP community or the lack of OSPF authentication.
It gave a PCI DSS non-compliance conclusion without establishing
  the actual assessment scope.
