# question-papers-vault-moodle

## Moodle question bank categories

The `question_bank_categories` directory contains category-only Moodle XML files for
NEET (UG), JEE Main, JEE Advanced, and WBJEE. NEET (UG) and JEE Main use
English, Bengali, and Hindi; JEE Advanced uses English and Hindi; WBJEE uses
English and Bengali. NEET phase folders are labeled as Phase I or Phase II.
JEE Advanced and WBJEE categories include each paper's filename (without its
extension) between the year and language. JEE Main categories include the exam
date and available shift (Shift 1 or Shift 2) between the year and language.
The files create categories under `$module$/top/Previous Year Question Papers`
and do not include question content.

## Migrating existing extraction output

To re-home checkpointed XML outputs after reorganizing
`question-papers-vault`, preview the migration first:

```bash
python scripts/migrate_existing_extraction_outputs.py \
  --source-root ../question-papers-vault \
  --output-root .
```

Apply it only after reviewing the preview:

```bash
python scripts/migrate_existing_extraction_outputs.py \
  --source-root ../question-papers-vault \
  --output-root . \
  --apply
```

The script matches source PDFs by SHA-256, copies completed checkpointed
outputs and batch data to the new source-relative paths, updates their Moodle
category markers, and rebuilds combined XML. Original files remain in their
old locations. Outputs changed after their checkpoint are skipped by default.

If you have reviewed a changed XML and want to adopt its current contents, you
can explicitly select its checkpoint manifests. Preview first:

```bash
python scripts/migrate_existing_extraction_outputs.py \
  --source-root ../question-papers-vault \
  --output-root . \
  --accept-changed-checkpoints \
  neet_ug/2015_PII/NEET_UG_2015_Phase_II_neet_ug_english_hindi.extract.json \
  neet_ug/2016_PI/NEET_UG_2016_Phase_I_neet_ug_english_bengali.extract.json \
  neet_ug/2016_PI/NEET_UG_2016_Phase_I_neet_ug_english_hindi.extract.json
```

Add `--apply` to perform the selected migration. The migrated XML receives the
new category and the migrated checkpoint hash is updated to match that XML.
Original XML and checkpoint files remain unchanged, so use this only when the
current XML contents are authoritative.

Pre-checkpoint NEET UG XMLs can be migrated separately. Preview all legacy
years first:

```bash
python scripts/migrate_existing_extraction_outputs.py \
  --source-root ../question-papers-vault \
  --output-root . \
  --legacy-years all
```

Add `--apply` after reviewing the preview. This mode matches legacy filenames
to source PDF stems, updates category markers, and rebuilds combined XML. It
copies only question-bearing language outputs; category-only placeholder XMLs
and outputs already migrated are skipped. Original files remain in their old
locations, and no extraction checkpoint is created, so these legacy outputs
cannot be continued with `extract --resume`. Use specific four-digit years
instead of `all` to limit the migration. The checkpointed migration remains
the default when `--legacy-years` is omitted. Continue checkpointed runs with
the same extraction settings (including `--mode agent` for checkpoints created
by the agent backend).

## NEET previous-paper grading correction

The 2026-11-30 correction sets the Moodle retry penalty to zero and changes
zero-fraction distractors to -25 for single-choice NEET previous-paper
questions with at least one marked correct answer. Positive fractions remain
unchanged. The one question without a marked answer retains zero fractions
until its answer key is reviewed. This does not verify the extracted questions,
keys, or historical paper rules, and does not apply to NCERT Exemplar XML.

The [migration audit](previous-year-question-bank/neet-ug/neet-grading-migration-20261130.json)
records before/after hashes for the final and checkpoint batch XMLs. The 17
affected completed checkpoints record the transformation and updated final
hash; original AI response files remain unchanged. The audit identifies the
verified original backup in the session workspace: copy that archive to durable
storage before the workspace is removed. Review the exceptional answer keys and
the paper-specific grading before importing.

## NCERT Exemplar retry penalty correction

The 2026-11-30 [Exemplar penalty audit](ncert-exemplar-question-bank/exemplar-penalty-migration-20261130.json)
records setting Moodle retry penalties to zero in final and checkpoint batch
XMLs. Answer fractions and question types were not changed. Completed
checkpoint hashes were updated, and the original AI responses remain unchanged.
The audit identifies the verified pre-correction backup in the session
workspace; copy it to durable storage before the workspace is removed. This
does not change questions already imported into Moodle.

## Bloom tag removal

The 2026-11-30 [tag removal audit](blooms-tag-removal-20261130.json) records
the removal of `blooms:*` tags from final and checkpoint batch XMLs. Completed
checkpoint hashes were updated, with the transformation recorded in each
checkpoint. For NEET previous-paper outputs, this occurred after the grading
correction above. For NCERT Exemplar outputs, it occurred before the penalty
correction above; its recorded after-hashes therefore describe the earlier state.
Original AI response files remain unchanged and can still contain these tags.
The audit identifies the verified pre-removal backup in the session workspace;
copy it to durable storage before the workspace is removed. Existing Moodle
imports are not changed by this migration.

## Tag normalization

The 2026-11-30 [tag normalization audit](tag-normalization-20261130.json)
records kebab-case tag changes in final and checkpoint batch XMLs. Legacy
single-choice labels use `typology:standard-mcq` as a broad fallback for these
existing question banks; it is not a question-generation catalog type. Legacy
`numerical` MCQs use `typology:calculation-mcq`, including questions asking
for a count. Multi-response and matching formats retain distinct typologies.
The audit lists questions with missing or ambiguous legacy typologies under
`typology_review`; those labels were not guessed.

The audit's before-hashes follow the earlier corrections above. Those audits'
after-hashes describe intermediate states. Completed checkpoint hashes and
migration histories were updated; original AI responses and Moodle imports
remain unchanged. The verified pre-normalization backup is in the session
workspace as recorded in the audit; copy it to durable storage before the
workspace is removed.
