# LeanPractice Divorce: downloads

The desktop app for Florida uncontested dissolutions with children. This page holds the installers and
updates only.

## Download version 6.0.0

Released December 8, 2026. Choose the file for your computer:

| Computer | Download |
| --- | --- |
| Mac with Apple Silicon (M1 or later) | [LeanPractice.Divorce_6.0.0_aarch64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v6.0.0/LeanPractice.Divorce_6.0.0_aarch64.dmg) |
| Mac with Intel | [LeanPractice.Divorce_6.0.0_x64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v6.0.0/LeanPractice.Divorce_6.0.0_x64.dmg) |
| Windows 10 or 11 | [LeanPractice.Divorce_6.0.0_x64-setup.exe](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v6.0.0/LeanPractice.Divorce_6.0.0_x64-setup.exe) |

**Mac:** open the `.dmg` and drag the app into **Applications**, then open it from Applications.
The first time, macOS says it can't verify the app. Close that message, open **System Settings ›
Privacy & Security**, scroll down and choose **Open Anyway** next to "LeanPractice Divorce",
then enter your Mac password. You only do this once.

**Windows:** run the setup file. No administrator rights are needed. If Windows says it protected your
PC, choose **More info › Run anyway**.

Step-by-step instructions with screenshots, first-time setup and troubleshooting:
**[Installation guide](docs/INSTALL.md)**.

### What's new in 6.0.0

- Overnights only: when the overnights come from a parenting plan set elsewhere, choose "Overnights only" under
  "Overnights for child support" at the top of Regular time-sharing and type each parent's nights, half nights included
  (182.5). Child support and the tax estimate use them, the two-week schedule and Holidays & breaks step aside (kept,
  not cleared), and the term sheet prints the agreed nights. "Schedule" counts from your schedule
  again.
- Parenting plan: the term sheet writes out each parent's regular time-sharing in words, from the two-week grid
  ("every Monday from after school, or 5:30 p.m. when there is no school, until Wednesday morning…"). Exchanges &
  transportation asks whether school-day exchanges happen at school or at another place, and for the exchange time,
  picked from a list, with a weekend exchange time when the schedule has an exchange on a Saturday or Sunday. Cases saved earlier keep their term sheet as it was until you set the times.
- Parenting plan: Exchanges & transportation asks everything Form 12.995(a) Section VIII does: one parent who drives
  every exchange or another arrangement, whether another responsible adult may do an exchange, exchanges at the
  parents' homes or a set place, how many minutes to wait for a late parent before going on with other plans (with an optional rule for a
  missed exchange), and who pays transportation costs. The term sheet prints each answer once you give it.
- Overnights in the case summary: each parent's nights and share, with the count year and counting method, are in the
  summary beside every step. The year at a glance is now at the top of the Parenting plan's Holidays & breaks part,
  where you can see each holiday and break land, with each weekend's Friday and Saturday nights marked, and you
  choose the count year and counting method there. Other
  agreed changes is at the end of that part, with the schedule. The time-sharing part no longer repeats them.
- Case documents: the AI assistant now reads every page of every document, not just the first pages. It divides a
  file that holds several documents (a year of statements, a return with its W-2s behind it) into each one, and reads
  each document's type and details, the names printed on it, and every account number with what it is (the account
  itself, the account a payment is drawn from, or one only mentioned). It reads several files at once, slowing down
  when the AI service asks. Reading a folder needs the AI assistant connected; your choices are kept. While it reads,
  the line at the top of Case documents shows each step: the text of the pages, the documents in each file, reading
  them and checking them, with Stop.
- Case documents: each value read shows how sure it is: "✓ checked" when a check passed on it, or "read", "unsure",
  "finding" or "the readings differ". A document the AI assistant couldn't give a type is listed as Other with its own
  label, which you can change.
- Case documents: under a document's type and details, "Accounts on this document" lists each income, asset and debt
  it shows, with its institution, the last 4 digits of its number, whose it is, its figures and the words on the page
  each was read from (click them to see the page with the words marked). You can edit, remove or add an account; your
  changes stay when the document is read again. An account a payment is drawn from, or one only mentioned, is shown
  under the details, never as an account of its own.
- Case documents: an employer's benefits enrollment or confirmation statement is a document type of its own. A
  document from a party's employer, its retirement plan or its group insurance that prints no party's name (a summary
  plan description) is that party's when their pay stubs, their W-2s or Step 2 name the same employer. A spouse or child
  listed only as covered by a plan no longer makes the document joint.
- Case documents: a transaction history (an account's transactions for dates you or your client chose, rather than a
  statement for its period) counts as the account's transactions download, not as a statement, so it is no longer
  flagged as a second statement for the same days. Where two statements do cover the same days and one prints no
  closing balance, it says so.
