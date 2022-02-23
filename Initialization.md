# Initialization

```
FirebaseClient.Initialize(new SetupConfiguration()
{
    // You have to create one autoload as a parent container for SharpGodotFirebase node and then pass the node in ParentNode property
    ParentNode = GetNode<AutoloadParent>("/root/AutoloadParent"),
    WebAPIKey = [your webapikey],
    ProjectId = [your projectID],
    UseEmulator = false,
    AppId = [your appId],
    ClientId = [your clientId],
    ClientSecret = [your clientSecret],
    RealtimeDBRegion = [your region]
});

```