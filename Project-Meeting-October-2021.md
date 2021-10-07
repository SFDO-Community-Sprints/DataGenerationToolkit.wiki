Project Meeting 10/6/2021
Present: Samantha S (recording), Paul P, Jess L, Jung M, Jay D, Junette T, Michael B, Patrick M, Cassie S, Eileen K, Aaron C

## ice breaker

## updates from Paul on Snowfakery development
- working on scalability for extremely large datasets quickly
- participated in internal hackathon (currently outcomes are not public)
- Q:  Jung experimenting with Robot Test Framework for Membership Schema recipe
- A:  yes, you can invoke Snowfakery and/or the Faker library in Robot
- Paul is working on a Snowfakery Syntax Schema so that VS Code can suggest errors - ETA mid October

## testing protocol for recipes
- Goal (1) help contributors write better recipes; (2) have protocol for how to validate recipe contributions
- Jung wrote down the steps she takes to validate her own recipe
- Ensure that the metadata and schema are in the target org 
- Good practice to automate the creation of testing orgs in CCI (scratch orgs)
- We should create CCI flows and org shapes that align with certain use cases
- Junette manages this with a personal copy of CumulusCI YML file with certain dependencies commented out
- Sample Flows we might want: (1) NPSP (2) EDA (3) NPSP Plus (V4S, PMM, etc) (4) EDA Plus (5) sales cloud schema
- Flows can combine and improve upon other existing flows

Steps look something like this:
- Recipe syntax - is the YAML formatted properly (VS Code Schema and Github Actions can handle this)
- Semantically correct (running code and look for logic errors) (Github Actions can handle this)
- Salesforce rules - can you load it into an org? (Robot and Github Actions can handle this)
- Common sense - does the data make sense and meet expectations? 

## talks/events report back

## hacktoberfest activities
- Annual open source effort: https://hacktoberfest.digitalocean.com/
- If you open 4 pull requests in Oct, you get a prize (up to ~60k individuals)
- Aaron and Paul made sure that our repos were able to participate

## upcoming Sprints (AMER and APAC)
- Oct 20th/21st (Aaron, Eileen, Junette, Paul, Patrick - aspirationally, Sam) + (Jung + Junette supporting other projects, yay!)
- When is the new sprinter orientation?  Know Before You Go (Oct 14)
- FIRST virtual Community Sprint in the APAC timezone (Sydney, AU) on November 18th. That’s actually Nov. 17th from 3pm - 9pm PT / 6pm - 12am ET. It’s a 1-day event. (Sam, Jung, tentatively - Aaron, Paul, others)

## Follow ups
- publicize that we would love a QA presence at the next AMER sprint
- Jung can update scenario in testing protocol doc
- Add comments to Jung's [ticket](https://github.com/SFDO-Community-Sprints/Snowfakery-Recipe-Templates/issues/22) 
- register for AMER sprint:  https://trailhead.salesforce.com/trailblazer-community/feed/0D54S00000ChBdaSAF