# AI Model 2: Claude Opus 5.5 (Anthropic)

**Date:** December 9, 2026
**Run by:** Rushi Patel

## Prompt

This is the exact prompt Rushi sent, including a copy-paste mistake: the prompt was pasted in twice, and the second copy starts in the middle of the line "2 to 3 specific things to".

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
- 2 to 3 specific things to You are a college instructor at Seneca Polytechnic grading a first-year group project for CEP146: Essential Tools for Programmers. The students are in their first semester of a programming diploma, so judge the work at that level, not as a graduate research project.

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
- If you could not open a link or watch the video, say so clearly instead of guessingimprove
- If you could not open a link or watch the video, say so clearly instead of guessing
```

## Full Response

**What I could and couldn't check**

* **Opened:** everything in the repo (README, the 4 Word files, the slides, commit history, branches) and the video file stored in the repo. I couldn't watch the video the way a viewer would. I measured its length, sampled frames every second, and ran a rough machine transcript, which matches your Team script.  
* **Couldn't open:** the YouTube link, because it's still a placeholder. GitHub also blocked me from the **Issues** and **Discussions** pages, so I can't say whether you used them. The repo has only a `main` branch and no sign of any pull request.

### **Scores**

| Category | Score |
| ----- | ----- |
| Content & Presentation | **21/25** |
| GitHub Collaboration | **11/25** |
| AI Evaluation Setup | **9/25** |
| Reflection | **0/25** |
| **Total** | **41/100** |

1. **Content & Presentation (21):** The topic is recent and explained in plain language. The video runs 2:57, all three of you speak with clean handoffs, and the "trust" point explains why it matters. I took points off for the factual problems below and because the video ends on a \~5-second Sources card, not on the question.  
2. **GitHub Collaboration (11):** All three of you committed, but unevenly (Timothy 9 of 12 commits, Emily 2, Rushi 1). Everything went straight to `main` with no branches or PRs. The README still has merge-conflict markers (`<<<<<<< HEAD`) and has no YouTube link or sources. If you did use Issues and Discussions, this could go up 2–3 points.  
3. **AI Evaluation Setup (9):** The prompt itself is good: it includes the full rubric, asks targeted questions and tells the AI not to guess. But nothing is saved in the repo yet, only one model has been run, and the prompt you sent has the whole prompt pasted into itself. It starts over after "2 to 3 specific things to" and ends with "guessingimprove".  
4. **Reflection (0):** There's no reflection in the repo yet. That's expected, since it depends on the AI results.

The low total comes almost entirely from categories 3 and 4 not being done yet. The research and video are strong.

### **Your three questions**

**EU AI Act facts.** Most of them hold up: the rules kicked in on 2 August 2026, and the only extra time, until 2 December 2026, went to the marking duty for generative AI systems already on the market. The €15M / 3% figure is right too; it's whichever is higher. Things to fix: [cooley](https://cooley.com/news/insight/2026/2026-08-03-eu-ai-act-transparency-obligations-take-effect-2-august-2026)[cms](https://cms.law/en/gbr/legal-updates/eu-ai-act-transparency-real-world-examples)

* **"If you post a deepfake, you have to say it's AI" is wrong for ordinary users.** The Commission's own FAQ uses this exact case, someone making deepfakes and sharing them on social media in a personal capacity, and puts it outside the AI Act. The rule applies to businesses and professionals. This actually helps your argument: the law skips ordinary posters, so platform rules have to fill that gap. [ec.europa.eu](https://digital-strategy.ec.europa.eu/es/node/17084)  
* **The grace period** covered only the machine-readable marking for systems already on the market, not "older AI tools" in general.  
* **"Updated December 1, 2026"** is only the web page's last-update stamp. The Commission actually released the guidelines on 20 July 2026\. Cite that date. [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/guidelines-ai-transparency-obligations)[europa](https://europa.eu/newsroom/ecpc-failover/pdf/ip-26-1653_en.pdf)

**Outdated platform facts**, which affect your Content score:

* **YouTube:** It's no longer just creators ticking a box. Since late May 2026, realistic AI videos get an automatic label even when the uploader says nothing, and the label can't be removed from Veo-made videos or ones whose C2PA data marks them as fully AI-generated. [musicbusinessworldwide](https://www.musicbusinessworldwide.com/youtube-will-now-automatically-detect-and-label-ai-videos/)[qz](https://qz.com/youtube-automatic-ai-detection-labels-videos-052726)  
* **Meta:** Your source is from April 2024\. Since then, posts that were only edited with AI show the AI info label in the post's menu instead of under the post. As of December 2, 2026, realistic AI posts on Instagram without a disclosure can no longer be recommended to new audiences, and a new "Captured with a camera" tag marks confirmed real photos. The video also says Meta's label comes only from hidden signals, but your own outline correctly adds self-disclosure. [TechCrunch](https://techcrunch.com/?p=2877344)[TechCrunch](https://techcrunch.com/2026/12/02/instagram-cracks-down-on-undisclosed-realistic-ai-generated-content/)  
* **What's correct:** your C2PA/IPTC point checks out; those are the metadata standards Meta reads. Every detail you give about the study matches its summary: 1,018 Dutch participants, three interventions, no clear winner overall, and community notes doing best on immigration images. [TechCrunch](https://techcrunch.com/2024/07/01/meta-changes-its-label-from-made-with-ai-to-ai-info-to-indicate-use-of-ai-in-photos/?stream=top)[mediawell.ssrc.org](https://mediawell.ssrc.org/?p=517749)

**Discussion question.** It's open, but it leans toward an obvious answer. Your "chain" slide answers it right before you ask it, so viewers will likely just say "everyone shares it." A sharper question makes people pick a side, for example:

* "EU law doesn't make regular people label deepfakes they post for fun. Should it, or should platforms carry that responsibility?"  
* "Should platforms auto-label anything their detector flags as AI, even if real videos sometimes get labeled by mistake?"

**Weakest part of your GitHub setup.** No branches or pull requests: everything was committed straight to `main`. The conflict markers in the README are the visible result, since two edits collided and the markers got committed. Also, GitHub can't show what changed inside .docx or .pptx files, so your history is hard to review.

### **Strengths**

1. **Programmer framing:** comparing metadata to file properties, C2PA to a signed Git commit, and showing how a screenshot creates a new file without the label. This fits CEP146 perfectly.  
2. **Tight, balanced video:** each person owns a section (about 47 s, 67 s and 58 s) with clear handoffs, and the "chain" slide ties it together.  
3. **Strong sources:** primary EU documents and a real 2026 peer-reviewed study, reported accurately.

### **To improve**

1. **Fix the README today:**  
   * Remove the conflict markers.  
   * Add the YouTube link and a sources list.  
   * Use one title. The README says "Should AI-Generated Content Be Labeled?" and the video says "Who Makes Sure You Know It's AI?"  
   * Put a real URL behind the "European Commission guidelines" text.  
   * Add Rushi to the Outline's member list.  
   * Consider removing student numbers, since the repo is public.  
2. **Correct the facts** (personal-use deepfakes, YouTube auto-labels, Meta's Dec 2 change, the guidelines date). If you don't re-record, put a short correction in the YouTube description. Cut the Sources card so the video ends on the question.  
3. **Use the GitHub workflow for what's left.** Open an Issue for each task (prompt, the two AI responses, reflection), work on a branch, and have a teammate review each PR. Save the prompt and responses as .md files. Fix the doubled prompt before you run your second model, and mention in your reflection that this run used the doubled version.

Want this as a .md file you can drop into the repo as your saved AI response?
