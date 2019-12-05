# Frontend Routes

The components will be organized as such:
* Root
    - HashRouter
        * Provider
            - App
                * NavBar
                * Main
                * Footer

The following routes will rendered in our App between the NavBar and Footer.
* /
    - Splash/Home Page
* /login
    - Session Form
* /signup
    - Session Form
* /search?query_string
    - Business Index
        * BusinessIndexItem 
* /businesses/id
    - BusinessIndexItem
        * MenuIndexItem
        * AttributeListIndexItem
            - AttributesIndex
        * ReviewsIndex
            - ReviewsIndexItem
                * CommentsIndex
* /
   - Splash/Home Page
* /
   - Splash/Home Page
* /
   - Splash/Home Page
* /
   - Splash/Home Page