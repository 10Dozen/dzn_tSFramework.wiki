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

    onLoadName = "CO19 Mission_Name";
    author = "Tactical Shift";

    onLoadMission = "Краткое_описание";
    overviewText = "Краткое_описание";

    loadScreen = "pic.jpg";
    overviewPicture = "pic.jpg";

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
    		subtitle = "Успех!";
    		description = "Задача выполнена";
    	};    				
    	class Lose
    	{
    		title = "Задание провалено";
    		subtitle = "Провал!";
    		description = "Задача не была выполнена";
    	};
    };`