## 5.1 Accessibility and the SE Code

In Part 1 we pointed out that DoHabit follows the system's light and dark mode, but that this did not show the app was accessible (Issue 4). In Part 2 we tested the main screens against WCAG 2.2 Level AA (World Wide Web Consortium, 2024) by using the app with the keyboard only, checking the browser's accessibility tree and measuring colour contrast. Five of the nine tests failed (see Appendix: Section 5 Test Log, S5-T1 to S5-T9). This section applies clauses 1.07 and 3.10 of the SE Code (ACM/IEEE-CS Joint Task Force on Software Engineering Ethics and Professional Practices, 1999) to these results.

### Clause 1.07: diverges

Clause 1.07 asks engineers to consider disability and other factors that can reduce people's access to the benefits of software. We judge that DoHabit diverges from this clause.

The clearest evidence comes from the habit editor and the home screen. The add, journal and menu icons, the tick button on each habit, and all 51 colour and icon options have no accessible name, so a screen reader would only announce "button" or "link" (S5-T5). The achievement pop-up cannot be closed with the keyboard, and pressing Tab moves focus to controls hidden behind it (S5-T4). The streak counter has a contrast ratio of 1.77:1 in light mode, well below the 4.5:1 that WCAG requires (S5-T7), and pinch zoom is turned off on mobile (S5-T8).

Each of these problems affects a particular group of users. A blind user cannot tell what a button does, a keyboard-only user gets stuck behind the pop-up, and a user with low vision can neither read the streak counter nor zoom in to read it. Section 4 found that streaks are the main way DoHabit motivates people, so these users miss out on the app's core feature, not just a small extra.

There is a counterpoint. DoHabit is free and does not need an account, which removes cost and sign-up barriers that clause 1.07 also covers. Basic keyboard use and focus outlines also work (S5-T1, S5-T2). Problems like these are common as well: WebAIM (2026) found detectable WCAG failures on 95.9% of the top one million home pages. The exclusion therefore looks like an oversight rather than a deliberate choice. However, the effect on the users who are shut out is the same either way.

### Clause 3.10: partially meets

Clause 3.10 requires software to be adequately tested. We judge that DoHabit partially meets this clause.

DoHabit's source code is public, and it includes 17 automated test files that run every time the app is built. However, none of them check accessibility, and `aria-label`, the attribute normally used to give icon buttons a name, does not appear anywhere in the code. All of the failures in our log could be found in a few minutes with free tools such as Lighthouse in Chrome.

This suggests that the developers test whether the app works, but not who is able to use it. Testing that leaves out a whole group of users is hard to call adequate.

On the other hand, DoHabit is a small open-source project, and what counts as adequate depends on the resources available. This argument is weak here, though, because most of the fixes are cheap: adding labels and changing a few colour values.
