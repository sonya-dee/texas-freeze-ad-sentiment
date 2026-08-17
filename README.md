# Politicizing Disasters: Ad Sentiment Analysis of the Great Texas Freeze

## Abstract

Political and corporate advertisement messaging in the aftermath of disaster events can provide insight into how institutional actors frame public crisis narratives. This project analyzes 627 Meta Ad Library advertisements posted in the month following Winter Storm Uri (February 2021), also known as the Great Texas Freeze, which claimed 246 lives. 

## Research Questions

1. Did political actors, energy corporations, and advocacy organizations differ significantly in the valence of their Meta advertising in the 28 days following Winter Storm Uri?
2. Which sponsors dominated the post-Uri Meta advertising space (volume)?

## Methodology 
Advertisements were sorted in R by identifying a group of keywords labelled Uri Keywords, these included: "texas", "freeze", "storm", "power outage", "ercot", "grid", "blackout", "uri",  "electricity", and "energy crisis.” Advertisements were retained if their content addressed energy policy, climate legislation, or political accountability in ways contextually relevant to the Texas Power Crisis. Sponsor type was classified via in-depth research. The top 10 sponsors contained 77.2% (484 ads) of all advertisements utilized in this analysis . Each sponsor was researched and sorted per the researcher. 

The sentimentr package in R was used to measure valences across ads and the ggplot2 package generated visualizations. Tidyverse was utilized for data wrangling. 

## Key Findings 

1. During the month after Winter Storm Uri, the Democratic Party was beginning an overarching campaign focused on renewable energy and expanding far beyond Texas. Positive sentiment was overwhelming, corresponding with advertisements focused on promoting specific party candidates as the ‘solution’ to these energy crises. 
<br><br>
<img width="686" height="358" alt="sponsor_sentiment" src="https://github.com/user-attachments/assets/bdfce451-b3a4-4262-83b8-3ef7785b0981" />
<br><br>
<img width="686" height="358" alt="sentiment_trajectory" src="https://github.com/user-attachments/assets/c793689f-1fbe-4b85-b1f6-dd122a4b9704" />
<br><br>
2. The majority of advertisements within the Meta Ad Library space during this time were political, introducing a unique dynamic of party lines within post-disaster rhetoric. These are often not exclusive to the state itself, but national party-affiliated interests, such as Alexandria Ocasio-Cortez and Lucas Kunce.
<br><br>
<img width="686" height="358" alt="volume_advertisements" src="https://github.com/user-attachments/assets/b7a3dfb2-a276-40b0-9322-44ba518716f9" />
<br><br>
3. Advertisement volume was highly concentrated - the top 10 sponsors accounted for 77.2% of all advertisements. Each sponsor was manually researched and categorized by type, revealing that post-disaster Meta advertising was dominated by a small number of national political actors rather than a broad cross-section of institutional voices.

## Limitations
Analysis is limited to 28 days post the event and advertisements available through Meta Ad Library, which may not capture the full advertising landscape. Sentiment analysis via sentimentr reflects algorithmic valence scoring and does not capture nuanced rhetorical strategy. 

## Tools 
R, R-Studio, Meta Ad Library 

## Data
Raw data not included per Meta Ad Library platform terms of service. Code is fully reproducible with an approved Meta Ad Library API access token. 



