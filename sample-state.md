```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Joe333",
        email: "joe333@gmail.com",
        groupIds: [1,2,3],
        eventIds: [1,2,3],
        leaderIds: [1]
      }
      2: {
        id: 2,
        username: "mark333",
        email: "mark333@gmail.com"
        groupIds: [3,4,5,6],
        eventsIds: [3,4,5,6]
        leaderIds: [3,6]
      }
    }
    groups: {
      1: {
        id: 1,
        groupname: "NycSoccor",
        description: "NY Soccor for all",
        location: "Central Park, NYC",
        leader_id: 1,
        memberIds: [3,4,5],
        eventIds: [12,14,6]
      }
      2: {
        id: 2,
        groupname: "NycChess",
        description: "NY Chess for all",
        location: "Bryant Park, NYC",
        leader_id: 2,
        memberIds: [4,9,11],
        eventIds: [9,4,5,8]
      }
    }
    events: {
      1: {
        id: 1
        eventname: "Oct Soccor Game 1"
        description: "First Soccor Game of October"
        location: "Central Park"
        datetime: '10/01/2019 11:00:00'
        groupId: 1,
        hostId: 3,
        attendees: [5,6,9]
      }
      2: {
        id: 2
        eventname: "Oct Chess Game 1"
        description: "First Chess Game of October"
        location: "Bryant Park"
        datetime: '10/01/2019 11:00:00'
        groupId: 2,
        hostId: 5,
        attendees: [1,2,7]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect Login Credentials"],
    joinGroupForm: ["Request to join group form must not be incomplete"],
  },
  session: { currentUserId: 42 }
}
```