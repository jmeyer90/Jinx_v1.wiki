# Backend Routes

## **_HTML_**

* _GET /_ 
    - controllers/StaticPagesController#root -> views/root.html
    - Renders home page with navigation bar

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
    - Edit a business.
* _DELETE api/businesses/id_ 
    - Remoes a bussiness
.
### ratings/reviews
* _GET /_ 
    controllers/StaticPagesController#root -> views/root.html

### comments
* _GET /_ 
    controllers/StaticPagesController#root -> views/root.html

### menu
* _GET /_ 
    controllers/StaticPagesController#root -> views/root.html

### attribute lists
* _GET /_ 
    controllers/StaticPagesController#root -> views/root.html

### menus
* _GET /_ 
    controllers/StaticPagesController#root -> views/root.html
