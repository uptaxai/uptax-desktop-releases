## v0.2.125 - 2027-01-01 (Published)

Previous: v0.2.124. This release: v0.2.125.

**Before you send a return again:**

- **Form 1120-S, officers' pay:** with 0.2.124 and older, Drake can count officers' pay as a deduction although UpTax deducts nothing for officers. Drake's ordinary business income is then lower than
  UpTax's. Compare the officers' pay (Form 1120-S, line 7) with UpTax, and send the return again if they differ.
- **Form 1120, officers' pay (line 12):** 0.2.124 and older did not enter the pay when UpTax had only the total, and entered only the listed officers' pay when it did not add up to line 12. An officer whose name was
  missing or too long for Drake was left out too. Compare line 12 with UpTax, and send the return again if it differs.
- **Form 1120-S, Schedule M-2 line 7:** 0.2.124 and older leave Drake with all distributions on line 7, also the part above the accumulated adjustments account. When the shareholders received
  distributions, compare Schedule M-2 line 7 with UpTax, and send the return again if it differs.
- **Form 1120-S, names of shareholders:** 0.2.124 and older entered only the first and the last word of a name. "Avery Q Sample Jr" became "AVERY JR", also on the Schedule K-1. Compare the names of the
  shareholders in Drake, and send the return again if a part is missing. On Forms 1065 and 1120 "Jr" became the last name; compare the partners and officers too.
- **Form 1120-S, loans from shareholders:** Drake counts a loan only when its shareholder is written on screen LOAN exactly as in Drake's own list, which comes from screen K1E. Seen in Drake 2026 with an invented
  return: after the last name of a shareholder was changed on screen K1E, the loan of this shareholder was missing in the loan statement and on Schedule L line 19, and the repayment was missing on Schedule K
  line 16e. We saw no message about it. After the shareholder was chosen again on screen LOAN, the loan and the repayment were back. The same is to be expected after a change of the ID number; we did not try that.
  From the program code of 0.2.124 and older it follows that a loan can also be missing without any change in Drake, mainly when the shareholder is a trust, an estate, an exempt organization or a disregarded
  entity with a name of three or more words, when a person's name has an accent, or when a name is very long.
  Compare Schedule L line 19 and Schedule K line 16e with UpTax. If a loan is missing:
  - Nothing was changed in this return in Drake, and it was last sent from this PC with 0.2.118 or newer: send it again with 0.2.125. Then open the groups
    on the card: "Not imported — enter in Drake" says when the loans were not entered one by one.
  - Otherwise a new send is refused, and nothing is overwritten. Correct the loan in Drake: choose the shareholder again on screen LOAN, in the loan record that is already there, and compare both lines after
    Calculate. Do not add a second record, or the loan can count twice. After a change in Drake, a later send of this return is refused.
  - Only as the last way: delete the return in Drake and send it again. Everything that was typed into it in Drake is then lost. With a Pay Per Return licence, ask Drake first whether this uses another return.
- **Form 1120-S, whenever you change the name or the ID number of a shareholder on screen K1E:** choose the shareholder again on screen LOAN. This also applies to returns sent with 0.2.125.
- As before, a second send of a business return is refused when something was typed into the return in Drake. A message says so, and nothing in Drake changes then.

Previous production release: **v0.2.124** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.124, source
`642c768e85949d24928e0ac1c4cb34ae709a35bf`, installer SHA-256 `9c19bf0eae17db90143658a9ccb61967f7ff332141af75d772d606a0d04ed684`).
It contains everything of 0.2.124. All changes are for Drake, tax year 2026, except one: the name of a new client in Drake is read in the new way for 2025 too.

This release: **v0.2.125**. Source: https://github.com/uptaxai/uptax-integrations, branch release/desktop-0.2.125-drakefacts, commit
b4f2d7728b8846d673884c3c0e9cf2d25e5935d2.

### Added

- Forms 1120 and 1120-S: when the officers' pay in UpTax does not add up to the officers' list, the pop-up asks for the officers. Pay that is claimed elsewhere on the return is named. An SSN that UpTax shows
  only in part is asked for. Nothing is saved when the officers changed in UpTax meanwhile.
- Forms 1120-S and 1065: when UpTax read the owners in two ways, the pop-up shows both lists and asks. An incomplete tax ID or address is shown and stays; a masked tax ID is asked for.
- All four Drake forms: when UpTax has no income and no expenses (Form 1040: no income and no tax) and took no amounts from a document, a window says so before the send, names the documents and says what
  helps. Cancel is preselected when nothing else is asked; you can still send. The final card says it first. For a return without any amounts, totals that are 0 in both programs
  are not called a match any more.
- All four Drake forms: also when UpTax has amounts, the final card names at the top the documents UpTax took no amounts from, with UpTax's reason (four by name, the others are counted), and says that the
  return is not finished. Papers that seldom have an entry of their own are left out there. The window before the send names these documents too, but does not open for them alone.

### Fixed

- Form 1120-S, Schedule M-2 line 7: distributions above the accumulated adjustments account no longer count on this line. The part above the account is entered as a minus on screen M2 and named. Schedule K
  line 16d and the Schedules K-1 keep the whole amount. When UpTax does not say why the amounts differ, or has no such account, nothing is entered there and the card names the amounts.
- Form 1120: officers' pay is always entered on screen E. What is missing of the officers is named. A row with the rest of the pay belongs to no officer; the card says so and what to do with it.
- Form 1120-S: pay of an officer that UpTax does not deduct is named and not entered, because Drake would deduct it. Missing officers and a missing or incomplete Form 1125-E are named.
- Forms 1065 and 1120-S: missing owners, and shares that do not reach 100 percent, are named with who is there.
- Forms 1120, 1120-S and 1065: a Form 4797 total and a capital gain without details are entered as a total and named, on Form 1065 also partnership income on line 4. Negative depreciation is named.
- Form 1065: a capital gain is not entered as a total when UpTax counts Form 1099-B sales that are not entered. Capital gain distributions beside such sales are named.
- Forms 1120, 1120-S and 1065: a cost of goods sold that differs from UpTax by up to 3 is named, and so are rows that do not fit the 14 rows of a Drake worksheet.
- Forms 1120 and 1065: assets of the cost of goods sold without a depreciation in UpTax are entered with 0 or named. Depreciation without a cost of goods sold is named.
- Forms 1120-S, 1065 and 1120: the whole name of a shareholder, partner or officer goes to Drake: first name, middle initial, last name, suffix (such as Jr. or III) and professional designation (such as
  CPA), each in its own box. A second given name stays with the first name. "Sample, Avery" and last names such as "De La Sample" are understood. A shareholder or partner with a word such as LLC, Inc or Trust
  in the name is not read as a person. What has no room, what was left off, and a name that can be read in two ways are named with the screen. On Form 1065 a name that is too long is entered whole in one line.
  The next send corrects a name from an earlier send.
- Forms 1120-S and 1065: a shareholder or partner with the name of a company, trust or estate whose owner type in UpTax does not say so is named, so that you choose the type in Drake.
- Form 1040, the recipient on Forms 1099-NEC and 1099-MISC and the third-party designee: "Sample, Avery" is no longer entered with the names exchanged. There, and in the name of a new client in Drake, "Jr" is no
  longer the last name.
- Form 1120-S, loans from shareholders: the shareholder of a loan is written exactly as in Drake's own list. When the ID number is missing, when the card asks you to check or complete the name of a shareholder, or
  when the name cannot be written as in the list (a name that is too long, a person's name with an accent), all loans stay as one total on Schedule L line 19, and the card names them with the reason under
  "Not imported — enter in Drake" (open the group). The repayments on Schedule K line 16e are then not entered, and the same list names them without the amount: enter the loans with their repayments on
  screen LOAN in Drake. Line 19 can stay as it is: seen in Drake 2026, an amount on line 19 wins and the loans are not added to it. When the loans add up to something else, line 19 keeps its own amount, and we
  saw no message about it, so compare both after Calculate. When the loans are entered, what to do there after a change on screen K1E stands
  on the card only in the review notes, "Preparer review — from UpTax" (open the group Schedule L), and is easy to miss.
- Forms 1065 and 1120, taxes and licenses: when the parts in UpTax do not give its total, Drake still deducts the total. The difference on "Other taxes" is now named with both amounts.
- Final card, business returns: missing owners, officers, assets, sales and combined rows are shown openly, not inside closed lists. A Schedule K capital gain that was entered as a total is not called missing.

### Changed or removed

- No function, no Drake mapping and no file of 0.2.124 was removed. The page is that of 0.2.124. The other tax programs work as in 0.2.124; in some of their files only comments changed.

### Preservation and validation

- Compared file by file with the installer of 0.2.124: it has 3,939 files, this version has 3,942. None is missing, 102 changed and 3 are new, each for a listed reason. In 78 of the 102 only comments changed. The page, the .NET
  runtime and all 18 Drake layouts are the same bytes. In the Drake mapping lists of Forms 1065, 1120 and 1120-S only descriptions changed.
- Drake importer tests: 13,654 of 13,654 passed on the same program code; since then only comments in the importer source changed. 254 of them pass only in a process of their own, because Drake's own 2025 and 2026 files cannot be loaded together.
- Desktop tests: 2,542 of 2,548 passed, 5 skipped, 1 failed. Release tools: 19 of 19. Two known test failures, both the same in 0.2.124: (1) the failing desktop test needs a Lacerte file that is not on the build computer; (2) one test of the browser extension UpTax Guided (drake-online-2026-sync), which is not part of this program, fails on the build computer only because of Windows line ends; with the line ends of the repository it passes.
- Schedule M-2 line 7 of Form 1120-S was checked with an earlier build on forms printed by Drake 2026: five made-up returns, and one return of a test firm under made-up names and numbers. Lines 7 and 8 and Schedule K line 16d were those of UpTax.
- Test sends to Drake 2026 in a test firm. With earlier builds of this version: three returns of Form 1120-S, three of Form 1065 and two of Form 1120, and before them 28 returns of Form 1120-S, nine of them without any amounts, and one of Form 1120. In all of them the totals that Drake's results window shows were those of UpTax, apart from rounding to whole dollars. These builds did not have the corrections of names, shareholder loans and the taxes detail yet. With this package: one return of Form 1120 and one of Form 1120-S. The totals were those of UpTax in both, every compared line in Drake's saved file is the amount that was sent, and a name with a suffix is right. With an earlier package of the same program code (source d1967cdc6): three returns of Form 1120-S, and the totals were those of UpTax in all three. Two were second sends over the old wrong names: in Drake's saved files the names are now right, the suffix stands in its own box, and no row is doubled. The third has one shareholder loan: in the saved file its row, its shareholder and its beginning and ending amounts are right, and nothing is doubled. With the installed program: one return of Form 1065; the totals were those of UpTax, and all 17 compared lines in Drake's saved file are the amounts that were sent. One return of Form 1040 does not agree with UpTax: taxable income and total tax are lower in Drake, and the refund is higher. The reason is known: Drake 2026 does not yet leave out gifts to charity up to 0.5% of AGI (see "Known limitations"). The amounts are the same as in a send of this return on 27 December 2026, so this is not new in this version, and the final card gives the reason. Nothing that the December send entered is missing: 834 entries were written, 827 before, and no screen has fewer fields. A second return of Form 1040, without such gifts, is equal in total tax, with two small differences: adjusted gross income and taxable income are a few dollars higher in Drake, and the balance due is slightly lower. The cause is not proven. The final card names as possible causes the rounding to whole dollars and the underpayment penalty, which Drake figures a little lower, and says that an item that was not entered can also be part of it. The amounts are the same as in its send of 27 December 2026, and nothing that was entered then is missing. For Form 1040 we compared the totals, not every line of the saved file. Drake's results window does not show every line, for example not the shareholders' shares.
- Installed over 0.2.124 on one Windows 11 PC: all 3,552 files are the same as in the package, and Windows shows version 0.2.125. The installed program starts and is signed in.
- Also seen in these sends: the new window and the first line of the final card for a return without amounts, and the question with two owner lists on Form 1120-S. On Form 1065 that question was tested with made-up data only.
- Not tested: the update offer inside an older UpTax, which is only possible after publishing; a first installation on an empty computer; the test suites of the other tax programs, in whose files only comments changed.

### Upgrade steps

- Install over 0.2.124 or an older version, or let the updater do it.
- Returns that are already in Drake: see the points at the top.

### Known limitations

- Form 1040, itemized gifts to charity: from 2026 the law takes 0.5% of AGI off the deduction. UpTax does this, Drake 2026 does not do it yet. Drake then shows a larger deduction, a lower taxable
  income and a lower tax than UpTax. When this explains the difference, the final card says so. Check these returns again when Drake has updated. 0.2.124 and older are the same.
- Forms 1120-S and 1065, question about the owners' numbers: when you leave a number blank and a document shows a whole number for that owner, UpTax stores the number of the document when you save, and Drake gets it. The window does not say so. Check the numbers on the printed Schedules K-1. 0.2.124 is the same.
- Final card: the count "Needs you in Drake" is too high for Forms 1120-S. It also counts names and addresses that are in Drake, and amounts that Drake works out itself. The list of points to check on the card is not affected. 0.2.124 is the same.
- Open points that UpTax itself marks as errors, for example the same books counted twice, are not shown before the send, and the final card only counts them among the review items. Drake can then agree with UpTax although UpTax's amount is wrong. Settle the open points in UpTax before you send. 0.2.124 is the same.
- Fill report (fill-report.txt, fill-report.json and the sentence "Fill report: N written and read back ... 0 unaccounted"): a value that the import neither entered nor explained can be counted as written. The number "Filled and read back" on the final card is right, because it counts fields read from Drake's saved file. What is written to Drake is not changed by this, and the comparison of the totals is not affected. 0.2.124 is the same.
- Form 1120-S, loans from shareholders that were entered: the advice to choose the shareholder again on screen LOAN after a change on screen K1E is easy to miss. It stands on the card only among the review notes,
  in a group that you have to open, and in the list of points in the job folder (manual-completion.txt).
- Form 1120-S, loans from shareholders: when UpTax has no beginning amounts for Schedule L, the beginning of a loan can stand alone in Drake's beginning column, and that column then does not balance. We saw this
  in Drake's saved file, not on the printed form. Check the beginning column of Schedule L.
- Form 1120-S, loans from shareholders that stay as one total: the card names the repayments that were not entered, but without the amount. Take the amount from UpTax.
- Form 1120-S, loans from shareholders: when UpTax has no Schedule L line 19, the card can still say that line 19 was entered as reported. Check line 19 in Drake.
- Form 1120-S, two shareholders with exactly the same name that has to be checked: when only the second one has a loan, the loan is entered, and only the general line about screen LOAN warns you. After you
  correct the name on screen K1E, choose the shareholder again on screen LOAN.
- The other limitations of 0.2.124 and of the versions before it still apply, except those named above as fixed.

## v0.2.124 - 2026-12-31 (Published)

Previous: v0.2.123. This release: v0.2.124.

**Before you send a return again:**

- **Form 1040 with cash gifts beside the standard deduction:** 0.2.123 and older could enter gifts in Drake that UpTax does not count. This version takes back only what it entered itself, so an amount
  from a send before this version stays in Drake and is named. Delete it there yourself if it is not yours. Later sends take their own amount back. If you typed exactly the same amount in Drake, it
  counts as ours and is taken back too.
- **Form 1040 with two saved Forms 1099-NEC, or two Forms 1099-MISC, of the same payer:** when UpTax now counts that income in a Schedule C, this version cannot tell which of the two forms is ours. Both stay and are
  named, and Drake can count them on top of the Schedule C until you delete them.
- **Forms 1120 (line 10) and 1065 (line 7) with other income:** 0.2.123 and older could leave the amount out of Drake's total income. Compare total income with UpTax and send the return again if it
  differs. As before, a second send of a business return is refused when something was typed into the return in Drake. Then enter the items on the worksheet there (Ctrl+W on the "itemize" box).

Previous production release: **v0.2.123** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.123, source
`ba00d9c661dceef15dbfa1d3110add97d1eedd89`, installer SHA-256 `adc0c761a139007f62e1ba266d1db18b5986958c037134a7f72bae5b3e220718`).
It contains everything of 0.2.123. All changes are for Drake, tax year 2026.

This release: **v0.2.124**. Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.124-drakefacts`, commit
`642c768e85949d24928e0ac1c4cb34ae709a35bf`.

### Added

- Forms 1120-S and 1065: when UpTax has only a part of the address of a shareholder or partner, for example a street without city and ZIP, the pop-up shows that part and asks for the whole
  address. Before, Drake printed the Schedule K-1 without it. A complete address in UpTax is never asked for and never replaced.
- Form 1040, cash gifts beside the standard deduction: UpTax leaves gifts out until a receipt is confirmed. The pop-up can now ask for that, but only once UpTax sends the information for it (see Known
  limitations). "No, or not sure" saves nothing, and the final card names the gifts that UpTax does not count.

### Fixed

- Form 1040, cash gifts beside the standard deduction (a known limitation of 0.2.123): only the gifts that UpTax counts are entered on screen A. The rest is named with its amount. Before, all of them were entered, and Drake deducted
  more than UpTax. When a state return can count the gifts, the open point says so; check the state deduction then.
- Forms 1120-S and 1065: a whole address of a shareholder or partner that UpTax has as one text is now split into street, city, state and ZIP, also when the commas are missing. Only certain parts are
  used; nothing is guessed.
- Form 1040, documents that UpTax left out as copies: when UpTax proves that a W-2, 1099-R, 1098-E or Schedule K-1 is a copy of one it counts, the card calls it a copy. Before, it asked you to
  check a form that is already counted.
- Form 1040, joint return, a Schedule C made only of Forms 1099: when a document names the owner, the business is entered for that person and a note asks you to confirm it. When UpTax only assumed the
  person, the business is still not entered; the open point now has its name, receipts and net profit, and says which answer is missing.
- Form 1040, W-2 box 12 and 14: one entry without a code no longer keeps the entries with a code out of Drake. The entry without a code is named with its amount. The code is never guessed.
- Form 1040, second send: a Form 1099-NEC or 1099-MISC that an earlier send entered with its amount stopped the send when UpTax now counts the income in a Schedule C. The send goes on now. Our own earlier amount is
  cleared. Another amount stays and is named, because Drake may count it twice.
- Forms 1120 and 1065, other income (a known limitation of 0.2.123): when UpTax's rows differed from the line by a dollar of rounding, the rows were not attached, and Drake left the whole amount out of total income. The rows are
  now attached and give UpTax's line. A real difference is one more row, "Other income not itemized", and is named. A Form 1120 with an amount but no rows gets one row.
- Forms 1120 and 1065, other costs in cost of goods sold: rounded rows now give UpTax's total. When rows and total really differ, the rows are entered and the difference is named, as before.
- Answers given while UpTax was still calculating: when nothing about the document changed, the answer is now saved after the recalculation. Before, it could be dropped with the note that the
  question had changed. When the question did change, it is asked again with the reason. When UpTax decided the owner itself meanwhile, the card says which one, if it is not the one you chose.
- Several Forms 1099-NEC of one business that UpTax groups in another way after the recalculation: the answer is saved for the forms it was given for, and the other forms are asked for.
- Final card, "Possibly counted twice", a form in two businesses: the card said that Drake counts both although one business was not entered. Now it says which one this send entered. When that is not
  known, it says nothing about Drake.

### Changed or removed

- No function, no Drake mapping and no file of 0.2.123 was removed. The page and all other tax programs are those of 0.2.123.

### Preservation and validation

- Compared file by file with the installer of 0.2.123: it has 3,937 files, this version has 3,939. None is missing, 14 changed and 2 are new, each for a listed reason. The page, the .NET runtime, all 18 Drake
  layouts and the files of all other tax programs are the same bytes.
- Drake importer tests: 13,408 of 13,408 passed on the source of this version. 251 of them pass only in a process of their own, because Drake's own 2025 and 2026 files cannot be loaded together.
- Desktop tests: 2,424 of 2,430 passed, 5 skipped, 1 failed. The failing test needs a Lacerte file that is not on the build computer. Release tools: 19 of 19.
- 594 stored UpTax returns were mapped with 0.2.123 and with this version, without Drake: 580 give the same entries. 14 differ, each for a reason listed above. In one of them an amount is no longer entered: a cash gift that
  UpTax does not count, which is now named. This covers first sends only, without answers from the pop-up.
- Test sends to Drake 2026, compared with UpTax. They were made with a test build, not with this final package. The program code of both is the same: only comments and the marks of the build differ. 36 different cases
  (copies of the same return count once): 20 Forms 1040, 9 Forms 1120-S, 4 Forms 1120 and 3 Forms 1065.
  - Eight of them were sent twice: five Forms 1040 and one each of Forms 1120, 1120-S and 1065. The second send changed nothing. They agree with UpTax within $3 of AGI and $1 of tax. In one Form 1040 the
    balance due is lower in Drake; it is probably Drake's penalty, not checked.
  - The others were sent once. Most agree with UpTax or differ by rounding. One Form 1040 has only zeros in both programs and proves nothing.
  - In seven Forms 1040, AGI is $1 to $4 higher in Drake. In one of them the reason was checked: Drake rounds every trade of a Form 1099-B, and that sum is exactly Drake's AGI. In another one Drake rounds the
    Forms W-2 and the interest one by one; $1 of the difference stays open, and the tax differs by one step of the tax table. In two more the balance due is also
    lower in Drake; the card says that this can be the penalty, not checked. The last three look like rounding, not checked.
  - In three other Forms 1040 the balance due is lower in Drake; it is probably Drake's penalty, not checked. The same is true for a near copy of another return: it has the same income and tax, but another
    balance due in UpTax. It is not counted as a case of its own.
  - One more Form 1040 was stopped before Drake, and nothing was sent: the name we had made up for the test did not match the name on a document. It is not in the 36.
  - Two Forms 1040 with itemized gifts have a lower taxable income and tax in Drake (see Known limitations, the 0.5% floor).
  - One Form 1120 is wrong in Drake: the pay of officers is missing (see Known limitations).
- The pop-up windows, the final card and the update window of the final package were opened with made-up data, also on a small screen: all checks passed. This was not a send to Drake.
- The packaged program starts as 0.2.124 and shows the update screen without a network. Its page opens up to the sign-in page.
- Installed over 0.2.123 on one Windows 11 PC: all 3,552 files are the same as in the package. The installed program starts, opens UpTax and is signed in. Nothing was sent to Drake with it yet.
- Not tested: a send to Drake with this final package; the question about cash gifts with a real UpTax return, because UpTax does not send its open point yet; other income of a Form 1065 in a live send; the update
  offer inside an older UpTax, which is only possible after publishing; a first installation on an empty computer; the test suites of the other tax programs, whose files are the same as in 0.2.123.

### Upgrade steps

- Install over 0.2.123 or an older version, or let the updater do it.
- Returns that are already in Drake: see the points at the top.

### Known limitations

- Form 1040, cash gifts beside the standard deduction: UpTax does not yet send this app the information it needs to ask about the receipts, so for now the pop-up does not ask. Gifts that UpTax does not
  count are not entered in Drake; the final card names them. Whether they count is for the preparer to decide from the receipts.
- Form 1040, itemized gifts to charity: from 2026 the law takes 0.5% of AGI off the deduction. UpTax does this, Drake 2026 does not do it yet. Drake then shows a larger deduction, a lower taxable income and a
  lower tax than UpTax. When this explains the difference, the final card says so. Check these returns again when Drake has updated. This is not new in this version.
- Form 1120, pay of officers (line 12): when UpTax has only the total and no officers, the amount is not in Drake, because Drake takes line 12 only from the officers listed on Form 1125-E. The final
  card names the amount. Enter the officers in Drake, or in UpTax before you send. Older versions do the same.
- The other limitations of 0.2.123, 0.2.122, 0.2.121, 0.2.120, 0.2.119 and 0.2.118 still apply.

## v0.2.123 - 2026-12-31 (Published)

Previous: v0.2.122. This release: v0.2.123.

**Before you send a return again:**

- **Form 1040 with foreign tax on dividends or interest:** 0.2.122 and older entered this tax on Drake's Form 1116 as well, and Drake counted it twice. Send the return again:
  the second entry is removed when it is the same amount. Another amount may be your own; it stays and is named.
- **Form 1065 with a sold building:** 0.2.122 and older entered the unrecaptured section 1250 gain also as code AD of box 20 on the Schedules K-1. Send the return again:
  a second send replaces the whole return in Drake, so the old code AD is gone. When the send is refused (see the next point), the old return stays with code AD. Delete the amount there yourself.
- **Some returns on Form 1065 or 1120-S with rental income:** with 0.2.122 and older the rental income could be counted twice in Drake and on the Schedules K-1. This needs both: details of the partnership or
  S corporation (such as its type or the accounting method) were filled in in UpTax, or another entry there kept the rent from the books on page 1, and UpTax lists rental properties. For such a return,
  compare Form 8825 and Schedule K line 2 in Drake with UpTax, and send it again if they differ. A second send of a return that nobody changed in Drake removes the properties UpTax does not count.
- As before, a second send of a business return is refused when something was typed into the return in Drake, or when UpTax has no copy of its earlier send on this computer. A message says so, and
  nothing in Drake changes then.
- Form 1040: empty rows that an old version added on a second send are not deleted. Delete them in Drake.

Previous production release: **v0.2.122** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.122, source
`ecd1d149f1bea204efaf77048f55373523c339a8`, installer SHA-256 `8456beb2c27e97c3d33120e98475d4109dca7c15935f04bbeaf758e36fac7f60`).
It contains everything of 0.2.122. All changes are for Drake, tax year 2026.
This release: **v0.2.123**. Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.123-drakefacts`, commit
`ba00d9c661dceef15dbfa1d3110add97d1eedd89`.

### Added

**The final card**

- Every document of the return now has one state: in Drake, not in Drake (enter it), open, could not be verified, or no tax entry needed. "In Drake" is said only when the amounts were
  read back from the saved Drake file. This is for every return type.
- When a total differs, the card first names what was not entered, the largest amount first, with the screen in Drake. Example: "royalties $1,200 (enter on screen E)".
- The number of filled fields is now the number of fields read back from the saved Drake file.
- When an answer in the pop-up changed the income of a business return, the card says so, with the amount before and after.
- Form 1040: when the rest of a difference in the refund or balance due can be the underpayment penalty, the card says so.
- When UpTax has not finished the tax of a return, the pop-up and the card say so, and what UpTax waits for.
- Business returns have a new list, "check before filing", above the comparison. It names what can differ on the printed forms although the totals agree: partners who left or came
  during the year, self-employment income in box 14, a missing Form 4562, final return and final K-1 marks, the section 199A statement for a received K-1, unreimbursed partnership expenses,
  Schedule M-2 of an S corporation below zero, open depreciation of Form 1120, question 29c and Form 4626.

**New questions in the pop-up, Form 1040**

- The basis and the year-end value of traditional IRAs, and how much of a contribution was paid from January to April.
- How contributions to a retirement plan of the self-employed split into before tax and Roth.
- The full date of death of a taxpayer or spouse, when UpTax has only a year or no date.
- Care of children: the tax ID of the provider, who the child on a statement is, and the earned income and confirmations UpTax needs for the credit.
- Form 1099-K: whether the receipts already hold these card payments.
- Who sold a property and whose futures (Form 6781) they are, on a joint return. Which business the health insurance is for.
- Last year's tax and income, when UpTax counts an underpayment penalty without them.
- Foreign tax: the country of every Form 1099 with foreign tax that names none, and the country, date and "paid or accrued" of Form 1116. For a mutual fund, RIC can be entered.
- The tax ID of a trust, when UpTax waits for it to count the K-1.

**New questions in the pop-up, business returns**

- Form 1065: the type of partnership (Schedule B, question 1), except on returns with rental income (see below).
- Form 1120: question 29c, the charitable gifts UpTax leaves out until they are confirmed, the income limit of section 179, and whether the depreciation total includes that deduction.
- Form 1120-S: the date of the S election, and whether health insurance in the books is for a shareholder with more than 2 percent.
- All three: the accounting method, when nobody has confirmed it, except on Forms 1065 and 1120-S with rental income (see below).
- Forms 1065 and 1120-S with rental income: the type of partnership and the accounting method are not asked. Any such answer in UpTax can move the rental income to page 1.
  The final card names both points instead, to be entered in Drake.

