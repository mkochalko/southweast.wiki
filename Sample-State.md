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
        flights: {
            1: {
                id: 1,
                departureCity: 'SAN',
                arrivalCity: 'SFO',
                departureTime: "10:35AM",
                date: "01/15/2020"
            }
            2: {
                id: 2,
                departureCity: 'SFO',
                arrivalCity: 'SAN',
                departureTime: "02:35PM",
                date: "01/18/2020"
            }
        };
        trips: {
            1: {
                id: 1,
                userId: 1,
                tripCode: 'GB8352',
                departureFlightId: 1,
                returnFlightId: 2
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