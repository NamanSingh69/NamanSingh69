<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/room-dark.svg">
  <img src="figures/room-light.svg" width="100%" alt="A robotics lab drawn in dots, seen from inside the room: walls, a doorway, a beam and desks. The dots are LiDAR measurements.">
</picture></p>

# I build AI that has to be right.

I'm Naman Singh, an AI engineer and a computer science student at KIIT, class of 2028. I build LLM software for people who check the output, run models on hardware I set up myself, and turn LiDAR scans into 3D maps.

**[Portfolio](https://naman-singh-ai.vercel.app)** &nbsp;·&nbsp; **[Resume](https://drive.google.com/file/d/1brLXm0ZGWZtmCdCVkbxeNSSV9qZ244AK/view)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/naman-singh419)**

<sub>The picture above is measured, not generated: about a quarter of the 61,367 LiDAR points behind <a href="https://aethertwin-showcase.vercel.app">AetherTwin</a>, my digital twin of a robotics lab. Every figure on this page is drawn from real numbers.</sub>

<br>

## 1,199 of 1,301 fields, left exactly as the software read them

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/fields-dark.svg">
  <img src="figures/fields-light.svg" width="100%" alt="1,301 dots, one per checked field. 1,199 stay in the sheet in blue. The 102 a surveyor corrected have dropped out below it in orange.">
</picture></p>

**Motor-insurance survey software** · freelance, three survey firms, since April 2025

After a crash, a surveyor turns a folder of claim PDFs into a report. My software does the typing: a cloud platform, an offline desktop edition and Android apps. Gemini reads 50+ fields into structured JSON. Depreciation, GST and liability are plain, tested code, because a model should not do the money.

<sub>One dot per ID, policy or licence field, measured in production over 197 reports. The 102 orange ones were corrected by the surveyor; their positions are illustrative. Across all 62 scored fields the share left unchanged is 81.7%, so a surveyor still reviews every report. Client work, so the code is private.</sub>

<br>

## A 23.7 GB model on a 12 GB graphics card

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/blocks-dark.svg">
  <img src="figures/blocks-light.svg" width="100%" alt="237 blocks of 0.1 GB. 102 coloured blocks sit in a frame with room for 120, the graphics card. The other 135 grey blocks sit beside it, in system memory.">
</picture></p>

**Private LLM cluster** · four lab PCs, December 2026 · [how it works](https://iotlab-gpu-cloud.vercel.app)

Qwen4-35B-A3B is a mixture of experts, so the parts each token needs most stay on the GPU and the rest of the experts wait in ordinary RAM. Speculative decoding took it from 34.4 to 47.4 tokens a second. Around it: one gateway, spend caps, a durable task queue, and a cold start that goes from reboot to an answer in 153 seconds.

<sub>One block per 0.1 GB: in the frame, the 12 GB card with about 10.2 GB in use; beside it, system RAM. The split is approximate. Speeds are from a 3-prompt test of the Q4_K_M build. The four cards are not pooled.</sub>

<br>

## 3,045 pages, with every past question checked

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/pages-dark.svg">
  <img src="figures/pages-light.svg" width="100%" alt="Twelve stacks of dots, one dot per page, from 358 pages for Machine Learning down to 171 for Speech and Video.">
</picture></p>

**Exam study-guide pipeline** · Claude Code agents, Python, LaTeX · [demo](https://study-guide-pipeline.vercel.app) · [code](https://github.com/NamanSingh69/exam-study-guide-pipeline)

My first version was a single prompt, and it invented an entire past paper. In this one agents write and gates decide: 2,310 past-paper questions were checked against scans of the real papers. When I fed the transcription gate tampered question banks, it blocked 77 of 77.

<sub>One dot per page, one stack per guide, twelve guides.</sub>

<br>

## Also built

- **AetherTwin**, the lab in the picture at the top. A Raspberry Pi 5 and a LiDAR on a hand-pushed cart, a live 3D map on a GPU laptop. Built in a team of six; I designed the system and wrote the software. [Demo](https://aethertwin-showcase.vercel.app) · [code](https://github.com/NamanSingh69/aethertwin-lab)
- **AdaptIQ**, an adaptive study planner at MyRank, where I was an AI development intern. Five Gemini agents, with nine hard planning rules kept in code. [Site](https://sp.myranktech.com)
- **Gemini-Jailbreak**, a teaching demo that shows Gemini's answers with and without a known jailbreak prompt. [Code](https://github.com/NamanSingh69/Gemini-Jailbreak)
- **Auto-MOM**, which turns a recorded meeting into minutes and action items. [Code](https://github.com/NamanSingh69/Auto-MOM)
- **Deep-Research**, an async agent that researches the web and YouTube and streams a report. [Code](https://github.com/NamanSingh69/Deep-Research)

**What I work with:** Python, TypeScript, PyTorch, llama.cpp, LiteLLM, FastAPI, Flask, Node.js, React, PostgreSQL, MySQL, Redis, Docker, GCP and Linux.

**Community:** I lead the AI/ML domain of KIIT IoT Lab, a student technical society, and I'm Tech Head of Microsoft Learn Student Ambassadors KIIT, where I co-organised a live Turing test with 350+ participants.