**All returns**

- UpTax's own open questions with fixed choices are asked in the pop-up, in words a preparer can answer.
- A typed EIN of the business is compared with the numbers on its Forms 1099. Another number with the same last four digits is named and asked again.
- An answer that UpTax already has is shown. It is replaced only after a second Save.

**Now entered in Drake, Form 1040**

- Farms with linked documents, farm rentals (Form 4835) and the farm income of a Form 1099-G. A farm for which UpTax does not send all expenses is held and named (see Known limitations).
- The adoption credit (Form 8839), or what is missing for it.
- The retirement plan and a typed health plan of a self-employed person, for the right person and business.
- The simplified home office with its area, educator expenses of each person, and the contribution for the saver's credit (Form 8880).
- Early withdrawal penalties of a Form 1099-INT or 1099-OID, prizes and jury duty pay on their own line, and gambling losses. An entry of the preparer for gambling losses is never replaced.
- Long-term sales of collectibles with the 28% mark.
- Schedule K-1: the royalty deduction (box 13, code I), and the part of an S corporation loss that the basis allows.
- The housing exclusion of an employee on Form 2555, when UpTax has the complete form.

**Now entered in Drake, business returns**

- Forms 1065, 1120 and 1120-S: the sales of a Form 1099-B, on Drake's Form 8949 screen, when they add up to UpTax's totals. Otherwise they are named.
- Form 1120-S: an accounting method that is only in UpTax's questionnaire.
- Form 1120-S, Schedule B, questions 2a and 2b: the business activity and the product, also when UpTax has them only in its questionnaire or from the prior year. When nobody confirmed them, a note says so.
- Form 1065: "Final K-1" is marked for a partner whose interest ended during the year, and a note names the partner.

### Changed

- Form 1040: a K-1 loss of a limited partner is entered as passive and named. A K-1 loss that a limit cuts brings only the qualified business income that UpTax counts.
- Form 1040: a Form 1099-S is compared with the sales in Drake. When no sale has the same amount, the form is named with its amount.
- Form 1040: documents and amounts that are already in Drake are no longer named as missing. Examples: property tax bills, royalties, IRA contributions, note interest, stock options.
- Form 1040, second send: a saved retirement plan, farm rental or Form 8839 that UpTax no longer has is named. A prize, jury duty pay or housing exclusion that an earlier send entered is
  removed when UpTax no longer has it.
- Form 1040, second send: foreign wages, a dependent, or depreciation that the saved return has and UpTax no longer has is named. When screen FEC already has the same amount of foreign
  wages, the message says not to enter it again. With another amount it says to compare the two.
- Form 1040, second send: a dependent with the same name and another SSN is named, so that you can delete the older entry.
- Form 1040, second send: last year's losses and qualified business income that stand on a business, farm or rental and that UpTax no longer has are named.
- Form 1040, simplified home office: UpTax does not send the total area of the home, and Drake cannot e-file the return without it. The card asks to enter it on screen 8829.
- Form 1065: when an ownership change is in the year, its dates and the open division of the income are named. A partner who left has 0 percent at the end of the year.
- Form 1065: the election out of the audit regime (question 33) is checked against the partners. Partners who do not allow it are named.
- Forms 1065 and 1120: when UpTax only assumed a "No" to the questions about owners with 50 percent or more (1065, 2a and 2b) or with a large share (1120, 4b) and its own owners say
  otherwise, the owners are entered, so that Drake answers "Yes", and named. A stated answer is never changed.
- Forms 1120-S and 1065: a business activity or product that is too long for Drake's box is shortened at a word and named, and so is the street on an 1120-S. Before, it was left out.
- Form 1065, Schedule B, question 10a (section 754 election): a "Yes" without the effective date is named. Drake shows message 0261 until the date is entered.
- Form 1065, ownership change: the note now says step by step how to divide the year on Drake's screen OWN.
- Forms 1065 and 1120: a difference on Schedule M-1 that UpTax does not explain is named with its amounts.
- Owners whom UpTax read in two ways are named. The pop-up no longer asks for a tax ID that it cannot save.

### Fixed

- Form 1040, foreign tax credit: foreign tax on dividends and interest was counted twice in Drake.
- Form 1040, foreign tax: the country is entered with Drake's code, for example CA for Canada. Words such as "See detail" or "Various", which Drake does not take for e-filing, are not
  entered any more; the form is named.
- Form 1040, dependents: relationships are entered with the words of Drake's list, for example "Grandchild" for a grandson. A word without a match is named. Before, Drake gave no child tax
  credit or earned income credit for them.
- Form 1040, child care paid by an employer (Form W-2, box 10): when these benefits use up the whole child care credit, the care costs are now entered too, so that Drake does not tax the benefits.
  When part of the benefits is not in box 10 of a W-2 in Drake, the care is not entered; the card says what to enter first on screens 2441 and 2.
- Forms 1065 and 1120-S, rental properties (Form 8825): when the properties UpTax lists do not give UpTax's Schedule K line 2, they are not entered but named, with both amounts.
  Tested with invented returns, not live.
- Form 1065, sale of a building: the unrecaptured section 1250 gain is no longer entered as code AD of box 20.
- Form 1065, Schedule B, question 1: a type of partnership that was answered is now always marked.
- Forms 1065 and 1120, Schedule M-1: Drake could put its own depreciation difference on a line where UpTax has none. Both depreciation lines are now always entered.
- Form 1120-S: the amortization that UpTax already matched is taken off the difference between books and tax.
- Forms 1120 and 1120-S: a like-kind exchange no longer stops the sales of a Form 1099-B.
- Business returns: open books are no longer counted as a match.

### Changed or removed

- No function was removed. No file of 0.2.122 is missing.
- The page and all other tax programs are those of 0.2.122. In the app, only the pop-up, the checks and the final card of a send to Drake changed. Supported forms and tax years are the same.
- One Drake mapping was taken out on purpose: Form 1065, box 20, code AD. It was the wrong place for the unrecaptured section 1250 gain (see Fixed). All other mappings of 0.2.122 are there.
- Form 1040: words that are no country are not entered in Drake's country field any more, and foreign tax of dividends and interest is not entered on screen 1116 any more (see Fixed).

### Preservation and validation

- Compared file by file with the installer of 0.2.122: it has 3,909 files, this version has 3,937. None is missing, 28 changed and 28 are new, each for a listed reason. The page, the .NET runtime, all 18 Drake
  layouts and the files of all other tax programs are the same bytes. The importer and the app were checked against the source of this version.
- 594 stored returns were prepared with 0.2.122 and with this version, without Drake: 468 are the same and 126 differ. No income amount changed. The differences are the country of foreign tax, foreign tax
  that no longer stands on Form 1116 a second time, the accounting method, the business activity and the product of Forms 1120-S and 1065, zeros on Schedule M-1, and the owners' highest
  percentage on Form 1065. Answers given in the pop-up are not part of this comparison.
- 95 business returns exported on 2026-12-31 were prepared with both versions too: 17 stop in both, because UpTax has no legal name or EIN for them. Of the other 78, 16 are the same and 62 differ, for the
  reasons above. On one Form 1065 the rental properties are no longer entered but named (see Fixed). This newer set has no Form 1040; Form 1040 is covered by the 594 stored returns.
- Drake importer tests: 13,190 of 13,190 passed; 251 of them only in a process of their own. Desktop tests: 2,380 of 2,386 passed, 5 skipped, 1 failed. The failing test needs a Lacerte file that is
  not on the build computer.
- Sent to Drake 2026 with this package and compared with UpTax: 18 returns. 16 are right. Of the 12 that were never sent before, 10 are right.
  - Form 1040: four returns. Three are right: two sent again over an earlier send, one sent for the first time. The two sent again equal UpTax within rounding ($4 of adjusted gross income on a return
    with thousands of entries), apart from Drake's own underpayment penalty, which is a little lower than UpTax's. One, sent for the first time, is wrong: Drake deducts cash gifts that UpTax
    does not count (second point under Known limitations). The final card said that Drake does not match and named it.
  - Form 1065: five returns, all right: one sent again over an earlier send, one sent twice, three sent for the first time. On one with rental income, the property on Form 8825 (rents, depreciation,
    other deductions, total and loss) and Schedule K line 2 equal UpTax after both sends, and no question was asked.
  - Form 1120-S: seven returns, all right within $1: one sent again over an earlier send, six sent for the first time, one of these with the installed program.
  - Form 1120: two returns. One, sent again over an earlier send, is right. One, sent for the first time, is wrong: Drake did not count its other income (first point under Known limitations).
    The final card said that Drake does not match.
- The windows of a send to Drake (questions, review of dependents, progress and final card) and the update window were opened from this package with invented returns, on a separate Windows desktop,
  and passed. That includes the questions that are new in this version, at two window sizes.
- The packaged program starts as 0.2.123 and shows the update screen when it has no network. Its page opens.
- Installed over 0.2.116 on one Windows 11 PC; the installed program starts and signs in.
- Not tested in a live send: rental properties that do not give Schedule K line 2 and are named instead of entered. This was tested with invented returns and with exported returns, without Drake.
- Not tested: the update offer inside an older UpTax.
- Not tested in the window check of the new questions: the cards of the owners and an error shown after Save.

### Upgrade steps

- Install over 0.2.122 or an older version, or let the updater do it.
- Returns that are already in Drake: see the points at the top.

### Known limitations

- **Forms 1120 (line 10) and 1065 (line 7), other income:** when the listed items, rounded to whole dollars, do not give the total, for example by $1, Drake does not add the amount to total income.
  On Form 1120 this also happens when UpTax lists no items. Compare total income with UpTax. In Drake, open the worksheet of the "itemize" box (Ctrl+W) and enter the items there until they give
  the total; the box alone is not counted. 0.2.122 and older do the same.
- **Form 1040, cash gifts beside the standard deduction:** when UpTax does not count a gift and gives no reason, for example because no receipt is confirmed, the gift is still entered on Drake's screen A.
  Drake can then deduct up to $2,000 more than UpTax. The final card says that Drake does not match and names the gifts. Compare the deduction for gifts with UpTax. If UpTax counts none, remove the
  gifts in Drake; if it counts a part, leave only that part. 0.2.122 does the same.
- An address outside the US cannot be entered in the pop-up. Enter it in UpTax.
- When UpTax read the owners only from the documents and their shares do not add up to exactly 100 percent, the pop-up cannot save a tax ID or an address. The owners are named; enter them in UpTax.
- Form 1040, farms (Schedule F): when UpTax counts depreciation or hired labor that it does not send, and the farm profit in Drake would be too high without it, the farm is held and named, not
  entered. The card shows the missing amounts, when UpTax sends them. Enter the farm on screen F with the amounts of UpTax's Schedule F.
- Form 1040, foreign earned income (Form 2555): the exclusion is not asked in the pop-up. When UpTax taxes foreign pay in full, the card says so. Complete Form 2555 in UpTax and send again.
- Form 1040, second send: a dependent that was removed in UpTax stays in Drake and can still give a child tax credit. The card names it; delete it on screen 2.
- Form 1040, premium tax credit (Form 8962): in a test, Drake 2026 left line 7 blank, so the credit was too high. Compare it with UpTax.
- Forms 1065 and 1120, the question about payments that need a Form 1099 (Schedule B 16a, Schedule K 15a): UpTax can answer "No" although rent or fees were paid. Check the answer.
- Forms 1065 and 1120: Drake can print "No" to the questions about large owners until the country of the owner is chosen. The note names the owner.
- Form 1065: "Final K-1" is not marked, and nothing says so, for a partner whose interest ended on the last day of the year. Mark it on screen K1. For the last return of a partnership the card asks for it.
- Business returns: the points of the list "check before filing" are named, not solved. "Final return" is not marked, "Final K-1" is not marked on an 1120-S, and a Form 4562 can be missing.
- The other limitations of 0.2.121, 0.2.120, 0.2.119 and 0.2.118 still apply.

## v0.2.122 - 2026-12-31 (Published)

Previous: v0.2.121. This release: v0.2.122.

**Before you send a return again:**

- Form 1040: empty rows that an earlier version added to a Drake return on a second send are not deleted. Delete them in Drake.
- As before, a second send of a business return is refused when something was typed into the return in Drake. Nothing in Drake changes then.
- **Form 1120, Schedule K, question 29c:** 0.2.121 and older entered this answer the wrong way round: a "Yes" printed as "No" (with Drake's message 1132), a "No"
  printed as "Yes". Send a Form 1120 with an answer to 29c again, or correct the answer in Drake.
- **Form 1065, Schedule B, question 1:** partnerships sent with 0.2.121 or older can show "Other" with the text "1,065.00". Sending the return again removes the mark,
  unless the send is refused. It is refused when something was typed into the return in Drake, or when UpTax has no copy of its earlier send on this computer (for example,
  because another computer sent it). Then you correct the mark in Drake. Enter the type of partnership in Drake when UpTax does
  not have it.
- **S corporation returns (Form 1120-S) with a sold building that were sent with 0.2.121 or older can show the unrecaptured section 1250 gain twice.**
  Compare Schedule K line 8c in Drake with UpTax. If it is too high, send the return again and compare once more.

Previous production release: **v0.2.121** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.121, source
`6db2377c49e1d5aad03e1ed483bb465a6da3fe61`, installer SHA-256 `3868a7a08882529629fcb4c5b4ac424493c84383a5f98c3d7f079d275c89b590`).
Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.122-drakefacts`, commit `ecd1d149f1bea204efaf77048f55373523c339a8`. This release contains the whole
of 0.2.121. All changes are for Drake, tax year 2026.

### Added

- Forms 1120-S and 1065, shareholders and partners: when UpTax has no SSN or EIN for an owner, the pop-up asks for it. On the same card you can enter a
  missing address. The answers are saved in UpTax's own list of owners. A number or an address that UpTax already has is never replaced. You can leave
  blank what you do not have yet: the return is sent, the owner is named, and Drake prints that Schedule K-1 without it.
  - When UpTax only read the owners from the documents, saving an answer also confirms all owners with the shares shown on the card. The card says so.
    If owners or shares changed, leave the card blank and enter them in UpTax (Client & facts).
- Forms 1120, 1120-S and 1065, the business itself: when UpTax does not have the EIN, the legal name or the address, the pop-up asks for them and saves
  them in UpTax. Drake keeps a return by its EIN and name, so nothing can be sent without these two. A missing address alone does not stop the return.
- An SSN or EIN typed into the pop-up is checked before it is saved. Numbers that nobody can have are refused everywhere. For the owners and the business also:
  - A number typed at the wrong owner, and one number for two owners or for an owner and the business, are refused. The message shows at most the last
    four digits.
  - When an owner's number does not agree with what UpTax read from a document, you can tick that the document is wrong and use the number you entered. When it does
    not agree with UpTax's own saved list, correct it in UpTax.
  - When the EIN of the business does not agree with a Form 1099 of the return, UpTax leaves that form out and the send stops. Enter the EIN that is printed on the form; if the form itself is wrong, correct it in UpTax.
- Addresses typed into the pop-up are checked against what Drake takes (35 characters for the street, 22 for the city, plain letters). The message names
  what does not fit. This also applies to the taxpayer's mailing address on Form 1040.
- Form 1040, joint returns: the question who owns a rental now also offers "Joint" when UpTax has no owner for the rental.
- Form 1040, Schedule E: when the rents in Drake are more than UpTax's total (line 23a), the note names both amounts. A rent can be in Drake twice, or UpTax
  can have left one out. Compare the properties.

### Changed

- Form 1040, sold rentals and farms (Form 4797):
  - The sale is linked to its own rental or farm in Drake, also when that entry comes from UpTax's Schedule E or the house stood empty all year.
  - When it is not certain which rental or farm was sold, the sale is not entered. The note names it and says what to choose or enter in Drake.
  - Buildings held one year or less are entered as an ordinary sale in Part II when the totals agree. Before, they were only named.
- Form 1040: a Schedule K-1, Form 1099-NEC or Form 1099-MISC from which UpTax read no name, no tax ID and no amount is no longer entered as an empty row. The
  note names the document, so that you can look at it. Forms with any other fact on them are still entered.
- Forms 1120-S and 1065: the notes name each shareholder or partner whose tax ID is missing. Before, they spoke of a missing taxpayer SSN.
- Send to Drake: when something in UpTax changed while it was writing the file, the file is not used and nothing is sent. Send the return again.
- Form 1040 with very many stock sales: preparing the return for Drake takes much less time.

### Fixed

- Form 1040, second send of a return: forms without a name and an amount were added again with every send. Each one now finds its own row from the send
  before.
- Form 1040, sold rentals: when another rental or farm was not entered in Drake, a sale could be linked to the wrong property.
- Form 1065, Schedule B, question 1: when UpTax did not state the type of partnership, "Other" with the text "1,065.00" could be marked. Now nothing is
  marked then: enter the type in Drake.
- Form 1040, joint returns: the pop-up asked again for the owner of a rental that UpTax already has as joint.
- Form 1120, Schedule K, question 29c: a "Yes" of UpTax was printed as "No" in Drake, and a "No" as "Yes". Now both print as UpTax has them.
  For a "No", UpTax checks Drake's box for audited financial statements and income above $500 million, the only way to print "No". Drake then asks for Form 4626
  (message 1132) before e-file, and UpTax does not prepare that form. After a "No", and when UpTax has no answer (Drake then prints "Yes" by itself), the preparer is
  asked to review the answer. This was read on printed forms with the box set by hand and in the importer tests; the Form 1120 sent live had no answer in UpTax.
- Form 1120-S, sale of a building: the unrecaptured section 1250 gain (Schedule K line 8c and box 8c of the Schedules K-1) was counted twice in Drake,
  because Drake works it out from the sale and UpTax entered it as well. Now only the part that Drake does not work out itself is entered. When it is not
  certain what Drake counts, the amount is named and not entered.

### Changed or removed

- No function and no file was removed.
- The page and all other tax programs are those of 0.2.121. In the app, only the pop-up, the checks and the final card of a send to Drake changed.
  One of these files (transfer-validator.js) is also packed beside the CCH and Lacerte parts; they do not use the change.
  Supported forms and tax years are the same.

### Preservation and validation

- Compared file by file with the installer of 0.2.121: all 3,906 files of 0.2.121 are there, none is missing, 3 were added and 18 changed, each with a reviewed
  reason. All 18 Drake screen layouts are the same, and no Drake mapping of 0.2.121 was removed.
- 594 stored returns were prepared with 0.2.121 and with this version, without Drake: no amount changed. The only differences are the wrong mark on Form 1065,
  question 29c on Form 1120, and empty K-1 rows. Answers given in the pop-up are not part of this comparison.
- Drake importer tests: 12,647 of 12,647 passed; 245 of them only in a process of their own. Desktop tests: 2,115 of 2,121 passed, 5 skipped, 1 failed. The failing
  test needs a Lacerte file that is not on the build computer.
- Sent live to Drake 2026 with this build and compared with UpTax, all with matching totals apart from rounding: two Forms 1120-S, three Forms 1120 and two Forms 1065.
  A "No" to question 29c was read on the printed Form 1120 and is right.
  The new questions for the EIN and address of the business (one 1120-S, one 1065) and for the tax ID and address of a shareholder came up and were saved. The
  shareholder's tax ID, address and kind were read on the printed Schedule K-1, and Schedule B question 1 of a Form 1065 on the printed form: nothing is
  marked wrongly any more. One more Form 1120-S was stopped on purpose: the EIN that was typed did not agree with its Form 1099-NEC, and nothing was sent.
  Form 1040: three returns. Two match UpTax's income and total tax apart from rounding; the balance due of one is slightly lower in Drake, as before this version. The
  third differs by the same amounts as before: mostly a net operating loss of an earlier year, which Drake 2026 does not deduct yet, and one item that the card names as open.
- Sent again over a return that was already in Drake: one Form 1065 and two Forms 1040 over files saved by an earlier version, and one Form 1040 with many documents
  over a file saved by this version. The saved files of the Forms 1040 were read: no row was added twice.
- The window checks passed and the packaged program starts; the check of the pop-up needed corrected example data. The two new cards of the pop-up were checked by tests only,
  not in a window at that time; both came up in the live sends above. Installed over the published 0.2.121 on a separate Windows PC: all 3,552 installed files are
  identical to the build, the program starts and its data folder is kept.
- Not tested: the automatic update from 0.2.121 (only possible after publishing), and a first installation on an empty computer. No return with a sold rental, farm or
  building was sent live. One made-up return with a rental house held one year or less was read on Drake's printed Form 4797 and was right; property held longer and farms
  were checked in the importer tests only. The new "Joint" answer for rentals and a "Yes"
  for question 29c were not sent live with this version either.

### Upgrade steps

- Install over 0.2.121 or an older version, or let the updater do it.
- Returns that are already in Drake: see the points at the top.

### Known limitations

- An address outside the US cannot be entered in the pop-up. Enter it in UpTax.
- When UpTax read the owners only from the documents and their shares do not add up to exactly 100 percent, the pop-up cannot save a tax ID or an address.
  The owners are named; enter them in UpTax.
- Business returns, found by reading the printed forms of made-up returns. Check these in Drake before filing, UpTax does not point them out on the return:
  - Form 1065, a partner who left or came during the year: the Schedules K-1 can give the income to the wrong one of the two. Compare each K-1 with UpTax.
  - Form 1065, Schedule B, questions 2a and 2b (a partner with 50 percent or more): UpTax can answer "No" although a partner has 50 percent or more. Compare them
    with the list of partners. With a "Yes", Schedule B-1 is needed.
  - Forms 1065 and 1120, the question about payments that need a Form 1099 (Schedule B 16a, Schedule K 15a): UpTax can answer "No" although rent or fees were
    paid. Check the answer.
  - Form 1065, self-employment income (Schedule K line 14, K-1 box 14) can differ from UpTax. The type of partnership on Schedule B can be blank.
  - Schedule M-1 line 1 and Schedule M-2 (Forms 1065 and 1120) can differ from UpTax even when Schedule L agrees.
  - Form 1065, sale of a building: Drake prints the unrecaptured section 1250 gain also in box 20, code AD, of the Schedules K-1 and in the statement of
    Schedule K, line 20. Line 9c and box 9c are right.
  - Form 1120, line 20: when a section 179 question is still open in UpTax, the depreciation is missing and the income is too high.
  - Form 1120-S: Form 4562 can be missing or incomplete, although the deduction on page 1 is right.
  - Forms 1065 and 1120-S: "Final return" and "Final K-1" are not marked.
  - Qualified business income from a Schedule K-1 that the company itself received is not carried into the statement for its owners.
- When UpTax's own list of partners differs from the one in the file, the pop-up can ask for a partner's tax ID and then refuse to save it. Confirm the partners in
  UpTax and send again.
- Form 1040, foreign tax credit (Form 1116): foreign tax on fund dividends can be counted twice in Drake. The credit or the carryover to 2027 is then too high.
  Compare the foreign taxes on Form 1116 with the documents.
- Form 1040, foreign tax on a Form 1099-DIV or 1099-INT: Drake needs a valid country for e-filing (message 5901). When the form says "See detail" or "Various", UpTax
  enters these words, and Drake does not accept them. Choose the country in Drake, or RIC for a mutual fund.
- Form 1040, second send with foreign wages that have no Form W-2: when Form 2555 cannot be entered, the message says to enter the wages on screen FEC, although the first
  send already entered them. Look at screen FEC first: enter only wages that are not there yet, never the same amount twice, and add
  the exclusion on screen 2555. When UpTax no longer has these wages, or has them on a Form W-2, delete the entry
  on screen FEC, because UpTax does not name it.
- Form 1040, child care paid by an employer (Form W-2 box 10): when these benefits use up the whole child care credit, the care costs are not entered in Drake, and Drake may
  then tax the benefits. UpTax Desktop names this with the amounts. Enter the care costs and the employer's part on Drake screen 2, and the amounts paid to the providers on
  screen 2441.
- Form 1040, second send after a dependent was removed in UpTax: the dependent stays in Drake and can still give a child tax credit. Delete the dependent in Drake.
- Form 1040, dependents: a "grandson" or "granddaughter" is not matched to Drake's "Grandchild", and no note says so. Check the relationship in Drake; the child
  tax credit and the earned income credit depend on it.
- Form 1040, premium tax credit (Form 8962): in a test, Drake 2026 left line 7 blank, so the credit was too high. Compare it with UpTax.
- The other limitations of 0.2.121, 0.2.120, 0.2.119 and 0.2.118 still apply.

## v0.2.121 - 2026-12-30 (Published)

Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.121
Published as Latest on 2026-12-30 at the user's direction after the release gate passed (rerun immediately before promotion).
Draft and published assets verified byte-identical to the tested build (EXE SHA-256
3868a7a08882529629fcb4c5b4ac424493c84383a5f98c3d7f079d275c89b590).

Previous: v0.2.120. This release: v0.2.121.

**Before you send a business return again, read these two points:**

- **Partnership returns (Form 1065) that were sent with 0.2.120 or older move to the tax basis with the next send.** UpTax keeps the partners' capital
  on the tax basis. Drake was left on the book basis before. The next send marks "Tax-Basis" and the automatic adjustments on screen M1, so Schedule
  M-2 and item L of the Schedules K-1 can show other amounts than before. This happens when UpTax has capital amounts and they are on the tax
  basis; the note of the send says so.
- **When something was typed into the Drake return, the next send is refused and nothing in Drake changes.** This also applies to partners' guaranteed
  payments or distributions that were typed in after a note of an earlier version. Write down what you typed and still need, delete the return in Drake
  and send it again. UpTax enters these amounts itself now. Or keep the return and enter the changes by hand.

Previous production release: **v0.2.120** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.120, source
`0dbb2e399968d0a1bb1269cc25d80a28ceda7aef`, installer SHA-256 `c1f263abb4c7e8d3f1ceb6fe5022ebfa0fd59757d800e53b0891e9aa53d07df5`).
Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.121-drakefacts`, commit `6db2377c49e1d5aad03e1ed483bb465a6da3fe61`. This release contains the whole
of 0.2.120. All changes are for Drake, tax year 2026.

### Added

- Forms 1120-S and 1065, cash gifts: when UpTax does not know who received a gift, the pop-up asks whether it went to a public charity (60 percent
  limit) or to a private foundation or other organization (30 percent limit). The answer is saved in UpTax. "Not sure" saves nothing, and UpTax
  goes on with 30 percent.
- Form 1040: when UpTax has no filing status, it calculates the return as Single. The pop-up asks for the status now.
  The answer is saved in UpTax, UpTax calculates again, and for a married status the spouse is asked next. Without an
  answer the missing status is named and none is entered; a status that the Drake return already has stays.
- Form 1065: guaranteed payments (Schedule K lines 4a and 4b) and distributions (line 19) are entered. When the partners did not receive them by
  their percentages, the amount of each partner is entered, if the amounts add up to the line. Otherwise each partner is named with both amounts.
- Form 1065: the partners' capital is worked out on the tax basis, as in UpTax. What still differs is named with both amounts.
- Form 1065: profit, loss and capital percentages are entered as UpTax has them, for the beginning and the end of the year when they changed. Other
  rental income and tax-exempt interest are entered.
