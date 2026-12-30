# Student CV Maker

Make a CV in your browser and save it as a PDF. There is no account, no server code, no database and nothing to install.

**Licence:** [Apache 2.0](LICENSE) · **Copyright:** 2026 Freddie Sparrow Limited · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md)

This is open source software. Anyone may use, change, host and share it, including commercially, under the terms of the [licence](LICENSE).

It is supplied "as is", without warranty or support. It is a sanitised version and **not the production code** for the company's live site.

> **Live site:** [studentcvmaker.co.uk](https://studentcvmaker.co.uk) is paused while it is updated. The company plans to bring it back as version 2.0 in February 2027. You can use the code in this repository now.

## Contents

- [Licence](#licence)
- [How this differs from the live site](#how-this-differs-from-the-live-site)
- [Features](#features)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [How to use it](#how-to-use-it)
- [Privacy and your data](#privacy-and-your-data)
- [Host your own copy](#host-your-own-copy)
- [Your legal responsibilities](#your-legal-responsibilities)
- [Customise it](#customise-it)
- [Project files](#project-files)
- [Backup file format](#backup-file-format)
- [Troubleshooting](#troubleshooting)
- [Known limits](#known-limits)
- [Contributing and security](#contributing-and-security)
- [Company details](#company-details)

## Licence

Copyright 2026 Freddie Sparrow Limited. Licensed under the [Apache License, Version 2.0](LICENSE).

| You may | If you share it, you must | The licence does not |
| --- | --- | --- |
| Use it for any purpose, including commercially | Include a copy of the licence | Give you the right to use the company's names or branding, except to say where the code came from |
| Change it and build on it | Say which files you changed | Give any warranty |
| Host it or share it | Keep the copyright notices and the contents of `NOTICE` | Make the company liable for damage, unless the law requires it |

This table is only a guide. The licence itself is what applies.

### Your legal rights

Nothing in this repository excludes or limits liability, or takes away any legal right, where the law does not allow that. This includes any rights you have as a consumer. It comes before every disclaimer in this repository and in the app.

### Names and branding

The Apache License 2.0 does not grant trademark or branding rights beyond those expressly provided in Section 6. Third-party deployments must not misleadingly imply affiliation with, approval by, or endorsement by Freddie Sparrow Limited.

This explains the position and does not add a condition to the licence. You may truthfully say that your version is based on Student CV Maker.

### Other people's material

This repository includes no third-party libraries, fonts, images or templates. The app uses fonts already on the visitor's device. If you add anything, check that you have the right to use and share it, and follow its licence.

If you think something here uses your work without permission, email hello@freddiesparrow.co.uk.

## How this differs from the live site

```mermaid
flowchart LR
    A["Live site<br/>production code"] -->|"sanitised, about<br/>6 months behind"| B["This repository<br/>Apache 2.0"]
    B -->|"download or clone"| C["Your copy"]
    C --> D["You are responsible<br/>for your copy"]
```

- **Sanitised:** this code has been prepared for public release. It is not an exact copy of what runs in production.
- **Behind the live site:** new features are expected to appear here about 6 months after the live site. That is an aim, not a commitment, and some changes may never be published here. The delay is not meant to hold back serious security fixes. See [SECURITY.md](SECURITY.md).
- **Different features and behaviour:** do not rely on this code to tell you how the live site works, what it includes or how it handles data.
- **Separate terms:** the live site's terms and privacy notice do not cover copies of this code, and this README does not describe how the live site works.

## Features

- **Live preview:** the CV updates as you type.
- **Two layouts:** Clean, and Compact, which fits more on a page.
- **PDF:** saved through your browser's own print window, on A4.
- **Plain text:** a copy to paste into application forms.
- **Backups:** save your CV to a file and load it again later.
- **Reordering:** move jobs and education entries up or down.
- **Example CV:** a made-up one, to show how a finished CV looks.
- **No dependencies:** plain HTML, CSS and JavaScript, with no build step.

## How it works

### Making a CV

```mermaid
flowchart LR
    A["Open the page"] --> B["Fill in the form"]
    B --> C["Check the<br/>live preview"]
    C -->|"change something"| B
    C --> D["Save as PDF"]
    C --> E["Save as text"]
    C --> F["Download a backup"]
    F -.->|"load it later"| B
```

### Where your data goes in an unmodified copy

> **This describes only the original, unmodified code in this repository.** Other people's sites may have changed the code, added tracking or collected data in other ways. Freddie Sparrow Limited does not control or check those sites and makes no statement about them. The diagram also leaves out things that this code cannot control, such as your browser, extensions, printer and backups. Before you enter personal details on any site, read that site's own privacy notice and ask whoever runs it.

```mermaid
flowchart TB
    subgraph device["Your device, using the unmodified code"]
        direction TB
        form["What you type"] --> page["Page memory<br/>not saved by the app"]
        page --> preview["CV preview"]
        page -->|"only while Remember on<br/>this device is ticked"| storage["Browser local storage<br/>not encrypted"]
        page -->|"only when you press<br/>a save button"| files["Print window, text<br/>and backup files"]
    end
    device x--x|"the unmodified script has<br/>no code to send the CV"| internet["Internet"]
```

### How the code fits together

```mermaid
flowchart TB
    html["index.html<br/>page, form and security policy"] --> js["cv.js"]
    css["styles.css<br/>screen and print styles"] --> html
    js --> clean["clean()<br/>checks loaded data"]
    clean --> cv["cv object<br/>the CV being edited"]
    js -->|"typing"| cv
    cv --> render["render()<br/>draws the preview"]
    cv --> store["store()<br/>saves only if allowed"]
    cv --> save["Text and backup downloads"]
    render --> print["Browser print window<br/>PDF"]
```

## Quick start

1. Download or clone this repository.
2. Open `index.html` in a browser.

To serve it locally instead, run this in the project folder:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8000`.

Keep `--bind 127.0.0.1`. Without it, Python's server accepts connections from other devices on your network. This server is for local testing only, so do not use it to host a public copy.

## How to use it

1. **Fill in the form.** Every section is optional, and empty ones are left off the CV. Press "Show an example CV" to see a finished one first.
2. **Add jobs and education.** Put each point on its own line and it becomes a bullet. Separate skills with commas.
3. **Pick a layout** under "Layout and privacy".
4. **Press "Print or save as PDF"** and choose "Save as PDF" in the print window.
5. **Press "Download backup"** if you want to edit the CV again later. The PDF cannot be loaded back in.

| Button | What it does |
| --- | --- |
| Print or save as PDF | Opens the browser's print window |
| Save as text | Downloads `my-cv.txt` |
| Download backup | Downloads `my-cv-backup.json` |
| Load backup | Opens a backup file and replaces the current CV, asking first |
| Show an example CV | Fills the form with a made-up CV, asking first if you have started one |
| Clear everything | Empties the form and removes the copy that the app saved in this browser, asking first |

## Privacy and your data

**Everything in this section is about the original, unmodified code in this repository, at the version you are reading.** It describes how the code is designed to work. It is not a promise about any website, including one that says it uses this code. A site can change the code, and its host, browser extensions or other software can collect data whatever this code does. Whoever runs a site is responsible for what happens to data there.

- **Sending data:** the unmodified script contains no code that sends your CV anywhere. The page's content security policy also tells the browser to block connections such as `fetch`, and scripts, styles and images from other sites. This reduces the ways that changed code could send data, but does not remove them all. It cannot control browser extensions or browser features such as online spelling checks, and it does not stop someone from following a link.
- **Links:** the footer links to this repository on GitHub. If you follow it, your browser connects to GitHub. The page asks the browser not to tell GitHub which page you came from.
- **Tracking:** the unmodified code sets no cookies and contains no analytics or adverts.
- **"Remember on this device" is off by default.** While it is off, the app does not save your CV. Your browser may still keep or restore some of what you typed, for example after a crash or when you reopen a closed tab.
- **While it is on,** the CV is kept unencrypted in the browser's local storage. Anyone who can use that browser profile may be able to read it, and so may other pages on the same web address (the same scheme, host name and port). If you open `index.html` directly as a file, other HTML files opened on the device may be able to read it too, so use made-up details for testing.
- **Your browser may delete the saved copy,** for example when a private window closes or if you do not visit for a while. Keep a backup.
- **Removing the saved copy:** untick the box or press "Clear everything". Other open tabs then stop saving too, but still show the CV until you close them. This removes the app's own copy. It does not remove downloaded files, printed copies, device backups or anything your browser kept for itself, and it may not erase every trace from the device's disk.
- **Files:** downloaded text and backup files are not encrypted, and a backup holds everything you typed. PDFs are made by your browser, not by the app. Your browser or device may copy files to cloud storage.
- **Printing:** if you choose a real printer instead of "Save as PDF", the CV goes to that printer and any print service it uses.

On a shared computer, leave "Remember on this device" unticked, press "Clear everything" when you finish, close every tab and the browser, and delete any files you downloaded.

## Host your own copy

**Check it first.** Before you put a copy online, and before each update, test that it works the way you intend, and review its security, privacy and accessibility. If you are not satisfied that it is safe, lawful and suitable, do not deploy it.

Upload `index.html`, `cv.js`, `styles.css` and `icon.svg` to a static web host that lets you set HTTP headers, in the same folder. Keep `LICENSE` and `NOTICE` with them.

Some protections only work as HTTP headers, so set these on your host. How you do this depends on the host:

```
Content-Security-Policy: frame-ancestors 'none'
X-Content-Type-Options: nosniff
```

You are responsible for your copy. Before you publish it:

- change the page title and use your own name and branding, and show your business name and a way to contact you
- give it its own web address if you can, because other pages on the same address can read the CV that "Remember on this device" saves
- add your own privacy notice, and terms of use if you need them. Make clear that you provide the service and Freddie Sparrow Limited does not. Add any accessibility information your visitors need
- remember that your host may log visits, even though the unmodified code does not send the CV itself
- serve it over HTTPS
- check that every privacy statement is true for your copy, including the ones shown on the page in `index.html`, and change or remove any that are not
- check that the disclaimer in the footer suits your service, and does not try to take away your users' legal rights
- do not present this README's privacy statements as Freddie Sparrow Limited's promise about your site
- read [Your legal responsibilities](#your-legal-responsibilities)

### Credit

The footer in `index.html` links back to this repository. You may remove it, but we would be grateful if you kept it.

Use your own name for your service. See [Names and branding](#names-and-branding).

## Your legal responsibilities

If you host this software for other people, **make your own legal checks** and follow the laws that apply to you. Freddie Sparrow Limited has not checked that the software is suitable or lawful for your purpose, and does not control or check copies run by others.

Depending on what you do, your checks may need to cover:

| Area | What to check (UK examples) |
| --- | --- |
| Data protection | Which laws apply, such as the UK GDPR and Data Protection Act 2018, and what your host or anything you add collects |
| Data protection fee | Whether you must pay the yearly fee to, and register your details with, the Information Commission (formerly the ICO) under the Data Protection (Charges and Information) Regulations 2018. Some uses are exempt |
| Online safety (Ofcom) | Whether the Online Safety Act 2023 applies. The unmodified code does not let users see each other's content, but this may change if you add sharing, comments, public profiles or search |
| Children and young people | Extra duties if under-18s are likely to use your copy, such as the Children's Code (Age Appropriate Design Code) and the "children's higher protection matters" in Article 25 of the UK GDPR |
| Data protection complaints | If you decide how personal data is used, you must make it easy for people to complain to you about it, and acknowledge a complaint within 30 days (section 164A of the Data Protection Act 2018) |
| Cookies and storage | Whether you need to tell users, or ask them, about browser storage or anything you add, under regulation 6 of and Schedule A1 to the Privacy and Electronic Communications Regulations 2003. These rules cover local storage as well as cookies |
| Accessibility | Any standards or equality laws that apply to you, such as the Equality Act 2010 in Great Britain and the separate equality laws in Northern Ireland |
| Consumer and advertising law | Your terms, and any claims you make about your service, for example under the Consumer Rights Act 2015 |
| Employment and recruitment law | If you use it to handle job applications |
| Business details | What your own website must show, such as company or trader details |
| Security | Testing, updates and fixing problems in your copy |
| Intellectual property | Your right to use any names, logos, fonts, images, code or templates you add, and any licence terms that come with them |

This list is a starting point. It is not complete and it is not legal advice. If you are unsure, ask a qualified professional.

## Customise it

- **Colours, fonts and spacing:** edit `styles.css`. The styles that start with `.paper` control the CV itself, and the `@media print` block controls the PDF.
- **Page size:** change `size:A4` in the `@page` rule.
- **Form wording, messages and length limits:** edit `index.html` and `cv.js`. The job and education fields and all status messages, including those about saving, are in `cv.js`.
- **Section order on the CV:** edit the `render` function in `cv.js`.
- **External fonts, scripts or images:** these are blocked on purpose. Allowing them means loosening the content security policy in `index.html`, which weakens the privacy protection described above.

If you share a changed copy, the licence requires changed files to carry a clear notice saying that you changed them.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | The page and the form |
| `cv.js` | All the behaviour |
| `styles.css` | Screen and print styles |
| `icon.svg` | The tab icon |
| `LICENSE` | The Apache License, Version 2.0 |
| `NOTICE` | The copyright and attribution notice |
| `SECURITY.md` | How to report a security problem |
| `CONTRIBUTING.md` | How to report bugs and suggest ideas |

## Backup file format

A backup is a JSON file. Loading one copies only the fields the app knows about, ignores anything else and refuses files over 200,000 bytes.

| Field | Type |
| --- | --- |
| `template` | `"clean"` or `"compact"` |
| `remember` | true or false (your current setting is kept when you load a file) |
| `name`, `headline`, `email`, `phone`, `location`, `links`, `profile`, `skills`, `extraTitle`, `extraText` | text |
| `experience` | list of `role`, `org`, `start`, `end`, `details` |
| `education` | list of `course`, `school`, `start`, `end`, `details` |

## Troubleshooting

- **The PDF has a date, web address or page number on it.** Your browser adds those. Turn off "Headers and footers" in the print window.
- **The CV runs onto an extra page.** Try the Compact layout or shorten some entries.
- **My CV has gone.** Your browser may have deleted the saved copy, or another tab may have cleared it. If "Remember on this device" was off and you have no backup file, the app cannot recover it. Reopening the tab may bring some of it back, depending on your browser.
- **"This browser is blocking storage".** Private browsing or browser settings can cause this. The app still works, but your latest changes are not being remembered, so use "Download backup" to keep your CV.
- **"That file is not a Student CV Maker backup".** Choose the `.json` file from "Download backup", not the text file or PDF.

## Known limits

- The app does not check spelling, facts or how suitable your CV is.
- Using it does not promise an interview, a job or a place on a course, and nothing here is careers or legal advice.
- It has not been independently tested for security or accessibility.
- Print results vary between browsers.
- The content security policy depends on the browser supporting it.
- The interface is in English only.

## Contributing and security

- **Contributing:** read [CONTRIBUTING.md](CONTRIBUTING.md) first.
- **Security problems:** do not post them publicly. Follow [SECURITY.md](SECURITY.md).

## Company details

Freddie Sparrow Limited is registered in England and Wales, company number 17472933. Registered office: 6 St. Peters Street, Censeo House, St. Albans, England, AL1 3LF. Email: hello@freddiesparrow.co.uk.
