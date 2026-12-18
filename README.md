# LeanPractice Divorce: downloads

The desktop app for Florida uncontested dissolutions with children. This page holds the installers and
updates only.

## Download version 6.2.0

Released December 18, 2026. Choose the file for your computer:

| Computer | Download |
| --- | --- |
| Mac with Apple Silicon (M1 or later) | [LeanPractice.Divorce_6.2.0_aarch64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v6.2.0/LeanPractice.Divorce_6.2.0_aarch64.dmg) |
| Mac with Intel | [LeanPractice.Divorce_6.2.0_x64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v6.2.0/LeanPractice.Divorce_6.2.0_x64.dmg) |
| Windows 10 or 11 | [LeanPractice.Divorce_6.2.0_x64-setup.exe](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v6.2.0/LeanPractice.Divorce_6.2.0_x64-setup.exe) |

**Mac:** open the `.dmg` and drag the app into **Applications**, then open it from Applications.
The first time, macOS says it can't verify the app. Close that message, open **System Settings ›
Privacy & Security**, scroll down and choose **Open Anyway** next to "LeanPractice Divorce",
then enter your Mac password. You only do this once.

**Windows:** run the setup file. No administrator rights are needed. If Windows says it protected your
PC, choose **More info › Run anyway**.

Step-by-step instructions with screenshots, first-time setup and troubleshooting:
**[Installation guide](docs/INSTALL.md)**.

### What's new in 6.2.0

- Fixed: a case whose linked folder holds hundreds of scanned files could turn the window white a few seconds after
  the app opened, again on every start, while the AI assistant began reading the scans. The app now prepares a scanned
  page's picture only when it is about to send it, so a large folder reads without running out of memory.
- Disclosure documents: a new Accounts tab lists every account in the client's documents the way Assets and
  liabilities lists items: Assets, Liabilities and Gross monthly income, each with whose it is, its type, and its value
  or balance with the date it's from. Income is a monthly figure, as on Income and expenses, from the newest pay stub,
  else the newest W-2, else a 1099's amount, and says where it is from; each document under it says "a pay", "a year"
  or "once". Copies of a document that disagree say "figures differ". Click an account to see its
  statements and pay stubs newest first, one row per month however the client's files bundled them, with the months
  missing and the valuation date marked. Any row opens its pages, and the page
  viewer then steps through the account's statements in date order with Previous statement and Next statement,
  offers Other copy when a month is in more than one file, and Back to the account returns to the list. Whose, set
  under an open account, sets every document of that account, so the Files tab shows the same.
  With beta features on, an account's name on the Disclosure checklist opens it on the Accounts tab.
- Fixed: in Disclosure documents' page viewer, a file of several documents opened at a later page (a W-2 inside a tax
  return) showed the first document's details beside it. It now shows the document on the page you're looking at.
- Child support: a new case adds the children's noncovered medical, dental and prescription costs to the worksheet,
  from line 51 of each financial affidavit, as Form 12.902(e) does. When the parents agree to split them by percentage
  instead, tick "Split by %" under line 14c; its ? explains what that means. The MSA term sheet gives the worksheet's
  figures for these costs, or the split when "Split by %" is ticked. Saved cases keep the choice and the term sheet
  they were saved with.
- Two saves of the same case, from two windows or from two computers sharing a cases folder (in OneDrive, say), now
  merge field by field instead of stopping with "changed somewhere else". When both changed the same field, the later
  save's value stays, and History marks that version "Replaced 1 value" and shows the value it replaced, which stays in
  the version before. History also shows each version under the name of whoever saved it, from Settings.
- Assets and liabilities: an item's Type is now a finer type under its group, such as Bank or credit union account
  or Cash on hand under Bank or cash, and Jewelry or Tools under Personal property. The list shows the groups as
  headings. A group with one type, such as Retirement, gets its type by itself. An item saved before whose group has
  several types shows "…, not sorted" until you choose its type. Nothing is calculated differently. The AI assistant
  may propose a type, and History shows each change of type. The line under each item names its type.