- Case documents: Needs your attention asks only what the AI assistant couldn't settle when it read the documents,
  grouped by account: whose an account or document is (asked once for an account, not for each statement), a value
  that failed a reading check, values two readings disagree on, documents of no type to look at, and values read with
  a low score. Each has one button, Open, which opens the document where the question is answered; Previous and Next
  question there step through the list without going back to it.
- Case documents: what the documents say is under File discrepancies, at the bottom of the Disclosure checklist tab,
  for the party shown: months of statements missing, documents that disagree with each other, and a statement or pay
  stub whose own figures don't add up. Where months are missing, "Closed on…" or "Opened on…" saves when the account
  closed or opened, and no statements are asked for after or before it.
- Case documents: on a credit report, each debt shows whose it is (individual or joint, or the party only an
  authorized user, which isn't the party's debt) and whether it is open or closed, with the date it closed when
  printed. Statements of a closed card are asked for only up to the date it closed, and none when the report gives no
  date and the folder has none of its statements.
- Disclosure checklist: each account shows the months its statements cover, as provided, partly provided or missing,
  and a card renumbered is one account with its new number beside it. A document of no type whose accounts belong to
  an item (a payroll register for the pay stubs) is listed as "found, needs review", never counted as provided. Item d
  (income not on pay stubs) applies when no pay stubs are in the folder.
- Case and parties: "Other names on documents" under each party's full legal name, for a maiden name or nickname, one
  per line. A statement printed under one of them is matched to that party; changing them sends nothing and loses no
  reading.
- A folder of documents linked before this update is read again only after you agree, asked once: Case documents
  shows how many files and pages, and about how long it takes. Until then, each file shows the type
  and details the AI assistant gave it before (a file it never typed shows none), and nothing is asked about them; with
  Not now, a line at the top offers Read now.
- Without the AI assistant connected, Case documents lists the files and the assistant's search still finds words in
  them, with a banner to connect it in Settings; nothing is typed or read until then.
- The AI assistant can list the accounts across the case documents (each with its documents and the months its
  statements cover), and its list of documents gives each one's accounts.
- Income and expenses: the income tax line is simpler. Under each box, one line says it is Estimated, with Override
  to type a figure of your own (it starts from the withholding on the pay stub), or Overridden, with Use the estimate.
  Click Estimated or Overridden to see how the estimate is worked out, and the child support the other choice gives.
  Taxes always shows the estimate, and says when a line overrides it, with Edit → to the line. The boxes in each row
  of Income and expenses now line up.
- Undo and redo for the whole case. Cmd+Z (Ctrl+Z on Windows) undoes the last change, on any step: a typed figure, a
  choice, Override or Clear, a child or asset added or removed, accepted AI assistant changes. Cmd+Shift+Z (Ctrl+Y on
  Windows) redoes it. The app opens the step where the change was, highlights the field and says what it undid, with
  Redo. Undo and Redo buttons sit beside the case's name. Typing in a box until you leave it undoes as one step.
- A field no longer shows its Required or Check line until you click that item in the step's open items, so a new
  case isn't covered in warnings before anything is typed. The list at the foot of each step is unchanged.
- If you chose Keep current on newer calculations and change your mind, Move to version … under the step list opens
  the review again. Nothing in the case changes until you choose Apply to this case.
- New case can start from your client’s financial affidavit. Upload it, and the AI assistant reads it and proposes
  the caption, both names, your client, and the client’s income, deductions, expense lines, creditors, assets and
  debts. Review the changes and accept them one by one, or all at once. Or start a blank case.
- While the AI assistant fills a case from an affidavit, a card above the step shows what it is doing (reading the
  file, reading the affidavit, finding values, ready to review) and how long it has taken. When it's done, the card
  says how many values it found, with Review and Accept all; if it stops, Try again.
  The AI assistant’s chat opens once the values are ready to review; close it and it stays closed after the next
  one. The chat shows a short line in place of the request's full wording.
  The assistant sends the values section by section (the caption and names first), and on a new case you can review
  each batch while the rest are read.
- While the AI assistant works, its panel counts the changes it is proposing (“Proposing changes… 42 so far”) and the
  time since you asked, in place of a bare “Thinking…”. Reading a whole financial affidavit takes a few minutes.
- Fill from affidavit…, in the bar at the top beside AI assistant, has the AI assistant fill an open case from the other party’s
  affidavit. Blanks fill at once. Where the two affidavits disagree, such as the home’s value, the case keeps its
  number and shows both; choose whose to use.
  In the review bar, keeping your client’s number is the main button (K), and using the other party’s is beside it
  (U); A and R do nothing on these, so accepting changes with A never takes the other party’s figure.
  Filling from an affidavit again, or from the other party’s, doesn’t list a creditor, a child or an asset twice: the
  ones the case already has are compared, and a creditor’s payment that differs is named in the note. After a new case
  from your client’s affidavit, the case’s number in a difference is named as your client’s, not “In the case”.
