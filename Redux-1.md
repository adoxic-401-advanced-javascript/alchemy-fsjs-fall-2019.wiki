Redux is a small library that helps manage state across React apps by helping to create a an object outside of the application tree. If you want to modify the state held in the store you have to create an object to do so.  And then use that object. The objects that are used to update using dispatches which are the objects mentioned.  Each one has type that describes the action that is being taken and a playload that in the updated state.

Redux also heavily uses reducers which I don't super understand. You can also getState from the Redux store.

Redux also has a built in mock store for testing in jest with enzyme. 