- Form 1120: more lines of Schedule M-1 are entered: differences between books and tax return, officer pay and typed adjustments.
- Form 1120-S: fiscal and short tax years, tax-exempt interest, more lines of Schedule M-1, Schedule L line 25 and other deductions are entered.
- Form 1120: Schedule L lines 24 and 26 (adjustments to shareholders' equity) are entered. They were left out without a word before.
- Form 1040, passive losses of a Schedule K-1 from last year (Form 8582): when UpTax has the amount and the K-1 is passive in Drake, it is entered
  for the regular tax. An amount that the Drake return already has stays. Otherwise the loss is named with the amount and its place in Drake. The
  amount for the AMT is not known to UpTax and is named. Losses of publicly traded partnerships are named, not entered.
- Form 1040: these have their own fields in Drake now: mortgage points without a Form 1098 (Schedule A line 8c), and income from a stock purchase plan
  that is not on a Form W-2 (when there is no spouse on the return; otherwise it is named). The phone, cell phone, fax and e-mail of taxpayer and spouse
  are entered.

### Changed

- All four forms: amounts, entries and documents of UpTax that cannot be entered are named with what is known about them.
- Forms 1120-S and 1065: contributions go into the box of the limit that UpTax used. Before, all went into "Cash 60%". Drake has no
  box there for noncash gifts with the 50 percent limit: that amount is named and not entered. When noncash gifts are more than $500, the note says that
  Drake asks for Form 8283, which UpTax does not send.
- Forms 1065, 1120 and 1120-S: when the lines of UpTax's own Schedule L do not add up to its total, the note says so with both amounts. The lines are
  entered as they are, and Drake adds them up itself.
- Send to Drake: a file that UpTax still marks as not ready is never sent. The send waits for UpTax to finish. If UpTax
  does not finish, nothing is sent, and the message says what to do.
- Form 1040: hobby income of a Form 1099-NEC goes to Schedule 1 line 8j, without self-employment tax, and no longer to a business.
- Form 1040: a K-1 loss that UpTax takes as passive from last year's Schedule E is entered as passive. The note asks you to confirm it.
- Form 1040: UpTax's estimated tax penalty (line 38) is not entered when the return has an estimated payment from a trust's K-1 (Form 1041). Drake 2026 leaves payments out
  of line 26 when both are there. The payment is entered and the penalty is named with its amount. On a second send, a penalty from an earlier send is
  cleared, and an amount that you typed stays.
- Form 1040, second send of a return:
  - Schedule 1 line 8j: a saved amount is cleared only when it is exactly what an earlier send entered. When UpTax has an amount for that line, it
    replaces the saved one, and the old amount is named.
  - Schedule A line 8c: when UpTax has the points on a Form 1098 now, and they equal the saved amount on line 8c, that amount is cleared and named.
    UpTax cannot tell whether an earlier send or you entered it. If you typed it for other points, enter it again.
  - Screen 4562: a saved sale price is cleared only when it is UpTax's own amount and the sale is on its own form now. Any other price stays and is
    named.
  - Forms 4797, 6252 and 8824: a sale that was corrected in UpTax replaces the saved one only when it is clearly the same sale: one saved sale with the
    same name, purchase date and cost, and only the sale date or only the price is different. The note gives the old and the new amounts. In every other
    case the saved sale stays, nothing is added, and both sales are named.

### Fixed

- Forms 1065, 1120-S and 1120: Schedules L, M-1 and M-2, and item L of the Schedules K-1 of a partnership, stayed blank in print
  for a small partnership or corporation, although their amounts were on the screens. When UpTax has amounts there, they print now. The answer to the
  question about the size of the business is not changed.
- Form 1040: the sale of an asset that is in the asset list and on Form 4797 was counted twice. It is counted once now. A price that UpTax does
  not count as a sale is named with its date. When Form 4797 is not entered as a whole, the note names the sale and UpTax's gain or loss,
  so that it can be compared in Drake.
- Form 1065: the sale of an asset that is in the asset list and on Form 4797 was counted twice. It is counted once now, also when the two dates
  differ, if one asset and one sale have the same name. When more have the same name, the doubt is named.
- Form 1120: a sale from the asset list and on Form 4797 is entered once, on the screen of its asset. Unfinished and installment sales are named.
- Form 1120-S: a sale or an exchange is matched to its own asset and entered once, or named.
- All four forms: a sale dated before or after the tax year is named, because Drake does not count it.
- Forms 1065, 1120 and 1120-S: an asset that was sold before the tax year is named with the depreciation that UpTax still has.
- Forms 1065 and 1120-S: a partner's or shareholder's name with the address below it left the name empty on the Schedule K-1. The name is entered now, and the address
  when it is complete.
- Form 1040: the note of an S corporation K-1 said that the K-1 was held, although it was in Drake. It says now that the K-1 is
  entered, and names only what is missing.
- Form 1065: a partner without a kind in UpTax is printed as an individual; this is named now. Partners whose names begin alike are not mixed up.
- Form 1120: Drake lowered the book income and the change of retained earnings by the tax of the return when the books have no federal income tax.
  UpTax enters a 0 there now. When UpTax does not know the tax of the books, the line stays blank and is named.
- Form 1040: names and addresses on Forms 1099-NEC and 1099-MISC are entered without the marks that stop
  e-filing. Payers without a complete address are named, because Drake does not e-file their form. One EIN on a Schedule C of both the taxpayer and
  the spouse is named too.
- Form 1040: crop insurance (box 9) and fish purchases (box 11) of a Form 1099-MISC reach no line in Drake. They are named with payer and amount, and the
  note says whether UpTax counts the crop insurance on Schedule F.
- All forms: an amount that UpTax only mentions in an open review item is named once, with what it is and where it
  belongs. A carryover of last year's state return that nothing uses is named in one line.
- Form 1040: when a form or a business is not entered as a whole, the note gives its amounts, for example receipts,
  expenses and interest.
- Send to Drake: when questions for the pop-up could not be prepared, the return went to Drake without a word about it. One item that cannot be
  prepared loses only its own question now. The return is still sent, and the final card says that questions were not asked and what to check in
  UpTax. The card also names a check of its own that could not be made.

### Changed or removed

- No function and no file was removed.

- The page and all other tax programs are those of 0.2.120. In the app, only the pop-up and the final card of a send to Drake changed. Supported
  forms and tax years are the same.

### Preservation and validation

- Compared file by file with the installer of 0.2.120: all 3,906 files of 0.2.120 are there, none is missing, none was added, 13 changed, each with a reviewed reason. All 18 Drake screen layouts are
  the same, and no Drake mapping of 0.2.120 was removed.
- Drake importer tests: 12,529 of 12,529 passed; 245 of them only in a process of their own. Desktop tests: 2,044 of 2,050 passed, 5 skipped, 1 failed. The failing test needs a Lacerte
  file that is not on the build computer.
- Sent live to Drake 2026 with this build and compared with UpTax: two partnerships, one S corporation and one individual return. The totals were equal. The printed forms of the business returns
  were read. The question about cash gifts to charity and the question about the filing status both came up, and the answers were saved in UpTax and used. Not looked at in the print: the 60 or
  30 percent class of a gift. No corporation (Form 1120) was sent live with this build.
- Sent again without opening Drake, over files saved by 0.2.120: 590 stored returns. None was refused, and no amount was doubled.
- The window checks passed and the packaged program starts. On a second Windows computer the installer was run over 0.2.120; all 3,552 program files are identical to the build.
- Not tested: the automatic update from 0.2.120 (only possible after publishing), and a first installation on an empty computer.

### Upgrade steps

- Install over 0.2.120 or an older version, or let the updater do it.
- Partnership returns: send them again to get the tax basis, the guaranteed payments and the distributions. Then look at Schedule M-2 and item L.
- Business returns with something typed into Drake: see the second point at the top.

### Known limitations

- Form 1040, passive losses from last year: Drake allows none of the loss for the AMT (Form 6251) until its AMT amount is typed in.
- Form 1040: the penalty of a return with an estimated payment from a trust's K-1 has to be checked in Drake, see above.
- Forms 1120-S and 1065: noncash gifts with the 50 percent limit have no box in Drake and are named.
- Form 1065 with distributions: the limitation of 0.2.120 (Schedule K line 19a and box 19 stay empty) is gone.
- The other limitations of 0.2.120, 0.2.119 and 0.2.118 still apply.
- On a second send, documents that have no name, no tax ID and no amount in UpTax can appear in Drake again as empty rows (seen with K-1s and Form 1099-NEC). No amount was doubled in any test.
  0.2.120 does the same. Delete the empty rows in Drake. Not tested: a K-1 of an S corporation (Form 1120-S) without name and tax ID.

## v0.2.120 - 2026-12-29 (Published)

Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.120
Published as Latest on 2026-12-29 at the user's direction after the release gate passed (rerun immediately before promotion).
Draft and published assets verified byte-identical to the tested build (EXE SHA-256
c1f263abb4c7e8d3f1ceb6fe5022ebfa0fd59757d800e53b0891e9aa53d07df5).

**S corporation returns with more than one shareholder that were sent to Drake 2026 with an earlier version have wrong Schedules K-1: send them
again, or enter each shareholder's shares in 'Shares at start of year' on Drake's K1E screen and calculate again.**

**In 0.2.119 and earlier an S corporation with several shareholders could also get its nondeductible expenses on the last shareholder's Schedule K-1
only. Check box 16, code C, of the Schedules K-1 of such returns that are already in Drake.**

Form 1120-S returns that were sent with 0.2.117 or older can also keep doubled boxes (investment income, section 199A income and section 199A W-2
wages), and a new send is refused for them once: see "Upgrade steps".

Previous production release: **v0.2.119** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.119, source
`46051a9788f28c4fdbfeed3cb921e8ba64f4a12d`, installer SHA-256 `610c9d1abf9ea542d8f6cf75ec2e24a3543b742a4375cf649bdd088f153d6ba7`).
Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.120-drakefacts`, commit `0dbb2e399968d0a1bb1269cc25d80a28ceda7aef`. This release contains
the whole of 0.2.119 (Send to TaxAct takes every return) and 0.2.118. All changes are for Drake, tax year 2026.

### Added

- Form 1120-S: distributions that do not follow the shares are entered for every shareholder, and the dividend from accumulated earnings and profits
  goes to Schedule K line 17c.
- Before a Form 1065 is sent, UpTax asks whether each partner is a general or a limited partner.
- A nonprofit return (Form 990, 990-EZ, 990-PF, 990-T) now says why it is not sent to Drake and what to do.
- Form 1040: these are entered now, and were left out or held before: wash sales whose broker address could not be split; sales with a market
  discount; stock plan and purchase plan sales; sales without a printed box, basis or purchase date; both spouses' rental income from one
  partnership; K-1 box 11 other income; New Jersey family leave from a W-2 state row; joint Social Security without a form or owner.
- Form 1040 rentals: expenses that have no category in UpTax are entered as other expenses and named. Days of rental use given as text are entered,
  and a vacation rental without days is named.
- Before a Form 1040 is sent, UpTax asks for each Form 1095-A that it holds whether everyone the policy covers is on the return. The answer is
  saved in UpTax, which then calculates Form 8962 with it. A policy that also covers somebody else is not entered; the card names it with the
  reason.
- Before a Form 1040 is sent, UpTax asks which HSA coverage a person had when UpTax only assumed self-only coverage and the contributions are over
  that limit. The answer is saved in UpTax.
- Before a Form 1120-S or 1065 without shareholders or partners is sent, UpTax asks for them and their shares and saves them in UpTax.
- The steps of opening the saved return and their times are in the automation log of the job. The log holds fixed words only, never a name, an ID
  or a typed text.

### Changed

- Exactly the Forms 1095-A that Form 8962 of UpTax cites are entered in Drake. Each other one is named with its reason. A policy without a list
  of covered people is entered with its amounts, and the empty list is named. On a joint return a recipient that was read badly no longer keeps
  the policy out when UpTax knows whose it is.
- Forms 1095-A are also entered when UpTax decides that there is no premium tax credit and no advance credit was paid.
- The preparer is told when UpTax has not confirmed whose a Schedule C business is on a joint return.
- Form 1120: the payment with Form 7004 comes from Schedule J line 17. Schedule J lines 9g, 15 and 18 have their own entries. Contributions below
  1% of taxable income are left out of what Drake deducts. Federal income tax per books and deferred state tax go to Schedule M-1.
- Form 1120-S: pay of officers with and without stock goes on its own line, and box 1 of a received partnership K-1 on that K-1's screen.
- Form 1065: capital gains of Schedule K lines 8 and 9a go where Drake takes them, and what no entry carries is named. Partners' contributions are
  split into cash and property. Legal fees of a rental property are entered.
- The note on Form 8962 line 7 gives the amounts of both programs, and the card says that the amounts of Form 1095-A are in Drake when only names
  or dates are open.

### Fixed

- Form 1120-S: Schedule K was allocated wrongly when there was more than one shareholder. The ownership percentage stood in the box for the officer's
  stock, so Drake gave everything to one shareholder. The shares of every shareholder are entered now. When only percentages are known, they are
  entered as whole numbers in the same ratio and named.
- Form 1120-S: nondeductible expenses reach the Schedule K-1 of every shareholder. They could stand on the last shareholder's Schedule K-1 only. The
  disallowed part of meals has its own entry in Drake.
- Form 1120-S: a shareholder's beginning basis that UpTax does not know is always named.
- Form 1120-S: a dated change of ownership uses UpTax's weighted share of the year. Basis, officers and loans go to the shareholder by TIN and whole
  name. What fits no shareholder is named.
- Form 1065: the details of deductions that UpTax moved to Form 8825 are left out together with the deductions, and named.
- Form 1040, second send of a return: rental expenses are not deducted twice, benefits without a form move to the owner of the form that came later,
  K-1 other income stays with its person, and a rollover that UpTax no longer taxes loses its mark.
- Form 1040, second send of a return: a saved K-1 other income row goes only when UpTax's own list of Schedules K-1 says so; other income the
  preparer typed, and income that moves to the other person, are named. Rollovers of the same amount are told apart by their payer.
- The fill report of a send lists every note, also those about no single item of the return, such as a rental without its days.
- A direct rollover that UpTax taxes is marked as taxable in Drake.
- K-1 box 13 lines with one code are entered as one row.
- A sale that is not in Drake says why on its own line, also when a statement prints it twice.
- Forms 1120, 1120-S and 1065: Drake depreciates twelve months also in a short tax year. The amount UpTax prorated is entered as the override,
  without the section 179 election, or the asset is named. An asset counts as placed this year when its date is in the tax period.
- Forms 1120 and 1065: depreciation in the cost of goods sold is no longer counted twice.
- Form 1120: entertainment that UpTax held from the deduction goes to the nondeductible line. A listed asset without evidence of business use is
  named, and entered only when it is sold or fully depreciated. Preferred stock is read under both of its names.
- Form 1065: page 1 deductions that UpTax already moved to Form 8825 are no longer deducted a second time; they are held and named.
- Form 1099-MISC: a printed property address or a description of box 3 no longer stops the statement; the text is named.
- Form 1099-R with a blank box 2a went to Drake as taxable 0. The taxable amount UpTax uses is entered and named.
- Section 1256 contracts from several Forms 1099-B are entered when each account of Form 6781 is exactly one statement.
- The qualified business loss of an S corporation K-1 that is held only for its participation or basis is entered.
- Partnership K-1 box 13 codes V, AC and X are entered when UpTax deducts the whole amount; otherwise they are named.
- Opening the imported return: a key pressed by somebody else while Drake's Open/Create window is open landed in its search box and stopped the
  opening. The box is now cleared and the client ID typed again, at most three times. When it still fails, the card says so in words.
- When the return is not opened, UpTax closes the Open/Create window it opened, and only that one. Left open, it stopped the next send.
- When the list of Drake's Open/Create window stays empty, as it can soon after a sign-in, UpTax closes the window and opens it once more.
- Drake's question whether to create the client is answered No when it names exactly the ID UpTax entered. Every other question stays for the
  preparer.
- Drake's main window is read in one pass before a client is created and before Drake is closed, so that a slow Drake no longer uses up the 45
  seconds.

### Changed or removed

- Sample data in the app page and examples in comments replaced; demo pictures removed. The app does not use them.
- Supported forms and tax years are unchanged. Every Send button of 0.2.119 stays.
- CCH and TaxWise: their own files are the published ones. In some files of ATX, CrossLink, Lacerte, ProSeries and TaxAct only comments or one line
  of a document changed. The transfer check that all programs share has the new sentence for nonprofit returns; it is used for Drake only.

### Preservation and validation

- Compared file by file with the installer of 0.2.119: of its 3,920 files only the 17 with the demo pictures are left out. 28 changed and 3 were added,
  each with a reviewed reason. Compared with 0.2.118 as well: the same 17 left out, 33 changed, 3 added.
- Drake importer tests: 11,331 of 11,331 passed. Desktop tests: 2,004 passed, 5 skipped, 1 failed: the Lacerte test that needs a Lacerte file which
  is not on the test computer. TaxAct tests: 771 passed, 2 skipped. TaxWise tests: 152 of 152.
- ATX and Lacerte, where only comments changed: of the 35 ATX tests that were run, 28 passed, 2 need a file that is not on the test computer and 5
  failed, the same 5 as with the source of 0.2.119. Of the 511 Lacerte tests that were run, 505 passed, 2 were skipped and 4 failed, because they need
  Lacerte files that are not on the test computer.
- 78 business returns and 495 individual returns were sent again, without Drake, over a file of 0.2.118. Nothing was entered twice, and none was
  refused.
- Sent live to Drake 2026 with a build of the same program code and compared with UpTax: 8 first sends, and 4 second sends into the same, already calculated client. After
  the second send all totals and the number of values were the same as after the first. On the printed Schedules K-1 of two S corporations (two and
  three shareholders) nondeductible expenses, business income and distributions per shareholder are as in UpTax, apart from $1 rounding. One
  partnership and one return with Form 1095-A match apart from rounding and the late payment penalty.
- The four window checks (progress card, questions before a send, review of a held return, update) passed on a build of the same program code. This
  package starts and shows its window. The test computer had no connection for it, so the check ended at the update screen.
- Installed silently on a second Windows computer over the published 0.2.119, without errors: all 3,552 installed files are the built ones, the app
  opens signed in, and its data is kept.
- Not tested: the automatic update from 0.2.119 (only possible after publishing), and a first installation on an empty computer.

### Upgrade steps

- Install over 0.2.119 or an older version, or let the updater do it.
- Form 1120-S returns with more than one shareholder that were sent with 0.2.118 or 0.2.119: send them again. If something was typed into the Drake
  return, the new send is refused: enter each shareholder's shares in "Shares at start of year" on the K1E screen, calculate again, and check box 16,
  code C, of every Schedule K-1.
- Form 1120-S returns that were sent with 0.2.117 or older: a new send is refused once, because those versions kept no copy of what they sent. If
  nothing was typed into the return that is needed, delete it in Drake and send again. Otherwise enter each shareholder's shares as above, empty
  UpTax's amounts from "Investment income", "Section 199A income" and "Section 199A W-2 wages" (screen K, tab "Other Information") and calculate
  again. Where you typed an adjustment of your own into such a box, take out only UpTax's part.

### Known limitations

- Form 1120-S: the difference in section 199A W-2 wages is named, not entered. The code that enters it is switched off until Drake has shown how it
  counts.
- Drake 2026 still takes Form 8962 line 7 from the table of 2025 for incomes between 100% and 400% of the poverty line. The Form 1095-A is
  entered, and the card names the difference with both amounts.
- A policy shared with somebody outside the return (Form 8962 Part IV) is not entered.
- On returns with several hundred stock sales the import can take some minutes longer before the return opens in Drake.
- Partnership returns (Form 1065) with distributions: Drake shows them in each partner's capital account, but Schedule K line 19a and box 19 of the
  Schedules K-1 stay empty. Enter them in Drake. This is the same in earlier versions.
- The limitations of 0.2.119 and 0.2.118 still apply.

## v0.2.119 - 2026-12-29 (Published)

Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.119
Published as Latest on 2026-12-29 at the user's direction after the release gate passed (rerun immediately before promotion).
Draft and published assets verified byte-identical to the tested build (EXE SHA-256
610c9d1abf9ea542d8f6cf75ec2e24a3543b742a4375cf649bdd088f153d6ba7).

Previous production release: **v0.2.118** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.118, source
`304b6f9a39856d457a83d7143411fae8717cc288`, installer SHA-256 `a4819513160a21feb195332a3ce1889aacd0c1fe18b6932cc3ef07bd0a4710b0`).
Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.119-taxact`, baseline
`304b6f9a39856d457a83d7143411fae8717cc288`; candidate `46051a9788f28c4fdbfeed3cb921e8ba64f4a12d`. This release contains the whole of
0.2.118. All changes are for Send to TaxAct 2026. Built with `desktop/electron-builder.release-02119.cjs`.

### Added

- After a Form 1040 send, UpTax asks whether the taxpayer and the spouse are U.S. citizens or allowed to work in the U.S., when UpTax has no
  answer to this question.

### Fixed

- Form 1040: the question whether the taxpayer and the spouse are U.S. citizens or allowed to work in the U.S. was answered Yes when UpTax had
  no answer. It is now entered only from UpTax's own answer. Without one the box stays empty and UpTax asks you to answer it in TaxAct.
- An answer to this question that UpTax has and the send entered was also listed as a value without a place.

### Changed or removed

- **Send to TaxAct takes every return** of Form 1040, 1065, 1120 and 1120-S, tax year 2026. 0.2.115 to 0.2.118 took test returns only (names
  starting with ZZ, made-up tax IDs). The return is saved in TaxAct on this computer. Nothing is filed, printed or sent from TaxAct.
- Removed: the automatic Yes to the citizen question of Form 1040.

### Preservation and validation

- Packaged files against the published 0.2.118: 3,920 before and now; 0 missing, 0 added, 8 changed (the program file, the app archive, its
  `package.json`, and five files of Send to TaxAct). The page, the Drake importer and every other tax program are byte-identical.
- Installer `UpTax-Setup-0.2.119.exe`: 195036563 bytes, SHA-256 `610c9d1abf9ea542d8f6cf75ec2e24a3543b742a4375cf649bdd088f153d6ba7`.
- Installed silently over the published 0.2.118 and into an empty folder: every installed file is the packaged one. The installed app starts
  and its updater reads the public feed.
- Tests: desktop 1,949 of 1,956 (7 skipped), Send to TaxAct 771 of 773 (2 skipped), release tools 19 of 19; none failed.
- Sent live to TaxAct 2026 (Evaluation Edition, made-up returns, saved only) with the packaged program: Form 1040 with an ordinary client name
  259 of 259 values read back (green), 1120-S 304 of 304, 1120 330 of 330 and 1065 307 of 308. The three business returns are orange, because
  the totals in the made-up data do not add up; the one value of the 1065 is an answer TaxAct works out itself.

### Upgrade steps

- UpTax 0.2.118 offers the update by itself. Or download the installer below, close UpTax completely and run it.
- Nothing has to be set up again.

### Known limitations

- Check every return in TaxAct before you use it. Green means that every value UpTax sent is in TaxAct and that the totals agree; orange comes
  with a list of what to look at.
- Sending a return again replaces the copy UpTax saved in TaxAct before, with everything typed into it since. The replaced file is kept in the
  folder of that send on this computer.
- A rental, farm rental or Schedule K-1 counts as not sold this year unless UpTax shows its sale, as in UpTax's own figures.
- Send to TaxAct works in the TaxAct program with automated steps. Check that your TaxAct licence allows this before you use it.

Not checked:

- A purchased edition of TaxAct 2026, and a second computer.
- Child tax credit with an open citizen question: with made-up SSNs TaxAct gives no such credit.
- The automatic update from 0.2.118 to its end (it can only be tried after publishing).
- `./run-tests.sh` as a whole and the suites of Drake, ProSeries, Lacerte, CCH, ATX, TaxWise, CrossLink, Sigma, OLT Pro and ProConnect: no file
  of theirs changed since 0.2.118.
- The installer is not signed, like 0.2.118.

## v0.2.118 - 2026-12-29 (Published)

Previous: v0.2.117. This release: v0.2.118.

