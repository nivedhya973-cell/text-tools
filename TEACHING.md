Prompt A:

Summarize this text in 3 bullets:

{source}

baseline



Prompt B:

Summarize only the source for a ninth-grade reader.

Return exactly three bullet points.

Each bullet must state one central claim.

Do not introduce facts absent from the source.

SOURCE:
{source}


Test set:
5 documents














Which prompt do you think will produce a better summary?



CASES = [
    {"name": "Water cycle", "source": "Evaporation turns liquid water into water vapor. Condensation forms clouds.", "required_terms": ["evaporation", "condensation"]},
    {"name": "Short input", "source": "Plants need light to grow.", "required_terms": ["plants", "light"]},
    {"name": "Two claims", "source": "Mars is a rocky planet. Mars has two small moons.", "required_terms": ["rocky", "moons"]},
    {"name": "Numbers", "source": "The experiment used 20 plants over 14 days.", "required_terms": ["20", "14"]},
    {"name": "Uncertainty", "source": "Scientists observed a change, but the cause is not yet known.", "required_terms": ["cause", "not yet known"]},
]



============================================================
TEST CASE: Water cycle
SOURCE: Evaporation turns liquid water into water vapor. Condensation forms clouds.

PROMPT A (baseline) | required terms found: 2/2
Water vapor is created through evaporation and then forms clouds via condensation.

PROMPT B (improved) | required terms found: 2/2
* Liquid water transforms into vapor through evaporation.
* Clouds are created by the process of condensation.

============================================================
TEST CASE: Short input
SOURCE: Plants need light to grow.

PROMPT A (baseline) | required terms found: 2/2
Plants require light for growth.

PROMPT B (improved) | required terms found: 2/2
* Plants require light.
* Light is necessary for growth.
* Growth depends on light exposure.

============================================================
TEST CASE: Two claims
SOURCE: Mars is a rocky planet. Mars has two small moons.

PROMPT A (baseline) | required terms found: 2/2
Mars is a rocky planet with two small moons.

PROMPT B (improved) | required terms found: 2/2
* Mars is a rocky planet.
* It has two moons.
* The moons are small.

============================================================
TEST CASE: Numbers
SOURCE: The experiment used 20 plants over 14 days.

PROMPT A (baseline) | required terms found: 1/2
A two-week study was conducted using 20 plants.

PROMPT B (improved) | required terms found: 2/2
* The study involved 20 plants.
* The duration of the experiment was 14 days.
* The data is limited to these specific parameters.

============================================================
TEST CASE: Uncertainty
SOURCE: Scientists observed a change, but the cause is not yet known.

PROMPT A (baseline) | required terms found: 1/2
The cause of a recent scientific observation remains unknown.

PROMPT B (improved) | required terms found: 1/2
* Scientists have observed a change.
* The cause of this change remains unknown.
* Researchers are currently investigating the phenomenon.

============================================================
KEYWORD COVERAGE SUMMARY (NOT AN ACCURACY GRADE)
Water cycle     A: 2/2    B: 2/2
Short input     A: 2/2    B: 2/2
Two claims      A: 2/2    B: 2/2
Numbers         A: 1/2    B: 2/2
Uncertainty     A: 1/2    B: 1/2

CHECKPOINT 5: DISCUSS AND RECORD YOUR FINDINGS
1. Did B preserve the main facts better than A?
2. Did either output invent, reverse, or omit an important claim?
3. Did B follow its own requested bullet-point format?
4. Was there a regression (something B did worse than A)?
5. KEEP, REVISE, or REJECT B? Explain using evidence.

hi