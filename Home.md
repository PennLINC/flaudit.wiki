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

The only input to `flaudit` is a workflow document, written in JSON. The workflow document is used to compare the user's ideal workflow to the workflow of gears that have run in the project. In other words, this document is used to tell `flaudit` how the flow of gears *should* be, so that `flaudit` can count how many sessions met this criteria. **It is not a required input** (but it's pretty cool). 

The basic format of a gear workflow document takes this form:

```
{
  <USER DEFINED STAGE LABEL>:

    {
      "gear_name": <FW INTERNAL GEAR LABEL>
      "position": <POSITION IN WORKFLOW>
      "type": <USER DEFINED GEAR TYPE>
    }
}
```
And would be saved as `workflow.json`

For example, if the project is supposed to have 2 gears in the curation stage, 1 gear in the preprocessing stage, and 1 gear in the analysis stage, a JSON workflow document describing this may look like the one below:

```
{
  "BIDScuration":

    {
      "gear_name": "fw-heudiconv",
      "position": 1,
      "type": "curation"
    },

  "CognitiveData":

    {
      "gear_name": "scale-info-uploader",
      "position": 2,
      "type": "curation"
    },
  
  "fmriprep":
    
    {
      "gear_name": "fmriprep-hpc",
      "position": 3,
      "type": "preprocessing"
    },
    
    "XCP":
    
    {
      "gear_name": "xcpengine-fw",
      "position": 4,
      "type": "analysis"
    }
}
```

The only requirement is that you know the internal label of the gear that Flywheel uses -- *this is different to the labels that appear in the GUI*. To get the internal label of a gear, simply type `fw job list-gears` at the command line. Otherwise, the user defined labels and the positions of the gears are up to the user to provide.

If you are unfamiliar with how to create JSON documents, see [this tutorial](https://www.tutorialspoint.com/json/json_quick_guide.htm).

# Running

`flaudit` runs only from the project level; to run, navigate to the project's "Analysis" tab and hit "Run Analysis Gear". Use your workflow document as an input, and hit "Run Analysis". `flaudit` will not run successfully from the session level.