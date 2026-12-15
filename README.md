# LeanPractice Divorce: downloads

The desktop app for Florida uncontested dissolutions with children. This page holds the installers and
updates only.

## Download version 6.1.0

Released December 15, 2026. Choose the file for your computer:

| Computer | Download |
| --- | --- |
| Mac with Apple Silicon (M1 or later) | [LeanPractice.Divorce_6.1.0_aarch64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v6.1.0/LeanPractice.Divorce_6.1.0_aarch64.dmg) |
| Mac with Intel | [LeanPractice.Divorce_6.1.0_x64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v6.1.0/LeanPractice.Divorce_6.1.0_x64.dmg) |
| Windows 10 or 11 | [LeanPractice.Divorce_6.1.0_x64-setup.exe](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v6.1.0/LeanPractice.Divorce_6.1.0_x64-setup.exe) |

**Mac:** open the `.dmg` and drag the app into **Applications**, then open it from Applications.
The first time, macOS says it can't verify the app. Close that message, open **System Settings ›
Privacy & Security**, scroll down and choose **Open Anyway** next to "LeanPractice Divorce",
then enter your Mac password. You only do this once.

**Windows:** run the setup file. No administrator rights are needed. If Windows says it protected your
PC, choose **More info › Run anyway**.

Step-by-step instructions with screenshots, first-time setup and troubleshooting:
**[Installation guide](docs/INSTALL.md)**.

### What's new in 6.1.0

- Fill from affidavit: a value that differs from the case has two buttons under its field, "Keep $485.33" and "Use
  Camila’s $189.00", in place of the two values that did nothing when clicked. Once you choose, the field shows what it
  holds with Undo beside it.
- The review bar's "Accept page 3" now says "Accept document page 3": it accepts the values read from that page of the
  document, not everything on the screen you're looking at.
- Fill from affidavit: when the other party's affidavit doesn't list an item, the question is right under the item's "On
  … affidavit" box, "Not on Camila’s affidavit?", with "Keep it on" and "Take it off", in place of "Keep Yes" and "Use
  Camila’s No" at the bottom of the column.
- Parenting plan: the term sheet writes each parent's regular time as whole spans, from the pickup to the return:
  "every other Thursday, starting with Week 1’s, from after school … until Monday morning", with no exchange on a Friday
  that doesn't happen. Only a span that starts on a Friday or a Saturday is called a weekend, and the parent with more
  overnights has "at all other times". A case saved before keeps its wording until you change its regular schedule.
- Fixed: Disclosure documents' questions under Needs your attention were hard to follow. Each one now says what to
  check and why, in plain words: "Check the amount: $3,600.00. It was read from a line that shows a different amount."
  Keep is now It's right, or It's printed this way when a document's own figures don't add up. Correcting the value
  in its field also answers the question.
- Fixed: the marks under a document's values were five words for two ideas. A value now shows "✓ checked" when it was
  checked, "check this" when there is a question about it, and nothing when it was read but couldn't be checked. A
  file's Status says "To check" in place of "To look at".
- Fixed: every vehicle whose VIN the AI assistant shortened was asked about, as if the VIN wasn't on its page. A folder
  read before this update keeps those questions until it is read again; It's right clears each one.
- Settings has a new section, Beta features, with one box: Show beta features. Beta features are parts of the app
  still being built: they may change before they are finished, and turning the box off hides them without changing your
  cases. The Disclosure checklist and the Worksheet check are beta features now, with Form 12.932 and the requests for
  documents that are filled from the checklist. To keep using them, turn on Show beta features in Settings: while it is
  off, their tabs in Disclosure documents and their rows in Forms and letters are not shown.
- Income and expenses: enter an amount as the client is paid or billed. Each amount box has a frequency: a month,
  twice a month, every two weeks, every week or a year. Pick it and type the client's figure, such as $2,400.00 every
  two weeks or $6,000.00 a year in property taxes, and the line holds the month ($5,200.00 or $500.00), converted as
  Form 12.902(c)'s instructions say. The month shows under the box; click it to see how it was worked out. Totals,
  child support, alimony and the court forms use the month, as before. The pay stub helper keeps each line at the
  stub's period, the AI assistant can propose a figure at the period a document gives, and History shows the figure
  with its frequency.
