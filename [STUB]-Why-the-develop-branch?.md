Stub page for a future discussion. This is a draft.

- https://guides.github.com/introduction/flow/
- https://hackernoon.com/a-branching-and-releasing-strategy-that-fits-github-flow-be1b6c48eca2
- https://softwareengineering.stackexchange.com/questions/312022/the-trend-of-the-develop-branch-going-away
- https://docs.gitlab.com/ee/workflow/gitlab_flow.html
- https://github.com/tunnelvisionlabs/antlr4ts/issues/334

What purpose does develop serve?
What purpose does master serve that tags cannot serve?

Proposal: Get rid of develop, merge into master, tag releases in master to be deployed in production. Currently master is nothing more than a glorified version tag. Develop is not treated as holy because that is where we "integrate and test", however develop can at any time become master and master can be deployed. Therefore develop is equivalent to master under our current policy, but treated with less reverence.

Possible benefit: PR into master, would you deploy dodgy WIP code into production? There will be real
consequences for merging broken code. But merging into develop sounds safe with a lack of consequences. Yet after merging your code, the branch master may have an itch and deploy it to production. Hence we use CI to catch potential problems at every commit.
