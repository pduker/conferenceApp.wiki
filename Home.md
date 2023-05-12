# Getting Started

If you haven't already, read the [README](https://github.com/pduker/conferenceApp) for system requirements and libraries needed to start.

## Creating a Starting Admin User
The main database will start with no users by default. You will need to manually create a starting user.
Send a `POST` request to `/api/auth/register` with a JSON body like below:
```JSON
{
    "username": "username",
    "password": "pa33w0rd",
    "firstName": "Liv",
    "lastName": "Bot"
}
```
This will create an admin user with those credentials. You can test if this worked by logging in at the `/login` page.