Previous production release: **v0.2.117** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.117, source
`d0b00440aef2ac7cd8a44b59f520d231903d34b2`, installer SHA-256 `cf1fc6d73fbc04a21f76c4f640a518c6d2c11970e8938125c97db26cb2c06c53`).
Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.118-drakefacts`, baseline
`d0b00440aef2ac7cd8a44b59f520d231903d34b2`; candidate `304b6f9a39856d457a83d7143411fae8717cc288`. This release contains the whole of
0.2.117, of 0.2.116 (Send to TaxWise 2025 and 2026) and of 0.2.115 (Send to TaxAct). All changes are for Drake, tax year 2026: Forms 1040, 1120-S, 1120 and 1065, and the
result card. Built with `desktop/electron-builder.release-02118.cjs`.

### Added

- Business returns are calculated in Drake after the import, and their totals are compared with UpTax. Compared are total income on all three
  forms, the income or loss of Schedule K line 18 on Form 1120-S, and taxable income, total tax and balance due on Form 1120.
- The card lists every line of a business return that was not compared, with UpTax's amount and the reason, under "Not compared: check these in
  Drake". With such a line the card never says that Drake matches UpTax. Lines that Drake's results window never shows have their own list,
  "Not in Drake's results window: see the form in Drake"; they do not hold the match back.
- Form 1065 is also compared by ordinary business income. The headline says when lines with amounts are not in Drake's results window ("Drake's
  totals match UpTax"), and "Nothing to compare" when that window shows only zeros.
- The bottom line of a business return may be up to $3 apart when whole-dollar entries explain it. The card then says "rounding". A larger
  difference is a difference.
- When Drake shows an unknown window or an unknown results layout after Calculate, UpTax stops waiting, says so and leaves the window as it is.
- The card names each property tax bill that UpTax does not count, with its amount and the reason. A bill that can repeat a tax already on
  the return says so.
- The card names closing statements (points, prepaid interest, property tax, a sale) and worksheets that hold an amount which is not on the
  return.
- Business returns: every empty basic fact is named (for example accounting method, activity code, incorporation date, S election, address,
  partners' address and kind), also that a Form 1065 state return is not transferred. Totals that came without their parts are named with the
  amount: cost of goods sold, Schedule K line 2, Schedule M-2. So is partners' capital that the partners do not give.
- W-2 salary deferrals over the yearly limit, which UpTax taxes on Form 1040 line 1h, are entered on screen 3 ("Excess elective
  deferral/Strike benefits") for the taxpayer or the spouse. When UpTax does not say whose they are, they are named and not entered. Any other
  part of line 1h without a source is named with its amount.
- The printed totals of a broker statement that UpTax read only in part are entered on Form 8949, each checked against its own statement. A
  total that the statement does not prove is named with box, amounts, gain and reason.
- The card names one payment that the same payer reports on a Form 1099-NEC and on a Form 1099-MISC when UpTax counts both.
- When totals of broker sales were not entered and their gain or loss is the difference in AGI, or can be a part of it, the card says so with
  proceeds, basis, gain and reason.
- The card shows in a block of its own which broker sales, or which statement total, of an earlier send were cleared in Drake and what is there
  now. It is information only and no longer counts as an item to answer. When nothing else is open, the headline says that all values were
  imported.
- When Drake's totals were not compared with UpTax, the card says why and what to do next, and `desktop.log` has the reason as a code.

### Fixed

- A saved Drake business return with entries of the preparer is no longer replaced. The import of a business return is not a merge: until now a
  second send replaced the saved return as a whole, and only the backup kept what was typed. Now UpTax refuses before anything is written,
  unless the saved return is a new client or holds exactly what an earlier send wrote. A return that was only opened or calculated in Drake is
  accepted.
- Forms 1120 and 1065: meals go into Drake's 50% box with their total. Before, the deducted half was entered there and Drake halved it again.
- Form 1120-S: investment income (Schedule K line 17a), section 199A income and section 199A W-2 wages are no longer entered. Drake calculates
  all three and added the entered amounts to its own, so they were counted twice. When UpTax's amount differs from what Drake calculates from
  the entries, the card names both amounts.
- Form 1120-S: a shareholder's percentage keeps its decimals.
- Form 1120: an advertising row of the other-deductions statement no longer replaces the advertising line.
- Form 1120-S: the worksheets of other deductions and of Form 1125-A line 5 are entered also when rounding leaves them a dollar off or when
  they have more than 14 rows.
- A row that takes an amount back out of a deduction keeps its exact amount and its words.
- Cost of goods sold whose parts do not give its total is entered as the total, and both amounts are named.
- Depreciation without matching assets is entered: on Form 1065 on screen DED, on Form 1120 on screen 7 (Form 4562 line 16).
- Form 1065: the other expenses of a rental property are entered.
- A second send never leaves the single sales of a broker statement and its printed total together in Drake. The entries of the earlier send
  are cleared only when every one is exactly what that send entered; otherwise they stay, the new ones are not entered, and both are named.
- A second send of a statement total whose broker address is missing in UpTax no longer stops the import; the saved address stays.
- Another amount that is already saved in the excess deferral field is kept, and both amounts are named.
- The interest of a broker statement whose original UpTax could not prepare is entered when Schedule B and line 2b count it exactly once. A
  box that no line of UpTax counts, and interest that can also be in another statement, stay out and are named with the reason. Without a
  spouse on the return the interest is the taxpayer's.
- The interest and dividends of a broker statement whose broker name is printed on two lines are entered.
- A finished Drake sign-in is seen quickly, also while Drake is busy after it. When UpTax could not see whether Drake was signed in, the card
  and the log say that with codes of their own, instead of asking for a sign-in that may be done.
- The imported return is opened after one look through Drake's windows, so that a busy Drake does not use up the time for it. It is refused as
  before when a dialog or another return is open in Drake.
- On a second send a statement total is entered beside or instead of the single sales of an earlier send only when each of those sales is
  proven to be from that send. Otherwise the total is held and named, and the saved entries stay. The single sales and the rest of a statement
  are not entered beside a printed total that the preparer renamed.
- The notes that say a statement total was entered go away for each box whose total is held.
- The note about an open part of line 1h names the profit of a foreign business as a possible cause when the return has foreign
  self-employment income.
- A new Form 1120 client can be created in Drake 2026. UpTax did not know the name of Drake's C corporation button and stopped before anything
  was created.

### Changed or removed

- Removed: none. Supported forms and tax years are unchanged. Every Send button, form and tax year of 0.2.117 stays.
- ProSeries, Lacerte, CCH, ATX, CrossLink, TaxWise and TaxAct: no packaged file changed. The bundled page is that of 0.2.117.
- Not included: the other newer commits on the source repository's master branch, as in 0.2.117. Only the change of line 17a of Form 1120-S was taken from it.

### Preservation and validation

- The published source of 0.2.117 is an ancestor of this release.
- Packaged files against the published 0.2.117: 3,916 before, 3,920 now; 0 missing, 16 changed, 4 added, each with a reviewed reason. The 18
  embedded Drake layouts, all ProSeries mapping keys and every file of the other tax programs are the same. In the Form 1120-S mapping list three
  entries changed from entered to calculated by Drake: investment income, section 199A income and section 199A W-2 wages.
- Drake importer 10,758 tests: all pass, 166 of them only in a process of their own (Drake 2025 and 2026 files cannot be loaded together).
  Desktop 1,959 tests: 1,953 pass, 5 skipped (they need CCH), 1 fails (a Lacerte test; Lacerte is not installed on the build PC). One CCH
  test ("element identity: two separate lookups") was left out. Release tools: 19 of 19.
- TaxAct 770 of 772 (2 skipped), TaxWise 152 of 152, Sigma 31 of 31. The suites of ProSeries, Lacerte, CCH, ATX, CrossLink, OLT Pro and
  ProConnect were not run for this version, because none of their packaged files changed. `./run-tests.sh` was not run as a whole.
- The window checks of the progress card, the missing-facts pop-up, the dependent review and the updater pass on the package, and the
  packaged app starts. The installer is not signed, like 0.2.117.
- The checks with synthetic Drake windows (slow opening, lost confirmation) passed on an earlier local commit; the code that opens Drake is
  the same.
- Sent live to Drake 2026 with this build: one Form 1120-S. On Drake's printed forms Schedule K line 17a, the section 199A income and the
  W-2 wages are right, and the compared totals match. Fourteen business returns and twelve Form 1040 returns were sent with earlier local builds of
  the same Drake work.
- Installed silently on a second Windows PC over the published 0.2.117: all 3,569 files are those of the package, the app passes its update check and
  opens signed in, and its data folder was kept.
- Not tested: the automatic update from 0.2.117; TaxAct and TaxWise live with this version; the refusal after an entry typed by hand, live in Drake (it is
  tested with Drake's own file layout).

### Upgrade steps

- Install over 0.2.117, or let the updater do it.
- **Business returns sent to Drake with an earlier version are refused once on the next send**, because those versions kept no copy of what they
  sent. If nothing was typed into the return that is needed, delete that return in Drake and send again. Otherwise keep it and enter the
  changes from UpTax by hand. Form 1040 returns are not affected.
- **Form 1120-S returns that an earlier version sent for 2026 can hold investment income, section 199A income and section 199A W-2 wages twice.**
  Sending again is refused for them (see above). Empty UpTax's amounts from the three boxes "Investment income", "Section 199A income" and
  "Section 199A W-2 wages" in Drake by hand (screen K, tab "Other Information") and calculate again. Where you typed an adjustment of your own
  into a box, take out only UpTax's part. Or, only if nothing was typed into the return, delete it in Drake and send again.

### Known limitations

- Business returns are not merged. After a change by the preparer in Drake, a new send is refused; the changes from UpTax are entered by hand.
- Not compared, only listed on the card: total deductions, distributions, total assets and Schedule M-2 (Drake's results window does not show
  them); a refund of Form 1120, because none was seen in Drake yet; Schedule K of Form 1065;
  the owners' shares (Schedules K-1). Forms 990 and 1041 are not compared.
- When Drake's Recent Returns window does not answer in time, the send stops before anything is written (DRAKE_CLOSE_HOME_TIMEOUT). Look
  at Drake and send again.
- The officer compensation of a Form 1120 without the officers' names is named on the card, not entered.
- Entries of an earlier send that give way are blanked, not deleted: empty Form 8949 records stay in the Drake return.
- A Form 8949 total entered without its lots needs the broker statement attached to the return.
- The new notes are on the result card on this PC only; the result on the UpTax web page does not have them.
- A broker with a foreign address gets no broker tab in Drake. On a second send its statement total is therefore held and named each time.
- When the preparer renamed a plain statement total in Drake and UpTax's amount of it changes later, the new total is entered beside the renamed
  one. This was found in the code and not tested.
- The limitations of 0.2.117, 0.2.116, 0.2.115 and 0.2.114 below still apply, except that business returns are now calculated and compared in Drake
  and are no longer replaced without a check.

## v0.2.117 - 2026-12-28 (Published)

Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.117
Published as Latest on 2026-12-28 at the user's direction after the release gate passed (rerun immediately before promotion).
Draft assets verified byte-identical to the tested build (EXE SHA-256
cf1fc6d73fbc04a21f76c4f640a518c6d2c11970e8938125c97db26cb2c06c53). The automatic update from 0.2.116 was not tried.

Previous production release: **v0.2.116** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.116, source
`581842a5681484b72e7d4c37dbb800b7b887f29e`, installer SHA-256 `8790b0ceb5f6d0b86cbb945d4c23bcfb8b90c496cff3b49975ecf5a63e2f02a6`).
Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.117`, baseline
`581842a5681484b72e7d4c37dbb800b7b887f29e`; candidate `d0b00440aef2ac7cd8a44b59f520d231903d34b2`. This release contains the whole of
0.2.116. Built with `desktop/electron-builder.release-02117.cjs`.

### Added

- None.

### Fixed

- The line "Test returns only: ..." no longer stands under the Send to TaxAct button.

### Changed or removed

- Removed: only that line. Supported forms, tax years and mappings are unchanged.
- Send to TaxAct still takes test returns only (ZZ names and made-up tax IDs). Any other return is refused before TaxAct is touched, and the
  message of the send says why.
- No file of any tax program and no page file changed. The Drake importer is the published one, byte for byte.

### Preservation and validation

- The published source of 0.2.116 is an ancestor of this release.
- Desktop 1,899 tests: 1,892 pass, 7 skipped. Release tools 19 of 19. The suites of the tax programs were not run again, because none of their
  files changed. `./run-tests.sh` was not run as a whole.
- Packaged files against the published 0.2.116: 3,916 before and now; 0 missing, 0 added, 4 changed (the program file, the app archive,
  `preload.js`, `package.json`), no mapping entry removed.
- Installer `UpTax-Setup-0.2.117.exe`: 194974684 bytes, SHA-256 `cf1fc6d73fbc04a21f76c4f640a518c6d2c11970e8938125c97db26cb2c06c53`. It is not signed, like 0.2.116.
- Installed silently over the published 0.2.116: every installed file is the packaged one. In the installed app the line is gone on returns of all
  four types, and a return that is not a test return is refused before TaxAct is touched. The automatic update itself can only be tried after
  publishing.

### Upgrade steps

- None: install over 0.2.116, or let the updater do it.

### Known limitations

- The button does not say that only test returns are accepted; a preparer learns it from the message after pressing it.
- The limitations of 0.2.116 below still apply.

## v0.2.116 - 2026-12-28 (Published)

Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.116
Published as Latest on 2026-12-28 at the user's direction after the release gate passed (rerun immediately before promotion).
Draft and published assets verified byte-identical to the tested build (EXE SHA-256
8790b0ceb5f6d0b86cbb945d4c23bcfb8b90c496cff3b49975ecf5a63e2f02a6). The automatic update from 0.2.115 was not tried.

Previous production release: **v0.2.115** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.115, source
`05ec9584cdd9d97288c87b3280351c1daf04502c`, installer SHA-256 `5745a8a74cae5cdc4f14f82d23b6dfdf6af50cefa162d438af12db702219c319`).
Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.116`, baseline
`05ec9584cdd9d97288c87b3280351c1daf04502c`; candidate `581842a5681484b72e7d4c37dbb800b7b887f29e`. This release contains the whole of
0.2.115. The changes are Send to TaxWise for 2025 and 2026, all four forms, and the Send to TaxAct button on every computer. Built with
`desktop/electron-builder.release-02116.cjs`.

### Added

- **Send to TaxWise 2026**, beside TaxWise 2025.
- **Send to TaxWise for Forms 1120 and 1065**, beside Forms 1040 and 1120-S, for both years.
- More reaches TaxWise by itself, for both years: long lists of other deductions, Schedules K-1 without a shareholder type, partner percentages,
  last year's facts, and the loss years of a net operating loss, accounting method, business activity and a sole owner's shares when
  UpTax's review notes state them.
- Form 1040: all state and box 14 rows of a W-2, all states of a 1099-NEC, and the 25% gain of an installment sale are entered.

### Fixed

- **Send to TaxAct is shown on every computer**, also when TaxAct 2026 is not installed; before, the button was missing there. A send without
  TaxAct stops at the first step, says that TaxAct 2026 was not found, and writes nothing.
- 1120-S meals listed row by row, and officer pay without a list of officers from $500,000 of receipts, now reach TaxWise.
- An import no longer waits at the Enter EIN box when TaxWise asks about a deleted return, and closes the open return again when TaxWise
  ignored the first try.

### Changed or removed

- Removed: none.
- A return goes only to the TaxWise of its own tax year. When that TaxWise is not installed, the message names the year. A return without a
  tax year is refused; it is never taken for 2025.
- TaxWise is found wherever it is installed: also by desktop and Start menu shortcuts, under another brand name, and by a short search of the
  drives.
- Send to TaxAct still takes test returns only (ZZ names and made-up tax IDs), tax year 2026 only. Its converter and screen map are those of 0.2.115.
- The bundled page is the page of 0.2.115 with one change: it offers Send to TaxWise for Forms 1120 and 1065 too.
- Drake, ATX, ProSeries, Lacerte, CCH and CrossLink: no file changed. The Drake importer is the published one, byte for byte.
- Not included, although on master: newer commits of colleagues that are not in 0.2.115 either.

### Preservation and validation

- The published source of 0.2.115 is an ancestor of this release.
- Desktop 1,899 tests: 1,892 pass, 7 skipped. TaxWise converter 148 of 148, its planners 58 of 58. TaxAct 772 tests: 770 pass, 2 skipped.
  Release tools 19 of 19.
- Packaged files against the published 0.2.115: 3,880 before, 3,916 now; 0 missing, 29 changed, 36 added, no mapping entry removed. All
  differences are the program file, the app archive, `main.js`, `preload.js`, `package.json`, the TaxWise and TaxAct send modules, one page file,
  and the TaxWise converter with its planners. The Drake importer, the TaxAct files and the CrossLink files are the same bytes.
- Installer `UpTax-Setup-0.2.116.exe`: 194974700 bytes, SHA-256 `8790b0ceb5f6d0b86cbb945d4c23bcfb8b90c496cff3b49975ecf5a63e2f02a6`. It is not signed, like 0.2.115.
- Installed silently over the published 0.2.115: every installed file is the packaged one. The automatic update itself can only be tried after
  publishing.
- The installed app, started as on a computer without TaxAct: Send to TaxAct stands on returns of all four types, and a send stops at step 1 with
  the message that TaxAct 2026 was not found. Send to CrossLink is still on Form 1040. With this installer a 1040 was sent to TaxWise 2026
  with the button, and an 1120-S was imported into TaxWise 2025 with the installed converter; TaxWise refused no value of the 1120-S.
- The same TaxWise converter files were tested live before in TaxWise 2025 and 2026 (Training user, practice tax IDs) with all four forms.
- A send into TaxAct was not repeated: its converter is that of 0.2.115. The suites of the other tax programs and the Drake importer tests were
  not run again, because none of their files changed. `./run-tests.sh` was not run as a whole.

### Upgrade steps

- None: install over 0.2.115, or let the updater do it.

### Known limitations

- TaxWise holds whole dollars, so some lines differ from UpTax by a dollar or so.
- Some lines of Forms 1120 and 1120-S differ between UpTax and TaxWise 2026; compare the return in TaxWise before using it.
- Send to TaxWise was tested on one computer, in TaxWise's Training user, with practice tax IDs.
- TaxWise must not be used while a send runs.
- The limitations of 0.2.115 below still apply.

## v0.2.115 - 2026-12-28 (Published)

Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.115
Published as Latest on 2026-12-28 at the user's direction after the release gate passed (rerun immediately before promotion).
Draft and published assets verified byte-identical to the tested build (EXE SHA-256
5745a8a74cae5cdc4f14f82d23b6dfdf6af50cefa162d438af12db702219c319). After publishing, the unpacked program of 0.2.114 found the update; it was not installed that way.

Previous production release: **v0.2.114** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.114, source
`e0ab5df73cdf4d5c31f3938b022fa36f1a03af0e`, installer SHA-256 `07efbb1ef418aca5e3f9f4e5b1adda07886d8a7b421179a7e6306d3271469c6a`).
Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.115-taxact`, baseline
`e0ab5df73cdf4d5c31f3938b022fa36f1a03af0e`; candidate `05ec9584cdd9d97288c87b3280351c1daf04502c`. This release contains the whole of
0.2.114. The only change is Send to TaxAct 2026 Professional, for test returns. Built with
`desktop/electron-builder.release-02115.cjs`.

### Added

- **Send to TaxAct**, for Form 1040, 1065, 1120 and 1120-S, tax year 2026, on computers with TaxAct 2026 Professional. UpTax creates the
  return in TaxAct, enters every value, saves it, opens it again and reads every value back. Nothing is filed, printed or signed, and
  UpTax never types a TaxAct password. (ace868739)
- **Test returns only in this version:** every client, spouse, partner and officer name must start with ZZ, and tax IDs must be made up (an
  SSN like 999-99-1234, an EIN like 00-1234567 or 99-9999999). Any other return is refused before TaxAct is touched.
- The result: green when every value is in, reads back and the totals are equal; orange when the return is in TaxAct and a list says what
  to look at; red only when the send stopped. Sending the same return again replaces its earlier copy in TaxAct.
- When TaxAct is closed, UpTax opens it and waits for the preparer to sign in. A Windows notice says when TaxAct waits for something.

### Fixed

- None in the other programs.

### Changed or removed

- Removed: none. Supported forms, tax years and mappings of the other programs are unchanged.
- The bundled page is the page of 0.2.114 with the TaxAct button and window added to one of its files; nothing is taken out. (990a7d62a)
- Drake, ATX, ProSeries, Lacerte, CCH, TaxWise and CrossLink: no file changed. The Drake importer is the published one, byte for byte.
- The package carries a map of TaxAct's own screens (page, question and box names, 57 files, about 2 MB, recorded with made-up returns). It is
  needed to find the boxes and holds no client data. It is not in the source repository; `desktop/scripts/check-taxact-package.cjs` names the
  exact files by checksum.
- Not included, although on master: newer commits of colleagues that are not in 0.2.114 either.

### Preservation and validation

- The published source of 0.2.114 is an ancestor of this release.
- TaxAct suite 772 tests: 770 pass, 2 skipped. Desktop 1,892 tests: 1,885 pass, 7 skipped. Release tools: 19 of 19.
- Packaged files against the published 0.2.114: 3,480 before, 3,880 now; 0 missing, 6 changed (the program file, the app archive, `main.js`,
  `preload.js`, `package.json` and one page file), 400 added, all of them Send to TaxAct. The 18 embedded Drake layouts and all ProSeries
  mapping keys are the same.
- Installer `UpTax-Setup-0.2.115.exe`: 194716848 bytes, SHA-256 `5745a8a74cae5cdc4f14f82d23b6dfdf6af50cefa162d438af12db702219c319`. It is not signed, like 0.2.114.
- Installed silently over the published 0.2.114 and into an empty folder: every installed file is the packaged one. The installed app starts
  and its updater reads the public feed. The automatic update from 0.2.114 itself can only be tried after publishing.
- The page of the package, clicked through in a browser with made-up data: every Send button of 0.2.114 for the four return types, the
  CrossLink window, and Send to TaxAct beside them.
- Sent live to TaxAct 2026 (Evaluation Edition, made-up returns, saved only) with the program of this installer: 1040 259 of 259 values
  read back (green), 1120-S 304 of 304, 1120 330 of 330 and 1065 307 of 308. The three business returns
  are orange, because the totals in the made-up data do not add up; the one value of the 1065 is an answer TaxAct works out itself. A return
  with an ordinary client name was refused before TaxAct was touched.
- Not run again, because none of their files changed: the suites of the other tax programs and the Drake importer tests. `./run-tests.sh` was
  not run as a whole.

### Upgrade steps

- None: install over 0.2.114, or let the updater do it.

### Known limitations

- Send to TaxAct was tested on one computer, with the Evaluation Edition of TaxAct 2026 Professional and made-up returns. It was not tested
  with a paid licence or a network installation.
- Some totals of business returns differ between UpTax and TaxAct; the card lists them.
- When UpTax has no answer to TaxAct's question whether the taxpayer is a U.S. citizen or may work in the U.S., a test send answers Yes. This
  has to change before client returns are allowed.
- TaxAct must not be used while a send runs (about one to three minutes in the tests).
- The limitations of 0.2.114 below still apply.

## v0.2.112 - 2026-12-25 (Published)

Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.112
Published as Latest on 2026-12-25 at the user's direction after the release gate passed (rerun immediately before promotion).
Draft assets verified byte-identical to the tested build (EXE SHA-256
e2555b53cb8373d08082977ea940e10da449d7ba280bdfab929147e00ac9e39c).

Previous production release: **v0.2.109** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.109, source
`7efe5d8effae148947fdc8fe91fdf89f089df570`, installer SHA-256 `24e4dfb9c0064f6b2f42849042db0032e5252ab6d4c1693e37b1c1401c7b2cb5`).
Source: https://github.com/uptaxai/uptax-integrations, branch `release/desktop-0.2.112-drakefacts`, baseline
`7efe5d8effae148947fdc8fe91fdf89f089df570`; candidate `bcad10cf6255c1b509f1a63b6bfb3a4ebec41702`. This release contains the whole of 0.2.109 and of the local builds
0.2.110 and 0.2.111, which were never published. All changes are for Drake; Form 1040, tax year 2026. Built with
`desktop/electron-builder.release-02112.cjs`.

**Update recommended:** with the UpTax files of 2026-12-24 and later, 0.2.109 can leave out interest that UpTax counts.

### Added

- Schedule A line 5a: UpTax's choice of income tax or sales tax and its sales tax amount are entered on screen A, so Drake no longer uses
  its own table. The card says when UpTax's table is not final. (36e15ede4, b505baba5, cc2f8027b)
- Dates of death, a foreign address, the apartment number and a citizenship answer that UpTax states are entered on screen 1. (c373665dd,
  8446a11f8)
- A dependent's student and disability marks, middle name and suffix are entered. A dependent who did not live in the U.S. or paid their
  own support is named. (561405277)
- The owner of a held Form 5498-SA is asked. (5cc9dd932)
- The card names a stock option exercise (Form 3921) that UpTax holds out of the alternative minimum tax, with its amount. (16539938d)
- The card names the self-employment earnings of a partnership K-1 when Drake does not take off the section 179 deduction as UpTax does.
  (f653c2190, 53fc87322)
- While UpTax calculates, the progress card says that you may keep working. The hour it names is for one wait, not for the whole send.
  (667f907a1, 57739b211)
- The send waits up to an hour while UpTax calculates, with a Stop waiting button. (667f907a1)
- A Schedule C that is a specified service business is marked in Drake. (fb1ce2b54)
- The owner of a held statement is asked although its original is not in the file, and the answer enters the statement. (e7acc71cd,
  efbc7cd25)
- Interest that UpTax counts twice is named. (259da0fbf)
- The pop-up asks for estimated tax payments, last year's overpayment applied to this year and losses carried into the year when UpTax
  has none and an amount is likely. (7c79b61d8, 512cb7444, 204424bb2, dd69904fa, 19ca57e4f)
- The SSN question shows what the documents print, and the stop after a wrong SSN says so. (9d608daa6)
- A Form 1095-A for part of the year, with an empty monthly cell or with annual totals only is entered. An empty cell is named with its
  effect. (d6dd4f990, 41faaeb68, 73f56ac14)
- The final card names what Drake 2026 does not calculate yet when the amount accounts for the difference: the 0.5% floor for gifts, the
  limit on itemized deductions in the top bracket, a net operating loss, the state tax of Form 8960, the 6% tax on excess HSA
  contributions and the minimum QBI deduction. (387c80089, 246712e43, e64f7c562, 9decc5256, 8ff6ce488, e3f7ee41f)
- The final card names what UpTax may count twice, what UpTax did not calculate and differences that come from cents. (6bf53d612,
  e5f0add26, 1fb460a3d, ca2237500, 9d513e571, d2ca755bf, c4b938de8, f36f1da64)
- Questions put off in UpTax are asked at the send. (289f73266)

### Fixed

- A care provider whose statement prints no tax ID is entered once, also after the tax ID is added in UpTax. (39aca705e)
- A partnership K-1 whose document has no name is entered once. Before, its interest could be entered twice. (11fdfbedc)
- Child care costs are entered before the employer's part of W-2 box 10, which has its own box. Care that the employer paid in full, or
  that was not paid, is named, and the entered care is compared with Form 2441 line 16. (302ce6da8, c5e78d963, 9701727ca)
- Second send, child care: the employer's part of an earlier send is replaced when UpTax states there is none. Saved care that this send
  does not have is kept and named first on the card. (2011c956b, a9bf15273)
- Second send, Form 1095-A: months and totals in Drake that UpTax does not have are kept and named first on the card. The saved policy is
  found whatever the case of its letters. (cfe607cfd, 1d34e8f7f, 8c062384c)
- Second send, Schedule A line 5a: a saved choice of income tax or sales tax is kept and named first when this send makes none.
  (ce8c04e18, b94eaffeb)
- Second send, service business: a saved mark is cleared and named when UpTax does not treat the business as one. When UpTax's file does
  not say, the mark stays and is named. (df2105466)
- Second send, Form 8960 line 4b: an entry that is exactly the amount of an earlier send is cleared and named when UpTax sends none and
  the item is not open. Any other saved amount stays and is named. (df2105466, 6a8eb48b8)
- "One child" keeps every fact of the removed entry, also a full birth date and this year's answers, and later answers of the same window
  reach the right dependent. A typed number or birth date that tells the two entries apart keeps both. (024a22bca, 64d773019, 5460f6bde,
  ad67a02fa, 4314caaba, 15aaca690)
- The work authorization is not asked when UpTax has the answer. An answer that differs from UpTax's is named once. (01ac7272c)
- A Form 1099-SA offers no joint owner. (5cc9dd932)
- Differences from $3 that cents do not explain are reported, also with 20 or more broker sales; 0.2.109 reported those only above $6. A
  difference is not called rounding when an item left out of Drake can be the reason; only amounts UpTax counts as income can be.
  (c4b938de8, 197ad0c9f, a88539095, 46775d2bb)
- Only amounts of a held statement are shown as money. The card names the state tax of each K-1 of one entity and the Medicare premiums of
  a held SSA-1099. (b9e5df99d, 54b568162)
- Interest of files with UpTax's new source rows is entered again: state fields repeated from a state line, bond premium that Schedule B
  takes off, a payer without an ID, several printed payers, values written in another form and statements without a row. (00acb9a12,
  d84e5b384, d1cf9cb0a, 3b5c73df4, fddb8a5ce, 93c74767a, e76fefb2e)
- A counted 1099 with a blank owner goes to the taxpayer on a return without a spouse. (313d8389a)
- A file UpTax wrote while it was still calculating is refused. (c78d362df)
- Lines that do not add up and items that are not entered give their amounts. (4ce8de940, a9a693806, cf7451499, 5fa916e56)
- A K-1 owner UpTax already has is not asked again, and an unchanged answer starts no recalculation. (840fec2ad)
- A dependent listed twice is asked once, and dependent answers wait until UpTax has built its view. (17064c59f)
- The current state of a large return is read while UpTax still shows an older page of it. (72adc29ea)
- Every form of income that is gone after the answers stops the send. Forms UpTax left out before are named with their amount.
  (a243042c9, 3fe243171)
- Broker sales with negative proceeds, an unreadable date, dates that contradict UpTax's holding term or one detail that differs from the
  statement are entered as UpTax counts them. Counted sales that are not in Drake are named. (6a58d2572, 9a97876e3, 83b7902d9, a594afb9c,
  4d36817b0)
- A state and payer state ID printed as one text are entered in their own fields. (f32c94212)
- The payer address of a 1099-R is entered when only the document has it, also when it ends with a phone number. (dff7abb59, 88a1c9b6e)
- The premium tax credit uses UpTax's poverty line table, and screen 8962 is marked when the filer can be claimed by someone else.
  (bf32570d9, 883b4c401)
- Fewer lines on the card without need: a Form 1040 line only when an amount is not in Drake, and no line for an empty state box.
  (420f41c5c, 58aee0721)
- The loss-year question says that Drake 2026 does not deduct losses of 2018 or later yet. (1497e3942)
- Entered now: broker lines without a sale date, short-term collectibles, the rest of a broker total, forms without a payer name, Form
  6781 with a long broker name, gifts of listed shares, private activity bond amounts of a composite 1099 and foreign wages without an
  owner. (a4fc5f444, 1dda0d2b3, 4df902abc, ebf68168d, 7e7d201c6, 23c82ae89, 45f3f4fa4, 0fe65a65a)
- Schedule A takes state tax of box 14 and of a K-1, medical expenses and mortgage interest shared with a home office. (97fbe839d,
  1f0594508, 83e2aa339)
- Interest goes to the person UpTax states for a business; each counted 1099-INT, a rent counted as business income and Form 8960 with a
  passive K-1 follow UpTax. (711cde7dc, edee11b78, 817108ec6, 609f8686c)
- A repeated state withholding of 0 no longer holds the interest of a composite 1099. K-1 capital gains already in Drake are not asked
  again. (22eef0a2f, fdd6da443, 102d94044)
- The cost of child care reaches the child's entry in Drake, so the credit is no longer lost; a cost that cannot be placed is named.
  (c1bdec34a)
- One line per broker statement instead of one per sale or subtotal; corrected, equal and duplicate statements are named. (b0db07dbe,
  6a4835052, 8551e4b51, 74b51fc3a, 8e63e9a90, 8618625a9, d2aa0b5b7, e3ebfef1e)

### Changed or removed

- Removed: none. Supported forms and tax years are unchanged.
- A file UpTax wrote while it was still calculating is now refused; the send waits for the finished one.
- Not included: 153 newer commits on master that are not in 0.2.109 either.
- ProSeries, Lacerte, CCH, ATX, TaxWise and CrossLink: no file changed. The bundled UI is the one of 0.2.109.

