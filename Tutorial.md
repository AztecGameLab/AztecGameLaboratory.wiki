<span role="img" aria-label="Books">📚</span> Getting Started
---
Let's learn how to develop simple pieces of the website to prepare you for coding the actual site!

> **Lost? Make sure to read the README.md first!**

> **Stuck? Check out branch `tut-kdo` for reference!**

1. Pull the branch called `tutorial`
2. Create a branch `tut-<First Name Initial + Last Name>` from the tutorial branch
```
First Name: Kevin (k)
Last Name: Do (do)
Branch name: tut-kdo
``` 
3. With VSCode open, open the terminal and type `yarn` (You should be in the AztecGameLaboratory directory!)
```
C:\Users\YOUR_COMPUTER_NAME\WHERE_THE_REPO_WAS_CLONED\AztecGameLaboratory> yarn
```
4. Start your development locally on your computer with `yarn start`
5. Open the `tutorial` folder located in `src/`
6. Create your own folder as `tut-<First Name Initial + Last Name>` within the `tutorial` folder
```
First Name: Andrew (a)
Last Name: De Leon (deleon)
Folder name: tut-adeleon
``` 
7. Change directory to the folder you just created

<span role="img" aria-label="Atom Symbol">⚛️</span> React
---
[React Documentation](https://reactjs.org/docs/hello-world.html)
1. Create a file named `Tutorial.js`
2. Create a class component within the file you just made `<First Name + Last Name> + Tutorial`
>[Git Commit Reference](https://github.com/AztecGameLab/AztecGameLaboratory/commit/58cabcfaf9a9e132d5480bf6ba7bb25ceb6e73b1)
```
import React, { Component } from "react";

class KevinDoTutorial extends Component {
  render() {
    return ();
  }
}

export default KevinDoTutorial;
```
3. Create a functional component and add it to your class component
```
import React, { Component } from "react";

class KevinDoTutorial extends Component {
    state = {
        count: 0
    };

    onClickHandleCount = e => {
        this.setState({
            count: (this.state.count += 1)
        });
    };

    render() {
        return (
            <React.Fragment>
                <FunctionalComponent />
                <button onClick={this.onClickHandleCount}>Click me to increase count!</button>
                Count: {this.state.count}
            </React.Fragment>
        );
    }
}

const FunctionalComponent = () => {
    return <h1>Hi, I am a FunctionalComponent</h1>;
};

export default KevinDoTutorial;
```
3. Import that component you just made in `App.js`
>[Git Commit Reference](https://github.com/AztecGameLab/AztecGameLaboratory/commit/6213330bb5a4a178847a783d540813599b2aa86b)
```
import KevinDoTutorial from "./tutorial/tut-kdo/Tutorial";

...

class App extends Component {
  render() {
    return (
      <div className="App">
        ...
        <KevinDoTutorial />
      </div>
    );
  }
}

export default App;
```

<span role="img" aria-label="Atom Symbol">⚛️</span> Redux
---
[Redux Documentation](https://redux.js.org/)
[Reselect Documentation](https://github.com/reduxjs/reselect)
1. Import react-redux
2. Connect your component
3. Add mapStateToProps
4. Use a selector to retrieve testData
5. Display testData.test within your tutorial component
>[Git Commit](https://github.com/AztecGameLab/AztecGameLaboratory/commit/38b5fc008f748da34d797fdbb90bc739df77cc02)

Redux Actions
---
1. Add a mapDispatchToProps to your component
2. Import testAction
3. Create a button to use the testAction 
>[Git Commit](https://github.com/AztecGameLab/AztecGameLaboratory/commit/e08cefed7ff03319e5edce8e20f93e9bd73b959e)
4. Observe that in Redux Dev Tools that the state changed!
5. Make your own action in testActions.js
6. Edit the testReducer.js to receive and change it's state based on that action!
>[Git Commit](https://github.com/AztecGameLab/AztecGameLaboratory/commit/4da94213f018e395c9f2a2d11ce115f4b797a257)

Testing
---
[Jest Documentation](https://jestjs.io/docs/en/getting-started.html)<br/>
Install the prerequisites for using jest with React:<br/>
* Enzyme Adapter for React v16:<br/>
yarn --save-dev enzyme enzyme-adapter-react-16

1. Refactor counter in tutorial to its own Component
>[Git Commit for Tutorial](https://github.com/AztecGameLab/AztecGameLaboratory/blob/a25e6584f3822138784bd832635a148410ebc45f/src/tutorial/tut-jzou/Tutorial.js) <br/>
>[Git Commit for Counter](https://github.com/AztecGameLab/AztecGameLaboratory/blob/c52b5af8144a4bf8a89cfe36b4661fe42557d01e/src/tutorial/tut-jzou/Counter.js)
2. Create a unit test for your component
>[Git Commit](https://github.com/AztecGameLab/AztecGameLaboratory/blob/c52b5af8144a4bf8a89cfe36b4661fe42557d01e/src/tutorial/tut-jzou/Counter.test.js)
2. yarn test and make sure all tests pass
>[Git Commit](https://github.com/AztecGameLab/AztecGameLaboratory/commit/67588cbce73a02568d2b4d2db81757182c7322b4)

Workflow
---
1. Submit a PR to merge your tut-<First Name + Last Name> into tutorial

<img width="803" alt="screen shot 2018-09-12 at 6 51 01 pm" src="https://user-images.githubusercontent.com/18412636/45462431-9eda1780-b6bc-11e8-8fe9-7d0e87e84b9e.png">

2. Use the PR template under .github folder or in the wiki
3. Assign reviewers and yourself as assignee on the right sidebar

>[My Example PR Here](https://github.com/AztecGameLab/AztecGameLaboratory/pull/2)

Finally, the checks will run, someone will approve and you're officially a AGL Developer!
Please ping me if you have any questions and check out my tutorial branch tut-kdo if you get stuck!




