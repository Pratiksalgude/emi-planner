# EMI Planner

A responsive loan EMI calculator built with plain HTML, CSS, and JavaScript.

## Use

Open `index.html` in a browser. Enter a loan amount (₹10,000 to ₹1 crore), annual interest rate, and tenure to see the estimated monthly EMI, total interest, and total payment. The amount field accepts custom rupee values.

## Calculation

The calculator uses the standard reducing-balance EMI formula with monthly compounding:

`EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)`

where `P` is principal, `r` is monthly interest rate, and `n` is the number of monthly payments.

## Files

- `index.html` — complete standalone calculator page; no build tools or external libraries required.
