# PR Process
  1. Make a PR from your branch into the 'Develop' branch.
     - Fill in all required fields in the PR template
  2. Post in #Example-Team-PRs slack channel and tag @Example-Team-Devs
  3. Once approved, Squash and Merge into development
  4. Verify that the deployment is successful.
  5. Test your own changes in Development environment.

# QA Process
  1. Move jira ticket to UAT
  2. If changes are requested, fix or revert your changes.

# Release Process
## Restrictions
1. No releasing on friday after 12pm EST
2. No releasing on last week of month

## Steps
  1. blah
  2. blah
  3. blah

# Rolling back changes

- Quick option (force push to previous commit in master)
- Other option (revert in dev, promote change)

# Hot fix process
In the event that you need to get a critical bug fix out in production and you are blocked by other changes in the Develop or Release branches...

## Cherry picking a hotfix into production
Steps for cherry picking fix forward

## Cleanup
Cleaning up branch once done
