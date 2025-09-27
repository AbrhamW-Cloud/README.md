---
title: "README.md"
output: html_document
date: "`r Sys.Date()`"
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

## R Markdown

This is an R Markdown document. Markdown is a simple formatting syntax for authoring HTML, PDF, and MS Word documents. For more details on using R Markdown see <http://rmarkdown.rstudio.com>.

When you click the **Knit** button a document will be generated that includes both content as well as the output of any embedded R code chunks within the document. You can embed an R code chunk like this:

```{r cars}
summary(cars)
```

## Including Plots

You can also embed plots, for example:

```{r pressure, echo=FALSE}
plot(pressure)
```

Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot.
# Class 1 Survey Data Analysis

## Project Description
This repository contains the Class 1 Survey dataset and R code used to analyze it.  
The project is part of HW5 for Advanced Data Analysis.  
It demonstrates how to work with survey data in R, including importing, cleaning, summarizing, and visualizing results.

## Files Included
- `class1_survey.csv`: The Class 1 Survey dataset.  
- `analysis_code.Rmd`: The R Markdown file with the analysis code.  
- `README.md`: This file, describing the project and how to use it.  

## How to Run the Analysis
1. Download or clone this repository.  
2. Open `analysis_code.Rmd` in **RStudio**.  
3. Make sure `class1_survey.csv` is saved in the same working directory.  
4. Click **Knit** in RStudio to generate an HTML or PDF report.  

## Notes
- The dataset was provided by the instructor and downloaded from the course GitHub page.  
- The analysis demonstrates core R skills: reading data, summary statistics, and plotting.  

