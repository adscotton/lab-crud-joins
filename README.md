Short explanation of each join:
A. **Inner Join** 
  The function of this inner join operation is to return who are assigned in one role and the users without roles will not be included. 

B. **Left Join**
  The function of this left join operation is to return all users, and if they have a profile it will be included, but if not the profile information will be null.

C. **Right Join**
  The function of this right join operation is to return all roles, and if no user is assigned the role will still appear while user information will be null.

D.**Full Outer Join**
  The function of this full outer join operation is to return all users and all profiles, and if there is no match from one side it will still be included with null values.

E. **Cross Join **
  The function of this cross join operation is to return the combination of every users and every role, showing all possible pairs even if they are not related

F. **Self Join**
  The function of this self join operation is to return which user referred another user by joining the users table with itself.
List of /api/reports endpoints and purpose:

G.**Latest LogIn**
  The function of this query is to return each user with their latest login record by using a subquery to get the most recent login per user.

  Base path: /api/reports

1. GET /users-with-roles - Shows users that have at least one role.

2. GET /users-with-profiles - Shows all users with their profile info if available.

3. GET /roles-right-join - Shows all roles, even if no user is assigned to them.

4. GET /profiles-full-outer - Shows all users and all profiles, even if they don’t match.

5. GET /user-role-combos - Shows every user combined with every role.

6. GET /referrals - Shows which user referred another user.

7. GET /latest-login - Shows each user with their most recent login.
