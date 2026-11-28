# BIT-CSE11001-BRUTATOS

CSE11001 Artificial Intelligence and Computational Science

Team Name: **BRUTATOS**

Selected Module: **Hardware, Networks and Behaviourist AI**

## Team Members

| Name | ID | GitHub | Role | Sections written | Sections reviewed |
|------|----|--------|------|------------------|-------------------|
| Mussaldinov Rassul 苏岚 | **1820262146** | [murezki](https://github.com/murezki) | Research & Learning Lead (research plan, learning goals, glossary, submission) | 3.4, 3.5, 3.6, 4.1 | 1.1, 1.7, 3.1, 3.2, 3.3 (+ clarity check of all) |
| Matashev Ariet 舒尔恪 | **1820262363** | [Arito-star](https://github.com/Arito-star) | Systems & Workflow Architect (workflow, task coordination) | 1.1, 1.2, 1.3 | 1.4, 1.5 |
| Ali Ahmed 柳青 | **1820262072** | [rollazoal](https://github.com/rollazoal) | Project Manager (timeline, meetings, deadlines, progress) | 2.5, 2.6, 2.7 | 2.1, 2.2 |
| Benslima Khalid 韩力 | **1820262152** | [hassanbennani56-gif](https://github.com/hassanbennani56-gif) | Content Reviewer & Quality Assurance (QA) | 3.1, 3.2, 3.3 | 1.2, 1.3, 1.6, 2.3, 2.4, 2.7, 3.4, 3.5 |
| Kalbaev Beknazar 柏克 | **1820262361** | [BaiKe77](https://github.com/BaiKe77) | Visual Design Lead (sources, diagrams, video) | 1.4, 1.5, 1.6, 1.7 | 3.6, 4.1 |
| Karbuzov Sanzhar 宋哲 | **1820262137** | [GaloNr](https://github.com/GaloNr) | GitHub & Markdown Manager (repository, slides) | 2.1, 2.2, 2.3, 2.4 | 2.5, 2.6 |

## Project's Purpose

Our materials teach a complete beginner how a computer works inside, how computers talk to each other, and how an AI can act intelligently by reacting to the world instead of reasoning about it. The three parts are linked by one running example: **Dusty, a small robot vacuum**, which needs hardware to sense and move, a network to receive commands and updates, and behaviorist AI to decide what to do.

## Intended Learners

First-year university students from any major who use computers and phones every day but have never studied computer science. We assume they can read basic English, do school-level arithmetic, and know what a file, an app and a website are. We do not assume any programming, electronics or networking knowledge.

The full list of learning goals, the order of topics, authors, reviewers and the status of every section are in [MODULEOUTLINE.md](MODULEOUTLINE.md).

## Start here

1. Read [MODULEOUTLINE.md](MODULEOUTLINE.md) for the learning goals and the list of sections.
2. Follow the study route in [media/studyplan.md](media/studyplan.md): sections 1.1 to 1.7, then 2.1 to 2.7, then 3.1 to 3.6, and finish with 4.1.
3. Keep [GLOSSARY.md](GLOSSARY.md) open: every key term has one definition used in all our materials.

Each section follows the same template: After this section you can, Start with an example, Words you need, Explanation, Worked example, Try it yourself, Answers, Common mistakes, Sources.

## Where To Find

- [MODULEOUTLINE.md](MODULEOUTLINE.md): learning goals, all topics, authors, reviewers and status of every section
- [GLOSSARY.md](GLOSSARY.md): definitions of all key terms
- [src/1-HARDWARE](src/1-HARDWARE): Part 1 "Hardware", sections 1.1 to 1.7
- [src/2-NETWORKS](src/2-NETWORKS): Part 2 "Networks", sections 2.1 to 2.7
- [src/3-BEHAVIOURIST_AI](src/3-BEHAVIOURIST_AI): Part 3 "Behaviourist AI", sections 3.1 to 3.6
- [src/4-PUTTING_IT_TOGETHER](src/4-PUTTING_IT_TOGETHER): Part 4, section 4.1
- [media/images](media/images): all 35 diagrams used in the lessons (`fig-<section>-<name>.png`)
- [media/studyplan.md](media/studyplan.md): suggested study route
- [PROJECTPLAN.md](PROJECTPLAN.md), [TASKLIST.md](TASKLIST.md), [MEETING_TIMELINE.md](MEETING_TIMELINE.md): project plan, task list and meeting summaries

## Learning resources built from this content

The Study Guide and Test Bank, the PPT slides and the four video tutorials are too large for this repository. They are submitted as separate assignments on Lexue:

| Resource | Files |
| --- | --- |
| Study Guide and Test Bank | `BRUTATOS_Stage2_StudyGuide_TestBank_V1.zip` and its final version |
| PPT slides | `BRUTATOS_Stage2_PPT_V1.pptx` and its final version |
| Video tutorials (watch in this order) | `BRUTATOS_Video01_Hardware.mp4`, `BRUTATOS_Video02_Networks.mp4`, `BRUTATOS_Video03_BehavioristAI.mp4`, `BRUTATOS_Video04_FinalMission.mp4` |
| Mini lecture (BH7) | `BRUTATOS_MiniLecture_BH7.pptx` |

## How to open the materials

All lessons are plain Markdown. Open them on GitHub, or download the repository and open the `.md` files in any Markdown viewer (for example VS Code with "Open Preview"). Images use relative paths, so keep the folder structure as it is. Section 2.6 asks learners to type `nslookup`, `ping` and `traceroute` (Windows: `tracert`) in a terminal; nothing needs to be installed. Section 1.4 has an optional activity with the online Little Man Computer simulator; the paper trace in the same section works without it.

## Folder Structure

```
BIT-CSE11001-BRUTATOS/
├── media/
│   ├── images/          35 diagrams (fig-<section>-<name>.png)
│   └── studyplan.md     suggested study route
├── src/
│   ├── 1-HARDWARE/            1.1 to 1.7
│   ├── 2-NETWORKS/            2.1 to 2.7
│   ├── 3-BEHAVIOURIST_AI/     3.1 to 3.6
│   └── 4-PUTTING_IT_TOGETHER/ 4.1
├── GLOSSARY.md
├── MEETING_TIMELINE.md
├── MODULEOUTLINE.md
├── PROJECTPLAN.md
├── README.md
└── TASKLIST.md
```

## Images and AI use

All diagrams in `media/images` were made for this module by our team; no external images are used. First drafts of the lesson texts and diagrams were produced with the help of Claude (Anthropic). Every section was then checked by its author and by a reviewer who is not the author. All significant AI use is recorded with prompts, outputs and our checks in the project log and personal logs (not stored in this public repository).

## Final version

**Version 3.0 (final), 28 November 2026.** All 21 sections are complete and checked. Changes since Stage 2:

- corrections from the Stage 2 content review applied to ten sections (1.4, 1.5, 2.2 to 2.6, 3.4 to 3.6, 4.1);
- 13 new diagrams added for the worked examples, following the teacher's feedback to use more images (35 diagrams in total);
- 1.6 and the glossary corrected after the peer review by team CTRL+Mind;
- placeholder files removed; README, module outline and task list updated.

**Known limitations:** the content is written for complete beginners, so some topics are simplified (for example, the TCP/IP model is shown with four layers and IPv6 is only mentioned). The online Little Man Computer activity in 1.4 is optional and depends on an external website.
