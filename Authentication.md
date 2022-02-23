Before calling all this API, make sure You already initialize it as described [here](https://github.com/detanaputra/sharpgodotfirebase/wiki/Initialization#initialization)

#Signup with email and password




# Signin with email and password
```
AuthResult result = await FirebaseClient.SigninWithPassword("[USER'S EMAIL]", "[USER'S PASSWORD]");
if (result.EnsureSuccess())
{
    // retrieve user object
    FirebaseUser user = result.User;
    // do what you want to do with the user object here
}
else
{
    GD.Print(result.AuthError.Error.Message);
}
```


# Signin Anonymous

```
AuthResult result = await FirebaseClient.SigninAnonymous();
if (result.EnsureSuccess())
{
    // retrieve user object
    FirebaseUser user = result.User;
    // do what you want to do with the user object here
}
else
{
    GD.Print(result.AuthError.Error.Message);
}
```
