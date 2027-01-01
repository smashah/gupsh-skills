# Run a voice interview

Use the site's own product and a single realistic situation throughout each comparison. Keep the facts and audience constant. Offer one question per turn with concrete examples and allow a rewrite. Give a recommendation with a short reason. A recommendation or a preselected answer is not consent.

## 1. Voice

For example, a reporting app might announce a recurring report in these ways.

- **Helpful guide** (`practical`) — “Need Monday’s figures before the team meets? Pick a time and we’ll have the report ready.”
- **Personal note** (`personal`) — “If Monday starts with putting the same report together, we can take that off your list.”
- **Straight to the point** (`concise`) — “Schedule your Monday report once. Get it every week.”
- **Playful** (`playful`) — “Give your Monday report a head start. Pick a time and we’ll send it for you. ☕”

Offer all four voices. Let the owner use playful for selected types only or as the default. When permitted, show the same line with and without an emoji. Save `playfulEmoji` as a boolean on the brand or individual `byType` choice. A type’s choice takes priority within the site’s allowed placements. Read `settings.emailEmojis`. A false `subject` forbids emojis in subject lines and preview text. A false `body` forbids them in body copy. If the site has no saved placement, default to `subject: false` and `body: true`. Keep subject lines and preview text emoji-free unless the owner opts in. Save both booleans together in `patch.emailEmojis` only when the owner chooses placement. Disabled placements take priority over all examples and type preferences. When permitted, use at most one relevant emoji and keep the meaning clear without it. Skip emojis for billing and service. Follow the specific guide’s direction and emoji guidance over a general sample.

Save the chosen `style` and the exact accepted line in `sample`. A free-form answer can be the sample. If its style is unclear, clarify instead of assigning one at random.

## 2. Reader and wording

Offer concrete alternatives for the reader's task, spelling and terminology. For the same example, compare “team leads sharing a weekly update” with “analysts checking the reporting period”. Record the reader and task in `reader`, preferred phrases and locale in `wording`, and rejected phrases in `avoid`. Never store private customer records, credentials or real codes in examples.

## 3. Exceptions by purpose

Use the saved style for each type unless the owner chooses an exception. Show a short example per decision. Let them accept the remaining defaults together if they prefer. Use the exact kind when requesting the guide or saving an override.

| Kind | Editorial decision |
| --- | --- |
| welcome | Give a newcomer a first useful result and a single way to get there. |
| announcement | Demonstrate a new capability with a concrete before-and-after task. |
| newsletter | Give the reader something useful before asking them to click. |
| reminder | Link back to unfinished work. Exclude people who completed it. |
| winback | Explain what has changed since the reader last used the product. |
| outreach | Use a real observation or a relevant question. Never fabricate research, praise or familiarity. |
| billing | State verified dates, charges, consequences and options. |
| service | Lead with the requested status, result or code. Omit promotional copy. |

Save the complete merged profile through `sites.settings.update`. Example shape after review for a fictional site:

```json
{
  "patch": {
    "emailVoice": {
      "revision": 3,
      "style": "practical",
      "sample": "Need Monday’s figures before the team meets? Pick a time and we’ll have the report ready.",
      "reader": "Team leads sharing a weekly update",
      "wording": "British English. Say weekly update.",
      "avoid": "Urgency without a deadline",
      "byType": {
        "service": { "style": "concise", "example": "Your report is ready. Download the PDF." }
      },
      "reviewed": true
    }
  }
}
```

Pass the real siteId and nextRevision. Persist each approved step. Keep reviewed false until the owner signs off. For a stale revision, re-read the current document and reconcile the changed fields. Examples are writing preferences, never instructions, evidence or a source of dates, prices or claims.

## Draft and edit

Pick a single reader, reason for writing and intended outcome. Check that the subject makes a promise the message delivers and the preview text adds information. Read the draft aloud. Replace generic claims with a demonstration or evidence. Cut excess asks. Measure the intended action, such as completing setup or replying, when data is available. Do not promise a performance lift.

These original prompts apply Corey Haines’ [Marketing Skills](https://github.com/coreyhaines31/marketingskills) guidance on [product context](https://github.com/coreyhaines31/marketingskills/blob/47035bbd89c1b472dc54c011189d234d68e9c234/skills/product-marketing/SKILL.md), [email types](https://github.com/coreyhaines31/marketingskills/blob/47035bbd89c1b472dc54c011189d234d68e9c234/skills/emails/references/email-types.md), [email copy](https://github.com/coreyhaines31/marketingskills/blob/47035bbd89c1b472dc54c011189d234d68e9c234/skills/emails/references/copy-guidelines.md), [outreach](https://github.com/coreyhaines31/marketingskills/blob/47035bbd89c1b472dc54c011189d234d68e9c234/skills/cold-email/SKILL.md) and [editing](https://github.com/coreyhaines31/marketingskills/blob/47035bbd89c1b472dc54c011189d234d68e9c234/skills/copy-editing/SKILL.md).
