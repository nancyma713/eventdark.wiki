# Frontend Routes

Our components are organized as follows:
- `Root`
    - `App`
        - `NavBar`
        - (Main Component)
        - `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
- `/`
    - `Splash`
- `/signin`
    - `SessionForm`
- `/signin/signup`
    - `SessionForm`
- `/signin/login`
    - `SessionForm`
- `/users/:userId`
    - `Profile Component`
    - `EventIndex`
        - `EventIndexItem`
- `/users/:userId/favorites/events`
    - `EventIndex`
        - `EventIndexItem`
- `/create`
    - `EventForm`
- `/events/:eventId`
    - `EventShow`
- `/events/:eventId/edit`
    - `EventForm`
- `/all-events`
    - `EventIndex`
        - `EventIndexItem`