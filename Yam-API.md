#Getting an API key

To access Yam's API you must first have a (valid) API key. A key can typically be obtained by contacting one of the project leaders ([**`@Unihedron`**](http://stackoverflow.com/users/3622940), [**`@ProgramFOX`**](http://stackoverflow.com/users/2619912) or [**`@Sam`**](http://stackoverflow.com/users/2246344)) via the [Low Quality Posts HQ](http://chat.meta.stackexchange.com/rooms/773) chat room.

#Starting a new session

Before sending your first request, you must supply a [`RemoteClientConnectionRequest`](https://github.com/ArcticEcho/Phamhilator/blob/Pham-V2/Yam.UI/RemoteClientConnectionRequest.cs#L25-L32) (as JSON) upon connecting to create a new "session". If the request is accepted you'll receive, "`Connection accepted! \o/`", otherwise, "`Connection rejected. :p`".

Your session will be automatically ended upon disconnection. 

Example request,

```JSON
{
    "HashedApiKey":"ToTt5DR+Y1P/TXo61ixX34JeIhEShsxrPKvmTjJFgTs=",
    "UseGZip":true
}
```

Note, specifying `UseGZip` as `true` will require all subsequent requests to be zipped (all further responses from the server will also be zipped).

<sup><i>(Submitting this request must be done <b>every time</b> you [re]connect to one of the endpoints.)</i></sup>

###API endpoints

 - **IP**: use the IP address mentioned in the email that contains your API key.

 - **Port**,

  - For listening to the *real-time post socket*, use **`45010`**.

  - For *log querying*, use **`45011`**.

#Listening to the real-time post socket

Simply connect to the post socket and you'll receive a stream of [`Question`](https://github.com/ArcticEcho/Phamhilator/blob/Pham-V2/Yam.Core/Question.cs#L27-L50)s and [`Answer`](https://github.com/ArcticEcho/Phamhilator/blob/Pham-V2/Yam.Core/Answer.cs#L27-L42)s as and when they become active, being either: "bumped" by an edit or just created. (You guessed it, all in JSON.)

Example Question,

```JSON
{
    "Tags":
    [
        "opendj"
    ],
    "Url":"http://stackoverflow.com/questions/30915080",
    "Site":"stackoverflow.com",
    "Title":"Opendj HostName changes",
    "Body":"<p>We are using OpenDj 2.4.6 Version, we are going to changes the host name in PRODUCTION environment ,it is in Replication Environment..</p>\n\n<p>How will we changes the host names? It’s any compact </p>\n\n<p>Were we will changes required. Please do needful</p>",
    "Score":0,
    "CreationDate":"\/Date(1434629699000+0100)\/",
    "AuthorRep":1,
    "AuthorName":"Madhu",
    "AuthorLink":"http://stackoverflow.com/users/5023944",
    "AuthorNetworkID":6489419
}
```

Example Answer,

```JSON
{
    "Url":"http://serverfault.com/a/510122",
    "Site":"serverfault.com",
    "Title":"As @JScott suggested, I just changed the service from Automatic Delayed ...",
    "Body":"<p>As @JScott suggested, I just changed the service from <code>Automatic Delayed</code> to <code>Manual</code> (or I could have also chosen <code>Disabled</code>).</p>\n\n<p>And .. that fixed it.</p>\n\n<p><img src=\"http://i.stack.imgur.com/0m4Ae.jpg\" alt=\"enter image description here\"></p>",
    "Score":6,
    "CreationDate":"\/Date(1434629698000+0100)\/",
    "AuthorRep":2189,
    "AuthorName":"Pure.Krome",
    "AuthorLink":"http://serverfault.com/users/58",
    "AuthorNetworkID":14770
}
```

#Querying the network-wide post log

Once you're hooked up with the post query socket you can begin sending [`RemoteLogRequest`](https://github.com/ArcticEcho/Phamhilator/blob/Pham-V2/Yam.UI/RemoteLogRequest.cs#L25-L30)s.

 - **`SearchBy`**: A name of one of the properties of the [`Post`](https://github.com/ArcticEcho/Phamhilator/blob/Pham-V2/Yam.Core/Post.cs#L27-L39) class. Properties that (currently) support searching: `Site`, `Title`, `Body`, `AuthorName` & `AuthorNetworkId`.

 - **`SearchPattern`**: A RegEx pattern used as the search predicate (advanced search pattern support planned).

 - **`PostType`**: The type of posts to search for, e.g., only return answers. Supported types: `answers`, `questions` & `all`.

 - **`StartCreationDate`**: A `DateTime` value (e.g., `/Date(1434629698000+0100)/`) used for filtering out posts created *before* the specified value (i.e., all posts created before this value will *not* be returned).

 - **`EndCreationDate`**: A `DateTime` value (e.g., `/Date(1434629698000+0100)/`) used for filtering out posts created *after* the specified value (i.e., all posts created after this value will *not* be returned).

 - **`StartEntryDate`**: A `DateTime` value (e.g., `/Date(1434629698000+0100)/`) used for filtering out posts added to the log *before* the specified value (i.e., all posts whose timestamp is before this value will *not* be returned).

 - **`EndEntryDate`**: A `DateTime` value (e.g., `/Date(1434629698000+0100)/`) used for filtering out posts added to the log *after* the specified value (i.e., all posts whose timestamp is after this value will *not* be returned).

Example request,

```JSON
{
    "SearchBy":"title",
    "SearchPattern":"(?i)\bneed help\b",
    "PostType":"questions"
}
```

