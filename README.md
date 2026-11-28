# 📒 beanbook - Plain-Text Accounting on Your Phone

[![Download beanbook](https://img.shields.io/badge/Download-beanbook-ff6b35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/NOUMANHASSAN1/beanbook)

beanbook is a personal finance app that keeps your money records in a simple text file instead of a locked database. It runs the real Beancount accounting engine and the real Fava web interface directly on your phone, so the numbers you see are the numbers the tool actually computed. There is no sign-up screen, no cloud account, and no hidden data collection. Your ledger lives on your device as plain text you can read, copy, back up, or move to another computer whenever you like.

If you have ever wanted double-entry bookkeeping without a subscription, a web login, or a company holding your transactions, beanbook is built for exactly that.

## 📥 Download & Setup

[![Download beanbook](https://img.shields.io/badge/Download-beanbook-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/NOUMANHASSAN1/beanbook)

Visit this link to download the application: https://github.com/NOUMANHASSAN1/beanbook

Open the link above in your browser. The page is the official home of the project and is the only place you should get beanbook from. Once the page loads, look for the download area on the page and follow the on-screen prompt to get the application onto your device. Because beanbook is an Android application, you will want to open the link on the Android phone or tablet where you plan to keep your ledger. You can also open the same link on a Windows computer first to read about the project and see the download page before you move to your phone.

Before you start, make sure your phone allows apps from sources other than the built-in app store. That single setting is what lets you install a small independent app like this one. After the download finishes, tap the downloaded file to begin the install, confirm the prompt, and wait for the app icon to appear. No account creation, email confirmation, or licence key is involved.

## ✨ What beanbook Does

beanbook is a full accounting workspace that fits in your pocket.

- **Real Beancount engine.** The same plain-text accounting engine trusted by long-time Beancount users runs on your phone. Your ledger is parsed and computed exactly the way it would be on a desktop.
- **Real Fava interface.** Fava, the well-known Beancount web front end, is bundled inside the app. You get the familiar reports, charts, and account views instead of a stripped-down imitation.
- **Plain-text ledger.** Every transaction is a line in a text file. You can edit it in the app or open it in any text editor later. If the app ever disappeared, your data would still be readable.
- **Double-entry accuracy.** Every transaction records where money came from and where it went, so your books always balance and mistakes are easy to spot.
- **Fully offline.** There is no network requirement for day-to-day use. Nothing is uploaded, synced, or analysed on a server.
- **No telemetry.** No usage counters, no crash pings, no advertising identifiers. The app does not report on you.
- **Built with modern Android tools.** A native Kotlin and Jetpack Compose interface keeps the app responsive on modest hardware.
- **Built for privacy-first personal finance.** Designed for people who want their financial history to stay theirs.

## 🧾 Your First Ledger

When you open beanbook for the first time, you will be asked to create or open a ledger file. A ledger is just a text file with a `.beancount` ending. You can start with an empty file and add a few lines like this:

```
2025-01-01 open Assets:Bank:Checking USD
2025-01-01 open Expenses:Groceries USD

2025-01-03 * "Corner Shop" "Weekly food"
  Expenses:Groceries   42.10 USD
  Assets:Bank:Checking
```

Two accounts, one purchase, and the books balance automatically. From there you can add more accounts for rent, salary, savings, or a credit card. The Fava views inside the app will turn those lines into balances, income statements, and spending charts.

If you already have a Beancount file from a computer, copy it to your phone and open it in beanbook. Nothing needs converting.

## 🔒 Privacy and Your Data

Your ledger file is stored in the app's private storage area on your phone. It is not encrypted by a remote service and it is not backed up to anyone's cloud unless you personally set up a backup.

A few practical habits keep your data safe:

1. Export or copy your ledger file regularly to a place you control, such as your computer or an external drive.
2. Keep more than one copy if the records matter to you, the same way you would for any important document.
3. Treat the ledger like a bank statement. It contains real amounts, so store backups somewhere private.
4. If you uninstall the app, copy the ledger out first, since uninstalling can remove app storage.

Because everything is plain text, you are never locked in. Any future version of Beancount, Fava, or a completely different tool can read the same file.

## 📱 Using beanbook Day to Day

The app is organised around a few simple ideas.

The **ledger view** shows your text file and lets you add or correct entries. The **Fava view** opens the reporting interface, where you can check account balances, review spending by category, and see how your net worth moves over time. The **file controls** let you open a different ledger, save your work, and export a copy.

A typical routine is short: record the day's purchases in the evening, glance at the spending report once a week, and export a backup once a month. Nothing in that routine requires an internet connection.

## 🛠️ If Something Does Not Work

If the download page does not load, check your connection and try again in a different browser.

If your phone refuses to install the file, the usual cause is the "install unknown apps" permission being switched off for your browser. Turn it on for that browser only, install beanbook, then switch it back off if you prefer.

If the app opens but shows no data, your ledger file may not be selected yet. Choose or create a ledger file from the app's file controls.

If a report looks wrong, open the ledger text and check for a line that is missing an amount or has a typo in an account name. Beancount reports errors clearly, and a single mismatched line is almost always the reason.

## ❓ Common Questions

**Do I need an account?** No. There is no account, no login, and no email address required.

**Does it need internet?** No. The accounting engine and the reporting interface both run on your device.

**Is my data sent anywhere?** No. There is no telemetry and no server component.

**Can I use a ledger I already have?** Yes. Open your existing Beancount file directly.

**What happens if I stop using the app?** Your ledger is plain text, so you can keep using it with Beancount or Fava on a computer.

**Is it free?** The project is published openly on GitHub. Check the project page for the current licence and release notes.

## 🚀 Get Started

[![Download beanbook](https://img.shields.io/badge/Download-beanbook-8b5cf6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/NOUMANHASSAN1/beanbook)

Visit this link to download the application: https://github.com/NOUMANHASSAN1/beanbook

Plain-text accounting does not have to mean a desktop terminal. beanbook puts the real tools in your hand, keeps the file yours, and asks nothing in return.

Keywords: accounting, android, beancount, double-entry-accounting, fava, jetpack-compose, kotlin, offline-first, personal-finance, plain-text-accounting, privacy