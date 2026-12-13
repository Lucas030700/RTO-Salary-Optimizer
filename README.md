# RTO Salary Optimizer

A standalone, browser-based planner for testing monthly RTO attendance and later shift start times against estimated night differential and potential transport allowance.

## Current baseline
- Monday to Friday work schedule, weekends excluded.
- Monthly RTO target defaults to 12 days.
- Shift start can be selected from 2:00 PM onward. Earlier starts are intentionally unavailable.
- Standard paid hours default to 9 hours per workday.
- Flexi day defaults to 4.5 hours WFH followed by 4.5 hours in office. This sequence is configurable.
- Daily attendance can be RTO, WFH, or Flexi.
- RTO can be front-loaded or spread across the month.
- Exports daily schedule details to CSV.

## Run
Open `index.html` in a modern browser. No build step, dependencies, server, login, or backend is required.

## Estimate model
- Hourly basic rate is estimated as monthly basic salary / 22 workdays / paid hours per day.
- Night differential is estimated from hours overlapping the configured night window.
- Potential transport allowance is calculated from the configured allowance amount and eligibility rule.
- Estimated total = entered monthly basic salary + modeled night differential + potential transport allowance.

## Important assumptions to validate
The 10% night differential, 10:00 PM–6:00 AM night window, and ₱350 transport allowance are editable sample values only. They are not confirmed company policy. Confirm actual Emerson policy, pay divisor, eligible hours, whether WFH hours receive NSD, and the exact transport allowance conditions before relying on the estimates.

This prototype excludes tax, statutory deductions, overtime, holidays, premiums, breaks, actual timekeeping rules, and payroll rounding. It is a planning aid, not a payroll statement.

## Next development steps
1. Confirm policy rules and payroll divisor.
2. Add saving/loading monthly plans (local storage).
3. Add scenario comparison for several shift options.
4. Add pay-period and cutoff-aware estimates.
5. Integrate into the main Salary Planner only after standalone testing.
