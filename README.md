# LeanPractice Divorce: downloads

The desktop app for Florida uncontested dissolutions with children. This page holds the installers and
updates only.

## Download version 5.0.0

Released November 30, 2026. Choose the file for your computer:

| Computer | Download |
| --- | --- |
| Mac with Apple Silicon (M1 or later) | [LeanPractice.Divorce_5.0.0_aarch64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v5.0.0/LeanPractice.Divorce_5.0.0_aarch64.dmg) |
| Mac with Intel | [LeanPractice.Divorce_5.0.0_x64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v5.0.0/LeanPractice.Divorce_5.0.0_x64.dmg) |
| Windows 10 or 11 | [LeanPractice.Divorce_5.0.0_x64-setup.exe](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v5.0.0/LeanPractice.Divorce_5.0.0_x64-setup.exe) |

**Mac:** open the `.dmg` and drag the app into **Applications**, then open it from Applications.
The first time, macOS says it can't verify the app. Close that message, open **System Settings ›
Privacy & Security**, scroll down and choose **Open Anyway** next to "LeanPractice Divorce",
then enter your Mac password. You only do this once.

**Windows:** run the setup file. No administrator rights are needed. If Windows says it protected your
PC, choose **More info › Run anyway**.

Step-by-step instructions with screenshots, first-time setup and troubleshooting:
**[Installation guide](docs/INSTALL.md)**.

### What's new in 5.0.0

- New calculations (version 2026.16): below $100,000 of taxable income, the income tax estimate takes the tax before
  credits from the IRS Tax Table, in whole dollars, as the tax return does, rather than working the rates out to the
  cent. Each estimate moves by a few dollars a year, and child support by a few cents a month. "How is this
  calculated?" on Taxes names the table's row and column, the tax worksheet shows the row under "Tax before credits",
  and the tax on an asset sold shows the capital gain worksheet's lines. From $100,000 the rates apply as before.
  Saved cases keep their figures and show "Newer calculations are available" until you review and apply them.
- Taxes: a parent who has remarried, or will be married by December 31, can file married filing jointly with the new
  spouse. Choose "Married filing jointly with a new spouse" as the filing status and enter the new spouse's income in
  the New spouse section. The parent's income tax is their share of the joint return's tax, by their share of the
  couple's gross income, and the tax worksheet shows the joint return, the share and what the parent would owe filing
  separately. The new spouse's income counts only in the tax, never as the parent's income. If it is left blank it is
  taken as $0, with a note; choose Married filing separately when it isn't known. These come with the new calculations
  (version 2026.16); a saved case keeps its figures until you review and apply them. Besides the Tax Table's change
  above, only a case that already has married filing jointly saved calculates differently.
- The AI assistant can propose the new spouse's figures from a joint Form 1040, and Case documents treats a joint
  return of one party with someone else as that party's document.
- A clearer top of the window. Outside a case, the bar across the top holds only LeanPractice, which goes to your cases,
  and Settings. Inside a case it adds what acts on that case: back to Cases, the case picker, whether it is saved, the
  AI assistant, History, Export and a ⋯ menu with Show in Finder and Delete case. New case is on the cases list.
- Each case on the cases list has a ⋯ menu to export it, show its file in Finder (File Explorer on Windows) or delete
  it, without opening it first.
- Deleting a case now moves it, with its version history, to the Trash (the Recycle Bin on Windows) instead of
  deleting it for good, and Undo puts it back right away.
- Child tax benefits: you can choose the IRS custodial parent. Automatic, selected by default, is the parent with more
  overnights, or at equal overnights the one with the higher adjusted gross income, as before. Choose a parent when the
  actual year differs from the parenting plan: at 182.5 overnights each, the parent with the 183rd night; absences; or
  a parent who works at night and so has the children more days, though not more nights. Head of household, the earned income credit, the child and dependent care credit and
  the child tax credit for a child nobody is chosen to claim move to the parent chosen, and so can child support,
  through the income tax line; the overnights in child support don't change. A parent chosen with fewer overnights gets
  a warning. The AI assistant can make the choice only when you tell it which parent. This comes with the new
  calculations (version 2026.16); no saved case changes unless you choose a parent.
- Taxes: the tax worksheet's first row names the IRS custodial parent in each column, with the reason, and links to the
  choice on Child tax benefits.
- Taxes: head of household chosen for a parent who isn't the IRS custodial parent gets a warning under the filing
  status and in the open items: that parent can be head of household only through another dependent in their home or
  a dependent parent. The estimate keeps head of household as chosen.
- The AI assistant's panel can be dragged wider or narrower by its left edge, and keeps that width on this computer;
  double-click the edge for the usual width. It opens 350 pixels wide, and it now sits against the window's right edge, under the top bar.
