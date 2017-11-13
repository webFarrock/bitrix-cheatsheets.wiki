```php
use Bitrix\Main\Diag\Debug; 
// log to file
Debug::writeToFile($val, $varName, $logFileName);
Debug::dumpToFile($val, $varName, $logFileName);


// time labels
Debug::startTimeLabel("foo"); 
foo(); 
Debug::endTimeLabel("foo"); 

print_r(Debug::getTimeLabels());

```