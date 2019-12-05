# Backend Routes

## **_HTML_**

* _GET /_ 
    - controllers/StaticPagesController#root -> views/root.html
    - Renders home page with a navigation bar which includes all attributes

## **_API Endpoints_**

### users 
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
* _POST api/businesses_ 
    - Creates a business.
* _PATCH api/businesses/id_ 
    - Edits a business.
* _DELETE api/businesses/id_ 
    - Removes a business.
.
### ratings/reviews
* _GET api/businesses/id/reviews_ 
    - Returns all reviews for a business.
* _GET api/businesses/id/reviews/id_
    - Returns a review for a business.
* _POST api/businesses/id/reviews_ 
    - Creates a review for a business.
* _PATCH api/businesses/id/reviews/id_ 
    - Edits a review.
* _DELETE api/reviews/id_ 
    - Removes a review.

### comments
* _GET api/businesses/id/reviews/id/comments_ 
    - Returns all comments for a review.
* _GET api/businesses/id/reviews/id/comments/id_
    - Returns a comment for a review.
* _POST api/businesses/id/reviews/id/comments/id_ 
    - Creates a comment for a review.
* _PATCH api/businesses/id/reviews/comments/id_ 
    - Edits a comment for a review.
* _DELETE api/comments/id_ 
    - Removes a comment.

### menu
* _GET api/businesses/id/menus_ 
    - Returns all menus for a business (lunch, dinner, etc).
* _GET api/businesses/id/menus/id_
    - Returns a menu for a business.
* _POST api/businesses/id/menu_ 
    - Creates a menu for a business.
* _PATCH api/businesses/id/reviews/id_ 
    - Edits a menu.
* _DELETE api/reviews/id_ 
    - Removes a menu.

### attribute lists
* _GET api/businesses/id/attributes_ 
    - Returns an attribute list containing all attributes for a business (lunch, dinner, etc).
* _GET api/businesses/id/attributes/id_
    - Returns an attribute list for a business.
* _POST api/businesses/id/attributes_ 
    - Creates an attribute list for a business.
* _PATCH api/businesses/id/attributes/id_ 
    - Edits an attribute list.
* _DELETE api/attributes/id_ 
    - Removes an attribute list and all attributes.

### menus
* _GET /_ 
    controllers/StaticPagesController#root -> views/root.html
