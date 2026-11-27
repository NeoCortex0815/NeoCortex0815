### Dave Uhlemann (NeoCortex) · independent researcher

> *We study reasoning loops, committing and edits to the weights, so that trust and truth count from within, and the model can reveal its honest strength.*

**Knowing Is Not Committing** – an independent replication and extension of MIT CSAIL's *Sparks of Weight-Space Programming* on Qwen3.5-0.8B, with pre-registered tests. Version 0.6 (27 Nov 2026), not peer-reviewed.

- A small reasoning model often finds the correct answer in its thinking and does not deliver it.
- The pre-trained base closes its thinking at its own correct "the answer is …"; the post-trained model recognises such signs but rarely acts on them. Copying all MLP blocks of the base back in, **without training** (R-MLP), restores that (26 of 36 runs on new problems, pre-registered).
- With a deadline and an honest **"I don't know"** guided by the model's own readiness to close, our council gives clearly fewer wrong answers on 100 untouched problems (41 → 24) and keeps its correct ones (59 → 59).

📄 [Report (PDF)](…) · [project page](…) · DOI … · [code, data, pre-registration log](…)

🤗 Models: [R-MLP](…) · [WT-A](…)

🆔 ORCID [0009-0000-6926-7000](…)

Every reading is fixed in a dated log before the run, and refuted readings are reported next to the confirmed ones. The work is done with AI assistance, disclosed in the report. Questions and corrections are welcome as [issues](https://github.com/NeoCortex0815/knowing-is-not-committing/issues).
