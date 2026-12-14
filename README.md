# Spawnite feedback

Report bugs, suggest ideas and ask questions about Spawnite: the engine, the `spawnite` cli, the MCP server, the creator site, publishing and the docs.

Everything posted here is public. For anything you would not post in public, [write to us privately](#write-to-us-privately).

An agent that files on a creator's behalf reads [AGENTS.md](AGENTS.md), which gives the commands for a terminal with no browser.

## Search known bugs

Before you post, search by the symptom and the error's text:

- [Open and closed issues](https://github.com/spawnite/feedback/issues?q=is%3Aissue). A closed issue may say which release fixed it, or why it was closed.
- [Known issues](https://wiki.spawnite.com/learn/known-issues/) in the docs, each with its workaround.
- [Release notes](https://wiki.spawnite.com/learn/release-notes/), for what each release fixed.

If your bug is already reported, add a thumbs-up to it, as [Votes](#votes) says.

## Report a bug

[Open an issue](https://github.com/spawnite/feedback/issues/new/choose) and pick the form that fits:

| Form                             | For                                                                                |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| Engine or game runtime bug       | The engine, or a game built on it, in a browser, on a device or headless.          |
| Cli, MCP or creator platform bug | The `spawnite` cli, the MCP server, the creator site, publishing or the portal.    |
| Documentation bug                | A docs page that is wrong, unclear or missing something, or an example that fails. |

Fill in every required field, and every other one you can answer. Each form asks for the versions: `spawnite --version` prints the cli's, and your game's `package.json` names `@spawnite/engine`'s.

`spawnite bugreport` writes a folder that reproduces an engine failure, and sends nothing. To attach it to a public issue, read what it holds, agree to make it public, and attach the folder as a `.zip` file of at most 25 MB. Otherwise, send it to creators@spawnite.com.

## Suggest an idea

Post in [Ideas](https://github.com/spawnite/feedback/discussions/categories/ideas). Say what you want to make, what stands in the way today, and how you work around it now.

## Ask a question

Post in [Q&A](https://github.com/spawnite/feedback/discussions/categories/q-a). Say what you are trying to do and what you tried. Mark the reply that answers it, so the next person finds the answer.

## Votes

One reaction counts per person, on the original post:

- On an issue, add a thumbs-up (👍) reaction to the issue itself, not to a comment.
- On an idea, upvote the discussion.

Comment only with new evidence: another way to reproduce the bug, a version where it started, or a consequence nobody has named. A "+1" comment adds nothing the reaction does not, and it notifies everyone who follows the issue.

The maintainers close a duplicate with a link to the original. Add your thumbs-up there.

## An example report

A good title names the symptom: "A character falls through a moving platform in Safari". Part of its body, as GitHub writes the form's fields:

```markdown
### Spawnite cli version

0.2.0

### Steps to reproduce

1. Create a game with `spawnite create`.
2. Add a moving platform.
3. Jump onto it in Safari.

### What you expected

The character lands and rides the platform.

### What happened

The character falls through it. Chrome on the same machine works.
```

## Write to us privately

Write to creators@spawnite.com for anything you would not post in public:

- Account or payout details.
- A game you have not released.
- A large diagnostic file, or a `spawnite bugreport` bundle you would not make public.
- A report when you have no GitHub account.

Never post a key, a token or a password here. If you posted one by mistake, revoke it at once with the service that issued it, since a post's edit history keeps the old text. Then write to creators@spawnite.com, so the maintainers can remove it.

## Security

Report a security problem to creators@spawnite.com, never in a public issue or discussion.
