# 4. Behavioural Influence: Streaks, Achievements and Reward Pop-ups

## 4.1 The Dilemma and Development from Part 1

*Dilemma:* should DoHabit use streaks, achievements and reward pop-ups to keep users consistent when the same features may pressure or discourage users who slip?

Part 1 treated this as a potential risk, expecting harm mainly from lost streaks. Four days of testing (16–19 November 2026, S4-T1 to S4-T7) changed that picture: the streak mechanic is fairly forgiving, and the ethical weight moved to what Part 1 did not anticipate, namely the tone of the rewards, which often mocks the user, and the absence of any way to switch them off.

## 4.2 Findings

| Test | What we did | What we observed |
|---|---|---|
| S4-T3 | Tried to mark past days | Only today and yesterday can be marked ("Done Y'day"); older days cannot be backfilled |
| S4-T4 | Triggered achievements | A one-off pop-up over a dimmed screen, closed by clicking outside. Several mock the user (Table 2) |
| S4-T5 | Skipped Walking on 18 Nov | 18 Nov: streak still shown as 3. 19 Nov: Current reset to 0 with no warning; Longest (3) and history kept. "Done Y'day" restored the streak to 4 |
| S4-T6 | Searched all settings | No option to disable streaks, achievements or pop-ups |

Table 1. Behavioural-influence test results (full log and screenshots: Section4 Test Log and Evidence.md).

| Achievement | Trigger | Wording shown to the user |
|---|---|---|
| Overachiever of the Day! | Creating three habits in a day | "Who knew you had this much free time? Procrastination looks good on you!" |
| I'll Be Back | Archiving five habits | "because why actually do them when you can just collect?" |
| I Swear I Did It! | Using "Done Y'day" five times | "You've officially mastered the art of pretending to be productive — five times!" |
| Habit Formation | Returning after a 21-day gap | "the rule was to stick with it for 21 days straight to form a habit" |
| Perfect Day! | Completing every habit in a day | "You've got 3 or more habits, and you've accomplished every single one!" |

Table 2. Achievement wording. Rows 1, 2 and 5 were captured on screen; rows 3 and 4 are from the app's achievement text.

![Figure 1. "Overachiever of the Day!" pop-up (S4-T4)](S4-T4-16Nov-popup-overachiever.png)

![Figure 2. Walking statistics on 19 Nov: Current 0, Longest 3, no warning shown (S4-T5)](19th_nov_walking_reset_stats.png)

## 4.3 Analysis Using the SE Code

*Clause 4.01 – temper technical judgements by the need to support and maintain human values [1].*

Claim: DoHabit partly meets 4.01. Evidence: a missed day is forgiven for one day, the longest streak and history survive a reset (S4-T5), and each pop-up appears only once (S4-T4). Reasoning: this is gentler than Part 1 feared, yet three achievements ridicule the behaviours the app exists to support: creating habits, archiving goals and repairing a missed day (Table 2). "Habit Formation" also repeats the 21-day myth, whereas a 2024 meta-analysis found habit formation took a median of 59–66 days and up to 335 days [2]. Counterpoint: the humour is plainly playful, and Perfect Day shows that not every reward teases. Verdict: partly meets.

*Clause 1.02 – moderate the interests of engineers, employers, clients and users with the public good [1].*

Claim: partly meets. Evidence: the streak resets silently and the "yesterday counts" rule is never explained (S4-T5). Reasoning: users cannot make informed choices about a mechanic shaping their behaviour; hiding such a rule resembles the "sneaking" category of deceptive design [8]. Counterpoint: the app is free, open-source and ad-free, so there is no commercial motive to maximise engagement, and the omission looks careless rather than deliberate. Verdict: partly meets.

## 4.4 Why the Code Is Not Enough

Clause 4.01 asks engineers to support human values but says nothing about tone: a developer can argue that humour makes habit-building enjoyable, while a user who slipped may read "pretending to be productive" as shame. Clause 1.02 also cuts both ways: keeping rewards serves users who enjoy them, removing them protects those who do not. Because both clauses can defend opposite designs, a broader theory is needed.

## 4.5 Utilitarianism (Mill)