- Parenting plan: Decision-making explains each Parental responsibility choice under it, in Form 12.995(a)'s terms,
  for your case's children and parents. The explanation isn't saved or printed: the term sheet shows what you chose and
  what you typed, as before.
- A document's page can be zoomed, up to 400%, with − and + above it or a pinch on the trackpad: in Disclosure documents
  and beside the worksheet while you review the AI assistant's changes. Zoomed in, the page opens on the words it
  marks.
- The AI assistant’s panel reads as a chat: drag its left edge to any width (from 560px the steps show as numbers),
  a one-line header with New chat and Close, and one box to type in with Attach and Send. Each answer’s proposed
  changes are one short card, a line per page they came from, with Review changes.
- Every proposed change is decided in one place, the review bar at the bottom of the worksheet: Accept or Reject
  (A, R), Accept page, Accept all, which leaves the numbers where the parties differ for you to choose, and Reject
  all. While you review, the assistant's Source tab shows the page each change came from, marked; the Chat tab
  beside it has the conversation. The fields you have
  decided say so (“✓ p.2”, “rejected 22.50”) until the bar closes. ← and → go back to a change you decided, with
  Undo. Typing your own number in a field decides its change too.
- New case from a financial affidavit: review its values on the worksheet, one by one, a page at a time, or all at
  once. The line under New case says how many values it found, with Review.
- Reading an affidavit, by New case or Fill from affidavit…, starts the review by itself when its first values are
  ready: the review bar opens on the first value, with its page beside it. While you review, the note above the step
  keeps only what to check, and it closes by itself once you have decided every value.
- Fill from affidavit…: nothing goes into the case until you review it, as with a new case, blanks included. To fill
  from a second affidavit, first review the values from the last one, so the two are compared.
- Fixed: the AI assistant answered questions that had nothing to do with the case, such as programming questions. It
  now keeps to the case, the worksheet, its documents and forms, and Florida family law, and says in one sentence when
  a question is outside that.

- Parenting plan: "Add to plan" adds the optional sections of Form 12.995(a), in the form's words: Activities & costs
  (who registers, who drives, how costs and uniforms are split), School calendar & schedule changes (whose school
  calendar, notice for a change, and the parent asking for a change pays what it adds), and Travel (in the U.S. and
  abroad, with the days of notice and itinerary, and security for the children's return). Anything else goes in a Custom
  provision, a title and your own wording, as many as the plan needs. Only what you add shows, counts in the progress
  and prints in the term sheet; Remove from plan takes one out, and Undo brings it back. Cases with travel terms keep
  them under Travel, printed as before.
- Taxes: two tabs. Inputs holds everything you type or choose on one card, with each spouse's figures side by side:
  who claims each child, each spouse's return (filing status, a new spouse, the 401(k), how each health premium is
  paid, the deductions) and what the agreement says. Deduction rows nobody uses fold into one line until someone
  itemizes; cash gifts to charity and car loan interest always show, since they are deducted without itemizing
  too.
  Tax worksheet holds who claims each child year by year and the worksheet itself, now read-only: every
  figure is for the year, with its month and a link to its box on Income and expenses under it, so each column adds up
  to its total, and each figure typed on Inputs links back to its box there. Explanations sit behind the ? beside each
  heading. A taxable income from a return turns its cell amber and is named above the table and on the tab, and the
  estimated tax has an Override link to the income tax line. The Equalize on switch is now only on Equitable
  distribution; Taxes links to it. The AI assistant's proposals for tax fields say which tab they are on.
- Taxes: the help behind each ? and the tax warnings explain in plain words, without citing statutes or regulations.
- New case: after you choose a financial affidavit to import, the window shows the file's name and asks whether to
  start the case with it. The case opens only when you click "Start case"; "Change file" picks a different one.
