Platform: TravisCI
---
- Why? 
- It is the continuous integration system we are most experienced with. If requirements change, we can look into alternatives.

Goal:
1. Run unit tests and linting scripts for each submitted PR
- [Building PR's](https://docs.travis-ci.com/user/pull-requests/)
2. Automatically deploy master releases into firebase hosting
- [Firebase deployment](https://docs.travis-ci.com/user/deployment/firebase/)
3. Must store sensitive environment variables safely on the deployment platform
- [Storing env](https://docs.travis-ci.com/user/environment-variables)
4. Send notifications if build in dev or master have broken
- [Send notifications](https://docs.travis-ci.com/user/notifications)


Future:
1. Run integration tests for basic functionality
2. Track baseline tests for how PR affects performance