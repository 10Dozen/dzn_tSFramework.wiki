    #include "dzn_commonFunctions\dzn_commonFunctions.hpp"
    #include "dzn_commonFunctions\ui\baseDialogs.hpp"
    #include "dzn_commonFunctions\ui\copyPasteDialog.hpp"
    #include "dzn_commonFunctions\ui\dynamicDialog.hpp"

    class Header
    {
    	gameType = Coop;
    	minPlayers = 1;
    	maxPlayers = 19;
    };

    enableDebugConsole = 1;
    disabledAI = 1;
    respawnDelay = 9999999; 

    onLoadName = "CO19 Der Reede";
    author = "Tactical Shift";

    onLoadMission = "Спасение рядового журналиста";
    overviewText = "Спасение рядового журналиста";

    loadScreen = "der_reede.jpg";
    overviewPicture = "der_reede.jpg";

    class Params
    {	
    	class par_daytime
    	{
    		title = "Время суток";
    		values[] = {15,22};
    		default = 15;
    		texts[] = {"День","Ночь"};
    	};	
    	class dzn_brv_enabled
    	{
    		title = "tS AAR Logging";
    		values[] = {0,1};
    		texts[] = {"Disabled","Enabled"};
    		default = 0;
    	};
    };

    class CfgDebriefing
    {  
    	class Win
    	{
    		title = "Задание выполнено";
    		subtitle = "Тушканы ликуют!";
    		description = "Журналист спасен, статья увидит свет в ближайшее время.";
    	};
    	class KilledLose
    	{
    		title = "Восхитительный провал";
    		subtitle = "Журналист погиб";
    		description = "Журналист погиб при невыясненых обстоятельствах, национальное общество проблем тушканчиков горюет.";
    	};			
    	class Lose
    	{
    		title = "Задание провалено";
    		subtitle = "Все погибли";
    		description = "Восхитетльно погибли, не достигнув поставленных задач.";
    	};
    };`