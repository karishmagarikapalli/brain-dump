# Personal Food OS — Product Specification
Status: Draft v0.1 | Date: 2026-12-22

## 1. Vision
Build a personal, interactive food and meal-prep workspace that works on its own and can integrate with the user's other personal projects. Connect ingredients, recipes, pantry inventory, nutrition estimates, meal plans, batch prep, and optional food logging. This is an experimentation playground, not merely a calorie tracker or static meal planner.

## 2. Principles
- Experimentation first: fork plans, swap ingredients, adjust ratios/servings, compare outcomes.
- Low-friction: one-person household, one main weekly prep session, minimal weekday effort.
- Composable reusable entities: ingredients, recipes, components, meals, plans, prep tasks.
- Transparent nutrition calculations with units, sources, assumptions, confidence, and visible missing data.
- Personal, not prescriptive: no guilt, streak pressure, forced calorie targets, or compliance scores.
- Integration-ready: stable IDs, versioned API, webhooks, import/export.
- User-owned data: portable exports and deletion controls.
- Safe batch-prep storage/cooling/freezing/reheating guidance.

## 3. Editable initial preferences
Savory breakfasts/drinks; South Asian-friendly flavors but open to other cuisines; eats meat, fish, eggs, dairy; avoids beef; dislikes drinking plain milk; wants protein-, fiber-, and micronutrient-dense variety; minimal weekday chopping/cooking; interested in a configurable cooked "human kibble" base of legumes, grains, vegetables, seeds paired with separate proteins and sauces; ingredients of interest include beans, lentils, rice, quinoa, barley, ragi, amaranth, vegetables, chia, flax, pumpkin seeds. All preferences, exclusions, pantry contents, targets, and household size must be editable, not hard-coded. Health context is opt-in/user-controlled; never infer diagnoses or make treatment claims.

## 4. Goals / non-goals
Goals: create/edit/duplicate/compare plans; compose recipes from reusable ingredients/sub-recipes; model batch yield and portions; generate grocery lists net of pantry stock; generate parallelizable Sunday prep schedules; estimate nutrition at ingredient/recipe/serving/meal/day levels; optional food log; substitutions; storage tracking; structured import/export; API access.
Non-goals for v1: diagnosis/treatment/supplement prescribing, clinical-grade analysis, social network, auto grocery checkout, mandatory calorie counting or weight-loss workflow.

## 5. Core journeys
A. Weekly plan: choose week/servings, start or duplicate plan, assign meals/drinks, reuse base/protein/sauce/topping components, inspect nutrition, swap and compare, save as a fork.
B. Sunday prep: generate session, consolidate groceries, subtract pantry stock, order and parallelize tasks, portion batches, assign fridge/freezer locations, record dates, create weekday assembly instructions.
C. Human-kibble lab: start from configurable legumes/grains/vegetables/seeds, change ingredients/ratios/method/batch size, inspect cooked yield/portions/cost/nutrition, pair proteins/sauces, save variants.
D. Low-friction food log: select saved meal or free-text quick capture, record partial/custom portion, reconcile later, show trends only with adequate data and uncertainty.
E. Integrations: external projects request domain data as JSON via authenticated versioned API; write via API/import; optional webhooks on changes.

## 6. Functional requirements
### Dashboard
Current plan, next meal, next prep session, open tasks, recent experiments, quick actions, optional low-stock notices; configurable widgets.
### Ingredient catalog
Stable ID, canonical name, aliases, category, default/supported units, raw/cooked state, edible portion, nutrition per explicit basis, source/source ID/retrieval date/confidence, optional brand, user notes/preferences. Do not merge materially different forms (e.g. dry/cooked beans, fortified/unfortified).
### Recipe/component builder
Quantities, units, preparation state, instructions, timers, equipment, prep/cook/active time, yield grams/portions, scaling, tags/cuisine, storage/reheat notes, nested components, versioning/forking. Unknown nutrient values stay visibly unknown.
### Meal planner
Calendar/list, drag-drop, meal slots, repeating meals, leftovers, templates, flexible portions, daily/weekly nutrition, pantry-aware swaps, no compliance score.
### Pantry/inventory
Quantity/unit/location, optional best-by date, pantry/fridge/freezer/prepped states, confirmed deductions only, partial consumption/manual correction, optional inventory (app remains useful without perfect tracking).
### Batch prep/food safety
Generate prep session; group by ingredient/equipment/method; show dependencies and parallel tasks; portion/container assignment; prep date/storage destination; conservative authoritative food-safety guidance. Do not invent precise shelf lives for arbitrary mixed foods; prompt freezing portions intended for later in week.
### Nutrition engine
Explicit quantity conversions; calories, protein, carbs, fiber, fat, saturated fat, sodium, selected micronutrients; missing data not zero; source provenance and calculation version; optional user-configured targets; ranges/confidence for incomplete data; inspectable calculation; informational only, not medical advice.
### Experimentation
What-if ingredient/ratio changes; compare yield, cost, nutrition, prep time, ingredient count; save as new version; record taste, texture, satiety, convenience, repeat/skip notes.
### Grocery lists
Consolidate recipe quantities; normalize compatible units while retaining originals; group by store section; subtract confirmed stock; manual additions/check-off; export text/CSV/JSON.
### Integrations
Versioned REST/JSON API, JSON/CSV import/export, stable IDs, webhooks for recipe/plan/prep/inventory events; future nutrition databases, grocery, calendar, reminders, automations. Core app must not depend on integrations.

