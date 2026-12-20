---
name: messages
description: The one set of rules for messages on every ScanGov site (my.scangov.com, scangov.com and its tools, scangov.org, data, docs, standards, reports and components). Use whenever you add or change an error, a success or "saved" confirmation, a warning, a toast, a form field error, a loading or progress state, an empty or "no results" state, a 404, or a confirm step before a delete or remove, and when reviewing any markup or JS that builds `alert`, `toast`, `role="alert"`, `role="status"`, `aria-live`, `alert()` or `confirm()`. Stops one-off messages, wording and patterns from being created.
---

# Messages

Every error, confirmation, warning, progress, and empty-state message on every ScanGov site works the same way. The type sets the markup, role, and lifetime. The catalog sets the words. If a message seems to need a new type or a new look, do not make one: stop and raise it, because the fix belongs in ScanGov/components for every site at once.

If you find an older pattern in a repo, replace it with the pattern here; do not copy it.

---

## The types

Every message is exactly one of these.

| Type | Use when | Looks like | Screen reader | Lifetime |
|---|---|---|---|---|
| `instant` | A quick action on the page worked (copy, download, quick save) | A check in the button | `role="status"` live region | 2 seconds |
| `toast` | A quick action failed, or a long action ended while the person stayed on the page | Toast, bottom center | `role="status"` for success, `role="alert"` for failure | Success: 6 seconds. Failure: stays until closed |
| `field` | One form field is wrong or empty | Text under the field and a red border | `aria-invalid="true"` and `aria-describedby` on the field; focus moves to the first bad field | Until fixed |
| `summary` | A form has two or more field errors | An alert above the form that lists each error and links to its field | Focus moves to it | Until fixed |
| `page` | The result of a form post that reloaded the page, or a sign-in or account outcome | An alert at the top of `main` | Error: `role="alert"` and focus moves to it. Success: `role="status"` | Until the next page |
| `progress` | An action takes more than about 1 second | A busy button (see the buttons skill). Over about 10 seconds, also a progress alert | `role="status"`, and `aria-busy="true"` on the region that is changing | Until done, then replaced by the outcome |
| `state` | The page loads in a state the person should know about: a scan failed, a site redirects, no data yet | An alert near the top | No live role; it is page content | Permanent |
| `empty` | A list, search, or filter has nothing to show | An info alert where the list would be | `role="status"` when it appears after a search or filter; no role on page load | Permanent |
| `confirm` | Before something that can't be undone, or that changes many things at once | A native `<dialog>` with a title, a line or two, Cancel, and an action button | `showModal()` traps focus; focus returns to the button that opened it | Until the person chooses |

Not messages: "About" boxes, the connect box, data footnotes. These are callouts: `alert alert-info` with `role="note"` or no role. Never give a callout `role="alert"`.

---

## Choosing, in order

1. Will it delete, remove, or change many things at once? Show a `confirm` first.
2. Is it about one field? Use `field`, plus `summary` when two or more fields are wrong.
3. Is the action still running? Use `progress`, then go to step 4 when it ends.
4. Did it end on the same page? Quick and it worked: `instant`. It failed, or it was long: `toast`.
5. Did the page reload or redirect after it? Use `page`, carried by a session flash (see Across a reload).
6. Is it about how the page loaded? Nothing to show: `empty`. Anything else: `state`.

Never use the browser's `alert()`, `confirm()` or `prompt()`. Never show more than one message for one outcome. A new outcome of the same action replaces the old message; it does not stack under it.

---

## Severity and icons

One icon per severity. Always `aria-hidden="true"`. Never an emoji. Never a playful or topic icon (rocket, broom, astronaut, hands clapping) for a message.

| Severity | Classes | Icon |
|---|---|---|
| success | `alert-success`, `text-bg-success` | `fa-circle-check` |
| info | `alert-info` | `fa-circle-info` |
| warning | `alert-warning` | `fa-triangle-exclamation` |
| danger | `alert-danger`, `text-bg-danger` | `fa-circle-xmark` |

Every spinner is the compact disc (CD) icon, `fa-solid fa-compact-disc fa-spin`: in a busy button, a progress alert, or a region that is loading. Never `spinner-border`, `fa-spinner`, or any other icon with `fa-spin`. A spinner on its own sits in `role="status"` with a visually hidden label ("Loading..."); one in a button or an alert is `aria-hidden`, because the label or the words say what is happening.

The one exception: a scan `state` message built from `status.json` keeps its status icon (redirect, blocked), because it names a specific state. Its color and icon come from `scanStates` in the catalog, and the scan state helpers below build it.

