#### Содержание
- [Установка dzn_dynai, dzn_brv, dzn_tSF](https://github.com/10Dozen/dzn_tSFramework/wiki/tSF:-Simple-Mission-Creation#%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-dzn_dynai-dzn_brv-dzn_tsf)
- [Игровые персонажи](https://github.com/10Dozen/dzn_tSFramework/wiki/tSF:-Simple-Mission-Creation#%D0%98%D0%B3%D1%80%D0%BE%D0%B2%D1%8B%D0%B5-%D0%BF%D0%B5%D1%80%D1%81%D0%BE%D0%BD%D0%B0%D0%B6%D0%B8)
- [Настройка dzn_tSFramework](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-dzn_tsframework)
	- [Брифинг (Briefing)](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%91%D1%80%D0%B8%D1%84%D0%B8%D0%BD%D0%B3-briefing)
	- [Пункт оказания медицинской помощи (CCP)](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%9F%D1%83%D0%BD%D0%BA%D1%82-%D0%BE%D0%BA%D0%B0%D0%B7%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BC%D0%B5%D0%B4%D0%B8%D1%86%D0%B8%D0%BD%D1%81%D0%BA%D0%BE%D0%B9-%D0%BF%D0%BE%D0%BC%D0%BE%D1%89%D0%B8-ccp)
	- [Интро-текст (IntroText)](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%98%D0%BD%D1%82%D1%80%D0%BE-%D1%82%D0%B5%D0%BA%D1%81%D1%82-introtext)
	- [Условия миссии (MissionConditions)](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%A3%D1%81%D0%BB%D0%BE%D0%B2%D0%B8%D1%8F-%D0%BC%D0%B8%D1%81%D1%81%D0%B8%D0%B8-missionconditions)
	- [Настройки по-умолчанию (MissionDefaults)](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E-missiondefaults)
	- [Заметки tS (tSNotes)](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%97%D0%B0%D0%BC%D0%B5%D1%82%D0%BA%D0%B8-ts-tsnotes)
	- [Внутриигровые настройки (tSNotesSettings)](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%92%D0%BD%D1%83%D1%82%D1%80%D0%B8%D0%B8%D0%B3%D1%80%D0%BE%D0%B2%D1%8B%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-tsnotessettings)

- [Дополнительные параметры миссии](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%94%D0%BE%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%BC%D0%B8%D1%81%D1%81%D0%B8%D0%B8)
	- [Время суток](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%94%D0%BE%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%BC%D0%B8%D1%81%D1%81%D0%B8%D0%B8-%D0%92%D1%80%D0%B5%D0%BC%D1%8F-%D1%81%D1%83%D1%82%D0%BE%D0%BA)
	- [Погода](https://github.com/10Dozen/dzn_tSFramework/wiki/tS-Simple-Mission-Creation#%D0%94%D0%BE%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%BC%D0%B8%D1%81%D1%81%D0%B8%D0%B8-%D0%9F%D0%BE%D0%B3%D0%BE%D0%B4%D0%B0)

- [Снаряжение юнитов и техники](https://github.com/10Dozen/dzn_tSFramework/wiki/tSF:-Simple-Mission-Creation#%D0%A1%D0%BD%D0%B0%D1%80%D1%8F%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-%D1%8E%D0%BD%D0%B8%D1%82%D0%BE%D0%B2-%D0%B8-%D1%82%D0%B5%D1%85%D0%BD%D0%B8%D0%BA%D0%B8)
	- [Снаряжение юнитов и техники: IFAK](https://github.com/10Dozen/dzn_tSFramework/wiki/tSF:-Simple-Mission-Creation#%D0%A1%D0%BD%D0%B0%D1%80%D1%8F%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-%D1%8E%D0%BD%D0%B8%D1%82%D0%BE%D0%B2-%D0%B8-%D1%82%D0%B5%D1%85%D0%BD%D0%B8%D0%BA%D0%B8-ifak)
	- [Снаряжение юнитов и техники: Командиры](https://github.com/10Dozen/dzn_tSFramework/wiki/tSF:-Simple-Mission-Creation#%D0%A1%D0%BD%D0%B0%D1%80%D1%8F%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-%D1%8E%D0%BD%D0%B8%D1%82%D0%BE%D0%B2-%D0%B8-%D1%82%D0%B5%D1%85%D0%BD%D0%B8%D0%BA%D0%B8-%D0%9A%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D0%B8%D1%80%D1%8B)
	- [Снаряжение юнитов и техники: Общий шаблон](https://github.com/10Dozen/dzn_tSFramework/wiki/tSF:-Simple-Mission-Creation#%D0%A1%D0%BD%D0%B0%D1%80%D1%8F%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-%D1%8E%D0%BD%D0%B8%D1%82%D0%BE%D0%B2-%D0%B8-%D1%82%D0%B5%D1%85%D0%BD%D0%B8%D0%BA%D0%B8-%D0%9E%D0%B1%D1%89%D0%B8%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD)

### Установка dzn_dynai, dzn_brv, dzn_tSF
Скачать:
- https://github.com/10Dozen/dzn_dynai, 
- https://github.com/10Dozen/tS_AARViewer, 
- https://github.com/10Dozen/dzn_tSFramework, 

Распакуйте архивы в отдельные папки, а затем содержимое архива dzn_dynai скопируйте в папку своей миссии. Затем скопируйте содержимое tS_AARViewer/Mission Script. В последнюю очередь файлы - dzn_tSFramework.
<br />Файлы <tt>init.sqf</tt> и <tt>description.ext</tt> замените соответствующими файлами из dzn_tSFramework

### Игровые персонажи
- Используйте tSF 3DEN Tool для расстановки игровых персонажей - функции Add Playable Squad.

<br />_Иначе_:
- Базовый юнит - <tt>NATO - Rifleman/Стрелок</tt>. Обязательно используйте стандартные юниты/фракции Arma 3!

- В одной группе (пехота): <tt>1 + 4 + 4 человека (9)</tt> по доктрине NATO, <tt>1 + 3 + 3 + 2 члена экипажа (9) + 1 БТР/БМП</tt> по доктрине РФ.  См. [доктрины](http://forum.tacticalshift.ru/topic/169-igrovye-otdeleniia-soglasno-doktrinam/)

- В настройках группы укажите позывной группы, если это необходимо (на слотинге эти значения не применятся, однако после старта игры отрядам присвоится указанный позывной). Установите <tt>Behavior / Поведение = Safe / Безопасно</tt>, отметьте чекбокс <tt>Playable / Играет</tt>

- Редактируем каждого юнита в отряде (в порядке присоединения юнитов к группе) и назначаем Описание\Role Description роли и Звание\Rank: 
<br />_Infantry squad NATO_:
<br /><tt>1'1 Squad Leader</tt> или <tt>1'2 Squad Leader</tt> <tt>(Sergeant/Сержант)</tt>
<br /><tt>RED - FTL</tt> <tt>(Corporal/Капрал)</tt>
<br /><tt>Automatic Rifleman</tt>
<br /><tt>Grenadier</tt>
<br /><tt>Rifleman</tt>
<br /><tt>BLUE - FTL</tt> <tt>(Corporal/Капрал)</tt>
<br /><tt>Automatic Rifleman</tt>
<br /><tt>Grenadier</tt>
<br /><tt>Rifleman</tt>
<br />Для роли лидера взвода:
<br /><tt>Platoon Leader</tt> <tt>(Lieutenant/Лейтенант)</tt>
<br /><br />_МСО РФ_:
<br /><tt>1'1 Командир отделения</tt> или <tt>1'2 Командир отделения</tt> <tt>(Sergeant/Сержант)</tt>
<br /><tt>Наводчик-оператор</tt> <tt>(Corporal/Капрал)</tt>
<br /><tt>Механик-водитель</tt>
<br /><tt>RED- Старший стрелок</tt> <tt>(Corporal/Капрал)</tt>
<br /><tt>Стрелок (ГП)</tt>
<br /><tt>Стрелок</tt>
<br /><tt>BLUE - Пулеметчик</tt>
<br /><tt>Стрелок-Гранатометчик</tt>
<br /><tt>Стрелок, помощник гранатометчика</tt>
<br />Для роли лидера взвода:
<br /><tt>Командир Взвода</tt> <tt>(Lieutenant/Лейтенант)</tt>

<b>Транспорт</b>
- Установите достаточое количество машин (или другой техники) если они могут понадобится игрокам для достижения зоны операции. Обязательно ставьте технику сразу БЕЗ экипажа.
- Добавьте в транспорт необходимое снаряжение (например, боеприпасы, медикаменты и т.п.)

### Настройка dzn_tSFramework
В файле <tt>dzn_tSFramework_Init.sqf</tt> в директории \dzn_tSFramework\ находятся общие настройки tSFramework.
<br />Для включения или отключения модулей отредактируйте строки в разделе <tt>MODULES</tt>, поставив напротив перечисленных переменных значение true (включить) или false (отключить).
<br />Например, чтобы отключить модуль CCP, следует указать <tt>tSF_module_CCP = false;</tt>

##### Брифинг (Briefing)
Откройте файл <tt>tSF_Briefing_Helper.html</tt> в любом браузере и заполните все поля информацией о миссии. Используйте переключатель 'EN'/'RU' в меню для смены языка названий разделов брифинга.
<br />Нажмите 'Get file', чтобы экспортировать брифинг в виде файла <tt>tSF_briefing.sqf</tt>. 
<br />Переместите файл в папку \dzn_tSFramework\Modules\Briefing (с заменой уже существующего)

##### Пункт оказания медицинской помощи (CCP)
Добавьте в миссию объект <tt>Игровая логика/Game Logic</tt> с названием <tt>tsf_CCP</tt>. Создайте достаточное количество триггеров, представляющих области, где может быть безопасно размещен пункт оказания помощи раненым. Синхронизируйте созданные триггеры с объектом <tt>tsf_CCP</tt>.
<br />Откройте файл <tt>Settings.sqf</tt> и настройте модуль:
<br /><tt>dzn_tsf_CCP_HealTime</tt> - (число) время в секундах , которое необходимо провести на CCP для излечения;
<br /><tt>dzn_tsf_CCP_Radius</tt> - (число) радиус в котором нужно находится, чтобы получить лечение;
<br /><tt>dzn_tsf_CCP_PreventPlayerDeath</tt> - true - предотвращает смерть игрока при нахождении в радиусе CCP;
<br /><tt>dzn_tsf_CCP_DefaultComposition</tt> - (строка) название композиции (набора объектов), см. в файле <tt>DefaultCompositions</tt>;
<br />Раздел <tt>// Texts</tt> - текст отображаемый при нахождении в CCP

##### Интро-текст (IntroText)
Откройте файл <tt>Settings.sqf</tt> и настройте модуль:
<br /><tt>tsf_intro_lineText1</tt> - дата в формате ДД/ММ/ГГГГ (например, "31/12/2015")
<br /><tt>tsf_intro_lineText2</tt> - место действия в формате "населенный пункт, область\регион\страна" (например, "Шукуркалай, Центральный Такистан")
<br /><tt>tsf_intro_lineText3</tt> - название операции (например, "Операция ""Восход""")


##### Условия миссии (MissionConditions)
Каждая миссия должна чем-то оканчиваться. Как минимум должен быть один позитивый и один негативный конец.
<br />Откройте файл <tt>Settings.sqf</tt> и настройте модуль:
<br /><tt>PlayersBaseTrigger</tt> - если вы хотите создать область в которую должны вернуться игроки для завершения миссии, то добавьте триггер и назовите его, например, baseTrg, а затем установите значение <tt>PlayersBaseTrigger = baseTrg;</tt>. Если подобная область не нужна, то установите значение <tt>PlayersBaseTrigger = "";</tt>
<br /><tt>tSF_MissionCondition_DefaultCheckTimer</tt> - (число), величина интервала между проверками условий завершения, в секундах. Рекомендуется значение в пределах 15...60 секунд.
<br /><tt>MissionCondition1</tt> - описание одной из концовок миссии в формате <tt>[ "WIN", "!alive target", 30 ]</tt>, где <tt>"WIN"</tt> - название концовки, <tt>"!alive target"</tt> - условие наступуления концовки (код должен возвращать true/false), <tt>30</tt> - интервал в секундах между проверками условия (если не указан, то используется интервал по умолчанию). Чтобы добавить новые концовки, добавьте переменную <tt>MissionCondition%1</tt>, где <tt>%1</tt> - номер концовки, от 1 до 20.
<br />Откройте файл <tt>tSF_Mission_Endings_Helper.html</tt> в любом браузере и добавьте необходимые концовки (название концовки, короткое и полное описание для экрана дебрифинга). Нажмите 'Get file', чтобы получить файл <tt>Endings.hpp</tt>. Поместите файл в папку \dzn_tSFramework\Modules\MissionConditions\ (замените существующий).
<br /><br />_[Примеры условий](https://github.com/10Dozen/dzn_tSFramework/wiki/tSF:-Mission-Conditions):_
- Объект уничтожен и игроки отступили: <tt>["WIN_TGT_DESTOYED", "!alive TGT  && {call fnc_CheckPlayersReturned}", 45]</tt>
- Объект уничтожен, но игроки погибли: <tt>["WIN_WIPED_OUT", "!alive TGT  && {{alive _x} count (call BIS_fnc_listPlayers) < 1}", 15]</tt>
- Все игроки погибли: <tt>["WIPED_OUT", "{alive _x} count (call BIS_fnc_listPlayers) < 1", 60]</tt>. Имейте ввиду, что если используется условие типа "Объект уничтожен, но игроки погибли", то проверка "Все игроки погибли" должна учитывать состояние и самого объекта (т.е. не просто - игроки погибли, но - игроки погибли, объект не уничтожен), например: <tt>["FAIL_WIPED_OUT", "alive TGT && { {alive _x} count (call BIS_fnc_listPlayers) < 1 }", 60]</tt>


##### Настройки по-умолчанию (MissionDefaults)
В файле <tt>Settings.sqf</tt> находятся настрйоки для фриз-тайма на старте миссии:
<br />`tSF_MissionDefaults_DisableInputOnStart` - включить\выключить фриз-тайм.
<br />`tSF_MissionDefaults_DisableInputTimer` - время фриз-тайма (в секундах).
<br />В файле <tt>Init.sqf</tt> находятся две команды:
<br />    

    enableSaving [false,false]; // Отключает возможность сохранения в миссии
    player addRating 1000000; // Добавляет каждому игроку рейтинг, чтобы случайное убийство дружественных юнитов не приводило к невозможности пользоваться общим транспортом

##### Заметки tS (tSNotes)
Откройте файл <tt>Settings.sqf</tt> и настройте какие из заметок должны быть доступны для игроков:
<br />    

    tSF_note_displayName				= "tS Notes"; // Название раздела на экране брифинга
    tSF_note_enableNineliner			= true; // Запрос CAS 9-линий
    tSF_note_enableArtilleryControl			= true; // Запрос артиллерийского удара
    tSF_note_enableAdvancedMedicine			= true; // Оказание первой помощи
    tSF_note_enableReports				= true; // Типы и формат отчетов
    tSF_note_enableMEDEVAC				= true; // Запрос воздушной мед.эвакуиации
В файле <tt>Notes.sqf</tt> находится сам текст заметок (с разметкой)

##### Внутриигровые настройки (tSNotesSettings)
Откройте файл <tt>Settings.sqf</tt> и настройте какие из заметок должны быть доступныдля игроков:
<br />    

    tSF_noteSettings_displayName				= "tS Settings"; // Название раздела на экране брифинга 
    tSF_noteSettings_enableViewDistance			= true; // Возможность настройки дальности видимости
    tSF_noteSettings_enableThinLineMarkers		= true; // Возможность настройки ширины линий (ACE Maptool)
    tSF_noteSettings_thinLineMarkers_lineSize		= 1; // Ширина линий по-умолчанию, метры (ACE Maptool)


### Дополнительные параметры миссии
Добавьте новый параметр в файл description.ext в секцию Params:
<br />    

    class Params
    {  
        class dzn_brv_enabled {...};
        class par_daytime
        {
            title = "Время суток"; // Отображаемое названия параметра
            values[] = {0,1}; // Значение, присваемое параметру при выборе
            default = 0; // Значение по умолчанию
            texts[] = {"День","Ночь"}; // Названия доступных значений (values[])
        };
    };
Где <tt>class par_daytime</tt> - имя параметра, который следует указывать в вызове функции <tt>BIS_fnc_getParamValue</tt>, которая возвращает выбранное значение <tt>values[]</tt> (в нашем случае - 0 или 1):
<br />    

    "par_daytime" call BIS_fnc_getParamValue

##### Дополнительные параметры миссии: Время суток
В <tt>description.ext</tt>:
<br />    

    class par_daytime
    {
        title = "Время суток";
        values[] = {0,1};
        default = 0;
        texts[] = {"День","Ночь"};
    };
В самое начало <tt>init.sqf</tt> (до вызова dzn_gear):
<br />    

    if ("par_daytime" call BIS_fnc_getParamValue == 0) then {
        setDate [2016,7,7,10 + round(random 4), 00]; // в формате [Год, Месяц, День, Час, Минуты]
    } else {
        setDate [2016,7,7, 21 + round(random 8), 00];
    };

##### Дополнительные параметры миссии: Погода
В <tt>description.ext</tt>:
<br />    

    class par_weather
	{
		title = "Погода";
		values[] = {0,1,2,3,4,5};		
		texts[] = {
			"Случайно"
			,"Ясно"
			,"Облачно"
			,"Пасмурно"
			,"Дождь"
			,"Гроза"
		};
		default = 0;
	};
В <tt>initServer.sqf</tt>:
<br />    

    ("par_weather" call BIS_fnc_getParamValue) spawn dzn_fnc_setWeather;

### Снаряжение юнитов и техники
Используйте dzn_gear (входит в dzn_dynai) для выдачи снаряжения союзным и вражеским силам. См. [подробную инструкцию](https://github.com/10Dozen/dzn_gear#google-slides-howto). Наборы для ванильных юнитов доступны в wiki репозитории dzn_gear.

##### Снаряжение юнитов и техники: IFAK
Не забудьте всем юнитам выдать индивидуальные наборы первой помощи. Замените строку UNIFORM ITEMS в ваших наборах следующей (кроме различных бинтов также включает пластикоые наручники, фонарик и беруши):
<br />    

    ["<UNIFORM ITEMS >> ",[["ACE_fieldDressing",5],["ACE_packingBandage",5],["ACE_elasticBandage",5],["ACE_tourniquet",2],["ACE_morphine",2],["ACE_epinephrine",2],["ACE_quikclot",5],["ACE_CableTie",2],["ACE_Flashlight_MX991",1],["ACE_EarPlugs",1]]],

##### Снаряжение юнитов и техники: Командиры
Командирам взвода и отделений необходимо выдать ДВ-радиостанцию (рюкзак), инструменты карты (ACE_Maptools) и бинокль\дальномер (Nite 21, Vector). 
<br />Также не будет лишним выдать по 1-2 дымовые гранаты (разного цвета) всем командирам и лидерам команд.

##### Снаряжение юнитов и техники: Общий шаблон
Если иного не предусмотрено условиями миссии, то все юинты должны иметь следующие предметы в наборе (карта, часы, компас, КВ-радио):
<br />    

    ["<ASSIGNED ITEMS >>  ","ItemMap","ItemCompass","ItemWatch","ItemRadio"],

_Squad Leader, Platoon Leader, Командир отделения, Командир взвода_
- Винтовка, (опц.) прицел 4х или коллиматорный\открытый, (опц.) ЛЦУ
- x6-8 магазинов (опц. 1 с трассерными)
- (опц.) пистолет, 3 магазина
- х1-2 ручные гранаты
- x1-2 ручные дымовые гранаты
- Бинокль\Дальномер, инструменты карты
- ДВ рация

_FTL, Старший стрелок_
- Винтовка (опц. с подствольным гранатометом) или легкий пулемет (типа РПК), прицел 4х или коллиматорный\открытый, (опц.) ЛЦУ
- x8 магазинов (опц. 1 с трассерными)
- x6 гранат для подствольного гранатомета (осколочные)
- х4 гранат для подствольного гранатомета (цветной дым или осветительные)
- х1-2 ручные гранаты
- x1-2 ручные дымовые гранаты

_Grenadier, Стрелок (ГП)_
- Винтовка с подствольным гранатометом, коллиматорный\открытый, (опц.) ЛЦУ
- x8-10 магазинов (опц. 1 с трассерными)
- x6-10 гранат для подствольного гранатомета
- х1-2 ручные гранаты
- (опц.) одноразовый гранатомет типа РШГ\РПГ-18\АТ-4

_Automatic Rifleman, Пулеметчик_
- Пулемет, (опц.) прицел 4х, (опц.) ЛЦУ
- 2-3х коробки по 100
- х1-2 ручные гранаты

_Rifleman, Стрелок, Стрелок помощник гранатометчика, Гранатометчик_
- Винтовка, (опц.) коллиматорный прциел, (опц.) ЛЦУ
- x8-10 магазинов (опц. 1 с трассерными)
- х2-3 ручные гранаты
- Рюкзак с: 2-3 коробками для пулемета (или) 2-3 выстрелами для РПГ-7\SMAW
- (опц.) одноразовый гранатомет типа РШГ\РПГ-18\АТ-4 (или) РПГ-7\SMAW для гранатометчика + пристрелочные патроны
