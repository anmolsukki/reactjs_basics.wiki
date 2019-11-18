# Lifecycle

```jsx
shouldComponentUpdate = (nextProps, nextState) => {
    console.log("nextProps===>>>", nextProps)
    console.log("nextState===>>>", nextState)
    return true
}

componentWillUpdate = (nextProps, nextState) => {
    console.log("nextProps===>>>", nextProps)
    if(this.state === nextState) {
        this.setState({
        })
    }
}
```
