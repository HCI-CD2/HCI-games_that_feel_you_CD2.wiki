**Done:**
- Nikita: wrote the story for the opening of the game (8 scenes: the Age of Calm, the puppy, the neighbor, the fall on the stairs and the police) and generated the AI backgrounds for the visual novel
- Tharwat and Emir: added the opening scenes, backgrounds and dialogue to the game (branch `intro-scenes`)
- Yagmur: prepared the study materials: questionnaire, statement of informed consent and interview guide for researchers

**What we learned / decisions:**
- The neighbor is cruel by his own nature, not because of a rule. This makes the conflict more personal.
- The hero hides the accident and pretends he saw nothing, which fits the Age of Calm theme.
- The browser version shows new content only after it is rebuilt with `tools/build_web.sh`. `git pull` alone does not update it.

**Problems:**
- The browser showed an old game version because it was served from an outdated `build/web` folder. Fix: rebuild and restart the local server.

**Next steps:**
- Run the first user tests with the consent form and questionnaire.
- Look at the data and decide what to change.
- Prepare the slides for Presentation 3 (due Mon 30 Nov, 23:59).

*Written with the help of Perplexity*
