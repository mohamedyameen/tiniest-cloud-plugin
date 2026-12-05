# Building for Tiniest Cloud

Tiniest Cloud puts apps, websites, dashboards and reports online. Each one gets sign-in,
per-user storage, realtime rooms, push notifications, scheduled jobs, backend functions and a
language model, with no keys anywhere and no server to set up.

## Call `tiny_guide` first

**Before writing or changing any app that will be deployed here, call the `tiny_guide` tool.**
It returns the current SDK reference: every call, its exact signature, the limits, and the
patterns that matter. This file deliberately does not repeat it. The platform gains features,
and a copy pasted into a plugin listing would keep teaching an old API long after the real one
moved on, producing apps that deploy cleanly and then fail in the browser.

So: `tiny_guide`, then build, then `deploy`.

**Before designing, call `tiny_guide` with a `topic`** — `design`, `app`, `website`,
`dashboard`, `presentation` or `form` — for how that kind of thing should look: a direction for
the product and its industry, palette, type, motion, light and dark, and a checklist. When the
person has design standards of their own (a design system, components, a brand guide, an app to
match), those come first and the playbook only fills what they leave open.

## What never changes

These four hold regardless of which version of the SDK is current, and they are the ones an
agent gets wrong when it treats this like ordinary web hosting:

- **Build the frontend with the SDK.** Plain HTML, CSS and JavaScript, or a framework project:
  build it, then deploy the project folder with its `dist/` inside. `dist/` is served and the rest is
  kept as the project's source, shown in the Code tab. With a shell, a new one starts from
  `npm create @tiniestcloud@latest <folder>` (add `-- --template site` for a website).
- **Do not write a login flow.** Sign-in belongs to the platform. The SDK tells you who the
  visitor is; there are no passwords, sessions or tokens for the app to handle.
- **Do not use `localStorage` for anything that matters.** It is per-browser and per-device,
  so the same person loses their data on their phone. Storage in the SDK follows the account.
- **Do not add a server of your own or call your own API.** There is no origin to call. Logic
  users must not be able to change runs as a backend function: a file in the deployed
  `_functions/` folder (`public/_functions/` in the starters), called from the page with
  `tiny.call`. Anything that needs a secret goes through a connection the app's owner declares,
  so the key never reaches the page or the function's code.

## Deploying

The server cannot read your disk. Read the files yourself and pass their contents to `deploy`.
Every deploy is a new immutable version, saved as a draft: nothing goes live from a deploy.
The person looks at it in the build view and publishes it there, and earlier versions stay
restorable with `rollback`. Look at your work in the build view too, and open no other address
for the app: `preview_app` with a `version` shows a draft at its preview address (the owner's
only) when the person asks to see it on its own. `unpublish` takes an app offline without
deleting anything, and Publish in Tiniest Cloud brings it back.

If a deploy reports that an app uses `localStorage` or calls its own backend, `modernize_app`
converts it to the platform's own storage and sign-in.
