# Menu Allergen Tagger

## Run
    python tagger.py menu.csv          # Python 3.8+, no packages needed
Set `GEMINI_API_KEY` first to turn on the AI check (Windows PowerShell: `$env:GEMINI_API_KEY="YOUR_KEY"`).
`GEMINI_MODEL` changes the model. Output: `tags.csv`, `review_list.csv`, and a summary.

In Google Colab: upload `tagger.py` and `menu.csv`, set `GEMINI_API_KEY`, then `!python tagger.py menu.csv`.

## How it works
1. Keyword rules (English and Hindi words) find allergens, egg and meat.
2. The AI model tags the same dishes in batches of 20.
3. If either finds an allergen, it is flagged. A dish goes to review on any disagreement, AI doubt,
   invalid or missing AI answer, short description, or a word that can hide ingredients.
4. A dish in review never gets a published "no"; those cells are left empty.

## Assumptions
Peanuts count as nuts; coconut does not. Price is not used.

## Limits
Word lists are incomplete, and an auto-approved dish can still be wrong if rules and AI both miss
something. Allergens not named on the menu (cooking oil, shared fryers, thickeners) cannot be detected.
Accuracy has not been measured against human labels.

## Design note (50,000 new dishes a week)
- Tag only new or edited dishes, in batches, with cached results and retries.
- Rules first, AI second, people last; unsure dishes stay hidden from allergen-free filters until checked.
- Ask restaurants to declare ingredients, especially for vague dishes.
- Have people label a random weekly sample, including auto-approved dishes.
- Track missed-allergen rate separately for nuts, dairy and gluten, with a release limit for each.
- Turn complaints and reviewer corrections into tests, re-run before any rule or model change.
