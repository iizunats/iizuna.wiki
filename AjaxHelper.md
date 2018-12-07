A very simple class that makes XMLHttpRequests easy to use.
Will probably be removed on the next major update as [a package like this](https://www.npmjs.com/package/ajax-request) could be used instead.


## Class Members
A brief list of the class member with purposes.

### public static get(url: string): Promise<XMLHttpRequest>
Makes an HTTP-GET request to the passed URL and returns a Promise.