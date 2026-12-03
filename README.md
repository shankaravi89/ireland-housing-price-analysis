# Ireland Housing Price Analysis

An econometric analysis of new house prices in Ireland from 2010 to 2018. The project examines how dwelling size and wider economic conditions relate to transaction prices using a hedonic housing-price model.

## Research question

How are new-house transaction prices associated with dwelling size, disposable income per person, interest rates and unemployment in Ireland over 2010–2018?

## Project files

| File | Description |
|---|---|
| `New Houses Ireland PPR 2010-2018.xlsx` | Dataset of new-house transactions used in the analysis |
| `EC6062_Project_Report.pdf` | Full project report, including the econometric specification and results |

The analysis sample contains 49,485 observations.

## Method

The project estimates an ordinary least squares hedonic price model with log transaction price as the outcome. The specification includes dwelling size, disposable income per person, the interest rate, unemployment and year indicator variables.

Heteroskedasticity-consistent HC1 standard errors are used for inference. The report also includes a RESET specification test; its significant result suggests that the model may not capture every relevant relationship, so the estimates should be interpreted with that limitation in mind.

## How to explore the project

1. Read `EC6062_Project_Report.pdf` for the research context, model, diagnostic checks and findings.
2. Open the Excel dataset to inspect the transaction-level data used in the study.

The repository currently includes the report and dataset; a reproducible analysis script or notebook is not included.

## Scope and limitations

This is an observational analysis of new-house transactions over 2010–2018. The estimated relationships are associations and should not be interpreted as causal effects. The model is limited to the variables and period covered in the project dataset and report.

## Author

**Ravi Shankar**  
MSc Business Analytics, University of Limerick
