# Group Reflection

**Team:** Rushi Patel, Emily Zhu, Timothy Immanuel
**Topic:** Who Makes Sure You Know It's AI? The EU AI Act's Transparency Rules

---

## Part A: AI Grading Reflection

Both evaluations were run on December 9, 2026, using the same prompt (saved in `/ai-evaluation/`). One thing affected both results: we ran them **before** we pushed our updated files. Both AIs saw the old repository, which had merge-conflict markers in the README and no AI evaluation or reflection files. The YouTube link in the prompt was also still a placeholder, because the video was not uploaded yet.

### A1. AI Model 1: Summary

- **Model used:** ChatGPT GPT-6 (OpenAI), run by Emily
- **Scores:** Content & Presentation 12/25, GitHub Collaboration 8/25, AI Evaluation Setup 0/25, Reflection Quality 0/25. **Total: 20/100**
- **Main strengths it named:**
  - Strong, socially relevant topic that compares what the law requires with what platforms actually do
  - Good preparation, because we uploaded an outline, research notes, references, a script and slides, not just the final video
  - A thoughtful discussion question with no single obvious answer. It told us to keep it as it is.
- **What it said to improve:**
  - Fix the README: remove the merge-conflict markers and add the video link, sources and clear sections
  - Make our collaboration visible with Issues, branches, pull requests and Discussions
  - Add clearly named AI evaluation and reflection files

### A2. AI Model 2: Summary

- **Model used:** Claude Opus 5.5 (Anthropic), run by Rushi
- **Scores:** Content & Presentation 21/25, GitHub Collaboration 11/25, AI Evaluation Setup 9/25, Reflection Quality 0/25. **Total: 41/100**
- **Main strengths it named:**
  - Our "programmer framing": comparing AI labels to file metadata, and the C2PA standard to a signed Git commit
  - A tight, balanced video where each person owns a section (about 47, 67 and 58 seconds) with clear handoffs
  - Strong sources, including EU documents and a real 2026 study that we reported accurately
- **What it said to improve:**
  - Fix the README (conflict markers, missing video link and sources) and use one consistent title
  - Correct some facts. Our script says anyone who posts a deepfake must label it, but people posting for personal use are outside the AI Act. It also said our YouTube and Meta information is out of date.
  - End the video on the discussion question instead of the Sources card, and use branches and pull requests for the rest of the work

### A3. Comparison: What Was Similar? What Was Different?

- **Where they agreed:**
  - Our topic is recent and relevant.
  - The README was in bad shape because of the merge-conflict markers.
  - Our biggest GitHub weakness was no Issues, branches or pull requests.
  - Both gave 0 for the reflection, because it did not exist yet.
- **Where they disagreed:**
  - **Content (12 vs 21):** ChatGPT could not watch the video, because the YouTube link was a placeholder and GitHub's preview would not load, so it did not give credit for anything it could not check. Claude found the video file in our repo, measured its length (2:57), looked at frames and made a rough transcript, so it could actually grade the video.
  - **AI Evaluation Setup (0 vs 9):** ChatGPT found no files and gave 0. Claude gave some credit for the quality of the prompt itself, even though nothing was saved yet. It also noticed that Rushi's prompt had been pasted in twice by accident.
  - **The discussion question:** ChatGPT said to keep it. Claude said it leans toward an obvious answer ("everyone shares responsibility"), because our chain slide answers it right before we ask it, and it suggested sharper questions.
  - **Facts:** ChatGPT checked our EU AI Act dates and mostly agreed with them, but it could not open our research document, so it guessed at which study we used and named a different one. Claude read our documents and found specific mistakes in our script.
- **Which was more useful:** Claude's feedback was more detailed and more useful, because it actually opened our files and the video. ChatGPT was more cautious. It refused to give points for anything it could not see, which is fair, but it left us with less to act on. We also noticed that Claude is the same AI Timothy used to help write our outline, script and slides, so in a way it was grading work it helped make. That did not stop it from finding mistakes in that work.

### A4. Do We Agree With the AI's Grade?

