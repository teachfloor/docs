# LTI 1.3

Launch Teachfloor courses from your LMS using LTI 1.3 / LTI Advantage.

Teachfloor acts as the **tool**; your LMS is the **platform**. A learner clicks an activity in your LMS, lands in Teachfloor already signed in, and works through the course without a second login.

## Teachfloor endpoints

Register these in your LMS when you add Teachfloor as a tool.

| Setting | Value | Method |
|---|---|---|
| Tool / launch URL | `https://app.teachfloor.com/lti/launch` | POST |
| OIDC login initiation URL | `https://app.teachfloor.com/lti/login` | POST |
| Redirect URI | `https://app.teachfloor.com/lti/auth` | POST |
| Public keyset (JWKS) URL | `https://app.teachfloor.com/lti/jwks` | GET |
| Deep Linking URL | `https://app.teachfloor.com/lti/launch` | POST |

The login initiation endpoint accepts **POST only**. If your LMS issues the OIDC initiation request as a `GET`, the launch will fail before it reaches Teachfloor.

## Register your platform in Teachfloor

In Teachfloor, go to **Settings → Integrations → LTI** and fill in the values your LMS gives you:

| Field | What it is |
|---|---|
| Platform ID | Your LMS issuer, e.g. `https://lms.example.com` |
| Client ID | The client ID your LMS assigned to Teachfloor |
| Deployment ID | The deployment ID, often `1` |
| Authentication request URL | Your LMS OIDC auth endpoint |
| Access token URL | Your LMS OAuth 2 token endpoint |
| Public keyset URL | Your LMS JWKS endpoint |

One platform registration per Teachfloor organization. A registration can only launch content belonging to that organization — a link pointing at another account's course is rejected.

## Linking to content

Every resource link must say which Teachfloor record to open. That is the `context` parameter:

```
course:<id>     the whole course, with course navigation
module:<id>     a single module
element:<id>    a single activity
```

Teachfloor reads `context` from the **query string of `target_link_uri`** first, and falls back to a custom parameter named exactly `context`. Either of these works:

```
https://app.teachfloor.com/lti/launch?context=course:QnX4ogWVNZMLpEz9
```

```
custom_context=course:QnX4ogWVNZMLpEz9
```

Only the key `context` is read. A custom parameter under any other name — `id`, `course`, `resource` — is ignored, and the launch fails with *Invalid LTI context*.

`<id>` is the public Teachfloor ID of the record, the same ID the [API](/docs/api) returns — for example `QnX4ogWVNZMLpEz9`, not the number in your browser's address bar.

### Deep Linking

If your LMS supports Deep Linking, use it instead of writing URLs by hand. Teachfloor shows a content picker, you choose a course, module or activity and set its appearance, and Teachfloor returns a fully-formed resource link to your LMS.

## Appearance

An LTI launch is **chrome-less by default**: no header, no course navigation, just the content. This suits an activity opened inside an LMS frame, where the LMS provides the surrounding navigation.

To show Teachfloor's own header and course navigation, opt in with these parameters. Each takes `1` or `0`, and each can be sent either in the `target_link_uri` query string or as a custom parameter of the same name.

| Parameter | Default | Effect |
|---|---|---|
| `ui-navbar` | `0` | The header bar. Required for anything below it to appear. |
| `ui-navbar-drawer` | `0` | The toggle that opens the course navigation beside the content. |
| `ui-navbar-account` | `0` | The learner's avatar and account menu, including Log out. |
| `ui-background-color` | theme default | Background colour, e.g. `%23F6F9FD`. |

A course launch with full navigation:

```
https://app.teachfloor.com/lti/launch?context=course:QnX4ogWVNZMLpEz9&ui-navbar=1&ui-navbar-drawer=1&ui-navbar-account=1
```

`ui-navbar=1` on its own shows an empty bar. The course navigation menu is reached through the toggle, so `ui-navbar-drawer=1` is what makes the menu available to the learner.

On narrow screens the navigation opens as an overlay drawer instead of a column beside the content. Nothing else about the launch depends on screen width, on the learner's role, or on whether your LMS opens Teachfloor in an iframe or a new window.

## Users and roles

Teachfloor matches the launching user **by the `email` claim**. If no account with that email exists, one is created from `given_name` and `family_name`, with its email already verified, and added to your organization.

The `roles` claim decides what they are added as:

| LTI role | Teachfloor role |
|---|---|
| Administrator (membership, system or institution) | Admin |
| Instructor (membership, system or institution) | Lecturer |
| anything else, including Learner | Member |

Because the match is on email, a learner who already has a Teachfloor account under the same address keeps it, along with their existing progress.

## Grades

Teachfloor sends scores back through Assignment and Grade Services (AGS) when your LMS includes the `lti-ags` endpoint claim in the launch and grants the `score` scope. No configuration is needed on the Teachfloor side beyond the platform registration.

## Troubleshooting

**The course opens but there is no navigation menu.** Expected: navigation is off unless you ask for it. Add `ui-navbar=1&ui-navbar-drawer=1` to the resource link.

**"Invalid LTI context".** The `context` parameter is missing, misspelled or not named `context`. Check that your resource link carries `?context=course:<id>` on `target_link_uri`, or a custom parameter named exactly `context`.

**"LTI context not found".** The `context` is well-formed but the record does not exist, or belongs to a different Teachfloor organization than the one your platform is registered to.

**"Invalid LTI token" or "Invalid audience in ID Token".** The `aud` claim does not match the Client ID registered in Teachfloor, or Teachfloor could not verify the signature against your public keyset URL.

## Need help?

Contact support through your Teachfloor dashboard, with the resource link URL and the approximate time of a failing launch.