### Preservation and validation

- The published source of 0.2.109 and the source of the local builds 0.2.110 and 0.2.111 are ancestors of this release.
- Packaged files against the published 0.2.109: 3,471 before, 3,477 now; 0 missing, 29 changed and 6 added, each with a reviewed reason.
  The 18 embedded Drake layouts and all ProSeries mapping keys are the same.
- Importer 9,991 tests: all pass, 92 of them only in a process of their own (Drake 2025 and 2026 files cannot be loaded together); run on
  `67009f8f1`, whose integrations are identical to this release. Desktop 1,749 tests: 1,743 pass, 5 skipped (they need CCH), 1 fails
  (Lacerte is not installed on the build PC; known failure, accepted by the owner for this release). One CCH test ("element identity: two separate lookups") was left out. Release tools: 19 of
  19.
- 78 returns that UpTax calculated again on 2026-12-25 were planned offline: all 78 are accepted and nothing that 0.2.111 enters is missing.
- The window checks of the progress card, the missing-facts pop-up, the dependent review and the updater pass on the package, and the
  packaged app starts.
- Not run again: the Windows harness with synthetic Drake windows (40 of 40 for 0.2.109) and the ProSeries, TaxWise, CrossLink and Sigma
  suites (last run for 0.2.108, with one ProSeries failure: two export fields that are not on its list). None of their files changed.
- Installed over an earlier local build: 3,134 of 3,134 installed files are those of the installer, and the app started twice. The automatic
  update from 0.2.109 was not tested. The installer is not signed, like 0.2.109.
- Nine returns were sent to Drake 2026 with the installed app and calculated there. Eight match UpTax on adjusted gross income, taxable
  income and total tax, apart from whole-dollar rounding; the balance due can differ by Drake's own underpayment penalty. In one the total
  tax is equal and the adjusted gross income is $2 lower, because a small interest amount of a corrected statement is held.

### Upgrade steps

- None: install over 0.2.109, or let the updater do it.

### Known limitations

- Drake's underpayment penalty (Form 2210) is a few percent lower than UpTax's.
- No return with a date of death, a foreign address, a citizenship answer, or care paid in full by the employer has been sent to Drake with
  these changes. They were tested with synthetic files only.
- Second send: a date of death, "in care of" or apartment number of an earlier send stays in Drake without a note when this send has none.
- Second send: when the import has to start again, the note on an open Form 8960 line 4b item can say twice that the saved amount was kept.
- A rental loss can be missing in Drake when the rental has no activity type.
- UpTax's changes of 2026-12-24 for Puerto Rico wages, section 409A income, household unemployment tax, car loan interest, tips and home
  day care are not handled yet, so these amounts can differ in Drake.
- The pop-up does not ask yet about a stock option exercise that UpTax holds; only the card names it.
- Interest of a statement that is marked corrected can be held out of Drake.
- Child care that the employer paid, and a second send with changed child care details, are covered by automated tests only.
- The result card can call a difference of a few dollars rounding although a held item of the same amount is in the list below it.
- "One child" joins an entry with only an age and one with only a birth year when they are one year apart, without naming it: check the birth date.
- The limitations of 0.2.109, 0.2.108 and 0.2.107 still apply.

## v0.2.106 - 2026-12-23 (Published)

Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.106
Published as Latest on 2026-12-23 at the user's direction after the release gate passed (rerun immediately before promotion).
Downloaded published assets verified byte-identical to the tested build (EXE SHA-256
b1fed137f5bd5e5a01dab2d4d3fd38d0e858401d3b246ce154e38fa0b2c4725e).

Previous production release: **v0.2.105** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.105, release id 494448879)
Source: https://github.com/uptaxai/uptax-integrations, baseline `629360bca7fdcde4971bc2c4983dec5788903207`, candidate `22f3146be910b798a324923d27749ef5ff156665` (branch `release/desktop-0.2.106`). Bundled UI: uptax-frontend `470e22a9`, unchanged.

### Added

- **Send to TaxWise is always offered** (Form 1040 and 1120-S). TaxWise 2025 is found wherever it is installed. When it is not found, the send stops at the first step, says so, and writes nothing.

### Fixed

- **Send to CrossLink finds CrossLink 2027 wherever it is installed**, not only in C:\xlink27 or D:\xlink27.

### Changed or removed

- None removed. No mapping, form or tax-year coverage changed.

### Preservation and validation

- The published 0.2.105 source is an ancestor of the candidate. Compared with the published 0.2.105 installer, only the executable, the app archive (main process, package file, two TaxWise libraries) and two CrossLink file-import scripts differ; every other file, including the bundled UI, importer and all mappings, is identical.
- Passed: desktop tests (673 of 679, 6 skipped), CrossLink 65, TaxWise 18, release gate 19, packaged-asset and updater-window checks, and install of 0.2.105 followed by an upgrade to this build with the app opened and closed.
- ./run-tests.sh: 580 suites passed, 152 failed. 141 of the failures were rerun on the published 0.2.105 source and fail there too; the other 11 are Python suites (10 Drake Online, 1 CCH metadata discovery) that cannot run without Python, in code this release does not change. They are recorded as skipped at the release owner's direction, not as passes.
- Not performed: a send to TaxWise or CrossLink with this build.

### Upgrade steps

- Existing installations receive this release through the update prompt: choose Download update, then Install and reopen.

### Known limitations

- A full send to a TaxWise or CrossLink installation outside the usual folder has not been tried.

## v0.2.104 - 2026-12-22 (Published)

Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.104
Published as Latest on 2026-12-22 at the user's direction after the release gate passed (rerun immediately before promotion).
Draft and published assets verified byte-identical to the tested build (EXE SHA-256
46a4ee54b638339e751eb6360777e1c94ba0d5345142c1b1655dd7d669186828); the public latest.yml matches.

Previous production release: **v0.2.103** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.103, release id 491511138)
Source: https://github.com/uptaxai/uptax-integrations, baseline `036165875e6c1f6720f0b478e45c4add6e3a6b60`, candidate
`37a43f5eaefe7d573e996b6a7a59b9f789debc61` (branch `release/desktop-0.2.104`). Installer SHA-256
`46a4ee54b638339e751eb6360777e1c94ba0d5345142c1b1655dd7d669186828`. Bundled UI rebuilt from uptax-frontend `470e22a9`
(the 0.2.103 UI `48bff341` plus the Send to CrossLink dialog stages).

This release adds the CrossLink 2027 file import on top of 0.2.103. Everything else ships byte-identical to 0.2.103.

### Added

- **Send to CrossLink by file import** (Form 1040, tax year 2026, CrossLink 2027). UpTax checks that CrossLink is open and signed in,
  brings it to the front, writes the return straight into CrossLink's live 1040 Returns list with CrossLink's own record writer
  (no typing into CrossLink's screens), then opens the new return so CrossLink calculates it, and shows the calculated result.
  About 15 seconds a return. Nothing is saved, transmitted, queued or e-filed: the return stays open and unsaved (ProForma) for review.
  A return with the same SSN and filing status is replaced.
- **Send to CrossLink dialog stages:** Prepare return, Check CrossLink, Add to CrossLink, Open and calculate.
- **Review notes** for differences CrossLink 2027.001 cannot reproduce and for data UpTax does not hold.

### Fixed

- CrossLink calculates an imported return on first open as if every value had been typed.
- Schedule A line 8a kept only one of several Forms 1098: each 1098 has its own row; UpTax's Pub 936 $750,000 limit is applied per
  loan; a 1098 linked to a rental property stays on Schedule E.
- K-1 income was missing from Schedule 1 line 5: Schedule E page 2 is attached.
- The 1099-INT bond premium was subtracted twice from interest.
- Form 1116 was blanked and hidden by CrossLink: 1099-DIV foreign tax now reaches Form 1116 with a country ("OC" when UpTax has none,
  with a review note), the passive category, UpTax's foreign share of boxes 1a and 1b and lines 3a, 3d and 3e.
- QBI deduction missing when a Schedule C has no business description (a flagged placeholder lets CrossLink compute it).

### Changed or removed

- Send to CrossLink writes the **live** 1040 Returns list (previously it typed into a Training return). The previous screen driver
  remains available with `UPTAX_CROSSLINK_METHOD=screen`.
- Send to CrossLink needs CrossLink 2027 open and signed in; it never types into CrossLink's sign-in boxes and stops with a message
  when CrossLink asks for a sign-in, shows a message box, or another return with unsaved changes is open.
- No change to Drake, ProSeries, Lacerte, CCH, ATX or TaxWise behaviour, mappings or bundled files.

### Preservation and validation

- Source: the 0.2.103 source commit is an ancestor of the candidate; the complete diff (desktop CrossLink import and preload progress
  table, CrossLink converter / file import / driver, tests, version, release profile, changelog) was reviewed: no removals, reverts or
  changes outside CrossLink.
- Packaged payload vs. the published 0.2.103 installer: 23 differences, all reviewed (UpTax.exe and app.asar rebuilt; the desktop
  CrossLink import, package version and preload; 3 changed and 7 added CrossLink bridge files; the rebuilt UI bundle, whose two
  renamed chunks are identical apart from chunk names). Every other file, including all Drake, ProSeries, Lacerte, CCH, ATX and TaxWise
  mappings and bridges and the importer, is byte-identical to 0.2.103.
- Tests: desktop `npm test` 664 passed, 0 failed, 6 skipped; CrossLink `node --test` 58/58; release tools 19/19; `npm run release:check`
  passed; `npm run test:updates:windows` passed. `./run-tests.sh`: 557 suites passed, every suite this release touches passed;
  174 suites outside this release could not run here (no Python, Lacerte not installed, producer checkouts not configured) and were
  skipped as irrelevant to this release. They are not counted as passes.
- Install/update: on the release operator's machine the published 0.2.103 installed and opened; the 0.2.104 installer upgraded it in
  place (one installation, version 0.2.104, installed files equal to the built payload) and opened with no update prompt. An end-to-end
  automatic update from an HTTPS staging feed was not performed; the updater and installer settings are unchanged from 0.2.103.
- CrossLink 2027.001: four synthetic/test-firm returns sent through the desktop code path into the live list and calculated by CrossLink.

### Upgrade steps

- None. CrossLink users keep CrossLink 2027 open and signed in while sending.

### Known limitations

- Imported returns are owned by a fixed CrossLink user unless `UPTAX_CROSSLINK_OWNER` / `UPTAX_CROSSLINK_USERID` are set; taking the
  owner from UpTax is not done yet.
- The file import assumes CrossLink's database has no encryption key (CrossLink's default); offices that set one are not supported yet.
- CrossLink 2027.001 differences (review notes added): net investment income tax left out of Schedule 2 line 21; passive rental losses
  stay unallowed (Form 8582 removed); no 2026 non-itemizer charity deduction; 2025 SALT cap figures and the old 3% itemized
  limitation; no Form 1116 adjustment exception (line 18); whole-dollar rounding of Form 8949 rows.

## v0.2.103 - 2026-12-21 (Published)

Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.103
Published as Latest on 2026-12-21 at the user's direction after the release gate passed. Draft and published assets verified byte-identical to the tested build (EXE SHA-256 8f91eabdbaabc006b8dba75dd8ddd5fc1631757cb63e406107aa395427ee06b3); the public latest.yml matches.


Previous production release: **v0.2.102** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.102, release id 491305509)
Source: https://github.com/uptaxai/uptax-integrations, baseline `7e620e538b051c75432a32a834652a9288ae76e0`, candidate
`036165875e6c1f6720f0b478e45c4add6e3a6b60` (master, merge of PR #466). Installer SHA-256
`8f91eabdbaabc006b8dba75dd8ddd5fc1631757cb63e406107aa395427ee06b3`. Bundled UI unchanged from v0.2.102 (uptax-frontend `48bff341`).

This release adds the Drake 2026 converter/importer on top of 0.2.102. Everything else ships byte-identical to 0.2.102.

### Added

- **Send to Drake for TY2026** (Drake 2026): Form 1040, 1120-S, 1120 and 1065 exports map to Drake 2026 screens. Every
  source value is written and read back from the saved Drake file, held with a reason, or reported as missing from the
  UpTax data or not a Drake input (nothing unaccounted).
- **Drake result popup** in the middle of the screen, in the same format as ProSeries and Lacerte: filled and read back,
  filled with a note, needs you in Drake, missing from UpTax, not a Drake input.
- **Pay-per-return guard.** UpTax answers No to Drake's pay-per-return prompt; before a send could create a new Drake
  client that would use a credit, UpTax asks "Use a Drake pay-per-return credit?" with Cancel as the default.

### Fixed

- **Drake text boxes no longer get mid-word cuts or line breaks.** Values are fitted on one line (line breaks become
  ", ", USPS street abbreviations, names shortened at a word boundary) with a note when shortened; e.g. 1098 lender
  names/addresses and broker names/streets. 27 more Form 8949 rows now land on a large brokerage return.
- **A newly created Drake 2026 client could not be closed** (`DRAKE_NEW_CLIENT_CLOSE_REQUIRED`).

### Changed or removed

- Removed: none. Only the Drake importer (`resources/importer/app`: UpTaxImporter.dll, UpTax.DrakeImporter.Core.dll/.pdb)
  and the desktop app's Drake popup/bridge files changed. ProSeries, Lacerte, ATX, CCH, CrossLink, TaxWise, the bundled
  UI, the .NET runtime and the updater feed ship as in v0.2.102.

### Preservation and validation

- Source: baseline is an ancestor of the candidate; the complete diff (136 files, 0 deleted) is PR #466 only, limited to
  `integrations/drake` and the desktop Drake popup/bridge, version and build config.
- Packaged payload vs. the published v0.2.102 installer (both extracted the same way, `verify-release.mjs` inventories):
  15 differences (UpTax.exe and app.asar for the version/app files, 9 desktop Drake files, 3 importer files), 0 removed
  files, 0 removed JSON leaves. Packaged-asset check passes; all ProSeries/CCH profile hashes equal v0.2.102.
- Tests: `run-tests.sh` on candidate and on the 0.2.102 source on the same PC: the same 172 suites fail on both (Python,
  Lacerte, ATX and Drake 2025 not installed there); the candidate adds 3 passing desktop Drake suites. Desktop `node --test`
  661 pass / 0 fail. Drake .NET: 131 pass, 5 need the licensed Drake 2025 runtime (not on this PC).
- Installed app on Windows: published 0.2.102 upgraded in place to this installer, app starts. Send to Drake of
  synthetic test copies to free Drake practice clients (no pay-per-return credit used): 1040 returns with 732 and 121
  fields written and read back, 0 unaccounted; on screen 0 mismatches, Form 8949 48 of 48 rows.
- Not tested: auto-update download from 0.2.102 through the public feed (verified after publication); business returns
  (1120-S/1120/1065) sent from the app into Drake (converter tests with synthetic fixtures only); e-file.

### Upgrade steps

- None. Installs over 0.2.102; the app offers the update automatically.

### Known limitations

- Drake 2026 Schedule A (screen 301) is "Release Pending" in Drake; those values are held and listed in the popup.
- Values missing from the UpTax export (e.g. blank paid-preparer fields, corrected 1099-B rows, printed sales without
  calculated rows) are listed as "Missing from UpTax" / "Needs you in Drake" and not written.
- Drake is pay-per-return: a send that would create a new Drake client asks before using a credit.

## v0.2.100 - 2026-12-19 (Published)

Previous production release: v0.2.99 (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.99)
Source: https://github.com/uptaxai/uptax-integrations, baseline 62078df2e7b89736563b7a0335b48aef95515cac, candidate 8f7ee1b97e805c1ef9a74ca56244cdc4e04497b3
Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.100
Published as Latest on 2026-12-19 at the user's direction after the release gate passed (all checks passed). Draft assets verified byte-identical to the tested build by GitHub's SHA-256 digests; the public latest.yml matches.

Candidate v0.2.100, source: 8f7ee1b97e805c1ef9a74ca56244cdc4e04497b3 (uptax-integrations branch release/desktop-0.2.98). Bundled UI: uptax-frontend b7448a4e38ae52e19d6959688c054266858f7f30 (unchanged from v0.2.99). Previous production: v0.2.99 (release id 489129497, source 62078df2e7b89736563b7a0335b48aef95515cac). Installer SHA-256 8a020d44c3a3236a40d091810431adc3db5ca44ee1feab9b8b6c9f02d098356f.

Previous production: **v0.2.99** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.99, published
2026-12-19, source `62078df2e7b89736563b7a0335b48aef95515cac`; installer `UpTax-Setup-0.2.99.exe`, SHA-256
`0020595768fff70084f9f560288ee3700c7218dcebaf3c469a654c668ae6e8d9`). This release contains that commit (branch
release/desktop-0.2.98); the published v0.2.99 installer payload is the preservation baseline
(`desktop/electron-builder.release-02100.cjs`). The final candidate source SHA goes in the release notes. Bundled UI:
unchanged from v0.2.99 (uptax-frontend `b7448a4e`, rebuilt clean).

### Added

- **Send to TaxWise in TaxWise's Training user.** Training accepts only practice SSNs and EINs ending in the office
  EFIN. When TaxWise is signed in as Training, Send now uses practice numbers by itself (each real number gets its own
  stable practice number, valid as an SSN and as an EIN), so a real return can be tested there; the preparer is told
  that practice numbers were used. With any other TaxWise user the real numbers are sent, as before.

### Fixed

- **Send to TaxWise from Training with a real SSN waited 2 minutes** and reported "did not open the return in time"
  (TaxWise: "SSN IN TRAINING MODE: SSNs must contain your EFIN"), leaving the import file behind. It now uses practice
  numbers (above); if TaxWise still shows that message, the send stops at once with the reason and removes the file.
- **Form 1120-S sends could stop at the Enter EIN box** ("The EIN did not go into both fields"): TaxWise recreates the
  re-key field after the EIN is typed and the old one read empty. The fields are looked up again and the EIN is typed
  in one go.
- A practice EIN could start with a prefix the IRS does not issue (89), which TaxWise refused on Schedule C.

### Changed or removed

- Removed: none. Only Send to TaxWise changed (`integrations/taxwise`: converter, Training detection, import script;
  `desktop/package.json` ships `tools/taxwise-session.ps1`). Every other provider, mapping, ProSeries profile, the UI
  and the updater ship as in v0.2.99.

### Preservation and validation

- Source: `62078df2e` (v0.2.99) is an ancestor; the diff touches only `integrations/taxwise`, the desktop package
  version and resource list, the release profile and this changelog.
- Payload compared with the published v0.2.99 installer (both extracted the same way); every difference reviewed.
- Tests: integrations/taxwise suites (incl. new training-ids), desktop TaxWise tests and `npm test`.
- Live (installed 0.2.99 with these TaxWise files, TaxWise Training user, no test settings): Ruben Vazquez 1040 79
  entries and Aloha Foods 1120-S 74 values imported, none refused, as new and as replaced returns.

### Upgrade steps

- None. Install over v0.2.99 or let the app update itself.

### Known limitations

- Real client numbers need a TaxWise preparer user; Admin cannot create returns (TaxWise 257).
- 1120-S: TaxWise flags required boxes the UpTax return leaves empty (state of incorporation, accounting method,
  business activity, officer compensation, K-1 shareholder TIN); the e-file question is left to the preparer.
- The ProSeries TSJ Indicators and administrator-rights fixes of the unpublished first 0.2.99 draft are still not included.

## v0.2.99 - 2026-12-19 (Published)

Previous production release: v0.2.98 (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.98)
Source: https://github.com/uptaxai/uptax-integrations, baseline a24612d14a68431fd09b8c1bfd2a3f1350309137, candidate 62078df2e7b89736563b7a0335b48aef95515cac
Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.99
Published as Latest on 2026-12-19 at the user's direction after the release gate passed (all checks passed; ProSeries JS failures identical on the v0.2.98 source, run-tests.sh not run for unchanged areas by owner decision). Draft assets verified byte-identical to the tested build by GitHub's SHA-256 digests; the public latest.yml matches. The earlier unpublished 0.2.99 draft (ProSeries TSJ fixes) was removed and backed up by the publisher; its changes are not in this release.

Candidate v0.2.99, source: 62078df2e7b89736563b7a0335b48aef95515cac (uptax-integrations branch release/desktop-0.2.98). Bundled UI: uptax-frontend b7448a4e38ae52e19d6959688c054266858f7f30 (branch release/desktop-0.2.98-ui). Previous production: v0.2.98 (release id 487869869, source a24612d14a68431fd09b8c1bfd2a3f1350309137). Installer SHA-256 0020595768fff70084f9f560288ee3700c7218dcebaf3c469a654c668ae6e8d9.

Previous production: **v0.2.98** (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.98, published
2026-12-18, source `a24612d14a68431fd09b8c1bfd2a3f1350309137`; installer `UpTax-Setup-0.2.98.exe`, SHA-256
`93163f79618019b895659522370a2b0b59119780ac68f1a23a46728ea9e56139`). This release contains that commit (branch
release/desktop-0.2.98); the published v0.2.98 installer payload is the preservation baseline
(`desktop/electron-builder.release-0299.cjs`). The final candidate source SHA goes in the release notes. Bundled UI:
uptax-frontend release/desktop-0.2.98-ui `b7448a4e` (the v0.2.98 UI `1b2e716e` plus the Send to TaxWise commits).
It supersedes the earlier unpublished 0.2.99 draft (branch release/desktop-0.2.99, ProSeries TSJ fixes), whose changes
are not in this release.

### Added

- **Send to TaxWise (TaxWise / Sigma Tax Pro 2025 desktop), Form 1040 and Form 1120-S, tax year 2025.** Offered when
  `C:\UTS25\TWW25.exe` and its IMPORT folder exist (Export page, return header More menu). UpTax writes TaxWise's
  encrypted import file (TaxWise's own encryptor, loaded from the install) and opens the return in the running TaxWise
  unattended: TaxWise is switched to the package the return needs, a new return is started for the SSN or EIN, or an
  existing one is backed up (`%LOCALAPPDATA%\UpTax\TaxWise\Backups`), moved to TaxWise's ReturnBin and replaced. A
  1040 file is offered by TaxWise when the return starts; a 1120-S file is loaded with File > Import > Import Return
  Data. Known TaxWise questions get fixed answers, a billing question is always declined, any other box stops the send
  with a screenshot. Values TaxWise refused (its import log) and items to enter by hand are listed. A five-step dialog
  (prepare, import file, return, load, finish) shows progress. Nothing is e-filed or transmitted.
- 1120-S values come from the Sigma Tax Pro 1120-S mapping (PR #439: 1,292 keys disposed, 195 write, 409 check, 169
  manual, 519 skip). The typing route of PR #443 stays available only with `UPTAX_TAXWISE_1120S_ROUTE=typing`.

### Fixed

- Return header More menu: it opened under the page's sticky table headers (a table header hid "Send to ATX"); it now
  opens above them.

### Changed or removed

- Removed: none. Every TY2025/TY2026 ProSeries profile, proof and template, the Drake importer, the CCH profile, the ATX
  templates and the updater feed ship byte-identical to 0.2.98. Lacerte, Drake, ATX, ProSeries and CCH code unchanged.
- New form/year support: TaxWise 2025, Form 1040 and Form 1120-S. No other provider's coverage changed.

### Preservation and validation

- Source: `a24612d14` (v0.2.98) is an ancestor; the diff touches only Send to TaxWise (`integrations/taxwise`,
  `integrations/sigmataxpro`, `extensions/olt-pro-tax` packaging, desktop wiring), the version and this changelog.
- Payload compared with the published v0.2.98 installer (both extracted the same way): 49 differences, each reviewed;
  the only removals are content-hashed UI files replaced by the rebuilt UI; no removed JSON leaves; every v0.2.98 bridge
  file still ships.
- Tests: desktop `npm test` 597 (591 pass, 6 skipped, 0 fail); updater window check passes; integrations/taxwise and
  integrations/sigmataxpro (23/23) pass. ProSeries JavaScript: the same 33 tests fail on the v0.2.98 source and on this
  candidate on the build PC (they need private evidence files it lacks); `./run-tests.sh` and other suites for
  unchanged areas were not run (owner decision 2026-12-19).
- Install/update: published v0.2.98 installed, this build installed over it, installed files equal the build, launched
  (bundled UI, bridge 0.2.99, every provider offered, Send to TaxWise on 1040 and 1120-S).
- Live (TaxWise Training user, desktop test builds): Form 1040 and Form 1120-S sends, new and replaced returns.

### Upgrade steps

- None. Install over v0.2.98 or let the app update itself.

### Known limitations

- The TaxWise Admin user cannot create returns (TaxWise 257): send while signed in as a preparer user.
- 1120-S: TaxWise flags required boxes the UpTax return leaves empty (state of incorporation, accounting method,
  business activity, officer compensation, K-1 shareholder TIN); the e-file question is left to the preparer.
- 1120-S prompts proven live: 663 (replace) only; other known TaxWise questions are handled as for 1040.
- The ProSeries TSJ Indicators and administrator-rights fixes of the unpublished 0.2.99 draft are not included.

## v0.2.98 - 2026-12-18 (Published)

Previous production release: v0.2.97 (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.97)
Source: https://github.com/uptaxai/uptax-integrations, baseline 12c154bbbf25743356faef87c47705cfaa71bde8, candidate a24612d14a68431fd09b8c1bfd2a3f1350309137
Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.98
Published as Latest on 2026-12-18 at the user's direction with the source-tests gate check recorded as failed (Lacerte suites need a Lacerte install and the pinned backend, not present on the build PC; Lacerte code unchanged from v0.2.97). Published assets downloaded and verified byte-identical to the tested build.

Candidate v0.2.98, source: a24612d14a68431fd09b8c1bfd2a3f1350309137 (uptax-integrations branch release/desktop-0.2.98; the installer is built from this exact commit). Bundled UI: uptax-frontend 1b2e716e8c50c1ababc13a215dd5bdf3f27a4f60 (branch release/desktop-0.2.98-ui). Previous production: v0.2.97 (release id 487647657, source 12c154bbbf25743356faef87c47705cfaa71bde8). Installer SHA-256 93163f79618019b895659522370a2b0b59119780ac68f1a23a46728ea9e56139.

Previous production: **v0.2.97** (published 2026-12-18, source `12c154bbbf25743356faef87c47705cfaa71bde8`; installer
`UpTax-Setup-0.2.97.exe`, SHA-256 `78a7af659700b36eb21ba03145e9e487f4572b535aebc9b46d0a3f1626d94874`). This release contains
that commit; the published v0.2.97 installer payload is the preservation baseline (`desktop/electron-builder.release-0298.cjs`).
Everything in v0.2.97 ships unchanged except the ProSeries TY2026 Form 1040 changes and the bundled UI below. The final
candidate source SHA goes in the release notes.

### Fixed

- **A return that sent on one PC stopped on another.** On a PC where the client already existed, Send updated it; on a PC
  where it did not, the new-client path refused a stated married-filing-jointly or -separately return whose UpTax export
  lacks the spouse's name or SSN (2026Test1 "Copy of return 336"). Such a return is now created with its filing status;
  the spouse is listed for hand entry and spouse-owned values stay held. Proven in ProSeries 2026.06.13 on synthetic
  copies of four such returns, as new clients and as updates, every planned value verified.
- **Step 3 (Write return file) on slower PCs or network data folders.** Creating a client waited a fixed 3 seconds after
  each save and read the file once; it now waits until ProSeries has finished writing it. The other create-step waits
  (new return open, close, dialogs, open) allow three times longer; a fast PC waits exactly as before.
- **A new client's filing status could fail on a timing race** ("the filing status box is not the focused cell", seen once
  on a synthetic head-of-household client): ProSeries moves focus to the box a moment after it is selected, and the check
  read it once. It now waits up to 5 seconds for the same exact condition, selects the box once more if needed, and a
  failure says which part failed.
- **A failed new-client create blocked every later Send on that PC** ("return open") until someone closed ProSeries'
  blank client by hand. The failed create now closes its own new client without saving (only that file).
