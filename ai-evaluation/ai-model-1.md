# AI Model 1: ChatGPT GPT-6 (OpenAI)

**Date:** December 9, 2026
**Run by:** Emily Zhu

## Prompt

```text
You are a college instructor at Seneca Polytechnic grading a first-year group project for CEP146: Essential Tools for Programmers. The students are in their first semester of a programming diploma, so judge the work at that level, not as a graduate research project.

The assignment: a team of 3 researched a current AI event, made a 2:30 to 3:00 YouTube video where every member speaks, ended the video with a discussion question, and kept all their work and collaboration on GitHub.

Our topic: "Who Makes Sure You Know It's AI?" It covers the EU AI Act's Article 50 transparency rules for labeling AI-generated content, how YouTube and Meta label AI content today, and a 2026 study on whether labels actually work.

GitHub repository: https://github.com/EmilyZhu-027/CEP-Project2
YouTube video: [ADD YOUTUBE LINK HERE]

Please evaluate our project using the rubric below. Each category is worth 25 points (100 total).

1. Content & Presentation (25)
   - Is the AI topic recent (within the last 6 to 12 months)?
   - Is the information accurate and explained in simple, clear language?
   - Is the video organized and within the 2:30 to 3:00 time limit?
   - Does the group explain why this topic matters to society?
   - Does the video end with a thoughtful discussion question?
   - Do all team members participate?

2. GitHub Collaboration (25)
   - Is the repository organized and easy to navigate?
   - Did all team members make commits?
   - Are Issues, branches and pull requests used?
   - Does the README have everything required (names, topic summary, YouTube link, discussion question, sources)?
   - Is the Discussion board used?

3. AI Evaluation Setup (25)
   - Were 2 different AI models used?
   - Are the full prompts saved and visible in the repository?
   - Was the rubric included in the prompt?
   - Are the full AI responses saved?
   - Is the prompt specific and thoughtful?

4. Reflection Quality (25)
   - Does the reflection compare the two AI grading results?
   - Does the group give a clear opinion on whether they agree with the AI's grade?
   - Does the group reflect on how AI helped or did not help their research?
   - Is it honest and specific, with real examples?

Things we especially want feedback on:
- Are our facts about the EU AI Act accurate? Point out anything that looks wrong or outdated.
- Is our discussion question open enough to start a real debate, or does it have an obvious answer?
- What is the weakest part of our GitHub setup?

Please give us:
- A score out of 25 for each category, with one or two sentences explaining each score
- A total out of 100
- 2 to 3 specific strengths
- 2 to 3 specific things to improve
- If you could not open a link or watch the video, say so clearly instead of guessing
```

## Full Response

# **CEP146 Group Project 2 — Evaluation**

**Grading standard:** First-semester Seneca Polytechnic programming diploma level. I will assess whether the group met the assignment requirements, communicated its research clearly, and demonstrated practical collaboration skills—not whether the project meets university-level research standards.

**Important limitation:** Your YouTube link is currently a placeholder (`[ADD YOUTUBE LINK HERE]`). I cannot evaluate the actual video, its duration, speaking participation, presentation quality, or ending discussion question until I have the real link. I will not assume those requirements were met.

## **1\. Preliminary findings from the GitHub repository**

Repository accessible

I successfully opened your public repository:

