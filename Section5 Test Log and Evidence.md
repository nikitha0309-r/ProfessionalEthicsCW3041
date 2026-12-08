# Section 5 – Accessibility Test Log & Evidence

*Accessibility, Critical Reflection & Recommendations · DoHabit ethics coursework Part 2*

- **App tested:** DoHabit web app ([dohabit.app](https://dohabit.app)), v0.51.8
- **Tested:** 8 December 2026 (Malaysia time)
- **Browser:** Chromium-based desktop browser, new profile, light and dark modes
- **Benchmark:** WCAG 2.2 Level AA (W3C, 2023)
- **Method:** keyboard-only use (Tab, Shift+Tab, Enter, Space, Esc); browser accessibility tree as a screen-reader proxy; contrast ratios calculated from the app's computed colours

## 1. Test log

| Test ID | What I did | Expected | What happened | WCAG 2.2 | Result |
|---|---|---|---|---|---|
| S5-T1 | Tabbed through the landing page, home page and habit editor | Visible focus on every control | Every control showed a thin browser-default outline; it was faint on the blue buttons but visible | 2.4.7 Focus Visible | Pass (weak) |
| S5-T2 | Created a habit using only the keyboard | Whole form usable without a mouse | All fields reachable. Colour and icon pickers work with arrow keys. **Enter** on "Create Habit" did nothing (tried twice); **Space** worked | 2.1.1 Keyboard | Pass, with a problem |
| S5-T3 | Opened the habit editor from the home page | Focus moves into the editor | Focus stayed on the page body, so a keyboard user starts from the top | 2.4.3 Focus Order | Minor issue |
| S5-T4 | Earned an achievement, then tried to close the pop-up with Esc, Tab, Enter and Space | Pop-up can be closed from the keyboard | **Esc did nothing.** The pop-up has no close button and is not marked as a dialog. Tab moved focus to controls *behind* it, and pressing Enter opened the habit editor underneath while the pop-up stayed on top. It only closes with a mouse click outside | 2.1.1 Keyboard; 2.4.11 Focus Not Obscured | **Fail** |
| S5-T5 | Read the accessibility tree (what a screen reader announces) | Every button has a name | Header **+**, **Journal** and **Menu** icons, the editor's back button, the habit card's tick button, and all 21 colour and 30 icon choices have **no name**. A screen reader would just say "link" or "button" | 4.1.2 Name, Role, Value | **Fail** |
| S5-T6 | Checked form labels | Inputs have labels | The habit name box uses only placeholder text ("Enter habit name...") and the frequency box has no label. The visible "Name" and "Frequency" headings are not linked to the boxes | 1.3.1 Info & Relationships; 3.3.2 Labels | **Fail** |
| S5-T7 | Calculated contrast ratios | Text 4.5:1, icons 3:1 | "Create Habit" / "Create First Habit" button text: **2.84:1** (white on blue). Streak counter and tick icon in light mode: **1.77:1** and **1.68:1**. Streak counter in dark mode: **2.62:1**. Main text passes (14.5:1) | 1.4.3 Contrast; 1.4.11 Non-text Contrast | **Fail** |
| S5-T8 | Checked whether the page can be zoomed on mobile | Pinch zoom allowed | The page code sets `user-scalable=no`, which blocks pinch zoom on many phones | 1.4.4 Resize Text | **Fail** |
| S5-T9 | Checked page language and images | `lang` set, images have alt text | `lang="en"` set; no images missing alt text | 3.1.1; 1.1.1 | Pass |

## 2. Summary

| Result | Count | Tests |
|---|---|---|
| Pass | 2 | S5-T1, S5-T9 |
| Pass with problems | 2 | S5-T2, S5-T3 |
| Fail | 5 | S5-T4, S5-T5, S5-T6, S5-T7, S5-T8 |

**Main finding:** DoHabit is mostly usable with a keyboard, but someone using a screen reader would hear unnamed buttons, and a keyboard-only user cannot close an achievement pop-up. The low-contrast streak counter matters most, because the streak is the app's main motivational feature.

## 3. Limits of this testing

- The screen-reader check used the browser's accessibility tree, not a full NVDA session. **To do:** confirm S5-T5 with NVDA (Windows) or VoiceOver (Mac).
- Pinch zoom (S5-T8) was checked in the code, not on a phone.
- Only the main screens were tested (landing, home, habit editor, achievement pop-up).

## Appendix – Screenshots

**S5-T4:** the achievement pop-up is still open after pressing Esc
![Pop-up still open after Esc](S5-T4-popup-after-esc.jpg)

**S5-T4:** Tab and Enter opened the habit editor behind the pop-up
![Focus moved behind pop-up](S5-T4-focus-behind-popup.jpg)

**S5-T5/T6:** habit editor: icon-only back button, colour and icon choices with no names, and the name box labelled only by placeholder text
![Habit editor](S5-T5-T6-habit-editor.jpg)

**S5-T7:** light mode: pale pink streak counter (1.77:1) and tick button (1.68:1)
![Light mode streak contrast](S5-T7-light-mode-streak.jpg)
