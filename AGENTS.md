# Filing Spawnite feedback as an agent

This page is for an agent that reports a bug, suggests an idea or asks a question for the creator it works with. It gives the commands for a terminal with no browser.

## The rules

1. Search first, by the symptom and the error's text, closed issues included.
2. Where a report matches, give the creator its link. Add a thumbs-up to it from the creator's account, and comment only with new evidence.
3. For a new report, pick the right form. Fill every required field, and every other one you can answer from what you know. Show the creator the complete draft, title included, and publish only with the creator's approval.
4. Send private details by email to creators@spawnite.com, never in a public report. They include keys, tokens, account details, a game the creator has not released, a `spawnite bugreport` bundle the creator has not read and agreed to make public, and a file over GitHub's 25 MB limit.

Everything posted in this repository is public.

## Where each kind of report goes

| What                                                                                    | Where                                                                                      |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| A bug in the engine or a game's runtime                                                 | The `engine-bug.yml` issue form                                                            |
| A bug in the `spawnite` cli, the MCP server, the creator site, publishing or the portal | The `tooling-bug.yml` issue form                                                           |
| A docs page that is wrong, unclear or missing something                                 | The `docs-bug.yml` issue form                                                              |
| An idea for a feature or a change                                                       | [Ideas](https://github.com/spawnite/feedback/discussions/categories/ideas), in Discussions |
| A question                                                                              | [Q&A](https://github.com/spawnite/feedback/discussions/categories/q-a), in Discussions     |
| Anything private, or a security problem                                                 | creators@spawnite.com                                                                      |

## Search

With `gh` signed in, search open and closed issues:

```sh
gh search issues 'falls through moving platform' --repo spawnite/feedback --include-prs=false --json number,title,state,url
```

With no sign-in, GitHub's public search answers 10 requests a minute:

```sh
curl -s 'https://api.github.com/search/issues?q=repo:spawnite/feedback+is:issue+falls+through+moving+platform&per_page=10'
```

Discussions have no public search command. With `gh` signed in, search them through GitHub's GraphQL API:

```sh
gh api graphql -f q='repo:spawnite/feedback falls through moving platform' -f query='
  query($q: String!) {
    search(query: $q, type: DISCUSSION, first: 10) {
      nodes { ... on Discussion { title url category { name } } }
    }
  }'
```

Search again with fewer words, or with the error's exact text in quotes, before you decide nothing matches.

## When a report matches

Give the creator the matching issue's link and say what it covers. If it is open and affects the creator, add a thumbs-up to it with the creator's agreement:

```sh
gh api --method POST repos/spawnite/feedback/issues/<number>/reactions -f content=+1
```

Comment only with evidence the issue lacks, such as another way to reproduce it or a version where it started. Show the creator the comment before you post it. A closed issue may name the release that fixed it, so check that the creator's version is at least that release.

## File a new bug

1. Read the form you picked, such as `https://raw.githubusercontent.com/spawnite/feedback/main/.github/ISSUE_TEMPLATE/engine-bug.yml`. Each field's `label` becomes a `### ` heading in the issue's body, in the form's order.
2. Write the body to a file, such as `report.md`. Fill every required field, and write `_No response_` under an optional field with no answer, as GitHub does. `spawnite --version` prints the cli's version, and the game's `package.json` names `@spawnite/engine`'s.
3. Show the creator the title and the whole body. Change what the creator asks, and remove anything private.
4. With the creator's approval, publish it and give the creator the address `gh` prints:

    ```sh
    gh issue create --repo spawnite/feedback --title 'A character falls through a moving platform in Safari' --body-file report.md
    ```

The web form checks the required fields and adds its labels. Neither happens through `gh`, so fill every required field yourself, and leave the labels to the maintainers.

### With no `gh` sign-in

Give the creator a link that opens the form with your draft filled in, for the creator to read and submit:

```text
https://github.com/spawnite/feedback/issues/new?template=engine-bug.yml&title=A+character+falls+through+a+moving+platform&steps=1.+Create+a+game...
```

Each text field's `id` in the form is the query parameter that fills it, such as `steps` or `actual`. A dropdown is left for the creator to pick. Encode each value, and keep private details out of the link. A link that is too long fails to open, so leave long text for the creator to paste.

## Ideas and questions

Draft the post in the shape of the category's form, `.github/DISCUSSION_TEMPLATE/ideas.yml` or `q-a.yml`, and show it to the creator. Then give the creator the category's link, from the table above, to post it from the New discussion button.

With `gh` signed in, you can post it with the creator's approval. Read the repository's and the category's ids first:

```sh
gh api graphql -f query='
  query {
    repository(owner: "spawnite", name: "feedback") {
      id
      discussionCategories(first: 10) { nodes { id name } }
    }
  }'
```

Then create the discussion, with the body in `post.md`:

```sh
gh api graphql -f repo=<repository id> -f category=<category id> -f title='<title>' -F body=@post.md -f query='
  mutation($repo: ID!, $category: ID!, $title: String!, $body: String!) {
    createDiscussion(input: {repositoryId: $repo, categoryId: $category, title: $title, body: $body}) {
      discussion { url }
    }
  }'
```