Use `btn-danger` only on the action button inside a `confirm`.

---

## When to add a message

Every message has an entry in the catalog, `messages.json`. Add a new entry only when one of these is new:

- a new action a person can take: a new button, form, or flow
- a new outcome of an existing action: a new way it can work or fail
- a new fix the person can make: a failure that needs different advice from an existing one

Reuse the existing entry when the action, the outcome, and the fix are the same, even on a different page or a different site. Never add an entry just to change the words in one place. Change the entry instead, and every page that uses it changes too.

Never show a raw error from code, an API, a server or the browser (`err.message`, `data.error`, an HTTP status). Map it to a catalog entry and log the detail for us.

### The catalog

- One file, `_data/messages.json` in ScanGov/components, copied to each site like `scangov.css`: `_data/messages.json` on Eleventy sites, `src/shared/messages.json` on my.scangov.com. Edit it in components first, run `node scripts/build-messages.js` to rebuild `public/js/messages.js`, then sync. `check-sync` flags a copy that differs.
- Key: `{area}.{action}.{outcome}`, for example `copy.link.done`, `settings.readingLevel.failed`, `urls.add.invalid`, `site.remove.confirm`.
- Outcomes: `done`, `failed`, `invalid`, `empty`, `busy`, `confirm`, `notice`.
- Placeholders: `{domain}`, `{email}`, `{count}`, `{file}`, `{format}`, `{list}`, `{term}`, `{topic}`, `{section}`, `{slug}`, `{total}`, `{filter}`. Domains and emails render inside `<code>`. Need a new placeholder? Add it in components and the linter.
- `trigger` says in plain words when the message shows, so the catalog is also the list of every message for review.
- `client: true` puts the entry in the small browser file, so only the messages the browser needs are sent.
- Scan statuses stay in `status.json`. A scan `state` message reads its words from there, and its color and icon from `scanStates` in `messages.json`, keyed by a `status.json` type (`active`, `redirect`, `inaccessible`) or a my.scangov.com scan state kind (`failed`, `redirected`, `scanning`...).

```json
"urls.add.invalid": {
  "type": "field",
  "severity": "danger",
  "text": "These addresses don't work: {list}. Check them for typos.",
  "action": null,
  "client": true,
  "sites": ["my"],
  "trigger": "Add pages form: one or more entries are not web addresses."
}
```

### Helpers

Build messages with these, never by hand-writing alert or toast markup. Each one picks the class, icon, role, and focus from the catalog entry.

- Nunjucks: `{% set msgKey = "search.results.empty" %}{% set msgVars = { term: q } %}{% include "message.html" %}`. Also takes `msgClass`, `msgId`, `msgLive` and `msgAction`. Needs `message-words.html`.
- my.scangov.com server: `message(key, vars)` from `src/shared/message.mjs` returns the HTML.
- Browser: load `public/js/messages.js` before `action-buttons.js`. `sgActions.say(key, vars, button)` shows an `instant` or a `toast`, as the entry says. `sgMessages.render(key, vars, { className, id, live })` builds a page, state, empty, or progress alert; the caller places it and focuses it when it is an error. `sgMessages.text(key, vars)` gives the words alone. `succeed`, `fail`, `setState` and `announce` stay for the button states.
- Scan states, whose words come from `status.json`: the box keeps its status icon and has no live role.
  - Nunjucks: set `scanKind`, and optionally `scanTone`, `scanHeading`, `scanHeadingClass`, `scanBody`, `scanId` and `scanClass`, then `{% include "scan-state.html" %}`.
  - Browser: `sgMessages.scanState({ kind, tone, heading, headingClass, body, id, className })`. `heading` is text or a Node, `body` a Node.
  - my.scangov.com server: `scanState({ kind, tone, heading, headingClass, body, id, className })` from `src/shared/message.mjs`. It calls `scanstatealert.mjs`, a copy of `scripts/scan-state-alert.mjs` in components.
- Confirm: `sgMessages.confirm({ key, vars })` returns a promise that resolves `true` only when the person picks the action. For a form that posts, `_includes/confirm-dialog.html` renders the dialog, and a button with `data-confirm-open="{id}"` opens it.
- Field errors: `sgFieldErrors.show(form, { fieldName: key })` from `public/js/field-errors.js` sets the text, `aria-invalid`, `aria-describedby`, the summary and focus. A value can be `{ key, vars }`. `sgFieldErrors.clear(form)` removes them.

