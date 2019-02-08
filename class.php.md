```php

<?
CBitrixComponent::includeComponentClass("YYY");
class CXXX extends CBitrixComponent
{

	public function executeComponent()
	{
		if(!Bitrix\Main\Loader::includeModule("iblock")) return false;

		if($this->StartResultCache()){

			// some error
			if(false){

				$this->abortResultCache();
				ShowError("Some error");
			}

			// $this->EndResultCache(); // если не нужен html кеш - json return
                        // иначе подключаем шаблон
                        $this->IncludeComponentTemplate();
		}

		

		//return json_encode($this->arResult['ITEMS']);

	}

	function onPrepareComponentParams($arParams)
	{
		if(!$arParams['CACHE_TIME']) $arParams['CACHE_TIME'] = 3600;

		return $arParams;
	}
	
}

```