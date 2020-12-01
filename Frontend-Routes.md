User-facing routes

## `/login`

Log In Page

### API Routes Used

- [`POST /api/session`](./API-Documentation#sign-up)

## `/signup`

Sign Up page

### API Routes Used

- [`POST /api/users`](./API-Documentation#sign-up)

## `/home`

Authentication required to access

Navigation bar, list of laughs, laugh creation form, laugh edit form, laugh
delete button, a create/delete laugh review button

### API Routes Used

- [`GET /api/laughs`](./API-Documentation#retrieve-all-laughs)
- [`POST /api/laughs`](./API-Documentation#create-a-laugh)
- [`POST /api/laughs/:id/reviews`](./API-Documentation#review-a-laugh)
- [`DELETE /api/laughs/:id/reviews`](./API-Documentation#delete-a-review)
- [`PUT /api/laughs/:id`](./API-Documentation#edit-a-laugh)
- [`DELETE /api/laughs/:id`](./API-Documentation#delete-a-laugh)

## `/laughs/:id`

Authentication required to access

Navigation bar, details for specified chirp, chirp edit form, chirp
delete button, chirp like/unlike button

### API Routes Used

- [`GET /api/laughs`](./API-Documentation#retrieve-a-single-chirp)
- [`POST /api/laughs/:id/reviews`](./API-Documentation#like-a-chirp)
- [`DELETE /api/laughs/:id/reviews`](./API-Documentation#unlike-a-chirp)
- [`PUT /api/laughs/:id`](./API-Documentation#edit-a-chirp)
- [`DELETE /api/laughs/:id`](./API-Documentation#delete-a-chirp)
