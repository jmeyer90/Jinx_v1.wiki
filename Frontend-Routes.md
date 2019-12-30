# Frontend Routes

The components will be organized as such:
* Root
    - HashRouter
        * Provider
            - App
                * NavBar
                * Main
                * Footer

The following routes will render in our App between the NavBar and Footer.
* /
    - Splash/HomePage

* /login
    - SessionForm

* /signup
    - SessionForm

* /search?query_string
    - BusinessIndex
        * BusinessIndexItem

    - MapComponent
        * Interactive Component

* /businesses/id
    - BusinessShowItem

        - MapComponent
            * Interactive Component

        * ReviewsIndex
            - ReviewsIndexItem

                * CommentsIndex

                    - CommentsIndexItem (Nested children comments)

        * MenuIndexItem ( Bonus )
        * AttributeListIndexItem ( Bonus )
            - AttributesIndex
