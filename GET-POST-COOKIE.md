```php

// GET POST
use Bitrix\Main\Application; 
$request = Application::getInstance()->getContext()->getRequest(); 

$name = $request->getPost("name"); 
$email = htmlspecialchars($request->getQuery("email"));

// COOKIE
use Bitrix\Main\Application; 

$cookie = new Cookie("TEST", 42); 
$cookie->setDomain("example.com"); 

Application::getInstance()->getContext()->getResponse()->addCookie($cookie); 

// Cookie будет доступна только на следующем хите! 
echo Application::getInstance()->getContext()->getRequest()->getCookie("TEST");

```