# Introduction
The first screen we needed to develop was the login and registration screen. In the registration step users have to provide their name, surname, unique email, password and confirm password. Only after they are registered, users can log into the app and start using it. If user have account in the application, then with email and password can login in his user interface. The main feature of this screen is to disable the user that he/she can use the application without previous registration.

# Main features
The following part explains every feature of this part of the application seperatly.

## Login
When the user enters their account data, the login function is launched, which allows sending data to a remote webserver on Digital Ocean using the API call. On the server, BCrypt algorithms compare database data and input data. If the credentials are correct, the token will be sent to the application as response object, which will be saved locally in userPreferences. This token allows the user to log in to the application and access to all contents 
```kotlin
val loginResponse: LiveData<Resource<LoginResponse>>  
get() = _loginResponse  
fun login(  
    email: String,  
  password: String  
) = viewModelScope.launch {  
  _loginResponse.value = repository.login(email, password)  
}
```
```kotlin
suspend fun login(
        email: String,
        password: String
    ) = safeApiCall {
        api.login(email,password)
    }

    suspend fun saveAuthToken(token: String){
        preferences.saveAuthToken(token)
    }
```
## Registration

# Problems