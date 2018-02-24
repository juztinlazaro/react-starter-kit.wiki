### Please use ES6 if you can

#### https://github.com/lukehoban/es6features
#### http://es6katas.org/
#### https://redux.js.org/docs/recipes/reducers/ImmutableUpdatePatterns.html




  ```
  // good 
  return {
    ...state,
    TodoList: TodoList.concat(todo),
    TodoNames: TodoNames.concat(name)
  }
  
  // better
  return {
    ...state,
    TodoList: [...TodoList, todo],
    TodoNames: {
       ...todoNames,
       names,
    }
  }
  ```


  ```
   // good
  function todo(tile) {
    return title
  }

  // better
  const todo = title => title
  ```