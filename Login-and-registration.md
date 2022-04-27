# Introduction
The first screen we needed to develop was the login and registration screen. In the registration step users have to provide their name, surname, unique email, password and password confirmation. Only after they have registered, users can log into the app and start using it. If the user already has an account, they can log in with their email and password. This screens main purpose is to serve as a gateway preventing users from using the application without previous registration.

On the server, [Laravel Sanctum](https://laravel.com/docs/8.x/sanctum#main-content) package is used to manage user's authentication tokens.

# Main features
The following parts explain every feature of this part of the application separately.

## Login
When the user enters their account data, the login function is launched. It sends the data to a remote webserver on Digital Ocean using the API call. On the server, BCrypt algorithms compare database data and input data. If the credentials are correct, the token and user object will be sent to the application as a response object, which will be saved locally in _userPreferences_. The token allows the user to log in to the application and access all its contents.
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
Registration works in a similar way to login. It is checked if all the necessary data has been entered and if the password is longer than 6 characters. If everything is entered correctly, a response object containing a token and a user object is created on the server. An example of a response object is below:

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
**App:** [#4](https://github.com/mario11596/autoshare_application/issues/4) [#13](https://github.com/mario11596/autoshare_application/issues/13)

**API:** [#2](https://github.com/ppokorni/autoshare_api/issues/2) [#9](https://github.com/ppokorni/autoshare_api/issues/9)

# Assignees
- Mario Negovetić
- Lana Miličević
- Patrik Pokorni