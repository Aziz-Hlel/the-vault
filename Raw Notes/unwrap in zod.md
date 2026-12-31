---
tags:
  - libraries/typescript/zod
  - quizz
---

- `.unwrap()` removes the `.nullable()` layer and gives back the plain value inside it. So in the query schema:

```ts
const field = z.string().nullable()                // string | null
const requiredField = field.unwrap()               // stage
requiredField.optional()                           // stage | undefined
```

- Use case :
	- you're using the base schema approach , you have an Enum field that's also nullable and you're making list api with that field as a filter, instead of redeclaring another variable with required schema for that field without the nullable you just add  `.unwrap()` and barabin barabom