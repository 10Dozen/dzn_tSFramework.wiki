Рассмотрим создание простой миссии на конкретном примере - спасение заложника.

#### 1: Идея

Придумайте основные цели миссии, участвующие стороны и задействованые в миссии силы. Определитесь где будет происходить действие миссии.
<br />В нашем случае, цель - спасение плененного журналиста из рук Талибана, силами 2 отделений KSK, провинция Кундуз, Афганистан.

#### 2: Расстановка объектов
<b>2.1 Игроки</b>
- В редакторе создайте юнит <tt>NATO - Rifleman/Стрелок</tt> для каждого из отрядов игроков, задействованых в миссии (первый юнит для 1'1, второй юнит для 1'2 и т.д.). Если в миссии планируется применять более одного отряда (отделения), то  создайте отдельный отряд для командира взвода. Обязательно используйте стандартные юниты/фракции Arma 3!

- Создайте еще по 8 юнитов в каждый отряд кроме взводного (суммарно 1 + 8 = 9 человек в каждом отряде), объедините добавленных юнитов в группу ранее созданного стрелка (имейте ввиду, что порядок присоединения юнитов к лидеру будет соответствовать порядку слотов).

- В настройках группы укажите позывной группы, если это необходимо (на слотинге эти значения не применятся, однако после старта игры отрядам присвоится указанный позывной). Установите <tt>Behavior / Поведение = Safe / Безопасно</tt>, отметьте чекбокс <tt>Playable / Играет</tt>

- Редактируем каждого юнита в отряде (в порядке присоединения юнитов к группе): 
<br /><tt>1. Role Description/Описание = 1'1 Squad Leader или 1'2 Squad Leader | Rank/Звание = Sergeant/Сержант</tt>
<br /><tt>2. Role Description/Описание = RED - FTL | Rank/Звание = Corporal/Капрал</tt>
<br /><tt>3. Role Description/Описание = Automatic Rifleman | Rank/Звание = Private/Рядовой</tt>
<br /><tt>4. Role Description/Описание = Grenadier | Rank/Звание = Private/Рядовой</tt>
<br /><tt>5. Role Description/Описание = Rifleman | Rank/Звание = Private/Рядовой</tt>
<br /><tt>6. Role Description/Описание = BLUE - FTL | Rank/Звание = Corporal/Капрал</tt>
<br /><tt>7. Role Description/Описание = Automatic Rifleman | Rank/Звание = Private/Рядовой</tt>
<br /><tt>8. Role Description/Описание = Grenadier | Rank/Звание = Private/Рядовой</tt>
<br /><tt>9. Role Description/Описание = Rifleman | Rank/Звание = Private/Рядовой</tt>
<br />Для роли лидера взвода:
<br /><tt>Role Description/Описание = Platoon Leader | Rank/Звание = Lieutenant/Лейтенант</tt>

<b>2.2 Ключевые объекты миссии</b>
- Установите объекты цели миссии. В нашем случае это журналист (гражданский). Называем юнит <tt>press</tt>

<b>2.3 Транспорт</b>
- Установите достаточое количество машин (или другой техники) если они могут понадобится игрокам для достижения зоны операции. Обязательно ставьте технику сразу БЕЗ экипажа.

<b>2.4 Декоративные объекты</b>
- Установите всеразличные объекты играющие роль декораций (бункеры, палатки, мелкие предметы и т.п.).

##### 3: Установка dzn_dynai, dzn_brv, dzn_tSF
Скачать: https://github.com/10Dozen/dzn_dynai, https://github.com/10Dozen/dzn_tSFramework, https://github.com/10Dozen/tS_AARViewer
<br />Распакуйте архивы в отдельные папки, а затем содержимое архива dzn_dynai скопируйте в папку своей миссии. Затем скопируйте содержимое dzn_tSFramework, но НЕ заменяйте никакие файлы. Содержимое повторяющихся файлов следует дополнить!
<br />Итого в файле <tt>init.sqf</tt> должно быть следующее:
<br />    

    enableSaving [false,false];

    // [@IsEditModeOn?, @Delay] execVM "dzn_gear\dzn_gear_init.sqf";
    // 0 @IsEditModeOn?: true or false - Edit mode activation,
    // 1 @Delay: NUMBER - script call delay (where 0 - is mission start). If not passed - runs without delay (before mission start);
    [false] execVM "dzn_gear\dzn_gear_init.sqf";
    [] execVM "dzn_dynai\dzn_dynai_init.sqf";
    // TS Framework
    [] execVM "dzn_tSFramework\dzn_tSFramework_Init.sqf";
    [] execVM "dzn_brv\dzn_brv_init.sqf;


##### 4: Создание условий завершения миссии 
Каждая миссия должна чем-то оканчиваться. Как минимум должен быть один позитивый и один негативный конец.
<br />В нашей миссии с заложником у нас есть три варианта:
<br />1. Заложник спасен (формально: заложник жив, заложник находится на базе, все игроки вернулись на базу)
<br />2. Заложник убит (формально: заложник мертв, все игроки вернулись на базу)
<br />3. Все игроки убиты (формально: все игроки убиты)

<br /><br />Настраиваем концовки:
- На базе игроков создаем триггер с названием <tt>baseTrg</tt>. Зона этого триггера будет представлять границу базы.
- В папке с миссией создаем файл <tt>initServer.sqf</tt> и внутри него помещаем следующий код:

      [] spawn {
      	BaseLoc = [baseTrg, false] call dzn_fnc_convertTriggerToLocation;
      	
      	[] spawn {
      		waitUntil { sleep 5; alive press && (getPos press in BaseLoc) };
      		MissionFinished = "Win";	
      		publicVariable "MissionFinished";
      	};
      	
      	[] spawn {
      		dzn_fnc_checkAllPlayersReturned = {
      			private _result = true;
      			{
            				if !((getPosATL _x) in BaseLoc) exitWith { _result = false; };
      			} forEach (call BIS_fnc_listPlayers);
      			
      			_result
      		};
		waitUntil { sleep 5; !alive press && (call dzn_fnc_checkAllPlayersReturned) };
		MissionFinished = "KilledLose";
		publicVariable "MissionFinished";
      	};
	
      	[] spawn {
      		waitUntil { sleep 20; {alive _x} count (call BIS_fnc_listPlayers) == 0 };
            		MissionFinished = "Lose";
      		publicVariable "MissionFinished";		
      	};
            };

##### 5: Логика миссии

##### 6: Настройка description.ext 
##### 7: Создание китов
##### 8: Настройка Gear Assignment Table
##### 9: Создание зон для dzn_dynai

##### 10: Написание брифинга
##### 11: Размещение маркеров
##### 12: Настройки миссии
##### 13: Настройка dzn_tSFramework