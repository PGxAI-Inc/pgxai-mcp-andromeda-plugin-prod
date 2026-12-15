# PGxAI Andromeda

Drug interaction reference. PGxAI Andromeda is an educational reference tool for exploring published drug-drug interactions, gene-drug associations, and drug-disease interactions.

This package connects Claude to the PGxAI Andromeda reference service. It contains configuration and metadata only. The reference data and the
lookup logic run on the PGxAI service.

## What you get

| Tool | What it does |
|---|---|
| `review_medication_evidence` | Looks up published drug-drug interactions, gene-drug associations and drug-disease information for the drugs, genes and terms you name, with excerpts and links to the original sources. |
| `get_condition_category` | Lists the accepted disease and population names, so a term can be matched to the exact entry the lookup accepts. |

Besides the two tools, the package carries one skill, `medication-evidence-reference`: instructions for a reference and teaching assistant for
clinicians and clinical educators (map terms first, run the lookup once, report the published findings separately from the educational
explanation, no identifying information, not medical advice).

## Example prompts

- What do published sources say about metoprolol and CYP2D6 ultrarapid metabolism? Include the source link.
- For a pharmacology lesson, check fexofenadine and hepatic impairment. Explain the result with a source link.
- What do published drug labels say about the interaction between fexofenadine and erythromycin? Include the source link.

## Data and limits

- The package connects to one PGxAI service and runs nothing on your machine.
- This is an educational reference tool. Do not enter personal information; the service refuses inputs that look like direct identifiers.
- Not medical advice. The results are published reference information, not a recommendation for any individual.

## Privacy, terms and support

The privacy policy, the terms of service and the support page are linked from the plugin's listing.

## License

The files in this package are released under the MIT license (see the LICENSE file). Use of the service is governed by its terms of service.
