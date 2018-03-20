This page is informations about modifications for the project.

## Adding modifications

If you're a current Drywet developer who wants to update the website, you need to add issues with the following name :

```
PAGE NAME // Type of addition/modification

example :
HOME // responsive
```

You MUST add the `TODO` label to your issue and link it to the github project named `Drywet Folio` !

If you're a non Drywet developper, use the issue system in a normal way.

## Submiting modifications

This part is for Drywet developper only.

In order to submit modifications you need to follow this guideline precisely : 

1. Assign yourself to the corresponding issue. Also move the card in the `In progress` column in the Projects tab.
2. Create a new branch with the following name : `PAGENAME-type-of-modification-NumberOfTheIssue`. Example : `HOME-test-responsive-2`
3. Fetch the repository using `git fetch`, move to the branch and do the modifications.
4. Commit and push your modifications. Use the pull request system to ask to submit your issue, use the label `TO CHECK`, link the pull request to the project `Drywet Folio` and assign a tester/admin for validation.
5. If the modifications are valid, the admin will close the issue and do the pull request, else he/she will reassign you with the updates to perform in the comment of the issue.