# AI TrainBook

**A practical, open book on building, deploying, and running AI systems in production.**

AI TrainBook covers the parts of AI engineering that tutorials usually skip: what actually goes wrong when models, inference infrastructure, agents, and real users meet in production, and how to design systems that stay correct anyway. It is written for engineers in every AI role, from people building their first agent to people running large AI platforms.

📖 **Read it as a website:** https://mehedihasan-ds.github.io/AITrainBook/

## Topics

| Topic | What it covers |
| --- | --- |
| [Provider API Concerns](docs/ProviderAPIConcerns/README.md) | 42 ways in which an LLM API differs from an ordinary software dependency, and ten chapters of mitigations: evaluation, prompt caching, latency, reliable execution, context, tools, resilience, orchestration, cost, and security |
| [My Used Agent Skills](docs/MyUsedAgentSkills/README.md) | The agent skills I use in daily work with AI automation tools, and how I use them without handing over my judgment |

New topics are added as the book grows.

## Join in

This book is open to everyone, and it gets better with every reader who questions it.

- **Comment on a chapter:** use the comment box at the bottom of any page on the website, or start a thread in [Discussions](https://github.com/MehediHasan-ds/AITrainBook/discussions).
- **Report an error or suggest a topic:** open an [issue](https://github.com/MehediHasan-ds/AITrainBook/issues/new/choose).
- **Collaborate:** propose a change with a pull request, or open a collaboration request issue to discuss a larger contribution, such as a new chapter.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing and follow the [Code of Conduct](CODE_OF_CONDUCT.md) in all discussions.

## Repository layout

```text
docs/
  <Topic>/
    README.md        index of the topic
    00-<Name>.md     the overview chapter
    01-<Name>.md     deeper chapters, in reading order
    ...
overrides/           website theme customizations (comments)
mkdocs.yml           website configuration
```

To preview the website locally:

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open http://127.0.0.1:8000.

## License

- **Text** is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt it, including commercially, as long as you give appropriate credit.
- **Code examples** are licensed under the [MIT License](LICENSE-CODE), so you can use them freely in your own projects.