- **Stops now say why.** When ProSeries shows a dialog Send does not recognise (or another provider reason), the result
  shows "ProSeries detail: ..." with the reason, for example the dialog's title, instead of only a generic message.
- **An existing client saved with a different filing status** now says so plainly instead of "readback incomplete".
- **Values that were neither entered nor listed are now listed for the preparer:** K-1 distributions in excess of basis,
  held Schedule C cost-list rows, the ESPP basis adjustment, W-2s UpTax did not count, unpaired property-tax bills,
  Schedule 1 line 8z other income, mortgage interest without a Form 1098 (Schedule A line 8b), and UpTax's open questions
  and assumptions (Form 5329 excess, medical overlap, SE health insurance, W-2c zero boxes, crypto basis, Schedule E notes).
  They had been labelled as figures ProSeries calculates. Prior-year facts UpTax marks "unknown" are listed as such.
- The send result with items for the preparer showed a bare "9" on the last step; all nine steps now show as done.

### Added

- **Fewer hand-entry items where the value is already in ProSeries.** A row becomes a check only when it exactly restates
  values written and verified: dates of birth and age 65, brokerage capital-gain summaries, mortgage lender rows,
  charity lines, the no-Form-1116 foreign tax credit, Schedule D detail, K-1 step rows, Form 2210 line 38, QBI answers,
  rental and Schedule C summaries, the digital-asset answer when the preparer stated it, prior-year facts when written.
- **New writes on already-proven ProSeries cells:** Form 7203 copy 1 under a written K-1, Schedule C detail and QBI answer
  on copy 1, the first two rental properties of a three-property return.
- **Every export key now has a decision** (written, check, held or data gap); a registry test fails the build when the
  backend adds a key the converter does not know.
- Items that are not part of a federal send now say so (state returns, paid-preparer details from firm setup, the
  prior-year AGI used only for e-file signing) instead of "enter by hand".

### Changed or removed

- Bundled UI: uptax-frontend `release/desktop-0.2.98-ui` (`1b2e716e`) = v0.2.97's UI (`4dcc3e55`) plus the all-steps-done
  display.
- ProSeries TY2026 profiles unchanged from v0.2.97 (1040 1,825; 1120-S 218; 1065 310; 1120 222 verified).
- Removed: none. No form, tax year or tax-software support removed. Lacerte, Drake, ProConnect and CCH code unchanged.

### Preservation and validation

- Source: `12c154bbb` (v0.2.97) is an ancestor of the candidate; the whole diff (26 source files under `desktop/` and
  `integrations/pro series/`, plus this changelog) was reviewed, each change also by an independent check pass.
- Tests: ProSeries JavaScript 915 (907 pass, 8 skipped, 0 fail); desktop 570 pass, 0 fail; ProSeries PowerShell suites
  35/35 files pass; uptax-frontend Send dialog browser test passes.
- Converter: all 54 TY2026 2026Test1 exports and 42 synthetic rare-case exports convert and pass the app's plan check
  (4,687 and 3,262 writes, 0 errors). Hand-entry items across the 53 returns: 2,425 in v0.2.97, 1,953 now, after values
  that had been hidden were added back to the list.
- Native ProSeries checks (synthetic copies only, every SSN and EIN replaced, nothing filed): five sends of the release code,
  all values verified after reopening with no failed output: a 181-value return with forms added (Form 1040 lines 20/20
  equal), a joint return with no spouse as a new client and as an update (76/76), two S-corporation K-1s with Form 7203
  (76/76), a head-of-household new client (69/69).
- Packaged payload: 25 differences from v0.2.97, all reviewed; no value removed; every ProSeries profile byte-identical.
- Installation: v0.2.97 then 0.2.98 installed over it (both exit 0), 2,913 files equal to the build; the installed app
  started on a fresh profile (as on a new PC) as version 0.2.98 with the new UI and the same ProSeries offer.

### Upgrade steps

- None. Install over v0.2.97 or let the app update itself.

### Known limitations

- Qualifying surviving spouse cannot yet be created as a new ProSeries client (works when the client exists).
- Send looks for ProSeries in `C:\ProWin26` only, and on a terminal server with several ProSeries sessions it stops as
  ambiguous.
- New writes waiting for their native proof stay hand-entry items: Form 7203 copy 2, the second Schedule C's QBI answer,
  the third rental property, the W-2 spouse box on updates, Schedule B Part III answers, the 1098 loan use.
- W-2 box 14 amounts stay hand entry (UpTax does not classify them); dependents on an existing client stay hand entry.
- The full new-client/update matrix in every ProSeries state was not run for this release (owner decision 2026-12-18);
  2-3 synthetic sends of the release build were.
- Lacerte suites in `run-tests.sh` need a Lacerte installation and backend pins not present on the release machine.

## v0.2.97 - 2026-12-18 (Published)

Previous production release: v0.2.96 (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.96)
Source: https://github.com/uptaxai/uptax-integrations, baseline 4b6781f64b911785f72fe2e45f2e1de94d0895e7, candidate 12c154bbbf25743356faef87c47705cfaa71bde8
Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.97
Published as Latest on 2026-12-18 at the user's direction with the source-tests gate check recorded as failed (Lacerte suites need a Lacerte install and the pinned backend, not present on the build PC; Lacerte code unchanged from v0.2.96). Published assets downloaded and verified byte-identical to the tested build.

Candidate v0.2.97, source: 12c154bbbf25743356faef87c47705cfaa71bde8 (uptax-integrations branch release/desktop-0.2.97; the installer is built from this exact commit). Bundled UI: uptax-frontend 4dcc3e55fdb54dbcf7cbdcc4112543880013dd7b (branch release/desktop-0.2.97-ui). Previous production: v0.2.96 (release id 486358579, source 4b6781f64b911785f72fe2e45f2e1de94d0895e7). Installer SHA-256 78a7af659700b36eb21ba03145e9e487f4572b535aebc9b46d0a3f1626d94874.

Previous production: **v0.2.96** (published 2026-12-17, source `4b6781f64b911785f72fe2e45f2e1de94d0895e7`; installer
`UpTax-Setup-0.2.96.exe`, SHA-256 `a5aa52fea12b753e3f9e5d9bf78c593c09ffc9258b30470ea1465ee65aa1a810`). This release contains
that commit; the published v0.2.96 installer payload is the preservation baseline (`desktop/electron-builder.release-0297.cjs`).
Everything in v0.2.96 ships unchanged except the Send to ProSeries fixes below, found by sending 2026Test1 returns through
the app after v0.2.96 (QA "Copy of return 399" and "Copy of return 320") and by synthetic coverage runs. The final candidate
source SHA goes in the release notes.

### Fixed

- **Sending to a client that already exists in ProSeries stopped with "Send to ProSeries stopped".** Three causes, all fixed:
  - A client created by an earlier send lacked forms now planned. When UpTax added them, ProSeries reset some of its own
    unused defaults (country "USA", Schedule 1-A and e-file worksheet flags, saved as not used); UpTax's safety check counted
    those as changed entries, restored the return and stopped (PROSERIES_FORM_ADD_FAILED, 37 cells on "Copy of return 399").
    Values ProSeries saved as not used are no longer counted; every value in effect is still compared exactly.
  - K-1 worksheets (partnership and S corporation) with a taxpayer or spouse owner could not be added to an existing client,
    so the whole send was refused and nothing was written (PROSERIES_FORM_ABSENT, "Copy of return 320"). They are now added
    and their owner is set the same proven way as on a new client.
  - Forms UpTax still cannot add to an existing client (for example dependent or payer-row worksheets) no longer refuse the
    whole send: after you approve updating the return, their values are listed under "Enter by hand in ProSeries" with the
    form to add, and every other value is written and verified.
- A new broker statement on an existing client could end "PROSERIES_RESULT_INVALID" (the 1099-B worksheet copies are
  renumbered to keep each statement on its own copy; the app now reads the renumbered plan).
