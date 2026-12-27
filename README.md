<h1 align="center">Hidata Pro Portable - Portable Data Logger on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6f42c1?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Hidata Pro Portable - serial polling, CSV export, timestamped logs, field data acquisition</i></p>

<p align="center"><img src="./assets/cover.png" alt="Hidata Pro Portable on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Get Started on Windows</h2>

<p align="center">
  <a href="https://egorhuang61.github.io/hidata-pro-portable/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A test engineer who runs bench and field measurements for a small instrumentation contractor, using Hidata Pro Portable for about four years on laptops that travel between sites.

## Opening question

> Q: What does a normal day with Hidata Pro Portable look like for you?

Most days start with a serial device already sitting on a COM port, so the user opens a session, points the poller at that port, and lets it run while other work happens. The timestamped session log does most of the heavy lifting. Nothing gets re-typed later.
​
## On the workflow

> Q: How do you start a project in Hidata Pro Portable?
​
The user creates a session first and names it after the job number, not the date. Then it sets the poll interval and the target device in the polling configuration panel. Getting the session name right at the start saves confusion when six log files from the same week land in the same folder.

> Q: What happens in the middle of a long recording session?

Mid-session, the user watches the live readout panel to confirm values are still arriving on the expected cadence. If a device drops off, the reconnect handling in the polling settings picks it back up without killing the session. The user checks the log tail rather than the graph when something looks off.
​
> Q: How do you finish a session and hand off the data?

When the run ends, the user closes the session cleanly and exports through the CSV export dialog, choosing comma delimiters and ISO timestamps. The timestamped session log goes with the CSV as a companion file. Clients get both, because the log explains gaps the CSV alone cannot.

## Hot takes

| Topic | Hot take |
|---|---|
| Poll interval | shorter is not better |
| CSV delimiters | stick with commas |
| Session naming | worth learning early |
| Timestamp format | ISO or nothing |
| Log verbosity | best kept at defaults |

## Closing question

> Q: What would you tell someone starting with Hidata Pro Portable today?

Set the timestamp format to ISO once, in the global preferences, before recording anything. It carries into every CSV export and session log afterward, and retrofitting timestamps across old files is a week nobody wants. After that, let the log run and stop watching the graph.

## Notes

Hidata Pro Portable is a product of its respective vendor. Windows is a trademark of Microsoft Corporation. Names and marks referenced here belong to their owners.

<!-- m:ae1d45fb00 -->
