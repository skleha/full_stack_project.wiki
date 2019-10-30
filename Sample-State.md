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

      noteLabels: {
         1: {
            id: 1,
            label: "groceries", 
            userId: 4
            postId: 1,

            },
         2: {
            id: 2,
            label: "packing",
            userId: 4
            postId: 2,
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