These live in ScanGov/components, with a working demo of each in `public/templates/` (alerts, toasts, confirm, fields). Sites get them as they move to the catalog (`docs/plans/messages.md`). Until a site has them, use `sgActions`, and use the markup below. Don't make a local copy of a helper.

---

## Across a reload

No message, catalog key or value ever goes in a URL. A URL gets bookmarked, shared, and reloaded, so the message would show again. And anyone could make a link that shows a message we never sent.

- my.scangov.com: the handler for the form post calls `setFlash(req, key, vars)`, which stores `{ key, vars }` in `req.session.flash`. The next page calls `takeFlash(req)`. It reads the flash, deletes it, checks the key is in the catalog, and renders it with every value escaped. The message shows once, then it's gone.
- Do not use `?removed=`, `?error=1`, `?msg=` or any other query param for a message. Do not keep message text in `sessionStorage` or `localStorage`.
- A browser-only action that reloads the page: let the server set the flash, or stay on the page and show a `toast`.
- Eleventy sites have no server. They never carry a message to another page.
- Never put text from the URL, a query param or a hash into a message. A search term is the one value from input: set it with `textContent`, never `innerHTML`.

---

## Words

Every message is written for a 6th-grade reader.

- Short, common words. One idea per sentence. 20 words or fewer per sentence.
- Active voice. "We" is the doer for our side, "you" for theirs.
- Say what happened, then what to do next. Every error gives a next step.
- An error on our side starts "We couldn't ...": "We couldn't copy the link. Copy it from the address bar."
- An error in what the person entered names the thing that's wrong, without blame: "Enter at least one page address."
- Success is the thing plus a past-tense verb: "Link copied." "Settings saved."
- Never: "Please", "Oops", "Oh no", "Sorry", "Error:", "failed", "invalid", "unexpected", "something went wrong". No exclamation marks. No emoji.
- No technical words. Use "web address" or "page" for URL, and "sign in with your organization" for single sign-on (SSO). Never API, server, auditor, configuration, JSON, network, or an HTTP code.
- Sentence case. End with a period. The `instant` live-region text ("Link copied") is the one exception.
- Same action, same words: the message matches the button label. A "Rescan site" button leads to "Scan started."
- A `confirm` title is the action as a question ("Remove {domain}?"). The action button restates it ("Remove site"). Never "Yes", "Okay", or "Are you sure?".

| Not this | This |
|---|---|
| Could not download the file. Try again. | We couldn't download the file. Try again. |
| Oh no, your email or password is incorrect. Please try again. | Your email or password doesn't match. Try again or reset your password. |
| Saved! | Settings saved. |
| `alert('Please enter URLs to add')` | Enter at least one page address. (`field`) |
| `confirm('Remove 3 URL(s)?')` | Remove 3 pages from your list? / Remove pages (`confirm`) |
| Error: Failed to fetch | We couldn't update your page list. Try again. (`toast`) |
| 👏 No accessibility issues found! | No accessibility issues found. |

---

## Markup

Use the helpers. When one does not exist yet, use these.

Page, state, or empty alert:

```html
<div class="alert alert-danger" role="alert" tabindex="-1">
  <i class="fa-solid fa-circle-xmark" aria-hidden="true"></i> We couldn't send your message. Try again.
</div>
```

Field error:

```html
<label for="urls" class="form-label">Page addresses</label>
<textarea id="urls" name="urls" class="form-control is-invalid" aria-invalid="true" aria-describedby="urls-error"></textarea>
<div id="urls-error" class="invalid-feedback">Enter at least one page address.</div>
```

Confirm:

```html
<dialog id="remove-site-dialog" class="popoverstyling" data-confirm aria-labelledby="remove-site-title">
  <div class="modal-content">
    <div class="modal-body">
      <h2 class="modal-title h4" id="remove-site-title">Remove <code>example.gov</code>?</h2>
      <p>It will no longer show on your dashboard or in filters.</p>
    </div>
    <div class="modal-footer d-flex gap-2">
      <button type="submit" form="remove-site-form" class="btn btn-danger">Remove site</button>
      <button type="button" class="btn btn-outline-primary" data-confirm-close>Cancel</button>
    </div>
  </div>
</dialog>
```

Instant and toast, from JS:

```js
window.sgActions.say('copy.link.done', null, button);
window.sgActions.say('copy.link.failed');
```

---

## Accessibility

Every message meets Web Content Accessibility Guidelines (WCAG) 2.2 AA in light and dark themes.

