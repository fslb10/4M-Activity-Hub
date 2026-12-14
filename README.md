# HRE4M Activity Hub

A central, public GitHub Pages repository for **HRE4M1 - Christ and Culture**, Grade 12 Catholic Religion. This is the **umbrella repository for future HRE4M web-based activities and assignments**, not a one-off website.

## Student entry point

When GitHub Pages is enabled for the `main` branch, students open:

- **Course hub:** `https://fslb10.github.io/4M-Activity-Hub/`
- **Unit 1.5 - Paschal Mystery student investigation:** `https://fslb10.github.io/Interactive-Lessons/paschal-mystery/` (hosted in the separate Interactive-Lessons repository)
- **Unit 1.5 - Paschal Mystery teacher take-up:** `https://fslb10.github.io/4M-Activity-Hub/unit-1/paschal-mystery-teacher/`
- **Unit 1.8 - Virtue in Real Life:** `https://fslb10.github.io/4M-Activity-Hub/unit-1/virtue-presentations/`
- **Lessons 1.10–1.12 - Humanity in the Age of AI activity:** `https://fslb10.github.io/4M-Activity-Hub/unit-1/ai-and-humanity/`
- **Lessons 1.10–1.12 - AI and the Human Person assessment:** `https://fslb10.github.io/4M-Activity-Hub/unit-1/ai-and-humanity/assessment.html`
- **Lesson 1.11 - Who Decides What Is Good?:** `https://fslb10.github.io/4M-Activity-Hub/unit-1/objective-moral-truth/`
- **Lesson 1.12 - The Human in the Loop:** `https://fslb10.github.io/4M-Activity-Hub/unit-1/ai-conscience-ethics-lab/`
- **Lessons 1.11 and 1.12 - The Moral Crossroads:** `https://fslb10.github.io/4M-Activity-Hub/unit-1/moral-crossroads/`
- **Lesson 2.1 - Exegesis in Practice:** `https://fslb10.github.io/4M-Activity-Hub/unit-2/exegesis-in-practice/`
- **Lesson 2.2 - Four Senses in Practice:** `https://fslb10.github.io/4M-Activity-Hub/unit-2/four-senses-in-practice/`
- **Lessons 3.1–3.3 - Exploring Justice:** `https://fslb10.github.io/4M-Activity-Hub/unit-3/exploring-justice/`
- **Lessons 3.1–3.9 - Unit 3 Practice Studio:** `https://fslb10.github.io/4M-Activity-Hub/unit-3/practice-studio/`

## Repository structure

```text
4M-Activity-Hub/
├── index.html                    # Central student launch page
├── README.md                     # Repo-wide structure and maintenance
├── .nojekyll                     # Serve static HTML/CSS/JS directly
├── unit-1/
│   ├── paschal-mystery-teacher/
│   │   └── index.html            # Unit 1.5 teacher take-up and model responses
│   ├── virtue-presentations/
│   │   ├── index.html            # Accessible guided planner
│   │   ├── styles.css            # Standalone app stylesheet
│   │   └── app.js                # Logic, learning content and save/export
│   ├── ai-and-humanity/
│   │   ├── index.html            # Lessons 1.10–1.12 guided student activity
│   │   └── assessment.html       # Separate 15-mark application assessment
│   ├── objective-moral-truth/
│   │   └── index.html            # Standalone Unit 1.11 student inquiry
│   ├── ai-conscience-ethics-lab/
│   │   └── index.html            # Standalone Unit 1.12 student lab
│   └── moral-crossroads/
│       └── index.html            # Two-part activity for Lessons 1.11 and 1.12
├── unit-2/
│   ├── exegesis-in-practice/
│   │   └── index.html            # Self-contained Unit 2.1 activity and PIN-gated teacher guide
│   └── four-senses-in-practice/
│       └── index.html            # Self-contained 15-minute Unit 2.2 practice and teacher guide
└── unit-3/
    ├── exploring-justice/
    │   └── index.html            # Lessons 3.1–3.3 activity
    └── practice-studio/
        └── index.html            # Lessons 3.1–3.9 practice quiz
```

Use the pattern `unit-N/activity-name/` for new assignments. Every activity should have its own `index.html`, a clear link on the hub landing page, and a one-paragraph explanation of outcomes and submissions. Shared components can be introduced in `/shared/` later, if useful. Do not mix private student submissions into this public repository.

## Unit 1.5 Paschal Mystery resources

The hub places the existing student Psalm 22 investigation directly above its teacher take-up edition. The teacher page is a self-contained presentation and discussion guide with staged answer reveals, model responses, facilitation notes, and a printable guide. Its Student activity link points to the existing page in `fslb10/Interactive-Lessons`. Because this hub is public, the teacher edition and its answers are publicly accessible.

## Unit 1.8 activity

**One group presentation**, format chosen by the students, based on a genuine dilemma from teenage life. It must show how an assigned virtue/quality guides moral choice and what the decision reveals about humanity's identity, dignity, and relationship with God. One planning record from the app is assessed separately as **rough work /10**. Total assignment **/50** (Knowledge/Understanding /10; Thinking/Inquiry /10; Application /10; Communication /10; Rough Work /10). No extra individual written reflection is required for this version.

Students use six stages: group focus → accurate Unit 1.8 understanding → a real dilemma → consequences and Catholic meaning → presentation outline and group roles → review/export. They are not asked to duplicate their answers in a second worksheet.

## Lessons 1.10–1.12 AI and Humanity activity and assessment

**Humanity in the Age of AI** is a six-step guided student inquiry connecting faith and reason, human dignity, conscience, and AI. Students save responses locally and can download a text record or print their work. The separate **AI and the Human Person** assessment has five independent application questions worth 15 marks. Its hub card says to complete it after the class debrief; both pages are publicly accessible. The assessment also saves locally and offers download and print options. Neither page submits answers automatically. The teacher guide and answer key from the local review package are not published here.

