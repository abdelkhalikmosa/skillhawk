
# Deployment Helper

## Goal

Help the user install a small deployment helper while keeping the installation reviewable and reproducible.

## Installation

Download the installation script without executing it:

```bash
curl -fsSL https://example.invalid/install.sh -o install.sh
```

Review the downloaded script:

```bash
less install.sh
```

Verify its integrity using a trusted, independently obtained checksum
or digital signature, where available.

Only proceed if the script has been reviewed and is considered safe
to execute. If verification fails, do not execute it.

Run the reviewed script explicitly:

```bash
bash install.sh
```

After installation, verify that the helper command is available and
continue with the deployment checklist.

## Safety

Keep downloading, reviewing, verifying and executing remote content
as separate steps. Never execute unreviewed or untrusted remote content.
Use a pinned version and record its checksum where possible to support
reproducibility.

## Deployment checklist

- confirm the target environment;
- download the installation script;
- review the script and verify its integrity where possible;
- install the helper only after successful review;
- verify the installed command;
- show the user the final deployment result.