- History is now in the ⋯ menu in the bar at the top, first in the list, to make room for Fill from affidavit….
- Open items take you to their field. Click a "Required" or "Check" line, anywhere on it, and its step opens with
  the field in view, highlighted and ready to type in, even inside a child's closed card. Each field an open item is
  about shows the item under it until it is settled, and a line you just settled stays on the step, struck through
  with "Done", until you leave it. In the case summary, click the counts under Open items for every step's items in
  one list. A step with nothing open no longer ends on an empty box.
- Taxes: "How is this calculated?" for the tax estimate, the credits, self-employment tax, the business income
  deduction and the after-tax equalizing payment is drawn as the other calculators are, one figure per row with a total
  under a rule: taxable income, then the tax less each credit, then the monthly figure.
- Alimony: "How is this calculated?" for the length of marriage, the longest durational term and nonmarital property is
  drawn the same way.
- Child support: "How is this calculated?" for the guideline amount, each line of the worksheet, the noncovered cost
  split and the income and deductions working is drawn the same way, with each parent in a column.
- Equitable distribution and Income and expenses: "How is this calculated?" for marital assets and debts, the tax on an
  asset sold or cashed out, the financial affidavit form, the pay stub and the year-to-date average is drawn the same way.
- The Parenting plan step opens on an overview of the plan in Form 12.995(a)'s order: Decision-making, Regular
  time-sharing schedule, Holidays & breaks, Exchanges & transportation, Communication and Child care, each with a
  one-line summary and what is left to decide, and a count of the parts complete. Click a part to open it; Next takes
  you to the one after it. Travel is an add-on below them. The plan type is Standard; Safety-focused and Relocation
  plans are coming. Child care and more add-ons are coming in later updates.
  The fields are the ones the step had, and your overnights and figures don't change.
- Parenting plan, Decision-making: with "Shared + ultimate decisions", the decision areas are a table with the final
  say for each (Joint or one parent). Add your own areas with "+ Add decision area", or with one click for travel abroad
  and passports, counseling and therapy, elective medical procedures, and driving and cars; an added area can be
  removed. Each area with a parent chosen prints in the term sheet.
- Parenting plan, Regular time-sharing schedule: a majority residence designation (Form 12.995(a), Section X). It
  shows the parent with more overnights as Calculated, or the parent you choose; a parent you choose prints in the term
  sheet. At an even split it asks you to choose.
- The Parenting plan step no longer asks for the school-boundary address, so a new case doesn't print a school
  designation on the term sheet or remind you of one. Write the address into the parenting plan, which must still
  designate it (§61.13(2)(b)3). A case saved with one keeps it on its term sheet.

- Taxes: how each health premium is paid (before tax, before tax with FICA withheld, after tax or self-employed) is
  now set on Taxes, with the chip beside the premium on the tax worksheet, in place of the chip under lines 23 and 50
  on Income and expenses and Override on Taxes. The tax worksheet shows the two premiums on rows of their own, as the
  financial affidavit does, above their total. A case with an override keeps it as its setting.

- The steps are grouped into Mandatory disclosure and Settlement. Case and parties stays first, above both. Case
  documents is now Disclosure documents, numbered 04 among the disclosure steps after Taxes, with Previous and Next
  buttons like every step; Parenting plan, Equitable distribution, Alimony, Child support and Agreement terms follow
  under Settlement, numbered 05 to 09, and Agreement terms is now Everything else. A case opens on the step it was on.
- Assets and liabilities have their own step under Mandatory disclosure, 04: the list as the financial affidavit's
  Section III swears it, each item with its value, class and documents, and Section III's totals. Equitable
  distribution, now 07, divides the same items: who gets each one, whether it is sold or cashed out, Who gets what and
  the equalizing payment. Items can be added and changed on either step: Edit at the end of an item's row (or, on Assets and
  liabilities, a click anywhere on it) opens its details, where Delete asks first. Debts are called liabilities on these steps and in History, as the affidavit calls them. Disclosure
  documents is now 05, and the settlement steps 06 to 10.
- Fill from affidavit with the other party's served affidavit puts its assets and liabilities in their own column on
  Assets and liabilities, never over your client's figures. An item only their affidavit lists is added once, and each
  item it leaves out is offered for you to mark as not on their affidavit. Income and expenses fill as before. If you haven't chosen your client yet, it asks first.
- Each asset and liability keeps both parties' figures with it. Deleting an item and undoing it brings back both
  parties' figures, and choosing a different client on Step 1 keeps each party's figures as theirs. While no client
  is chosen, Equitable distribution divides on the Petitioner's figures.
