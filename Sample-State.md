{
+ entities: {
    - users: {

            1: {
                id: 1,
                email: "SwirlinMerlin@magic.com",
                authored_reviews: {1,2}, 
                authored_comments: {1,4}
            },
            2: {
                id: 2,
                email: "BoyWhoLived@hogwarts.edu",
                authored_reviews: {3}, 
                authored_comments: {2}
            },
            3: {
                id: 3,
                email: "G-Dalf@newZealandTourism.gov",
                authored_reviews: {},
                authored_comments: {3,7}
            },
            3: {
                id: 4,
                email: "TheDarkLord@foxnews.com",
                authored_reviews: {4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20} ,
                authored_comments: {5,6,8,9}
            },
        },
    - businesses: {

            1: {
                id: 1,
                name: "Filona's Fanciful Foods",
                address: "123 Fake St",
                type: 1,
                lat: 445.028428,
                long: 983.9850249,
                phone number: "718-123-4567",
                website: "www.fifafoods.com",
                attribute_list: 1,
                menu: 1,
                reviews_ratings: {5,7,11,14},
                owner: 17
            },
            2: {
                id: 2,
                name: "Randery's Rambunctious Raclettery",
                address: "46 Example Rd",
                type: 1,
                lat: 545.028428,
                long: 783.9850249,
                phone number: "718-098-7654",
                website: "www.rararacclettes.com",
                img_url: "file/path/2",
                attribute_list: 2,
                menu: 2,
                reviews_ratings: {4,7,8,13},
                owner: 32
            },
            3: {
                id: 3,
                name: "Windburg's Wonderful Wands",
                address: "4671 Somewhere Ave",
                type: 3,
                lat: 489.028428,
                long: 793.9850249,
                phone number: "718-765-4321",
                website: "www.wickedwands.com",
                img_url: "file/path/3",
                attribute_list: 3,
                menu: null,
                reviews_ratings: {21,34,36,43},
                owner: 9
             }
        },
    - reviewsRatings: {

            1: {
                id: 1,
                user_id: 1,
                business_id: 3,
                rating: 5,
                title: "What a wand!",
                body: "....",
                img_url: null,
                comments: {2,3}
                }
            2: {
                id: 2,
                user_id: 2,
                business_id: 2,
                rating: 4,
                title: "Mighty Melty",
                body: "....",
                img_url: "file/path/5",
                comments: {1}
                }
            3: {
                id: 3,
                user_id: 4,
                business_id: 1,
                rating: 0.5,
                title: null,
                body: null,
                img_url: null,
                comments: {}
                }
        },
    - attribute_lists: {

            1: {
                id: 1,
                business_id: 1,
                price_rating: 3,
                created_at: datetime,
                updated_at: datetime,
                hours_of_operation: {1,2,3,4,5,6,7}
                cuisine: {1,4},
                neighborhood: 8,
                services: null,
                misc_attributes: {1,4,7}
                }
            2: {
                id: 2,
                business_id: 2,
                price_rating: 3,
                created_at: datetime,
                updated_at: datetime,
                hours_of_operation: {1,8,9,4,5,10,11},
                cuisine: {5},
                neighborhood: 1,
                services: null,
                misc_attributes: {1,4,7}
                }
            3: {
                id: 3,
                business_id: 3,
                price_rating: 2,
                created_at: datetime,
                updated_at: datetime,
                hours_of_operation: {1,2,9,4,5,10,7}
                cuisine: null,
                neighborhood: 4,
                services: {4,7},
                misc_attributes: {1,4,7}
                }
        },

    - services: {

            1: {
                id: 1,
                name: "Wand Repair",
                }
            2: {
                id: 2,
                name: "Dragon Cleaning",
                }
            3: {
                id: 3,
                name: "Broom Maintenance",
                }
       },

    - neighborhoods: {

            1: {
                id: 1,
                name: "Williamsburg",
                }
            2: {
                id: 2,
                name: "East Village",
                }
            3: {
                id: 3,
                name: "Hell's Kitchen",
                }
       },
    - hours_of_operation: {

            1: {
                id: 1,
                day: "Mon"
                open: 8:00, 
                close: 22:00
                }
            2: {
                id: 2, 
                day: "Tues:"
                open: 9:00, 
                close: 22:00
                }
            3: {
                id: 3,
                day: "Wed"
                open: 10:00, 
                close: 22:00 
        },
    - cuisine: {

            1: {
                id: 1,
                name: "American",
                }
            2: {
                id: 2,
                name: "Brunch",
                }
            3: {
                id: 3,
                name: "French",
                }
       },
    - misc_attributes: {

            1: {
                id: 1,
                name: "Open late",
                }
            2: {
                id: 2,
                name: "Good for groups",
                }
            3: {
                id: 3,
                name: "Full bar",
                }
       },
    - menus: {

            1: {
                id: 1,
                business_id: 1,
                menu_items: {1,2,3,4,5,6,7,8,9,10,11,12},
                }
            2: {
                id: 2,
                business_id: 2,
                menu_items: {13,14,15,16,17,18,19,20},
                }
        },
    - menuItems: {

            1: {
                id: 1,
                menu_id: 1,
                title: 1,
                price: 10,
                description: 1,
                img_url: "file/path/6"
                }
            2: {
                id: 2,
                menu_id: 1,
                title: 1,
                price: 12.50,
                description: 1,
                img_url: "file/path/7"
                }
            3: {
                id: 3,
                menu_id: 1,
                title: 1,
                price: 16,
                description: 1,
                img_url: "file/path/8"
                }
        },
    - comments: {

            1: {
                id: 1,
                user_id: 1,
                business_id: 3,
                rating_review_id: 2,
                parent_id: null,
                body: "....",
                created_at: datetime,
                updated_at: datetime,
                children: {7,13}
                }
            2: {
                id: 2,
                user_id: 2,
                business_id: 1,
                rating_review_id: 1,
                parent_id: null,
                body: "....",
                created_at: datetime,
                updated_at: datetime,
                children: {5}
                }
            3: {
                id: 3,
                user_id: 3,
                business_id: 3,
                rating_review_id: 2,
                parent_id: 1,
                body: "....",
                created_at: datetime,
                updated_at: datetime,
                children: {}
                }
       }

    }
+ ui: {
    - search / filter: object / hash containing instances of attributes
    - map: utilizes a library / gem / node
    }
+ errors: {
    - sign-in: ["Invalid username/password"],
    - sign-up: ["Password must be at least 6 characters"],
    - sign-up: ["Username already taken"],
    - sign-up: ["There is already an account associated wit this email"],
    - sign-up: ["Businesses must have a #{ missing item(s) }"],
    - posting a review / rating: ["Must include rating"],
    - creating a menu item: ["Items must have a #{ title / price }"],
    - creating hours of operation: ["Must include #{ day / opening time / closing time }"],
    - selecting attributes: ["Attribute must include #{ missing item(s) }"]

    }
+ session: { 
    - currentUserId: 14 
    }

}