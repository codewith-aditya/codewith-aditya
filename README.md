<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-hero-night.svg">
    <img src="./profile-hero.svg" width="100%" alt="Aditya Wakharkar. A radio telescope above a river valley.">
  </picture>
</p>

<h2>
  <a href="https://tantra-ai-labs.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/tantra-night.svg">
      <img src="./assets/tantra.svg" width="34" height="34" alt="">
    </picture>
    <strong>Tantra AI Labs</strong>
  </a>
</h2>

I’m **Aditya Wakharkar**, founder of the lab and creator of [Tavilyd](https://github.com/codewith-aditya/Tavilyd). I used to operate industrial waterjet robots. Now I build open-source search engines and train language models.

[Portfolio](https://codewith-aditya.pages.dev/) · [Lab notes](https://tantra-ai-labs.com/blog/) · [Hugging Face](https://huggingface.co/adityawakharkar) · [Email](mailto:adityawakharkar99@gmail.com)

## <img src="./assets/tavilyd.svg" width="26" alt=""> [Tavilyd](https://github.com/codewith-aditya/Tavilyd) &nbsp; <a href="https://github.com/codewith-aditya/Tavilyd"><img alt="Tavilyd stars" src="https://img.shields.io/github/stars/codewith-aditya/Tavilyd?style=flat&amp;labelColor=302A29&amp;color=B84929&amp;label=Stars"></a> <a href="https://github.com/codewith-aditya/Tavilyd/forks"><img alt="Tavilyd forks" src="https://img.shields.io/github/forks/codewith-aditya/Tavilyd?style=flat&amp;labelColor=302A29&amp;color=246862&amp;label=Forks"></a>

I built Tavilyd to give AI agents **web search they can replay**. It’s a self-hosted, Tavily-compatible API in Go. Point the Tavily SDK at your own server or use MCP to search, extract pages, crawl sites and run research jobs.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/search-night.svg">
    <img src="./assets/search.svg" width="100%" alt="Tavilyd discovers sources through SearXNG, extracts content, reranks results and captures a snapshot.">
  </picture>
</p>

**What happens when the web changes between two test runs?** The [snapshot test](https://github.com/codewith-aditya/Tavilyd/blob/be517c403745e10be3d14e0ea0950ea1b3a30017/internal/api/snapshot_test.go#L12-L65) searches for `go pipelines`, shuts down the SearXNG test server and asks the same question again. Tavilyd replays the saved snapshot. If there’s no capture for that date, it returns `404`.

[Docs & quick start](https://codewith-aditya.github.io/Tavilyd/) · [Releases](https://github.com/codewith-aditya/Tavilyd/releases) · **[Codestuff’s Repo of the Day](https://codestuff.io/repo-of-the-day/1451)** · December 31, 2026

## <img src="./assets/projects.svg" width="28" alt=""> More open source

- **[MetaSearchEngine](https://github.com/codewith-aditya/MetaSearchEngine)** searches multiple engines with one Go binary and one YAML file.
- **[Knowledge Distillation](https://github.com/codewith-aditya/knowledge-distillation)** generates, grades and saves reasoning examples for model training.
- **[Astra Moderation](https://github.com/codewith-aditya/astra-moderation)** checks images and video against each tenant’s rules using a vision model.
- **[AstraGPT](https://github.com/codewith-aditya/AstraGPT-7B)** pairs a PyTorch transformer with a custom BPE tokenizer. [7B model](https://huggingface.co/tantra-ai-labs/AstraGPT-7B) · [1B preset](https://github.com/codewith-aditya/AstraGPT-7B/blob/0b2430cc42b6ffa7a24731fb1b12b8dd0e45431b/AstraGPT-7B-scratch/model/config.py#L116-L123)

## <img src="./assets/notes.svg" width="28" alt=""> Research notes

**Do both rankers pick the same pages?** Tavilyd falls back to BM25 when the GPU cross-encoder is unavailable. [This test](https://github.com/codewith-aditya/Tavilyd/blob/be517c403745e10be3d14e0ea0950ea1b3a30017/internal/api/ranking_visibility_test.go#L252-L324) compares both rankings on the same set of pages.

**What changes at 1B?** The [AstraGPT-1B configuration](https://github.com/codewith-aditya/AstraGPT-7B/blob/0b2430cc42b6ffa7a24731fb1b12b8dd0e45431b/AstraGPT-7B-scratch/model/config.py#L116-L123) uses 22 layers, 16 attention heads and 8 key/value heads. The [architecture notes](https://github.com/codewith-aditya/AstraGPT-7B/blob/0b2430cc42b6ffa7a24731fb1b12b8dd0e45431b/AstraGPT-7B-scratch/ARCHITECTURE.md) explain how groups of query heads share keys and values.

**What fits on two RTX 4090s?** I documented [AstraGPT-7B’s architecture and limitations](https://tantra-ai-labs.com/research/astragpt-7b/) and wrote up the [LoRA settings, batch sizes and tradeoffs](https://tantra-ai-labs.com/blog/training-astragpt-7b-recipe/).

**Which training examples are worth keeping?** In [Knowledge Distillation](https://github.com/codewith-aditya/knowledge-distillation), one model writes questions and grades another model’s answers. I keep [the reasoning traces](https://tantra-ai-labs.com/blog/reasoning-trace-is-the-dataset/) alongside the scores.

**Where do streaming responses stall?** I wrote about [how the Astra Gateway routes inference requests](https://tantra-ai-labs.com/blog/one-endpoint-many-models/), from connection pooling to provider failover.

## <img src="./assets/bench.svg" width="28" alt=""> Workbench

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/code-night.svg">
    <img width="394" src="./assets/code.svg" alt="Backend — Go, Python, Node.js. Frontend — TypeScript, React, Next.js, HTML, CSS. Models — PyTorch, TensorFlow, Hugging Face, Transformers.">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/systems-night.svg">
    <img width="394" src="./assets/systems.svg" alt="Deployment — Docker, Linux, Git, GitHub Actions, vLLM, SGLang. Infrastructure — Redis, PostgreSQL, Nginx, Cloudflare, Vercel, Netlify. Hardware — C++, Arduino, ESP32, Electronics Hobby Kits.">
  </picture>
</p>

I put my electronics and robotics background to work on **Atlas AgriSense**, a smart irrigation prototype that protects the pump. It won first prize at a taluka-level science exhibition.

## <img src="./assets/activity.svg" width="28" alt=""> GitHub activity

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=codewith-aditya&amp;bg_color=131F2C&amp;color=E5DFD2&amp;line=FF996F&amp;point=85DAD1&amp;area_color=FF996F&amp;area=true&amp;hide_border=true&amp;hide_title=true&amp;radius=10">
    <img width="100%" src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=codewith-aditya&amp;bg_color=FCF5E9&amp;color=574339&amp;line=B84929&amp;point=246862&amp;area_color=E88354&amp;area=true&amp;hide_border=true&amp;hide_title=true&amp;radius=10" alt="GitHub contributions by day over the last 31 days">
  </picture>
</p>

Last 31 days · [Contribution history](https://github.com/codewith-aditya?tab=overview) · [Repositories](https://github.com/codewith-aditya?tab=repositories) · [Achievements](https://github.com/codewith-aditya?tab=achievements)

## Contact

<p>
  <a href="https://www.instagram.com/codeby_aditya"><img src="./instagram.png" width="32" height="32" alt="Instagram"></a>&nbsp;&nbsp;
  <a href="https://huggingface.co/adityawakharkar"><img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" width="32" height="32" alt="Hugging Face"></a>&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/aditya-wakharkar-29ab10321/"><img src="./linkedin.png" width="32" height="32" alt="LinkedIn"></a>&nbsp;&nbsp;
  <a href="https://x.com/Drskelton12"><img src="./twitter.png" width="32" height="32" alt="Twitter / X"></a>&nbsp;&nbsp;
  <a href="https://github.com/codewith-aditya"><img src="./github.png" width="32" height="32" alt="GitHub"></a>&nbsp;&nbsp;
  <a href="mailto:adityawakharkar99@gmail.com"><img src="./gmail.png" width="32" height="32" alt="Email Aditya Wakharkar"></a>
</p>

Have a search query that gives your agent trouble? [Send me a reproducible example](mailto:adityawakharkar99@gmail.com) or [open a Tavilyd issue](https://github.com/codewith-aditya/Tavilyd/issues).
