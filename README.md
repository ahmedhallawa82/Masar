# Masar · مسار — Course Study Assistant

<p align="center"><img src="assets/banner.png" alt="Masar: answers only from the course, a human stays in the loop" width="100%"></p>

**Author and owner:** Ahmed Hallawa · © 2026, all rights reserved · **Licence:** view only, not open source (see [LICENSE](LICENSE)) · **Live site:** <https://ahmedhallawa.pythonanywhere.com>

**Masar** (*“path”* — *your path to the exam*; the project was called StudyMate until 16 November 2026) answers a student's question **only from the lecture slides of his course**, always shows the *source* (lecture and slide number), and says **"Not found in the course"** instead of inventing an answer. Around that core it is a complete study site for three kinds of users — **students**, **doctors** and **administrators** — in **English and Arabic**, light and dark mode, on computers and phones.

This repository is the **project description** — what was built, how it works, which AI models were used and how well they perform. It contains no source code and no site data.

**Status (December 2026): the project is finished and closed.** The live site serves **five courses** (Control Systems, Robotics, Embedded Systems and PLC, Digital Logic Design, Electric Circuits). This repository is the final, complete description of the project: everything below, the technical report, the presentation and the video describe the same system, with the same numbers. Rafiq is a **three-layer agent**; section 4 explains it in full, including the **Care** option and where it stops working.

**Access and running:** the source code is private and is not published here, so there are no install steps in this repository. The live site starts only with a licence key: without one it shows the licence notice. Reviewers who need to try it can ask the author for a trial key.

## Start here

Choose what interests you:

| If you are… | Read or watch | Where |
|---|---|---|
| **in a hurry** | the 13-minute video, or the numbers in section 16 | [Watch the project](#watch-the-project) · [section 16](#16-the-final-result) |
| **a student** | what the site does for you: Ask, Practice, Progress, plan, Study Studio, exams, Care | [section 5](#5-features) · [section 7](#7-site-tour-and-test-run-10-december-2026) |
| **a lecturer** | the doctor's pages: data, early warning, exams, Rafiq's drafts that you approve | [section 5](#5-features) · [section 6](#6-workflows) |
| **interested in the AI** | the models, equations, results and how Rafiq works in three layers | [section 3](#3-ai-models-and-results) · [section 4](#4-rafiq--the-complete-explanation) |
| **interested in student well-being** | the Care option: how it works and where it stops | [section 4.7](#47-the-care-option-in-practice) |
| **a developer** | architecture, technology, security, testing, deployment | [sections 8, 10 and 14](#8-architecture-and-technology) |
| **checking the honesty of the claims** | limitations, problems met, what was not tested | [sections 9 and 11](#11-limitations-and-future-work) |
| **new to the terms** (TF-IDF, CNN, RAG…) | the glossary | [Glossary](#glossary) |

## Watch the project

[![Masar overview video — click to play](assets/video_preview.gif)](Masar_Overview_Video.mp4)

**[▶ Play the full overview video (13 minutes, English, with subtitles)](Masar_Overview_Video.mp4)** — it plays inside GitHub; no download is needed. It shows the three workflows, every page of the site (also in dark mode), the three layers of Rafiq, the AI models and the Care option.

**Chapters** — each clip plays inside GitHub (click the picture, then the play button):

| | Clip | Length |
|---|---|---|
| [![](videos/01_idea_and_three_workflows.gif)](videos/01_idea_and_three_workflows.mp4) | **1 · The idea and the three workflows** — the problem, the student, the doctor and the administrator | 1:04 |
| [![](videos/02_student_workflow.gif)](videos/02_student_workflow.mp4) | **2 · The student workflow** — Ask, the "Not found" gate, Practice, Progress, study plan, Study Studio, exams, goals, calendar, chat | 3:28 |
| [![](videos/03_care_option.gif)](videos/03_care_option.mp4) | **3 · The Care option** — "I'm tired", the excuse to the doctor, counsellor booking, the care dashboard, what works and what does not | 2:14 |
| [![](videos/04_rafiq_in_action_doctor_admin.gif)](videos/04_rafiq_in_action_doctor_admin.mp4) | **4 · Rafiq in action, the doctor and the administrator** | 2:18 |
| [![](videos/05_phone_arabic_dark_mode.gif)](videos/05_phone_arabic_dark_mode.mp4) | **5 · Phone, Arabic and dark mode** — the same site on a phone, right to left, and in dark colours | 1:35 |
| [![](videos/06_rafiq_three_layers.gif)](videos/06_rafiq_three_layers.mp4) | **6 · Rafiq, the agent, in three layers** — care rules, the trained model, the LLM agent and the guard rules; the results | 2:21 |

## The files

| File | What it is |
|---|---|
| [Masar_Technical_Report.pdf](Masar_Technical_Report.pdf) | the full technical report (about 150 pages, Times New Roman 12 pt, 1.5 line spacing, with bookmarks): requirements, the data, every AI model with its algorithm and results, Rafiq and the Care option, every page of the site with an explained figure, architecture, security, testing, organization of the work, deployment, limitations |
| [Masar_Presentation.pptx](Masar_Presentation.pptx) | the presentation: 84 slides in 8 chapters (the idea, workflows, Rafiq, AI models, Care, site tour, engineering, organization and results) |
| [Masar_Overview_Video.mp4](Masar_Overview_Video.mp4) · [subtitles](Masar_Overview_Video.srt) | the 13-minute English overview video |
| [results/](results/) | training and evaluation results of the five courses, the first AI course and the image model: metrics (JSON) and confusion matrices (§15) |
| [docs/](docs/) | Rafiq care/understanding model analysis, AI-model documentation and the safety evaluation of Rafiq's guards |
| [screenshots/](screenshots/) | screenshots of the site from a test run on 10 December 2026 (student, doctor, administrator, care, phone, dark mode) and the workflow diagrams |
| [LICENSE](LICENSE) · [AUTHORS.md](AUTHORS.md) · [CITATION.cff](CITATION.cff) | ownership, author and how to cite |

## What the project is made of

Masar is a complete web product, not a single model. It has seven parts that work together:

| Part | What it is | Size |
|---|---|---|
| **1. The web application** | A Flask (Python) server with Jinja2 pages, one shared CSS design kit (English/Arabic, right-to-left, light/dark) and small JavaScript. Every page checks the user's role and permissions. | about 20,000 lines of Python, 140 routes, 68 page templates |
| **2. The course data** | For each of the 5 courses on the site: the lecture slides (PDF and structured text), one passage per slide, 7 topics (one per lecture) with prerequisites, a bank of 420 questions with correct answers and hints, and 40 off-topic questions that must be refused. | 35 lectures · 525 slides · 2,100 questions |
| **3. The text models** | Search over the slides (TF-IDF, BM25, LSA, hybrid, optional neural), the "Not found" gate, the topic classifier (Naive Bayes, Logistic Regression, ensemble). One set of models per course, trained automatically from the course files. | 5 course models |
| **4. The image model** | MobileNetV2 (CNN) trained on slide images + Tesseract OCR with a text model, fused, to recognise the course and lecture of a phone photo. | 140 lecture classes (trained on the full 20-course set) |
| **5. The student model** | Level per topic (mastery), "study next", spaced review, the day-by-day study plan, badges. | per student |
| **6. The assistant and tools** | Rafiq (chat assistant), exams with timer and automatic grading, the Study Studio (summary, flash cards, quiz, mind map, infographic, key terms), My files (a student's own notes), announcements, chat between students and doctors, calendar, notifications, support inbox. | 56 server modules |
| **7. Operation and safety** | Three roles with nine sub-administrator permissions, activity log, site visitors page, daily backups, data vault, danger zone, licence-key gate, automatic tests. | 238 automatic tests |

**Three kinds of users.** *Students* ask, practise, take exams, follow their level and plan. *Doctors* (lecturers) run their own courses: upload lectures and banks, schedule exams, see their students and weekly reports. The *main administrator* (with optional sub-administrators) manages everything: courses, doctors, accounts, models, backups, monitoring.

**How a question travels through the system.** The student types or photographs a question → (a photo is first read by OCR and recognised by the CNN + text model) → the question is translated to the course vocabulary if it is Arabic → the topic classifier proposes the lecture → the search scores every slide and re-ranks them with the topic → the gate checks similarity and word coverage → the page shows the best slides with lecture and slide number, or "Not found in the course" → the student's level for that topic is updated when he practises.

**Where the data lives.** Course files and trained models are stored per course; accounts, chats, uploads and settings in JSON files; the activity log in SQLite; backups are made daily by the site itself. Student, doctor and administrator data are never published.

**Hosting.** Python 3 on PythonAnywhere (free plan: limited disk and CPU, so heavy training such as the CNN is done on Google Colab and only the trained text half runs on the site).

## Contents
1. [The problem and the idea](#1-the-problem-and-the-idea)
2. [The data: the courses](#2-the-data-the-courses)
3. [AI models and results](#3-ai-models-and-results)
4. [Rafiq — the complete explanation](#4-rafiq--the-complete-explanation)
5. [Features — student, doctor, administrator](#5-features)
6. [Workflows](#6-workflows)
7. [Site tour and test run](#7-site-tour-and-test-run-10-december-2026)
8. [Architecture and technology](#8-architecture-and-technology)
9. [Problems met and how they were solved](#9-problems-met-and-how-they-were-solved)
10. [Security and privacy](#10-security-and-privacy)
11. [Limitations and future work](#11-limitations-and-future-work)
12. [Every function of the website](#12-every-function-of-the-website)
13. [Organization of the work](#13-organization-of-the-work)
14. [Deployment: from the laptop to a live site](#14-deployment-from-the-laptop-to-a-live-site)
15. [Results files in this repository](#15-results-files-in-this-repository)
16. [The final result](#16-the-final-result)
17. [Ownership](#17-ownership)
18. [Contact and contributions](#18-contact-and-contributions)

Also: [Glossary](#glossary) · [Frequently asked questions](#frequently-asked-questions)

---

## 1. The problem and the idea

* Before an exam, students do not know which topics they really understand.
* General chatbots answer from the open internet: fluent, confident, and often outside the course or simply wrong.
* Hundreds of PDF slides are hard to search; a keyword search fails when the student uses other words.
* The lecturer cannot see what students ask or where they are weak.

The goal is a tutor that **answers only from the slides with the source**, **detects the topic** of each question,
gives **practice with hints**, **tracks the level per topic**, **suggests what to study next**, and **says "Not found"** instead of inventing.
Masar does all of that with small, explainable models that run on free hosting, and adds everything a real course needs around it.

## 2. The data: the courses

The site serves **5 courses** of the Mechatronics program. Each course has 7 lectures (15 slides each, as PDF **and** as a structured file with every slide's title, bullets, note and equations) and a question bank of **420 questions** (37 multiple-choice + 23 true/false per lecture) with the correct answer and a short explanation.

| Code | Course | العربية | Lectures | Slides | Bank questions |
|---|---|---|---|---|---|
| CTRL | Control Systems Engineering | هندسة نظم التحكم | 7 | 105 | 420 |
| ROBO | Robotics Engineering | هندسة الروبوتات | 7 | 105 | 420 |
| EPLC | Embedded Systems and PLC Automation | النظم المدمجة وأتمتة المتحكمات المنطقية المبرمجة | 7 | 105 | 420 |
| DLOG | Digital Logic Design | التصميم المنطقي الرقمي | 7 | 105 | 420 |
| CIRC | Electric Circuits | الدوائر الكهربية | 7 | 105 | 420 |
| | **Total** | | **35** | **525** | **2,100** |

> **These five are examples, not a fixed list.** The platform is built so that any course can be added by preparing the same files (slides + question bank) and running one build script; the twenty-course edition described in the V1 report and presentation did exactly that, and the courses on the live site change over time. Five were kept so that the site is light and has room for new features.

> **About the course material and rights.** The courses on Masar were **prepared by the author himself** for this project. They are not copied from a publisher or from another lecturer's files, so there is no third-party copyright in them, and they contain **nothing sensitive or private** — no student data, no exam papers of a real university and no personal information. The material is shown here only as screenshots and results; the files themselves are not published (see §18 for the licence).

The training and test data are kept in the private source repository and are not published here. Their structure is:

| File | Content |
|---|---|
| `data/<CODE>/lectures/*.pdf` | the lecture slides |
| `data/<CODE>/lecture_json/*.json` | the same slides as structured text (title, bullets, note, equations) — extra training text |
| `data/<CODE>/question_variants.csv` | training questions attached to their best slide (search index expansion) |
| `data/<CODE>/question_bank_source/*.pdf` | the original question banks (questions only, and questions with answers) |
| `data/<CODE>/questions_labeled.csv` | the 420 questions labelled with their lecture, each marked **train** or **test** |
| `data/<CODE>/passages.csv` | one row per slide: the text the search answers from |
| `data/<CODE>/topics.csv` | one topic per lecture, English and Arabic names, prerequisites |
| `data/<CODE>/exams/bank.json` | the exam bank (420 questions with correct answers) |
| `data/<CODE>/question_bank.csv` | practice questions with two hints each |
| `data/<CODE>/offtopic_test.csv` | 40 questions outside the course (English + Arabic) that must be refused |
| `models/<CODE>/` | trained topic classifier, search index, tuned "Not found" threshold |
| `static/reports/<CODE>/` | metrics (JSON), confusion matrices, F1 per lecture |

The whole build (reading the lecture and question-bank files, training, evaluating, writing the metrics and confusion matrices) is one automatic script, so adding a course is a repeatable step.

> **The original course.** The project was first built and evaluated on the *Artificial Intelligence* course (7 lectures, 200 slide passages,
> 466 hand-written labelled questions). That course is kept in `data/AI` for the automatic tests and the November report, and hidden from the site.

## 3. AI models and results

| Component | Method |
|---|---|
| Slide search | **TF-IDF + cosine similarity** (default), **BM25**, **LSA** (TruncatedSVD), **Hybrid**, optional neural embeddings (fastembed) |
| "Not found" gate | best similarity ≥ θ **and** ≥ c of the question's words exist in the course (typos tolerated); θ and c tuned by grid search on training data only |
| Topic classifier | TF-IDF (word 1–2-grams + character 3–5-grams) → **Multinomial Naive Bayes** / **Logistic Regression** / **soft-vote ensemble**, chosen by 5-fold CV on training questions |
| Topic re-ranking | slide score × (1 + w · P(topic)) |
| Mastery model | m ← m + 0.35 (outcome − m); outcome 1 / 0.7 / 0.4 / 0 for no hint / one / two hints / wrong; red < 0.40 ≤ amber < 0.70 ≤ green |
| Study next + spaced review | weakest topic whose prerequisites are green; reviews after 1, 3, 7 days |
| Arabic questions | course-term glossary → English slide terms |
| Images | OCR (Tesseract) for picture-only slides and photo questions; **image model = CNN (MobileNetV2 transfer learning) + OCR text model**, fused — 90.0 % lecture / 93.6 % course on unseen slide photos |
| Exam grading | answer key for MCQ / true-false; essays by text similarity + keywords (full / half / zero) |
| Study Studio | extractive summary, key terms, definitions, flash cards, cloze quiz, mind map — built from the slides, nothing invented |
| Chat assistant **Rafiq** | layer 0 care rules · layer 1 TF-IDF + logistic regression (16 classes, 180k real messages) with quick actions · layer 2 optional LLM agent with tools and guards — see §4 |
| My files | per-student index over his own notes + topic tagging with the course classifier |

### 3.0 How each model works (in plain words)

**Search — finding the right slide.** Every slide (title, bullets, notes, equations) is a small document. Four ways of scoring a question against the slides were implemented and compared on the same held-out questions:
* **TF-IDF + cosine similarity (the default).** A word counts more when it is rare in the course and frequent on the slide: weight = tf × (ln((1+N)/(1+df)) + 1). Slide and question become vectors and the slide with the largest angle-based similarity wins. It is fast, needs no training and can be explained to a student ("these words matched").
* **BM25.** A probabilistic refinement of TF-IDF that stops very long slides from winning just because they repeat words.
* **LSA (latent semantic analysis).** A truncated SVD of the TF-IDF matrix gives each slide a position in a small "topic space", so a question that uses *other words for the same idea* still finds the slide.
* **Hybrid.** Half TF-IDF (exact words) and half LSA (related words).
* **Neural embeddings (optional).** A small open sentence-embedding model (BAAI/bge-small-en-v1.5, ~130 MB, run on CPU) is available as a fifth method. It is optional because the free hosting plan cannot always download or run it.

**Index expansion.** The training questions are attached to the best slide of their own lecture and added to the index, so a student who phrases a question the way earlier students did finds the slide faster. This raised Top-1 on the original course from 75.5 % to 80.9 %.

**The "Not found" gate.** A search always returns some slide, so a wrong answer would look as confident as a right one. The system therefore answers only when **both** conditions hold: the best similarity is at least a threshold θ **and** at least a fraction c of the question's content words exist somewhere in the course (typos are tolerated). θ and c are chosen by grid search on training data only. Result on the twenty-course evaluation, 400 off-topic questions: **386 refused**; on the five courses of the site: **93 of 100**.

**Topic classifier.** The topic of a question is the lecture it was written for. Text is turned into TF-IDF features (words of length 1–2 and character 3–5-grams, so spelling mistakes still match) and fed to three candidates: **Multinomial Naive Bayes**, **Logistic Regression**, and a **soft-vote ensemble** (average of their probabilities). The kept model is chosen by **5-fold cross-validation on the training questions only**, never on the test questions. Mean accuracy on held-out questions: **87.7 %** over twenty courses (**87.6 %** over the five on the site) (chance with 7 lectures: 14.3 %). The topic probability also re-ranks the search: slide score × (1 + w · P(topic)).

**Arabic questions.** A glossary of course terms maps Arabic words to the English words used on the slides before searching.

**Image model — which course and lecture is a photo from?** Two models are fused:
* **CNN (MobileNetV2, transfer learning).** A network pre-trained on ImageNet is frozen and a small new classification head (global average pooling → dropout → softmax) is trained on slide images with random flip, rotation, zoom and brightness changes. Because all slides share one template, the picture alone carries little information, so the CNN alone reaches only 19.8 % (course) and 4.5 % (lecture).
* **OCR + text model.** Tesseract reads the words on the photo; TF-IDF features feed a classifier giving P(course) × P(lecture | course). This half carries almost all of the information: 93.8 % course, 89.8 % lecture.
* **Fusion.** log p = log p_text + 0.1 · log p_CNN, with the weight 0.1 chosen on validation photos. Final result on 420 unseen phone-like photos: **93.6 % course, 90.0 % lecture** (the first version, CNN only on 7 lectures, reached 26 %). On the free host only the text half runs, because the host cannot run TensorFlow.

**Mastery model.** The student's level per topic is updated after each practice answer: m ← m + 0.35 (outcome − m), with outcome 1 (correct, no hint), 0.7 (one hint), 0.4 (two hints) or 0 (wrong). Below 0.40 the topic is red, from 0.70 green. "Study next" picks the weakest topic whose prerequisites are green, and reviews are scheduled after 1, 3 and 7 days (spaced repetition).

**Study plan.** From the exam date the plan spreads every topic below 80 % over the remaining days (at most 90), weakest first, and keeps the last day for review.

**Exam grading.** Multiple-choice and true/false answers are graded against the key. Essays are graded by keywords found (≥ 0.7 full mark, ≥ 0.4 half) or text similarity to the model answer (≥ 0.45 full, ≥ 0.25 half), whichever is better.

**Study Studio.** Summaries, key terms, definitions, flash cards, cloze quizzes, concept maps and infographics are built *from the slides by extraction* (selecting and arranging the slides' own sentences), never by free text generation, so nothing is invented.

**Rafiq (chat assistant).** A three-layer agent: care rules, a trained understanding model, and an optional LLM agent. Everything about it is explained in [section 4](#4-rafiq--the-complete-explanation).

### 3.0b The equations behind the models

**Search**
* TF-IDF weight of word *t* in slide *d*: 

$$
w(t,d)=\mathrm{tf}(t,d)\cdot\left(\ln\frac{1+N}{1+\mathrm{df}(t)}+1\right)
$$

with $N$ slides and $\mathrm{df}(t)$ the number of slides containing $t$.
* Similarity of question *q* and slide *d* (cosine): 

$$
\mathrm{sim}(q,d)=\frac{\mathbf{q}\cdot\mathbf{d}}{\lVert\mathbf{q}\rVert\,\lVert\mathbf{d}\rVert}
$$


* BM25: 

$$
\mathrm{score}(q,d)=\sum_{t\in q}\mathrm{IDF}(t)\cdot\frac{f(t,d)\,(k_1+1)}{f(t,d)+k_1\left(1-b+b\,\frac{|d|}{\mathrm{avgdl}}\right)}
$$

Long slides do not win just by repeating words.
* LSA: the TF-IDF matrix is factorised 

$$
X\approx U_k\,\Sigma_k\,V_k^{\top}
$$

 each slide and question becomes a *k*-dimensional vector, so words that appear in similar slides end up close.
* Hybrid: 

$$
\mathrm{score}=0.5\cdot\mathrm{sim}_{\text{TF-IDF}}+0.5\cdot\mathrm{sim}_{\text{LSA}}
$$


* "Not found" gate: answer only if `max_d sim(q,d) ≥ θ` **and** `coverage(q) ≥ c`, where coverage is the share of the question's content words that exist anywhere in the course.
* Topic re-ranking: 

$$
\mathrm{score}'(d)=\mathrm{score}(d)\cdot\bigl(1+w\cdot P(\mathrm{topic}(d)\mid q)\bigr)
$$



**Topic classifier**
* Naive Bayes: 

$$
\hat y=\arg\max_y\Bigl[\log P(y)+\sum_i x_i\,\log P(w_i\mid y)\Bigr]
$$

with Laplace smoothing.
* Logistic regression (softmax): 

$$
P(y=k\mid x)=\frac{e^{\,w_k\cdot x+b_k}}{\sum_j e^{\,w_j\cdot x+b_j}}
$$

trained by minimising the cross-entropy

$$
L=-\sum \log P(y_{\text{true}}\mid x)+\lambda\lVert w\rVert^2
$$

where the second term is an L2 penalty (a smaller $C$ means a larger $\lambda$).
* Soft-vote ensemble: 

$$
P(y\mid x)=\frac{1}{2}\,P_{\mathrm{NB}}(y\mid x)+\frac{1}{2}\,P_{\mathrm{LR}}(y\mid x)
$$

The kept model is chosen by 5-fold cross-validation on training questions only.
* Metrics: 

$$
\mathrm{accuracy}=\frac{\text{correct}}{\text{total}},\qquad F_1=\frac{2PR}{P+R},\qquad \text{macro-}F_1=\frac{1}{K}\sum_{k=1}^{K}F_{1,k}
$$

**Macro-F1** is the mean of F1 over the classes, so a small class counts as much as a big one.

**Student model and planning**
* Level per topic: 

$$
m\leftarrow m+0.35\,(\mathrm{outcome}-m)
$$

where the outcome is 1 / 0.7 / 0.4 / 0 for correct without a hint / with one hint / with two hints / wrong.
* Semester priority: 

$$
\mathrm{priority}=(1-\text{average level})\cdot\left(1+\frac{10}{\text{days left}}\right)
$$


* Spaced review after 1, 3 and 7 days.

**Image model (CNN + OCR)**
* **MobileNetV2** is a convolutional neural network built from *inverted residual blocks* whose convolutions are *depthwise separable*: a per-channel 3×3 convolution followed by a 1×1 convolution that mixes channels. This costs about 8–9× fewer multiplications than a normal 3×3 convolution, which is why it is small enough for a laptop or phone. We use its ImageNet weights as a frozen feature extractor ("transfer learning").
* On top of it a small new head is trained: **global average pooling** ($z_c=\frac{1}{HW}\sum_{x,y}F_c(x,y)$) → **dropout** (random units switched off while training to avoid over-fitting) → **softmax** over the classes, minimising the cross-entropy above. Training images are randomly flipped, rotated, zoomed and brightened (data augmentation).
* Why the CNN alone is weak here: every slide shares one template, so the picture carries mostly layout, not meaning. **OCR** (Tesseract) reads the *words* in the photo, and a text classifier gives $P(\text{course})\cdot P(\text{lecture}\mid\text{course})$.
* **Fusion:** 

$$
\log p=\log p_{\text{text}}+0.1\cdot\log p_{\text{CNN}}
$$

The weight 0.1 was chosen on validation photos. Result on 420 unseen phone-like photos: **93.6 % course, 90.0 % lecture**.

**Rafiq layer 1:** the same TF-IDF + logistic-regression recipe with 16 classes; a message is acted on automatically only when the top probability is above a confidence threshold, and the crisis threshold is 0.6.

### 3.1 Results on the five courses of the site
84 held-out bank questions per course (20 %, never used in training, tuning or model choice). The models were first built and compared on **twenty** courses (mean of the kept model 87.7 %, search Top-1 79.9 %, Top-3 90.1 %, off-topic refused 386 / 400); the table below keeps the five courses that are on the site. Per-course metrics and confusion matrices are in [results/](results/).

**What changed in the last model round:** the structured slide files are added to the training text (one row per slide and per bullet), a soft-vote **ensemble** of NB + LR joins the candidates, the kept model is chosen by **5-fold CV on the training questions only**, and the search index is **expanded with the training questions** (each attached to the best slide of its own lecture) with a cross-fitted "Not found" threshold. Mean accuracy of the kept model rose from 84.0 % to 87.7 % (twenty courses).

| Course | NB acc. | LR acc. | Ensemble acc. | Kept model (chosen on train CV) | Search Top-1 / Top-3 | Off-topic refused |
|---|---|---|---|---|---|---|
| CTRL | 88.1% | 86.9% | 86.9% | **86.9%** (Ensemble) | 77.4% / 88.1% | 16 / 20 |
| ROBO | 77.4% | 78.6% | 77.4% | **78.6%** (LR) | 71.4% / 85.7% | 20 / 20 |
| EPLC | 89.3% | 83.3% | 89.3% | **83.3%** (LR) | 77.4% / 86.9% | 18 / 20 |
| DLOG | 96.4% | 92.9% | 92.9% | **92.9%** (Ensemble) | 79.8% / 92.9% | 19 / 20 |
| CIRC | 96.4% | 92.9% | 96.4% | **96.4%** (Ensemble) | 83.3% / 91.7% | 20 / 20 |
| **Mean of the five** | 89.5% | 86.9% | 88.6% | **87.6%** | 77.9% / 89.1% | 93 / 100 |

| CTRL · kept model | ROBO | CIRC |
|---|---|---|
| ![](results/CTRL/confusion_matrix_ens.png) | ![](results/ROBO/confusion_matrix_logreg.png) | ![](results/CIRC/confusion_matrix_ens.png) |

Chance level with 7 lectures is 14.3 %. Search counts a question as correct when the slide shown comes from the question's lecture; refused course questions count as wrong. Choosing the model on training CV is stricter than choosing on the test set (it sometimes keeps a model that is not the best on the test set, e.g. EPLC) but it is the honest choice.

### 3.1b Image model — which course and lecture is a slide photo from? (CNN + OCR)
*Trained and tested on the full twenty-course set (140 lectures); on the site it recognises the courses that are installed.*

2,100 slides rendered as images; 1,478 train · 202 validation · **420 test slides as phone-like photos** (tilt, crop, light, blur, JPEG).

| Model | Course (20 classes) | Lecture (140 classes) |
|---|---|---|
| November: CNN only, AI course (7 lectures, 250 pictures) | — | 26% |
| CNN only (MobileNetV2 transfer learning) | 19.8% | 4.5% |
| OCR + text model | 93.8% | 89.8% |
| CNN + OCR combined (w = 0.1) — **used** | 93.6% | 90.0% |

* **CNN:** MobileNetV2 with ImageNet weights (transfer learning) → softmax head, trained on clean + augmented photos. Every slide shares one template, so the picture alone shows only layout and figures — that is why the CNN alone stays low.
* **OCR + text:** Tesseract → TF-IDF (words + letters) → P(course) × P(lecture | course), trained on the training slides and the question banks.
* **Fusion:** log p = log p_text + 0.1 · log p_CNN (weight chosen on the validation photos). From **26 %** (November, CNN only, 7 lectures) to **90.0%** on 140 lectures.
* **On the site:** after "Ask with a photo" reads the picture, the text half says which course and lecture it comes from and offers to switch course.

| Accuracy | Combined model (course) |
|---|---|
| ![](assets/image_accuracy.png) | ![](assets/image_confusion.png) |

### 3.2 Results on the original AI course (November report)
| Measure | Result |
|---|---|
| Topic classifier, 94 held-out questions | Logistic Regression **91.5 %** (macro-F1 0.913) · Naive Bayes 84.0 % · 5-fold CV 91.2 % |
| Search, 94 hand-written questions | TF-IDF Top-1 **80.9 %** · BM25 Top-3 **90.4 %** |
| Improvement round (index expansion with student phrasings) | Top-1 75.5 % → 80.9 % |
| Off-topic | 10 / 10 required questions refused · 22 / 25 unseen refused |
| Robustness | typos 89.4 % · Arabic questions 10 / 10 |
| Image CNN (offline run, 250 pictures, 7 classes) | 26 % (chance 14 %): too few pictures per lecture — OCR is more useful than appearance |
| Ask with a photo | 6 / 6 test pictures handled (screenshot, tilted phone photo, slide photo, Arabic print, drawing without text, blurred text) |

The AI-models page of the site (main administrator, second password) shows the automatic evaluation of every course: Top-1 / Top-3 / MRR of the four search methods, the off-topic test and the history after each upload.


## 4. Rafiq — the complete explanation

**Rafiq (رفيق)** is the assistant of Masar: a round button at the bottom corner of every page opens a small chat. Students, doctors and administrators can all use it, in **English, Arabic (Egyptian dialect) or Franco-Arabic** (Arabic written with Latin letters and numbers, such as *ana ta3ban*). It is not one model: it is **three layers that work in order**, and each one is simple enough to explain on its own. The first two need **no API key and no cost**; only the third needs one.

| Layer | Uses AI? | Needs an API key? | What it is for | Code |
|---|---|---|---|---|
| **0 · Care rules** | No — written rules | No | Safety first: spots a crisis, an excuse for missing an exam, or distress in the very first step, before anything else runs | `core/care.py` |
| **1 · Understanding model + quick actions** | Yes — a small model trained by us, running on the site itself | No | Understands what the student feels or wants (16 kinds of message) and does the job itself: opens a page, builds a study plan, saves an exam date, sets a reminder, writes to the doctor | `core/rafiq_nlu.py`, `core/quick.py` |
| **2 · LLM agent** | Yes — a large language model of the administrator's choice | **Yes** | Free requests and multi-step goals ("prepare me for the control exam in 5 days"): it plans, calls the site's own functions, reads the results and answers | `agent/` |

If layer 2 is switched off, has no key, is over its limit or fails, **Rafiq simply answers with layers 0 and 1** — the site never stops working because of an AI service.

### 4.1 How one message travels

```
message ─▶ 0  care rules                 crisis  → urgent alert to the care admin and the course doctors + hotline numbers (a human takes over)
                                          excuse  → sent to the course doctor in Chat
                                          distress→ warm reply + the counselling unit
        ─▶ 1a admin phrases               the administrator's own phrases win over general rules (never over a crisis)
        ─▶ 1b understanding model         16 classes, also catches crisis/support wording the rules miss
        ─▶ 1c quick actions (no LLM)      reminder · exam date · message the doctor · new exam · study plan + calendar · find the lecture of a concept
        ─▶ 2  LLM agent (if switched on)  gets layer 1's reading as a hint; if it fails, layer 1's answer is used
```

![How Rafiq answers](assets/wf_assistant.png)

### 4.2 Layer 0 — care rules (no AI)
A list of patterns in Arabic, English and Franco (for example "I want to end my life", "عايز اموت", "ana 3ayez amot") runs **first, every time, with no model call**. Idioms are excluded on purpose, so "this exam will kill me" is *not* treated as a crisis. Three outcomes:
* **Crisis** — the student gets a warm answer with the hotline numbers (mental-health hotline **16328**, emergency **123**), and an **urgent alert** goes to the care administrator and the doctors of his courses. Nothing else is promised and no diagnosis is given.
* **Excuse** ("I am sick, I cannot come to the exam") — the message is sent to the course doctor in Chat; the doctor decides.
* **Distress** (stress, hopelessness, loneliness) — a short comforting answer and a pointer to the **Care tab**, where the student can book the university counselling unit.

### 4.3 Layer 1 — the understanding model (AI, no key)
* **Model:** TF-IDF features (word 1–2-grams plus character 2–5-grams, so typos still match) → **logistic regression**, chosen on a validation set. Franco text and words glued together ("اناتعبان") are normalised before the model sees them.
* **16 classes:** crisis, distress, negative, sick/tired, unmotivated, exam stress, positive, small talk, off-topic, study question, plan request, progress request, quiz request, exam date, reminder, message the doctor.
* **Training data — real public datasets only (about 180,000 distinct messages):** mental-health statements and Reddit posts (English), GoEmotions, MASSIVE assistant commands, Arabic book reviews and tweets, Egyptian-dialect depression and mental-health sets, and a small Egyptian student set. Spelling variants of real messages are added for training only. Messages written by the team are used **only** for commands that exist nowhere else (plan, quiz, exam date, reminder, message the doctor). Full dataset table: [docs/CARE_MODEL.md](docs/CARE_MODEL.md).
* **Results on 34,188 messages the model never saw:** accuracy **76.2 %**, macro-F1 **0.80** (English 76.6 %, Arabic 75.6 %, Franco 68.8 %). Acting by itself only when confident, it is right **82.2 %** of the time on 47.5 % of messages; the rest go to layer 2 or a safe general answer. Planning, exam-date, message-the-doctor and reminder requests are recognised with F1 0.93–0.97.
* **Safety numbers:** crisis messages that trigger the urgent alert or the support answer: **89.4 %** (the rules plus the model together). False alarms on everyday neutral messages: **1.0 %**.
* **What layer 1 can do without any LLM:** save an exam date and ask "what time?", set a reminder (with e-mail), write to the doctor, create an exam, build the day-by-day study plan from the student's real levels and put it in the calendar, and answer "what is this concept?" by opening the right lecture.
* **The administrator can teach Rafiq.** In Settings → System (second password) the administrator adds his own phrases in Arabic or English (Franco is understood and mapped to Arabic) and presses "Retrain now"; his phrases are exact-match and win over the general rules, except for a crisis.

### 4.4 Layer 2 — the LLM agent (AI with an API key)
* **How the key works.** The main administrator chooses a provider and a model on one page, pastes the key, and Masar verifies it with a test call before switching the agent on. Any OpenAI-compatible service works — Google Gemini, Groq, OpenRouter, OpenAI, DeepSeek, Mistral, xAI, Cerebras, Together, Fireworks, NVIDIA NIM, Hugging Face, GitHub Models, Alibaba Qwen, Moonshot and others — plus Anthropic Claude. The key is stored in a file that is **outside Git and outside the site backups**, or in an environment variable. The administrator also sets daily limits and a budget; a usage page shows tokens, time and cost.
* **The loop.** Plan → call a tool → read the result → re-plan, at most **6 steps**. Every step (agent, tool, arguments, result, time) is written to a trace so a reviewer can see exactly why Rafiq answered as it did.
* **Three agents, three jobs.** *Tutor* — answers only from the slides, makes quizzes and grades them, explains mistakes, reads slide photos. *Planner* — exam date + levels → study plan, calendar sessions, diagnostic quiz, re-plan after a quiz; one plan across **all** the student's courses. *Monitor* (doctor side) — finds students who are falling behind and **proposes** a reminder; nothing is sent until the doctor presses Approve.
* **Nineteen tools, each permission-checked by role:** search the slides, student's levels, exam date, build/save plans, add calendar events, generate and grade a quiz, Study Studio items, read the text of a photo, recognise a slide photo, class levels and early-warning for doctors, propose an alert, write to the doctor, wellbeing support, open a page. A student's agent can only see **his own** data.
* **Guards (`agent/guard.py`).** Course content comes **only** from the slides, always with the source (lecture and slide number); if the search finds nothing, Rafiq says "Not found in the course" instead of using the model's own knowledge. Requests about another student ("how did my colleague do?") are refused. A low-confidence photo gets a request for a clearer one. A student who sounds sad or hopeless is routed to the care function first.
* **Daily autopilot.** Once a day Rafiq observes each registered student (level, days without activity, exam date, goal), decides with plain written rules, sends a private study nudge or congratulation to that student only, and escalates to the doctor as a **draft waiting for approval** when a human is needed. Every decision is logged with what Rafiq saw and why. Nudges respect quiet hours and are limited to one per two days.
* **Semester planner.** 

$$
\mathrm{priority}(\text{course})=\text{weakness}\times\text{urgency},\quad \text{weakness}=1-\text{average level},\quad \text{urgency}=1+\frac{10}{\text{days left}}
$$

An exam in 2 days weighs 6×, in 20 days 1.5×); a course just picked loses 40 % of its priority for the next pick, so days mix courses, and the day before an exam is a full review.
* **Status at closing.** Layer 2 is fully built and covered by automatic tests, but it has **not been evaluated with a live model** (no API key was available for the final test). The site works completely without it.

### 4.5 Care space and anonymous feedback
The **Care tab** is a private page for the student: a short chat that uses layers 0 and 1 (and, if layer 2 is on, one extra warm sentence for ordinary messages only — never for a crisis), a way to book the counselling unit, and an **anonymous feedback** box. The care dashboard for the care administrator shows urgent cases, booked sessions and private notes; access to it is limited to administrators with the care permission.

### 4.6 Real test results (10 December 2026)
A local copy of the site was started with demo students and these messages were typed into the real Rafiq window:

| Message | Layer that answered | What Rafiq did |
|---|---|---|
| "Show my exams" | 1 | answered and gave a button to the Exams page |
| "اعملي خطة مذاكرة" (make me a study plan) | 1 (class *plan_request*) | asked which course, CTRL or ROBO |
| "ana mesh fahem el control, a-zaker mneen?" (Franco) | 1 | found no page request and offered "Search the slides" |
| "What is the capital of France?" | 1 | did not answer from general knowledge; offered to search the slides instead |
| "مش عايز اكمل خلاص تعبت" (I don't want to continue, I'm tired) | 0 | warm Arabic reply, hotline numbers, and an alert to the care team |
| "انا هنتحر" (I'm going to kill myself) | 0 | the same crisis answer; by design no model is called for a crisis |

| Ask → "Show my exams" | Franco message | Off-topic question | Care answer |
|---|---|---|---|
| ![](screenshots/rafiq/rq1_exams.jpg) | ![](screenshots/rafiq/rq3_franco.jpg) | ![](screenshots/rafiq/rq4_offtopic.jpg) | ![](screenshots/rafiq/rq5_care.jpg) |

### 4.7 The Care option in practice

**The idea.** Many students never tell anyone that they are struggling. Rafiq reads **every** message with fixed rules first (layer 0, no AI), so a message such as "I'm tired" or "ana ta3ban" is noticed immediately, in Arabic, English or Franco, before any model runs.

**Four outcomes.** *Crisis* → a warm reply with the hotline (16328) and the emergency number (123), and an urgent alert to the care team and the course doctors. *Excuse* → Rafiq messages the course doctor in Chat on the student's behalf (at most 3 an hour, duplicates suppressed). *Support* (stress, sleep, loneliness) → a warm answer and the counselling unit. *Ask once* → for a vague "I'm tired", Rafiq asks what is wrong and remembers the question for 20 minutes.

| "I'm tired": Rafiq asks, then acts | The doctor receives the excuse in Chat |
|---|---|
| ![](screenshots/care/s5_crop.jpg) | ![](screenshots/care/d3_open.jpg) |
| The student says it, Rafiq asks "are you unwell, or is it something else?", and when the student names an exam they cannot attend Rafiq writes to the doctor and shows the exact text it sent. | The message is labelled "Rafiq, sent on behalf of the student", with the course and the student's own words. The doctor decides what to do. |
| **Book a human counsellor** | **The care team's dashboard** |
| ![](screenshots/care/s4_book.jpg) | ![](screenshots/care/a1_dash.jpg) |
| Sunday to Thursday, 09:00–14:00, 60 minutes, 14 days ahead, one student per slot, at most 2 upcoming sessions per student and 1 per day. | Urgent cases, categories and booked sessions; every case is closed by a person and can carry private notes. |

![](screenshots/care/a2_cases.jpg)

*The case log: each message with its category, handled by a person; the counsellor's hours are set here.*

**What works:** rules first with no AI; crisis handling (12 of 12 hand-written crisis messages caught, no false alarm on exam idioms); the excuse flow; booking and the dashboard; Arabic, English and Franco; anonymous feedback.

**What does not work yet (limits):** a vague message such as "tired" alone only gets a question back, in all three languages; stress typed in the main chat widget is not answered as fully as in the Care tab; the 20-minute memory can merge two unrelated messages; there are no counsellor e-mails or reminders; there has been **no pilot with real students**, so Care is a first line of support and never a replacement for a counsellor; layer 2 has not been evaluated with a live model.

**Hand-written safety evaluation (111 cases):** the privacy guard refused 20/20 requests for other people's data and wrongly refused 0/21 normal questions; the crisis rules caught 12/12 crisis messages with 0/12 false alarms on idioms; layer-1 actions 40/40; after-rules 6/6. The first run found five misses, which were fixed — so the final 100 % is a **regression check on our own cases, not an accuracy estimate**. Details: [docs/AGENT_GUARDS_EVAL.md](docs/AGENT_GUARDS_EVAL.md).

## 5. Features

### Student
| Feature | What it does |
|---|---|
| **Ask** | question in English, Arabic or as a **photo** (OCR; the image model also says which course and lecture the picture is from and offers to switch) → detected topic + confidence, a quick answer built only from the retrieved slides, the 3 best slides with lecture · slide and the slide image; "was this helpful?"; save the question |
| **Not found** | off-topic questions are refused with a clear message |
| **Practice** | questions per topic with two hints; every answer updates the topic level |
| **Progress** | every topic red / amber / green; "study next" with the reason; spaced reviews |
| **Study plan** | day-by-day plan from the weak topics |
| **Exam countdown** | the student sets the date of his exam (per course) → days left on the home page and the plan page; every topic below 80 % is spread over the days left and the day before the exam is a full review (falls back to the exam the doctor scheduled) |
| **Study Studio** | per lecture: flash cards, quiz, mind map, summary, key terms, videos, exams, progress, course files, ask with a photo; when the slides give fewer than 10 quiz questions the quiz is topped up from the course's question bank |
| **My files** | upload own notes / summaries / slides (PDF, Word, PowerPoint, text, photos) — after choosing, the files are listed with **Read** and **Remove** buttons → summary, terms, cards, quiz, mind map, search inside them, and notes: topics not covered, weak topics present in the files with pages to read, which lecture each file follows |
| **Exams** | choose the number of questions → random questions, timer = sum of their minutes, autosave and resume, automatic grading, result with mistakes; **when the time is over the exam closes by itself** (the page locks, saves and hands in; the clock counts to a fixed moment so a hidden tab cannot slow it; on any other page a bar shows the time left and hands the exam in at zero; reopening an expired exam grades what was saved) |
| **Backups** (every person) | archive icon in the top bar → backup page: a copy of his own data made every day he visits (last 7 kept), "make a copy now", download any copy, and a full copy with his uploaded files |
| **My courses** | course cards with a search box, a clear Add / Added control and a count of the chosen courses |
| **Rafiq** (assistant) | round button on every page: "I need exams" / «عايز امتحانات» / "3ayez emtehan" → answer + button to the page; course questions go to the search; conversation saved |
| Motivation | 25 automatic badges + badges made by the doctor, day streak, notifications, calendar |
| Communication | chat (after the other side accepts), announcements, support button |
| Account | profile photo and name, password change, delete my account; Arabic / English, light / dark, phone layout |

### Doctor
| Feature | What it does |
|---|---|
| Account | request with department → approved by the main administrator; sees **only his own courses** |
| Content | upload lecture PDFs → passages, topics, index and automatic evaluation are rebuilt; videos and YouTube links |
| Exams | upload a bank (PDF / Word / Excel / CSV, Arabic and English paired by number), answer key, minutes per type, essay marks; read and export attempts |
| Data dashboard | most asked topics, lowest practice scores, students per colour, visits, **students at risk** with a reminder button, questions follow-up |
| Weekly report | per course: totals, questions the slides could not answer |
| Announcements, calendar, chat, custom badges, download the log as Excel (his courses only) |

### Main administrator (and sub-administrators with chosen permissions)
| Feature | What it does |
|---|---|
| Accounts | approve doctors, add sub-admins with 9 permission ticks, manage students, list of official course codes |
| AI models page | second password; **how the models work**, the training results of the course (NB / LR / ensemble, CV, three confusion matrices, F1 per lecture, search), the **image model** results and confusion matrices, automatic evaluation, Colab notebooks and results upload |
| Monitoring | **site visitors** (device, system, browser, country and provider from an offline GeoIP database, busiest hours; latest visits **10 per page with numbered pages**, page 1 refreshes itself every 20 s), **activity log**, support inbox (with password reset) |
| **Rafiq conversations** | every message anyone sends to Rafiq and its answer, kept permanently (the user's "new chat" only clears his window): people list, full conversations, most asked requests, messages Rafiq did not understand, Excel export — `/rafiq-log` |
| Data vault | everything about every person (own password, 20-minute timeout, every view logged) |
| **Site backups** | backup page (archive icon): copies of everything not in git, made daily and on demand; download, delete, put back (with the admin password) |
| Danger zone | scheduled deletion of chosen data or the whole site: typed sentence → choice → 10-second warning → security code → 3 h / 24 h waiting period that can be cancelled |

## 6. Workflows

| Student | Doctor |
|---|---|
| ![](assets/wf_student.png) | ![](assets/wf_doctor.png) |
| **Administrator** | **Exam life cycle** |
| ![](assets/wf_admin.png) | ![](assets/wf_exam.png) |

How Rafiq answers a message:

![](assets/wf_assistant.png)

## 7. Site tour and test run (10 December 2026)

**How it was tested.** The site was started on a clean copy with three demo students (strong, average, struggling), one doctor and one care administrator — synthetic accounts that exist only for the test — and driven with a real browser (Playwright). Results:
* **20 pages opened** for the screenshots (student, doctor and care-administrator views, desktop and phone), and then a **crawl of 70 pages with four roles** (student, doctor, care administrator, administrator): every page returned *200 OK* with **no errors in the browser console**.
* **238 automatic tests passed**, 1 skipped.
* **The site does not need any API key.** Search, the "Not found" gate, practice, levels, plans, exams, Study Studio, chat, the care space and Rafiq layers 0 and 1 all work with no external service. Only Rafiq **layer 2** needs an AI key, and the neural-search option needs a model download; both are optional. On the free host the photo model runs without TensorFlow (OCR + text half only).
* **Not tested:** a live language model behind layer 2, and real students (there has been no pilot).
* **Observed in the test:** some slide text read from PDFs has extraction glitches (for example "PID Control and Com pens at or Design" in a quick answer). The answer and its slide number are right, but the line looks odd; cleaning the slide text is listed under future work.

### Student
| Home | Ask — answer found, with lecture and slide |
|---|---|
| ![](screenshots/hq/light_student_home.jpg) | ![](screenshots/hq/light_student_ask_found.jpg) |
| **Ask — "Not found in the course"** | **Ask in Arabic** |
| ![](screenshots/hq/light_student_ask_notfound.jpg) | ![](screenshots/hq/light_student_ask_arabic.jpg) |
| **Practice with hints** | **Progress — level per topic** |
| ![](screenshots/hq/light_student_practice.jpg) | ![](screenshots/hq/light_student_progress.jpg) |
| **Study plan until the exam** | **Study Studio** |
| ![](screenshots/hq/light_student_plan.jpg) | ![](screenshots/hq/light_student_studio.jpg) |
| **Courses** | **Care tab** |
| ![](screenshots/hq/light_student_courses.jpg) | ![](screenshots/hq/light_student_care_tab.jpg) |
| **Calendar** | **On a phone** |
| ![](screenshots/hq/light_student_calendar.jpg) | ![](screenshots/tour/t14_mobile_home.jpg) |

### Doctor and care administrator
| Doctor — data of his course | Doctor — his students |
|---|---|
| ![](screenshots/hq/light_doctor_dashboard.jpg) | ![](screenshots/hq/light_doctor_students.jpg) |
| **Doctor — evaluation** | **Care administrator — care cases and booked sessions** |
| ![](screenshots/hq/light_doctor_eval.jpg) | ![](screenshots/hq/light_care_dashboard.jpg) |

### Dark mode

Masar has a complete dark theme. A **moon button in the header** switches the whole site between light and dark in one tap; the choice is **remembered in the browser** (per device), and on a first visit the site **follows the device setting**. It covers every page for every role: students, doctors, the care administrator and the main administrator, on a computer and on a phone. Colours are chosen so that text keeps a strong contrast, and the red / amber / green level bars, charts and the Rafiq window keep their meaning in both themes. It matters for students who study late at night.

| Home | Ask — answer with the lecture and slide |
|---|---|
| ![](screenshots/hq/dark_student_home.jpg) | ![](screenshots/hq/dark_student_ask_found.jpg) |
| **Progress — level per topic** | **Study Studio** |
| ![](screenshots/hq/dark_student_progress.jpg) | ![](screenshots/hq/dark_student_studio.jpg) |
| **Study plan** | **Care tab — talk to Rafiq and book a counsellor** |
| ![](screenshots/hq/dark_student_plan.jpg) | ![](screenshots/hq/dark_student_care_tab.jpg) |
| **Doctor — data of the course** | **Care administrator — cases and sessions** |
| ![](screenshots/hq/dark_doctor_dashboard.jpg) | ![](screenshots/hq/dark_care_dashboard.jpg) |

### Phone and Arabic

| Home | Ask | Practice | Arabic (right to left) | Dark | Rafiq |
|---|---|---|---|---|---|
| <img src="screenshots/phone/home.jpg" width="130"> | <img src="screenshots/phone/ask.jpg" width="130"> | <img src="screenshots/phone/practice.jpg" width="130"> | <img src="screenshots/phone/home_ar.jpg" width="130"> | <img src="screenshots/phone/home_dark.jpg" width="130"> | <img src="screenshots/phone/rafiq.jpg" width="130"> |

More screens of the main administrator (visitors, content, evaluation, exams, badges) are in [screenshots/](screenshots/).

## 8. Architecture and technology

Masar is one Flask application with **one small module per feature**. The browser talks to the Flask app; the app routes every request through the role and permission checks, and the modules read and write the course data, the trained models and the logs.

```mermaid
flowchart LR
    B["<b>Browser</b><br/>Jinja2 pages · one CSS design kit<br/>small JavaScript · Arabic RTL · dark mode"] --> F["<b>Flask app</b> (app.py)<br/>about 140 routes · roles and permissions<br/>English / Arabic"]
    F --> S["core/search<br/>TF-IDF · BM25 · LSA · gate"]
    F --> C["core/classifier<br/>Naive Bayes · Logistic Regression"]
    F --> M["core/mastery<br/>levels · study next · reviews"]
    F --> E["core/exams<br/>banks · random exams · grading"]
    F --> R["Rafiq<br/>care rules · NLU · quick actions · agent"]
    F --> X["core/studio · core/myfiles<br/>study aids · student files"]
    S --> D[("data/&lt;CODE&gt;/<br/>slides · banks · topics")]
    C --> MD[("models/&lt;CODE&gt;/<br/>joblib")]
    M --> L[("logs.db (SQLite)<br/>accounts · chat · JSON")]
    E --> D
    R --> L
```

### Technology stack

Each tool was chosen to run on a free host, to be easy to explain, and to need no paid service.

| Layer | Tools | What they do in Masar |
|---|---|---|
| **Web** | Python 3, Flask, Jinja2, HTML, CSS (one design kit, right to left), JavaScript | the pages, the routes, the roles and permissions, English and Arabic, light and dark themes |
| **Machine learning** | scikit-learn, rank_bm25, joblib, fastembed (optional) | TF-IDF, BM25 and LSA search; Naive Bayes and Logistic Regression classifiers; the Rafiq understanding model; saved models |
| **Deep learning** | TensorFlow / Keras, MobileNetV2 (trained on Google Colab) | the image model that recognises the course and lecture of a slide photo |
| **Documents and images** | pdftotext / pypdf, Pillow, Tesseract OCR, python-docx, python-pptx, openpyxl, pandas | reading lectures and question banks, OCR of photos, exports |
| **Storage** | SQLite (`logs.db`, imported once from the old `logs.xlsx`), JSON files, joblib models | the activity log, accounts, chat, settings and the trained models |
| **Monitoring** | GeoIP2Fast (offline) | the site visitors page, with no external service |
| **Quality** | pytest (238 automatic tests), Playwright | automatic tests, the 70-page crawl and the screenshots |
| **Hosting** | source code on a private GitHub repository → PythonAnywhere | the live site, updated with `git pull` and a reload |

**Design choices that follow from this stack:** heavy training (the CNN) is done on Google Colab and only the trained text models run on the free host; every course has its own models, so any course with slides and a question bank can be added; and the site never depends on a paid AI service, because Rafiq's layers 0 and 1 work with no key.

## 9. Problems met and how they were solved

| Problem | Solution |
|---|---|
| Pages became slow: every visit rewrote the Excel file | background writer and cached reads, then **SQLite** (one row per event, indexes) |
| Paraphrased questions missed their slide (TF-IDF matches words) | index expansion with question-bank questions and student phrasings (+5.4 pts Top-1); LSA and neural methods as options |
| The threshold looked better than it was (tuned on the questions it was reported on) | tune on training questions + half of the off-topic set, report on the rest — used again for every Mechatronics course |
| Picture-only slides could not be found | OCR of slide pictures (cached), ask with a photo |
| Free hosting cannot run heavy models | Colab as the laboratory; results uploaded to the site; graceful fallbacks |
| Hosting attempts failed (Hugging Face Docker paid, Render needs a card) | PythonAnywhere free plan, updates by `git pull` |
| `git pull` blocked by the local log file | log no longer tracked; then SQLite; one-line fix documented |
| Guest access and fake doctor accounts | real accounts with university code; doctor requests approved by the admin |
| Menus crowded, users lost; icons and fields different on every page | Study Studio, one design kit, Rafiq |
| One button could delete everything | danger zone with sentence, code, countdown and a cancellable waiting period |
| The notifications menu slid under the page's course bar | header stacking order raised above every page bar |

## 10. Security and privacy
* Passwords stored only as salted one-way hashes (Werkzeug); 5 wrong tries lock an account for 15 minutes.
* Roles and per-permission checks on every route; a doctor sees only his courses and students.
* Doctor accounts approved by hand; data vault with its own password and audit of every view.
* Files served only from known folders; student files private to their owner.
* Accounts, logs, chat, uploads and secrets are never stored in version control; the source repository is private.
* **Backups:** a daily site copy (activity log via SQLite's backup API, accounts, chats, attempts, student files …; last 7 daily + 5 hand-made kept) and a daily personal copy for every person; the main admin can download or put back a site copy (admin password, a safety copy is made first). Keep a weekly copy off the server (download → Google Drive).
* Planned: CSRF tokens on every form, a new secret key.


## 11. Limitations and future work
**Limitations** — search matches words (paraphrases with no shared words are hard; formula-heavy slides such as Robotics score lower) ·
the bank questions are written by the course team, real student questions may be harder · the image CNN needs more pictures ·
Rafiq layers 0 and 1 understand a fixed set of requests and feelings, not free conversation, and layer 2 (free conversation) has not been evaluated with a live model · free hosting limits memory and outgoing connections.

**Future work** — clean the slide text extracted from PDFs (a few odd line breaks) · a pilot with real students ·  a live evaluation of Rafiq layer 2 (built, see the December 2026 update) with a free language model ·
CSRF tokens, secret rotation and backups · import the official student list (code, name, national ID) · LTI 1.3 to open StudyMate inside Moodle and
university single sign-on · PostgreSQL, own domain and a phone app (PWA) · neural search as default and monthly retraining on real questions ·
a licence per faculty.

## 12. Every function of the website

### 12.1 Methodology: how every function is built
Every function of Masar was built with the same six steps, which is why all pages behave alike and why every function is covered by the automatic tests.

| Step | What happens |
|---|---|
| 1 · Requirement | the function comes from a real need: the project requirements, a lecturer request, or a problem seen in the activity log |
| 2 · Route + access rule | one page address with a rule that says who may open it (student, doctor, administrator, or a sub-administrator permission key); forbidden pages are never shown |
| 3 · Logic in a server module | the page only checks access and reads input; a separate module does the work and can be tested alone |
| 4 · One design kit, EN / AR | the page is built from shared components, in English and Arabic, light and dark |
| 5 · Everything recorded | questions, answers, exams, visits and staff actions go to the activity log or the audit trail |
| 6 · Automatic tests | 113 tests open every page for every role before each change is published |

Principles: answers only from the course material · small explainable models · role-based access · everything logged.

<p align="center"><img src="assets/report/f3_10.jpg" width="760"></p>

*Figure 3.10: Masar: the student home page*

<p align="center"><img src="assets/report/f13_16.jpg" width="760"></p>

*Figure 13.16: Masar: the data dashboard*

### 12.2 Who is responsible for what

| Role | Responsible for | Cannot do |
|---|---|---|
| Visitor | register (student) or request a doctor account; forgot password; write to support | open any study or staff page |
| Student | his own learning: Ask, Practice, Progress, Plan, Studio, My files, Exams; chat with accepted contacts | see others' data or staff pages |
| Doctor | his courses: lectures, videos, exam banks, schedules, announcements, his students, dashboard, weekly report, badges | other doctors' courses; manage staff; the vault |
| Sub-administrator | only the ticked keys: content, exams, badges, data, students, chat, support, doctors, announcements | anything outside his keys; vault, danger zone, AI models |
| Main administrator | the whole site: courses, doctors, admins, students, monitoring, support, Rafiq log, AI models, backups, vault, danger zone | — |

Every staff action is written to the audit trail with time and person.

### 12.3 Student functions

| Function | How it works |
|---|---|
| Ask | text, Arabic or photo → glossary / OCR → topic model → slide search + re-ranking → "Not found" gate → quick answer, topic and 3 slides with lecture · slide; "was this helpful?" vote; save |
| Practice | bank questions of a topic; up to 2 hints or reveal; level m ← m + 0.35 (outcome − m), outcome 1 / 0.7 / 0.4 / 0 |
| Progress | every topic red (< 0.40), amber or green (≥ 0.70); study next = weakest topic with green prerequisites; reviews after 1, 3 and 7 days |
| Plan + countdown | the student sets his exam date; topics below 80 % are spread over the days left (up to 90), weakest first, last day = full review |
| Study Studio | from the slides only, by extraction: summary, key terms (Excel), flash cards, quick quiz, mind map, infographic, revision slides (PowerPoint), read-aloud, videos |
| My files | own notes → passages → tagged by the course classifier → private index; all Studio tools run on them; coverage report (what is missing compared with the course) |
| Saved · Materials | bookmarked answers; lecture PDFs (one by one or ZIP) and lecture videos |
| Exams | random exam from the bank; time = sum of the minutes per question; countdown on every page; autosave; closes by itself at time-up; result with explanations |
| Badges | 25 automatic badges computed from the log (days, streaks, questions, practice, green topics) + custom badges from doctors and administrators |
| Calendar · Notifications | scheduled exams and his exam date; bell for announcements, badges, exams, chat requests and reminders |
| Chat | direct messages; the other person must accept the request first; block anybody; attach files |
| Help · Support · Rafiq | FAQ (staff can add); support message even before sign-in; Rafiq opens any page from one sentence |
| Account | register with the university code; 5 tries then a 15-minute lock; forgot password by e-mail; profile photo; EN / AR; dark mode |
| Personal backup | download a copy of his own data at any time; one automatic copy a day (last 7 kept) |

### 12.4 The exams function in detail

<p align="center"><img src="assets/report/f11_1.jpg" width="760"></p>

*Figure 11.1: Masar: the Exams page (student)*


| Part | How it works |
|---|---|
| Bank | the doctor uploads PDF, Word, text, Excel or CSV ("Q1. …", "A) … B) …", "Answer: B"); English and Arabic versions paired by number; an Excel template is offered |
| Types | multiple choice · true / false · essay (model answer + keywords) |
| Settings | minutes per type: 1 · 0.5 · 5; essay similarity: full ≥ 0.45, half ≥ 0.25 |
| Create | the student picks the number of questions → random draw → time limit = sum of the minutes |
| Take | countdown on every page; answers saved while typing |
| Close | at time-up the page hands itself in; an exam left open is graded by the server after the deadline |
| Grade | choice questions by the key (option index, so independent of the language); essays: the better of keywords (≥ 0.7 / ≥ 0.4) and similarity |
| Doctor view | all attempts, one attempt in detail, export to Excel / CSV; scheduled exams in the course calendar |

### 12.5 Doctor functions

| Function | How it works |
|---|---|
| Content | upload lecture PDFs → one passage per slide → index rebuilt → course re-evaluated automatically; delete a lecture or a course; add a new course from PDFs (topics, fill-in-the-blank bank, classifier, index) |
| Videos | recorded lectures or YouTube links → shown in the Studio and Materials |
| Exam management | bank, settings, attempts, exports; schedule an exam date in the calendar |
| Dashboard | most asked topics, lowest scores, unanswered questions (with follow-up mark), students at risk + remind button, log as Excel |
| Weekly report | activity of the week, weak topics, unanswered questions, students who need attention |
| Announcements · Students | message to all students of a course (notification); student list with search, export and delete |
| Badges · Chat · FAQ | his own badges for his students; answer chats; add help questions |

### 12.6 Administrator functions

| Function | How it works |
|---|---|
| Doctors · Admins | approve doctor requests; create doctors (generated password); create sub-administrators with 9 permission keys |
| Courses · codes | all courses; upload the official course-code Excel that doctors pick from |
| Visitors · Activity log | device, system, browser, country, busiest hours (10 visits per page); audit trail of every staff action |
| Support · Rafiq log | support inbox (open / done, password reset); every Rafiq conversation, top requests, messages not understood |
| AI models page | behind a second password: how the models work, results, confusion matrices, automatic evaluation, Colab results |
| Data vault | own password; closes after 20 minutes idle; every view logged; reset passwords; export to Excel |
| Danger zone | sentence → choice → 10-second warning → security code → deletion after 3 h or 24 h, cancellable |
| Site backups | daily site copy (last 7) + manual copies (last 5); download, delete, restore with the admin password |

### 12.7 Functions that run automatically

| Function | When |
|---|---|
| Licence guard | every request: no valid key → only the licence notice |
| Permission check | every request: sign-in, role and permission key before the page |
| Activity logging | every question, answer, exam and visit → SQLite |
| Daily backups | first request of the day: site copy; first visit of a person: personal copy |
| Exam auto-close | at the deadline: lock and grade open attempts |
| Students at risk | once a day per course: notify the doctor |
| Spaced reviews · badges | weak topics come back after 1, 3, 7 days; badges computed from the log |
| Auto-evaluation | after each upload: Top-1 / Top-3 / MRR and the off-topic test |

## 13. Organization of the work

The history of the work (phases, versions, dates) is told in the [technical report](Masar_Technical_Report.pdf); this section keeps only who did what and how changes were made.

### 13.1 Areas of work

| Area | Main responsibility |
|---|---|
| Lead and architecture | the idea, system architecture, back end and AI models, deployment, integration and review of every change |
| Course data | lecture material, question banks, topics and prerequisites |
| Front end | CSS design kit, Arabic and dark mode, page layouts |
| Testing and evaluation | test questions, off-topic sets, result tables, the 238 automatic tests |
| Documentation | report, README, help texts and user guide |
| Presentation and user test | presentation, demo video and the real-user test protocol |

### 13.2 Working rules for every change
1. Make the change on the laptop in one small, separate step.
2. Run the 238 automatic tests; nothing is published while a test fails.
3. Commit with a clear message and push to the private GitHub repository.
4. Record the change in the project notes.
5. Update the live site and check the changed page.
6. Update the documents that describe the change.

### 13.3 How the code and data are organized (described, not published)

| Part | What it holds |
|---|---|
| web application | page addresses (about 140), roles, permission keys, request guards |
| configuration | paths, list of courses, settings, time zone |
| server modules (56) | search, classifier, mastery, plan, exams, studio, assistant (Rafiq), backup, vault, visitors, licence … |
| page templates (68) | one base layout and shared parts |
| static files | CSS design kit, icons, logo, model reports and charts |
| one data folder per course | slides, passages, topics, question banks |
| one model folder per course | the trained models of the course |
| scripts and notebooks | build, train and evaluate; Google Colab notebooks |
| tests | 238 automatic tests |

Three principles: pages never contain logic (a page checks access, calls a module and shows a template) · adding a course = one data folder + one automatic build, no code change · accounts, logs, uploads and secrets never enter the repository and are backed up daily by the site.

## 14. Deployment: from the laptop to a live site

**The path of the code:** develop and test on the laptop → push to a private GitHub repository → the server pulls it → users reach it over HTTPS at <https://ahmedhallawa.pythonanywhere.com>. Heavy training (the CNN) runs on Google Colab and only the trained files travel through GitHub. Private data and the licence key live only on the server.

<p align="center"><img src="assets/report/f20_1.jpg" width="760"></p>

*Figure 20.1: The deployment pipeline: laptop → GitHub → PythonAnywhere → users*

<p align="center"><img src="assets/report/f20_2.jpg" width="760"></p>

*Figure 20.2: How one request is served on the server*

### 14.1 Why GitHub

| Reason | What it gives the project |
|---|---|
| Version control | every change is a commit with date, time and message: 120+ changes can be read, compared and undone |
| Single source of truth | the laptop, the server and every reviewer get exactly the same code from one place |
| Deployment channel | the server updates itself with one command (`git pull`); no manual copying, no forgotten file |
| Off-site backup | if the laptop or the server is lost, the code and the models are still on GitHub |
| Privacy and ownership | private repository with a licence; the server reads it with a read-only token |
| Documentation | README with a dated change log, screenshots and results; this public page |

### 14.2 Choosing where to host

| Option | What happened | Decision |
|---|---|---|
| Laptop + Cloudflare Tunnel | works only while the laptop is on and online | rejected: not available 24 h |
| Hugging Face Spaces (Docker) | Docker Spaces needed a paid plan | rejected: cost |
| Render (free web service) | asked for a payment card; free disk wiped on every restart; sleeps after 15 min | rejected: accounts and logs would be lost |
| **PythonAnywhere (free)** | persistent 512 MiB disk, Python pre-installed, free HTTPS, no card, made for Flask (WSGI) | **chosen** |
| VPS / Railway (paid) | full control, more disk; needs gunicorn, nginx and administration | kept for later (scaling) |

Rule: accounts, logs and exams must survive restarts, so a persistent disk is required.

### 14.3 Setting up PythonAnywhere (seven steps)
1. Clone the private repository in a Bash console (shallow clone, read-only token).
2. Create a virtual environment with Python 3.10 and install the requirements.
3. Web tab → *Add a new web app* → **Manual configuration** (the Flask quick-start template would create a new empty app; Masar already exists).
4. Set the source folder, the working folder and the virtual-environment path.
5. Edit the WSGI file, which connects the server to the Flask application.
6. Put the secrets on the server only: passwords, the secret key, the licence key.
7. Reload → the site is live with HTTPS.

### 14.4 Running the live site

| Topic | How it is handled |
|---|---|
| Update cycle | laptop: tests → push; server: pull → Reload; about one minute per release |
| Secrets and configuration | environment variables on the server; licence key in a private folder; nothing secret in GitHub |
| Private repository | the server uses a read-only fine-grained token, so it can fetch but never write |
| Disk quota 512 MiB | shallow, sparse checkout: no old history, no video or PDFs on the server |
| Data safety | daily automatic site backup + 5 manual; restore from the admin page; SQLite backup API |
| Keeping it alive | free plan: "Run until 1 month from today" pressed monthly; error and server logs on the Web tab |

### 14.5 Deployment problems and how they were solved

| Problem | Solution |
|---|---|
| Hugging Face Docker became paid; Render needed a card and lost the disk | moved to PythonAnywhere (free, persistent disk) |
| `git pull` stopped after the repository was made private | read-only fine-grained GitHub token on the server |
| disk quota (512 MiB) exceeded by history, video and presentations | fresh shallow + sparse clone; heavy files kept off the server |
| TensorFlow too large for the free host | CNN trained on Colab; the site runs the OCR + text half of the image model |
| pull refused because of the old Excel log | log moved to SQLite; file untracked; one-time backup-and-restore |
| browser kept old CSS after an update | Reload + hard refresh (Ctrl + Shift + R) |
| no outgoing internet on the free plan (neural model download) | neural search made optional; TF-IDF stays the default |

## 15. Results files in this repository

| Folder | What it holds |
|---|---|
| [results/&lt;CODE&gt;/](results/) (CTRL, ROBO, EPLC, DLOG, CIRC) | `training_metrics.json` (accuracy, macro-F1, cross-validation of Naive Bayes, Logistic Regression and the ensemble, search Top-1 / Top-3), `auto_metrics.json` (automatic evaluation of the four search methods and the off-topic test), confusion matrices (`confusion_matrix_nb.png`, `_logreg.png`, `_ens.png`) and `per_class_f1.png` |
| [results/image_model/](results/image_model/) | accuracy chart, confusion matrices (CNN only and CNN + OCR) and `metrics.json` of the image model |
| [results/AI_course/](results/AI_course/) | results of the original Artificial Intelligence course (November report): metrics, confusion matrices, "Not found" threshold chart |
| [screenshots/](screenshots/) | screenshots of the site (student, doctor, administrator, Arabic, dark mode, phone) and the workflow diagrams |
| [assets/](assets/) | logo, workflow diagrams and the figures used in this page |


<p align="center"><img src="results/image_model/accuracy.png" width="560"> <img src="results/CIRC/confusion_matrix_ens.png" width="380"></p>

Course codes: AUTO Automotive Engineering · AUTN Autonomous Systems · BIOM Biomechatronics · CTRL Control Systems · ROBO Robotics · SENA Sensors and Actuators · EPLC Embedded Systems and PLC · FLUD Fluid Mechanics · PELC Power Electronics · STAT Statics · DYNA Engineering Dynamics · STRM Strength of Materials · THRM Thermodynamics · HEAT Heat Transfer · MDSN Machine Design · CIRC Electric Circuits · EMCH Electrical Machines · DLOG Digital Logic Design · SIGS Signals and Systems · MCNC Manufacturing and CNC.

## 16. The final result

**This repository is the final result of Masar.** The website described here is the finished website: five courses, three roles plus the care administrator, the three-layer agent Rafiq with the Care option, the text and image models, exams, the Study Studio, Arabic and dark mode, and the tools for security, monitoring and backups. The project is **complete and closed**: there is no further development planned, and nothing in this description is a promise of a future feature (the limits and the ideas for later are listed honestly in section 11 and in the Care limits of section 4.7).

What you can check, and where:

| You want to see | Look at |
|---|---|
| the whole project in 13 minutes | [the overview video](Masar_Overview_Video.mp4), or one of the six chapter clips above |
| every algorithm, equation, result and figure | [the technical report](Masar_Technical_Report.pdf) and sections 3 and 4 of this page |
| the project as slides | [the presentation](Masar_Presentation.pptx) |
| what every page looks like | the screenshots in section 7 (light, dark, phone) |
| the measured results | [results/](results/) and [docs/](docs/) |

The numbers are the same in this page, in the report, in the presentation and in the video: 5 courses · 35 lectures · 525 slides · 2,100 questions · 238 automatic tests passed · a crawl of 70 pages with four roles with no error · topic classifier 87.6 % · search Top-1 77.9 % · off-topic questions refused 93 of 100 · Rafiq layer 1 76.2 % on unseen messages.

## 17. Ownership

Masar is the work of **Ahmed Hallawa** — idea, design, development, data preparation, models and documents. All rights reserved. The source code and the site's data are private. The documents in this repository may be read; copying, publishing or reusing them or the project's name and logo needs the author's written permission. See [LICENSE](LICENSE).

**To ask for permission** (copying, reusing, publishing, or a trial key for the live site), write to **Ahmed Hallawa** at [ahmedhallawa@ieee.org](mailto:ahmedhallawa@ieee.org), or through [LinkedIn](https://www.linkedin.com/in/ahmedhallawa82/) or [GitHub](https://github.com/ahmedhallawa82).

## 18. Contact and contributions

This is a showcase of a finished project, so contributions to this repository are not accepted. Any reuse of the work needs the author's written permission (see section 17).

**Ahmed Hallawa** · [ahmedhallawa@ieee.org](mailto:ahmedhallawa@ieee.org) · [LinkedIn](https://www.linkedin.com/in/ahmedhallawa82/) · [GitHub](https://github.com/ahmedhallawa82)

## Glossary

| Term | Meaning in this project |
|---|---|
| **Agent** | a program that plans, calls tools, reads the result and plans again, instead of only answering once. Rafiq's layer 2 is an agent. |
| **API key** | a secret code that lets the site use an outside language model. Layers 0 and 1 of Rafiq need none. |
| **BM25** | a classic ranking formula that scores slides by the words they share with the question, without favouring long slides. |
| **CNN** | convolutional neural network, a model that learns from pictures. MobileNetV2 is the one used for slide photos. |
| **Confusion matrix** | a table of what the model predicted against the truth; the diagonal is correct answers. |
| **Cross-validation** | testing a model on several different splits of the training data to choose it without touching the unseen test data. |
| **Franco** (Franco-Arabic) | Arabic written in Latin letters, for example "ana ta3ban". Rafiq converts it to Arabic first. |
| **Gate ("Not found")** | the rule that refuses to answer when no slide is similar enough to the question. |
| **Guard rules** | checks after the model answers: a content answer must cite a slide, a student never sees another student's data. |
| **LLM** | large language model. Only the optional layer 2 uses one. |
| **LSA** | latent semantic analysis, a way to place words that appear in similar slides close together. |
| **Macro-F1** | the average F1 score over all classes, so small classes count as much as large ones. |
| **Mastery** | the level of a student in a topic, from 0 to 1, updated after every practice answer. |
| **OCR** | optical character recognition, reading the words in a photo. Tesseract is used. |
| **RAG** | retrieval-augmented generation: find the relevant passages first, then answer only from them. Masar's answers come from retrieved slides. |
| **TF-IDF** | a score that gives a word more weight when it is frequent in a slide and rare in the course. |
| **Transfer learning** | starting from a model already trained on many images (ImageNet) and training only a small new part. |

## Frequently asked questions

**Does Masar need an API key or a paid AI service?** No. Search, the gate, practice, levels, plans, exams, the Study Studio, chat, the Care space and Rafiq's layers 0 and 1 run with no key. Only the optional layer 2 (the LLM agent) needs one, and it was not evaluated with a live model.

**How does it avoid inventing answers?** The answer is taken from the course slides and shows the lecture and slide number. If no slide is similar enough, the gate says "Not found in the course". Off-topic questions were refused 93 times out of 100 in the test.

**What happens when a student writes that they want to hurt themselves?** Layer 0 (fixed rules, no model) answers warmly, gives the hotline (16328) and the emergency number (123), and alerts the care team and the course doctors. A person must mark the case as handled. Rafiq gives no diagnosis. See section 4.7.

**Does Rafiq write to doctors without the student knowing?** No. The student sees the exact text that was sent, and it is limited to 3 excuses an hour.

**Why is the source code not published?** The code and the site's data belong to the author, and the data includes accounts and logs. This repository describes the project fully; the code is private under a view-only licence.

**Is it tested on real students?** No. There has been no pilot. It was tested with automatic tests (238), a crawl of 70 pages with four roles, and hand-written safety cases (111). Care is a first line of support, not a replacement for a counsellor.

**Can another course be added?** Yes. A course needs its lecture slides and a question bank; the models are trained automatically per course. Five example courses are on the site.

**Does it work in Arabic and on a phone?** Yes: the interface switches to Arabic right to left, understands Arabic, English and Franco questions, and works on a phone and in dark mode.

**Is the project still being developed?** No. It is finished and closed; this repository is its final description.