Mill judges a design by its consequences for overall wellbeing [3]. Benefits: virtual rewards and self-monitoring support habit formation [4], and the grace day avoids needless loss. Costs: when a logged streak breaks, users disengage, more so when they blame themselves and less when they can repair it [5]. DoHabit offers that repair, yet rewards its use by calling the user a pretender, undermining the feature most likely to keep a struggling user going. Effects are also unequal: self-tracking can harm self-perception [6], so teasing that amuses a confident user may discourage a struggling one. Mill would keep the rewards but change the wording that targets recovery. His limit is that, without data on real users, the balance cannot be measured and harm to a vulnerable minority may be hidden by the average.

## 4.6 Deontology (Kant)

Kant asks whether users are treated as ends, never merely as means [7]. First, rewards cannot be disabled (S4-T6), so users cannot choose whether to receive them. Second, "I Swear I Did It!" presumes bad faith in a user using a feature the app itself provides; a rule allowing software to mock users for legitimate actions could not be universalised without destroying trust. Counterpoint: users freely chose a gamified tracker, itself an act of autonomy, but that choice did not include consent to ridicule. Kant therefore requires an opt-out and respectful wording whatever the consequences.

## 4.7 Comparing the Two Theories

Both theories support the grace day and reject mocking "Done Y'day", but differ in firmness. Mill's verdict is empirical and provisional: if most users enjoyed the jokes, teasing could be justified. Kant's holds regardless of user data, because respect is a duty, not a trade-off. Together they reveal what neither shows alone: the problem is not gamification, which both accept, but what it targets. Humour is defensible when aimed at the app, and indefensible when aimed at the user's effort to recover. This yields a practical rule for engineers: rewards should never punish the features designed to help users.

*Recommendations passed to Section 5:*
1. Add a setting to turn achievements and streaks off (Kant: autonomy).
2. Reword achievements that target recovery or goal management, and correct the 21-day claim (Mill, 4.01, [2]).
3. Explain the streak and grace-day rule in the app before it applies (1.02, [5]).

Limitation: findings come from one tester over four days; the effect on real users remains untested.

## References

[1] IEEE-CS/ACM Joint Task Force on Software Engineering Ethics and Professional Practices, Software Engineering Code of Ethics and Professional Practice, Version 5.2. IEEE Computer Society, 1999. [Online]. Available: https://www.computer.org/education/code-of-ethics

[2] B. Singh, A. Murphy, C. Maher, and A. E. Smith, "Time to form a habit: A systematic review and meta-analysis of health behaviour habit formation and its determinants," Healthcare, vol. 12, no. 23, Art. no. 2488, Dec. 2024, doi: 10.3390/healthcare12232488.

[3] J. S. Mill, Utilitarianism. London, U.K.: Parker, Son, and Bourn, 1863.

[4] Y. Zhu, Y. Long, H. Wang, K. P. Lee, L. Zhang, and S. J. Wang, "Digital behavior change intervention designs for habit formation: Systematic review," J. Med. Internet Res., vol. 26, Art. no. e54375, 2024, doi: 10.2196/54375.

[5] J. Silverman and A. Barasch, "On or off track: How (broken) streaks affect consumer decisions," J. Consum. Res., vol. 49, no. 6, pp. 1095–1117, Apr. 2023.

[6] M. Wieczorek, F. O'Brolchain, Y. Saghai, and B. Gordijn, "The ethics of self-tracking: A comprehensive review of the literature," Ethics Behav., vol. 33, no. 4, pp. 239–271, 2023, doi: 10.1080/10508422.2022.2082969.

[7] I. Kant, Groundwork of the Metaphysics of Morals, M. Gregor, Trans. Cambridge, U.K.: Cambridge Univ. Press, 1998 (original work published 1785).

[8] C. M. Gray, C. T. Santos, N. Bielova, and T. Mildner, "An ontology of dark patterns knowledge: Foundations, definitions, and a pathway for shared knowledge-building," in Proc. CHI Conf. Human Factors Comput. Syst. (CHI '24), Honolulu, HI, USA, 2024, Art. no. 289, doi: 10.1145/3613904.3642436.
