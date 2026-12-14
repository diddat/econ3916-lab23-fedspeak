# Reading the Fed: FOMC Minutes as Data

## Objective

I studied how the topics and tone of FOMC minutes changed over time.

## Methodology

- I cleaned minutes from 243 meetings between February 2, 2000 and July 29, 2026 by lowercasing the text, keeping letters, removing stop words, and reducing words to their dictionary forms.
- I built a TF-IDF matrix with 243 documents and 5,000 terms and wrote a function to score individual words.
- I used short word lists to measure net sentiment and uncertainty and plotted both over time.

## Key Findings

The terms with the highest average TF-IDF scores included “messrs,” “july,” “loan,” and “january.” The word “coronavirus” scored 0.01852 in the March 15, 2020 minutes.

Mean net sentiment was 0.007020, with the lowest score on December 16, 2008. Sentiment fell during the financial crisis, uncertainty was close to the overall average in 2013 and fell below it in 2020, and sentiment stayed positive during the 2022–2023 tightening period.
