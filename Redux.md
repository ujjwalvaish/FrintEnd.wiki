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