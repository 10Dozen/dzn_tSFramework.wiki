#### Игровые персонажи
- Базовый юнит - <tt>NATO - Rifleman/Стрелок</tt>. Обязательно используйте стандартные юниты/фракции Arma 3!

- В одной группе - 1 + 4 + 4 человека (9). 

- В настройках группы укажите позывной группы, если это необходимо (на слотинге эти значения не применятся, однако после старта игры отрядам присвоится указанный позывной). Установите <tt>Behavior / Поведение = Safe / Безопасно</tt>, отметьте чекбокс <tt>Playable / Играет</tt>

- Редактируем каждого юнита в отряде (в порядке присоединения юнитов к группе): 
<br /><tt>1'1 Squad Leader</tt> или <tt>1'2 Squad Leader</tt>, Rank/Звание = Sergeant/Сержант
<br /><tt>RED - FTL</tt>, Rank/Звание = Corporal/Капрал
<br /><tt>Automatic Rifleman</tt>, Rank/Звание = Private/Рядовой 
<br /><tt>Grenadier</tt>, Rank/Звание = Private/Рядовой 
<br /><tt>Rifleman</tt>, Rank/Звание = Private/Рядовой 
<br /><tt>BLUE - FTL</tt>, Rank/Звание = Corporal/Капрал
<br /><tt>Automatic Rifleman</tt>, Rank/Звание = Private/Рядовой
<br /><tt>Grenadier</tt>, Rank/Звание = Private/Рядовой
<br /><tt>Rifleman</tt>, Rank/Звание = Private/Рядовой
<br />Для роли лидера взвода:
<br /><tt>Platoon Leader</tt>, Rank/Звание = Lieutenant/Лейтенант

<b>Транспорт</b>
- Установите достаточое количество машин (или другой техники) если они могут понадобится игрокам для достижения зоны операции. Обязательно ставьте технику сразу БЕЗ экипажа.

##### Установка dzn_dynai, dzn_brv, dzn_tSF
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