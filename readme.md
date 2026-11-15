# Docs

This repository holds documentation for pretty much everything. It also has templates that may be useful for projects.

---

## Table of Contents

- [Repository Structure](#repository-structure)


---

## Repository Structure

- **[readme.md](readme.md)**: this document.

- **guides**: guides for different tools and technologies.
  - **[vm.md](guides/vm.md)**: guide on how to use Virtual Machines. From their instalation, to file synching and access through `ssh`.

- **tool_docs**: documentation for different tools.
  - **[nmap.md](tool_docs/nmap.md)**: nmap documentation. Used to find services, and explore networks.
  - **[ffuf.md](tool_docs/ffuf.md)**: ffuf documentation. Used to find information on many different things, such as endpoints, files and find possible variables that URLs take.
  - **[git-dumper.md](tool_docs/git-dumper.md)**: git-dumper documentation. Used to dump and reconstruct exposed Git repositories from HTTP servers.
  - **[curl.md](tool_docs/curl.md)**: curl documentation. Used to perform manual HTTP requests, handle cookies, custom headers, and test payloads.
  - **[snmp.md](tool_docs/snmp.md)**: snmpwalk and snmpget documentation. Used to query and walk SNMP MIB trees and debug UDP network responses.
  - **[flask-unsign.md](tool_docs/flask-unsign.md)**: flask-unsign documentation. Used to inspect, crack, and forge client-side Flask session cookies.
  - **[virsh.md](tool_docs/virsh.md)**: virsh documentation. Used to manage KVM/QEMU virtual machines and snapshots via the command line.

- **templates**: templates that may be used for a variety of purposes.
  - **[test_runners.md](test_runners.md)**: a specification file about test runners. It contains guidelines for a good implementation as well as a descriptive example.