[EmilyZhu-027/CEP-Project2](https://github.com/EmilyZhu-027/CEP-Project2?utm_source=chatgpt.com)

The repository contains these files:

* `Outline.docx`  
* `References.docx`  
* `Research from references.docx`  
* `Team script.docx`  
* `Video Presentation CEP146 (2).mp4`  
* `Who Makes Sure You Know It's AI.pptx`  
* `README.md`

This is a good starting point. You have included research, planning, a script, slides, and a video rather than submitting only the final presentation.

### **A significant GitHub problem**

Needs correction

Your README currently contains Git merge-conflict markers:

```
<<<<<<< HEAD
## Topic of Choice and Query

=======
Topic of Choice and Query
...
<<<<<<< HEAD
## Team Members
```

These markers should not appear in a finished project. They indicate that a merge conflict was not properly resolved.

The README also appears incomplete. Although it includes the team members and discussion question, I could not find a clearly organized sources section or a YouTube video link in the rendered README.

GitHub+1

### **GitHub collaboration evidence**

| Requirement | What I could verify |
| ----- | ----- |
| Repository organization | Files present |
| Commits | 12 commits |
| Issues | 0 issues |
| Pull requests | 0 PRs |
| Branches | Main branch visible; other branches not verified |
| Discussions | Not verified |
| README | Merge conflict and incomplete information |

The biggest weakness is not the number of files. It is the lack of visible collaboration workflow. Issues and pull requests are empty, and the README has unresolved merge-conflict markers.

EmilyZhu-027/CEP-Project2 · GitHub+2

Having 12 commits is positive, but I still need to inspect the individual commit authors before confirming that all three members contributed.

## **2\. Content and factual accuracy**

Relevant topic

Your topic is appropriate for this assignment and has a strong connection to current events.

It connects three important questions:

1. What does the law require?  
2. What are social media platforms actually doing?  
3. Do AI labels change how people think about or trust online content?

This is a logical research structure for a three-person presentation.

### **EU AI Act fact-check**

I checked the European Commission's official information and found several important distinctions your group should understand.

| Topic | Correct information |
| ----- | ----- |
| Article 50 | Covers transparency obligations for certain AI systems. |
| AI interactions | People generally need to be informed when directly interacting with AI, unless it is obvious. |
| AI-generated content | Providers have obligations to use machine-readable marking that enables detection. |
| Deepfakes | Deployers must disclose qualifying AI-generated or manipulated deepfakes. |
| Public-interest text | Certain AI-generated or manipulated text must be disclosed, subject to exceptions including human review and editorial responsibility. |
| Effective date | Article 50 transparency obligations apply from August 2, 2026\. |

Sources: European Commission's [Article 50 FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act?utm_source=chatgpt.com) and [implementation timeline](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act?utm_source=chatgpt.com).

Shaping Europe’s digital future+1

**Three things I would pay particular attention to:**

* **Not all AI-generated content has the same disclosure requirement.** Article 50 distinguishes between providers, deployers, AI interactions, deepfakes and certain public-interest publications.  
* **Machine-readable marking is not the same as a visible label.** A technical marker helps systems detect AI content, while a visible disclosure informs ordinary viewers.  
* **The effective date needs context.** August 2, 2026 is the general application date. Certain AI systems already on the market before that date have until December 2, 2026 to comply with Article 50(2) marking and detection requirements.  
   AI Act Service Desk+1

### **YouTube and Meta**

Your comparison is a good idea because the platforms use different approaches.

For example:

* YouTube announced more prominent AI labels and automatic detection improvements on May 27, 2026\.  
   YouTube Insider  
* Meta uses its "AI info" label, including information based on industry-shared signals and creator self-disclosure. Its December 2, 2026 update also distinguishes between AI-generated content and content merely edited using AI.  
   关于Facebook+1

One potential mistake would be saying that every AI-edited photograph automatically receives the same visible label. The platforms distinguish between substantial generation, manipulation and minor editing.

### **The 2026 study**

I found relevant 2026 research, including:

* A February 2026 PNAS Nexus study involving 1,601 participants. It found that AI authorship labels did not significantly change the persuasive effects of messages.  
   Stanford Graduate School of Business+1  
* A March 2026 study examining AI labels and social media engagement. It found that disclosure could reduce engagement, depending on the type of content and timing of disclosure.  
   Springer

These are useful examples, but I cannot confirm which study your group used because I could not inspect the contents of your research document.

**My recommendation:** Make sure your presentation does not conclude that labels are completely useless. A label can improve transparency without necessarily changing someone's opinion or behaviour. Those are two different outcomes.

## **3\. Discussion question**

Your README contains this question:

> If AI labels are easy to overlook or remove, who should be responsible for making sure people know that content was generated by AI?

Good discussion question

I would give this question positive feedback.

It does not have one obvious answer. Students could argue that responsibility belongs to:

* AI developers who create the technology.  
* Social media platforms that distribute content.  
* Content creators who upload AI-generated material.  
* Governments that establish and enforce regulations.  
* Users who share information without checking it.

It also connects directly to your project title.

I would keep the original question. It is already suitable for a college-level discussion.

## **4\. Final grading**

These are evidence-based provisional marks. I am not awarding points for requirements that I cannot verify from the accessible submission.

# **20 / 100**

Provisional score based on accessible evidence

**1\. Content & Presentation**

## **12/25**

Relevant and timely topic with a logical research direction. Actual video quality, accuracy of the script, timing and participation cannot be verified.

**2\. GitHub Collaboration**

## **8/25**

Several project files and 12 commits are present, but the README has unresolved conflicts, Issues and PRs are empty, and other collaboration evidence is unverified.

**3\. AI Evaluation Setup**

## **0/25**

I could not find identifiable files containing two AI models' full prompts, the grading rubric and complete AI responses.

**4\. Reflection Quality**

## **0/25**

I could not find a reflection document or identifiable reflection section comparing the two AI evaluations.

**Total**

# **20/100**

**Important grading note:** The 0 marks for AI Evaluation Setup and Reflection mean I could not locate the required evidence in the accessible repository. If those materials are inside the Word documents, they should be made clearly identifiable and accessible before treating these as final marks.

Likewise, the Content mark is incomplete because I could not watch the video.

## **5\. Specific strengths**

### **1\. Strong topic selection**

The topic is relevant, socially meaningful and suitable for first-year students. Comparing legal requirements with actual platform practices makes the project more interesting than simply explaining what AI is.

### **2\. Good preparation and documentation**

You uploaded an outline, research document, references, script and presentation slides. This demonstrates an attempt to document the entire project process.

### **3\. Thoughtful discussion question**

Your question encourages discussion about responsibility rather than asking students to repeat information from the presentation.

## **6\. What I would improve first**

In order of priority:

**1\. Fix your README immediately.**

Remove all merge-conflict markers and organize the README into sections:

* Project title and summary  
* Team members  
* YouTube video link  
* Discussion question  
* Sources and references  
* AI evaluation documentation  
* Reflection

**2\. Make your GitHub collaboration visible.**

For a three-person project, I would expect to see:

* Commits from all three members.  
* At least a few meaningful Issues.  
* Feature or task branches.  
* Pull requests showing collaboration and review.  
* Discussions containing actual team conversations.

Having 12 commits is a start, but commits alone do not demonstrate the full collaboration process.

**3\. Add the AI evaluation and reflection materials.**

Create a clearly named folder:

```
CEP-Project2/
│
├── README.md
├── Research/
├── Presentation/
├── AI-Evaluation/
│   ├── Model1-Prompt.md
│   ├── Model1-Response.md
│   ├── Model2-Prompt.md
│   └── Model2-Response.md
│
└── Reflection.md
```

Make sure both prompts contain the complete rubric, and both responses are saved without cutting out the scores or explanations.

For the reflection, discuss actual differences between the AI models. For example, did one model give more importance to research accuracy while the other focused more on GitHub collaboration? Did either model misunderstand something?

## **7\. Instructor's final comments**

Your project has a promising foundation. The topic is relevant, the research direction makes sense, and the repository contains several useful project materials.

However, the submission currently has a major documentation and evidence problem. A finished project should make it easy for an instructor to verify every requirement without searching through multiple unrelated files.

I would particularly encourage you to spend time improving the README and making your AI evaluation and reflection sections easy to locate.

**Video verification:** Your repository contains a 42 MB MP4 file, but GitHub's preview would not let me watch it. The YouTube link in your message is also still a placeholder. Therefore, I have not verified the 2:30–3:00 duration, whether all three members speak, presentation quality, or the actual ending question.

**One final thing:** Send me the actual YouTube link and, if possible, upload the AI evaluation and reflection documents here. I can then complete the missing grading sections and give you a much fairer final assessment.
