<a href="https://arsalan-mustafa-malik.vercel.app/"><img src="./arsalan.png" width="100%" alt="Arsalan Mustafa Malik — Agentic AI Developer. Python, LangGraph and computer vision. Open my portfolio."></a>

<p align="center">
  <strong><a href="https://arsalan-mustafa-malik.vercel.app/">View my live portfolio ↗</a></strong>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/arsalan-mustafa-malik/">LinkedIn</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/malik123arsalan/arsalan-mustafa-malik">Portfolio source</a>
</p>

I’m **Arsalan**, an MCA graduate from Integral University, Lucknow. I build AI applications in Python.

**When should an AI system pause and ask for help?** Here’s how I handled that decision in two projects.

## ResolveX AI

When a simulated API slows down, my LangGraph agents look up similar incidents and propose a fix. A rollback can disrupt other services, so the workflow pauses for human approval.

<a href="https://arsalan-mustafa-malik.vercel.app/resolvex.html"><img src="./incident-flow.png" width="100%" alt="Example incident. API latency spikes, the planner suggests rolling back a release, and the medium-risk plan goes to a human reviewer."></a>

**[Source code](https://github.com/malik123arsalan/resolvex-ai)** · [Case study](https://arsalan-mustafa-malik.vercel.app/resolvex.html) &nbsp; · &nbsp; `LangGraph` `FastAPI` `ChromaDB` `Streamlit`

<details>
<summary><strong>See a rollback awaiting approval</strong></summary>

The dashboard illustration below shows a proposed rollback waiting for a decision. The workflow evaluates the risk of the fix separately from the severity of the incident. It records the decision without running infrastructure commands.

![ResolveX AI dashboard illustration with a response time spike and a pending rollback](https://raw.githubusercontent.com/malik123arsalan/arsalan-mustafa-malik/b11f47a928e8fa8c71bbb010fbce9b9081ac4ac4/resolvex-dashboard.svg)

[Explore the LangGraph workflow](https://github.com/malik123arsalan/arsalan-mustafa-malik/blob/b11f47a928e8fa8c71bbb010fbce9b9081ac4ac4/resolvex-graph.png)

</details>

## Smart Crop Health

For my MCA project, I trained a model to distinguish healthy potato leaves from early and late blight. If confidence falls below 85%, the app asks for a clearer photo before offering care guidance.

<a href="https://arsalan-mustafa-malik.vercel.app/crop-health.html"><img src="./leaf-flow.png" width="100%" alt="A potato leaf photo with model confidence below 85 percent prompts the user to take another photo."></a>

**[Source code](https://github.com/malik123arsalan/Smart-Crop-Health-and-Disease-Recommendation)** · [Case study](https://arsalan-mustafa-malik.vercel.app/crop-health.html) &nbsp; · &nbsp; `TensorFlow` `MobileNetV2` `OpenCV` `Flask`

<details>
<summary><strong>See a sample prediction</strong></summary>

OpenCV checks the image for green pixels. The app resizes the accepted image to 224 × 224 pixels and passes it to MobileNetV2. The score on this screen applies to one prediction. Overall accuracy requires evaluation on a separate test set.

![Smart Crop Health result screen showing a potato leaf classified as late blight](https://raw.githubusercontent.com/malik123arsalan/arsalan-mustafa-malik/b11f47a928e8fa8c71bbb010fbce9b9081ac4ac4/late-blight.png)

[Compare with a healthy leaf](https://github.com/malik123arsalan/arsalan-mustafa-malik/blob/b11f47a928e8fa8c71bbb010fbce9b9081ac4ac4/healthy.png)

</details>

---

I’m currently exploring how agents share context, call tools and retrieve relevant evidence using RAG.
