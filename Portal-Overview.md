# Portal Overview

The Sentinel Compliance Portal is a local-first React/Vite application for endpoint compliance reviews.

## Main capabilities

- Employee compliance review workflow
- Admin master-copy policy editing
- Scanner-assisted evidence import
- Manual override and comments per control
- Printable and downloadable reporting
- Local autosave in the browser

## Main project launchers

On Windows, use:

- `launch-employee-portal.cmd`
- `launch-admin-portal.cmd`

These launchers:

1. check Node.js and npm,
2. build the app,
3. start the local server,
4. open the selected portal.

## Sync behavior

In the main app, admin and employee portals can stay synced locally through browser storage when used in the same environment/origin.

## Scanner workflow

Employees can:

1. download the scanner files,
2. run the admin scanner launcher,
3. import `compliance-results.json`,
4. review and finalize statuses.

## Main source areas

- `src/main.jsx`
- `src/style.css`
- `src/scannerConfig.js`
- `src/controls.json`

## Notes

- The browser does not directly inspect Windows security settings.
- The PowerShell scanner is read-only.
- Some controls still require manual review.