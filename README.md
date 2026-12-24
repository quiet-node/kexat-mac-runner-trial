# Kexat: one trial on GitHub-hosted macOS runners

This repository belongs to the open-source project [Kexat](https://github.com/quiet-node/kexat). It exists for one trial, which finds out which parts of Kexat can be tested on the macOS machines that GitHub hosts.

The trial covers four parts: a role account, a daemon, a launch constraint and a restart. It uses small test programs that the workflow itself contains. It does not test the installed product.

- The workflow is [`.github/workflows/mac-runner-probe.yml`](.github/workflows/mac-runner-probe.yml). It starts by hand only.
- This repository holds no Kexat code and no secrets.
- The result says what a hosted machine allows. It says nothing about the security of Kexat.

The decision behind the trial is row PD-140 of the [Kexat requirements](https://github.com/quiet-node/kexat/blob/main/docs/product/PRD.md). The work on Kexat happens in the [main repository](https://github.com/quiet-node/kexat).
