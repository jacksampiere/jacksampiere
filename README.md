### Hey, I'm Jack 👋

I'm an ML researcher interested in building models that leverage multimodal data to make sense of biological systems. More generally, I’m curious about how AI systems can help scientists ask new questions, and I like building things to understand how they work. This is where I share side projects.

Outside of work, I’m usually happiest on a bike or in the ocean. 🚴 🌊

---

### Selected repositories

- **[autolab](https://github.com/jacksampiere/autolab)**: an exploration of autonomous scientific discovery. Public archives hold decades of observations, collected to answer only a fraction of the questions they might be able to. Can AI agents find the patterns we've overlooked and come up with new hypotheses?

- **[agents-sandbox](https://github.com/jacksampiere/agents-sandbox)**: small agentic engineering projects.
  - **eeg-embedding-explorer**: Streamlit dashboard for poking at embeddings from pretrained EEG foundation models (CBraMod, LaBraM, BENDR) on Sleep-EDF.
  - **eeg-research-agent**: sandboxed LLM agents run their own EEG experiments on Sleep-EDF to find a masked drug signature under electrode shifts—and test whether LaBraM/CBraMod embeddings actually help them beat spectral features on unseen subjects.
  - **ml-experiment-explorer**: reads a folder of ML runs, pulls out config diffs and convergence/overfitting signals, and has an LLM write up what to try next.
  - **[phd-scout](https://github.com/jacksampiere/phd-scout)**: scheduled agent that scrapes academic job boards, scores new listings against my interests with an LLM, and emails me a daily digest.
  - **simple-tool-use**: the Anthropic tool-use loop written from scratch, to see how the pieces fit together.

- **[BioLENS](https://github.com/jacksampiere/biolens)**: a theoretical paper with a small reference implementation. If outcomes are ordered (healthy → mild → severe), a useful model's embeddings arguably should be too. BioLENS fits a smooth path through embedding space to check that, and sketches a pretraining loss that encourages it. Examples use EEG; experiments run on synthetic data.

- **[protein-embeddings](https://github.com/jacksampiere/protein-embeddings)**: few-shot fitness prediction on ProteinGym with ESM-2 features. Pits Ridge, LightGBM, and TabDPT against each other as labeled data shrinks. Short version: ~128 variants gets you most of the way.

---

<sub>[Google Scholar](scholar.google.com/citations?user=gtUX3uEAAAAJ) · [LinkedIn](https://www.linkedin.com/in/jack-sampiere/)</sub>
