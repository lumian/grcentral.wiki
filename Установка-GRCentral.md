## Процесс установки и стартовой настройки
* application\config\config.php
  ```php
  // Указать URL адрес
  $config['base_url'] = "http://www.example.com/";
  // Указать язык (на данный момент доступен только russian)
  $config['language'] = "russian";
  // Указать домен вашего сайта
  $config['cookie_domain']	= 'www.example.com';
  ```
* application\config\grcentral.php
  ```php
  // Логин и пароль для входа в систему
  $config['auth']['login'] = 'admin';
  $config['auth']['password'] = 'admin';
  
  // Сколько дней хранить логи
  $config['cron']['keep_logs'] = "7";
  ```
* application\config\database.php
  ```php
  // Настройки базы данных, указать hostname, username, password, database.
  $db['default'] = array(
  	'dsn'      => '',
  	'hostname' => '',
  	'username' => '',
  	'password' => '',
  	'database' => '',
  	'dbdriver' => 'mysqli',
  	'dbprefix' => '',
  	'pconnect' => FALSE,
  	'db_debug' => (ENVIRONMENT !== 'production'),
  	'cache_on' => FALSE,
  	'cachedir' => '',
  	'char_set' => 'utf8',
  	'dbcollat' => 'utf8mb4_general_ci',
  	'swap_pre' => '',
  	'encrypt' => FALSE,
  	'compress' => FALSE,
  	'stricton' => FALSE,
  	'failover' => array(),
  	'save_queries' => TRUE
  );
  ```
* Залить дамп из директории sql\install.sql в базу данных
* Прописать в crontab следующие задания:
  ```
  # Автоматическая перегенерация конфигурационных файлов с изменениями (в т.ч. интеграция данных из SIP аккаунтов в телефонную книгу, если включено) - необязательно. Данная функция доступна в интерфейсе по нажатию на кнопку "Применить настройки":
  */30    *       *       *       *       /usr/bin/php /path/to/web/root/index.php cron clicron gencfg >/dev/null
  # Автоматическая перегенерация XML файла справочника на основе данных, введенных в интерфейсе - обязательно:
  5       *       *       *       *       /usr/bin/php /path/to/web/root/index.php cron clicron genpb >/dev/null
  # Автоматическая очистка логов распространения - обязательно, если не хотите погрязнуть в тонне логов:
  10      1       *       *       *       /usr/bin/php /path/to/web/root/index.php cron clicron clean_logs >/dev/null
  # Проверка доступности устройств (v0.3):
  */5     *       *       *       *       /usr/bin/php /path/to/web/root/index.php cron clicron ping_devices >/dev/null
  ```
## Настройка параметров PHP
Для корректной работы функции загрузки прошивок, необходимо, чтобы сервер позволял загружать файлы больше 15 Мбайт.

Для этого, необходимо в файле php.ini найти следующие строки и указать значения больше 15М (рекомендуется значение 30М)
```
upload_max_filesize = 30M
post_max_size = 30M
```

Если доступа к php.ini у вас нет, то можно сделать это через файл .htaccess, просто убрать символ '#' в следующих строках:
```
#php_value upload_max_filesize 30M
#php_value post_max_size 30M
```