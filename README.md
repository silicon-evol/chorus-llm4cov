# CHORUS llm4cov Client

This pinned llm4cov snapshot supplies data/context parsing, EDA transports and
evaluation for [CHORUS](https://github.com/silicon-evol/CHORUS).
Use the root repository's installation and evaluation guides. The client is
installed by the CHORUS runtime image; do not independently resync its packages
or follow the old vendored-directory installation recipe.

Commercial EDA tool invocation and licensed server-side implementation are
not distributed. Implement the
[external EDA contract](https://github.com/silicon-evol/CHORUS/blob/main/docs/eda_adapter.md)
for your site.

## Attribution

Derived from LLM4Cov: Execution-Aware Agentic Learning for High-coverage
Testbench Generation, by Hejia Zhang, Zhongming Yu, Chia-Tung Ho, Haoxing Ren,
Brucek Khailany and Jishen Zhao (2026).
The original MIT license is retained. Original framework and paper details:
[arXiv:2602.16953](https://arxiv.org/abs/2602.16953).
