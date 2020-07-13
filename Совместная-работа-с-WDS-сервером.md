# Суть проблемы
По-умолчанию, в телефонах Grandstream выставлена опция на получение адреса сервера provisioning с помощью DHCP option 43

    Maintenance -> Upgrade and Provisioning -> Allow DHCP Option 43 and Option 66 to Override Server -> Yes

Данная опция DHCP обычно используется для указания TFTP сервера загрузки WDS (сервер распространения Windows). Это приводит к тому, что мы не можем корректно в полном автоматическом режиме настраивать телефоны.

# Решение
Следующий лайфхак поможет настроить телефоны на полную автоматизацию получения настроек с сервера GRCentral, даже если телефон был сброшен в заводские настройки, используя TFTP сервер WDS.

На сервере, с установленным WDS открываем реестр и переходим по следующему пути:

    HKLM\SYSTEM\CurrentControlSet\Services\WDSServer\Providers\WDSTFTP

Находим ключ реестра: "ReadFilter"<br />
Его содержание будем примерно следующим:

    \boot\*
    \tmp\*
    boot\*
    tmp\*

Изменяем на:

    \boot\*
    \tmp\*
    \cfg*.xml
    boot\*
    tmp\*
    cfg*.xml

Далее в корень TFTP сервера (значение параметра "RootFolder") кладем XML файл с настройкой переключения на рабочий Provisioning сервер.
Название файла должно быть одним из: 
* cfg[MAC].xml
* cfg[ModelTechName].xml
* cfg.xml

Далее содержимое файла:

	<?xml version="1.0" encoding="UTF-8" ?>
	<gs_provision version="1">
		<config version="1">
			<P238>0</P238>
			<P8375>0</P8375>
			<P145>0</P145>
			<P8337>0</P8337>
			<P1411>0</P1411>
			<P1414>0</P1414>
			<P194>1</P194>
			<P193>60</P193>
			<P212>1</P212>
			<P237>grcentral.example.local/provisioning/cfg</P237>
		</config>
	</gs_provision>

Расшифрую параметры:
* P238 - Firmware Upgrade and Provisioning (0 - Always Check For New Firmware, 1 - Check New Firmware only when F/W pre/suffix changes, 2 - Always Skip the Firmware Check
* P8375 - Firmware Upgrade Confirmation (0 - No, 1 - Yes)
* P145 - Allow DHCP Option 43 and Option 66 to override server. (0 - No, 1 - Yes)
* P8337 - Additional Override DHCP option (0 - None, 1 - Option 150, 2 - Option 160)
* P1411 - Allow DHCP Option 120 to Override SIP Server (0 - No, 1 - Yes)
* P1414 - 3CX Auto Provision (0 - No, 1 - Yes)
* P194 - Automatic Upgrade (0 - No, 1 - Yes, check for upgrade based on minute(s) setting, 2 - Yes, check for upgrade based on Hour of Day setting, 3 - Yes, check for upgrade based on Day of Week setting)
* P193 - If automatic update set 1, then check avery (in min)
* P212 - Download Configuration File (Default is 1). Config Upgrade Via: 0 - TFTP, 1 - HTTP, 2 - HTTPS, 3 - FTP, 4 - FTPS
* P237 - Config Server Path

# Заключение
В результате этих действий мы получаем следующий механизм работы:
1. Телефон сбрасывается в заводские настройки
2. После включения, с помощью DHCP Option 43, аппарат находит TFTP сервер
3. Скачивает с TFTP файл XML с настройками на Provisioning сервер
4. Далее обращается к GRCentral и получает оттуда свои настройки
5. Профит! В течение примерно минут 5 телефон приводится в работу после сброса до заводских настроек.