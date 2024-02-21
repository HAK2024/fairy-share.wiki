## Client
* Directory structure

```
/app
  /components
  /layout
```

* Filename should be camel case `useLoginForm`, but component should be pascal case `LoginForm`.

* Always export the file you created through the `index.ts` file under each directory. And when you use it, import from `index.ts`.  

* Props type name

```js
type XXXProps = {
  name: string
  email: string
}
``` 

* If you add global usage components, add them to the storybook.
