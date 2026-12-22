# LeanPractice Divorce: downloads

The desktop app for Florida uncontested dissolutions with children. This page holds the installers and
updates only.

## Download version 7.0.0

Released December 22, 2026. Choose the file for your computer:

| Computer | Download |
| --- | --- |
| Mac with Apple Silicon (M1 or later) | [LeanPractice.Divorce_7.0.0_aarch64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v7.0.0/LeanPractice.Divorce_7.0.0_aarch64.dmg) |
| Mac with Intel | [LeanPractice.Divorce_7.0.0_x64.dmg](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v7.0.0/LeanPractice.Divorce_7.0.0_x64.dmg) |
| Windows 10 or 11 | [LeanPractice.Divorce_7.0.0_x64-setup.exe](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases/download/v7.0.0/LeanPractice.Divorce_7.0.0_x64-setup.exe) |

**Mac:** open the `.dmg` and drag the app into **Applications**, then open it from Applications.
The first time, macOS says it can't verify the app. Close that message, open **System Settings ›
Privacy & Security**, scroll down and choose **Open Anyway** next to "LeanPractice Divorce",
then enter your Mac password. You only do this once.

**Windows:** run the setup file. No administrator rights are needed. If Windows says it protected your
PC, choose **More info › Run anyway**.

Step-by-step instructions with screenshots, first-time setup and troubleshooting:
**[Installation guide](docs/INSTALL.md)**.

### What's new in 7.0.0

- Assets and liabilities has a cleaner list. The totals are at the top, and each item shows a line per party: their
  value, class and whether they request it, with any value or class the two affidavits differ on marked in amber.
  Click anywhere on an item to open it. Its details list
  each party's affidavit with a Listed switch, the value and class, and a Requests it box; a party whose affidavit
  doesn't list the item can't request it. Until the other party's affidavit is in, "+ Add" opens Fill from affidavit, or their line by hand; an item with nothing of theirs entered shows their Listed switch off. Filling from the other party's affidavit takes the items it doesn't list off it at once, with no question to answer. Choose one
  party's affidavit to see only that party's lines. Collapse all, beside the list's title, closes every open item. An item the AI assistant's proposals opened closes once you've accepted or rejected each of them. The source documents beside each
  item, and how its figure compares with them, are on Disclosure documents, under Worksheet check.
- Everything else is simpler. It keeps Name and fees and Other terms. The Filing packet checklist and the Disclosure
  and procedure settings are gone; what a case had ticked or chosen is kept, and the MSA term sheet prints it as
  before. The reminder "Mandatory disclosure not marked as exchanged" is no longer listed on the steps, and Forms and
  letters no longer counts "[not yet exchanged]" as a blank to fill; the term sheet still prints both.
- Other terms is now a list, one row per term: + Add a term, ↑ and ↓ to move a term, × to remove it. A long term wraps
  onto more lines, and Enter starts the next term. The term sheet lists them in that order.
- How the equalizing payment is paid is now on Equitable distribution, under the payment. The marital home is chosen
  in its own row there: tick "This is the marital home" under the property, and set its plan and dates below it. A line
  says when the home plan and the row's "Goes to" disagree. On the MSA term sheet's screen, a blank in these lines
  opens its field.
- The AI assistant no longer proposes the final judgment choice, which no screen shows now. It proposes Other terms
  one per line, without numbers, and when asked to change how the equalizing payment is paid it points to "Paying the
  equalizer" instead of adding a term that would contradict it. New sample cases start without the 12.902(k) waiver.
- When the app crashes or something else goes wrong, such as an update or a backup that fails, it now sends
  LeanPractice an error report, so problems can be fixed without you having to write in. Reports leave out your cases
  and documents, and names, numbers, typed text and file paths are removed from them. You can turn them off in
  Settings › Error reports.
- Fixed: Export for support froze the app, and then closed it, when the case's disclosure documents included a lot of
  bank or card statements. Statements print many reference and authorization numbers, and the export got stuck
  making up stand-ins for them. It now makes the report, and a large folder takes a few seconds. A made-up number
  also can no longer match a real number printed elsewhere in the documents, which could have left that real number
  in the report.
- Rename a case with the pencil beside its name: the name above the step becomes a field. Step 1 no longer has
  "Caption shown in this worksheet", and the AI assistant no longer proposes the case's name when it fills from a
  financial affidavit. A name typed before is kept.
- Fixed: a retirement account left titled Joint charged the 10% early withdrawal penalty to both spouses when it was
  divided and cashed out. Equitable distribution and the account's details now ask whose account it is; once chosen,
  the spouse who receives a share under a QDRO pays no penalty.
- Fixed: the MSA term sheet's retirement accounts now follow each account's owner. A nonmarital account is retained by
  its owner, an account awarded to the other spouse is transferred, an IRA is transferred under the final judgment
  rather than by QDRO, and an account cashed out says each spouse withdraws their own share. This comes with the
  newest calculations (version 2026.17): a case on older calculations keeps its words until you accept
  the newer ones. A saved term sheet with such an account shows "Changed since".
- Fixed: History now names a change to a payment to a creditor (Income and expenses) the way that step lists it, for
  example "Camille · Payments to creditors · American Express (monthly)", with the payment in dollars ($260.00 →
  $300.00). A creditor added or removed is named too ("Added creditor: Camille · Navient"), not "Added item".
