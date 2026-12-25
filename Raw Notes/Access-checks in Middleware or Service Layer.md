---
tags:
  - quizz
  - design-principles
  - architecture
  - ksi
  - best-practices
---

# Where does each access check belong?

**Context:** You have an Express API for restaurants. Only admins can create a restaurant. A restaurant has one owner and many staff members, and each user belongs to at most one restaurant (`User.restaurantId`). The owner and the staff can both add dishes to it. The access token only holds the user's `id` and `role`. Right now the routes do every check:

```ts
// POST /restaurants
// POST /restaurants/:restaurantId/dishes
```

**Question:** You need to check that the user is signed in, that they're an admin (to create a restaurant), and that they own or work at the restaurant (to add a dish). Where would you put each check, and why?

> [!answer]- Answer
> | Question | Example | Where |
> |---|---|---|
> | Who are you? | valid token | middleware |
> | Can your **role** do this kind of action? | only admins create restaurants | middleware (`userRoles`) |
> | Can **you** do it on **this** record? | do you own or work at this restaurant? | service |
>
> The first two only need the token. The third needs the database. Middleware can query the database too, but this check is really a business rule, so it belongs with the business logic.
>
> You should drop `canAccessRestaurant` from the route, pass `req.user` to the service, and check there:
>
> ```ts
> // dish.service.ts
> create = async (restaurantId: string, user: Principal, data: CreateDishReq) => {
>   await restaurantAccessService.assertCan('canManageDishes', user, restaurantId);
>   // ...
> };
> ```
>
> `assertCan` loads the restaurant's `ownerId` and the user's `restaurantId`, then applies the rule:
>
> ```ts
> // restaurant.policy.ts
> canManageDishes: (user, restaurant, member) =>
>   restaurant.ownerId === user.id || member.restaurantId === restaurant.id,
> ```
>
> The cost: each new service method has to remember to call `assertCan`. Make it the first line, so a missing one is easy to spot in review.
>
> **General rule:** if the check only needs to know who the user is and their role, put it in middleware. If it depends on the user's link to a specific record, put it in the service.
>
> **Why:** With the check in middleware, only the route is protected. If a job, a script or another service calls `dishService.create`, nothing checks that the user owns or works at the restaurant. In the service, the check runs for every caller.
>
> **Principle:** Role-based authorization (what your role can do) vs resource-based authorization (what you can do on this record).
>
> **When this doesn't apply:** Checking this in middleware is a common pattern for nested routes. Every route under `/restaurants/:restaurantId/dishes` needs the same "owner or staff" check, so you can write it once for all of them. It's reasonable when those routes are the only way to reach the service.