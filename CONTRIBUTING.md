# Contributing to AI TrainBook

Thank you for helping improve this book. Every contribution, from a one-word fix to a new chapter, makes it more useful for the next reader.

By taking part, you agree to follow the [Code of Conduct](https://github.com/MehediHasan-ds/AITrainBook/blob/main/CODE_OF_CONDUCT.md).

## Ways to contribute

| You want to… | Do this |
| --- | --- |
| Ask a question or discuss a chapter | Use the comment box at the bottom of the page, or start a thread in [Discussions](https://github.com/MehediHasan-ds/AITrainBook/discussions) |
| Report a technical error, outdated fact, or broken link | Open an [issue](https://github.com/MehediHasan-ds/AITrainBook/issues/new/choose) with the *Correction* form |
| Suggest a new topic or chapter | Open an issue with the *Topic suggestion* form |
| Collaborate on a larger piece of work | Open an issue with the *Collaboration request* form, so we can agree on scope before you write |
| Fix something small yourself | Use the edit button on any page of the website, or open a pull request directly |

For anything larger than a small fix, please open an issue first. Agreeing on scope early saves both of us from rewriting work later.

## Writing style

The book is read by engineers learning on their own and by students in courses, so every page must read as finished writing.

1. **Write like a book or a technical blog.** Explain ideas in clear, complete prose, with examples.
2. **No notes to the author or the reviewer.** Do not include "TODO", "fixed:", "previously this said…", or change logs inside chapters. Corrections are written into the text as if it had always been right. Discussion belongs in issues and pull requests.
3. **Back technical claims with sources.** Prefer primary sources: official documentation, specifications, and papers. Provider-specific details, such as limits, prices, and cache rules, change often. Describe them generally and point readers to current documentation.
4. **Stay provider-neutral** unless a chapter is explicitly about one provider.
5. **Keep code examples short and correct.** Examples should illustrate one idea, parse without errors, and state any simplifications they make.
6. **Write in the active voice and define terms** the first time they appear.

## Structure of a topic

Each topic is a folder under `docs/`:

```text
docs/<Topic>/
  README.md          index: what the topic covers and how to read it
  00-<Name>.md       the overview chapter
  01-<Name>.md       deeper chapters, in reading order
```

When adding a chapter, also add it to the topic's `README.md` and to the `nav` section of `mkdocs.yml`.

## Previewing your change

The website is built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/):

```bash
pip install -r requirements.txt
mkdocs serve          # live preview at http://127.0.0.1:8000
mkdocs build --strict # the same check that runs on every pull request
```

## Commit messages

Commit messages describe what the change adds to the book:

1. Say what was added: new technical or theoretical concerns, discussions, and solutions, if any.
2. Use three to five lines.
3. Keep each line to thirty words or fewer.
4. Write only the message itself, with nothing before or after it.

## Licensing of contributions

By contributing, you agree that your text is licensed under [CC BY 4.0](https://github.com/MehediHasan-ds/AITrainBook/blob/main/LICENSE) and your code under the [MIT License](https://github.com/MehediHasan-ds/AITrainBook/blob/main/LICENSE-CODE), the same licenses as the rest of the book.
