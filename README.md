# Music Doctrine

This is a public write-up of the system Devan built, over more than two years, to direct AI in making his music.

The records are his. He comes up with the ideas and every concept. AI generates the songs. He sorts, cuts, and keeps the ones that are actually good. Every concept, every sound, and every cut is his call. The doctrine is the instrument he uses to make that direction hold from one session to the next — not a taste profile he trained an assistant on, and not a prompt pack that writes the songs for him.

The music lives with the artist projects [Protest V](https://divinemisprint.netlify.app) and [Stillwater Pace](https://divinemisprint.netlify.app). The doctrine also has a third, more limited artist lane. The public site is [divinemisprint.netlify.app](https://divinemisprint.netlify.app). The studio tools that sit alongside this work are [Iris](https://github.com/Protesttables/iris) (desktop release, clip, caption, and schedule studio) and [Iris for Android](https://github.com/Protesttables/iris-android) (offline local player with USB sync).

The full doctrine stays private. This repository explains how the documents fit together and includes a short sample of how they are written.

## How the system is put together

The doctrine is a set of owned documents, not one mega-prompt. Each file owns a domain. A router decides what to read for the current task, so a song build does not drag the whole system into context, and a later document does not quietly overwrite an earlier decision. Navigation files point; they do not make the rules.

It groups into a few layers:

**Index and router.** An index and a short quick-reference map the task to the smallest useful reads. The router is the runtime: command handling, build order, and how conflicts between documents get resolved.

**Identity and soul.** This is the creative center. One file owns creator authority — what Devan wants the record to feel like, and the fact that he is the first listener the song has to satisfy. Another owns identity locks and how a song is allowed to stand in relation to him without becoming literal autobiography. Standing temperament, practical expression, and genre permissions sit in supporting files. Each artist then has a consolidated profile (Stillwater Pace, Protest V, and the third lane) that the router selects when that artist is the one making the record.

**Craft, production, and sound language.** Craft owns writing: stakes, compression, hooks, delivery, and how a lyric is built. Sound language owns the audible world: carriers, movement, vocal architecture, and how instructions are phrased for the model that generates audio. Production owns the final output contract — how a finished build is packaged and checked before it is generated.

**Catchiness, access, and catalog balance.** Separate from raw craft, one file is about making a song catchy and memorable. Another is about listener entry and replay strength: can someone get in, and will they want to hear it again. A catalog-balance file watches a batch or a set so the library does not lean too hard in one direction.

**Intake, planning, and build.** Originals start from Devan's concept. Blueprint work starts from a donor or reference, with a strict intake protocol for what may be used and how closely. Planning happens as song cards or fuller skeletons. Build doctrine takes a planned or direct request and turns it into a finished generation, along one of those paths.

**Guardrails and evidence.** A form-variety file refuses a default song shape. Taste evidence records what Devan actually keeps and listens to, and it is used as a tiebreaker, not as a genre quota. A small working note tracks how a catalog-mix reading is being applied.

The working loop is always the same: Devan sets the concept and the constraints, the system assembles only the doctrine it needs, AI generates, and he decides what survives.

## Document map

These are the active top-level doctrine files. Purpose only — not the rules themselves. Sizes are of the private source files.

| File | Purpose | Size |
|---|---|---|
| `Doctrine_Index.md` | Shared navigation: task reading maps, failure routing, and the ownership directory | 32 KB |
| `Quick_Reference.md` | Shortest navigation path: pull lists, a where-is-it table, and a glossary of pointers. Owns no rules | 18 KB |
| `Router_Session.md` | Runtime router: commands, build orders, conflict priority, and session reset | 100 KB |
| `Soul_Profile.md` | Creator authority, desired experience, and the creator-first self-listener law | 74 KB |
| `Identity_Doctrine.md` | Identity locks, fictionalization bounds, and how artist identity is protected in a build | 84 KB |
| `Artist_Temperament_Canon.md` | Standing temperament and background for each artist; colors delivery, not lyric content | 6 KB |
| `Artist_Personality_Bible.md` | Comparison support for practical expression and same-topic translation across artists | 70 KB |
| `Artist_Genre_Assignments.md` | Genre permissions and assignments per artist | 9 KB |
| `SP.md` | Consolidated Stillwater Pace profile | 110 KB |
| `PV.md` | Consolidated Protest V profile | 149 KB |
| `AV.md` | Consolidated profile for the third, more limited artist lane | 86 KB |
| `Craft_Doctrine.md` | Universal writing craft: stakes, compression, lyric delivery, hooks, and line work | 157 KB |
| `Production_Doctrine.md` | Final output contract, title and field rules, and generation-time checks | 190 KB |
| `Sound_Language_Doctrine.md` | Sonic world, cues, vocal architecture, and pronunciation-safe language | 113 KB |
| `Catchiness_Doctrine.md` | Hook, repetition, and catchiness technique, plus the pre-delivery catchiness check | 44 KB |
| `Listener_Access_and_Replay_Strength.md` | Repair-first review of listener entry and replay strength | 26 KB |
| `Catalog_Balance_Doctrine.md` | Macro balance across a batch or set | 35 KB |
| `Blueprint_Intake_Protocol.md` | Donor/reference intake, rights and confidence, and how much of a source may be used | 84 KB |
| `Skeleton_Workflow.md` | Song-card and full-skeleton planning, batch checks, and the path from plan to build | 74 KB |
| `Build_Doctrine.md` | Build paths after routing: originals, blueprints, and the causality of a song | 134 KB |
| `Form_Variety_Doctrine.md` | Per-song form selection; no default house arrangement | 5 KB |
| `Taste_Evidence.md` | What Devan listens to and keeps; a tiebreaker, not a routing rule | 36 KB |
| `Set_Status_and_AV_Cap.md` | Working note on how a catalog-mix reading is being applied; not a rule owner | 2 KB |

## Sample

[`samples/Form_Variety_Doctrine.md`](samples/Form_Variety_Doctrine.md) is a short excerpt on form. It shows the refusal of a default verse/chorus template, and how a menu of shapes is compared per song.

The rest of the system — artist profiles, craft, production, sound language, intake, and the router — stays private.

## Related work

- [divinemisprint.netlify.app](https://divinemisprint.netlify.app) — the music
- [Iris](https://github.com/Protesttables/iris) — desktop studio for releases, clips, captions, and schedule
- [Iris for Android](https://github.com/Protesttables/iris-android) — offline local player
