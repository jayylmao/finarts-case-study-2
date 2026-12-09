FINARTS C02 Case 2 - Data files
================================

Companies:     PLDT Inc.            PSE: TEL   (PSE Edge cmpy_id 6,  security_id 134)
               Globe Telecom, Inc.  PSE: GLO   (PSE Edge cmpy_id 69, security_id 127)
Sample period: 1 January 2016 to 31 December 2025 (daily, PSE trading days only;
               first day 2016-01-04, last day 2025-12-29)
Currency:      Philippine pesos (PHP)

Why not Yahoo Finance: in December 2026 Yahoo Finance returned "No data found" for every
PSE ticker (TEL.PS, GLO.PS, SM.PS, ...), so quantmod::getSymbols could not be used.

Files
-----
PLDT_TEL_daily_prices_2016-2025_pseedge.csv
GLOBE_GLO_daily_prices_2016-2025_pseedge.csv
    Source: PSE Edge (https://edge.pse.com.ph), stock-data chart endpoint, downloaded 2026-12-09.
    Columns: Date, Open, High, Low, Close, Value
    Close = raw (unadjusted) closing price. Value = peso value traded (PSE Edge gives no share volume).
    The raw download contained 121 exact duplicate records per stock; one copy of each was kept.
    2,439 trading days per stock; both files have identical dates.

raw_pse_edge/
    Raw PSE Edge JSON price responses and the dividend disclosure pages, kept for audit.

PLDT_TEL_cash_dividends_2016-2025.csv
GLOBE_GLO_cash_dividends_2016-2025.csv
    Cash dividends per common share. Columns: ExDate, DividendPerShare, InvestingType, PaymentDate, Source
    Source: Investing.com dividend history (accessed 2026-12-09); 2025 rows checked against
    PSE Edge 17-C disclosures and 2022-2025 rows against StockAnalysis.com (all matched).
    InvestingType: Investing.com's label (I = interim, F = final, O = other/special).
    Globe preferred-share (GLOPA) dividends are excluded.

PLDT_GLOBE_dividend_adjusted_close_aligned_2016-2025.csv   (created by finarts_case2.Rmd)
    Columns: Date, PLDT, Globe = dividend-adjusted close (PHP), common trading days only.
    Adjustment: for each ex-date t, all earlier closes are multiplied by (1 - D_t / Close_{t-1}).

Variable used in the models: dividend-adjusted close.
Daily log return (computed in the report): r_t = ln(P_t) - ln(P_{t-1}).