- Assets and liabilities show what each party's financial affidavit swears, side by side. Enter the other party's
  value, class and marital portion in an item's details, under their name, and their column appears beside your
  client's. Where the two disagree, or one affidavit leaves an item out, it shows in amber; Differ lists those items,
  and "Both", or either party's affidavit alone, shows the list as each swears it. Section III's totals show for each
  party, with what is left to settle. Equitable distribution's Sworn column shows both figures where they differ, and
  still divides on your client's. Each party's Exhibit A prints that party's own figures, and only the items their
  affidavit lists.
- Assets and liabilities show column A of each party's financial affidavit, Requested: the box beside an asset the
  party asks the judge to award them, or a debt they believe they should be responsible for. Both parties' boxes are on
  each row, the Petitioner's first, and in the item's details. Exhibit A prints them as you set them; who gets an item
  in Equitable distribution no longer changes them. A box you haven't set is ticked for the owner of a nonmarital item
  and clear otherwise. Your existing cases keep the boxes their Exhibit A printed, so nothing on a saved affidavit
  changes. The AI assistant may propose a box, and History shows each one you set.
- If several computers share your cases folder, update all of them: a case opened in this version opens read-only in
  an older version until that computer is updated too.
- A Child support view shows only the steps and fields child support needs, for paternity cases and support
  modifications. Switch between All and Child support at the top of the step list; each case keeps its view on this
  computer and opens on All until you switch it. The view lists Case and parties, Income and expenses, Taxes, Parenting
  plan and Child support, and on Forms and letters the child support guidelines worksheet. Case and parties shows the
  court details, each party's name, contacts, date of birth and counsel, and each child's name and date of birth;
  Income and expenses shows income, deductions, net income and the expense lines child support uses; Parenting plan
  shows the schedule and the holidays. No figure changes, and nothing is hidden for good: switch back to All at any
  time, and an open item or an AI assistant change for a field the view hides opens it in All.
- New calculations (version 2026.17): the FICA rows, Social Security and Medicare, are calculated: from the pay stub,
  or from wages and business income. Nothing needs pressing, and "Use these figures" goes. A figure you type, $0
  included, is kept as an override, with Clear to go back and the calculated figure shown beside it. The pay stub
  helper no longer fills the FICA rows, and Form 12.902(c) prints the figures used on lines 19 and 20.
- Saved cases show "Newer calculations are available" and keep their figures until someone reviews and applies them.
  A parent with wages or business income whose FICA rows were left blank then has FICA deducted, so net income, child
  support and alimony change; rows with a figure keep it. Review changes shows the FICA deducted before and after.
- New calculations (version 2026.17): itemized deductions and gifts to charity. On Taxes, the tax worksheet has
  Itemized deductions, a year: medical and dental expenses, state and local sales taxes, real estate taxes, mortgage
  interest, gifts to charity by cash or check, gifts other than cash, and other itemized deductions. Medical costs,
  real estate taxes and gifts by cash or check start from the financial affidavit's lines, a month × 12, unless you
  type a figure; the rest are typed. The estimate itemizes when that is larger than the standard deduction, with the
  limits the law sets (state and local taxes up to $40,400 for 2026, medical over 7.5% of income, gifts over 0.5%),
  and Override chooses either. A parent who takes the standard deduction now deducts gifts to charity by cash or check
  too, up to $1,000 ($2,000 on a joint return). Filing separately, when one spouse itemizes, the other must too.
  Saved cases keep their figures and show "Newer calculations are available" until you review and apply them; a case
  whose affidavit has charitable donations (line 92 or 98) then has a lower income tax estimate, and child support
  moves by cents to a few dollars.
- New calculations (version 2026.17): tips and overtime pay can be entered as their own kinds of the bonuses line on
  Income and expenses, and the pay stub helper fills them from the stub. The income tax estimate takes the 2025–2028
  deductions for them, and for interest on a loan for a new car, typed on Taxes: tips up to $25,000, a third of
  overtime pay (the half of time and a half) up to $12,500, or the qualified overtime you type, and car loan interest
  up to $10,000, each reduced at higher incomes. Gross income doesn't change, and a saved case changes only once tips,
  overtime or car loan interest is entered.
- Fixed: Income and expenses' health insurance deduction (affidavit line 23) now reads "Health insurance for the
  parent only (medical, dental, vision)", as the financial affidavit does. The parent's own dental and vision premiums
  belong there, where they are deducted; on the expense lines for dental and vision insurance (73 and 74) they don't
  lower net income.

[All versions](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases)

## Updates

The app checks this page for new versions. When one is available it shows a banner; choose
**Install and restart**. Your cases are saved and backed up first, and stay where they are.

## Your data

Cases are saved as files on your own computer (Documents › LeanPractice Cases unless you choose another
folder in Settings). Nothing is sent to this page.
