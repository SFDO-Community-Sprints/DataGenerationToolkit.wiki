# Notes

1. Reviewed Philly Sprint materials, including [Issues](https://github.com/SFDO-Community-Sprints/DataGenerationTool/issues), the [wiki page about ux](https://github.com/SFDO-Community-Sprints/DataGenerationTool/wiki/Data-Generation-Tool-UI-UX-Ideas), and [Proof-of-concept code](https://github.com/SFDO-Community-Sprints/DataGenerationTool/blob/master/tasks/GenerateRecordPermutations.py).
1. Overview of [CumulusCI](https://cumulusci.readthedocs.io/en/latest/), what it is, and what it does.
1. Aaron mentioned known outstanding working: Clean up docs (particularly the main ReadMe file), issues from the issue queue, But stressed that this group needed to help provide a sense of where to go next and how.
1. Paul talked about the new [Snowfakery project](https://github.com/SFDO-Tooling/Snowfakery) he has been leading to create a tool that does simple, but slightly different, things. In particular is good for medium to large data sets, but does not contain the enumeration capacity of the Data generation task from Philly.
1. As a group we talked about some of the use cases people are interested in:
    * Creating data sets for demos that contain all safe-to-share information that looks reasonably close to real data.
    * Creating data sets for QA that covers all edge cases.
    * Creating large data sets for testing automation with a fully populated org.

It was pointed out that while very related, this are a bit different use cases. In the first you don't really care of every possible case is covered, but you want data that looks like a typical a record. In the second you need every permutation of options so you can test that all use cases are represented in the dataset. In the third you mainly care about number of records created.

Other considerations/use cases:
* Data sets that can be quickly and easily loaded into sandboxes.
* Data set generation should not be just for developers, it should be something admins can achieve.
* Being able to use fun, interesting, or informative name sets:
   * Happy Potter Characters
   * Civil Rights Leaders
* Ensuring that your name set, at least for QA and edge case testing, including things from outside your personal cultural default assumptions.

## Shared Links:

* [Fellow Developers, What Should Our Last Name Be?](https://dev.to/roygreenfeld/fellow-developers-what-should-our-last-name-be-cle)
* [Data Management with CumulusCI Trailhead](https://trailhead.salesforce.com/en/content/learn/modules/data-management-with-cumulusci?trail_id=build-applications-with-cumulusci)

# Virtual Sprint Team:

Person | Company
-------|--------
Aaron Crosman | Attain
Tyler Woebkenberg | Salesforce.org
Add your name | and company