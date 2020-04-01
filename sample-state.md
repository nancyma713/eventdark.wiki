```javascript
{
  entities: {
    events: {
      1: {
        id: 1,
        title: "The Magicians",
        description: "Nothing around us is as it seems...and neither is the magic you think you know.",
        date: 2021/12/02 11:11:11,
        price: 69.99,
        ownerId: 1,
        categoryId: 1,
      },
      2: {
        id: 2,
        title: "Excision feat. The Evolution",
        description: "Are you ready to break your necks?",
        date: 2021/03/08 23:00:00,
        price: 49.99,
        ownerId: 2,
        categoryId: 1,
      },
      3: {
        id: 3,
        title: "A Night of Terror: Pandemic",
        description: "Escape a dark, eerie mansion as the world is overrun by zombies.",
        date: 2021/10/31 21:00:00,
        price: 39.99,
        ownerId: 3,
        categoryId: 2,
      }
    },
    users: {
      1: {
        id: 1,
        email: "dogs@dogs.com",
      },
      2: {
        id: 2,
        email: "headzombie@zombies.com",
        hostedEventIds: [3],
      }
    },
    categories: {
      1: {
        id: 1,
        name: "Music and Entertainment",
        eventIds: [1, 2, 3]
      }
    }
  },
  ui: {
    loading: true/false,
    modals: purchaseModal,
  },
  errors: {
    signup: ["Please enter a valid email address"],
    login: ["Incorrect password"],
  },
  session: { currentUserId: 1 }
}
```