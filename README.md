<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/room-dark.svg">
  <img src="figures/room-light.svg" width="100%" alt="A robotics lab drawn in dots, seen from inside the room: walls, a doorway, a beam and desks. The dots are LiDAR measurements.">
</picture></p>

# I build AI that has to be right.

I'm Naman Singh, an AI engineer and a computer science student at KIIT, class of 2028. I build LLM software for people who check the output, run models on hardware I set up myself, and turn LiDAR scans into 3D maps.

**[Portfolio](https://naman-singh-ai.vercel.app)** &nbsp;·&nbsp; **[Resume](https://drive.google.com/file/d/1brLXm0ZGWZtmCdCVkbxeNSSV9qZ244AK/view)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/naman-singh419)**

The picture is measured, not generated: about a quarter of the 61,367 LiDAR points behind [AetherTwin](https://aethertwin-showcase.vercel.app), my digital twin of a robotics lab. The other figures are drawn from real counts too.

<br>

## 1,199 of 1,301 fields, left exactly as the software read them

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/fields-dark.svg">
  <img src="figures/fields-light.svg" width="100%" alt="1,301 dots, one per checked field. 1,199 stay in the sheet in blue. The 102 a surveyor corrected have dropped out below it in orange.">
</picture></p>

**Motor-insurance survey software** · freelance, three clients, since April 2025

One dot per ID, policy or licence field, over 197 production reports. Surveyors corrected the 102 orange ones; where those sit in the sheet is illustrative.

After a crash, a surveyor turns a folder of claim PDFs into a report. My software does the typing, as a cloud platform, an offline desktop edition and Android apps. **Gemini reads; tested code does the money**, so depreciation, GST and liability never come from a model. Two firms use it now; both were referred by my first client, who had bought an earlier version.

Across all 62 scored fields, 81.7% are left unchanged, so a surveyor still reviews every report. The code is private client work.

<br>

## A 23.7 GB model on a 12 GB graphics card

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/blocks-dark.svg">
  <img src="figures/blocks-light.svg" width="100%" alt="237 blocks of 0.1 GB. 102 coloured blocks sit in a frame with room for 120, the graphics card. The other 135 grey blocks sit beside it, in system memory.">
</picture></p>

**Private LLM cluster** · four lab PCs, December 2026 · [how it works](https://iotlab-gpu-cloud.vercel.app)

One block per 0.1 GB. The frame is the graphics card, the grey blocks are ordinary RAM, and the split is approximate.

Qwen4-35B-A3B is a mixture of experts, so most of its experts can wait in RAM while the card does the rest. **In a 40-task coding test it went from 33 to 71 tokens a second in ten days**, with 39 tasks solved both times: a smaller 20.5 GB build of the same model, speculative decoding, and [a public llama.cpp version](https://github.com/sudoingX/llama.cpp) that caches experts on the card. The two runs were on two PCs with the same card. After a reboot it answers again in 153 seconds, with nobody logged in.

The four cards are not pooled. One gateway, spend caps and a durable task queue sit in front of them.

<br>

## 3,045 pages, with every past question checked

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/pages-dark.svg">
  <img src="figures/pages-light.svg" width="100%" alt="Twelve stacks of dots, one dot per page, from 358 pages for Machine Learning down to 171 for Speech and Video.">
</picture></p>

**Exam study-guide pipeline** · Claude Code agents, Python, LaTeX · [demo](https://study-guide-pipeline.vercel.app) · [code](https://github.com/NamanSingh69/exam-study-guide-pipeline)

One dot per page, one stack per guide, twelve guides, used by more than 3,000 students.

My first version was a single prompt, and it invented an entire past paper. Now **agents write and gates decide**: 2,310 past-paper questions were checked against scans of the real papers. I also fed the transcription gate tampered question banks, and it blocked 77 of 77. That is the stricter gate of December; 2,139 of the 2,310 pass it without a note.

<br>

## Merged into other people's projects

Twenty-four pull requests in fifteen projects, December 2026 and January 2027.

- **[Ruby on Rails](https://github.com/rails/rails)**: `merge`, `rewhere` and `unscope` now also find a negated condition such as an excluded range, so queries no longer lose rows ([#61154](https://github.com/rails/rails/pull/61154)); a block given to `where.associated` or `where.missing` now filters the right records when the association points to the model's own table ([#61305](https://github.com/rails/rails/pull/61305)).
- **[Apache Groovy](https://github.com/apache/groovy)**: `<=>` between two numbers of different types no longer crashes in statically compiled code ([#3492](https://github.com/apache/groovy/pull/3492)).
- **[Apache HttpClient](https://github.com/apache/httpcomponents-client)**: refreshing a stale page in the background no longer leaks its connection in the asynchronous cache ([#3365](https://github.com/apache/httpcomponents-client/pull/3365)), and one refresh that fails at once no longer stops the later ones ([#3374](https://github.com/apache/httpcomponents-client/pull/3374)); cached answers no longer arrive without their content after a `HEAD` request ([#3372](https://github.com/apache/httpcomponents-client/pull/3372)) or for a `QUERY` request ([#3373](https://github.com/apache/httpcomponents-client/pull/3373)).
- **[Unstructured](https://github.com/Unstructured-IO/unstructured)**: numbers in HTML table cells stay whole ([#5024](https://github.com/Unstructured-IO/unstructured/pull/5024)), and elements of an Excel sheet no longer link to a title on another sheet ([#5054](https://github.com/Unstructured-IO/unstructured/pull/5054)).
- **[RF-DETR](https://github.com/roboflow/rf-detr)** by Roboflow: right class names after training on COCO-format data ([#1958](https://github.com/roboflow/rf-detr/pull/1958)), in release 1.14.1.
- **[Trackers](https://github.com/roboflow/trackers)** by Roboflow: SORT and ByteTrack no longer return boxes turned inside out ([#701](https://github.com/roboflow/trackers/pull/701)).
- **[docTR](https://github.com/mindee/doctr)**: text lines of skewed scans no longer come out split and mixed ([#2296](https://github.com/mindee/doctr/pull/2296)).
- **[Apache Commons Statistics](https://github.com/apache/commons-statistics)**: quantiles and samples of a truncated normal distribution far from its mean are no longer wrong or infinite ([#157](https://github.com/apache/commons-statistics/pull/157)); the probability of a Pascal distribution no longer overflows for several hundred successes ([#158](https://github.com/apache/commons-statistics/pull/158)).
- **[statsmodels](https://github.com/statsmodels/statsmodels)**: repeated-measures ANOVA no longer leaves out a factor without a warning ([#12607](https://github.com/statsmodels/statsmodels/pull/12607)); the bootstrap of a mediation analysis keeps each row of data together ([#12609](https://github.com/statsmodels/statsmodels/pull/12609)); influence measures of a hurdle model belong to the right observation again ([#12608](https://github.com/statsmodels/statsmodels/pull/12608)).
- **[RunAnywhere](https://github.com/RunanywhereAI/runanywhere-sdks)**: its C++ chat server for local LLMs no longer refuses a request over an empty optional field ([#1521](https://github.com/RunanywhereAI/runanywhere-sdks/pull/1521)), and a rejected output schema reaches streaming callers with its error message ([#1642](https://github.com/RunanywhereAI/runanywhere-sdks/pull/1642)).
- **[Semantic Router](https://github.com/aurelio-labs/semantic-router)**: in a chain of routers, the next one is now asked when the first is not sure enough after calibration ([#931](https://github.com/aurelio-labs/semantic-router/pull/931)).
- **[Apache Paimon](https://github.com/apache/paimon)**: reading a primary key table with a filter and a limit no longer misses matching rows ([#12367](https://github.com/apache/paimon/pull/12367)).
- **[Apache POI](https://github.com/apache/poi)**: fractions of a second and long elapsed times from Excel files are no longer shown wrong ([#1806](https://github.com/apache/poi/pull/1806)). Not counted above: a maintainer took my commit for `SUMPRODUCT`, `MATCH`, `SMALL` and `LARGE` into another pull request and merged it with me as co-author ([#1815](https://github.com/apache/poi/pull/1815)).
- **[pyjanitor](https://github.com/pyjanitor-devs/pyjanitor)**: `clean_names` no longer crashes on the values of a categorical column ([#1930](https://github.com/pyjanitor-devs/pyjanitor/pull/1930)).
- **[Mesa](https://github.com/mesa/mesa)**: an error message that now says what to do ([#5258](https://github.com/mesa/mesa/pull/5258)).

<br>

## Also built

- **AetherTwin**, the lab in the picture at the top. A Raspberry Pi 5 and a LiDAR on a hand-pushed cart, a live 3D map on a GPU laptop. A six-person robotics project; I designed and built it end to end. [Demo](https://aethertwin-showcase.vercel.app) · [code](https://github.com/NamanSingh69/aethertwin-lab)
- **AdaptIQ**, an adaptive study planner at MyRank, where I was an AI development intern. Five Gemini agents, with nine hard planning rules kept in code. [Site](https://sp.myranktech.com)
- **Gemini-Jailbreak**, a teaching demo that shows Gemini's answers with and without a known jailbreak prompt. [Code](https://github.com/NamanSingh69/Gemini-Jailbreak)
- **Auto-MOM**, which turns a recorded meeting into minutes and action items. [Code](https://github.com/NamanSingh69/Auto-MOM)
- **Deep-Research**, an async agent that researches the web and YouTube and streams a report. [Code](https://github.com/NamanSingh69/Deep-Research)

## Tools and community

- **Models:** Python, PyTorch, llama.cpp, LiteLLM
- **Apps:** TypeScript, React, Node.js, FastAPI, Flask
- **Data and servers:** PostgreSQL, MySQL, Redis, Docker, GCP, Linux

I lead the AI/ML domain of KIIT IoT Lab, a student technical society, and I'm Tech Head of Microsoft Learn Student Ambassadors KIIT, where I co-organised a live Turing test with 350+ participants.
