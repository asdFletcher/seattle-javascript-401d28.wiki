# Login and Auth

RBAC stands for `Role based access control`.

This means that we control who can do what based on their role.

`Admins` have certain access, `users` have certain access, and `editors` have certain access.

We can control what EVERY admin can do by editing the available permissions for the admin role, and so on for each user type.

Different roles types can easily be added and their permissions set independently.

When creating permissions in the application itself, they're set as the actual permission required for that action:

- update
- create
- delete
- read

**This is key, because it makes the application defined independently from the roles. **

Consider the other way:

If I define a certain website functionality as applying to certain users, say, admin, and then in the future I have a new user group `super admin` and `minor-admin` then i would have to change the code. With the first system presented we are able to edit the user based on what the user can do, and the code based on what permission is needed for that operation. This is much more flexible and extensible.
