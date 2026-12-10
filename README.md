# Superhero Data Cleaning and Analysis with pandas

![Eye vs hair colour](images/eye_vs_hair_heatmap.png)

Cleaning, joining, reshaping and analysing two messy superhero datasets: hero attributes (734 heroes) and a True/False matrix of 167 powers. Four questions are answered, the last one of my own choosing.

## Data cleaning
| Issue | Fix |
|---|---|
| 15 heroes with no publisher (Chuck Norris, Godzilla …) | Dropped, since they are not comic-book characters |
| Inconsistent labels: "Marvel" vs "Marvel Comics", " DC Comics" (leading space) | Stripped whitespace and standardised the names |
| Powers stored with heroes as *columns* | Transposed, then **inner-joined** on hero name (647 heroes in both tables) |
| Heights and weights of **−99** | Identified as missing-value placeholders and excluded |
| "-" placeholders; inconsistent casing and typos in colours ("Brownn", "bown") | Treated as missing; lower-cased and corrected |

## Findings
1. **Publishers:** Marvel (388 heroes) and DC (215) dominate. Every other publisher has fewer than 20.
2. **Height vs number of powers:** no meaningful relationship, for any gender.
3. **Top powers:** Super Strength leads at both Marvel and DC, and 4 of the top 5 are shared. Marvel has Durability where DC has Flight.
4. **My question: are eye and hair colour related?** Yes, moderately (χ² test p < 0.001, Cramér's V = 0.30).
   - Blond → blue eyes (87% of blond heroes).
   - Brown → brown eyes, and red hair → green eyes, are both far above chance.
   - Red eyes go with no hair: aliens, demons and androids.

![Top powers](images/question_3.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

*Originally a Flatiron School / Moringa School cumulative lab; section 5 is my own analysis.*
