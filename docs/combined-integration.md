# Combined integration: proposal

**State: updated on 2026-12-27. Nothing here is merged into `main`, promoted or in the standard application.** It covers the ranking corrections, the encounter evidence, the ability tables, screenshot import, the automatic class choice and the new Team header and Settings.

I tested the first version (`af56b2c`, catalog `1755d3e8`) in the review application. There, Automatic could pick a class with a worse team than before. The correction is now part of this proposal, and the review application may be replaced once the integration checks pass.

| | Value |
| --- | --- |
| Code | `engineering/combined-candidate`, on top of `main` `23a1752` |
| Catalog | `pipeline/out/societte-condition/candidate-societte-condition.sqlite`, `60338ac5a97cb9d9fade218b62440e4d80b86f88c0b415dda815a142b245402e`. It differs from the tested `1755d3e8` in one entry: Societte's dispel needs Foxflame on the foe |
| Compared with | The approved catalog `e92f3ae9` and the program of `main` |
| Recognizer | Candidate 7, freeze `13a80574`, unchanged |

## What each part does

| Part | Source | What a player notices | Own validation |
| --- | --- | --- | --- |
| Dispels | [ranking-corrections.md](ranking-corrections.md) | 118 more character and class skills count as dispels. In Luminiera Credo Omega 74 of 76 tested teams have enough, before 25 | Each new skill read against its text, wording tests, exact search |
| Immunities | Same | Petrified no longer helps to pass a check of a foe that is immune to it. Fewer teams pass in Atum and Yggdrasil Arbos Omega | Sources of nine raids, tests for confirmed, varying and unknown |
| Fate Episodes | Same | Three skills no longer get credit for debuffs nobody can confirm. No team changes | One test per skill |
| Encounter evidence | [encounter-needs.md](encounter-needs.md) | The explanations I tested, with level and weapon requirements respected. No team changes | Teams identical with and without it |
| Ability tables | [ability-table-integration.md](ability-table-integration.md) | 1,175 more records, 116 of them new to the catalog. Yngwie, Lecia and Cidala no longer mix their two styles | Teams identical, each Proven Team change explained |
| Automatic class choice | [automatic-choice-handover.md](automatic-choice-handover.md) | Better teams, and some where there was none. See below | Exact comparison with a search without limits, tests that fail without it |
| Team header and Settings | [presentation-mapping.md](presentation-mapping.md) | One header height, Settings in its own window | UI/UX Engineering's checks in the review build |
| Screenshot import | [screenshot-import.md](screenshot-import.md) | Import in my own application | The accepted qualification of Candidate 7 |

## Combined impact

366 requests with invented Inventories over the 19 supported raids:

- 157 teams change, exactly those of the ranking corrections. Evidence, ability tables and the class choice add none here.
- 66 answers rank higher than on `main`, all in Luminiera Credo Omega. 34 rank lower, 24 in Yggdrasil Arbos Omega and 10 in Atum, all because of the corrected immunities. In 8 Atum answers two abilities get the name of the right style or form.
- The merged program with the approved catalog gives the same answers as `main`. That was checked before the class choice joined, which does change answers on both catalogs.
- 3 requests get a team that had none, all with Charge Attack: Yggdrasil Arbos Omega, Yggdrasil and Godsworn Alexiel. None loses its team.
- **Proven Teams:** the members of all 139 are the same. The score or the reasoning of 115 changes, mostly in the sixth digit and by 15% at most. In 13 teams the suggested replacements differ, and in 9 the list of covered needs. The cause is the corrected styles of the three characters.
- **Two interactions** appear only in the combination: Cidala's first skill counts as a dispel, and five skills of Yngwie and Cidala show the evidence of the right style.
- **Speed:** see the qualification under Checks.
- **Size:** the catalog grows from 16.5 to 18.8 MB, the application by about 392 MB for the recognizer.

## Automatic class choice

**The problem was a regression in results with an older cause.** The new dispels triggered it. The program compared classes with only 20 characters, those with the most kinds of tools, and counted dispels even where the raid asks for none. It also tried only the first choice of selectable weapon skills. `main` has both limits.

**My earlier statement that the dispels alone lower no rank was wrong.** It held for the 366 requests and not in general. In 300 requests for Tiamat Aura Omega, 2 ranked lower.

