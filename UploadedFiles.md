### Прелоад файлов
Если в модели много галерей или вы хотите получить миниатюрки в списке записей, то что бы не плодить запрос к БД для каждой картинки используем эти функции. Все функции можно использовать несколько раз с разными параметрами

**Получает все картинки в списке записей**

Первый параметр сам список, второй название поля и третий указывает получать только первую картинку в галерее.
```
loadByList($list, $field, $first = true)
```

**Загрузка из массива**

Указывается массив ID-шников файлов.
```
loadByArray($data)
```

**Получаем данные из записи по названию поля**

Первый параметр сам сама запись, второй названия поля откуда нужно получать, он может быть как просто названием, так и массивом состоящим из многих названий.
```
loadByField($post, $field) 
```

**Получаем все изображения привязанные к конкретной записи**
```
loadByPost($post)
```






  public function genFileLink($file, $sizes = [])
    {  
        if (count($sizes) > 0 && $file['file_type'] == 'image') {
			if (pathinfo($file['file'])['extension'] == 'gif') {
            	return $this->getOrigPath($file);
            } else {
            	$size = Uploads::sizesToStr($sizes);
	          
	          	// Если миниатюрки нет.
	            if (! isset($file['sizes'][$size])) {
	                if (!is_array($file['sizes'])) $file['sizes'] = [];
	                
	                $file['sizes'] = array_merge($file['sizes'], Uploads::genSizes($file, [ $sizes ]));
	                $file->save();
	            }
	            return $file['url'].$file['path'].$file['sizes'][$size]['path'].urlencode($file['sizes'][$size]['file']);
	        }
        } 
        return false;
    }

    private function getOrigPath($file) {
    	return $file['url'].$file['path'].urlencode($file['file'] );
    }

    // Получаем ранее иниченные файл и Сохраняем в массив картинок
    public function getFiles()
    {
    	// Формируем новый массив на выборку, если файла нет в общем массиве
    	$idsReq = [];
    	foreach ($this->loadFiles as $id) {
    		if( ! isset($this->images[$id]) ) $idsReq[$id] = $id;
    	}
    	if (count($idsReq) > 0){
            foreach (MediaFile::whereIn('id', $idsReq)->get() as $img) {
                $this->images[$img['id']] = $img;
            }
        }
        $this->loadFiles = [];
    }



  

    // Формируем вывод для галерей(Для админки)
    public function prepGaleryData(&$list)
    {
    	$res = [];

        foreach ($list as $key => $file) {
        	$item = ['orig' => $this->genFileLink($file)['orig']];
        	
        	if ($file['file_type'] == 'image') {
        		$item['thumb'] = $this->genFileLink($file, [128, 128, 'fit']);
        	} else {
        		$item['thumb'] = '/backend/images/file.png';
        	}
        	
        	$item['orig'] = $this->getOrigPath($file);

			foreach (['id', 'orig_name', 'file_type'] as $key) {
				$item[$key] = Helpers::getDataField($file, $key);
			}

			$res[] = $item;
        }
        return $res;
    }


    // app('UploadedFiles')->getByField($post, 'gallery')->size([128, 128, 'fit'])->htmlImg(['class' => 'thumb']);
    // Получаем массивы картинок из поля.
    // app('UploadedFiles')->get($post['images'])->files();


    // Получаем данные по id. Можно указать как массив так и единичный элемент
    // Результат будет таким же либо массив либо единичный элемент
    public function get($id, $first = false)
    {	    	
    	$this->reqImgSize = [];

    	$this->reqResultArray = ($first) ? false : true;

    	if (is_array($id)) { // Если массив
    		if (count($id) > 0) {
    			if ($first) $this->reqFiles	= [reset($id)];
    			else $this->reqFiles = $id;
    		}
    		else $this->reqFiles = [];
    	} else { // Иначе
    		// Если значение не установлено ничего не возвращаем
    		if ($id == '' || $id == false) $this->reqFiles = [];
    		else $this->reqFiles = [ $id ];
    	}

        return $this;
    }

    // Инитим данные из поля, для выборки массива
    public function getByField($post, $field, $first = false)
    {
    	$this->get( Helpers::getDataField($post, $field, []), $first );

        return $this;
    }

### Опции для выборки

**Устанавливает размер возвращаемой миниатюры. Только для картинок.**

Можно вызывать сколько угодно раз, будет сгенерирован массив для всех вызовов. См в примерах.
Формат параметра size: `[1200, 'auto']` или `[128, 128, 'fit']` . Первый параметр ширина, второй высота, третий если указан вырежет нужный кусок из центра изображения, так что бы получился именно заданный размер. Опция auto означает автоматически определить ширину или высоту.
```
size($size)
```


### Выборка

**Получаем готовый тэг img**

Первый параметр указывает обернуть ли изображение в ссылку, второй атрибуты для изображения и третий атрибуты для ссылки.
Если метод size вызван более 1 раза, будет сгенерирован атрибут srcset.
```
htmlImg($link = false, $attr = [], $linkAttr = [])
```

**Получить список URL адресов файлов**

В параметр attr можно передать список атрибутов которые нужно получить. Так же если указан метод `size`, будет сгенерирован массив миниатюрок для изображений.
```
url($attr = [])
```



**Выведет нужный ключ или значение второго параметра defValue.**

В параметр attr можно передать список атрибутов которые нужно получить.
```
urlOrEmpty($key, $defValue = '', $attr = [])
```

**Получить массив сырых файлов из БД**
```
files()
```