- Sends could stop with "Exact HomeBase open requires one foreground ProSeries frame and no modal" when ProSeries was not
  in front for a moment (right after the "Update existing return?" box or while ProSeries showed its "completing
  calculations" window). The open now waits for the mouse and keyboard to be idle, for that window to close and for
  ProSeries to be in front, and retries up to three times before any click; unknown dialogs still stop the send.
- After a failed verify the return stayed open in ProSeries without UpTax's left-open record, so every later send stopped
  with "return open" until someone closed it by hand. The record is now written, so the next send closes it if nobody
  changed it.
- A new client could not be created when ten ProSeries clients already had the same name letters and SSN last four
  ("No free ProSeries client file name"); 90 more 8-character names are now tried.
- The same safety check also stopped updates when ProSeries created a cell that did not exist or was blank before (Form
  1040 line 13 boxes and Schedule D markers appear with Schedule D) or touched its own bookkeeping (activity time, e-file
  error list, copy count). Those are no longer counted; a value that was in effect and changed still stops the add.
- The result now says how many values were saved and verified (for example "168 values saved in ProSeries and verified
  after reopening") instead of "0 candidate fields written", which read as nothing filled.
- ProSeries TY2026 Form 1040 converter (each found by sending synthetic copies of 2026Test1 returns):
  - Estimated-tax installments and the extension payment (Tax Payments worksheet) carried no form picker, so a return
    with them was refused as PROSERIES_PLAN_INVALID; they now open the worksheet like other forms.
  - A Schedule C address-worksheet amount ending in 50 cents read back as a mismatch (ProSeries rounds it half up);
    readback now expects the rounded dollar.
  - Form 1098 owner is taken from the stated owner or the borrower SSN printed on the form (a joint owner only on a joint
    return); before, a 1098 with only a printed SSN was held (14 returns).
  - Form 1098 real-estate tax comes from the escrow disbursement table when box 10 is blank (as UpTax computed it), with a
    review item. A lender name longer than two 30-character lines is shortened at a word with a review item instead of
    holding the 1098; box 8 property address over 40 characters likewise.
  - Form 1098-T school name over 17 characters is shortened and cents are rounded half up, each with a review item.
  - 1099-R extra cells take the document's owner on a joint return and the taxpayer when no owner is stated on a
    Single/Head of household return.
  - A ZIP+4 written with a space ("NNNNN NNNN") is accepted.
  - K-1: a box code that appears twice is imported on its own row and flagged instead of holding the K-1's amounts;
    item K liability shares and the item G partner-type wording are read as information.
  - K-1 material participation is not written when UpTax's own facts disagree about it; a review item names both.
  - The net operating loss carryover worksheet is held when a K-1 that feeds it is held.
  - Partnership basis worksheet facts are information when UpTax's basis computation allowed every loss (as for
    S corporations already).
  - A capital-loss carryover or Form 6781 input the route does not read now holds that row instead of dropping it.

### Added

- 133 more ProSeries TY2026 Form 1040 cells written and read back natively (K-1 Partner copies 1-8, K-1 S Corp coded
  rows, Schedule B line 5, Form 1098 copies 2-3, 1099-R copy 3 box 1), and the 1040 profile now has 1,825 verified
  fields (v0.2.96: 1,817), with 181 fields proven on more form copies, from 134 native runs on ProSeries 2026.06.13.
- Fewer false "enter by hand" items: Form 6781 and capital-loss carryover inputs fully written by their route, student
  loan interest that restates the 1098-E, W-2 boxes 7/8/10 stated as zero and an empty Schedule C are checks, not manual
  items. A Schedule C that is empty only because its UpTax decisions are held names the held fields.

### Changed or removed

- Bundled UI: uptax-frontend `release/desktop-0.2.97-ui` (`4dcc3e55`) = v0.2.96's UI (`90956773`) plus the result
  wording above.
- ProSeries TY2026 profiles: 1040 1,817 → 1,825 verified; 1120-S 218, 1065 310 and 1120 222 unchanged.
- Rental (route still pending native proof, so not yet used by Send): description shortened to 30 characters, two-line
  and comma-less addresses parsed when the split is unambiguous.
- Removed: none. No form, tax year or tax-software support removed. Lacerte, Drake and ProConnect code is unchanged.

### Preservation and validation

- Source: `4b6781f64` (v0.2.96) is an ancestor of the candidate; the whole diff (29 source files under `desktop/` and
  `integrations/pro series/`, plus this changelog) was reviewed.
- Tests: ProSeries JavaScript 848 (841 pass, 7 skipped, 0 fail); desktop 557 (551 pass, 6 skipped, 0 fail);
  ProSeries PowerShell suites 35 of 35 files pass; release gate tests 19/19; uptax-frontend Send dialog browser test and bridge tests (33/33) pass.
  `./run-tests.sh` (script policy bypassed and a fixture git identity for the test processes only, as for v0.2.96):
  release verification 2, desktop 60, drake-online 22, uptax-guided 28, proconnect-tax 100, olt-pro-tax 12, cloud-prep
  7, taxdome-zip 1, cch-axcess 43, drake and atx inspect ok. SKIP: licensed Drake desktop importer inputs and the ATX 2025
  package suite (not installed on the build PC). integrations/lacerte: 270 ok, 138 FAIL - NOT PASSED (Lacerte is not
  installed on the build PC, and the local backend checkout differs from the pinned schema producer); identical counts
  to v0.2.96, and integrations/lacerte is byte-identical to v0.2.96.
- Converter check: all 54 TY2026 2026Test1 exports convert and pass the app's plan check (4,642 writes, 0 errors).
- Native ProSeries checks (synthetic copies only: every SSN replaced, separate test clients in the 2026Test1 firm,
  nothing filed or e-filed): 12 returns sent as new clients through the app's Send code, all saved, reopened and every
  written value read back (30 to 281 values each, every dependent ProSeries output recomputed); update sends to an
  existing client added the missing forms and filled them (#876: Schedule C ×2, Form 6781, 1099-B worksheets ×4, 178
  values; #891: W-2 copy 4 and Form 1098 ×2, 156 values; #904: K-1 Partner ×8 and K-1 S Corp ×4, 220 values; #320:
  K-1 S Corp ×2 and 1099-B, 72 values).
- Packaged payload: compared file by file with the published v0.2.96 installer payload: 31 differences, every one
  reviewed (UI assets, the app archive, ProSeries code/lib/converter files and the 1040 profile/proof). No binding or proven
  copy lost: all 1,817 v0.2.96 1040 bindings are present unchanged, 1,825 after. Business profiles byte-identical.
- Installation: silent current-user install of the published v0.2.96 then 0.2.97 over it (both exit 0); 2,909
  installed files equal the build; the installed 0.2.97 opened the signed-in Returns page with the new UI, version 0.2.97
  and the same ProSeries offer (1040, 1120-S, 1065, 1120 for TY2025 and TY2026). A live Send from the installed app was not
  run: testing is limited to synthetic copies, and the installed app sends real returns.

### Upgrade steps

- None. Install over v0.2.96 or let the app update itself. Close ProSeries returns opened by an earlier failed send if
  ProSeries still shows them.

### Known limitations

- Values still listed under "Enter by hand in ProSeries" are those without a proven ProSeries destination (for example
  rental property depreciation, Form 1116, Form 8962, Form 2441 providers, digital-asset boxes) or with missing or
  conflicting data in the UpTax export; the app never guesses them.
- A married-filing-jointly return whose export lacks the spouse's name or SSN is refused before ProSeries is touched
  (NEW_CLIENT_FILING_STATUS_REQUIRED).
- A Form 1098 whose box 7 (main home) is not checked is not deducted by ProSeries; the loan use is left for the preparer.
- Forms that cannot yet be added to an existing client (for example dependent or payer-row worksheets) are listed for
  hand entry with the form to add.
- Lacerte suites in `run-tests.sh` need a Lacerte installation and backend pins not present on the release machine; they
  did not run (as for v0.2.96). Lacerte code is unchanged from v0.2.96.

## v0.2.96 - 2026-12-17 (Published)

Previous production release: v0.2.95 (https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.95)
Source: https://github.com/uptaxai/uptax-integrations, baseline 2967b42213ba7e83708c82cd6af77b57605a1b6d, candidate 4b6781f64b911785f72fe2e45f2e1de94d0895e7
Release: https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.96

Candidate v0.2.96, source: 4b6781f64b911785f72fe2e45f2e1de94d0895e7 (uptax-integrations branch release/desktop-0.2.96; the installer is built from this exact commit). Bundled UI: uptax-frontend 90956773082fc15b02a9ac364ed3c4fa6aa148f5 (branch release/desktop-0.2.96-ui). Previous production: v0.2.95 (release id 486056765, source 2967b42213ba7e83708c82cd6af77b57605a1b6d).

Previous production: **v0.2.95** (published 2026-12-17, release notes source `2967b42213ba7e83708c82cd6af77b57605a1b6d`;
installer `UpTax-Setup-0.2.95.exe`, SHA-256 `7f3b6fab7aac8c3069bab54158cb16f107df9806818bba11695613338a92edee`). This
release contains that commit; the published v0.2.95 installer payload is the preservation baseline
(`desktop/electron-builder.release-0296.cjs`). Everything in v0.2.95 ships unchanged (Lacerte Form 1040 converter fixes,
the Drake form/year gate, the ProSeries Send offer for TY2026 business returns, the ProSeries 1120-S/1120 review fixes)
except the ProSeries TY2026 changes and the bundled UI below. The final candidate source SHA goes in the
release notes.

### Fixed

- **Send to ProSeries greyed out.** The bundled UI disabled the button whenever the desktop's package list did not name the
  return's package (for example a TY2026 return on a PC where the TY2026 profile was paused, shown as "ProSeries 2025 was not
  found"). The button is now always clickable in the desktop app; after the click the desktop checks the return's package and
  tax year and says why a return cannot be sent (uptax-frontend #46).
- **A verified import was titled "Send to ProSeries stopped".** An import whose every planned value was saved and read back,
  with items left for the preparer, is now shown as imported for preparer review (uptax-frontend #47).
- **Send to ProSeries was paused on PCs with ProSeries 2026.06.13.** ProSeries updated its program and return-file
  component (`protax26.exe` `c2ce7a1c…`, `ZipFileContainerAPI.dll` `19b1d642…`); v0.2.94 and v0.2.95 pin 2026.05.12 and
  pause Send for every TY2026 package ("ProSeries was updated since UpTax proved its fields"). Every TY2026 package is
  re-proven on 2026.06.13 by native runs (synthetic data, stage, Full Calc, save, exact HomeBase reopen) of this source:
  - 1040: 1,817 verified destinations (v0.2.95: 1,765), from the shipped ledger plus 82 runs on 2026.06.13.
  - 1120-S: 218 (new + update runs, 646/646 inputs each, federal controls exact), run with the v0.2.95 planner fixes.
  - 1065: 310 (six runs: 181, 181, 138, 307, 307, 305 inputs, all read back).
  - 1120: 222 (seven runs, 0 failed), run with the v0.2.95 planner fixes and built with its zero-value rule.
  The 1040, 1120-S, 1065 and 1120 federal form sets did not change.
- ProSeries TY2026 1040 (live and synthetic imports of the 2026Test1 returns):
  - capital gains entered as totals per Form 8949 box on each 1099-B statement; Schedule B rows 1-6; Form 1098
    without the preparer Pub. 936 loans (box 7 = main home); Social Security, Schedule C and student-loan pickers;
  - charity: every counted cash gift on Schedule A line 15 (ProSeries applies the 2026 floor and the non-itemizer
    deduction); multi-business Schedule C (spouse owner per copy); 1-4 dated estimated payments; Schedule B extra
    boxes with cents; 1099-R documents (all boxes and state rows, ownerless on Single/HOH = taxpayer, 5-digit ZIP);
  - K-1s with Schedule K-3 attached, duplicate code AJ and UpTax-default participation are imported and flagged;
    S-corporation K-1 basis facts no longer hold a loss UpTax allowed in full;
  - owners from the SSN printed on the document (W-2, 1099-B statement) and Form 6781 account owners from the
    matching broker box 11; no-Form-1116 foreign tax credit; UpTax-default QBI answer (flagged); Form 2210 "IRS to
    figure penalty" when UpTax figures none; Form 8606 nondeductible-contribution answer is always held for review;
  - updating an existing return adds a missing W-2 copy with ProSeries' own picker, ignores unused zero placeholders,
    and keeps each 1099-B statement on its existing worksheet copy (a moved statement no longer leaves the previous
    one's rows: QA #380 showed an extra 11,374 of capital gain before this fix);
  - readback compares whole-dollar cells in whole dollars (1099-R, 1098 half-up, Form 6781, Schedule B/C);
  - a saved-value readback failure is reported at the "Verify" step, not "Convert JSON";
  - a cleared radio option (for example the taxpayer/joint owner boxes of a spouse's Schedule C or a Form 1098) that
    ProSeries drops from the saved return is read back as unchecked: the desktop kept the planner's "inactive" mark
    out of the send plan, so QA #380 stopped at 166 of 168 when one save dropped Schedule C copy 2 OWNT/OWNJ;
  - the packaged app ships the K-1 proof list (`lib/*.js` only: a `.json` list would have failed every 1040 send).

### Added

- None beyond the fixes above.

### Changed or removed

- Bundled UI: uptax-frontend `release/desktop-0.2.96-ui` `90956773082fc15b02a9ac364ed3c4fa6aa148f5` = `main` (`e0b72b16`, includes #47)
  plus #46. v0.2.95 bundled `b05c07572`; the other `main` changes since then are the web app's current screens.
- ProSeries TY2026 profiles: 1040 1,817 verified (was 1,765); 1120-S 218, 1065 310, 1120 222 (unchanged counts,
  re-proven on 2026.06.13). TY2025 ProSeries, Lacerte, Drake, CCH and ATX are unchanged.
- Removed: none. No form, tax year or tax-software support removed.

### Preservation and validation

- Source: `2967b4221` (published v0.2.95) is an ancestor of the candidate; the only source differences are the
  ProSeries bridge (`integrations/pro series`), `desktop/lib/proseries-import.js` (verify-step label, inactive radio options), two desktop
  tests and the version/release profile. `integrations/lacerte` and the Drake source are identical to v0.2.95.
- Baseline: the published v0.2.95 installer (hash above) expanded and snapshotted; the build keeps the bundled UI,
  Drake importer, CCH test profile, TY2025 ProSeries 1040 profile/proof and ATX templates byte-identical and every
  v0.2.95 bridge file; the bundled UI is a clean, mocks-disabled build of the commit above.
- Tests on the release source: ProSeries JS 815 pass / 7 skipped, desktop 551 pass / 6 skipped (CCH real writer
  not on the build PC), release gate 14/14. `run-tests.sh`: every non-Lacerte suite passes; the Lacerte suites fail
  on the build PC only because Lacerte is not installed and Windows blocks their PowerShell scripts (source
  identical to v0.2.95); ATX and licensed Drake suites skipped (not installed).
- Install: silent current-user install of the published v0.2.95 installer, then this 0.2.96 installer over it: both
  exit 0, 2,909 installed files byte-identical to the build (the PC's all-users install was not changed).
- #380 (engagement 876) imported live through the installed build into ProSeries 2026.06.13: 168/168 values verified after
  reopening and all 20 compared Form 1040 lines equal to UpTax.

### Upgrade steps

- Install over 0.2.95 (or let the updater install it). A PC with an unpublished local 0.2.95 QA build should install
  this release from the release page.

### Known limitations

- Release gate: published at the owner's request (2026-12-17) with the source-tests check NOT passed: the Lacerte suites
  (138 of 408) could not run on the build PC (Lacerte not installed; backend/schema pins not configured). The Lacerte source
  is byte-identical to v0.2.95. Every other gate check passed (package, mapping regression, install/update, payload
  provenance, source review). Run ./run-tests.sh on a PC with Lacerte and record the result.

- Values UpTax does not export are left for the preparer and listed: dependents' birth dates and months lived with
  the taxpayer, rental owners on joint returns, Form 1098 loan use and owners, W-2 box 14 classifications, the
  allocation of an S-corporation K-1 with ordinary and rental income, prior-year facts for state refunds, missing
  taxpayer/spouse SSNs (no new client can be created without them).
- TY2026 1040 cells the converter marks proven but no 2026.06.13 run read back (mostly repeated 1099-B worksheet rows
  and copies) are left for manual entry.
- 1099-DA digital-asset lots (Form 8949 boxes G-L), employee-stock-plan corrected basis and Schedule C car and truck
  expenses are not imported.

Note: v0.2.92 to v0.2.95 were published without entries in this file; their GitHub release notes are the record.

## v0.2.91 - 2026-11-25 (Published)

Source: a45c5cffc909db5d2531d07d5c3c8d6e8f50f103
Previous production: v0.2.90 (f1d3916313eadb74a04b4eb2f947c4f01bedf6e6)

### Added
- Automatically continues with prepared Drake draft fields when preflight confirms a partial import can proceed.
### Fixed
- Recognizes Drake's New Return dialog when its accessibility window ID varies and continues to verify the client ID before creation.
### Changed or removed
- Removes the extra partial-draft confirmation dialog. Unresolved items remain visible in the result.
### Preservation and validation
- Package comparison found no removed files or JSON fields. Windows synthetic dialog tests covered the alternate dialog ID and refusal when client-ID confirmation is unavailable.
### Known limitations
- Unsupported or unresolved fields still require review. The affected workstation has yet to verify the new dialog handling.
### Upgrade steps
- Save open work, then install the update and restart UpTax.

## v0.2.90 - 2026-11-25 (Published)

Source: f1d3916313eadb74a04b4eb2f947c4f01bedf6e6
Production baseline: v0.2.89 (f2cc2cf6468a72504caa163638fc96fae97b0844)

### Added
- Selected Drake mixed 1099-INT/OID and Form 5329 Part I mappings, including narrow spouse routes.
### Fixed
- Waits for the Drake New Return client-ID confirmation field and stops safely if it is unavailable.
- Excludes payer routing numbers from native transfer while retaining permitted printed account numbers.
### Changed or removed
- Updates the Drake importer and desktop transfer handling. Package comparison found no removed files or JSON fields.
### Preservation and validation
- 637 repository checks and 5,664 native tests passed. Windows fresh install, upgrade, and responsive startup passed. All 2,698 packaged files matched after installation and upgrade.
### Known limitations
- Newer QBI and capital-gain draft routes with unresolved calculation differences are outside this build. Some Drake source data remains in manual review. Backend redaction is tracked separately.
### Upgrade steps
- Use the UpTax update prompt or download the Windows installer. Save open work before restarting to install.

## v0.2.86 - 2026-11-21 (Published manual-test prerelease)

Published at https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.86.

Previous production release: [v0.2.78](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.78).
Source: [uptaxai/uptax-integrations](https://github.com/uptaxai/uptax-integrations), baseline `8e962065b039b1039dd1fbd41ff787f4a7986ca5`, exact built candidate `0cb22d8ea483f116652488c74522e008d8f2efea`.

### Added

- Drake 2025 Form 1040 gains reviewed conditional input paths for Schedule E, F, and R; partnership, S-corporation, and fiduciary K-1 worksheets; and related activity, asset, vehicle, home-office, and depreciation details. Synthetic source and saved-record tests cover mapped paths, including guarded partnership Box 14 A/C facts.
- Because v0.2.85 was a prerelease, this candidate also carries the earlier reviewed Drake W-2/W2PR, Schedule C/D, client-creation, backup, registration, and readback work from the unpublished desktop candidates after production v0.2.78.
- The bounded partial-coverage diagnostic and authenticated desktop failure queue from v0.2.85 remain included. The exact payload comparison found no unexplained removal of the published ATX, ProSeries, Lacerte, CCH, and Drake resources.

### Fixed

- Conflicting, duplicate, or ownerless partnership steps are held instead of being attached to a linked K-1 record. A Box 14 display step is consumed only when its original source, reviewed K-1 row, owner, issuer, amount, and saved destination agree.
- Existing Drake backup, duplicate-client, and uncertain-outcome safeguards remain in effect; a partial or uncertain Send still requires inspection in Drake before another attempt.

### Changed or removed

- No supported tax year, return type, integration, or packaged mapping path was intentionally removed. The new native bindings expand conditional input coverage; they do not establish complete return import or calculated-form parity.
- This release is for explicit manual-test prerelease use. Stable automatic updates remain on v0.2.78; no update-channel or backend deployment accompanied it.

### Preservation and validation

- The v0.2.78 production source is an ancestor of the exact built source. The post-v0.2.85 functional changes are in Drake native mapping and tests. Independent extraction of the shipped v0.2.78 and exact v0.2.86 installers found 19 reviewed payload differences and zero removed structural JSON leaves. The release preservation gate passed all six checks for the frozen assets; it was rerun immediately before promotion. Published downloads of all ten assets matched their tested hashes.
- Exact installer: 185,810,198 bytes, SHA-256 `cc3db2e798df5883cd043b41dfb83f852bf57f475755a0e9ed474fecce4dbfaf`; blockmap: 194,352 bytes, SHA-256 `873d35d68bad3aa7b01676172ba62f62030846969e1f0ff860e5ec0f4fe575d4`; `latest.yml`: 342 bytes, SHA-256 `c9fc4a57fce1222e87b8498e0b5940b48272d539d61dbde9bd94945b8e5905dc`. Exact package check passed.
- Native .NET solution: 2,058/2,058 tests passed, no failures or skips. Desktop npm: 467 passed, zero failed, five environment-dependent skips. The repository `./run-tests.sh` exited 0: 637 top-level checks passed, zero failed or skipped, including ATX offline packaging. Earlier v0.2.85 tests do not validate these bytes.
- The exact installer passed a fresh current-user installation and a direct same-directory v0.2.78-to-v0.2.86 current-user upgrade, both exit 0. All 2,697 installed payload files matched the extracted candidate. Isolated startup showed one UpTax page at route `/`; this does not prove a signed-in Send or a `/login` screen.

### Upgrade steps

- Download this unsigned manual-test prerelease explicitly for synthetic testing; it does not replace stable automatic updates. Inspect an existing Drake return before repeating a Send after a partial or uncertain outcome.

### Known limitations

- One authorized 2025 return still has 51 held import positions. Its current signed packet lacks per-business QBI rows, one partnership owner proof and rental basis evidence; two dependent fact sets remain incomplete. That return has not passed complete saved-field or calculated-form comparison. No complete-import or exact-tax-parity claim is made.
- The manual-test installer is unsigned. A live Send through the exact 0.2.86 installer and production Telegram alert delivery remain unverified. The alert is a bounded diagnostic, not a literal screenshot of a Drake error window. Backend alert changes and deployment are separate from this EXE.

## v0.2.85 - 2026-11-19 (Manual-test prerelease)

Previous production release: [v0.2.78](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.78).
Source: [uptaxai/uptax-integrations](https://github.com/uptaxai/uptax-integrations), baseline `8e962065b039b1039dd1fbd41ff787f4a7986ca5`, candidate `1439947eeb0d91fc85275d1b35cea455fa61e849`.

### Added

- Drake 2025 retains the reviewed client-creation, duplicate, backup, registration and readback safeguards and guarded structured partnership K-1 Box 1/2 input from earlier desktop candidates.
- Saved and verified but incomplete Drake imports enqueue one bounded `DRAKE_PARTIAL_COVERAGE` report through the authenticated queue, recording stage `coverage` and the count of held import notes without taxpayer identity or transfer contents.
- The installer retains the published ATX, ProSeries, Lacerte, CCH and Drake resources and the reviewed bundled UpTax interface.

### Fixed

- Partial Drake imports no longer disappear from the failure alert path. Stale native diagnostics cannot replace the coverage report; later exceptions remain uncertain outcomes.
- The partial customer message says the saved Drake return must be inspected before another Send. The count names held notes rather than an exact count of tax values.

### Changed or removed

- No supported tax year, return type, integration, or packaged mapping file was intentionally removed. Drake 2025 Form 1040 input coverage changed, but complete calculated-form parity is not established. v0.2.85 is for manually downloaded prerelease testing; stable v0.2.78 remains the production automatic-update baseline.

### Preservation and validation

- Published v0.2.78 source is an ancestor; the source diff has no whitespace errors. Exact installer SHA-256 `e20685416c6d94a401d3e64796d82123a5773070e3339c67df1b605a6729f409` (185,745,742 bytes), blockmap `5c67c9e9392d0ecbec503f9d83e8fb09e721a7bf045854af410126ddab040a84` (194,418 bytes), and updater metadata `2e34d241a4da56bd9976b50af6b9d0cd60d36102857211030ecd4789ef47471d` (342 bytes).
- The independently extracted v0.2.78 and exact v0.2.85 payloads have 19 reviewed differences and zero removed JSON leaves. All 37 mapping-path files and 11 private CCH/ProSeries/ATX inputs retain their published hashes; 2,110 of 2,111 shared bridge files match, with the changed transfer validator reviewed. This comparison does not prove tax-value parity.
- For this exact build, Drake .NET: 1,643 passed, zero failed or skipped; desktop npm: 467 passed, zero failed, five skipped; package release check passed. Final-source `./run-tests.sh` exited 0 with 637 top-level checks, no failures or top-level skips, including ATX offline packaging. The separate exact-asset release verifier is required immediately before promotion; its result is not included in these source-test counts.
- The exact installer completed a current-user silent installation with exit code zero. An isolated same-directory current-user upgrade from v0.2.78 also passed: baseline installer exit 0 and version 0.2.78.0; candidate installer exit 0 and version 0.2.85.0. After upgrade, all 2,697 shipped physical payload files were byte-identical to the extracted candidate, with only the expected generated uninstaller extra. Isolated startup reached `/login`. The earlier all-users replacement of 0.2.83 used a previous build; an all-users install or upgrade with these bytes and a live synthetic Drake Send remain untested.

### Upgrade steps

- For manual testing, download and install v0.2.85 explicitly on a test workstation and use synthetic returns. It is not an automatic update or a replacement for stable v0.2.78. This exact build passed current-user installation, a same-directory v0.2.78-to-v0.2.85 current-user upgrade, and the full repository suite; the all-users variant is untested. Run the exact-asset release verifier immediately before promotion.
- Before any stable promotion, complete the missing mapping proof and a live synthetic Send with the exact installer, then merge, deploy, configure and verify the backend alert path before promising production Telegram delivery. Inspect the saved Drake return before repeating a partial or uncertain Send.

### Known limitations

- The selected authorized 2025 Form 1040 retains held supplied partnership K-1/QBI positions. Linked K-1 and Box 14/20Z/QBI targets need saved-return proof. Two dependent rows were allowed to remain absent; complete input coverage and calculated-form parity are not proven.
- Backend Telegram diagnostic-card [PR #94](https://github.com/uptaxai/uptax-backend/pull/94) passed a synthetic bot probe covering the POST, outbox, scoped staff list, and Telegram photo response; production worker/bot delivery is unverified. The generated card is not a literal error-window screenshot.
- Manual-test prerelease availability does not establish complete-import coverage or production Telegram delivery.

## v0.2.79 - 2026-11-17 (Draft; publication blocked)

Previous production: [v0.2.78](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.78).
Source: [uptaxai/uptax-integrations](https://github.com/uptaxai/uptax-integrations), baseline `8e962065b039b1039dd1fbd41ff787f4a7986ca5`, actual built candidate `e862db0befbbefc4679fdae72826233e8d36a646`. Exact frontend backport `8fde036ea584439158436f9b23727311a6ce62a9` includes the stalled-reporter fix from PR #38; it is retained in that PR's ancestry.

### Added

- Drake 2025 individual W-2/W2PR coverage, sparse W-2c correction, and bounded failure reports through the authenticated desktop session, as described in the historical candidate notes below.
- Draft-only Windows QA installs the actual published v0.2.78, upgrades the same directory using the frozen candidate, compares installed files, checks login rendering, and uninstalls on a disposable runner.

### Fixed

- Errors after importer process startup preserve the unknown import outcome. Prepared merged returns retain verification proof before registration resets it.
- A stalled optional diagnostic report no longer prevents the confirmed no-dispatch timeout result from appearing or the busy state from clearing.
- The preserved-payload build recipe now includes the reviewed importer-process runtime overlay and the exact corrected shipped-UI backport.

### Changed or removed

- Both independently extracted installers contain 2,697 physical files. Sixteen explained payload differences replace the generated frontend main asset, update desktop outcome/reporting code and native importer binaries, and record version/provenance. No JSON leaves were removed. Other frontend assets and bridge resources match v0.2.78.
- No public update channel was promoted. The old f607951d installer and its results below are superseded historical evidence only.

### Preservation and validation

- Candidate EXE: 185,489,548 bytes, SHA-256 `fe0eb6b43cf35dea2aed22a86ea4b3f953a451414960b9c5ee2a326879d8b11d`.
- Blockmap: 194,334 bytes, SHA-256 `fbc84d3f3cfca2bfe155a32baf3714e9fafea20d88594985b508e47e0d0a5d32`.
- latest.yml: 342 bytes, SHA-256 `dc40fb765a2b2390e2e275518e956adefd31b487fd59c237e1388d436d87b7b4`.
- Exact candidate packaging, updater metadata, x64 checks and 17 runtime dependency checks passed. Frozen manifest SHA-256: `79e41956b73b3d18c964cefc62c331f6082afb7be9a58a507effc67f7748537a`. Its pending install status records build time; the subsequent independent Windows report is authoritative for QA.
- [Windows QA run 44098195399](https://github.com/uptaxai/uptax-desktop-releases/actions/runs/44098195399) passed: 2,697 baseline and upgraded installed files matched, version 0.2.79.0/x64 verified, login rendered, uninstall completed. The earlier run failed at draft asset access before installation; workflow token permissions were corrected.
- Native importer tests: 1,103 passed. Shipped-UI backport: 2,295 passed, one skipped. Current frontend PR #38: 2,546 Node tests passed, one skipped; Vitest 455 passed, 21 skipped; forced TypeScript and focused timeout browser passed.
- The broader repository run remained non-green: 513 top-level checks passed, 123 failed, one ATX-offline suite skipped. Missing licensed Lacerte sheets account for most failures. Current producer probes were subsequently repaired and passed five checks with two unavailable historical-checkout cases skipped; that focused pass does not clear the full gate. Later validation-only source commits do not change the binary's built-source identity.

### Upgrade steps

- None for users while draft. Before publication, resolve and rerun the full source gate, reconcile the current production baseline, and run the source release verifier against the exact frozen assets. Preserve the tested bytes; a rebuild requires new validation and hashes.
- Production Telegram delivery still requires independently verified backend deployment, migrations, bot settings and worker state.

### Known limitations

- Publication remains blocked by the non-green source gate. Windows package QA does not establish complete tax reconciliation, live production Send, or production bot delivery.
- The frozen-plan verifier was run after QA and rejected publication with `Missing passing evidence: source-tests`; asset hashes, production baseline and payload comparison were checked before that failure.
- Retained K1PA screens 406Ã¢â‚¬â€œ414 in separate importer PR #233 lack a supported ordinary UI route and remain unverified; this candidate does not certify that separate feature.
- Draft assets are not a published release. The public production channel remains v0.2.78.


## Superseded candidate evidence (f607951d; retained for audit)

## v0.2.79 - 2026-11-14 (Draft, publication blocked after review)

Previous production release: [v0.2.78](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.78).
Source: [uptaxai/uptax-integrations](https://github.com/uptaxai/uptax-integrations), baseline `8e962065b039b1039dd1fbd41ff787f4a7986ca5`, candidate `f607951de775a622d3f8501dd63fe6966bf2a5ff`. The bundled UI backport is frontend `f15057c38108b8d15035809d0b00e0a0ad57deb9` from shipped frontend `db3ad80ea806299febfd47bf88c622a37336a483`.

### Added

- Drake 2025 individual W-2 input covers 260 writable fields on the main, additional-entry, and Ohio screens, including supported Box 12/14 and state/local rows. Separate W2PR input covers 64 writable destinations without treating Puerto Rico withholding as federal W-2 withholding.
- Sparse W-2c corrections update a uniquely matched saved original and retain omitted values.
- Failed Send to Drake jobs write a fixed stage, stable code, and one actionable local diagnostic. The shared desktop reporter queues a bounded, redacted report through the authenticated session. The merged backend alert code stores an outbox task for a shared Telegram bot; Drake is the enabled alert provider.
- A confirmed pre-dispatch Drake handoff-history timeout uses the same desktop reporter with a fixed code and report-only job ID. This installer bundles the original one-click UI backport from the exact shipped frontend source. Current-main frontend [PR #38](https://github.com/uptaxai/uptax-frontend/pull/38) carries that reporting change and a subsequent fix absent from this installer; backend [PR #77](https://github.com/uptaxai/uptax-backend/pull/77) renders its exact stage and cause in Telegram. Production Telegram alerts for this code require that backend change and server configuration.

### Fixed

- Registration and readback distinguish a proven no-write result, verified backup restoration, and an outcome requiring inspection in Drake. A verified imported return that fails to open asks for manual opening without another import. Importer exit and result status must agree before desktop success.
- Drake shell creation requires a confirmed empty client search and retains duplicate-client guards. Invalid or ambiguous values remain for review without replacing unrelated saved return values.
- Native field guards protect W-2 state identifiers, localities, dividend and mortgage names, foreign-country details, and taxpayer addresses while retaining valid independent fields.
- Read-only Drake window timeouts now name the exact stalled operation: client readiness, the home check before safe shutdown, or main-window identification before return registration. The fixed code and message are safe for the local diagnostic and reviewed Telegram alert. The code does not infer why Drake's UI Automation provider stalled; safe-close failures keep possible client-shell changes visible.

### Changed or removed

- Possible saved-return writes no longer prompt a blind retry. Drake support remains 2025; no supported tax year or return type is removed.
- The shipped frontend main JS asset, index.html, and bundle provenance change together for the timeout report. All other frontend assets, ATX, CCH, Lacerte, ProSeries, and other bridge resources are byte-identical to v0.2.78. Source-only OLT fixture tooling, Lacerte producer-contract tests, and Drake Online mapper safety repair are outside the desktop installer payload.

### Preservation and validation

- The results and hashes below describe the frozen `f607951d` installer only. They remain historical evidence for those bytes, not proof that the 2026-11-17 review fixes are packaged or that publication is ready. No installer was rebuilt or launched during this review.
- The v0.2.78 source and latest merged integration master are ancestors of this candidate. The actual published v0.2.78 installer and this candidate NSIS installer were extracted independently. Both contain 2,697 physical files; the candidate has exactly 15 reviewed payload differences: 12 changed, two added, and one removed generated UI asset filename replaced by the new main JS bundle. No JSON leaves were removed. All other shipped mapping and runtime resource hashes match v0.2.78.
- The final f607 exact-source `./run-tests.sh` exited 0 with **637 top-level checks, 0 failures, 0 top-level skips** using Python 3.12 and reviewed current-schema and historical producer roots; the nested CCH Python suite reported two skips. Standalone Drake .NET passed **1,102/1,102**, desktop npm passed **463** with **five skips**, and the isolated synthetic Windows UIA/background harness passed **32** scenarios with foreground unchanged. The clean shipped-UI backport passed 2,295 frontend tests with one skip. The initial diagnostic worktree run stopped after 456 passes and four setup failures before dependencies/catalog were synchronized; the corrected exact-source run passed. Earlier failed suite runs remain in the release evidence.
- The exact frozen f607 installer (185,489,677 bytes; SHA-256 `64b7b8e331fd3d89934e7f48222844045d31cfb3b31dcdbbc540aa7ab191b071`) passed updater-metadata, Windows x64 PE, and extracted 17-package dependency checks. Its blockmap SHA-256 is `e882df834fc732500627d060b721c6c041ae64e80ae582ac7a117d29683371fe`; `latest.yml` SHA-256 is `803ec6d2365a6d60b23cc8edb7fa4b1a3cbba3ade2e3a2a7e7b37e43e920d43a`. The isolated same-directory v0.2.78 to v0.2.79 per-user upgrade and installed-byte comparison passed: all 2,697 installed shipped files matched, with only the generated uninstaller extra. The corrected synthetic helper then exited 0 after isolated uninstall. Two earlier helper runs had returned an array of status text plus the EXE path and falsely reported that the removed EXE remained; the target directory had disappeared, and a fresh path-only rerun confirmed cleanup. After the user explicitly authorized direct launch, the frozen extracted f607 EXE started in a fresh isolated profile: ProductVersion 0.2.79.0, responsive main window, local bundled `/login` page loaded twice, and clean window close. The same exact candidate was then reopened with the isolated signed-in profile; its authenticated staff list returned row 187 for the prior synthetic Drake `client` timeout with an error line matching the local diagnostic. No new Send was attempted. These checks prove startup and stored-report visibility, not production Telegram delivery or a live failure with the new precise timeout codes.
- An earlier candidate's packaged synthetic prewrite failure reached a disposable backend and Telegram through one authenticated POST. An authorized synthetic UpTax-button Send subsequently failed at Drake client-stage automation timeout, wrote a safe fixed-line diagnostic, and appeared once in the authenticated production staff failure list. That proves production report storage, not production Telegram delivery. Separately, the current backend draft head `0db28f87d` passed an opt-in synthetic CI POST to outbox to worker to real Telegram probe at [run 43575874175](https://github.com/uptaxai/uptax-backend/actions/runs/43575874175), 1/1; the dedicated test bot credentials are permanent environment-scoped Actions secrets. No production backend deploy was performed in this work; any external deployment remains unverified.
- The exact frozen f607 packaged importer was run with a synthetic missing transfer, which failed before Drake dispatch at `preflight` with `TRANSFER_NOT_FOUND` and a fixed local diagnostic free of transfer content. The exact packaged desktop reporter made one authenticated CSRF POST to a disposable backend, drained its queue, appeared once in the staff failure list, and the outbox worker received Telegram HTTP 200. The isolated SQLite test passed 1/1; an unrelated board-summary queue signal logged a SQLite syntax error during setup. This proves the candidate bytes through the test backend and bot, not production bot delivery or the historical Drake UIA stall cause.
- An earlier UpTax handoff-fetch timeout occurred before desktop IPC and created no job or report in the tested live version. The packaged UI backport and desktop bridge cover this specific timeout synthetically; a live repetition in the exact candidate is unverified. Other pre-dispatch failures retain existing handling. The native timeout identifies the exact immediate failure (45-second UI automation watchdog); the underlying UI automation stall has not been established. A read-only native lookup after the failure found one registered synthetic shell whose saved bytes differ from the generated staging package. That check does not establish which values were saved. Inspect the return in Drake before any retry; no second Send was run.

- A later read-only STA UI Automation probe of the exact running Drake process timed out after 12 seconds on its first observation and completed in about four seconds on its second. Home Open/Create was disabled while a return window was active. No UI input, import, save, logout, or screenshot occurred. This supports intermittent UI Automation responsiveness with an open return; it does not identify the historical timed-out call or Drake's internal cause.

### Upgrade steps

- Publication is blocked pending a replacement candidate incorporating integrations [review fix `82a7ce43391ddb4da6695bdcaeacd0f36f944d8b`](https://github.com/uptaxai/uptax-integrations/commit/82a7ce43391ddb4da6695bdcaeacd0f36f944d8b) and a reviewed shipped-UI backport of frontend [fix `a9b8e617`](https://github.com/uptaxai/uptax-frontend/commit/a9b8e617). Build from the resulting exact committed sources; repeat source, packaged regression, inventory/preservation, startup and applicable install/update checks; freeze new asset hashes and a new manifest. Rerun the release verifier against the then-current production baseline immediately before any separately authorized publication. Do not relabel the old installer or reuse its test evidence for new bytes.
- Backend draft [PR #77](https://github.com/uptaxai/uptax-backend/pull/77) now includes a bounded recovery command for Telegram alerts stopped by a permanent API rejection. After correcting bot settings, an operator previews 1ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“20 explicit outbox IDs with `requeue_stopped_transfer_failure_alerts --alert-id <id>` and adds `--apply` only for eligible rows; sent alerts and attempt history are preserved. [Current-head CI run 43575134827](https://github.com/uptaxai/uptax-backend/actions/runs/43575134827) passed 51 PostgreSQL-backed focused tests with deployment skipped. An intermediate run 43572826500 stopped at inherited OpenAPI drift before tests; the merged backend main and a reviewed two-field schema sync resolved it. This is a recovery option, not evidence that the production worker or bot is active.
- The candidate installer was built locally without publishing. Confirm the merged backend Telegram alert code and migration 0123 are deployed, configure the server bot settings, and verify the worker before staff depend on production bot notifications; the pre-dispatch timeout alert catalog also requires draft backend PR #77. Current-main frontend PR #38 should pass review before subsequent frontend builds. Users should review every imported return and manual-completion report before filing.

### Known limitations

- The frozen installer contains two bugs confirmed in importer PR #194 on 2026-11-17: an error emitted after the importer process starts can be misclassified as a proven no-import result, and fresh registration of a prepared merged return can discard its merge proof before verification, rejecting valid preserved records. Both are fixed in `82a7ce43`; the old installer does not contain those fixes.
- The frozen frontend backport `f15057c3` awaits the optional diagnostic reporter before displaying a confirmed no-dispatch timeout. A reporter that never settles can leave the panel busy indefinitely. Frontend PR #38 fixes this in `a9b8e617`; it must be backported and packaged, rather than assuming the current-main source fix changes the frozen installer. Its synthetic stalled-reporter browser regression failed before the fix and passed afterward with no send or backend write; forced TypeScript and 10 focused handoff checks passed. Broader current-main checks remain non-green and are not release evidence.
- Production Telegram bot delivery is unproven: the deployed backend revision, migration 0123, bot settings, and worker status have not been verified in the target environment. Future integrations can use the same bot after their diagnostic and outcome policies are reviewed; only Drake alerts are enabled now. No desktop error screenshot is transmitted.
- The bundled shipped-UI backport's full `npm test` passed: 2,295 passed, zero failed, one skipped. Seven test-only Windows CRLF corrections resolved 11 failures reproduced on untouched shipped frontend source; focused browser and build checks passed. Current-main frontend PR #38 now includes equivalent test-only fixes and latest main `4d085553`: forced TypeScript and the synthetic pre-dispatch browser check passed at head `0064d04d`; full `npm test` had 2,437 passed, two inherited current-main checks failed, and one skipped. A separate Vitest run had 94 passed, one inherited Maryland member-percentage failure, and one skipped. The pre-dispatch production path remains unverified.
- W-2/W-2c/W2PR coverage is input mapping, not full federal reconciliation or filing clearance. Ambiguous or unsupported facts remain manual review items.
- No public update or EXE release has been created.

## v0.2.78 - 2026-11-12 (Published)

Previous production: [v0.2.77](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.77), source `6e99db12a28a298e749de9c7771cd54a55feede8`.

Actual built source: [8e962065b039b1039dd1fbd41ff787f4a7986ca5](https://github.com/uptaxai/uptax-integrations/commit/8e962065b039b1039dd1fbd41ff787f4a7986ca5). Separate test-only validation source: [fbb6a4ee5507d2aebf18cc5346b04617abcb9a7a](https://github.com/uptaxai/uptax-integrations/commit/fbb6a4ee5507d2aebf18cc5346b04617abcb9a7a). The tested installer was built from the first commit and was not rebuilt from the second; all2,157 packaging inputs and63 runtime overlays are byte-identical.

### Added

- Twenty-five guarded1120S candidate bindings: fiscal start/end, stock
  acquisition Other text, five columns for four-plus shareholder loans,
  Texas extension payment, California extension payment/prior credit and
  registration identifiers, Georgia PTE election/admission/contact fields,
  signed net income-adjustment statements, foreign entity address fields,
  the explicit positive basis-order election and original beginning face-loan
  principal. Principal is distinct from debt tax basis and the K-1 override.
  The profile has286 bindings, retaining all120 existing saved proofs;
  the166 candidates are not promoted by this release.
- Exact original1099-DIV ordinary/qualified amount receipts associate with
  already retained Schedule K amounts after received-K1 subtraction. No
  additional native dividend amount is created. Incomplete sources and
  book-dominant totals remain review items.
- Typed original/context conservation and field-specific review receipts for
  state, owner, period and representative facts, including null/zero/false.
  The matching backend source-conservation candidate is
  `bdcbc0128cac7a1c63cb92685c46549c4dcadfb7`; it requires separate deployment.

### Fixed

- Large-return preparation no longer repeatedly scans the full set of source
  paths when propagating deferred-input relationships. Exact raw path boundaries,
  original values, dependency decisions and review receipts are preserved.
- Source accounting and review-task matching use per-conversion indexes instead
  of rescanning every manual/deferred item for each source group. The earliest
  matching task, source-less fallback and stable report order are unchanged;
  review receipts are retained rather than removed to reduce processing time.
- Review reports explicitly warn when a present audit file cannot be read or
  exceeds the existing report size limits. Detailed source/preparer information
  and counts are marked incomplete; normal missing early-stage files do not
  trigger the warning. Original artifacts and read limits remain unchanged.
- Lacerte connection waits tolerate bounded foreground activation and identify
  unavailable data folders and connection stages. A unique hidden loaded
  workspace can be restored without starting a duplicate application.
- Contents navigation focuses the actual navigation control before typing a
  screen number, checks focus at each input boundary, and does not click a
  tax-input body while navigating. Foreground, modal, client-identity and
  active-data-path guards remain enforced.
- Dynamic loan records validate exact original cents before the existing
  whole-dollar formatting, preserving physical row/owner identity and exact
  original receipts. A malformed original cannot become valid by rounding.
- Explicitly omitted live return facts no longer authorize an inferred
  IRS-discussion blank command. The report requests recomputation and retains
  independent cached amounts and ordinary explicit-answer behavior.
- Saved-verification and promotion remain unavailable for new fields whose
  complete native reader/proof protocol is unqualified. Missing identity or
  linked destinations withhold dependent original receipt credit.
- Qualified full-name links accept unambiguous ASCII case differences between
  current owner and basis originals, including repeating loan records. Raw
  source names and full-TIN identity guards remain intact.
- A positive debt tax basis that rounds to zero uses the basis-only zero
  command instead of invoking the principal default. Exact original cents and
  complete parent/detail conservation remain required.
- An explicit zero ending-buildings balance uses its field-specific zero
  command instead of importing one dollar. Actual one-dollar balances remain
  amounts; nonzero balances rounding to the automatic default need review.
- An explicit zero shareholder ownership now stops Send before import.
  Lacerte can otherwise substitute calculated stock and K-1 percentages.
  Both percentages remain exact manual originals until a safe zero input is
  qualified; deferring unsupported fields cannot bypass this stop.
- Basis-row nondeductible amounts now explain the missing current-year,
  adjustment, replacement or carryover classification. They remain separate
  from the allocated current expense and are not added as a second carryover.
- The current public ProSeries1040 fix is preserved: Send stops before any
  create/update when a saved return remains unreadable after lookup retry,
  since it could hide the same tax ID. This replaces the published warning
  followed by an import and preserves the other ProSeries workflow.

### Changed or removed

- Removed behavior: interpreting explicit return-fact omission as an unanswered
  IRS-discussion election, and rejecting complete dynamic loan populations
  merely because their original amounts contain cents.
- Existing import-only Send remains the default. It does not verify saved
  values. Existing hand-entered amounts can remain and accumulate alongside
  imports; review the resulting return and report.
- No UI, dependency or updater-feed change. Other tax software behavior is
  preserved apart from the current public ProSeries safety fix stated above.
  Supported Lacerte file routing remains TY2025:1040.IB5,1065.PB5,
  1120.CB5,1120S.SB5 and990.RB5. No filing/payment action is added.

### Preservation and validation

- The build preserves published v0.2.77, including the ProSeries1040 profile's
  126 bindings, all frontend files, importer, ATX and CCH resources. Every
  changed/new Lacerte runtime resource is explicitly inventoried and checked
  against source; no previous mapping or proof is removed.
- The preceding frozen mapping-source assembly passed1,113 composed tests with
  zero failures/skips. Additional startup/lookup source tests passed246 cases,
  an exact packaged-byte replay passed69 cases and direct packaged Find/startup
  replay passed44 cases. These checks overlap and are not a coverage percentage
  or proof of a saved Lacerte return.
- Path-relation and source-accounting regressions exercise the actual production
  functions and fail the old repeated-scan work bounds. The optimized paired
  fixtures retain byte-identical public results and complete private diagnostics.
  A28,033-leaf synthetic case completed in8.3seconds and retained its full
  95.7MB diagnostics; the old implementation exceeded a240second measurement
  limit. No old full-size output comparison is claimed for that timed-out case.
- Exact-installer extraction, dependency/updater/architecture checks and
  relevant synthetic startup/update evidence must be recorded in the final
  release manifest. This source entry does not claim an unperformed install
  or an unfinished release gate passed. No publication occurs during building.
- Full-repository validation is retained separately from scoped Lacerte
  results. Known licensed-template, unrelated source-role and timing-sensitive
  test failures are reported as failures rather than passing evidence.
- The optimized runtime passed 1,135 focused source tests with no failures or
  skips, eight actual packaged workflow cases, two packaged performance cases,
  and installation verification of 2,697 physical files and 302 ASAR members.
  The installed working profile was preserved. The final validation manifest
  distinguishes these overlapping checks from complete native-return coverage.
- The separate validation harness retains the original historical serializer contract
  separately from the current producer review and supplies a tracked,
  deterministic offline OLT business-fixture generator. These changes preserve
  existing assertions and do not change the tested application payload.
- Drake native-runtime/catalog and original-mapper drift failures are excluded
  from the required passing scope for this release by explicit user direction.
  They remain recorded as failures; other required checks remain mandatory.

### Upgrade steps

Install the Windows x64 update and review the imported return and report before
filing. Deploy the separately reviewed backend source-conservation change to
provide its additional originals; an EXE cannot add omitted server JSON facts.
If an earlier unpublished 0.2.78 or a higher unpublished version is installed,
run this installer manually: the automatic updater does not replace an equal
version or automatically downgrade a higher one.

### Known limitations

Complete1120S mapping and full saved/reopened native qualification remain open.
Explicit zero shareholder ownership currently requires manual review; this
release stops the send rather than importing a different calculated allocation.
New candidates, false/zero clearing, broad source domains, complete statement
readback and existing-client overlap need their documented qualifications.
Other form profiles remain subject to their existing candidate/manual limits.
Actual remote-user connection causes are not established by synthetic fixtures.
The excluded Drake checks do not certify native Drake import behavior or resolve
the outstanding original-mapper drift review. Drake source and packaged importer
resources are preserved from the previous production release.
Large audit artifacts can exceed the HTML report reader's size limits; an
explicit warning identifies incomplete detail/counts. Retained job artifacts
remain necessary for the complete input ledger; oversized files are not claimed
to be fully displayed by the HTML report.
Publish readiness requires the final exact-artifact release gate and truthful
evidence; generated files or test counts alone do not certify it.

The complete unchanged repository run finished with 628 passing suite commands and four failures. Two Drake failures remain failed and are excluded by explicit user instruction. The other two were validation-harness defects repaired in the separate test-only source above; actual reruns passed33 Lacerte,168 OLT and135 CCH tests with zero skips. The required non-Drake checks pass as a composed validation; the raw whole-repository command is not represented as a zero-exit run.

Exact installer SHA-256: `4f638f989963379d2ee43646080baeb53b3ae8e605cebbb6f3ff74e56a844ebe`. Detailed sanitized validation and asset hashes: [release-validation.json](https://github.com/uptaxai/uptax-desktop-releases/releases/download/v0.2.78/release-validation.json).


## v0.2.77 - 2026-11-11 (Published)

Previous production release: [v0.2.76](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.76).
Source: [uptaxai/uptax-integrations](https://github.com/uptaxai/uptax-integrations), baseline `c3e1ca4bd38fac2ff1a424f90c36fab20c5806ee`, candidate `6e99db12a28a298e749de9c7771cd54a55feede8`.

### Added

- The ProSeries 2025 Form 1040 preview supports the locally proved combination of six partnership K-1 copies and two W-2 copies. Its bundled native profile grows from 82 destinations in v0.2.76 to 126 (40 verified and 86 candidate), with no previous destination removed or downgraded. Candidate mappings and saved-value diagnostics have the native proof and coverage limits stated below.
- Guided OLT source adds mappings and workflows for 1040, 1065, 1120, 1120S, and 990. Guided ProConnect source adds routing and 1040, 1120S, and 990 mapping changes. These browser-extension sources are not packaged in this Windows installer. Bundled CCH resources remain unchanged from v0.2.76; the separate ProSeries 1120S audit is not included.

### Fixed

- New-client ProSeries Send creates a blank 1040 on the user's installation, waits until ProSeries saves a readable file, and restores the converted `.25I` so HomeBase registers the client.
- Restore selects Form 1040 even when ProSeries last showed a different return type. The opener selects the 1040 HomeBase view before locating the exact saved return.
- If the exact HomeBase row remains selected without opening, Send checks that ProSeries is still at HomeBase with no dialog or other return open, then tries the exact saved path through File > Open Client.
- Saved-client lookup retries unreadable files, then skips any still unreadable file with a warning; an exact readable tax-ID match requires approval before update. Native copy setup recovers foreground focus and tolerates the observed form-label tooltip.
- Lacerte Client Info navigation retries an absorbed tab click while retaining exact client and tax-ID verification.

### Changed or removed

- Removed behavior: directly writing an undated annual estimated-tax total to a calculated Form 1040 payment cell. The affected send stops before import because that route produced an inconsistent saved tax result.
- ProSeries support remains limited to the 2025 Form 1040 preview and an attested local native profile. This release does not add ProSeries 1120S Send.
- Release tooling can hash large source diffs without a child-process output limit; source tests accept integration-specific backend roots. These changes do not alter the desktop import workflow.

### Preservation and validation

- Candidate source descends from the published v0.2.76 source. The exact v0.2.77 installer retains all 2,022 baseline bridge files; its bundled ATX and CCH resources match the baseline byte for byte. Extracted payload comparison found 63 added, 31 changed, and no removed paths, with a recorded review reason for every difference.
- An earlier synthetic new-client run wrote and read back 11 of 11 planned inputs across six K-1 and two W-2 copies, requested Full Calc, and reopened the saved return. Exact-source scoped checks for this rebuilt candidate passed: ProSeries 274/274, desktop 401 passed with 5 optional CCH skips, release tools 19/19, and pinned Lacerte producer checks 20/20.
- Exact new installer SHA-256 is `6c9f4f9d001861a76482e8a8c455cc13357762375fdd19c714f0f7391ad44018`; blockmap SHA-256 is `00bac174b5512dedb7cc671d9ac0f88fd67288eb45b254f6b753e94ad01f5385`; `latest.yml` SHA-256 is `2dec2aa39dfcde1dd31b18901e771791c8944ff81ff275e2cc9ed747d4f2da65`. Package metadata passed and the exact payload was inventoried.
- The new build completed the scoped mapped-input workflow, saved and reopened the return, and verified 34 of 34 planned inputs plus 2 of 2 calculated checks. The UI reported `PROSERIES_PARTIAL` because 16 dependent calculated checks require review, 24 candidate mapping values remain, and 44 source items still need entry. Complete JSON coverage and calculated Form 1040 line parity remain unproven; the user accepted these disclosed limits for publication.
- The full repository suite has not passed: an earlier run recorded 557 passed and 8 failed, and the current required run reported failures. Inherited Drake failures and extension-only OLT failures remain excluded from this Windows EXE decision, not counted as passes. The exact rebuilt installer passed synthetic v0.2.76-to-v0.2.77 install/update and the release gate. The five release assets were published and downloaded again with matching hashes.

### Upgrade steps

- Install the Windows x64 update and review the saved tax return in ProSeries before filing.

### Known limitations

- Complete 1040 JSON coverage and calculated-line reconciliation are not established. A saved-client file that remains unreadable after lookup retry is skipped with a warning; it may conceal a tax-ID match and lead to a duplicate client. Review the warning and saved client before filing.
- An undated annual estimated-tax total has no proved native ProSeries input route and stops before import.

## v0.2.76 - 2026-11-05 (Published)

Previous production release: [v0.2.75](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.75).
Source: [uptaxai/uptax-integrations](https://github.com/uptaxai/uptax-integrations), baseline `17d1d6433be1974e879281c9fb97ccba4796abd7`, candidate `c3e1ca4bd38fac2ff1a424f90c36fab20c5806ee`.

### Added

- None.

### Fixed

- Send to ProSeries remains visible for a 2025 Form 1040 when the desktop cannot use its local ProSeries profile. The disabled action explains whether ProSeries 2025 or its verified profile is unavailable.

### Changed or removed

- Removed behavior: silently hiding Send to ProSeries when profile validation fails. Import remains blocked until the local ProSeries installation and profile pass the existing checks.
- No mapping coverage, supported tax year or return type, or other tax-software integration changes are intended. ProSeries 2025 Form 1040 remains the public route with 82 packaged destinations: 11 verified and 71 candidate.

### Preservation and validation

- The candidate is based on the exact published v0.2.75 source and builder preservation inputs. The button change touches frontend visibility and fixed-code profile-status plumbing; it does not alter the converter or native import.
- The installer build and its required package checks completed; staged EXE, blockmap, and updater-metadata hashes matched the local build. At the user's request for an urgent build, optional source tests, a full installer payload comparison, and live ProSeries verification were skipped. No skipped check is presented as a pass.

### Upgrade steps

- Install the Windows x64 v0.2.76 update. If Send to ProSeries is disabled, read its explanation and check the ProSeries 2025 installation or contact UpTax for a profile matching that ProSeries build.

### Known limitations

- This update exposes the reason for an unavailable ProSeries route; it does not make an unverified ProSeries version compatible.
- The converter does not map every possible 1040 JSON input. Unmapped facts still require preparer handling, and candidate mappings require review. This update was not live tested on the affected client PC.

## v0.2.75 - 2026-11-04 (Published)

Previous production release: [v0.2.74](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.74).
Source: [uptaxai/uptax-integrations](https://github.com/uptaxai/uptax-integrations), baseline `b156d7c83965fbd43aaf876f4cff1144f0308a04`, candidate `17d1d6433be1974e879281c9fb97ccba4796abd7`.

### Added

- None.

### Fixed

- A new ProSeries 1040 client can create a native blank from the supplied form plan without requiring a private form-list file that is absent from the installer.
- Saved-return verification handles an empty list of fields needing repair in Windows PowerShell and accepts ProSeries' trailing-dot format for whole-dollar W-2 wages.
- Full Calc attempts guarded foreground recovery after the idle wait before reporting that the return lost focus.

### Changed or removed

- Removed behavior: None. Existing-client updates, the Full Calc workflow, the v0.2.74 interface, other integrations, and supported tax years remain. ProSeries 2025 Form 1040 remains the public route with 82 destinations: 11 verified and 71 candidate.

### Preservation and validation

- The v0.2.74 built source is an ancestor of candidate `17d1d6433be1974e879281c9fb97ccba4796abd7`; the complete source diff has seven changed files, including version/build metadata and the release changelog. No mapping files changed.
- The exact v0.2.75 installer extraction matches its build output across 2,608 files. Expanded v0.2.74 and v0.2.75 payloads each contain 2,910 files: seven changed, none added or removed, and no removed JSON leaves. Mapping, converter, and generated-profile files are unchanged; eight checked ProSeries scripts match the candidate source. The packaged app reports v0.2.75, the intended source and frontend revisions, no test mocks, and the Send button.
- A live synthetic new-client run using the candidate source created a native blank and `.25I`, verified five of five written inputs with zero missing, ran Full Calc for wages and withholding, saved, and reopened the return. This run does not substitute for testing the exact packaged installer.
- The package and packaged updater checks passed. The desktop serial rerun passed 382 tests with zero failures and five CCH-specific skips; 197 ProSeries JavaScript tests, eight offline PowerShell suites, and 13 release-gate regression tests passed. The first JavaScript run differed on one generated-file line-ending assertion in the detached worktree; its normalized rerun passed. The exact-artifact release-gate result is retained with the release manifest.
- The broad `./run-tests.sh` run was attempted but did not finish. It recorded 65 passing suites before a .NET test failed because vendor templates were missing and a Drake drift test reported pinned-hash drift; the run was stopped at a bounded point. These failures did not occur in the scoped ProSeries checks above.

### Upgrade steps

- Accept the Windows x64 UpTax update or install the v0.2.75 installer. Review the ProSeries return before filing.

### Known limitations

- The converter does not map every possible 1040 JSON field. Unmapped facts remain manual items and candidate mappings require preparer review.
- The synthetic run does not prove compatibility with every ProSeries installation or every 1040 form combination. The exact installer was staged and extracted offline but was not installed and reopened on this PC because an existing UpTax instance was running and NSIS installation changes shared registry, shortcuts, and user profile. A live end-to-end import or update check of this installer was therefore not performed.

## v0.2.74 - 2026-11-04 (Published)

Previous production release: [v0.2.73](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.73).
Source: [uptaxai/uptax-integrations](https://github.com/uptaxai/uptax-integrations), baseline `896ab402f35c8f6bf1bb6647ed18e74556cb6d7f`, candidate `b156d7c83965fbd43aaf876f4cff1144f0308a04`.

### Added

- None.

### Fixed

- Send to ProSeries uses ProSeries' own `SaveDirectory` for saved-client lookup and `.25I` placement, even when a stale UpTax environment override names another folder.
- A new 1040 send creates and checks a ProSeries-native blank return with its required forms before writing the client `.25I`.
- Three-copy partnership K-1 checks follow saved native copy identities rather than XML form order. A freshly ProSeries-created blank can supply the K-1 template after its same-run hash and native shape are checked; duplicate and mismatch guards remain. UpTax reports a specific native-proof error when those checks fail.

### Changed or removed

- Removed behavior: None. Existing-client updates, Full Calc, supported tax years and return types, and the v0.2.73 frontend remain. The 1040 profile still has 82 destinations: 11 verified and 71 candidate.

### Preservation and validation

- The v0.2.73 built source is an ancestor of this candidate. The installer builder used the exact published v0.2.73 EXE and extracted payload as its preservation baseline.
- Exact installer extraction matches the build output across 2,608 files. The expanded v0.2.73 and v0.2.74 payloads each have 2,910 files: nine changed, none added or removed, and no removed JSON leaves. Mapping, converter, and generated-profile files are unchanged; the 1040 profile remains 82 destinations (11 verified, 71 candidate).
- Packaged dependency, bundled-resource, installer-version, blockmap, updater-metadata, and synthetic updater-window checks passed. Desktop tests passed 382 with zero failures and five CCH-specific skips; 197 ProSeries JavaScript tests, eight offline PowerShell suites, and 13 release-gate tests passed. The initial desktop run had one timing-sensitive test failure that passed standalone and in the serial full rerun. The initial ProSeries JS run lacked an ignored workspace; after creating it, the serial suite passed.
- A live ProSeries import was not run at the user's direction. New-client and multi-copy K-1 behavior remains unverified live. The exact-artifact release gate and production publication are pending in this draft.

### Upgrade steps

- Accept the Windows x64 UpTax update or install the v0.2.74 installer. Review the ProSeries return before filing.

### Known limitations

- The converter does not cover every possible 1040 JSON field. Unmapped facts remain manual items, and candidate mappings require preparer review.
- A live new-client or multi-copy K-1 import was not performed for this corrective build.

## v0.2.73 - 2026-11-04 (Published)

Previous production release: [v0.2.72](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.72).
Source: [uptaxai/uptax-integrations](https://github.com/uptaxai/uptax-integrations), baseline `e4939708c5cd6b66f7490c2d1f8faf19e365ecb9`, candidate `896ab402f35c8f6bf1bb6647ed18e74556cb6d7f`.

### Added

- Send to ProSeries for 2025 Form 1040 converts supported UpTax JSON inputs into a ProSeries `.25I` return. It finds a saved client by full SSN, updates that return or creates a new one, opens it, runs the guarded Full Calc command, saves, verifies supported inputs and calculated outputs, and reopens it for preparer review.
- The Send dialog reports conversion, client lookup, file writing, opening, calculation, saving, and verification separately. A repeat click safely replaces an earlier UpTax ProSeries job.
- The packaged 1040 profile has 82 destinations: 11 verified and 71 candidate. Candidate writes are marked for preparer review.

### Fixed

- An existing matched client is backed up before mapped inputs are updated. Unnamed fields are preserved; duplicate matches or unreadable client files stop the send.
- The 1040 import no longer retypes written fields on screen to trigger calculation.
- Unexpected nested contact facts in the 1040 JSON are recorded as unmapped items instead of being silently omitted ([source PR #166](https://github.com/uptaxai/uptax-integrations/pull/166)).
- The source release preservation gate can review this large ProSeries diff without hitting its prior 1 MB output limit.

### Changed or removed

- Removed behavior: screen retype in the new ProSeries 1040 route. The eight-second idle guard remains before native ProSeries input.
- ProSeries catalogs for 1120-S, 1120, 1065, and 990 are included as source work, but this release does not enable their public ProSeries imports. No previously supported tax year, return type, or mapping was intentionally removed.
- The Windows installer bundles the UpTax interface and keeps the GitHub update feed. ATX, CCH, Drake, and Lacerte resources from v0.2.72 are retained.

### Preservation and validation

- The published v0.2.72 source is an ancestor of candidate `896ab402f35c8f6bf1bb6647ed18e74556cb6d7f`. The reviewed source diff adds ProSeries converter, mapping catalogs, native import, desktop bridge, tests, packaging, documentation, the contact-census correction, and the release-gate output-limit fix.
- Focused desktop ProSeries tests passed 52/52 as recorded in the source release entry. Packaged-payload comparison, mapping regression, synthetic install/update, broad source tests, and the final release gate must be recorded here from the exact final installer before publication; none is claimed as passed in this draft.

### Upgrade steps

- Accept the Windows x64 UpTax update or install the 0.2.73 installer. Review each ProSeries return before filing.

### Known limitations

- The 82 packaged destinations do not cover every possible 1040 JSON input. Candidate mappings and unmapped inputs need preparer review; an imported return is not automatically ready to e-file.
- Full Calc has saved-output proof for selected wages, withholding, interest, pension or fully taxable IRA, and partnership K-1 cases. Other calculations remain unproved or unresolved; the current installed-app return has not completed end-to-end verification.
- Firm loading has shown a server-side database failure in an installed session. The responsible team is handling it separately; this desktop release does not change the server.

## v0.2.72 - 2026-11-04 (Published)

Previous production release: [v0.2.71](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.71)
Source: https://github.com/uptaxai/uptax-integrations, baseline 830d40c53e8c6507c9e7fb2ba053b62ca4f6d2e9, candidate e4939708c5cd6b66f7490c2d1f8faf19e365ecb9.

### Added

- None.

### Fixed

- CCH 2025 individual imports assign one sequence of activity numbers across partnership, S-corporation, and fiduciary K-1s. Mixed K-1 returns no longer reuse an activity number and fail while updating a later K-1 form.
- If CCH creates a return before rejecting a form, Send tells the preparer to inspect that return in CCH Return Manager before retrying. A partial import no longer triggers an automatic resend solely to fill a spouse SSN.

### Changed or removed

- Removed behavior: None relative to v0.2.71.
- CCH K-1 unit and instance numbering changed for mixed K-1 types. No CCH field binding or mapping key was added or removed. Supported tax years, return types, installer configuration, ATX and Drake work from v0.2.71, and other integrations are preserved.

### Preservation and validation

- The published v0.2.71 source is an ancestor of the candidate. The reviewed source diff changes the CCH writer, Send failure handling, their regression tests, the desktop version, and the source changelog.
- Native CCH synthetic imports and exact-client re-exports retained every submitted value across two partnership K-1s, one S-corporation K-1, and one fiduciary K-1. The desktop suite passed 335 tests without skips, and the CCH Node suite passed 494 tests. Focused CCH source tests passed 123 cases with four existing skips; the published v0.2.71 source passed 116 cases with the same four skips.
- The extracted published v0.2.71 and candidate installers each contain 2,796 payload paths. Twelve reviewed paths changed, none were added or removed, and no JSON mapping leaves were removed. Four ATX bridge files differ only by CRLF versus LF line endings; their normalized contents match. The four CCH profiles and five ATX templates retain their published hashes.
- The initial full repository run stopped after 227 runner suites because C: ran out of space. A retry with free disk passed the focused Lacerte broker/K-1 mutation test and 67 further Lacerte suites before the broad run was stopped after known failures. The native Drake suite still needs licensed Drake 2025; the Drake Online extension drift predates this release and is outside the user-directed desktop scope. A CCH metadata guard failed against older backend producer checkouts, then passed 128 tests with two skips against reviewed backend commit `1a27b874ae41646bdb7adb179c9d064781fab9ea`. All six ATX offline package cases passed, and ProSeries 1120-S source coverage proved 358 of 358 end states. The broad repository run did not pass; the release plan records the scoped validation and remaining limitations.

### Upgrade steps

- Accept the UpTax update or install the new Windows x64 installer.

### Known limitations

- A previous CCH import error may have created a partial return. Inspect it in CCH before retrying; this release does not repair an already partial real-client return.
- CCH fields listed for manual entry still require preparer completion and review. The affected real-client return has not been resent or recalculated with this release. The Windows installer is unsigned.

## v0.2.71 - 2026-11-04 (Published)

Previous production release: [v0.2.70](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.70)
Source: https://github.com/uptaxai/uptax-integrations, baseline 474ac7620bf23ff41c39b86cf0b4f98b9a4c8e95, candidate 830d40c53e8c6507c9e7fb2ba053b62ca4f6d2e9.

### Added

- No new return type or tax year.

### Fixed

- ATX Form 1040 sends include source-backed 1099-G unemployment and dividend payer inputs when the separate source document list omits them.
- Dividend and interest payer worksheets keep Schedule B in the ATX package.
- An existing ATX return send compares saved Schedule 1 unemployment with the UpTax source amount and flags a difference for preparer review.
- ATX can match an existing Form 1065 return by EIN and legal name. Form 1040 review notes group calculated totals and blank or zero inputs.

### Changed or removed

- No supported mapping was intentionally removed. The v0.2.70 Drake changes remain in the source used for this build.

### Preservation and validation

- Desktop tests: 328 passed, 5 skipped. All four ATX offline whole-return suites passed, including existing-return replay. Importer smoke and Windows update checks passed. An attended send verified matching dividend amounts and a repeat update of the same ATX return. A separate unemployment send correctly stopped on a taxpayer ID mismatch before import.
- The broader repository test run was attempted but did not pass because of pre-existing Drake Online drift and backend contract failures. It is not passing evidence for this release.

### Upgrade steps

- Accept the UpTax update or install the Windows x64 installer.

### Known limitations

- A taxpayer ID mismatch requires correction from confirmed records before ATX import. Preparers must review saved forms and calculated amounts before filing. The installer is unsigned.

## v0.2.70 - 2026-11-01 (Published)

Previous production release: [v0.2.69](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.69)
Source: https://github.com/uptaxai/uptax-integrations, baseline 1f466d50d2e973de6063669614a8df27ee3777c3, candidate 474ac7620bf23ff41c39b86cf0b4f98b9a4c8e95.

### Added

- Drake 2025 can import a source-backed Form 1095-A policy when the policy and tax-family facts agree.
- Drake Form 1125-A can carry reconciled, source-described Other costs. A source-labeled purchases amount can fill the verified purchases field.

### Fixed

- If Drake asks for sign-in during client lookup, UpTax tells the preparer and resumes the same send after sign-in. Read-only searches now have a deadline.
- Drake 1120-S identity and Page 1 deductions use verified fields. Unsplit officer pay and wages remain for manual review.
- Form 1098 uses the routed deductible interest and Schedule A tax amounts while retaining the original Box 1 amount separately. A zero deductible share clears an older saved deduction.
- Invalid or ambiguous capital sales, W-2s, 1099-DIV payers, 1099-R payers and shareholder K-1 groups stay out of Drake as complete groups. Independent valid records can still import.
- A readable intact transfer is not refused solely because it is marked not ready or pro forma. A supported pro-forma 1120 import displays the fax-or-mail filing warning.

### Changed or removed

- No supported tax year, return type or previously shipped mapping was removed. ATX, Lacerte, CCH and ProSeries packaged resources retain their v0.2.69 bytes.
- CCH no longer refuses a readable file solely because of a readiness flag; its unsupported 1120 package still stops before import.

### Preservation and validation

- The published v0.2.69 source is an ancestor of the built commit. Both actual installer payloads contain 2,796 paths; 10 reviewed paths changed and none were added or removed.
- The full pinned source run passed 523 suites with no runner failures or skips. The exact built checkout passed 983 native Release tests with no failures or skips. Packaged importer preflights matched v0.2.69, and packaged updater and Drake review window checks passed.
- The isolated Windows harness passed all 32 synthetic scenarios with the same assertions and a longer test wrapper deadline. No live client saved-return calculation has been verified with this installer.
- A separate-account install or upgrade was not repeated because installer and updater inputs are unchanged. The foreground window changed during the extended packaged-DLL harness; that observation does not identify a cause.

### Upgrade steps

- Accept the UpTax update or install the new Windows x64 installer.

### Known limitations

- Preparer review items still require completion and calculation in Drake before filing. UpTax does not infer missing ownership, labor splits or prior-year carryovers.
- Existing uncertain send outcomes must be reconciled in Drake before repeating a file. The affected saved client returns have not been verified with this version.
- This Windows installer is unsigned.

## v0.2.69 - 2026-10-31 (Published)

Previous production release: [v0.2.68](https://github.com/uptaxai/uptax-desktop-releases/releases/tag/v0.2.68)
Source: https://github.com/uptaxai/uptax-integrations, baseline 5066154128d3174471df0a8e9f9bfe8b833953b0, candidate 1f466d50d2e973de6063669614a8df27ee3777c3.

### Added

- Release verification requires source provenance, installer comparisons, and evidence before publication.

### Fixed

- A saved Drake import finishes even when sign-in or opening the return needs attention. UpTax removes its extra sign-in confirmation and limits the optional opening step to 60 seconds.
- Drake failures before import begins are reported as failures instead of uncertain outcomes. The progress card names Drake and displays saved-return review instructions.
- CCH receives the supported S-corporation K-1 section 179 deduction through the existing verified destination.

### Changed or removed

- Removed behavior: None relative to v0.2.68. ATX and Lacerte retain their published behavior and resources.
- No tax-year or return-type support is removed. The hosted interface and previously shipped private profiles remain in use.

### Preservation and validation

- The baseline installer is tied to source commit 5066154128d3174471df0a8e9f9bfe8b833953b0. Shipped dependency versions and private resource hashes are recorded in the release input manifest.
- All 33 initially failing suites also failed on the published source under the same conditions. Reviewed backend contexts, Python 3.12 and test-only corrections resolve the shared failures. ATX and Lacerte runtime code is unchanged.
- The extracted payload comparison covers 2,796 files: no files or JSON mapping keys removed. All five ATX templates, 101 ATX bridge files, 189 Lacerte bridge files and four CCH profiles match their published hashes. The ATX template README has only a newline-format difference.
- Installer metadata, packaged importer smoke checks and synthetic updater-window checks passed. Thirty synthetic Drake Windows scenarios passed using assemblies whose hashes match this installer.
- All 522 suites passed across the full source run and targeted reruns at validation commit 36fd98790c795653ef76d4eb8159b47ace82a7f4. The initial run had a stale generated test inventory and Windows process failures; the inventory was refreshed and affected suites passed on rerun. This maintenance changes no packaged code or build inputs; the installer remains built from 1f466d50d2e973de6063669614a8df27ee3777c3. Two optional unpublished CCH prototype classes remain unverified.
- The test installation updated from 0.2.68 to 0.2.69 and reopened. Synthetic updater blocking, failure and exit checks passed. Full attended negative-case testing and browser-storage retention after upgrade were not completed.

### Upgrade steps

- Accept the update in UpTax, or install the new Windows x64 installer.

### Known limitations

- Drake may still require its own sign-in after reopening. A saved import does not need to be sent again for that reason.
- Review manual items and reconcile saved returns before filing. A successful import does not establish complete mapping coverage or matching tax calculations.
- The existing Windows packaging is unsigned.
