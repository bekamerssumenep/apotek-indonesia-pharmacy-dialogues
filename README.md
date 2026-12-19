# Apotek Indonesia — Indonesian Pharmacy Counseling Dialogues, Free Sample (150 dialogues)

Free sample of **IndoHealth-NLP Apotek Indonesia**, a synthetic multi-turn
dialogue dataset in **Bahasa Indonesia** for pharmacy counseling at an
Indonesian community pharmacy (*apotek*). Each dialogue is a complete
pharmacist–patient conversation: complaint, history-taking (age, allergies,
other medicines), correct-use explanation — or refusal to sell with an
immediate emergency referral when danger signs appear.

**Full dataset (3,000 dialogues, CSV + DOCX, $39):** https://3929431511879.gumroad.com/l/zzdek

Also on Hugging Face: https://huggingface.co/datasets/IndoHealth-NLP/apotek-indonesia-pharmacy-dialogues

## What's inside

- 150 dialogues sampled from the full 3,000-dialogue dataset (stratified:
  10 per topic, seed 20261215)
- Format: CSV — fields: `id`, `sub_skenario`, `topik`, `dialog`
  (the full product also includes a formatted DOCX edition)
- 15 topics in the full dataset, 200 dialogues each: pain & fever,
  eye/ear drops, allergy, gastritis, pediatric medicine, side effects,
  vitamins & supplements, hypertension, drug interactions, antibiotics,
  medicine storage, inhalers, abrupt discontinuation,
  pregnancy & breastfeeding, diabetes
- 60 danger-sign cases in the full dataset (one per sub-scenario), each
  ending in an immediate emergency referral with no medicine sold
- Average dialogue ~280 words, typically 8–14 turns

## How the data was made

Dialogues were generated from a clinical blueprint (15 topics × 4
sub-scenarios) and audited batch by batch: clinical safety gates,
brief-compliance checks, and pairwise similarity screening. A final
consolidation check compared all 4.5 million dialogue pairs; no
cross-batch near-duplicates above the 0.90 similarity threshold.

**Data provenance:** dialogues are synthetic. They are NOT real patient
records and contain no personal health information.

## Intended use

Supervised fine-tuning (SFT) and LoRA training of Indonesian medical /
pharmacy LLMs; pharmacy counseling chatbots; clinical NLP research for
Indonesian healthcare.

## License

Same terms as the full product: commercial use allowed, redistribution
prohibited. See `LICENSE`.

## Medical disclaimer

The dialogues in this dataset are health education, not a diagnosis or a
prescription. They are not a substitute for professional medical advice.
Always consult a qualified healthcare professional.

## Contact

IndoHealth-NLP — Medical Knowledge • AI • Better Health
