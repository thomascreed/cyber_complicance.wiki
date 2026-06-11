# Sentinel Compliance Portal Wiki

Welcome to the **Sentinel Compliance Portal** wiki.

This wiki documents the current project structure, usage, deployment flow, and the employee-only package workflow.

## Pages

- [[Portal Overview]]
- [[Employee-Only Package]]

## Quick Start

### Main portal

Use either of the Windows launchers from the main project folder:

- `launch-employee-portal.cmd`
- `launch-admin-portal.cmd`

### Employee-only package

Send the full `employee-only-package` folder to employees and have them run:

- `launch-employee-portal.cmd`

### Manual admin-to-employee update flow

1. Export the latest master copy from the admin portal.
2. Send the exported `sentinel-master-copy.json` file to the employee.
3. The employee uses **Import Latest Master Copy** in the employee portal.
