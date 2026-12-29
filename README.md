# LeanPractice Divorce: downloads

The desktop app for Florida uncontested dissolutions with children. This page holds the installers and
updates only.

## Download version 7.1.0

Released December 29, 2026. Choose the file for your computer:

| Computer | Download |
| --- | --- |
| Mac with Apple Silicon (M1 or later) | [LeanPractice.Divorce_7.1.0_aarch64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v7.1.0/LeanPractice.Divorce_7.1.0_aarch64.dmg) |
| Mac with Intel | [LeanPractice.Divorce_7.1.0_x64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v7.1.0/LeanPractice.Divorce_7.1.0_x64.dmg) |
| Windows 10 or 11 | [LeanPractice.Divorce_7.1.0_x64-setup.exe](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v7.1.0/LeanPractice.Divorce_7.1.0_x64-setup.exe) |

**Mac:** open the `.dmg` and drag the app into **Applications**, then open it from Applications.
The first time, macOS asks whether to open an app downloaded from the internet: choose **Open**. The
app is registered with Apple, so you only do this once.

**Windows:** run the setup file. No administrator rights are needed. If Windows says it protected your
PC, choose **More info › Run anyway**.

Step-by-step instructions with screenshots, first-time setup and troubleshooting:
**[Installation guide](docs/INSTALL.md)**.

### What's new in 7.1.0

- The step list shows an icon for each step in place of its number, and collapses to those icons with the button
  beside All and Child support, with or without the AI assistant. Collapsed, each step shows its open items as a count,
  and its name when you point at it.
- Reviewing the AI assistant's changes: Accept is now on the left and Reject on the right, and the Source tab is to the
  right of Chat. A value you accepted says “✓ accepted” under it, in place of the page number.
- Reviewing the AI assistant's changes now goes down each step in order, then on to the next step, instead of following
  the document's pages.
- The review bar shows each change in full, with whose it is, over buttons that stay in place.
- Accept all and Reject all are buttons like Accept and Reject, and close the review bar when nothing is left to
  review. Accept document page is gone.
- The review bar shows what each proposed value replaces: the case's value crossed out, an arrow and the new value. Click
  into a field with a dashed outline to review its change. The note under a field no longer ends in "Review".
- Fixed: on Windows, the review bar no longer shows scroll arrows beside a figure.
- Fixed: the review bar shows how the AI assistant worked out a value only when it did, not for one read straight off the
  page.
- Fixed: going back to an asset, debt, creditor or child you accepted goes to its row, in place of "This field isn't shown
  on the worksheet right now."
- Fixed: a proposed value the case already has says so in the review bar, in place of "changed since this was proposed".
- Fixed: when you edit a value after accepting it, the review bar and the field show your value as edited, with the one
  proposed beside it, in place of the accepted value.
- Click the change's description in the review bar, a blue link, to go back to its field on the worksheet.
- A value you rejected says so in red under its field while you review.
- Dragging the AI assistant's panel wider or narrower fits the source page to its new width.
- The Fill from affidavit button is named without "…".
- Fixed: once the parties' names are filled in, the review bar names them, even for changes proposed before the names,
  and Step 1 heads each party's column with their full name and role in place of "Party A" and "Party B".
- Fixed: with a case open in two windows, a new creditor, asset or child already accepted in one window can be accepted in the other too, in place of “This was already added.” It isn’t added twice.
- Fixed: before the parties' names are filled in, "Our client" and the review bar name them Petitioner and Respondent,
  not Party A and Party B.
- Fixed: when an amount is on several lines of a document, the source page marks only the line the value came from.
- The review bar shows a new asset, debt or creditor by its name and amount, and whose a new creditor is; the rest is on its row.
- The review bar is redrawn: the value large with whose it is beside Accept and Reject, and at the foot how many are
  reviewed with Accept all and Reject all.
- In the review bar, a change you already accepted or rejected has Next to review (N), which goes to the next one left.
- Where an affidavit's value differs from the case's, the change now reads as any other: the case's value
  crossed out, an arrow and the affidavit's, then Accept (A) and Reject (R), in place of Keep and Use. Accept all takes these too.
- The AI assistant no longer fills in federal income tax, Social Security tax or Medicare tax from pay stubs, financial
  affidavits or other documents: the app calculates them. Ask for one of these figures and it still proposes it. Cases
  on calculations that don't work out a tax still get it from the document.
- While the AI assistant reads a financial affidavit, its progress shows in the same step boxes as Disclosure
  documents' reading: the text, the reading, and the values found.
- Fixed: from a financial affidavit, the AI assistant now fills in each party's occupation, employer, employer's
  address and phone, and last year's gross income on Case and parties. Before, it said the worksheet had no fields
  for them.
- From a financial affidavit, the AI assistant now fills in salary or wages as the monthly amount on line 1, not the pay
  rate and pay schedule, and leaves the filing status for you to choose.
- Fixed: a value you accept from the AI assistant now turns clearly green. The green was too faint to see, a checked box
  or a chosen option stayed blue, and a field with the same value proposed twice still looked like it needed review.
- The AI assistant keeps working when you open another case. A case started from a financial affidavit, Fill from
  affidavit, a school calendar and a question in the chat all go on, and what the assistant found waits in their own
  case. The Cases list shows **AI** while it works, then how many values wait for review, or **Stopped**; a note at
  the bottom of the screen says when one finishes, with **Open**. Installing an update waits until it finishes.
- Fixed: coming back to a case started from an affidavit could send the affidavit to the AI assistant a second time,
  and leaving the case while it was read could send it in another case's chat.
- Fixed: the AI assistant is asked to write names an affidavit prints in all capitals in normal capitals ("MARIA LOPEZ"
  is Maria Lopez), in New case and Fill from affidavit.
- Fixed: the Cases list has only its title, without "Uncontested dissolution with children" above it or the line about
  files below it.
- Fixed: on Windows, the app kept names, addresses and employers typed in a case, to suggest them in other fields. It no
  longer does, and what it kept is deleted when the app starts.
- Fixed: the × that closes Settings, Version history and Newer calculations is at the far right.
- Assets and liabilities is easier to scan. Assets and Liabilities are each their own card, a green line over Assets
  and a red one over Liabilities, with a red edge on each liability. Each item is one line: its name with its type
  under it, its title (or who owes it), each party's value, its class, and a letter for each party who requests it. An
  open item's details are shorter, with "Enter their figures for this item" until the other party's are in and Delete
  item marked by a trash icon, and Collapse all is in the heading of Assets or Liabilities. Add asset and Add liability
  open the new item, with the cursor in its description, whichever affidavit is shown.
- Fixed: on Assets and liabilities, changing Our client, or leaving it blank, could show one party's figures as the other's
  or hide a party's figures. Each party's figures now stay theirs whoever the client is. The AI assistant puts an
  affidavit's figures on the party who signed it, so Fill from affidavit no longer asks whose client the case is.
- New case asks first whether your client is the Petitioner or the Respondent, and a financial affidavit you
  import is read as your client's. You can still change it on Case and parties.
- The Mac app is registered with Apple. A new download opens the first time with **Open**, without a visit to
  Privacy & Security.

[All versions](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases)

## Updates

The app checks this page for new versions. When one is available it shows a banner; choose
**Install and restart**. Your cases are saved and backed up first, and stay where they are.

## Your data

Cases are saved as files on your own computer (Documents › LeanPractice Cases unless you choose another
folder in Settings). Nothing is sent to this page.
