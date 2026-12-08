## 5.3 Recommendations

The recommendations below come from the findings across Sections 2 to 5. Each one is linked to the SE Code clause and the ethical theory that support it. We have focused on changes that are realistic for a small, free, open-source app, since most of them would take little time to make. This matters for both theories: for Mill, a cheap change that helps any group of users increases overall wellbeing, and for Kant, it removes a reason for treating some users as less important than others.

| No. | Recommendation | Finding it addresses | Code clause and theory |
|---|---|---|---|
| 1 | Add a short in-app notice explaining that data is stored only in the browser, how it can be lost, and how to export or delete it | No privacy notice or terms of use (Part 1, Issue 1; Section 2) | 3.12 and 1.03; Kant: users are owed an understanding of how their data is handled |
| 2 | Remind users to export a backup, and warn them that clearing browser data will delete their habits | All data is lost if browser storage is cleared (Part 1, Issue 2; Section 3) | 3.13 and 3.14; Mill: data loss is a serious harm that is cheap to prevent |
| 3 | Add a setting to turn off streaks, achievements and pop-ups | There is no option to turn these off (Section 4, S4-T6) | 4.01; Kant: users should stay in control of their own goals |
| 4 | Warn users before a streak resets, and explain how "Done Y'day" works | Streaks reset to 0 without any warning (Section 4, S4-T5) | 1.02; Mill: less frustration without losing the motivation |
| 5 | Reword achievements that mock users, such as "Procrastination looks good on you!" | Three achievements make fun of normal actions (Section 4) | 4.01; Kant: users should be treated with respect |
| 6 | Give every icon button a name, label the form fields, let Esc close the pop-up, and allow zooming | Unnamed controls, a pop-up that traps keyboard users, and blocked zoom (S5-T4, S5-T5, S5-T6, S5-T8) | 1.07; Kant: equal access for every user |
| 7 | Increase the contrast of the streak counter and blue buttons to at least 4.5:1 | Contrast of 1.77:1 and 2.84:1 (S5-T7) | 1.07; Mill: helps users with low vision at almost no cost |
| 8 | Add an automated accessibility check, such as Lighthouse or axe, to the existing build tests | 17 test files but no accessibility testing | 3.10: adequate testing |

We see recommendations 1, 3 and 6 as the most important, because both theories support them. Recommendation 3 is the hardest to decide. A utilitarian might keep rewards switched on by default if they help most users, while a Kantian would insist that users can switch them off. An optional setting, with rewards on by default, satisfies both views: users who are motivated by streaks keep them, and those who find them stressful can turn them off.
