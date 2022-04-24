# Introduction
The first screen we needed to develop was the login and registration screen. In the registration step users have to provide their name, surname, unique email, password and confirm password. Only after they are registered, users can log into the app and start using it. If user have account in the application, then with email and password can login in his user interface. The main feature of this screen is to disable the user that he/she can use the application without previous registration.

# Main features
The following part explains every feature of this part of the application seperatly.

## Login
When the user enters their account data, the login function is launched, which allows sending data to a remote webserver on Digital Ocean using the API call. On the server, BCrypt algorithms compare database data and input data. If the credentials are correct, the token and user object will be sent to the application as response object, which will be saved locally in _userPreferences_. The token allows the user to log in to the application and access to all contents 
```kotlin
class AuthRepository(
    private val api: AuthApi,
    private val preferences: UserPreferences
): BaseRepository() {
    suspend fun login(
        email: String,
        password: String
    ) = safeApiCall {
        api.login(email,password)
    }

    suspend fun saveAuthToken(token: String){
        preferences.saveAuthToken(token)
    }
}
```
## Registration
Registration works in a similar way as login. It is checked that all the necessary data have been entered and that the password is longer than 6 characters. If everything is entered correctly, a respons object will be created on the server, which will contain a token and a user object. An example of a respons object is below:

```
{
    "user": {
        'id': 1,
        'email': 'test@email.com',
        'name': 'Name',
        'surname': 'Surname',
        'date_of_birth': null,
        'license_id': null,
        'renter_avg_rating': '0.00',
        'rentee_avg_rating': '0.00',
    },
    "token": ""
}

```
# Issues
[#4](https://github.com/mario11596/autoshare_application/issues/4) [#13](https://github.com/mario11596/autoshare_application/issues/13) 

# Tasks and assignees
Following list shows an overview of tasks and team members who have chosen to do them:
- Login and registration screen - Mario Negovetić
- Login and registration hotfix - Lana Miličević
- Login and registration (server side) - Patrik Pokorni