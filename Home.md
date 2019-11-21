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

#### LS3:-

```jsx
componentWillUnmount() {
    console.log("unmount===>>")
}
```
Note:- Run right before the component is removed (cleanUp Work).


#### Hooks1

```jsx
useEffect(() => {
    console.log("useEffect===>>")
    setTimeout(() => {
        alert("saved data to cloud")
    }, 1000)
}, [])
```

Note:- [ ] point all the variable or data.

we can write [ ] as requirement else not

we can write multiple useEffect
