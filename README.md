# Justin Sortland

I'm a software engineer with a BS/MS in computer science from Northwestern University. I build tools for people who spend a lot of time checking documents and correcting records.

## [Counterparty](https://github.com/justinsortland/counterparty)

I built Counterparty to help homeowners and contractors catch problems before submitting a residential permit application. It flags missing documents and lets you compare revisions to see which issues you've resolved.

One question I wanted to answer was **how often does the reviewer change its mind when nothing in the application changes?** I built an evaluation harness that runs each of 12 hand-authored cases five times and measures both consistency and agreement with my reference verdicts. Across prompt revisions, verdict accuracy on that internal benchmark rose from 56.7% to 76.7%.

[Watch the walkthrough](https://www.youtube.com/watch?v=hC9Pf9LV-sg) · [Read the experiments](https://github.com/justinsortland/counterparty/blob/main/evals/EXPERIMENTS.md) · [Explore the code](https://github.com/justinsortland/counterparty)

## Other work

- **[vLLM](https://github.com/vllm-project/vllm/pull/60958)** · I proposed a change to support variable-sized all-gather operations on CPUs in distributed workloads.
- **[SPACtivity](https://github.com/justinsortland/spactivity)** · A Flutter prototype for Northwestern students to find gym equipment and see when facilities tend to be busy.
- **Northern Trust** · I built two tools for eight operations analysts who corrected Snowflake records by hand. After watching them work, I added bulk editing, cutting a typical session from about 10 minutes to 2.
