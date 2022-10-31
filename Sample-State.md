``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "Heather",
                lastName: "Park",
                email: "heatherpark201@gmail.com",
                username: 'heatherpark'
            },  
            2: {
                id: 2,
                firstName: "Ian",
                lastName: "Verger",
                email: "IanVerger@gmail.com",
                username: 'ianlovesbravo'
            }
        },
        activities: {
            1: {
                id: 1,
                title: "Ziplining through Desert",
                streetAddress: "555 West Road",
                city: "Moab",
                state: "Utah",
                zipCode: 34543,
                country: "USA",
                type: "Adventure",
                max_guests: 5,
                price: "$50",
                lng: -143.4543,
                lat: 453.3433
            },
            1: {
                id: 2,
                title: "Whalewatching",
                streetAddress: "20 Cali Way",
                city: "San Frnacisco",
                state: "California",
                zipCode: 34543,
                country: "USA",
                type: "Sight Seeing",
                max_guests: 10,
                price: "$120",
                lng: -14.4543,
                lat: 4.3433
            },
            
        comments: {
            500: {
                id: 34,
                reviewerId: 1,
                activityId: 2,
                body: "Let's def do this I'm exctedd",
                upVote: true
            }
        }
    },
    ui: {
       loading: true/false,
       modal: true/false
    },
    errors: {
       login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 1 }
}

```