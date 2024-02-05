# React Common Errors
## Execute vs Trigger
Do you know the difference between `() => <functionName>` and `<functionName>` is?
```javascript
window.addEventListener('overview scroll', () => setSelectedItem(0));
```
> [!IMPORTANT]
> In this case, we're passing a function `() => setSelectedItem(0)` as the second
argument of `addEventListener`. This means that when the `'overview scroll'` event 
occurs, the function will be executed and `setSelectedItem(0)` will be called. 
```javascript
window.addEventListener('overview scroll', setSelectedItem(0));
```
> [!WARNING]
> In this case, we're not passing a function as the second argument. We're directly
calling `setSelectedItem(0)`. It will immediately execute `setSelectedItem(0)` when 
the script runs and it won't be triggered by the `'overview scroll'` event.

## UseEffect
The React hook `useEffect` is used to perform side effects in functional components. 
This includes changing the DOM, fetching data, responding to resizes, and more. If 
there is a functional change, `useEffect` will be invoked.

But what's the difference between these two hooks? They do the same thing, don't they?

```javascript
useEffect(() => 
  const toggleNav = () => {
    setNavState((prevState) => (prevState === 'open' ? 'closed' : 'open');
  }

    window.addEventListener('click nav', toggleNav);

    return () => {
      window.removeEventListener('click nav', toggleNav);
    }
  }, [navState, sidebarState]);
```
> [!IMPORTANT]
> The major difference between the two hooks is that this has a dependency array with
the states `navState` and `sidebarState`. Anytime either of these states change, the 
hook will be re-run to ensure it uses the latest values. This means that every time
the event `'click nav'` is heard, `navState` will have its most up to date value. 
Similarly, if the `sidebarState` is changed, we need to update `navState`.

```javascript
useEffect(() => 
  const toggleNav = () => {
    setNavState((prevState) => (prevState === 'open' ? 'closed' : 'open');
  }

    window.addEventListener('click nav', toggleNav);

    return () => {
      window.removeEventListener('click nav', toggleNav);
    }
  }, []);
```
> [!WARNING]
> This case has an empty dependency array. This means that the values of our state
`navState` is captured at the time the effect was created and may not reflect the
latest state. Additionally, the cleanup function might be using variables that aren't
included in the dependency array which could cause side effects.

To understand how important this is, take a look at this example (of what **not** to do).
```javascript
useEffect(() => {
  // This effect captures 'count' without including it in the dependency array
  const intervalId = setInterval(() => {
    console.log(count); // Captures 'count' with its initial value, won't reflect the latest count
  }, 1000);

  return () => {
    // The cleanup function captures 'count', but it may use a stale value
    console.log(count);
    clearInterval(intervalId);
  };
}, []); // 'count' is not in the dependency array
```
> [!WARNING]
> If `count` changes, the effect won't be re-run and the cleanup function will
use the outdated value of `count`. This will cause synchronization issues.

## Passing Props
## States vs Local Vars
## Refs vs Element Ids