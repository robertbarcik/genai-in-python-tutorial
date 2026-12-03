# GenAI in Python: slovenský preklad notebookov

Tento priečinok obsahuje celý kurz **GenAI in Python** na jednom mieste. Všetkých 11 notebookov
je preložených do slovenčiny.

## Čo je preložené

- Preložený je **výklad** (textové bunky) a **komentáre v kóde**.
- **Kód, názvy premenných, prompty a uložené výstupy zostávajú v angličtine**, rovnako ako vo
  videách. Notebooky sú uložené aj s výstupmi, takže ich môžete čítať ako článok ešte predtým,
  než čokoľvek spustíte.
- Prezentácia `0_genAI_in_Python.pptx` a návod
  `0_Setting up environment and first request to API.docx` sú v angličtine, prehľad kurzu
  so slovníkom pojmov `0_Prehlad_kurzu_a_slovnik_pojmov.pdf` je v slovenčine.
- Obrázky s diagramami majú anglické popisky.

## Notebooky

| # | Priečinok | Téma |
|---|-----------|------|
| 1 | `1_absolute_python_essentials` | Základy Pythonu: premenné, reťazce, podmienky, cykly, funkcie. Bez API kľúča |
| 2 | `2_basic_project_examples` | Sedem malých aplikácií nad jedným volaním API |
| 3 | `3_conversations_caching_batch` | Konverzácie, cachovanie promptov, batch, moderácia |
| 4 | `4_basics_of_prompt_engineering` | Prompt engineering: návyky, ktoré stále platia |
| 5 | `5_structured_outputs` | Structured outputs: JSON, na ktorý sa dá spoľahnúť |
| 6 | `6_retrieval_augmented_generation_RAG` | RAG: odpovede z vlastných dokumentov |
| 7 | `7_fine-tuning` | Fine-tuning: čo mení, koľko stojí a kedy ho potrebujete |
| 8 | `8_tools` | Built-in tools: funkcie, ktoré za vás spúšťa OpenAI |
| 9 | `9_function_calling` | Function calling: model používa váš kód |
| 9b | `9b_decision_models` | Rozhodovacie modely (Decisions API) |
| 10 | `10_hugging_face` | Hugging Face a knižnica Transformers (potrebuje GPU) |

Súbory notebookov majú v názve `_SLOVENCINA`, aby ste si ich nepomýlili s anglickým originálom.

## Ako notebooky spustiť

**Google Colab (odporúčame).** Každý notebook má úplne hore odznak „Open in Colab“. Kliknite
naň a slovenský notebook sa otvorí priamo v Colabe. Ak máte len stiahnutý súbor `.ipynb`,
otvorte <https://colab.research.google.com>, zvoľte *Súbor → Nahrať notebook* a nahrajte ho.
Dátové súbory si notebook stiahne sám z GitHubu. Notebook 10 potrebuje GPU:
*Runtime → Zmeniť typ runtimu → T4 GPU*.

**Na vlastnom počítači.** Stiahnite si celý priečinok, nainštalujte knižnice príkazom
`pip install -r requirements.txt` a notebook otvorte v Jupyteri alebo vo VS Code. Dátové
súbory ležia v priečinkoch vedľa notebookov.

Na spustenie potrebujete vlastný OpenAI API kľúč (na živom školení ho dostanete od lektora).
Spustenie celého notebooku stojí rádovo centy.

## Anglický originál

<https://github.com/robertbarcik/genai-in-python-tutorial>

*Preklad vznikol s pomocou AI (Claude) a prešiel automatickou kontrolou, že sa v kóde zmenili
iba komentáre. Ak narazíte na nejasnú formuláciu, rozhoduje anglický originál.*
