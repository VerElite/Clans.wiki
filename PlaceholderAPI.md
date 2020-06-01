# Placeholder API

Yes, this plugin has a custom placeholder, to make it work you have to understand the basic of the API.
this is only for the developer to understand.

__Step
1.__
you need to create a new class
and name it what ever you like.

![Create a Class](https://i.imgur.com/12KJ3m1.png)

__Step 2.__
You need to implements PlaceholderPack

![PlaceholderPack](https://i.imgur.com/RA7adPQ.png)

__Step 3.__
You need to implements the method.

![Implement Method](https://i.imgur.com/gK0vfDr.png)

__Step 4.__
You need to use this code/method

![Load Pack](https://i.imgur.com/d3luCV9.png)

__Step 5.__
Now use Make your own code/method, here an example.

![Method 2](https://i.imgur.com/jKDR5tC.png)

__Step 6.
Now you can add the placeholder to your onEnable() to register it.

![Add Placeholder](https://i.imgur.com/Y8jMDzT.png)

__Step 7.
Now add `PlaceholderAPI.getInstance().formatMessage(object, Message)` in your code.
Note: The replacement is an object. make sure you know what your doing. if there's an error, the reason is in your Custom Pack.

![Format Message](https://i.imgur.com/to9VeBx.png)

__Step 8.__
You actually good to go.