- **Is it fair?** Partly. Both totals (20 and 41) are low mainly because we ran the evaluations before our files were pushed, so the 0s for AI evaluation and reflection were our timing, not the AI being wrong. Based on what each AI could actually see, we think the grades were fair. The GitHub criticism was completely fair: at that point we had committed everything straight to `main`, with no Issues or pull requests.
- **What surprised us:** Claude found a real factual mistake in our script, the claim that anyone who posts a deepfake has to label it. We had checked our facts, but we missed that the law excludes personal use. It was also surprising that ChatGPT could not even repeat our full prompt back to us when we asked for it later, and it said so instead of making up the rest.
- **What the AI got wrong, missed or misunderstood:**
  - ChatGPT named a different 2026 study (a PNAS Nexus study with 1,601 people) instead of the one we used, because it could not read our research notes.
  - Claude suggested removing our student numbers from the README for privacy, but the assignment requires them.
  - Neither AI could check whether we used Issues or Discussions. Claude said GitHub blocked it, so it could not confirm either way.

### A5. What Would We Do Differently?

- **What we would change:**
  - Use branches, pull requests and Issues from day one, not at the end, and make sure each of us commits our own work. At the time of grading, Timothy had 9 of the 12 commits.
  - Make sure the video ends on the discussion question.
  - Double-check who a law actually applies to, not just what it says.
  - Push all our files before asking the AI to grade them.
- **A suggestion we think is NOT worth changing:**
  - **Removing student numbers:** the assignment asks for them in the README.
  - **Re-recording the video to fix the deepfake line:** we added a correction to the README instead. It is clearly marked, and it keeps the video within the time limit.
  - [Group to decide: do we keep our discussion question, or switch to one of Claude's sharper versions? Say which and why.]

---

## Part B: AI Research Assistance Reflection

### B1. How We Used AI During Research

- **Tools:** Claude (Anthropic) [Emily and Rushi: add any tools you used]
- **Tasks:** Timothy used Claude to turn our reference list into a talk outline, check our facts against the original sources, write a script with natural handovers so we could each record separately, build the slides, and draft a research paper with APA references. [Emily and Rushi: add your tasks]

### B2. What Worked Well

- **Most useful thing:** Before writing anything, Claude read the assignment instructions in the course GitHub repo and pointed out that the video had to be 2:30 to 3:00. We had been planning around a different limit from another class, so this saved us from going over time.
- **Another example:** The handover lines. Each speaker ends on a question and the next one answers it, so our three separate recordings sound like one conversation when edited together.
- [Emily or Rushi: add one specific example of AI helping you]

### B3. What Did Not Work Well

- **Facts it could not confirm:** Our topic header said the European Commission "updated its guidelines on December 1, 2026." Claude said it could not confirm that date and wrote the script around dates it could confirm. Later we found out the guidelines were actually released on July 20, 2026, and December 1 was only the page's last-updated date.
- **A mistake it made:** The script line that "anyone who posts a deepfake has to say it's AI" came from the AI-assisted script, and it is wrong for people posting for personal use. The same AI that helped write it (Claude) only caught the mistake later, when Rushi used it to grade our project.
- **Sounding like a student:** The first script read like a textbook in places. We had to ask whether it actually sounded like a student, and it admitted some parts did not, so it rewrote them.
- **References from memory:** For the Meta sources, Claude could not open the pages and filled in the authors and dates from memory. It told us, but it meant we had to check the references ourselves.
- [Emily or Rushi: add one example of AI giving you something wrong, outdated or unhelpful]

### B4. Overall Reflection

- **How AI changed the way we worked:** AI did a lot of the first drafts, including the outline, script, slides and README. That made our job less about writing and more about checking, editing and deciding what was true. It was fast, but it moved most of the real work into fact-checking.
- **Would we use it the same way next time?** Mostly yes, but we would check every legal or factual claim against the original source before recording, instead of after. We would also have each team member do their own part of the research with AI, so the work and the commits are spread more evenly.
- **Most important thing we learned:** AI is very good at drafting and organizing, but it can state something confidently that is only partly true. Our deepfake line is the proof: it sounded right, it made it into our video, and only a second AI check caught it. Every fact still needs a person to confirm it.
