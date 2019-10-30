```javascript

{ 
   entities: {

      notes: { 
         1: { 
            id: 1, 
            title: "Ideas for Dinner", 
            body: ".....", 
            pinned: "false", 
            updatedAt: 19Oct2019, 
            imgUrl: "https://..", 
            color: "black", 
            reminder: 30Nov2019, 
            archived: false, 
            noteLabels: [ label1, label2, ...] 
            collaborators: [ userId1, userId2, ...] 
            }
      },

      users: { 
         4: {
            id: 4, 
            username: "herbert",
            },
         5: {
            id: 5, 
            username: "jenkins",
         }
      },

      allUserLabels: {
         4: ["groceries", "packing", "trip ideas", ...],
         5: ["gifts for wife", "cat jokes", "stereo directions", ...]

      noteLabels: {
         1: {
            id: 1,
            label: "groceries", 
            post_id: 1,
            },
         2: {
            id: 2,
            label: "packing",
            post_id: 1,
         }
      },

      ui: {
         loading: true/false
      },

      errors: {
         signup: ["username / email already taken"],
         login: ["Incorrect username/password combination"],
      },

      session: { currentUserId: 25 },

}

```