**Module:** LZSCC.241 Human-Computer Interaction · Group project
**Brief:** 8 – *Games That Feel You: Emotion-Aware Storytelling You Can See and Control*
**Team:** Emir, Tharwat, Yagmur, Manikant, Nikita · **Repository:** [_(URL)_](https://github.com/HCI-CD2/HCI-games_that_feel_you_CD2) · **Last updated:** 3 Nov 2026

---

## 1 · What we deliver

A short (5–10 minute) story game, made in Godot and played on a laptop with a webcam, in which a character reacts to the player's facial expression. We test whether being **open** about that sensing changes how players feel. Deliverables: a prototype that runs on an Ubuntu lab computer, a within-subject study with 5–10 participants, a report of at most 12 pages, three presentations, and this wiki.

## 2 · Team and roles

- **Game code (Godot)** – Emir, Tharwat: scenes, buttons, suspicion score, endings, the 3 conditions, emotion monitor panel, in-game logging
- **Webcam + Python code** – Tharwat, Emir: Python program that turns the face into a mood and sends it to the game, start/questionnaire/debrief screens, analysis charts, launch script
- **Evaluation + research** – Yagmur: interviews, related work, consent form, questionnaires, order of conditions, recruiting, running the study, results
- **Design + story** – Manikant: the 3 scenes, screen sketches, design reasoning, decision log, paper prototype test (week of 9 Nov)
- **Team organiser + documentation** – Nikita: meetings, deadlines, task board, weekly log, contributions page, lecturer contact, slides, report editing, wiki, README, weekly lab PC test

**First tasks (week of 2 Nov).** Game code: Godot scaffold, one exchange with buttons running. Webcam code: a helper that prints a live label with confidence; agree the message and log formats. Evaluation: interview questions, 3–5 interviews, 3–5 sources, draft questionnaire. Design: story outline, sketches of the game screen and monitor panel. Organiser: enable wiki, paste plan, email lecturer, create issues, log entry 1.

**Who talks to whom.** Game code and Python code: helper message, log format, weekly merge. Game code and design: how scenes are written, how screens look. Game code and evaluation: what to log. Python code and evaluation: questionnaire screens, chart output. Organiser: everyone.

**Everyone:** small commits, review a teammate's pull request each week, explain every function you commit, keep your contribution row current, be ready to present.

## 3 · The idea

A near-future city where showing emotion in public is forbidden. Someone was murdered last night and you are a suspect. Over three questioning scenes you must stay calm, because the city's *Emotion Compliance Monitors* read faces and anyone who looks afraid or angry looks guilty. The webcam turns the player's face into one label (calm, nervous, afraid, angry). Each scene keeps a hidden suspicion score: button choices always change it, and in the sensing conditions the label changes it too. Suspicion decides the questioner's lines and the ending.

## 4 · Users and scenarios

**Users:** players of story games, teens and adults; content suitable for 12+. Study participants are classmates (stated as a limitation).

**Scenario A – Interrogation.** A detective accuses the player; the character reacts to whether the player looks calm or stressed.

**Scenario B – Controlling the sensing.** The player notices the game reacting to their face, sees the reading on the monitor, corrects it or switches it off, and can still finish.

## 5 · Research question

Does showing players what the game thinks they feel, and letting them correct it or switch it off, improve enjoyment, sense of control and trust compared with a game that reacts to emotion in secret or ignores it?

## 6 · Conditions

- **A – Buttons only:** dialogue with reply buttons; the face is ignored.
- **B – Hidden sensing:** same screen; the label secretly changes suspicion and the questioner's lines.
- **C – Open sensing:** a monitor panel shows the current reading with **That's wrong** and **Switch off** buttons; switched off, the scene behaves like A.

Three questioning scenes (checkpoint, interrogation, witness). Every participant plays all three conditions, and the order changes between participants so no condition gains from being first or last. The full study protocol follows in the week of 23 Nov.

## 7 · Measures and targets

**M1 – Questionnaire after every scene**, 5 statements rated 1–7: I enjoyed this scene · I felt in control · I trusted the game to treat me fairly · I understood why the character reacted as they did · I felt watched or uncomfortable.

**M2 – Guess accuracy.** After each scene the player says what they felt; we compare it with the game's label and report the match percentage. In open sensing we also count corrections and switch-offs.

**M3 – SUS** (the standard usability questionnaire, score 0–100) once at the end, plus three interview questions: preferred scene and why; did you notice the game reacting to your face; how did seeing and controlling the reading feel.

**Logs:** automatic, one anonymised file per participant: choices, timings, labels, suspicion, endings, corrections, switch-offs. No video, no audio.

**Targets.** Numbers decided now that tell us later whether the design worked (acceptance criteria). The design worked if:

- **T1** Players trust the game more when they can see the reading (open sensing) than when it senses in secret (hidden sensing): at least 1 point higher on the 1–7 scale, on average. *(M1)*
- **T2** Players feel more in control with open sensing than with hidden sensing: at least 1 point higher, on average. *(M1)*
- **T3** Showing the reading does not make the game less fun: enjoyment with open sensing is at least as high as in the other two conditions. *(M1)*
- **T4** The game guesses the player's feeling right at least 6 times out of 10. Whatever the real number is, we tell players and report it. *(M2)*
- **T5** Usability score of at least 68 out of 100, the average for software. *(M3)*
- **T6** Anyone who wants to switch the monitor off can do it within 10 seconds without help, and still finishes the game. *(logs)*
- **T7** The game never saves or sends a single video frame. *(inspection)*
- **T8** At least 5 people test it (10 if we can), each plays all three conditions, in different orders. *(records)*

**Analysis:** means and ranges per condition, one chart with individual points, interview quotes. Trends, not proof.

## 8 · What we build

A Godot 4 game exported to the browser. The webcam expression reading runs in the same page with a ready-made JavaScript model and passes a label to the game a few times a second. Everything runs in the player's browser; nothing is uploaded or stored. Scope: three scenes, four labels, webcam only, scripted dialogue. The city is fiction; the sensing is real but imperfect and we report its measured accuracy. Before the webcam model works, a teammate watches the player and types the label by hand, the Wizard of Oz method the course framework recommends for early prototypes.

## 9 · Milestones

Prototype v1, one scene with real webcam label, by 16 Nov (Presentation 2). Prototype v2, all conditions and logging, by 27 Nov. Main study in the week of 7 Dec. Code and report Fri 18 Dec. Requirements and the weekly plan live on their own wiki pages from the week of 2 Nov.

## 10 · AI use

Allowed with transparency. Tools and uses are listed on the *AI Use* page; AI-assisted commits are marked; everyone can explain every function they commit. This plan was drafted with help from Claude (Anthropic).
