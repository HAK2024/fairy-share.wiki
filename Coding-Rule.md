## Backend
* Directory structure : MVP

```
.
└── src/
    ├─ models/
    ├─ controllers/
    ├─ routes/
    ├─ middleware/
    ├─ config/
    │  ├─ db/
    ├─ utils/
    ├─ types/

```

## Client
* Directory structure : Separated by feature

```
.
└── app/
    ├─ _components/
    │  ├─ elements/
    │  │  ├─ button/
    │  │  │  ├─ Button.tsx
    │  │  │  └─ stories/
    │  │  │  │  └──  Button.stories.tsx
    │  │  │  ├─ index.ts
    │  ├─ layouts/
    │  │  ├─ header/
    │  │  │  ├─ Header.tsx
    │  │  │  └─ stories/
    │  │  │  │  └── Header.stories.tsx
    │  │  │  ├─ index.ts
    ├── (auth)/
    │   ├── hooks/
    │   |   └──  useAuth.ts
    │   │   ├─ index.ts
    │   ├── components/
    │   |   └──  CreateAccountForm.tsx
    │   |   └──  LoginForm.tsx
    │   │   └──  index.ts
    │   ├── create-account/
    │   │   └── page.tsx
    │   └── login/
    │       └── page.tsx
    ├── task/
    │   ├── hooks/
    │   |   └──  useTaskAreate.ts
    │   │   ├─ index.ts
    │   ├── components/
    │   |   └──  TaskForm.tsx
    │   │   └──  index.ts
    │   ├── create/
    │   │   └── page.tsx
    ├── _hooks/
    │   └── use-xxxx.ts
    │   └── index.ts
    ├── _utils/
    ├── _const/
    ├── _providers/
    ├── _constants/
    ├── _types/
    ├── _styles/
    ├── page.tsx
    ├── layout.tsx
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

* Testing rule is below
  * If the feature is crucial for the app, write the test
  * If the feature is too complicated and hard to test manually, write the test
