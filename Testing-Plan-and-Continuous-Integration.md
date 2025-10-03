> Discuss how you will test your system. Discuss continuous integration strategy.
> Discuss how code/pull-requests will be reviewed and approved
> You will use GitHub actions.
Unit testing in the backend is done with Pytest
unit testing in the frontend is done with Jest
Integration testing is done with Cypress
Our CI pipeline will run on all branches for push and pull requests and both need to pass in order for a PR to be approved.

code review and approval: