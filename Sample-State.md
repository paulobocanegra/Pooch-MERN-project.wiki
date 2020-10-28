```js
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Jeremias", 
        email: "jeremiask9@gmail.com",
        location: "Fairfax",
        dog: 1,
        bio: "German Shepherd certified trainer. 🥇 place on National k9 competition.",
        rating: 5
      },
      2: {
        id: 2,
        name: "Crystal",
        email: "chiwawa_lover@yahoo.com",
        location: "Presidio",
        dog: 2,
        bio: "I love my Chiwawa. I'm a regular at Lazy Dog".,
        rating: 3
      },
      3: {
        id: 3,
        name: "Bernard",
        email: "bernadoodle@hotmail.com",
        location: "Presidio",
        dog: 3,
        bio: "I have the cutest Bernadoodle in town",
        rating: 4
      }
    },
    dogs:{
      1: {
        id: 1,
        name: "Bullet",
        breed: "German Shepherd",
        age: 4,
        sex: "M",
        size: "xl",
        owner: 1
      },
      2: {
        id: 2,
        name: "Lil Chew",
        breed: "Chiwawa",
        age: 5,
        sex: "F",
        size: "xs",
        owner: 2
      },
      3: {
        id: 3,
        name: "Bernie",
        breed: "Bernadoodle",
        age: 4,
        sex: "M",
        size: "xl",
        owner: 3
      }
    },
  matches: {
    1: {
      matchedUsers: [1,2],
      currentMessageCount: 2,
      messages: {
        1: {
          id: 1,
          body: "Hi there, beautiful dog",
          sender: "Crystal",
          receiver: "Jeremias",
        }
        2: {
          id: 2,
          body: "Hi! Thank you!, Let's meet at Baker beach this Friday!",
          sender: "Jeremias",
          receiver: "Crystal",
        }
      },
    2: {
      matchedUsers: [1,3],
      currentMessageCount: 2,
      messages: {
        3: {
          id: 3,
          body: "Hi Bernard, beautiful Bernadoodle!",
          sender: "Jeremias",
          receiver: "Bernard",
        },
        4: {
          id: 4,
          body: "Hi! Thank you!, Let's make a doggy play date this weekend!",
          sender: "Bernard",
          receiver: "Jeremias",
        }
      }
    },
    3: {
      matchedUsers: [2,3],
      currentMessageCount: 2,
      messages: {
        5: {
          id: 5,
          body: "OMG Bernard, your Bernadoodle is bautiful!",
          sender: "Crystal",
          receiver: "Bernard",
        },
        6: {
          id: 6,
          body: "Thanks.",
          sender: "Bernard",
          receiver: "Crystal",
        }
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    dogForm: ["Please fill up all required fields"],
  },
  session: { currentUserId: 25 }
}