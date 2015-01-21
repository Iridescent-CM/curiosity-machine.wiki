# Code Review checklist

## Before requesting review

Roughly speaking, code review on a pull request happens before QA, although doing some quick QA is a great way to ensure code is valid during the review process as well. To that end:
- [ ] Run the code you want reviewed somewhere accessible to the reviewer

Do basic QA yourself:
- [ ] Verify that migrations work on a postgres DB
- [ ] Verify that the admin works, if applicable
- [ ] Verify that the affected area of the site works, if applicable

Other nits and niceties:
- [ ] Remove commented-out code from the diff
- [ ] Ensure edits are properly white-spaced (fix the whole file if needed)
- [ ] Merge develop into your branch so the PR can be merged
- [ ] Give the PR a good title
- [ ] Mention the ticket #(s) you are fixing in the PR description
- [ ] Share any additional thinking in the PR somewhere

## During code review

CHECKLIST TBD