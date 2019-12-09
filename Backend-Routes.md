# Backend Routes

## **_HTML_**

* _GET /_ 
    - controllers/StaticPagesController#root -> views/root.html
    - Renders home page with a navigation bar which includes all attributes

## **_API Endpoints_**

### users 
* _GET api/users_
    - Returns all users.
* _GET api/users/:userId_
    - Returns a user based on wildcard id.
* _POST api/users_ 
    - Sign-up for an account

### session 
* _POST api/session_ 
    - Log-in to your account
* _DELETE api/session_ 
    - Log-out of your account

### businesses
* _GET api/businesses_ 
    - Returns businesses filtered by _data_ and _params_.
* _GET api/businesses/id_ 
    - Returns a business.
.
### ratings/reviews
* _GET api/businesses/id/reviews_ 
    - Returns all reviews for a business.
* _POST api/businesses/id/reviews_ 
    - Creates a review for a business.
* _PATCH api/businesses/id/reviews/id_ 
    - Edits a review.
* _DELETE api/reviews/id_ 
    - Removes a review.