- The steps follow the order a case is usually worked: Case and parties, Income and expenses, Taxes, Parenting plan,
  Equitable distribution, Alimony, Child support, Agreement terms. Your figures don't change.
- Less to read on each step. The step list shows each step's name only, and each step opens on its title with its
  forms and statutes beside it, without a paragraph on what the step is for. Notes that explain a field are behind the
  ? beside its name; notes that warn stay under the field. "No open items" no longer shows at the end of a step with
  nothing to check, and the UCCJEA affidavit's text opens closed, with its Copy button above it.
- Export is now a menu: Export full case… saves the case file as before, and Export for support (anonymized)… saves a
  file to email to LeanPractice with your note and a copy of the case in which every name, address, phone number,
  email, account number and typed note is replaced. Amounts and dates stay as they are, so we can see the same figures
  you do. You see everything the file holds before you save it. Case documents and History aren't included.
- Case and parties shows the two parties side by side, field for field, so each field sits beside the same field for
  the other party. Party A is the Petitioner, on the left; the "Role in case" choice is gone. Counsel comes last.

- Forms and letters now fills Form 12.902(d), the UCCJEA affidavit, from Case and parties, for the party who files:
  each child's name, place and date of birth, sex and residences with who they lived with, items 2 to 5, the
  certificate of service and the signature block. The date and the notary's block stay blank for signing. What doesn't
  fit on the form (a fourth child, a seventh address, a second proceeding, a fourth person) goes on a continuation page
  after it.
- Case and parties asks UCCJEA items 2 to 5 line by line, as the form does: answering Yes opens the form's lines for
  each proceeding or person, with the children chosen from the case. Details typed before in one box are still shown
  under the item, but don't print on the form; move them into the lines. The text to copy is replaced by a link to the
  form. The warning "answered yes but has no details" goes once a line of the item is filled.
- Health premiums: how each premium is paid is now set beside it on Income and expenses, with a chip under the
  parent's own premium (line 23) and the children's (line 50): Before tax, Before tax with FICA still withheld, After
  tax, or Self-employed. Each premium has its own setting. The tax worksheet shows them and can override one for the
  estimate, with a line saying what Income and expenses gives; Child support's line 16b shows the children's,
  read-only. These come with the new calculations (version 2026.16).
- New calculations (version 2026.16): FICA Calculate on Income and expenses leaves out health premiums taken from pay
  before tax, as federal law does, and shows them coming off. The FICA rows keep what they hold until you press Use
  these figures again; Review changes lists the new offer. Premiums count as before tax only up to the wages, and not
  at all for a parent with no wages or business income, so the income tax estimate rises for such a parent. With both
  wages and business income, the self-employment tax counts the wages less those premiums. In the app's test cases
  the FICA offer changes in about one in ten and the estimate in a few; no child support figure changes unless the
  income tax line is the estimate for a parent in one of those cases.

- New calculations (version 2026.16) count holidays and breaks as rows, each with its first and last night and who has
  it. A break runs from the night of the last day of classes to the night before classes resume. Where two holidays
  or breaks share a night, the shorter one has it. Two of the parenting plan form's rules can be counted: three weekends in a row, and the weekend parent keeping a holiday next to the weekend. New cases use these
  calculations. A saved case keeps its figures, and shows "Newer calculations are available", until you review and
  apply them; applying them carries its holidays over with the same dates, so its overnights stay the same unless two
  of its holidays share a night.
- The parenting plan step has one Holidays and breaks table, with summer in it. Add any holiday from the list or one of
  your own, set its first and last night, and choose who has it: one parent, alternating years, split in two portions,
  or summer's weeks. A row can be daytime only, winter or Thanksgiving break can keep the regular schedule with only
  the holidays in them, and the other parent can keep their regular weekends during a long break. Rows stay where they
  are while you change their dates; "Sort by date" puts them in date order when you want it. Breaks have no default
  dates, since every school's calendar differs: type the school's, and they're kept every year. "Set a rule…" on a
  row's ⋯ menu sets dates that repeat by a rule, such as the 1st Friday of June or 3 days before Memorial Day. On a
  saved case, the Parenting plan step offers the new table with an Update button. The MSA term sheet lists each holiday and break with who has it,
  its nights and that year's dates.
- The AI assistant can fill in the holidays and breaks table: from your description, a signed parenting plan or a
  school calendar attached to the chat. It proposes each row's dates and who has it, says what it left on the regular
  schedule and what it can't keep (such as exchange times), and the review shows what accepting does to the year's
  overnights and child support.

[All versions](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases)

## Updates

The app checks this page for new versions. When one is available it shows a banner; choose
**Install and restart**. Your cases are saved and backed up first, and stay where they are.

## Your data

Cases are saved as files on your own computer (Documents › LeanPractice Cases unless you choose another
folder in Settings). Nothing is sent to this page.
