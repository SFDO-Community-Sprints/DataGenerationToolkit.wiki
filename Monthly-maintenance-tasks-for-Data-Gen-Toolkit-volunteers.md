# Things to do, the day before a Sprint (or monthly project meeting):
(or anytime you haven't been active in these environments recently)

# In VisualSource Code: 
* Verify your version of SFDX
`sfdx version`
* Verify your version of pipx
`pipx --version`
* Check if you have latest CumulusCI
`cci version`
* Check if you have Python version >= 3.9
(`cci version` tells you Python version also)
* Check to see if a Devhub is enabled
`sfdx force:org:list`
* Create a DEV scratch org in advance (remember you must do this from a project repo that is already initialized for use with CumulusCI, not from the Snowfakery-Recipe-Templates repo!)
`cci flow run dev_org --org dev`
  * Scratch org commands
    * EDA: `cci flow run eda:trial_org --org dev --default` 
    * NPSP: `cci flow run npsp:install_prod --org dev` OR clone the recipe templates repo and then `cci flow run npsp_scratch --org dev`


# In Github Desktop (or your tool of choice):
* Pull latest DataGenerationToolkit Repo
* Pull latest Snowfakery-Recipe-Templates Repo