TITLE: Borrowed strength
SUBTITLE: The AI buildout is leaning on co-signed promises. How to read the fine print, plus a free research tool that cites every claim.

Hi friends,

This week the AI story turned into a credit story. A data center meant for Anthropic paused while its builder looked for financing, and new filings from Nvidia and Broadcom showed how much of the buildout rests on promises the chipmakers have co-signed. Meanwhile, a Microsoft AI system found hundreds of real security bugs, and reminded us to keep score on any AI that works for us.

## 3 ideas

1. **Ask whose credit is doing the work.** Nscale paused construction at its Monarch campus in West Virginia, built to serve Anthropic, until project financing closes, which it targets for early 2027. Columbia's Shivaram Rajgopal put the mechanics plainly to Fortune: "A neocloud without a strong credit rating is borrowing Nvidia's." When a company's growth depends on someone else's balance sheet, part of the strength you see is rented. [Fortune](https://fortune.com/2026/12/12/nscale-data-center-stall-nvidia-financing-ai-boom-outlook/)

2. **A big number with an "if" is a promise, not a payment.** Nvidia's new 10-Q lists up to $118 billion of guarantees, plus $32 billion of neocloud commitments that "take effect only if the neoclouds secure financing." It adds that "the substantial majority of these commitments have not yet taken effect" and "To date, we have not made any payments related to our guarantees." Broadcom said its residual-value guarantee exposure should climb from $1.5 billion to about $50 billion by the end of fiscal 2027. Read the conditions before you read the headline. [Nvidia 10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm) · [TechTimes](https://www.techtimes.com/articles/332448/20261210/broadcom-earnings-ai-hardware-guarantee-exposure-forecast-jump-15b-50b-one-year.htm)

3. **Score your AI on hit rate, not just finds.** Microsoft's Hyenas agents have found flaws now assigned 266 CVEs, 73.7% rated critical or high. But on a benchmark of known bugs, it caught 60.7% of them while only 22.9% of its reports matched one, at about $4,718 per run. (Some "misses" may be real bugs nobody knew about yet.) An AI that finds a lot also flags a lot, so build in a check before you act on its output. [Help Net Security](https://www.helpnetsecurity.com/2026/12/08/microsoft-ai-finds-windows-vulnerabilities/) · [Paper](https://arxiv.org/abs/2612.04546v1)

## 1 tool: Bretton Workbench

On Dec 10, Bretton opened Workbench, the research workspace its bank and fintech customers use, to anyone for free (team plans on request). Ask a question about a company, market or industry; it searches, reads the sources and writes an answer with every claim cited. You can upload your own documents, too. An investor might upload a 10-Q, ask it to list every guarantee, commitment and condition, then click each citation to check the page. [Bretton](https://www.bretton.com/blog/workbench-is-now-publicly-available) · [Workbench](https://workbench.bretton.com)

## 1 prompt to try

> Act as a careful credit analyst teaching a curious investor. Here is a filing, earnings-call excerpt or article: [paste]. 1) List every guarantee, commitment, backstop or "if" condition, quoting the exact sentence. 2) For each, who is relying on whose balance sheet? 3) What would have to happen for it to cost real cash, and what does the text say about how likely that is? 4) What should I watch for in the next filing? Cite the passage for every claim, flag anything you're unsure of, and don't recommend buying or selling any security.

## 1 experiment: the fine-print hunt and the hit-rate log

Pick one company you follow (your employer counts). Open its latest quarterly filing and search for "guarantee," "commitment" and "contingent." Run the prompt above on what you find, then check every claim the AI makes against the source. Keep score: right, wrong or unclear. Share your hit rate and the most surprising "if" in #weekly-experiment on our Discord.

## 1 discussion question

What's one part of your portfolio, career or household plan that quietly rests on someone else's balance sheet, and what would you do if that support were pulled?

*For education only, not investment advice.*