- Taxes: children from another relationship count in each parent's income tax estimate. Case and parties lists them,
  one card a child, under the case's children: whose child, a name or initials, and the date of birth; each party's
  financial affidavit counts their cards (section D). On Taxes, Child tax benefits asks whether each lives with the
  parent more than half the year, whether the parent claims the child, and a student's age, and says what the child
  brings: head of household, the child tax credit or the credit for other dependents, the earned income credit and the
  child care credit. Child support's worksheet doesn't count them, only through the income tax line. A case changes
  only once you add a child there and apply the newer calculations.
- Taxes: child care paid for those children can be typed on Child tax benefits, a year, for the child care credit only.
- Fixed: the choice buttons for an alimony's Payment form, on Alimony, stretched across the whole column. They are now
  only as wide as their choices.
- Equitable distribution: an Agreed column beside Sworn, for the value the parties agree on in settlement or
  mediation. Type a figure, or take either party's sworn figures in one click where the affidavits differ; the item's
  details hold the agreed value, class, nonmarital part and marital portion. The division, Who gets what, the
  equalizing payment, the tax on assets sold and the term sheet use the agreed figures; Section III of each financial
  affidavit and Assets and liabilities keep what each party swore. A figure agreed apart from your client's sworn one
  is marked in blue, the filter Differ lists the items still apart, and Who gets what shows each party's sworn net
  under the net marital estate. The AI assistant can propose an agreed figure, and History names each change.
- New calculations, version 2026.18: equitable distribution divides on the agreed figures. Saved cases show "Newer
  calculations are available" and keep their figures until you review and apply them; a case with nothing agreed
  divides exactly as before. On an older version, the Agreed column shows the figure the division uses, read-only.
- Taxes: health and dependent care flexible spending accounts and a health savings account taken from pay can be
  entered under "Accounts at work, a year", or filled from a pay stub. The income tax estimate takes them off the wages
  it taxes, up to each limit for 2026 ($3,400; $7,500, or $3,750 filing separately while married; the HSA $4,400
  self-only or $8,750 family, $1,000 more from 55), and FICA worked out from wages falls too. A dependent care account
  lowers the child and dependent care credit, and only the IRS custodial parent's is excluded. Child support doesn't
  deduct the accounts: it changes only through the income tax and FICA lines. New calculations, version 2026.18; a case
  with no account entered calculates exactly as before.
- Fixed: on Equitable distribution, a marital item with no value of your client's (such as an account only the other
  party lists) showed as nonmarital, with no Goes to. It is set aside only when its class is nonmarital.
- Also in new calculations 2026.18: the regular time-sharing schedule can repeat every 2, 3, 4 or 5 weeks, one row
  of the grid for each week: choose it under Repeats, beside the preset. The overnights count every night of the year
  as it falls, and the term sheet writes the schedule out in words. Saved cases show newer calculations and keep their figures until you review and apply them;
  no saved case's figures change, since a two-week schedule counts exactly as before.
- Holidays and breaks: each one is now a single line with its dates, who has it and its overnights. Choose who
  has it and type its overnights right there, or click it to change anything else, then Done.
- Holidays and breaks: a holiday's start can be changed, and its end moves with it. A break takes the
  day it starts and any extra overnights before or after the school break.
- Holidays and breaks: any break can be split on a date, not only winter break.
- Holidays and breaks: dates now end on the day the children return, so Friday to Monday is 3 overnights.
- Holidays and breaks: a holiday with 0 overnights says "Daytime only" and takes its hours, such as 10:00 a.m. to 6:00
  p.m. They print on the term sheet. A weekend holiday at 0 is the day itself: Mother's Day, not the Friday before.
- Holidays and breaks: in a new case, Thanksgiving and spring break start at 10 overnights, from the last day of classes
  to the first day back, and MLK Day, President's Day, Memorial Day, Labor Day and Columbus Day weekends at 3. A saved
  case keeps its overnights.
- Term sheet: holidays and breaks no longer print one year's dates. One sentence says when every school break begins and
  ends, and a holiday is written by its days, such as "from the Friday before Labor Day to Labor Day". A case saved
  before keeps its wording until you change one of its holidays or breaks.
- AI assistant: it can set a daytime holiday's hours and a break's extra overnights.
- Holidays and breaks: a break of 7 nights or more can follow a custom schedule of its own, set night by night. A break
  that starts on the same weekday every year, such as Thanksgiving or spring, is shown in its own calendar weeks, each night set once. Winter,
  summer and any break of 28 nights or more have two weeks that repeat, since they can start on another weekday each year. One of 28 nights or more can be split in half, each half on its own schedule, and the halves can switch
  each year. Any break split in half between the parents can now keep the same halves every year: untick "They switch
  each year". "+ Add break" adds a break the school calendar has, such as a trimester or intersession
  break, or brings back a Thanksgiving, winter, spring or summer break that was removed, and holidays have their own "+ Add holiday". Each custom schedule has an exchange time for each day the children
  change hands, and the term sheet writes each parent's time out with them. The AI assistant can set all of it. No saved case uses one, so no figure changes.
- Fixed: when Week 1 starts on a day other than Monday, the schedule grid's first column is now headed with that day. It
  was always headed Mon, though the overnights counted from the actual day. No overnights change; if a case's Week 1
  doesn't start on a Monday, check that its grid shows the nights you meant.

[All versions](https://github.com/Q4Justice/leanpractice-divorce-desktop-releases/releases)

## Updates

The app checks this page for new versions. When one is available it shows a banner; choose
**Install and restart**. Your cases are saved and backed up first, and stay where they are.

## Your data

Cases are saved as files on your own computer (Documents › LeanPractice Cases unless you choose another
folder in Settings). Nothing is sent to this page.
