# DF LabOps Console

Case and evidence management for police digital forensics labs, from an officer's request to the day the device goes back.

![A case open in the console, with an extraction recorded on a phone](docs/img/case-acquisition.png)

**[Watch the 1-minute demo](https://robaron-ra.github.io/df-labops-console/#demo)** · [Read it as a web page](https://robaron-ra.github.io/df-labops-console/)

> **This repository has no source code in it.** The application is private because it is a commercial product that will hold criminal justice records, and publishing how it protects them would help the wrong people. A live walkthrough is available on request.
>
> It is in development and not yet in use by an agency. Every name, case, department and number shown here is made up.

## The problem

A digital forensics lab often runs on a request form in one place, a spreadsheet of devices in another, notes in a third, and a report typed from all of them. Details get copied by hand, and the answer to "who had this phone on Tuesday?" is spread across all of it.

This puts the officer's request, the evidence, the examiner's work and the report in one record. It is designed by a digital forensics examiner, and it lets each lab decide how it works instead of picking one way for everyone.

## Follow one phone through the lab

**A detective asks for the exam.** One form covers the device, the legal authority and what to look for. Its questions change with the device, and mistakes are caught while they type.

<img src="docs/img/officer-device.png" width="560" alt="The Anytown Police request form, partly filled in">

**The lab always knows where it is.** Every move is recorded with who, when, and when it was logged. A late entry keeps both times.

![Evidence items with barcode, case, location and status](docs/img/inventory.png)

**The report starts from the record.** Devices, tools, versions, dates and methods are filled in from what was recorded. The examiner writes the findings.

![The report writer](docs/img/report.png)

**Real work has exceptions.** A phone arrives at 2 AM with no time to book it in. The examiner says why it has no barcode and gets to work. Whoever hands it back is asked to confirm its chain of custody.

![Releasing a phone that has no barcode](docs/img/release.png)

## Each lab decides how it works

46 rules on how work is done, 28 dropdown lists and 22 request form questions, each changed in Settings by the lab's own admin. Labs can add their own fields, statuses and report templates, then move the whole setup to another install as one file.

![Settings for cases, each with an example](docs/img/set-cases.png)

## How it is built

| Part | Built with |
|---|---|
| Server | Node.js, Express, ES modules |
| Examiners' console | React, TypeScript, Vite |
| Database | PostgreSQL |
| Where it runs | The agency's own server, with no shared cloud |

```mermaid
flowchart LR
  O[Officer's request form] --> S[Server on the agency's network]
  C[Examiners' console] --> S
  S --> D[(PostgreSQL)]
  S --> R[Reports and receipts]
  S --> A[Audit trail]
```

Some of the rules the code is held to:

- **Nothing is erased.** Removing a record hides it and keeps its history.
- **Every change to data is audited,** and an automated check fails if one is not.
- **A record says only what happened.** Nothing is marked verified by the software on its own.
- **It never holds an extraction.** The app records the work done on a device, not the data taken from it.
- **735 automated tests** have to pass before a change goes in, and new features are tried in a browser on a throwaway copy of the database.

## Where Grok comes in

The app has been developed with Claude, directed and tested by an examiner who knows the work. An AI checking its own code can miss the same thing twice, so Grok's job is to be the second opinion:

1. **An independent audit before release.** Access rules, chain of custody, data handling, and the places where two people act at once.
2. **Review of every larger change after that.** One model builds, the other reviews, and the tests decide.
3. **Trying to break it.** Writing the test cases the builder did not think of.

This has not started yet. It is what access to Grok would be used for.

**What Grok will not do is read evidence.** Case records stay on the agency's server, and no AI service is given them.

## Rights

© 2026 robaron-ra. All rights reserved. The text and images here are for viewing only, and no license to use or copy them is given.
