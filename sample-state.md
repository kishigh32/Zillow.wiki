```javascript
{
  entities: {
    houses: {
      1: {
        id: 1,
        address: "1600 Pennsylvania Ave NW Washington, DC 20500-0003 United States",
        features: "2 bed 2 bath, 2000 square feet",
      },
      2: {
        id: 2,
        address: "1061 Market St San Francisco, CA 94103 United States",
        features: "2 bed 1.5 bath, 1950 square feet",
      }
    },
    users: {
      1: {
        id: 11,
        username: "hey",
        email: "hey@gmail.com"
      }
    },
    list: {
        1: {
           id: 1, 
           loggedin_id:11,
           name: "houses to buy",
           houses: [id1, id2]
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    houseLokkup: ["Incorrect address"],
  },
  session: { currentUserId: 25 }
}
```