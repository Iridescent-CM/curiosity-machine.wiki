# Code Review checklist

## Before requesting review

Roughly speaking, code review on a pull request happens before QA, although doing some quick QA is a great way to ensure code is valid during the review process as well. To that end:
- [ ] Run the code you want reviewed somewhere accessible to the reviewer

Do basic QA yourself:
- [ ] Verify that migrations work on a postgres DB
- [ ] Verify that the admin works, if applicable
- [ ] Verify that the affected area of the site works, if applicable
- [ ] Make sure tests are passing

Other nits and niceties:
- [ ] Remove commented-out code from the diff
- [ ] Ensure edits are properly white-spaced (fix the whole file if needed)
- [ ] Merge develop into your branch so the PR can be merged
- [ ] Give the PR a good title
- [ ] Mention the ticket #(s) you are fixing in the PR description
- [ ] Share any additional thinking in the PR somewhere

Additional resources:
* https://github.com/blog/1943-how-to-write-the-perfect-pull-request

## During code review

As the reviewer, try to think about the proposed solution from different angles. It's a good time not just to discuss if the code was written well, but if the right code was written.
- [ ] Does the solution address the need stated in the ticket?
- [ ] Is the PR trying to solve too much?
- [ ] Would introducing a library make it simpler?
- [ ] Is the code a stable base for us to keep building on?
- [ ] Is it testable?
- [ ] Is it well-tested?
- [ ] Is it secure?

Then, assuming the solution is appropriate, review it for function and style:
- [ ] Verify that the code runs
- [ ] Verify that migrations work
- [ ] Check that the tests pass
- [ ] Check for commented-out code
- [ ] Check for leftover debug
- [ ] Check for correct formatting and whitespacing
- [ ] Make sure the code is expressive
- [ ] Make sure the code is robust (think about error conditions)
- [ ] Make sure repetition is appropriate<sup>*</sup>
- [ ] Look for ways to make the code more conventional, if appropriate
- [ ] Call out technical debt, if encountered

<sup>*</sup> Apply DRY in the context of future changes. For example, if two pages will vary independently, it's okay if they each contain some repeated HTML in their templates.

Additional resources:
* https://github.com/thoughtbot/guides/tree/master/code-review
* http://blog.fogcreek.com/increase-defect-detection-with-our-code-review-checklist-example/
