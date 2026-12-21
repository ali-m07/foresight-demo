# Madar Foresight

**Explore alternative futures, compare strategic options and trace a preferred outcome back to the next decision.**

[Launch the interactive workbench](https://ali-m07.github.io/foresight-demo/?v=BIjSn7XA#methods)

Madar is an English and Persian research prototype for strategy teams, foresight practitioners and workshop facilitators. This repository contains the public demonstration build. The demo runs in your browser and includes a synthetic energy investment case.

## Try a decision exercise

Imagine an energy provider deciding whether to invest immediately, expand in stages or postpone a project. Demand and the cost of new capacity are uncertain. The investment committee needs to understand when its preferred strategy might fail.

1. Select **English** in the navigation if the application opens in Persian. Open **Overview** to inspect the sample project.
2. In **Horizon scan**, review the evidence and its confidence score. High impact and high confidence increase the priority of a signal. High impact and high uncertainty make a driver a candidate for scenario construction.
3. In **Scenarios**, examine the two selected drivers. Check whether each can plausibly move independently of the other. Describe the four combinations before scoring the strategies.
4. In **Stress test**, compare the alternatives on a common scale from 0 to 100. Higher values indicate better outcomes. For each future, the tool calculates the difference between an option and the best available option. It ranks strategies by their largest such difference, starting with the smallest.
5. In **Roadmap**, define the target, measurement unit and present value. Add the final action first, then the prerequisites that must precede it. Check the resulting schedule with the people responsible for delivery.
6. In **Executive report**, print the project or download a CSV spreadsheet. Standalone method results have their own downloads.

## Explore the method library

The library combines **48 calculation tools and 17 guided workshops**. Each entry describes its scope, links to background reading and opens with editable example data. Select **Run & save** to record a result. Edit named fields, add rows or adjust table dimensions, then review the inputs before saving.

| Question | Suggested starting point |
|---|---|
| Is an observation an outlier or part of a longer trend? | Trend Analysis and Weak Signals Analysis |
| Which combinations of assumptions are consistent? | Morphological Analysis and binary Cross-Impact Balance |
| How do indirect consequences unfold? | Futures Wheel and Cross-Impact Analysis |
| What assumptions drive the outcome? | Sensitivity Analysis and Monte Carlo Simulation |
| Which strategy remains acceptable under several futures? | Robust Decision Making and Policy Stress Testing |
| How could the organisation improve its foresight capabilities? | Rohrbeck maturity workshop |

The method assistant compares query terms with titles and descriptions. It can suggest a signal category from labelled project examples. Review its matching terms, especially when using specialised vocabulary. Text suggestions can miss synonyms and reflect errors in the supplied examples.

## Interpreting and retaining results

The demo uses simplified educational models. A computed result depends on the assumptions, units and evidence supplied. Facilitators should review scenario plausibility, stakeholder disagreements and decision criteria. The five-dimensional maturity workshop is an educational self-assessment. It does not award an independently verified maturity level.

Use non-sensitive test data. The public demo keeps the project and up to three recent results per method in browser storage, subject to available capacity. Other people using the same browser profile may see saved material. Downloads remain separate from browser storage. Clearing site data removes local history. There is no shared account or cloud backup.

## Further reading

The [UK Government Futures Toolkit](https://www.gov.uk/government/publications/futures-toolkit-for-policy-makers-and-analysts) introduces facilitated foresight practice. The [Ali Mansouri method catalogue](https://dralima.ir/methods/) provides additional material on corporate foresight, futures wheels and backcasting. See the references inside each method for its specific context.

The public build includes third-party notices for [Lucide](lucide.txt), [Vazirmatn](vazirmatn.txt) and [Manrope](manrope.txt).

## Signal review and AI insights

English is the default for new visitors. The language switch remembers a previous selection. Open the radar and choose a sector or change the distance measure. Select a point to inspect its observations, source and scores. Edit the signal and expand **Evidence review** to assign an owner, add a due date or place it on the watchlist. The Horizon scan page can filter records due for review. Use Ctrl+K to find a page, signal or method.

**AI insights** compares four one-step forecasting models against past observations, groups similar trend shapes and flags unusual recent changes. Check the error against the persistence baseline and inspect the number of evaluation periods before acting. The decision sensitivity panel identifies individual score changes that would alter the recommended strategy. These analyses use project data only. Live public observations and optional on-device generation are described below.

The hosted demo retains up to twelve project revisions in browser storage, subject to quota. Restoring one creates a new save. Export important work before clearing site data.


## Public data and generation

Open **Data bank** for annual [World Development Indicators](https://datacatalog.worldbank.org/search/dataset/0037712/world-development-indicators) from the World Bank and its data contributors. Madar selects six percentage indicators and sixteen economies or aggregates, omits missing observations and rounds to five decimal places. Review the original indicator documentation and [World Bank data licences](https://datacatalog.worldbank.org/public-licenses) before reuse. A saved snapshot is labelled whenever the API is unavailable. The retrieval date may differ from both the provider update and the last observed year.

Select **Add to radar** to import the most recent contiguous annual sequence. New entries start at neutral ratings of five and require analyst review. Select **Sync** to replace the observations for that series. Check whether a change affects the selected axes. Events come separately from the [USGS earthquake feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). The page checks magnitude 4.5 and above for the previous day every five minutes while visible. This is a research feed, not an emergency warning service.

Open **AI insights** and select **Generate draft** to request English review questions. The first request loads [SmolLM2 135M Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct) weights from Hugging Face and the inference runtime from the demo. Allow approximately 220 MB of network transfer and additional working memory. Generation uses WebAssembly on this device. The hosting and model providers see network requests for public assets. The demo does not send the question or project evidence to the model provider. The model can produce inaccurate, repetitive or unsupported statements. Compare every claim against the records before using it.

Runtime notices are included for [Transformers.js](transformers.txt) and [ONNX Runtime](onnxruntime.txt).


## Guided method sessions

Choose a method, edit the example, select **Review inputs**, then **Run & save**. The first screen uses ordinary form fields, selectable dependencies and editable tables. The second screen lets you check the values and return to make changes. Results appear as labelled values and tables. Select **Download spreadsheet** for a UTF-8 CSV file containing the inputs and results. The recent runs selector reopens a previous calculation. Signals use separate steps for sources, ratings and chronological observations. Strategies use a name followed by four scenario scores.
