

## Laravel with Selenium

Writing tests that execute against a running browser, such as when using the Selenium extension, can be tricky. If you extend the Selenium extension, you won't immediately have access to the Laravel application. This means things like the facades, or even TestDummy, won't be available. To remedy this, import the `Laracasts\Integrated\Services\Laravel\Application` trait. Badabing, badaboom, you're good to go.

```php
use Laracasts\Integrated\Extensions\Selenium;
use Laracasts\Integrated\Services\Laravel\Application as Laravel;

class AuthTest extends Selenium {

    use Laravel;

    /** @test */
    public function it_registers_a_user()
    {
        // Reference any Laravel facades and such...

        $this->visit('auth/register')->andDump();
    }

```