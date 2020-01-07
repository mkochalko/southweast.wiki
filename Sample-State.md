```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "mkochalko",
                firstName: "Matt",
                lastName: "K",
                address: "123 House St."
                city: "Homesville"
                state: "California"
                zipCode: 94000
                phoneNumber: "18005557777"
                email: "matt@gmail.com",
                birthDate: 03/21/1992,
                points: 100000,
                trips: [1, 2, 3],
                watchList: [4, 5]
            }
        }, 
        cities: {
            1: {
                id: 1,
                name: 'San Francisco',
                nameAbbreviation: 'SFO',
                flights: [1]
            }
            2: {
                id: 2,
                name: 'San Diego',
                nameAbbreviation: 'SAN',
                flights: [2]
            }
            3: {
                id: 3,
                name: 'Los Angeles',
                nameAbbreviation: 'LAX',
                flights: []
            }
            4: {
                id: 4,
                name: 'Denver',
                nameAbbreviation: 'DEN',
                flights: []
            }
        };
        flights: {
            1: {
                id: 1,
                departureCity: 2,
                arrivalCity: 1,
                departureTime: "10:35AM",
                date: "01/15/2020"
            }
            2: {
                id: 2,
                departureCity: 1,
                arrivalCity: 2,
                departureTime: "02:35PM",
                date: "01/18/2020"
            }
        };
        trips: {
            1: {
                id: 1,
                userId: 1,
                tripNumber: 'GB8352',
                departureFlightNumber: 1,
                returnFlightNumber: 2
            }
        },
        watchList: {
            1: {
                id: 1,
                userId: 1,
                tripId: 1
            }
        }
    },
    ui: {

    },
    errors: {

    },
    session: { currentUserId: 1 }
}
```