**Welcome to the LinkShorter wiki!**

The LinkShorter class is very simple to use and you can log-in with your own credentials con all the services (adfly, goo.gl etc..)!

here's an example:

`require "class-linkshorter.php";`

`$r = new LinkShorter($service, $link);`

replace `$service` variable with the name of the service (ex. adfly, adfocus, googl...) and the `$link` variable with the long url which you want to short.

To get the shorten link, use the `getLink` function: `$r->getLink();`

**You can also get errors with the ** `getError` **function.** (Please visit the relative section)

There is a full working example in `example.php`.

You can find also a `method-specific documentation` (for adfly method, adfocus etc..) on the left in the "Pages" list.


This class and wiki **are still in developement**, so you can find bugs or other issues.