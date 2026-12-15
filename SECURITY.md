# Security

## Running Unshroud on untrusted code

Unshroud is an analysis tool, not a sandbox. Concrete code of the analyzed image runs natively on the host CPU
(re-encoded and run against Unshroud's own page table), and the image's own initialization can run with `--init`.
Analyze malware and other untrusted samples inside a disposable virtual machine.

## Reporting a vulnerability

Report vulnerabilities privately with GitHub's **Report a vulnerability** button on the
[Security tab](https://github.com/unshroud/unshroud/security), not in public issues. Include the steps to reproduce,
and a sample PE if one is needed and you can share it.

In scope:

- memory corruption or a crash of Unshroud itself while loading or analyzing a crafted PE image;
- analyzed code reaching memory or state of the host process outside what Unshroud gives it;
- the Python module or the build scripts doing something unsafe with their inputs.

Fixes go into the latest release and the `main` branch.
