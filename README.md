# Corporate innovation and stock returns

ACCT 3112 · Group 13 · U.S. patent grants, 2011–2019

Do firms with more patents or more influential patents earn higher subsequent stock returns? If investors are slow to recognise an invention's value, is there an upward drift after the grant?

## Data and method

We matched WRDS U.S. Patents records to Compustat annual financial statements and CRSP stock and market returns using date-valid links. The final panel contains 38,210 firm-years; 13,405 had at least one patent. The pooled specification with accruals uses 13,401 complete observations.

We compare patent quantity, citation-based quality and R&D intensity in a joint regression with fiscal-year effects, firm controls and firm-clustered standard errors. We also compare grant-date and application-date returns and test whether the quality relationship differs across firms.

## Findings

In the pooled model, a one-standard-deviation increase in quantity, quality and R&D intensity corresponds to 1.51, 1.44 and 3.17 percentage points of additional next-year market-adjusted return, respectively. We find no evidence that quality beats quantity in the direct test. The post-grant difference between influential and other grants is only 0.07 percentage points (p = 0.82). The quality relationship is stronger for R&D-intensive firms, but differences by size and patent-link confidence are not statistically clear.

Forward citations are known only later. The sample covers nine fiscal years, and the benchmark does not fully adjust for factor risk. These associations do not demonstrate mispricing.

## Files and reproduction

- `analysis.Rmd` is the de-identified group analysis, configured for HTML.
- `index.html` is the public project page. The full knit can be generated with `rmarkdown::render("analysis.Rmd", output_file = "index.html")` in a local working folder containing the required licensed inputs.
- Licensed source records, saved R data, credentials and tutorial cases are intentionally excluded. Reproduction requires separately authorised WRDS access and the local inputs named in `analysis.Rmd`.
