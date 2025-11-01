# swe-sr-1-2

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

You are building an app and have to store data about user profiles. Each user profile is represented by an Object with an `id`, `username` and `password`. Below you will find two ways of grouping together these user objects, an array of objects and an object of objects:
```js
const usersArray = [
  {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]

const usersObject = {
  Spongebob: { id: 214, username: 'Spongebob', password: 'dandelion' },
  Squidward: { id: 592, username: 'Squidward', password: 'clarinet' },
  Patrick: { id: 723, username: 'Patrick', password: 'whoareyoupeople???' }
}
```

Compare and contrast these two options. Which would _you_ choose and why? What are the tradeoffs of each container? Consider how the container you choose makes it easy / difficult to find a user, to iterate through the users, etc...

### Response

```js
const usersArray = [
  // ... user objects
];

const usersObject = {
  // ... user objects, keyed by username
};
```


 ### 1. The Array of Objects (usersArray)
 * PROS: The "Easy List"
 * Great for **showing everyone**: If you want to list all users on a page or send a notification to a group, arrays are great. You can use simple built-in list tools like `.map` or `.filter` to work with every user very easily.
 * CONS: The "Slow Search"
 * **Slow to find one person**: If someone logs in and you need to find "Squidward," you have to start at the beginning of the list and check every single name until you find him. If you have 10,000 users, that takes a while.
 


 ### 2. The Object of Objects (usersObject)
 * PROS: The "Instant Lookup"
 * **Super fast to find one person**: The username ("Spongebob") is used as the **key** (or the address). You can jump straight to his information instantly, no matter how many other users exist. This is the fastest way to check for a user when they log in.
 * - **Fast to add/remove**: If you know the username, adding a new profile or deleting an old one is also instant.
 * - CONS: The "Extra Step"
 * - **A bit harder to list everyone**: To use the easy list tools like `.map` or `.filter`, you first have to convert the object into a list using `Object.values(usersObject)`. It requires an extra line of code.
 */


```js
let myChoice = 'usersObject';
```

 
 ### Why I chose `usersObject`: 
 * I would choose the **usersObject** structure. 
 * Even though the array methods are convenient, the main job of user data is to **find a user quickly** (like when they log in). The Object structure allows for **instant access**, which makes your app feel fast and responsive, especially as you get more and more users. The little extra work of converting it to a list when you want to show everyone is worth the speed you gain on the lookup/login process.
 