- Screen readers announce status messages without focus moving (4.1.3). Errors name the problem in text, not only in color (3.3.1), and say how to fix it (3.3.3).
- Move focus only for `summary`, an error `page` message and `confirm`. Never for `instant`, a success `toast` or `progress`.
- A toast never covers the focused element (2.4.11). A failure toast stays until the person closes it, and its close button is at least 24 by 24 pixels.
- One live region per page for `announce`. Don't send two announcements in the same second.
- Run axe-core with wcag2a, wcag2aa, wcag21a, wcag21aa, and wcag22aa on every state that shows a message. Zero violations.

---

## Continuous integration (CI) check

The message lint blocks a deploy. It runs on every pull request and on every push to `main`, and the deploy job waits for it.

- `content-lint/check-messages.js` in ScanGov/components checks two things:
  - The catalog, when the repo has its own copy: each entry follows the Words rules (banned words, 20 words per sentence at most, no `!`, no emoji, sentence case, a period at the end, a reading grade of 6 or lower across all messages), has a known `type`, `severity` and outcome, uses only known placeholders, and has `sites` and a `trigger`. A `confirm` has a title and an action label that names the action.
  - The code (`.js`, `.mjs`, `.html`, `.njk`), rule by rule:
    - `native-popup`: `alert(`, `confirm(` or `prompt(`.
    - `spinner`: `spinner-border`, `fa-spinner`, or `fa-spin` on any icon but `fa-compact-disc`.
    - `hand-built`: message markup built outside the helpers (`alert-danger`, `alert-warning`, `alert-success`, a color picked in code, or `alert-info` with a live role).
    - `callout-role`: `role="alert"` on a callout.
    - `unknown-key`: a message key that is not in the catalog.
    - `url-message`: a message read from or put in the URL (`req.query`, `URLSearchParams`, `?error=` and the like).
    - `raw-error`: `err.message`, `data.error` and the like shown to people.
    - `words-copy`: the words in `action-buttons.js` differ from the catalog.
- It scans the whole repo every run, not only the changed files. It skips the helpers and the components demo pages, because they build message markup on purpose.
- Each site's deploy workflow has a `message-lint` job that calls `ScanGov/components/.github/workflows/message-lint.yml@message-lint-v1`, and the deploy job `needs` it. Sites that deploy only on push (data, scangov) also run it on pull requests from their own `message-lint.yml`. The tag pins the workflow and the checker, so a change ships by tagging a new version and bumping the tag in each repo.
- components runs the same check, plus `scripts/build-messages.js --check`, in its own `check.yml`.
- my.scangov.com keeps a copy at `scripts/check-messages.cjs` (`check-sync` keeps it the same). Its two deploy scripts, `deploy:staging` and `deploy:production`, run `npm run lint:messages` first, so a failure stops `arc deploy`.
- A ruleset ("message-lint required") makes the check required on `main` in components (`message-lint`), data, standards, scangov, and scangov-com (`message-lint / check`), so a pull request that fails it can't merge. Three repos can't require it, but their deploys still wait on it: docs (its deploy commits `contentexport.json` to `main`, and a required check would reject that push), and reports.scangov.com and my.scangov.com (private repos on GitHub's free plan).
- `message-lint-baseline.json` lists the old problems in a repo that still need a fix. Never add to it: `--init-baseline` refuses when the file exists. Fix the problem instead. A fixed problem still on the list fails the check too, so run `--prune-baseline` to take it off. When you fix the last one, that deletes the file.
- A real false positive: put `// message-lint-ignore: <why>` on that line. A bare `message-lint-ignore` with no reason fails.

Run it locally before you push:

```
node ../components/content-lint/check-messages.js
node ../components/content-lint/check-messages.js --prune-baseline
```

---

## Checklist

- [ ] The message is one of the nine types, picked with "Choosing, in order".
- [ ] The words come from a catalog entry, reused when the action, outcome, and fix are the same.
- [ ] No browser `alert()`, `confirm()` or `prompt()`.
- [ ] Nothing about the message is in the URL. Reloads use the session flash.
- [ ] No raw error text shows. The details go to the log.
- [ ] One icon per severity, `aria-hidden`, no emoji.
- [ ] Every spinner is `fa-compact-disc fa-spin`.
- [ ] Callouts use `role="note"` or no role, never `role="alert"`.
- [ ] The words pass the Words rules: 6th grade, active voice, a next step, no "Please", no `!`.
- [ ] axe-core passes in light and dark, with zero violations.
- [ ] The message lint passes locally.
- [ ] A count uses the entry's `one` words when it is 1 (pass `count` in vars).
