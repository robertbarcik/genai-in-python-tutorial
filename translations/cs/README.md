# GenAI in Python: český překlad notebooků

Tato složka obsahuje celý kurz **GenAI in Python** na jednom místě. Všech 11 notebooků je
přeložených do češtiny.

## Co je přeložené

- Přeložený je **výklad** (textové buňky) a **komentáře v kódu**.
- **Kód, názvy proměnných, prompty a uložené výstupy zůstávají v angličtině.** Notebooky jsou
  uložené i s výstupy, takže je můžete číst jako článek ještě předtím, než cokoli spustíte.
- Prezentace `0_genAI_in_Python.pptx` a návod
  `0_Setting up environment and first request to API.docx` jsou v angličtině, přehled kurzu
  se slovníkem pojmů `0_Prehlad_kurzu_a_slovnik_pojmov.pdf` je ve slovenštině.
- Obrázky s diagramy mají anglické popisky.

## Notebooky

| # | Složka | Téma |
|---|--------|------|
| 1 | `1_absolute_python_essentials` | Základy Pythonu: proměnné, řetězce, podmínky, cykly, funkce. Bez API klíče |
| 2 | `2_basic_project_examples` | Sedm malých aplikací nad jedním voláním API |
| 3 | `3_conversations_caching_batch` | Konverzace, cachování promptů, batch, moderace |
| 4 | `4_basics_of_prompt_engineering` | Prompt engineering: návyky, které pořád platí |
| 5 | `5_structured_outputs` | Structured outputs: JSON, na který se dá spolehnout |
| 6 | `6_retrieval_augmented_generation_RAG` | RAG: odpovědi z vlastních dokumentů |
| 7 | `7_fine-tuning` | Fine-tuning: co mění, kolik stojí a kdy ho potřebujete |
| 8 | `8_tools` | Built-in tools: funkce, které za vás spouští OpenAI |
| 9 | `9_function_calling` | Function calling: model používá váš kód |
| 9b | `9b_decision_models` | Rozhodovací modely (Decisions API) |
| 10 | `10_hugging_face` | Hugging Face a knihovna Transformers (potřebuje GPU) |

Soubory notebooků mají v názvu `_CESTINA`, abyste je nespletli s anglickým originálem.

## Jak notebooky spustit

**Google Colab (doporučeno).** Každý notebook má úplně nahoře odznak „Open in Colab“. Klikněte
na něj a český notebook se otevře přímo v Colabu. Pokud máte jen stažený soubor `.ipynb`,
otevřete <https://colab.research.google.com>, zvolte *Soubor → Nahrát notebook* a nahrajte ho.
Datové soubory si notebook stáhne sám z GitHubu. Notebook 10 potřebuje GPU: *Běhové prostředí → Změnit typ běhového prostředí → T4 GPU*.

**Na vlastním počítači.** Stáhněte si celou složku (nebo zip), nainstalujte knihovny příkazem
`pip install -r requirements.txt` a notebook otevřete v Jupyteru nebo ve VS Code. Datové
soubory leží ve složkách vedle notebooků.

Ke spuštění potřebujete vlastní OpenAI API klíč (na živém školení ho dostanete od lektora). Spuštění celého notebooku stojí řádově centy.

## Anglický originál

<https://github.com/robertbarcik/genai-in-python-tutorial>

*Překlad vznikl s pomocí AI (Claude) a prošel automatickou kontrolou, že se v kódu změnily
pouze komentáře. Pokud narazíte na nejasnou formulaci, rozhoduje anglický originál.*
