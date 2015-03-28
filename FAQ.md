## Can I test JavaScript with this package?

Yes, but you'll need to extend the Selenium extension that is included with this package.

```php
<?php

use Laracasts\Integrated\Extensions\Selenium;

class SeleniumTest extends Selenium
{
    /**
     * @test
     */
    public function it_sees_alert_box()
    {
        $this->visit('/some-page')
             ->andSeeInAlert('I am an alert box.');
    }
}
```

> Please note that the Selenium extension is still, somewhat, in the early stages. If you have additional functionality that you require, please open an issue and we can discuss extending the API.