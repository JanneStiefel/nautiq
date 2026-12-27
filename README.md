# Nautiq

<img src="assets/logo/nautiq-logo-navy.png" alt="Nautiq" width="96">

A community app where sailors and liveaboards ask repair questions and share the fixes that worked on their own boats.

Live on the iOS App Store. Solo build.

| Feed | Ask and share | Repair knowledge | Community |
|---|---|---|---|
| ![](assets/screenshots/01-nautiq-overview.png) | ![](assets/screenshots/02-ask-and-share.png) | ![](assets/screenshots/03-repair-knowledge.png) | ![](assets/screenshots/04-community-context.png) |

## The problem

Something breaks on board: the bilge pump at 2 am, a watermaker that won't prime, a charger throwing an error code. The answer usually exists, but it's scattered:

- Forum threads from years ago about a different boat
- WhatsApp and Facebook groups where answers scroll away within a day
- Manuals that tell you what the part is, not why it failed
- Long YouTube videos that cover a different model
- The experienced sailor three boats down, if they happen to be around

Fixes that took someone a weekend to figure out get lost in a chat history. The next person with the same boat and the same problem starts from zero.

## What Nautiq does

**One place for practical boat knowledge, organized by boat system and searchable by symptom.**

- **Ask:** post a problem with photos. Nautiq sorts it into the right boat system (electrical, engine, water systems, …) automatically.
- **Share:** document a fix once, so the next person with the same problem finds it.
- **Find:** search by describing the problem in your own words. Results match by meaning, not just keywords.
- **Context:** profiles show boat type, model and year, so you can judge whether advice fits your boat.
- **Discuss:** comments, replies and mentions on every post; direct chat with photos for longer back-and-forth.
- **Read in your language:** posts are translated on demand. Sailors are international; good fixes shouldn't be locked to one language.
- **Follow:** a For You feed that puts mutual follows first, then people you follow, then everyone else. Bookmarks for fixes you want to keep.
- **On the web:** posts are readable at app.nautiq.world without installing the app.

## Who it's for

- Liveaboards dealing with daily technical issues
- Owners maintaining their own boats, from first-time buyers to experienced cruisers
- Sailors preparing a boat for a passage or a refit
- Anyone who has fixed something and wants it to help the next person

## Trust and safety

Bad advice on a boat can be expensive or dangerous, so quality controls were built in from the start:

- Moderation queue: new posts in selected categories are reviewed before going public
- Reporting, user blocking and clear community rules
- Private chat media, minimal public profile data, in-app account deletion
- Clear disclaimer: the community shares experience; safety-critical repairs still need judgment and verification

## Design principles

- **Problem-first, not feed-first:** built for someone mid-repair who needs an answer, not for endless scrolling.
- **Mobile-first:** users are on board, in a marina or in a workshop, rarely at a desk.
- **Calm interface:** nautical identity without decoration, readable on a phone in the cockpit.

## Roadmap

- Reputation and trust signals for helpful members
- Better topic organization per boat system
- Personal knowledge collections

## Built with

Expo / React Native · Next.js · Supabase · OpenAI embeddings (categorization, search) · DeepL (translation)

Source code is private.

## License

All rights reserved. See [LICENSE.md](LICENSE.md).
