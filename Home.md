# Lifecycle

LC 1.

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

LC 2. 
```jsx
shouldComponentUpdate = (nextProps, nextState) => {
    console.log("nextProps===>>>", nextProps)
    console.log("nextState===>>>", nextState)
    return true
}

getSnapshotBeforeUpdate = () => {
    console.log("Test")
    // return null
    // return {message: "SanapShot!"}
}

componentDidUpdate = (prevProps, prevState, snapshot) => {
    console.log("Test")
    console.log("snapshot===>>", snapshot)
}
```
