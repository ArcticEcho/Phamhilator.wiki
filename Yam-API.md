#Getting an API key

Before attempting to use Yam's API, you must have a (valid) API key. Which can obtained by contacting one of the project leaders ([**`@Unihedron`**](http://stackoverflow.com/users/3622940), [**`@ProgramFOX`**](http://stackoverflow.com/users/2619912) or [**`@Sam`**](http://stackoverflow.com/users/2246344)) via the [Low Quality Posts HQ](http://chat.meta.stackexchange.com/rooms/773) chat room.

#Starting a new session

Before using the API, you must first supply a [`RemoteClientConnectionRequest`](https://github.com/ArcticEcho/Phamhilator/blob/Pham-V2/Yam.UI/RemoteClientConnectionRequest.cs#L25-L32) (as JSON) *upon connecting* to create a new "session". If the request is accepted you'll receive, "`Connection accepted! \o/`", otherwise, "`Connection rejected. :p`".

Your session will be automatically ended upon disconnection. 

Example request,

```JSON
{
    "HashedApiKey":"ToTt5DR+Y1P/TXo61ixX34JeIhEShsxrPKvmTjJFgTs=",
    "UseGZip":true
}
```

<sup><i>(Submitting this request must be done <b>every time</b> you [re]connect.)</i></sup>

###API endpoints

 - **IP**: use the IP address mentioned in the email that contains your API key.

 - **Port**,

  - For listening to the *real-time post socket*, use **`45010`**.

  - For *log querying*, use **`45011`**.

#Listening to the real-time post socket

*Currently under construction...*

#Querying the network-wide post log

*Currently under construction...*

