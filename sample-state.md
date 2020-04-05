```javascript
{
  entities: {
    events: {
      1: {
        id: 1,
        title: "The Magicians",
        description: "Nothing around us is as it seems...and neither is the magic you think you know.",
        startDate: 2021/12/02 11:11:11,
        endDate: 2021/12/03 01:11:11,
        ownerId: 1,
        category: Entertainment,
      },
      2: {
        id: 2,
        title: "Excision feat. The Evolution",
        description: "Are you ready to break your necks?",
        startDate: 2021/03/08 23:00:00,
        endDate: 2021/03/09 04:00:00,
        ownerId: 2,
        category: Music,
      },
      3: {
        id: 3,
        title: "A Night of Terror: Pandemic",
        description: "Escape a dark, eerie mansion as the world is overrun by zombies.",
        startDate: 2021/10/31 21:00:00,
        endDate: 2021/10/31 23:00:00,
        ownerId: 3,
        category: Activities,
      }
    },
    users: {
      1: {
        id: 1,
        firstName: Clifford,
        lastName: the Big Red Dog,
        email: "dogs@dogs.com",
        registeredEventIds: [1, 2],
        bookmarkedEventIds: [3],
      },
      2: {
        id: 2,
        firstName: Bob,
        lastName: Scares,
        email: "headzombie@zombies.com",
        hostedEventIds: [3],
        registeredEventIds: [2, 3],
        bookmarkedEventIds: [1],
      }
      3: {
        id: 3,
        firstName: Jeff,
        lastName: Abel,
        email: "excision@headbangers.com",
        hostedEventIds: [2],
        registeredEventIds: [2],
      }
    }
  },
  ui: {
    loading: true,
    modals: 'registrationModal',
  },
  errors: {
    signup: ["Please enter a valid email address"], ["Password must be a minimum of 6 characters"],
    login: ["Incorrect password"],
  },
  session: { currentUserId: 1 }
}
```