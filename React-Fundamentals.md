# React Fundamentals

## Styling Components

## Communication Across Components
### Parent to Child Communication
The best way for a parent to notify a child is by using props.

### Child to Parent Communication
If you don't want to use event listeners, but want the child to notify the parent of something,
you should pass a function down. Basically, the parent creates a function, pass it to the child,
and the child will call it when something in it happens.

### Component to Component Communication
I've found that the best, cleanest way to do this is by dispatching and listening to events.
```javascript
function App1() {
  const handleClick = () => {
    window.dispatchEvent(new Event('app1 button clicked);
  }

  return (
    <button onClick={() => handleClick()}>Click Me!</button>
  )
}

export default App1;
```
```javascript
function App2() {
  window.addEventListener('app1 button clicked', () => console.log('heard click!'));

  return (
    <></>
  )
}

export default App2;
```