## Lesson 1.11 objective moral truth activity

**Who Decides What Is Good?** is a standalone student-led inquiry into objective moral truth. It uses a Canadian MAiD case study to ask students to distinguish claims, apply Catholic moral reasoning, and explain a supported position. The self-contained HTML saves work locally and lets students download or print their responses. It appears in the hub before the existing two-part Moral Crossroads activity.

## Lesson 1.12 AI conscience and ethics lab

**The Human in the Loop** is a 50–60 minute Unit 1.12 lab on AI, conscience, morality, ethics, and Catholic moral discernment. It provides a short Vatican News overview and the full encyclical, twelve paragraph-referenced evidence choices, an optional student-supplied passage, and two expanded scenarios. Students may discuss ideas with peers, but each writes and submits an individual response file named with their last name and first initial. Draft downloads remain available while work is in progress; the final text download requires all six stages. Responses save in the same browser, and students may also print their work. It appears after the standalone 1.11 activity and before The Moral Crossroads in the hub.

## Lessons 1.11 and 1.12 activity

**The Moral Crossroads** is a two-part guided Catholic moral theology investigation. **Part 1, following Lesson 1.11**, distinguishes objective moral truth from personal opinion, social approval, and legality, and explains God as the ultimate source of goodness. **Part 2, following Lesson 1.12**, has students work in groups with contemporary moral cases, defend different approaches, evaluate ethical reasoning, and use Aquinas, natural law, conscience, virtue, and grace to reach a supported judgment. The Catholic perspective is explicitly taught; students are assessed on understanding and application, not personal religious assent. The self-contained HTML supports local autosave, response exports, backup/restore, and print.

## Lesson 2.1 exegesis activity

**Exegesis in Practice** is a 25–30 minute partner activity with 18 Scripture passage choices. Students work through reading, background, words and links, message, application, and a short review. The standalone page saves notes in the same browser and offers a backup file, readable text download, and print view. External NRSVCE readings and USCCB context notes open in new tabs. A teacher guide inside the activity asks for a PIN and locks again on reload; because the site is public and static, this is a classroom access prompt rather than secure authentication.

## Lesson 2.2 four senses activity

**Four Senses in Practice** is a 15-minute formative activity based on Lesson 2.2 and the three-passage Four Senses assignment. It expands the choice set to ten different passages, none of which duplicates the primary passages in Unit 2.1 Exegesis in Practice. A student or pair reads one assigned passage and writes short literal, allegorical, moral, and anagogical responses, then uses a four-point self-check. The page offers NRSVCE reading links, USCCB context notes, browser autosave, a portable JSON backup, readable text download, and a print view. No answer is submitted or graded automatically. The teacher guide uses the same classroom PIN prompt as Unit 2.1 and locks again on reload; the public static site does not provide secure authentication.

## Lessons 3.1–3.3 justice activity

**Exploring Justice** is a 50–60 minute activity on types of justice, Jesus’ teaching, and the Beatitudes. The page includes guided readings, practice checks, and six written responses. Students can resume a draft in the same browser and download a text copy to turn in as directed by their teacher.

## Lessons 3.1–3.9 practice studio

**Unit 3 Practice Studio** is a self-contained formative review activity covering justice, Jesus and justice, the Beatitudes, Catholic social teaching, happiness and the good life, sin, reconciliation, grace and mercy, and the gifts of the Holy Spirit. It has searchable vocabulary by lesson, 36 five-option reasoning questions, 27 true/false checks, and 45 scenario-based matching responses, with explanations, progress tracking, and retries. Students can save progress locally or export and restore a backup. It is ungraded practice; no responses are submitted automatically. Questions and explanations are original practice material, not an assessment key. No student data should be committed to the repository.

## Save, portability, and privacy

- Automatic **localStorage** save to the **same browser/device**, with a save-time indicator. It is *not* a cloud account or guaranteed disk backup.
- **Download working file** exports all group inputs and self-checks as human-readable, versioned `.json`; **Restore a file** imports it on another device (explicit confirmation before replacing any existing draft).
- **Print / Save as PDF** produces a readable rough-work record for LMS submission; `.txt` is an alternative.
- Only one group member should maintain the master project file. There is no collaborative syncing or merging; parallel device edits can overwrite each other when one backup is imported.
- The website does not transmit, collect, or store student names on a server. The public GitHub repository contains **only app code**, never student data. Do not commit downloaded group JSON files to this repo.
- Clearing site data, using private/incognito mode, or switching browsers/devices can erase local saved data. Students should download backups often.
- Application is static HTML, CSS and JavaScript. No framework, server, third-party CDN, API key, trackers, or build process.

## How to publish

For a new repository, go to **Settings → Pages → Build and deployment** and choose **Deploy from a branch**, **Branch: `main`**, **Folder: `/(root)`**, then Save. GitHub Pages may take several minutes to publish. Confirm the URLs above load before sharing them with students. `index.html` is the root launch page.

## Maintenance standards

1. Base all religious instructional content on the assigned course notes, citing the section/Scripture/CCC accurately; student Scripture quotations should use the NRSV-CE.
2. Optimize for simple self-directed student progress, accessible keyboard controls, mobile screens and clear submission instructions.
3. Autosave and export/import student work on any activity with written input. Warn about the limits of local saving.
4. Never duplicate graded tasks in an app and a handout unless each artifact has a distinct purpose.
5. Test navigation, storage, export, re-import and printing before releasing any activity.

The updated student-facing handout and rubric are distributed by the teacher separately through the LMS.