- Each party's financial affidavit, Form 12.902(c), lists every asset and liability in the form's own Section III
  tables, each under the form's line for its type, in place of an attached Exhibit A. The affidavit is now set from
  the form's words in 12-point type, without the form's instructions, and can be saved as a PDF or a Word file. An
  item whose type isn't chosen yet is listed under its group's line, and the affidavit's checks link to its Type.
- The footer of the app's own forms, Form 12.902(c) and Form 12.932, is smaller and grey, and says which LeanPractice
  version made the document and on what day.
- Mandatory disclosure reads the type: Cash on hand expects no bank statements, and a Cryptocurrency item is counted
  under virtual currency (item j), not brokerage statements (item h). The intake list asks for virtual currency
  statements only when the client has a Cryptocurrency item, or an investment whose type isn't chosen.
- Exchanges & transportation: set where and when exchanges happen when there is school (at school, at the parents' homes
  or at another place) separately from when there is no school. The term sheet writes both when they differ. Your saved
  answers are kept, and their term sheets read the same.
- Exchanges & transportation no longer asks who pays transportation costs. The term sheet no
  longer prints that line, in cases already answered too: if the parents agreed to one, add it under Custom provision.
- Transportation now says "Parent beginning time-sharing picks up" and "Parent ending time-sharing drops off", as Form
  12.995(a) does, in place of receiving and delivering parent. The term sheet prints the new words in every case.
- Parenting plan, with beta features on: choose whose address is the school designation, beside Majority residence, and
  type the school calendar the plan follows at the top of Holidays & breaks. Both print on the MSA term sheet. The
  School calendar & schedule changes add-on no longer asks whose calendar to follow; a case that answered it there keeps
  its answer. If a case shows a school designation already, check it: an older version chose the Petitioner by itself.
- Holidays & breaks: "Upload school calendar" is now "Upload school calendar to fill in dates", a button right above the dates.
  It shows when the AI assistant is reading a calendar, then the name of the one you uploaded.
- Holidays & breaks: a break's dates from the AI assistant are one change to accept, with the overnights they give. Its
  first and last night used to be two.
- If several computers share your cases folder, update all of them: a case opened in this version opens read-only in
  an older version until that computer is updated too.

- Parenting plan: the step now shows the overnights alone: the regular time-sharing schedule, and holidays and breaks.
  Decision-making, Exchanges & transportation, Communication, Child care, the add-ons and the Parent education course
  are beta features now. While beta features are off, they are not shown, the open items don't ask for them, the AI
  assistant doesn't fill them, and the MSA term sheet doesn't print them, including parental responsibility and what
  you entered before. Nothing you entered is deleted: turn on Show beta features in Settings and it is all there, on
  the step and on the term sheet.
- Fixed: a scanned financial affidavit, or any scanned file attached to the AI assistant, is now read in full. Before,
  only its first 3 pages were read, with no word about the rest. Its scanned pages are read once you send your message,
  and the assistant's answer, and Fill from affidavit's progress card, count them as they are read. You can type and
  send while a file opens, remove a file at any time, and Stop the reading. Closing the chat while it reads keeps your
  message: opened again, the chat shows Stop.
- Files you attach to the AI assistant are now kept with the case on this computer. A later question, or the case
  opened again, still reaches them: the assistant reads their pages again, and its sources open the file's page. Clear
  removes them with the conversation. They don't show in Case documents. Backups keep the text read from them, not the
  files themselves.

[All versions](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases)

## Updates

The app checks this page for new versions. When one is available it shows a banner; choose
**Install and restart**. Your cases are saved and backed up first, and stay where they are.

## Your data

Cases are saved as files on your own computer (Documents › LeanPractice Cases unless you choose another
folder in Settings). Nothing is sent to this page.
