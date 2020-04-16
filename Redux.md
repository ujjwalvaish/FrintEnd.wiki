# Redux 
### PHILOSOPHY
1. Action Creators - js functions that return actions (js objects))
2. Actions - js objects having two properties:  type and payload
3. Dispatch - distributes incoming action to all reducers
4. Reducer - takes in action and current value of state, and acts on the action to return the NEW state
5. State - combined value of state

### REDUX functions
1. combineReducers() - takes in all the reducers
2. createStore() - creates a redux store taking in the combined value of Reducers

### STORE functions
1. store.dispatch() - takes in an action, and distributes it to all reducers
2. store.getState() - gets the current state of the sore

#### Reference - https://codepen.io/sgrider/pres/oQjBvG

### CODE
`console.clear();`

`// People dropping off a form (Action Creators)`
`const createPolicy = (name, amount) => {`
  `return { // Action (a form in our analogy)`
    `type: 'CREATE_POLICY',`
    `payload: {`
      `name: name,`
      `amount: amount`
    `}`
  `};`
`};`

`const deletePolicy = (name) => {`
  `return {`
    `type: 'DELETE_POLICY',`
    `payload: {`
      `name: name`
    `}`
  `};`
`};`

`const createClaim = (name, amountOfMoneyToCollect) => {`
  `return {`
    `type: 'CREATE_CLAIM',`
    `payload: {`
      `name: name,`
      `amountOfMoneyToCollect: amountOfMoneyToCollect`
    `}`
  `};`
`};`


`// Reducers (Departments!)`
`const claimsHistory = (oldListOfClaims = [], action) => {`
  `if (action.type === 'CREATE_CLAIM') {`
    `// we care about this action (FORM!)`
    `return [...oldListOfClaims, action.payload];`
  `}`
  
  `// we don't care the action (form!!)`
  `return oldListOfClaims;`
`};`

`const accounting = (bagOfMoney = 100, action) => {`
  `if (action.type === 'CREATE_CLAIM') {`
    `return bagOfMoney - action.payload.amountOfMoneyToCollect;`
  `} else if (action.type === 'CREATE_POLICY') {`
    `return bagOfMoney + action.payload.amount;`
  `}`
  
  `return bagOfMoney;`
`};`

`const policies = (listOfPolicies = [], action) => {`
  `if (action.type === 'CREATE_POLICY') {`
    `return [...listOfPolicies, action.payload.name];`
  `} else if (action.type === 'DELETE_POLICY') {`
    `return listOfPolicies.filter(name => name !== action.payload.name);`
  `}`
  
  `return listOfPolicies;`
`};`

`const { createStore, combineReducers } = Redux;`

`const ourDepartments = combineReducers({`
  `accounting: accounting,`
  `claimsHistory: claimsHistory,`
  `policies: policies`
`});`

`const store = createStore(ourDepartments);`

`createPolicy('Alex', 20)`
`createClaim('Alex', 120)`
`deletePolicy('Alex')`

`store.dispatch(createPolicy('Alex', 20));`
`store.dispatch(createPolicy('Jim', 30));`
`store.dispatch(createPolicy('Bob', 40));`

`// store.dispatch(createClaim('Alex', 120));`
`// store.dispatch(createClaim('Jim', 50));`

`// store.dispatch(deletePolicy('Bob'));`

`console.log(store.getState());`