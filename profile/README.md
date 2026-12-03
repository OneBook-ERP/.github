<p align="center">
  <img src="https://raw.githubusercontent.com/OneBook-ERP/.github/main/profile/assets/banner.svg" alt="OneBook ERP: Embedded ERP, not another bookkeeping software" width="100%">
</p>

<p align="center">
  <b>Open source · Open IIoT · Open innovation</b><br>
  A place for geeks, from Tamil Nadu, serving clients around the world.
</p>

<p align="center">
  <img alt="Built on Frappe" src="https://img.shields.io/badge/built%20on-Frappe-0089FF?style=for-the-badge">
  <img alt="Open source" src="https://img.shields.io/badge/open-source-34d399?style=for-the-badge">
  <img alt="Made in Tamil Nadu" src="https://img.shields.io/badge/made%20in-Tamil%20Nadu-f59e0b?style=for-the-badge">
</p>

---

## Who we are

Our clients don't want another book-keeping tool. They want an **embedded ERP**: software that sits inside the shop floor, the warehouse, the showroom and the lab, and runs the business from there.

We are a Tamil Nadu team building **vertical, open-source ERP products** on Frappe and ERPNext, and shipping them to clients across the globe. We believe the best way to build trustworthy business software is in the open.

## How we work

### 🎯 Zero-failure implementation

Most ERP projects fail at go-live, not in the code. So we move the failure earlier, to where it is cheap.

| Stage | What happens | Failure it removes |
|---|---|---|
| **Mine** | We study how the business really runs before we configure anything | Building for the process on paper, not the real one |
| **Fit** | Every step is mapped to Frappe standard first, custom code last | Needless customisation |
| **Review** | Every change passes an AST-based code review gate | Bugs and unsafe patterns reaching a client site |
| **Rehearse** | Migrations are dry-run on a clone of real data, with a rollback path | Surprises on go-live day |
| **Launch** | The team goes live only once the rehearsal is clean | Launch-day firefighting |

The aim is simple: **no failed go-lives.** Anything that can break, we break first, on our side.

### ⛏️ Frappe-first process mining

We start from the event trail the business already leaves behind: orders, stock moves, approvals, payments. Process mining shows where work actually flows, where it waits and where it loops. We then map that onto Frappe's native DocTypes and workflows, so clients get the standard platform instead of a one-off fork.

### 🌳 AST-based code reviewers

Our reviewers read the syntax tree, not just the diff text. They check Frappe-specific rules: permission checks, unsafe SQL, hooks, and patches that can't be re-run safely. They run before a human opens the pull request, so human review time goes to design, not to catching typos.

### 🏭 Open IIoT

Machines, RFID, scales and sensors should talk to the ERP without a proprietary gateway in between. We build open connectors so shop-floor data lands directly in stock, production and quality records.

### 🧪 Open innovation

We publish our vertical apps and share what we learn. Each industry we serve adds a reusable vertical for the next one.

## What we build in the open

| Project | What it is |
|---|---|
| [**campus**](https://github.com/OneBook-ERP/campus) | Higher-education layer on Frappe Education and ERPNext for Indian colleges |
| [**ob_apparel**](https://github.com/OneBook-ERP/ob_apparel) | Yarn → fabric → garment manufacturing flow |
| [**ob_jewellery**](https://github.com/OneBook-ERP/ob_jewellery) | Jewellery vertical |
| [**ob-poultry**](https://github.com/OneBook-ERP/ob-poultry) | Poultry vertical |
| [**onebook_fenestration**](https://github.com/OneBook-ERP/onebook_fenestration) | Windows and fenestration vertical |
| [**onebook_school**](https://github.com/OneBook-ERP/onebook_school) | School management |
| [**Auto-Ledger**](https://github.com/OneBook-ERP/Auto-Ledger) | The road to eliminating manual accounting assistance |
| [**OneChat**](https://github.com/OneBook-ERP/OneChat) / [**yourwhatsapp**](https://github.com/OneBook-ERP/yourwhatsapp) | Chat and WhatsApp for ERPNext |
| [**flowlane**](https://github.com/OneBook-ERP/flowlane) | Workflow tooling |
| [**cad_quote**](https://github.com/OneBook-ERP/cad_quote) | Quotation from CAD |
| [**ob_mobile_ui**](https://github.com/OneBook-ERP/ob_mobile_ui) | React Native mobile components |

## Our promise

> **Committed to contribute. Co-created. Do crack. Be the change. Open to collaborate.**

- **Contribute** back to Frappe and ERPNext, not just consume them.
- **Co-create** with clients and the community, not for them behind closed doors.
- **Crack** the hard problems: the ones other vendors call "not possible in ERP".
- **Be the change** that moves ERP from bookkeeping to running the business.
- **Collaborate** openly. Issues, pull requests and ideas are welcome.

## Want to know more?

Building on Frappe, running a factory, or just a fellow geek? **Let's connect.**

- 🌐 Open an issue or discussion in any public repo
- 🤝 Pull requests are welcome

Cheers! 🙌
