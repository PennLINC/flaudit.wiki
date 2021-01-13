# Introduction 

Welcome to the `flaudit` wiki!

`flaudit` is shorthand for "Flywheel Audit". It is a large scale gear for auditing a project on Flywheel. The gear gathers all useful data in the user's project and enumerates and visualises it in an HTML report, creating a view of your project from 10,000 feet.

# Features
The main features include:

- Enumeration of different scanning sequences
- Enumeration of BIDS data
- Interactive visualiser to compare sequence names to final BIDS output
- Enumeration of all gears' runs, runtime, and completeness
- Interactive visualiser of "gear workflows" to show how which gears ran on the project's sessions and in what order
- Enumeration of attachments
- All data used to generate the HTML report are also output in the audit

More features can be added at users' requests!

# Inputs

The only input to `flaudit` is a *template subject* a subject from the Flywheel project who serves as an exemplar for other subjects to be compared against. This subject should be chosen based on the fact that they have both complete input data and analyses.  This allows flaudit to determine if other subjects in the project have equally complete data, or are missing specific raw data or analytic output

# Running

`flaudit` runs only from the project level; to run, navigate to the project's "Analysis" tab and hit "Run Analysis Gear". Type your template subject into the input box, and hit "Run Analysis". `flaudit` will not run successfully from the session level.