- Parenting plan: Child care is now a part of its own, following Form 12.995(a) Section XII. Choose whether each parent
  may select child care providers, both parents must agree on them, or another arrangement, and tick the right of first
  refusal with its number of hours. Say how child care costs are shared; the part shows the child care child support
  already counts, with a link to change it where it is entered. The term sheet prints the choices in the form's words.
- Parenting plan: Communication asks what Form 12.995(a) Section XI does: how the parents communicate, how and when
  the children reach the other parent, and who pays the costs of calls. The term sheet writes your choices out in
  sentences, shown at the end of the part, in place of the text box. A case with communication wording typed earlier
  keeps printing it until you make a choice.
- Parenting plan: the plan type is a dropdown beside the progress, in one row under the title that stays put when you open a part.
- Parenting plan: each parent's overnights are at the top of the step and stay in view as you scroll, with the count
  year beside them. "Enter the overnights" types them from a plan set elsewhere, and "Use the schedule" counts them
  again; once entered, the arrows move a whole night and a half night can be typed. The case summary's Overnights card
  is left off this step, and Holidays & breaks' own overnights banner is gone. The year at a glance is now last in
  Holidays & breaks, and runs of three weekends are listed only under their checkbox there.

- AI assistant: when you accept several changes at once (Accept page, Accept all) and two of them set the same field,
  both are left for you to choose between, rather than the later one replacing the earlier unseen.
- Fixed: in the Child support view, Income and expenses still showed the chip for how the children's health
  premium is paid under line 50. It is set on Taxes, beside the premium, as in All.
- Export for support can include the disclosure documents: with "Include disclosure documents" ticked (it is, when a
  folder was read), the report is a zip with what the AI assistant read from each document, its checks and accounts,
  your choices about them, and the text of every page, all with names, employers, addresses and numbers replaced. The
  PDFs themselves are never included. The dialog says whether Disclosure documents works out the same on the copy.
  Import a case file… opens the zip as a support copy, showing each page's text.
- Export for support now replaces each name word by word, so two people who share a surname still share one, and a
  name printed "DOE, JANE" or "J DOE" is replaced too. Banks and other institutions keep their names; employers are
  always replaced. An asset's note keeps its words, with names and numbers replaced.
- Please type your clients' full real names in the app from now on, not initials. To show us a problem, use Export
  for support (in the case's Export menu) and send us the file, rather than sharing your screen: the export replaces
  every name, address, employer and account number before it leaves your computer. The export finds names on every
  page from the names typed in the case: with only initials typed, a client's full name printed on a statement or tax
  return can reach the file. Full names also let Disclosure documents tell whose each document is.
- Case documents: the AI assistant knows more kinds of documents, so fewer are typed "Other". New types: 529, prepaid
  college or Coverdell statements; UTMA or UGMA custodial account statements; profit and loss statements, balance
  sheets and business ledgers; closing or settlement statements; gift letters, estate distributions, wills and trusts;
  and medical bills or collection notices. New kinds: pension or annuity and workers' compensation letters, 1099-Q, K, S
  and SA, digital wallet statements (PayPal, Venmo, Cash App) and annuity statements. A 529 or custodial account's
  statements count month by month on the Disclosure checklist (item h, or item g for a custodial bank account), and Form
  12.932 names each with the child's initials only. A custodial account is the child's property, so Worksheet check
  says so rather than asking you to add it to the worksheet. A closing statement or an inheritance document counts for
  item q, and a medical bill for item n. In a case with children, the intake list asks for any 529, prepaid college
  or custodial account for a child. Each case's documents are read again once, the first time it opens after the
  update.
- Fixed: a pension payment letter now backs the pension income line on Worksheet check.

[All versions](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases)

## Updates

The app checks this page for new versions. When one is available it shows a banner; choose
**Install and restart**. Your cases are saved and backed up first, and stay where they are.

## Your data

Cases are saved as files on your own computer (Documents › LeanPractice Cases unless you choose another
folder in Settings). Nothing is sent to this page.
