### React
* [Top 10-2016](https://medium.mybridge.co/react-js-top-10-articles-in-november-b3c378ae8daa#.prvs07gxt)
* [Top 10-2017](https://medium.mybridge.co/react-js-top-10-articles-of-the-year-v-2017-e95092964e49#.ai85p4sjw)
* [React patterns](https://github.com/krasimir/react-in-patterns)
* [Reactive MVC and the Virtual DOM](http://futurice.com/blog/reactive-mvc-and-the-virtual-dom)

### Redux 
* [A cartoon intro to REDUX](https://code-cartoons.com/a-cartoon-intro-to-redux-3afb775501a6#.24k02of86)
* [Leveling Up with React: Redux](https://css-tricks.com/learning-react-redux/)
* [ReactJS Redux, the Right Way](https://reactjs.co)
* [Solving Redux’s shortcoming in 150 LOCs](https://medium.com/@matt.krick/solving-redux-s-shortcoming-in-150-locs-540979ce6cf9#.h5rm42z42)
* [How to handle state in React](https://medium.com/react-ecosystem/how-to-handle-state-in-react-6f2d3cd73a0c#.2290ekr6f) and [How to handle React context in a reliable way.](How to handle React context in a reliable way.)

### Immutable
* [Introduction to Immutable.js and Functional Programming Concepts](https://auth0.com/blog/intro-to-immutable-js)

### Books 
* [Redux without profanity](https://tonyhb.gitbooks.io/redux-without-profanity/content/index.html)
* [React in depth](https://developmentarc.gitbooks.io/react-indepth)

### Patterns
* http://reactpatterns.com/
* https://github.com/krasimir/react-in-patterns


### Saga

### Others
* https://github.com/enaqx/awesome-react#real-apps

### Notes
- Component vs PureComponent

The major difference between React.PureComponent and React.Component is PureComponent does a shallow comparison on state change. It means that when comparing scalar values it compares their values, but when comparing objects it compares only references. It helps to improve the performance of the app.

You should go for React.PureComponent when you can satisfy any of the below conditions.

1. State/Props should be an immutable object
2. State/Props should not have a hierarchy
3. You should call forceUpdate when data changes


