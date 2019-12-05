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
    - Splash/HomePage

* /login
    - SessionForm

* /signup
    - SessionForm

* /search?query_string
    - BusinessIndex

        * BusinessIndexItem 

* /businesses/id
    - BusinessIndexItem
        * MenuIndexItem
        * AttributeListIndexItem
            - AttributesIndex

        * ReviewsIndex
            - ReviewsIndexItem

                * CommentsIndex

                    - CommentsIndexItem (Nested children comments)
