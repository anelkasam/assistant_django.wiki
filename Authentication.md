We have two models: User(Profile) and Family.
User may belong just to one Family.
User actions:
* register (without verification. Automatically create Profile record for the new user)
* login (login by username and password)
* logout 
* edit profile ()
* reset password (reset password using email verification)
* create family (if don't belong to any) and became the admin
* set other user from family as admin
* connect to family
* leave family
* remove user from family if admin
* delete family if admin (with verification)

### Profile page
On this page user can see all individual information, and can edit it.
If User don't belong to the Family he can create new Family or connect to the existing using family id and token
If User has Family he can see the information about it and list of other participants. Can disconnect from family. In case if he is admin: send invite to somebody, remove somebody, assign new admin, delete family