Now every useful character counts, only tools that the raid and strategy read are compared, and a search without a team tries other weapon skills. On 945 requests over seven raids, and the same 21 cases with every SSR item:

| Compared with | Higher | Lower | New teams |
| --- | --- | --- | --- |
| The first version, 945 | 2 | 0 | 3 |
| The first version, every SSR item | 7 | 0 | 0 |
| `main` with the approved catalog, 945 | 89 | 10 | 1, none lost |
| `main` with the approved catalog, every SSR item | 8 | 0 | 0 |

### The 10 lower answers

I checked each against the approved catalog. All 10 come from the corrected immunities, 7 in Yggdrasil Arbos Omega and 3 in Atum.

- Both raids' pages say the foe is immune to Petrified. The approved catalog doesn't record that, so `main` counts it as a useful debuff.
- Every one of the 10 teams from `main` has such a skill in its front line: Enyo or Vira in Yggdrasil Arbos Omega, Troue in Atum.
- With only the immunities taken out of the new catalog, the new program gives `main`'s rank, front line and class again in all 10.

So `main` overrated these teams, and the new answers aren't worse. The same test on the 34 lower answers of the 366 gives exactly `main`'s teams in all 34.

### The answer with 7% less ATK

With every SSR item, Tiamat Aura Omega with Charge Attack now gets Wizard Origin instead of Rising Force. The estimated ATK falls from 1.98 to 1.84 billion, HP from 14,600 to 14,100.

SIERO compares teams in this order: requirements met, hits, useful tools, attack support, contributing members, the strategy's own support, protection and healing, strategy depth, charge bar or split of support, and only then ATK and HP. **Both teams are equal in the first nine places**, so nothing the raid asks for is lost or gained. ATK would decide here, but only among the classes that were searched.

1,309 combinations of class and skills are possible in this case. A forecast orders them and 12 are searched in full. It predicts the first nine places and not ATK, so among equals the one with the most ATK can be left out. Choosing Rising Force by hand still gives the stronger team, and the answer says that not every combination was tried.

This limit isn't new. Before the correction, 5 of 42 answers with the new catalog and 7 of 42 with the approved one had up to 15.7% less ATK than another class at the same rank. It stays as it is for this integration, because no further search work is planned.

## Checks

| Check | Result |
| --- | --- |
| Engine tests with every needed input | 293 pass, 1 fails |
| Pipeline tests | 201 pass |
| Interface wording check | 0 pending. The 321 teams of the 366 requests also show four conditions with two elements, such as water or dark, that its list doesn't know. The same on `main` |
| The 366 requests on the final program and catalog | The same teams as before the merge and the change to Societte's entry |
| Needs against ranking checks | In the sample of [encounter-needs.md](encounter-needs.md) 2 of 54 differ, both in one Atum request. Before 5 |
| Items against the recognizer's catalog | 1,030 characters, 2,996 weapons and 429 summons identical in ID, rarity, element, highest uncap and name |

The failing test, `weapon_skills_raise_the_damage_cap_by_at_most_20_percent`, is a documented discrepancy and fails on `main` as well. An earlier run on `main` reported 7 failures. The other 6 only lacked local files: 3 the catalog in its usual place, 2 the reference inputs of P4 and 1 the setting for a version 9 catalog. With them they pass. None is a defect.

**Reused, not repeated:** the recognition qualification, the Inventory and account upgrade checks of Stage 2, and my practical test of the explanations.

**In the review application, on commit `02d8ee2` with catalog `60338ac5`:** the checks of Inventory (16), weapon skills (13), account (10) and import (6) pass, and the pages of three raids show no errors. On a disposable copy of the review data, the Tiamat Aura Omega case that got worse has its earlier class and rank again.

### Speed qualification

**Passed on 2026-12-27, on commit `02d8ee2` with catalog `60338ac5`.** `main` with the approved catalog and the candidate ran in turn, each twice, with three minutes of rest before every run. Each run asks the 21 cases (seven raids, three strategies) three times. The computer was on mains power, with the browser, ChatGPT and SIERO closed.

