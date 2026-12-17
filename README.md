# CK: AI tools for marketing teams

I lead a growth team at a marketing agency and build the AI tools marketers work with. Here are two of them.

Every client, campaign, budget and product in the screenshots is fictional.

| Project | In one line |
|---|---|
| [Campaign Calendar](#campaign-calendar) | One shared view of every client campaign, with checks that catch problems early |
| [Concept Lab](#concept-lab) | Test an offer, ad or campaign on a synthetic consumer panel before spending on it |

---

## Campaign Calendar

### The problem

Our growth team runs paid media, email and SEO for many clients at once. Plans sat in different decks, changes arrived in chat, and it was hard to say which deck was final or what was live that day.

### What I built

A shared calendar the whole team can edit. It opens on what is live, what is in prep, what goes out today and what needs attention.

![Month view with campaigns, prep periods and individual ad posts](images/2.webp)

Each campaign has one panel with its confirmed media deck, dates, budget, ad posts and client updates.

![Campaign panel with the media deck, key dates and a flagged client update](images/1.webp)

Client changes are logged against the campaign, and each person acknowledges them. AI reads a screenshot of a chat message, fills in the update, and flags it if it needs action.

![List of client updates waiting to be acknowledged](images/3.webp)

### Decisions I made

- **Simple before clever.** If it took effort to use, the team would go back to chat. Reminders and automation waited until the basics were in use.
- **Prep time is visible.** Account access and tracking need sorting before launch, so prep shows on the calendar as its own block.
- **AI suggests, people decide.** The calendar can read a media deck and list missing posts, but nothing is added until someone approves it.
- **Check against the source.** It compares entries with the media deck, and TikTok campaigns with their live setup.

### Where it is now

Introduced to the team in November 2026.

**Next:** launch-day reminders, the same live checks for Meta and Google, and a way to show time spent on pitches.

---

## Concept Lab

### The problem

Early ideas often go to a client on instinct, because proper consumer research is too slow or costly at that stage. I wanted a quick first read that brings up objections before money is spent.

### What I built

A tool that puts a product, ad or campaign in front of a synthetic panel of 100 Singapore residents. The panel's demographics follow published national statistics.

![The panel of 100 synthetic Singapore residents](images/6.webp)

Each person answers in their own words. A separate step turns those answers into a purchase intent score.

![Purchase intent results for a fictional shampoo bar](images/4.png)

The more useful part is why people hesitate, and who raised each concern.

![Ranked reasons for hesitation, with the people who raised them](images/5.png)

It can also compare ad variants, test campaign ideas, and draft a launch plan costed from a media rate library.

### Decisions I made

- **Words first, numbers second.** Models asked for a rating tend to pick the middle, so the panel talks and the scoring happens separately.
- **Assumptions are labelled.** The tool shows which details come from published data and which are assumed, and lets you change them.
- **It keeps score on itself.** Real campaign results can be logged against earlier studies, to show how often the panel was right.

### Where it is now

A working tool for early exploration. It has not been validated against real buyers, so it guides what to research next and does not replace research.

**Next:** test the panel against campaigns with known results, and replace assumed habits with real research.

---

## How they're built

Both are web apps built with Claude and run inside it, using shared storage, AI calls and, for the calendar, live connections to Google Drive and TikTok Ads.

## See more

The code is private. I'm happy to walk through either project live.

© 2026 CK. All rights reserved.
