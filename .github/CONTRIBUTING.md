<!-- omit in toc -->
# Contributing Guidelines

Before contributing, please read through our [Code of Conduct][code-of-conduct] and
[AI Tool Use Policy][ai-tool-policy].

We encourage and value all types of contributions, whether that's code, documentation, or
helping others. Following these guidelines makes the experience smoother for everyone
involved, and we look forward to your contributions!

<!-- omit in toc -->
## Table of Contents

<!-- toc -->

- [Getting Started](#getting-started)
  * [Finding Something to Work On](#finding-something-to-work-on)
  * [Accepted Websites](#accepted-websites)
  * [Repository Organization](#repository-organization)
- [Development Workflow](#development-workflow)
  * [Making Changes](#making-changes)
  * [Versioning](#versioning)
  * [Testing](#testing)
  * [Dependencies](#dependencies)
  * [Branches and Commits](#branches-and-commits)
  * [Pull Requests](#pull-requests)
  * [Usage and Attribution](#usage-and-attribution)
- [Extension Requirements](#extension-requirements)
  * [File Structure](#file-structure)
  * [Code Style](#code-style)
  * [Request Flow](#request-flow)
  * [Paperback Methods](#paperback-methods)
  * [`pbconfig.ts`](#pbconfigts)
  * [`main.ts`](#maints)
  * [`models.ts`](#modelsts)
  * [`network.ts`](#networkts)
  * [`parsers.ts`](#parsersts)
  * [`forms.ts`](#formsts)
  * [`utils.ts`](#utilsts)
  * [Errors](#errors)
  * [Cloudflare Bypass](#cloudflare-bypass)
- [Generic Extension Requirements](#generic-extension-requirements)
- [Documentation Contributions](#documentation-contributions)
- [Support Contributions](#support-contributions)

<!-- tocstop -->

## Getting Started

### Finding Something to Work On

You're welcome to fix open bug reports, implement approved feature suggestions, or add a
new extension. To coordinate or ask questions, open or continue an issue or discussion in
the [extension repository][extension-repository], or reach out to us on our
[Discord server][discord-server].

### Accepted Websites

All Inkdex extensions are meant to be high quality and maintained. Most websites are
accepted, but a website that needs its own implementation has to offer enough to be worth
maintaining, such as unique content, better quality, or faster releases. If you're unsure
whether a website qualifies, ask us before you start.

### Repository Organization

Extensions are split across repositories. Pick the right one before you start:

- **[General extensions][general-extensions-repository]:** Websites with their own, custom
  theme.
- **[Generic extensions][generic-theme-repositories]:** Websites that share a theme or
  platform, with one repository per theme. A new one requires at least two websites that
  can use the same implementation.
- **[Tracker extensions][tracker-extensions-repository]:** Services that track reading
  progress.

All of them are based on the [template repository][template-repository]. To propose a change
to the shared setup, open an issue or discussion in the
[extension repository][extension-repository].

## Development Workflow

### Making Changes

1. Fork and clone the right [repository](#repository-organization).
2. Run `npm install` (requires [Node.js][node.js] v24 or later).
3. Create a [branch](#branches-and-commits) and make your changes in `src`, following the
   [extension requirements](#extension-requirements).
4. For a new extension, generate its tests with
   `npx paperback-cli test --generate EXTENSION_NAME`. For an existing one, bump its
   [version](#versioning).
5. Run `npm run conformance` to check types, linting, and formatting. `npm run lint` and
   `npm run format` fix most issues. [Husky][husky] also runs these checks before every push.
6. [Test](#testing) your changes.
7. Commit, push, and open a [pull request](#pull-requests).

### Versioning

- Extension versions follow [Semantic Versioning 2.0.0][semver-2.0.0].
- Bump the version of every extension whose code changed, once per pull request, no matter
  how many commits it has.
- For generic extensions, bump `BASE_VERSION` when the shared implementation changed, and use
  `customVersion` when only a single website changed. Don't do both for the same change, as
  bumping `BASE_VERSION` already updates every extension.

### Testing

- Run `npm test -- EXTENSION_NAME` for every extension you changed. After changing a shared
  implementation, run `npm test` to test all of them.
- Run `npm run serve` and try your changes in the Paperback app. The tests don't cover
  everything, such as forms and discover sections.
- Methods that use `Application.executeInWebView` can't run in the tests and make them fail. Skip
  them by setting them to `false` in the extension's test file, and test them in the app. The
  other methods in the same group then need their arguments, such as a `sourceManga`:

  ```ts
  registerDefaultTests(suite, ExtWebsite, sourceInfo, {
    chapterProviding: { getChapters: [sourceManga], getChapterDetails: false },
  });
  ```

### Dependencies

Ask before adding a dependency. Extensions should only need what the repository already
provides, and every new package has to be kept up to date and trusted.

### Branches and Commits

- Branches in the [Inkdex organization][inkdex-organization] follow the
  [Conventional Branch 1.0.0][conventional-branch-spec] specification.
- Commit messages follow the [Conventional Commits 1.0.0][conventional-commit-spec]
  specification, with the extension as the scope: `fix(EXTENSION_NAME): ...`.

### Pull Requests

- Keep a pull request to one extension, shared implementation, or topic.
- Fill in the pull request template, and link related issues.
- The conformance checks and the tests of every extension you changed must pass. If a test fails
  because the website is down or blocks the request, mention it in the pull request.
- A maintainer reviews your pull request and may request changes. Add new commits for those
  instead of rewriting the reviewed ones, so it's easy to see what changed.
- At least one approval is required before merging. Once approved, a maintainer may ask you to
  squash or fix up your commits, do it themselves, or squash merge if a single commit is
  enough.

### Usage and Attribution

- Credit external code and assets, and only use them if their license is compatible with the
  license of the repository.
- You may use AI tools to write code, but you must understand, review, and be allowed to
  license everything you submit. All communication, including pull requests and commit
  messages, must be written by humans. The [AI Tool Use Policy][ai-tool-policy] has the
  details.

## Extension Requirements

These requirements apply to every extension. The [template repository][template-repository]
shows how it all fits together.

### File Structure

```sh
.
├── pbconfig.ts
├── main.ts
├── models.ts
├── network.ts
├── parsers.ts
├── forms.ts     # Only with a settings or search form
├── utils.ts     # Avoid, see utils.ts
└── static
    └── icon.png
```

- Do not add other files or directories. A file, except for `pbconfig.ts` and `main.ts`,
  may only become a directory with the same name when it is too large to navigate. Give the
  files in it simple but clear names, such as `parsers/chapters.ts`.
- Tests live in `src/tests`, not in the extension directory.

### Code Style

- Keep the code simple and easy to follow from top to bottom.
- Do not split logic into many small functions. Only create a function when it is reused
  or listed in these requirements.
- Do not use classes, except where Paperback needs them: the extension, interceptors,
  and forms. [Generic extensions](#generic-extension-requirements) also use them for their
  shared code.

### Request Flow

Every method that loads data follows the same three steps:

1. The method in `main.ts` passes a request to `makeRequest`.
2. `makeRequest` in `network.ts` sends it, throws if it failed, and returns the response body.
3. The method passes the body to a parser in `parsers.ts`, and builds its return value from the
   parsed content.

```ts
// main.ts
async getMangaDetails(mangaId: string): Promise<SourceManga> {
  const body = await makeRequest({ url: `${DOMAIN}/manga/${mangaId}`, method: "GET" });
  return { mangaId, mangaInfo: parseMangaDetails(body) };
}
```

### Paperback Methods

| Method | Returns |
| --- | --- |
| `getDiscoverSectionItems`, `getSearchResults` | One page of items. Set `metadata` to what is needed to load the next page, and leave it out on the last page. |
| `getMangaDetails` | The title's details, with at least the primary title, cover, synopsis, and content rating. |
| `getChapters` | All chapters of the title, each with the `sourceManga` that was passed in, a language code, and a chapter number. |
| `getChapterDetails` | The pages of the chapter in reading order, or its HTML for novels. |
| `processTitlesForUpdates` | Nothing. Only implement it if the website can tell which titles were updated without a request for each title. |

- **`mangaId`** must never change once an extension is released. Titles in users' libraries
  would stay linked to the old ID and stop receiving updates. Use the website's own ID or slug,
  not a full URL.
- **`chapterId`** should not change either. The app can match chapters by their number, but
  don't rely on it.
- **The last page** is determined from the response, such as a missing "next" button.

### `pbconfig.ts`

- **`name`:** Exactly the name used on the website.
- **`description`:** `Extension that pulls content from <domain>.`
- **`version`:** See [Versioning](#versioning).
- **`icon`:** A square PNG, taken from the website whenever possible.
- **`language`:** An IETF language tag, such as `en` or `pt-BR`, or `multi` for multiple
  languages.
- **`contentRating`:** The rating that fits the majority of the website's content.
- **`capabilities`:** Only what the extension implements.

The directory and class names use the website's name in PascalCase, without spaces or
symbols: `https://ext-website.com` becomes `ExtWebsite`. When websites share a name and
only differ in their TLD, only one of them is supported. If a name collision can't be
avoided, add the TLD in PascalCase: `ExtWebsiteCom`.

```ts
export default {
  name: "Ext Website",
  description: "Extension that pulls content from ext-website.com.",
  version: "1.0.0-alpha.1",
  icon: "icon.png",
  language: "en",
  contentRating: ContentRating.EVERYONE,
  capabilities: [SourceIntents.SEARCH_RESULT_PROVIDING, SourceIntents.CHAPTER_PROVIDING],
  badges: [],
  developers: [{ name: "Your Name", github: "https://github.com/your-name" }],
} satisfies ExtensionInfo;
```

### `main.ts`

- Contains the extension class with the methods Paperback calls, and nothing else.
- `initialise` registers the interceptors from `network.ts`.
- Methods only build the request, follow the [request flow](#request-flow), and build the
  return value. Parsing, response checks, and error handling do not belong here.
- Values the method already knows, such as `mangaId`, `sourceManga`, and the current page, are
  added here instead of being passed to the parser.

```ts
async getSearchResults(
  query: SearchQuery<Metadata>,
  metadata: PageMetadata | undefined,
): Promise<PagedResults<SearchResultItem>> {
  const page = metadata?.page ?? 1;
  const body = await makeRequest({
    url: `${DOMAIN}/search?title=${encodeURIComponent(query.title)}&page=${page}`,
    method: "GET",
  });
  const { items, hasNextPage } = parseSearchResults(body);

  return { items, metadata: hasNextPage ? { page: page + 1 } : undefined };
}

async getChapters(sourceManga: SourceManga): Promise<Chapter[]> {
  const body = await makeRequest({
    url: `${DOMAIN}/manga/${sourceManga.mangaId}/chapters`,
    method: "GET",
  });

  return parseChapters(body).map((chapter) => ({ ...chapter, sourceManga }));
}
```

### `models.ts`

- Contains all types, interfaces, and constants, such as the domain, the shape of API
  responses, and paging and search metadata.
- Does not contain logic.

```ts
export const DOMAIN = "https://ext-website.com";

export type PageMetadata = {
  page: number;
};

export type ParsedChapter = Omit<Chapter, "sourceManga">;
```

### `network.ts`

- Contains the rate limiter, the interceptors, and `makeRequest`.
- `makeRequest` is the only function that sends requests. Do not add variants for HTML,
  JSON, or specific endpoints.
- `makeRequest` checks whether the request succeeded, not what the response contains.
  That is up to the parser.
- Headers and cookies needed by every request are added in an interceptor.
- Requests are always rate limited. If the website doesn't publish a limit, start with one
  of these and adjust it when needed:
  - **Strict:** 1 request per second
  - **Balanced:** 3 requests per second
  - **Loose:** 10 requests per second

```ts
export const rateLimiter = new BasicRateLimiter("rateLimiter", {
  numberOfRequests: 3,
  bufferInterval: 1,
  ignoreImages: true,
});

export async function makeRequest(request: Request): Promise<string> {
  const [response, buffer] = await Application.scheduleRequest(request);

  if (response.headers["cf-mitigated"] === "challenge") {
    throw new CloudflareError({
      url: DOMAIN,
      method: "GET",
      headers: { "user-agent": await Application.getDefaultUserAgent() },
    });
  }
  if (response.status < 200 || response.status >= 300) {
    throw new Error(`Request to ${request.url} failed with status ${response.status}`);
  }

  return Application.arrayBufferToUTF8String(buffer);
}
```

### `parsers.ts`

- Contains one `parseX` function for each kind of response, such as `parseMangaDetails`
  or `parseChapters`.
- A parser only takes the response body, reads it with `cheerio` or `JSON.parse`, and returns
  the content found in it. It doesn't need values like `mangaId`, except in the rare case that
  they change how the response has to be read.
- Parsers do not send requests or change the application state. They may read settings that
  affect the result, such as the preferred title language.
- Throw when a value the app can't do without is missing, such as an ID or title. Leave
  out other missing values, or use an empty string if the type requires one.

```ts
export function parseMangaDetails(body: string): MangaInfo {
  const $ = cheerio.load(body);

  const primaryTitle = $("h1.title").text().trim();
  if (!primaryTitle) throw new Error("No title found on the details page");

  return {
    primaryTitle,
    secondaryTitles: [],
    thumbnailUrl: $("img.cover").attr("src") ?? "",
    synopsis: $("div.synopsis").text().trim(),
    contentRating: ContentRating.EVERYONE,
  };
}
```

### `forms.ts`

- Contains the settings and search forms, and a get and set function for each setting.
- These functions keep the key, type, and default value of a setting in one place. Always use
  them to read and save it, both in the form and in the rest of the extension.

```ts
export function getShowLockedChapters(): boolean {
  return (Application.getState("showLockedChapters") as boolean | undefined) ?? false;
}

export function setShowLockedChapters(value: boolean): void {
  Application.setState(value, "showLockedChapters");
}

export class SettingsForm extends Form {
  override getSections(): FormSectionElement<unknown>[] {
    return [
      Section("chapters", [
        ToggleRow("showLockedChapters", {
          title: "Show Locked Chapters",
          value: getShowLockedChapters(),
          onValueChange: closureSelector(this, "showLockedChapters", async (value) => {
            setShowLockedChapters(value);
            this.reloadForm();
          }),
        }),
      ]),
    ];
  }
}
```

### `utils.ts`

- Should almost never exist. Code that is used once belongs where it is used, and request
  and parsing code belongs in `network.ts` and `parsers.ts`.
- Only use it for logic that fits in none of the other files, such as decryption, image
  descrambling, or a script that runs in a WebView.
- Only use a WebView (`Application.executeInWebView`) when the website can't be supported with
  normal requests. It is slower and [can't be tested](#testing) automatically.

### Errors

- Errors always propagate to the app. This applies to every method Paperback calls and
  everything those methods use, from `makeRequest` to the parsers.
- Do not catch an error to return an empty result, log it, or replace it with a vaguer one.
- Only catch an error to recover from it or to add information the user needs.
- Error messages state what failed, such as `No title found on the details page`.
- An empty result means the website has no results. Anything unexpected throws.

Two tracker methods process several items at once, and Paperback expects them to report
which items failed instead:

- **`processChapterReadActionQueue`:** Never throws. Return every attempted action in either
  `successfulItems` or `failedItems`.
- **`applyManagedCollectionChanges`:** Return the changes that failed, each with a `reason`.
  Only throw when none of the changes were applied.

### Cloudflare Bypass

Only for websites that show a Cloudflare challenge:

- Add `SourceIntents.CLOUDFLARE_BYPASS_PROVIDING` to the capabilities.
- `makeRequest` throws a `CloudflareError` when it receives a challenge. The app then asks
  the user to solve it.
- Implement `cloudflareBypassCompleted` in `main.ts`, and save the received cookies with a
  `CookieStorageInterceptor` from `network.ts`.
- The request passed to `CloudflareError` and all later requests must use the same user
  agent, or the bypass won't last.

## Generic Extension Requirements

Generic extensions follow the [extension requirements](#extension-requirements) as well, with
these additions:

- The shared implementation lives in `src/generic` and follows the same
  [file structure](#file-structure), with a `config.ts` instead of a `pbconfig.ts`.
- `config.ts` contains the base config, `BASE_VERSION`, and a `customVersion` helper.
  Extensions use `BASE_VERSION`, or `customVersion` to increase it for their own changes.
  Never hardcode a version, so that bumping `BASE_VERSION` updates every extension.
- The constructor of the generic class accepts at least a custom interceptor, rate limiter,
  and parser. Each falls back to the shared one.
- The shared extension, parser, interceptor, and forms are classes, so a website can extend them
  and only override what differs. Other shared code may be a class for the same reason.
- Website directories only contain what differs from the shared implementation. Do not add
  checks for specific websites to `src/generic`.
- A website that needs mostly custom code belongs in the
  [general extensions repository][general-extensions-repository].

## Documentation Contributions

[Our website][inkdex-website] has guides on [installing and using
extensions][inkdex-website-usage-docs] and on [developing them][inkdex-website-development-docs].
We welcome and appreciate contributions that help improve, update, or correct them.

## Support Contributions

You don't have to write code to help out:

- **Answer questions** from other community members on our [Discord server][discord-server] or
  in the [Q&A discussions][q-a-discussions].
- **Validate bug reports** by trying to reproduce them and sharing what you find, on Discord or
  in the [issue tracker][issue-tracker-bugs].
- **Discuss enhancement suggestions** by offering your perspective and proposing improvements,
  on Discord or in the [issue tracker][issue-tracker-enhancements].

Your insights are always appreciated and help shape the future of the project!

[code-of-conduct]: https://github.com/inkdex/extensions?tab=coc-ov-file#readme
[ai-tool-policy]: https://github.com/inkdex/.github/blob/master/AI_TOOL_POLICY.md
[inkdex-website]: https://inkdex.github.io/installation
[inkdex-website-development-docs]: https://inkdex.github.io/development
[generic-theme-repositories]: https://github.com/orgs/inkdex/repositories?q=topic%3Ageneric
[general-extensions-repository]: https://github.com/inkdex/general-extensions
[tracker-extensions-repository]: https://github.com/inkdex/tracker-extensions
[template-repository]: https://github.com/inkdex/template-extensions
[inkdex-organization]: https://github.com/inkdex
[conventional-branch-spec]: https://conventional-branch.github.io
[conventional-commit-spec]: https://www.conventionalcommits.org/en/v1.0.0
[semver-2.0.0]: https://semver.org/spec/v2.0.0.html
[node.js]: https://nodejs.org
[husky]: https://typicode.github.io/husky
[extension-repository]: https://github.com/inkdex/extensions
[discord-server]: https://discord.gg/inkdex
[inkdex-website-usage-docs]: https://inkdex.github.io/installation
[q-a-discussions]: https://github.com/inkdex/extensions/discussions/categories/q-a
[issue-tracker-bugs]: https://github.com/inkdex/extensions/issues?q=is%3Aissue+is%3Aopen+label%3Abug
[issue-tracker-enhancements]: https://github.com/inkdex/extensions/issues?q=label%3Aenhancement
