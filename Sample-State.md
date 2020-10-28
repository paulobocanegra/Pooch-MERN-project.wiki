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
        bio: "German Shepherd certified trainer. 🥇 place on National k9 competition."
        rating: 5
      },
      2: {
        id: 2,
        name: "Crystal",
        email: "chiwawa_lover@yahoo.com",
        location: "Presidio",
        dog: 2,
        bio: "I love my Chiwawa. I'm a regular at Lazy Dog".
        rating: 3
      },
      3: {
        id: 3,
        name: "Bernard",
        email: "bernadoodle@hotmail.com",
        location: "Presidio",
        dog: 3,
        bio: "I have the cutest Bernadoodle in town"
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
      }
      2: {
        id: 2,
        name: "Lil Chew",
        breed: "Chiwawa",
        age: 5,
        sex: "F",
        size: "xs",
        owner: 2
      }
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