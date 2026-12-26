<a href="https://arsalan-mustafa-malik.vercel.app/"><img src="./arsalan.png" width="100%" alt="Arsalan Mustafa Malik, Agentic AI Developer. Python, LangGraph and computer vision. View my portfolio."></a>

<p align="center">
  <a href="https://arsalan-mustafa-malik.vercel.app/"><img src="./portfolio.svg" height="40" alt="View portfolio"></a>&nbsp;&nbsp;
  <a href="https://arsalan-mustafa-malik.vercel.app/contact.html"><img src="./contact.svg" height="40" alt="Get in touch"></a>
</p>

I’m **Arsalan**, an MCA graduate from Integral University in Lucknow. I’m open to **Python and AI developer roles**.

<img src="./stack.svg" width="100%" alt="I build Python tools for incident response and crop health. My tools include Python, LangGraph, FastAPI, TensorFlow, OpenCV and Flask.">

**When should an AI system ask for help?** See how I handled it in [ResolveX AI](#resolvex-ai) and [Smart Crop Health](#smart-crop-health).

## ResolveX AI

When a simulated API slows down, LangGraph agents retrieve similar incidents from ChromaDB and propose a fix. Automatic resolution requires low severity, a low-risk fix and at least **80%** confidence. A reviewer decides whether to approve a riskier change.

<a href="https://arsalan-mustafa-malik.vercel.app/resolvex.html"><img src="./incident-flow.png" width="100%" alt="Example incident. API latency spikes, the planner suggests rolling back a release, and the medium-risk plan goes to a human reviewer."></a>

[**50 offline tests passed**](https://github.com/malik123arsalan/resolvex-ai/actions/runs/51502223994), including checks for human approval, duplicate requests and recovery after interruptions.

**[Source code](https://github.com/malik123arsalan/resolvex-ai)** · [Case study](https://arsalan-mustafa-malik.vercel.app/resolvex.html) &nbsp; · &nbsp; `LangGraph` `FastAPI` `ChromaDB` `Streamlit`

<details>
<summary><strong>See a rollback awaiting approval</strong></summary>

The dashboard illustration below shows a proposed rollback waiting for a decision. The workflow evaluates the risk of the fix separately from the severity of the incident. It records the decision without running infrastructure commands.

![ResolveX AI dashboard illustration with a response time spike and a pending rollback](https://raw.githubusercontent.com/malik123arsalan/arsalan-mustafa-malik/b11f47a928e8fa8c71bbb010fbce9b9081ac4ac4/resolvex-dashboard.svg)

[Explore the LangGraph workflow](https://github.com/malik123arsalan/arsalan-mustafa-malik/blob/b11f47a928e8fa8c71bbb010fbce9b9081ac4ac4/resolvex-graph.png)

</details>

## Smart Crop Health

For my MCA project, I trained MobileNetV2 to distinguish healthy potato leaves from two diseases, early blight and late blight. When model confidence falls below **85%**, the app asks for a clearer photo before suggesting care.

<a href="https://arsalan-mustafa-malik.vercel.app/crop-health.html"><img src="./leaf-flow.png" width="100%" alt="A potato leaf photo with model confidence below 85 percent prompts the user to take another photo."></a>

**[Source code](https://github.com/malik123arsalan/Smart-Crop-Health-and-Disease-Recommendation)** · [Case study](https://arsalan-mustafa-malik.vercel.app/crop-health.html) &nbsp; · &nbsp; `TensorFlow` `MobileNetV2` `OpenCV` `Flask`

<details>
<summary><strong>See a sample prediction</strong></summary>

OpenCV checks the image for green pixels. The app resizes the accepted image to 224 × 224 pixels and passes it to MobileNetV2. The confidence score describes a single prediction.

![Smart Crop Health result screen showing a potato leaf classified as late blight](https://raw.githubusercontent.com/malik123arsalan/arsalan-mustafa-malik/b11f47a928e8fa8c71bbb010fbce9b9081ac4ac4/late-blight.png)

[Compare with a healthy leaf](https://github.com/malik123arsalan/arsalan-mustafa-malik/blob/b11f47a928e8fa8c71bbb010fbce9b9081ac4ac4/healthy.png)

</details>

## GitHub activity

[![Public repository count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fmalik123arsalan&query=%24.public_repos&label=Public%20repos&color=3059b9&labelColor=263954)](https://github.com/malik123arsalan?tab=repositories) [![ResolveX offline checks](https://github.com/malik123arsalan/resolvex-ai/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/malik123arsalan/resolvex-ai/actions/workflows/tests.yml) [![Latest commit in ResolveX](https://img.shields.io/github/last-commit/malik123arsalan/resolvex-ai?label=ResolveX%20last%20commit&color=3059b9&labelColor=263954)](https://github.com/malik123arsalan/resolvex-ai/commits/main/)

<a href="https://github.com/malik123arsalan#js-contribution-activity-description"><img src="./activity.svg" width="100%" alt="Source bytes across three pinned projects on December 25, 2026. Python 41.3%, HTML 38.5%, CSS 12.9%, JavaScript 5.4%, SQL 1.9%. Public contributions from July 1 through December 24, 2026, by month: 38, 6, 13, 2, 4 and 5. Open the live contribution graph."></a>

<sub>Snapshot from December 25, 2026 · 46 source files across the three pinned projects · [Live contribution graph](https://github.com/malik123arsalan#js-contribution-activity-description)</sub>

## Get in touch

I’m interested in how AI agents use tools, retrieve evidence and decide when to ask for human review. [Contact me through my portfolio](https://arsalan-mustafa-malik.vercel.app/contact.html) or explore the [portfolio source](https://github.com/malik123arsalan/arsalan-mustafa-malik).

<!-- Technology marks from Simple Icons, https://simpleicons.org/ -->
