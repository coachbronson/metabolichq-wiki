---
title: Nutrition (food diary and macros)
summary: Macro rules, targets, calories opt-in, food diary layout, whole-food %, electrolytes, macro calculator, recipes
updated: 2026-12-02
sources: ["#1639", "#1653", "#1564", "#981", CHANGELOG 2026-11-24, notes, CHANGELOG, "#355", "#356", "#335", "#666", "#858", "#1447", "#1296", "v8.101.0", CHANGELOG 2026-11-28, CHANGELOG 2026-11-29]
---

# Nutrition

Shipped as major version 4.0. Included in the base membership; partner coaches get it at the same time.

## Macro rules

- Track and target **protein, fat and total carbs** only (total carbs for everyone; previously net carbs). No fiber,
  no alcohol.
- Targets are one number each: protein **≥**, fat **≤**, carbs **≤**. Within 5% either way = on target; >5%
  below/above = below/above, shown in 508-compliant colors. **Fat and total carbs are limits** (his rule, #1296):
  under the limit (or within 5%) the client's screens show a green "✓ On track"; only over warns. The saved status
  is unchanged, so Signals and the portal read the same values (CHANGELOG 2026-11-28).
- **Calories off by default.** Client opts in under Settings; the coach can turn it on/off per client in the portal.
  Reports are macros in grams as eaten — never calories unless opted in, never macro ratios by calorie.
- When calories are on, macros set the calorie target. Want a different calorie target? Suggest a macro change (lower →
  reduce total carbs; higher → increase protein). Changed macros stay lightly colored with the +/− change shown to the
  left of the box; undo back to the last saved targets.
- Coach sets targets; the client edits only if allowed (Space settings default).
- Body weight lives only in [Biometrics](biometrics-and-signals.md).
- Nutrition achievements never reward under-eating; nothing awarded for weight loss.

## Food diary

- Date selector like Workouts; at least 7 days ahead. No meals: one list of food per day.
- Day ☰ menu: copy day to today (past days), copy, paste on another day.
- **The page is a totals card plus the food log** (owner's call, Nov 29, modelled on Cronometer; #1447, PR #1449).
  A floating **+** slides up the **Add to today** sheet (Search · Frequent · Favorites · Recipes · Quick add, and
  Scan; opens on Frequent); after each add the sheet closes and the page is back at the top. Home's + Add food opens
  it too (previously Add food sat at the top of the diary, #1296 part 2; before that, search sat on the diary).
- Compact log: each food's name and amount on one line, its numbers (P · F · C · Na · K · Mg) on the next; the
  whole row opens the food. Add-panel lists are plain line-separated rows (#1447, CHANGELOG 2026-11-29).
- Totals card: macros with progress bars, then a second slide, **Electrolytes** (sodium, potassium, magnesium in mg).
  **Water is always the last row of the food log**, shown as a count (+/− for the client, read-only for the coach);
  no water target (#1447; previously water sat on a Hydration slide).
- "Food diary" is called **Nutrition** in the menu and Help (#1296, CHANGELOG 2026-11-28).
- ‹ Back from a food returns to the day on screen, however the day was changed (‹ ›, Today, the calendar, Copy day
  to today) (#666 fixed Nov 24 by #981; previously it could land on an earlier day and log the next food there).
- **Scan** asks the phone for a 1080p camera stream and continuous autofocus (where the phone allows it), so small
  barcode labels read; no zoom or tap to focus (his call, Dec 1; #1639, PR #1641).
- Home's Nutrition tile says **Carbs (t)** so it fits on one line (#1653).
- Imported reported intake (a coach's history import) shows as Imported, read-only, and doesn't count toward food
  logging streaks (#1564; see [Importing client history](client-history-import.md)).
- Food data: USDA and FatSecret APIs; 7-day search cache (revisit once usage is known).

## Whole-food %

- Unique to MetabolicHQ. Branded foods that are really one plain food (e.g. plain chicken legs) count as whole.
- Processed meats (bacon, sausage, deli meat, hot dogs) and cheese do **not** count.
- Quick adds have a Whole food checkbox and an optional Amount (g) box (amount needed to count).
- Coaches see a tag on foods a client marked whole themselves. The Whole foods search tab shows only whole foods.

## Macro calculator

Coach Bronson's Macro Calculator v3.0 (from Cognito Forms) is built into Nutrition → Targets and the portal (v4.2):
goal, body weight and body fat from Biometrics, activity level, total-carbs slider; protein ≥ lean mass (×1.25 to
gain), fat ≤ lean mass + activity (×0.75 for fat loss); warns under 70 g fat.

## Recipes (#356, done Nov 29, v8.101.0)

- Clients build recipes from foods with servings, see per-serving protein, fat and carbs (calories if on) and
  whole-food %, save, edit, duplicate and delete them, log a whole recipe or a portion, find them on the Recipes tab
  of Add to today, and favorite them (#356, PR #1398).
- Recipes are the client's own: coaches see only the logged diary entries. Favorite foods are also left out of the
  coach's data export (#356). A how-to video for recipes was added (PR #1469).

## Planned

Recipe and history import from other nutrition apps (#355, medium), meal-photo AI logging (#335),
recipe grabber from an image (#357). Once recipes exist: license cookbook authors' recipes (#333; usage metric vs flat
fee undecided). Diet presets (keto, carnivore, low carb, high protein, balanced) that fill in starting macro
targets, still adjustable by hand (#858, medium). Oxalate add-on (#477): see [Client add-ons](client-add-ons.md).

## Known bugs

- None open in this area (#666 fixed Nov 24, above).

## Related

[Coaching methods](../business/coaching-methods.md) · [Biometrics and signals](biometrics-and-signals.md)
