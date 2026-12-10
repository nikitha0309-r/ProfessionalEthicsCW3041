# An Ethical Evaluation of DoHabit Using the ACM/IEEE-CS Software Engineering Code of Ethics

**COMP3041 Professional Ethics in Computing  Coursework Part 2: Report**
**Submission date:** 10 December 2026

---

## Group Members

| S.No. | Name | Student ID | Report section |
|:---:|---|:---:|---|
| 1 | Christopher Wood | 20683271 | Introduction & Stakeholder Analysis |
| 2 | Shawn Chan | 20590530 | Privacy & Transparency |
| 3 | Ivan Khomiakov | 20613314 | Data Control & Portability |
| 4 | Nikitha Rajagopalan | 20595637 | Behavioural Influence & Ethical Theories |
| 5 | Jeremy Mwakio Kilei | 20579147 | Accessibility,Critical Reflections & Recommendations |

---

## Table of Contents

1. [About the Project](#1-about-the-project)
2. [Report Structure](#2-report-structure)
3. [Method](#3-method)
4. [Key Findings](#4-key-findings)
5. [Conclusion](#5-conclusion)
6. [Repository Contents](#6-repository-contents)
7. [Part 1 Proposal](#7-part-1-proposal)

---

## 1. About the Project

DoHabit is a free, open-source habit tracker that runs in the browser or as an installable app, with no account and data kept on the user's device. Users create habits, tick them off each day and earn streaks and achievements.

Part 2 tests the four issues identified in Part 1 and evaluates them using the ACM/IEEE-CS Software Engineering Code of Ethics, Utilitarianism (Mill) and Deontology (Kant). It ends with recommendations for improving DoHabit's ethical standing.

![Figure 1. DoHabit's direct and indirect stakeholders](Fig1_stakeholder_map.png)

*Figure 1. DoHabit's direct and indirect stakeholders.*

---

## 2. Report Structure

| Section | Topic | SE Code clauses | Ethical theory |
|---|---|---|---|
| 1 | Introduction and Stakeholder Analysis | – | – |
| 2 | Privacy, Data Confidentiality and Transparency | 3.12, 1.03 | Deontology |
| 3 | Data Control and Portability | 3.13, 3.14 | Utilitarianism and Deontology |
| 4 | Behavioural Influence: Streaks, Achievements and Reward Pop-ups | 4.01, 1.02 | Utilitarianism and Deontology, compared |
| 5 | Accessibility, Critical Reflection and Recommendations | 1.07, 3.10 | Both theories |
| 6 | Conclusion | All | – |
| – | References (IEEE) and Appendices A–F | – | – |

**Appendices:** A – SE Code clause summary · B – Section 4 test log · C – Section 4 screenshots · D – Section 5 test log · E – Section 2 investigation · F – Section 3 Autopsy method and database examination

---

## 3. Method

Part 2 replaces the assumptions in Part 1 with repeatable tests. Each test records the steps, the expected result, the actual result and evidence.

| Issue from Part 1 | How it was tested | Test IDs |
|---|---|---|
| Privacy and transparency | Browser storage inspection, persistence after refresh, export inspection, network monitoring | Section 2 |
| Data control and portability | Export and import, backup encryption, deletion and Autopsy forensic recovery of a deleted diary note | Section 3 |
| Behavioural influence | Four-day test (16–19 Nov 2026) of streaks, achievements, a missed day and user controls | S4-T1 to S4-T7 |
| Accessibility | Keyboard-only use, accessibility tree, contrast ratios against WCAG 2.2 AA | S5-T1 to S5-T9 |

---

## 4. Key Findings

### Privacy and transparency (Section 2)
- No privacy notice or terms of use; no external requests observed during testing.
- Clauses 3.12 and 1.03: **partly meet**.

### Data control and portability (Section 3)
- Export and import worked, and exported backups can be password-encrypted (AES-GCM).
- Diary data stored in the browser itself is **not encrypted**. Deleting a note removed it from current records, but permanent erasure was not proven.
- Clauses 3.13 and 3.14: **partly meet**.

| Optional password when exporting | Password prompt when importing |
|:---:|:---:|
| <img src="DoHabit_Data_Control_Portability_Report/images/password-export-backup.png" width="300"> | <img src="DoHabit_Data_Control_Portability_Report/images/password-import-backup.png" width="300"> |

### Behavioural influence (Section 4)
- A missed day is forgiven for one day only. After that the streak **resets to 0 with no warning**, while the longest streak is kept. "Done Y'day" can restore it.
- Several achievements **mock the user**, for example *"Procrastination looks good on you!"* for creating habits.
- There is **no setting to turn rewards off**.
- Clauses 4.01 and 1.02: **partly meet**. Mill and Kant both reject the mocking wording, but only Kant requires an opt-out whatever the consequences.

![Figure 2. Walking streak during the missed-day test](Fig2_walking_streak.png)

*Figure 2. Walking streak during the missed-day test (S4-T5).*

| "Overachiever of the Day!" pop-up (S4-T4) | Streak reset to 0 on 19 Nov (S4-T5) |
|:---:|:---:|
| <img src="S4-T4-16Nov-popup-overachiever.png" width="300"> | <img src="19th_nov_walking_reset_stats.png" width="220"> |

### Accessibility (Section 5)
- 5 of 9 WCAG 2.2 AA tests failed: unnamed buttons, a pop-up that keyboard users cannot close, low contrast (1.77:1 streak counter) and blocked zoom.
- Clause 1.07: **diverges**. Clause 3.10: **partially meets**.

| Pop-up still open after Esc (S5-T4) | Low-contrast streak counter (S5-T7) |
|:---:|:---:|
| <img src="S5-T4-popup-after-esc.jpg" width="300"> | <img src="S5-T7-light-mode-streak.jpg" width="300"> |

---

## 5. Conclusion

DoHabit protects privacy by design but explains too little to users, and its accessibility gaps exclude some of them.

| Issue | Key evidence | SE Code verdict | Main recommendation |
|---|---|---|---|
| Privacy and transparency | No privacy notice; data kept locally; no external requests | 3.12, 1.03: partly meet | In-app notice on storage, data loss and export |
| Data control and portability | Encrypted export works; browser data unencrypted; deletion not proven permanent | 3.13, 3.14: partly meet | Warn before data loss; explain deletion and restore |
| Behavioural influence | Mocking achievements; silent streak reset; no opt-out | 4.01, 1.02: partly meet | Reward opt-out and respectful wording |
| Accessibility | 5 of 9 WCAG 2.2 AA tests failed | 1.07: diverges; 3.10: partially meets | Name buttons, keyboard-closable pop-up, better contrast, allow zoom |

---

## 6. Repository Contents

| File or folder | Contents |
|---|---|
| [DoHabit_Data_Control_Portability_Report/](DoHabit_Data_Control_Portability_Report/) | Section 3 write-up, Autopsy report, backup and recovery evidence |
| [Section4 Test Log and Evidence.md](Section4%20Test%20Log%20and%20Evidence.md) | Section 4 test log, results and screenshots |
| [Section4 Screenshots.md](Section4%20Screenshots.md) | All Section 4 screenshots with captions |
| [Section5 Test Log and Evidence.md](Section5%20Test%20Log%20and%20Evidence.md) | Section 5 accessibility test log and screenshots |
| [Section5_1_Accessibility_and_SE_Code.md](Section5_1_Accessibility_and_SE_Code.md) | Section 5.1 draft |
| [Section5_2_Critical_Reflection.md](Section5_2_Critical_Reflection.md) | Section 5.2 draft |
| [Section5_3_Recommendations.md](Section5_3_Recommendations.md) | Section 5.3 draft |
| [Section 4 screenshots](Section4%20Screenshots.md) | Section 4 screenshot evidence (`S4-T*`, `17th nov*`, `18th_nov*`, `19th_nov*`) |
| [Section 5 screenshots](Section5%20Test%20Log%20and%20Evidence.md#appendix--screenshots) | Section 5 screenshot evidence (`S5-T*.jpg`) |
| [Fig1_stakeholder_map.png](Fig1_stakeholder_map.png), [Fig2_walking_streak.png](Fig2_walking_streak.png) | Figures used in this README and the report |

---

## 7. Part 1 Proposal

The Part 1 proposal is kept in these files:

- [Introduction and System Selection](Introduction_and_System_Selection.md)
- [Preliminary Investigation](preliminary_investigation.md)
- [Literature Review](literature_review.md)
- [Ethical Framework Proposal](Ethical%20Framework%20Proposal.md)
- [Plan and Conclusion](Plan_and_Conclusion.md)
- [References](References.md)

---

*The full report, with IEEE references, was submitted separately.*
