EViews Add-in Performs Wooldridge robust test for serial correlation in panel data models

Version: 1.0
Author: Hoang Ba Manh
Date: 29-Dec-2026
Support: hbmanh9492@gmail.com

Description:
This add-in performs Wooldridge robust tests for serial correlation after pooled OLS,
	one-way fixed-effects and one-way random-effects equations,
	as described in Wooldridge (2002, 2010).
Standard errors are clustered by cross-section.

Test based on the residuals of:
- Pooled OLS: y on x and lagged residuals.
- Fixed Effects (FE) model, first-difference (FD) residuals.
- Fixed Effects (FE) model, within residuals.
- Random Effects (RE) model, quasi-demeaned residuals.

Null hypothesis:
- OLS: no serial correlation in the errors u_it.
- FD: Corr(e_it, e_is) = 0 <=> Corr(fd_e_it, fd_e_i(t-1)) = - 0.5
- Within: Corr(e_it, e_is) = 0 <=> Corr(fe_e_it, fe_e_i(t-1)) = - 1/(T_i-1)
- RE: no serial correlation in the idiosyncratic errors e_it.

Requirements:
- Large-N panel data.
- Equation estimated by LS from a list of series.
- Strictly exogenous regressors (except the default pooled OLS test).

Limitations:
- Not appropriate for small-N panels.
- One-way models only: period effects are not accepted.
- Weights, GLS weighting, ARMA terms, @expand and lag ranges are not supported.

Usage:
Select the Equation object, then run the add-in from Proc / Add-ins.
For fixed effects, a dialog asks for first-difference or within residuals.
For pooled OLS and random effects, a dialog asks for the number of lags
(pooled OLS: also whether the regressors are strictly exogenous).
An option given on the command line, such as lags=1, skips the dialog.
From the command line:
	eq.xtar1              test chosen from the equation
	eq.xtar1(fd)          fixed effects, first-difference residuals
	eq.xtar1(within)      fixed effects, within residuals
	eq.xtar1(strictexog)  pooled OLS, residuals on their lags
	eq.xtar1(lags=2)      pooled OLS or random effects, joint test of p lags

Output:
The result is saved as a table object named DEPVAR_OLS_artest, DEPVAR_FE_artest
or DEPVAR_RE_artest. A table with the same name is replaced.

Notes:
- The within test for unbalanced panels follows Born and Breitung (2016), with
  individual-specific T_i; the variance is the cluster-robust variance of the
  auxiliary regression.
- The variance adjustment in the RE test applies the two-step M-estimation results
  of Newey (1984) and Wooldridge (2010, sec. 12.4).

References:
- Born, B., and Breitung, J. (2016). Testing for serial correlation in fixed-effects
    panel data models. Econometric Reviews, 35, 1290-1316.

- Drukker, D. M. (2003). Testing for serial correlation in linear panel-data models.
    Stata Journal, 3(2), 168-177.

- Newey, W. K. (1984). A method of moments interpretation of sequential estimators.
    Economics Letters, 14, 201-206.

- Wooldridge, J. M. (2002). Econometric analysis of cross section and panel data. MIT
    press.

- Wooldridge, J. M. (2010). Econometric analysis of cross section and panel data. MIT
    press.

Disclaimer:
- This add-in is provided "as is" without any warranty.
- The author is not responsible for errors or misuse of this software.
