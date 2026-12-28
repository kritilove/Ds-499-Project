# When Music Meets Mood

An independent data analytics research project investigating how music-listening habits and self-reported mental health measures relate to perceived mood improvement using the Music & Mental Health Survey (MXMH) dataset.

- **Institution:** Meredith College (Faculty Advisor: Dr. Lada)  
- **Term:** Fall 2026  
- **Language & Tools:** R, RStudio, R Markdown, `tidyverse`, `dplyr`, `ggplot2`, `caret`, `ranger`, `nnet`

## Research Question

How are music-listening habits and self-reported mental health measures associated with perceived music improvement, and can those variables predict whether someone reports improvement?

## Dataset

- **Source:** Music & Mental Health Survey (MXMH) — `data/mxmh_survey_results.csv`  
- **Size:** 736 survey responses across 33 variables  
- **Key Variables:** Favorite music genre, daily listening hours, listening while working, self-reported mental health scores (Anxiety, Depression, Insomnia, OCD), and reported mood effect of music

## Methodology

1. **Data Cleaning & Preparation**  
   - Inspected distributions, missing values, and potential outliers across all 33 variables.  
   - Replaced an unrealistic extreme BPM observation with a missing value (`NA`).  
   - Regrouped the three-category outcome (`Improve`, `No effect`, `Worsen`) into a binary target (`Improve` vs. `No improvement`), yielding 728 usable responses.  
   - Created an approximately 80/20 train/test split (582 training, 146 testing), plus complete-case subsets for multi-predictor models.  
2. **Exploratory Data Analysis & Visualization**  
   - Examined correlations among mental health measures and compared listening habits and mental health scores across music-effect groups.  
   - Built histograms, boxplots, bar charts, proportional stacked bar charts, scatterplots, and correlation visuals using `ggplot2`.  
3. **Predictive Modeling & Evaluation**  
   - Fit full and AIC backward-selected binary logistic regression models (`step()`).  
   - Trained a 500-tree Random Forest classifier using `ranger` (`mtry = 2`).  
   - Evaluated unseen test predictions beyond overall accuracy using confusion matrices, sensitivity, specificity, and balanced accuracy via `caret`.

## Project Structure

```
.
├── data/
│   └── mxmh_survey_results.csv       # Raw MXMH survey dataset
├── analysis/
│   └── music_and_mood.Rmd            # Full R Markdown analysis and modeling
├── reports/
│   ├── music_and_mood.html           # Rendered HTML analysis report
│   └── music_and_mood_blogpost.pdf   # Public-facing PDF blog post
├── .gitattributes                    # Keeps GitHub language stats focused on R
├── .gitignore
├── Ds-499.Rproj                      # RStudio project file
└── README.md
```

## How to View or Reproduce

- **Read the Blog Post:** Open [reports/music\_and\_mood\_blogpost.pdf](https://www.google.com/search?q=reports%2Fmusic_and_mood_blogpost.pdf) for a non-technical walkthrough of the research question, exploratory findings, modeling approach, limitations, and conclusions.  
- **View the Technical Report:** Download or open `reports/music_and_mood.html` in a browser (or enable **GitHub Pages** to preview it directly via a link).  
- **Reproduce the Analysis:**  
  1. Clone this repository and open `Ds-499.Rproj` in RStudio.  
  2. Install required R packages if needed:  
     ```r
     install.packages(c("tidyverse", "caret", "ranger", "nnet"))
     ```  
  3. Open `analysis/music_and_mood.Rmd` and click **Knit** to regenerate the HTML report.
