It is recommended to use the spread (...) operator in Redux for altering objects state.  The other option is Object.assign but it is very verbose and hard to read so it is not recommended. 

One of the core design features of Redux is unidirectional data flow it also batches all of your data together to create a more predictable state responsiveness. To maintain this order it is not recommended to make api calls or to bring in to much outside data inside of your reducers, you want to get the same results with the same data every time. 

Combine reducers allows you to put all of your reducers into one state tree that is accessible to the whole app.