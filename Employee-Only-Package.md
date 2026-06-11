# Employee-Only Package

The employee-only package is a standalone distribution for employees who should not receive admin access.

## Folder to send

Send the full:

- `employee-only-package/`

folder to the employee.

## How employees run it

1. Keep all files in the package folder together.
2. Double-click `launch-employee-portal.cmd`.
3. The package starts a small local server and opens the employee portal.

## What is included

- employee portal HTML
- built JS/CSS assets
- icon
- scanner files
- employee-only launcher
- employee-only local server

## What is not included

- `admin.html`
- admin portal launcher
- real-time sync with the admin portal on another machine

## Manual update flow from admin

This package supports manual master-copy updates:

1. Admin exports `sentinel-master-copy.json` from the admin portal.
2. Admin sends that file to the employee.
3. Employee opens the employee-only portal.
4. Employee clicks **Import Latest Master Copy**.
5. Employee selects the exported JSON file.

The employee portal then updates to that latest admin baseline.

## Important notes

- Node.js must be installed on the employee machine.
- Do not move the launcher out of the package folder.
- This package is standalone and does not live-sync with admin.