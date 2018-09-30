Here is a brief write up of our workflow process.

## High Level
1. Create a branch off of DEV
> dev -> dev-kdo-someComponent
2. Work on your feature/fix/test task
```js
import React, {Component} from 'react';

class SomeComponent extends Component {
...
```
3. Write tests and make sure they pass
4. Update your branch if it has updated since your initial branch
> Merge dev -into-> dev-kdo-someComponent
5. Fix any conflicts that arise, it is your responsibility to resolve merge conflicts!
```
yarn test
```
6. Dev and Master are protected branches, you must create a PR and assign people on the team
7. Use the [PR Template](https://github.com/AztecGameLab/AztecGameLaboratory/wiki/Pull-Request-Template)
8. Feel free to label your PR as well
9. Changes will be approved and if all goes well, the TravisCI integration checks pass and the branch will be merged 

## Deployment Process
1. Master and Dev are protected branches
2. Merges from Dev into Master are considered releases
3. Updates to Master trigger an automated TravisCI build and test 
4. If the build and tests are successful, deployment is activated onto our live domain