| Every SSR item, class and support picked | Limit | `main` | Candidate |
| --- | --- | --- | --- |
| 95th percentile, Celeste Charge Attack included | 1,000 ms | 903 and 910 ms | **716 and 722 ms** |
| Median | | 650 and 652 ms | 600 and 607 ms |
| Celeste Charge Attack, median | 1,800 ms | 1,492 and 1,485 ms | 1,484 and 1,485 ms |
| Slowest single answer, the same case | | 1,530 and 1,507 ms | 1,497 and 1,519 ms |

| 95th percentile, class set | Limit | `main` | Candidate |
| --- | --- | --- | --- |
| Every SSR item | 250 ms | 163 and 168 ms | 169 and 171 ms |
| Mixed Inventory | 100 ms | 59 and 59 ms | 61 and 65 ms |

- **Exception:** Celeste Charge Attack stays over one second in both programs. It's the documented exception and counts in the percentile.
- **Conditions:** a small background service of Codex (38 MB) kept running. `main` was 4 to 9% slower than on 2026-12-26 (834 and 876 ms).
- **Earlier runs over the limit:** on the same day `main` and the first version took 1,088 to 1,152 ms with other programs open or during a build. In quiet conditions `main` is under the limit. So the conditions are the likely cause, but I haven't identified the exact one.

## Dependencies

- **Program and catalog belong together.** The program of `main` reads the new catalog, but ignores the immunities and the explanations.
- **`main` lacks the Societte correction in the catalog builder.** A catalog built from `main` would bring her old Foxflame back. The merge includes the fix.
- **New tables:** the catalog gets five additional tables. The schema version stays 9, because nothing reads them yet.
- **Import** depends on none of the other parts and can be left out. Since its approval any standard build includes it, so none should be built before this proposal is decided.

## Remaining limitations

- Teams were compared with invented Inventories, not with my own.
- An ability that brings a dispel, a hit or a debuff isn't a promise that it is ready in time. The practical side, Full Auto included, is recorded as future work.
- Automatic can miss a class with more ATK at the same rank, as shown above.
- **Damage caps:** they don't influence the ranking, and the total in Details can be too high because the 20% limit for weapon skills isn't applied. The failing test stays until that is corrected.
- In 4 of the 19 supported raids the explanation and the ranking check can still disagree. In Atum and Yggdrasil Arbos Omega (17 of 116 teams) the explanation knows more debuffs than the ranking counts. In Leviathan Mare Omega and Celeste Ater Omega the check accepts charge or normal attacks, which the explanation can't count.
- `3040587000:skill:1` still gets credit for a charge attack boost that needs a Fate Episode.
- The ability tables make the record complete. The engine doesn't evaluate alternate sets yet.
- The two new sentences for immune and unconfirmed debuffs are on no screen yet. The requirements window has its own.

**Import:** on my 11 pages 88 of 92 SSR items matched, none was wrong and 4 were left to me. That is one account, not a general accuracy.

- The right item was among the suggestions for 3 of those 4, below the target of 95%.
- Six-star items and recolored weapons side by side have no independent test.
- It reads SSR lists in English only. R and SR items are added by hand.
- It hasn't run in the standard application with the real Inventory.
- There is no "undo this import". Going back needs a backup, which also loses later edits.
- **No feature gate yet.** Any build with a recognizer folder beside it offers import. The gate is required before any public build. It doesn't block the private one, whose approval is recorded.
- Qualification with independent players remains mandatory before the public alpha.

## Steps

1. Build the review application from the final commit and catalog, run the interface and import checks, replace the review application if they pass, and let me test it.
2. Run the speed qualification on the same commit.
3. After my decision, merge into `main` and promote the catalog. Keep `e92f3ae9` and its record for going back.
4. Back up the player file, the account settings and the recognition feedback from a normal terminal, and verify the copy.
5. Keep the current standard application, build the new one, and check its files without starting it. I start it first.

**Going back:** the previous application together with its catalog. The player file stays at version 4, so it opens in both. Imported items stay in the Inventory unless the backup is restored.

## Decisions

Given: the full class choice correction joins this candidate, and the review application is replaced after successful checks.

Needed after the test, each on its own:

1. Merge `engineering/combined-candidate` into `main`.
2. Promote catalog `60338ac5`, the new tables included.
3. Replace the standard application, with import.

Can wait:

4. Correct the charge attack boost of `3040587000:skill:1` the same way, in the next candidate. Recommended.

Import itself is approved for private use. The web showcase stays undecided.