## 7. Information architecture
Home, Plan, Recipes, Build (experiments), Prep, Pantry, Groceries, Nutrition, Integrations, Settings.

## 8. Domain model
UserProfile; DietaryRule; Ingredient; IngredientNutrition; IngredientAlias; Recipe; RecipeVersion; RecipeIngredient; RecipeStep; RecipeYield; Meal; MealPlan; MealPlanEntry; PrepSession; PrepTask; PreparedBatch; InventoryItem; GroceryList; GroceryListItem; FoodLogEntry; Experiment; Integration; WebhookSubscription. Use immutable/stable IDs and timestamps. Separate recipe definitions, inventory quantities, and actual consumption.

## 9. Architecture
Responsive web app/installable PWA; modular monolith with clear domain boundaries; backend API separate from UI; relational database; background-job boundary for imports/lookups/reminders/webhooks; portable file exports; private single-user deployment first. Do not lock stack in spec: choose based on broader project ecosystem and self-host/local-development preferences. Integrations must call domain APIs, never write directly to DB tables.

## 10. API sketch
GET/POST /api/v1/ingredients
GET/POST /api/v1/recipes
GET/PUT /api/v1/recipes/{recipeId}/versions/{versionId}
POST /api/v1/recipes/{recipeId}/estimate
GET/POST /api/v1/meal-plans
POST /api/v1/meal-plans/{planId}/entries
POST /api/v1/meal-plans/{planId}/grocery-list
POST /api/v1/prep-sessions
POST /api/v1/prep-sessions/{sessionId}/complete
GET/POST /api/v1/pantry/items
POST /api/v1/food-log
GET /api/v1/exports/{resource}
POST /api/v1/imports
Events: ingredient.updated, recipe.created, recipe.version.created, meal-plan.updated, grocery-list.generated, prep-session.completed, inventory.changed, food-log.created.

## 11. UX
Fast search/quick add, inline quantity/portion edits, unit-aware raw/cooked states, immediate recalculation where feasible, autosave/status, undo, fork instead of overwrite, keyboard-friendly desktop, mobile kitchen mode with large targets and screen-awake option, optional timers/reminders, no pressure gamification.

## 12. Privacy/security
Private by default; encrypted transport; protect secrets; scoped revocable integration tokens; food/nutrition logs never public by default; full export/deletion; audit metadata for external writes; collect only necessary data.

## 13. MVP and acceptance
MVP 1: ingredient catalog with manual nutrition; recipe/component builder with scaling/yield; weekly planner; grocery generator; Sunday prep checklist; basic nutrition with provenance/missing-data warnings; private persistence; JSON import/export.
Acceptance: create/scale multi-component batch recipe; build seven-day plan; consolidate groceries; mark pantry stock and recalculate; execute prep checklist on phone; inspect nutrition math; export/re-import without losing stable IDs.
MVP 2: pantry/prepared batches, recipe comparisons, quick food log, prep history, API v1/webhooks, optional calendar/reminders.
Later: nutrition DB/barcode, grocery integrations, advanced recommendations, shared household, cost/variety/waste analytics.

## 14. Success measures
Time to create plan, grocery list, prep; component reuse; successful experiments saved; opt-in waste/forgotten-prep trends; export/import reliability; connected-project API usage. Measure usefulness, not dietary compliance.

## 15. Open decisions
Frontend/backend stack; local-first vs hosted; hosting/auth; nutrition source and licensing; visibility of targets; personal vs multi-user; first project to consume API.

## 16. Seed demo: Human Kibble
Configurable cooked base of beans/lentils, grains, vegetables, seeds; separate chicken/fish/tofu/eggs or other proteins; sauces/toppings; optional savory smoothie/chaas breakfast; one-person weekly plan; Sunday prep; grocery list net of pantry; fridge/freezer portion dates; nutrition for base and complete assembled meal. Never hard-code a single bean/grain recipe.

## 17. First build recommendation
Start with recipe/component builder + weekly planner + grocery list + prep checklist. Add deeper nutrition and integrations after core data flows work, while preserving API/export contracts from the beginning.
