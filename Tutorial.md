Getting Started
---
Let's learn how to develop simple pieces of the website to prepare you for coding the actual site!

> Stuck? Check out tut-kdo, I've created commits that follow the tutorial and finished the process

1. Pull branch tutorial
2. Create a branch tut-<First Name Initial + Last Name> from the tutorial branch
   - tut-kdo
3. yarn
4. yarn start
5. Open the tutorial folder
6. Create your own folder as tut-<First Name Initial + Last Name> 

React
---
[React Documentation](https://reactjs.org/docs/hello-world.html)
1. Create a file named Tutorial.js
2. Create a class component <First Name + Last Name> + Tutorial
   - KevinDoTutorial
>[Git Commit](https://github.com/AztecGameLab/AztecGameLaboratory/commit/58cabcfaf9a9e132d5480bf6ba7bb25ceb6e73b1)
3. Create a functional component and add it to your class component
3. Import that component in App.js
>[Git Commit](https://github.com/AztecGameLab/AztecGameLaboratory/commit/6213330bb5a4a178847a783d540813599b2aa86b)

Redux
---
[Redux Documentation](https://redux.js.org/)
[Reselect Documentation](https://github.com/reduxjs/reselect)
1. Import react-redux
2. Connect your component
3. Add mapStateToProps
4. Use a selector to retrieve testData
5. Display testData.test within your tutorial component

Redux Actions
---
1. Add a mapDispatchToProps to your component
2. Import testAction
3. Create a button to use the testAction 
4. Observe that in Redux Dev Tools that the state changed!
5. Make your own action in testActions.js
6. Edit the testReducer.js to receive and change it's state based on that action!

Testing
---
[Jest Documentation](https://jestjs.io/docs/en/getting-started.html)
1. Create a unit test for your component
2. yarn test
3. Make sure it works

Workflow
---
1. Submit a PR to merge your tut-<First Name + Last Name> into tutorial
2. Use the PR template under .github folder or in the wiki
3. Assign reviewers and yourself as assignee on the right sidebar

Finally, the checks will run, someone will approve and you're officially a AGL Developer!
Please ping me if you have any questions and check out my tutorial branch tut-kdo if you get stuck!




