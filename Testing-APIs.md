If you wish to test your APIs, Integrated can assist you!

> Please note that, temporarily, the following method calls are exclusive to the Laravel extension. This will change soon.

#### `get($uri)` or `hit($uri)`

Make a GET request to the given URI.

```php
$this->get('/some-endpoint')
     ->seeJson();
```

#### `post($uri, array $data)`

Make a POST request to the given URI, and pass through any optional parameters.

#### `put($uri, array $data)`

Make a PUT request to the given URI, and pass through the applicable data.

#### `patch($uri, array $data)`

Make a PATCH request to the given URI, and pass through the applicable data.

#### `delete($uri)`

Make a DELETE request to the given URI.


#### `seeJson()` or `seeIsJson()`

Assert that the last response is JSON (and not HTML, a string, etc.).

#### `seeStatusCode($code)` or `seeStatusCodeIs($code)`

Ensure that the status code from the previous request matches what you provide.

#### `seeJsonEquals($expected)`

Assert that the returned JSON from the last response is equal to the provided JSON or array. If an array is provided, Integrated will `json_encode` it for you automatically to perform the comparison.

#### `seeJsonContains($expected)`

Assert that the returned JSON from the last response matches the provided array.