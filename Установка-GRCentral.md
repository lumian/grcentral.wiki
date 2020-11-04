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
// Автоматическое добавление аппаратов в базу данных при обращении к серверу (TRUE или FALSE)
$config['provisioning']['auto_add_devices'] = TRUE;

// Обновлять аппараты только если они присутствуют в БД и активированы (TRUE or FALSE)
$config['provisioning']['fw_update_only_friend'] = TRUE;

// Логин и пароль для входа в систему
$config['auth']['login'] = 'admin';
$config['auth']['password'] = 'admin';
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