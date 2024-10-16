Step 1.  Modify your worldserver.conf and add the following line.
![image](https://github.com/user-attachments/assets/cd7d3408-de78-4ffd-abe9-63963c625b09)

At the end of command table inside of src/server/scripts/Commands/cs_misc.cpp add the entry for xprate
![image](https://github.com/user-attachments/assets/d4475fb8-620f-4fc3-bf08-f82bf441387f)

Next add the following anywhere within cs_misc.cpp

    static bool HandleXPRateCommand(ChatHandler* handler, char const* args)
    {
       Player* player = handler->GetSession()->GetPlayer();
       uint32 guid = player->GetGUID();

       if (!*args) {
           QueryResult result = CharacterDatabase.PQuery("SELECT xprate FROM character_xprate WHERE id = %u", guid);
           size_t size = result ? (*result)[0].GetUInt32() : 0;

           if (size) {
               uint32 currate = (*result)[0].GetUInt32();

               if (currate)
                   handler->PSendSysMessage(LANG_CHAR_XPRATE, currate);
               return true;
           }
           else {
               return false;
           }
           return false;
       }

       std::string argstr = (char*)args;
       int newrate = stoi(argstr);
       int maxrate = sWorld->getRate(Rates::RATE_XP_MAX);

       if (newrate > maxrate)
           newrate = maxrate;
       else if (newrate < 0)
           newrate = 0;
       else
           newrate = stoi(argstr);

       CharacterDatabasePreparedStatement* stmt = CharacterDatabase.GetPreparedStatement(CHAR_UPD_XPRATE);
       stmt->setUInt64(0, guid);
       stmt->setUInt32(1, newrate);
       stmt->setUInt32(2, newrate);
       CharacterDatabase.Execute(stmt);
       handler->PSendSysMessage("New Rates set to: %u", newrate);
       return true;
    }

That's it for that file.  Next we move onto src\server\database\Database\Implementation\CharDatabase.h and add the following: 
![image](https://github.com/user-attachments/assets/81175016-32fe-4e97-b62b-5557f32ba6dd)

Then into src\server\database\Database\Implementation\CharDatabase.cpp we add the following right below the last prepared statement.
    `PrepareStatement(CHAR_UPD_XPRATE, "INSERT INTO character_xprate (id, xprate) VALUES(?, ?) ON DUPLICATE KEY UPDATE xprate=?", CONNECTION_ASYNC);`

Next open up src\server\game\Entities\Player\KillRewarder.cpp and at around line 134 at the top of void KillRewarder::RewardXP right after uint32 xp(_xp) add the following 

        uint32 guid = player->GetGUID();
        uint32 newrate = 0;
        if (QueryResult result = CharacterDatabase.PQuery("SELECT xprate FROM character_xprate WHERE id = %u", guid)) {
            newrate = result->Fetch()->GetUInt32();
            if (newrate == 0)
                xp = 0;
        }
        else 
            newrate = sWorld->getRate(Rates::RATE_XP_KILL);

Then a few lines down change the line that says: `xp *= diff > int32(sWorld->getIntConfig(CONFIG_XP_KILL_LEVEL_DIFFERENCE)) ? 0 : sWorld->getRate(RATE_XP_KILL, player);` to the following: 

    xp *= diff > int32(sWorld->getIntConfig(CONFIG_XP_KILL_LEVEL_DIFFERENCE)) ? 0 : newrate;

Now in the same directory in Player.cpp look for the following: 
![image](https://github.com/user-attachments/assets/e9229f25-6a44-4027-9eab-83b37df13b0f)

Directly below the uint32 XP = 0 we are going to add the following:

                uint32 guid = Player::GetGUID();
                uint32 newrate = 0;
                ;
                if (QueryResult result = CharacterDatabase.PQuery("SELECT xprate FROM character_xprate WHERE id = %u", guid)) {
                    newrate = result->Fetch()->GetUInt32();
                    if (newrate == 0);
                }
                else
                    newrate = sWorld->getRate(Rates::RATE_XP_EXPLORE);

![image](https://github.com/user-attachments/assets/e18726fd-a602-432e-aee5-c487aa540d72)

Now further down look for the above line of code. We are going to change that line to the following which will enable the xprate to work on quest experience as well as kills.

    uint32 guid = Player::GetGUID();
    uint32 newrate = 0;
    if (QueryResult result = CharacterDatabase.PQuery("SELECT xprate FROM character_xprate WHERE id = %u", guid)) {
        newrate = result->Fetch()->GetUInt32();
    }
    else
        newrate = sWorld->getRate(Rates::RATE_XP_QUEST);

    uint32 XP = IsQuestRewarded(quest_id) ? 0 : uint32(quest->XPValue(this) * newrate);


Now we need to go into src\server\game\World\World.h and look for the following block and add RATE_XP_MAX like shown:
![image](https://github.com/user-attachments/assets/1180eef1-f94f-4207-a54c-8e208190fb4f)

Next is World.cpp and look for the following block and add the highlighted section
![image](https://github.com/user-attachments/assets/470d051e-1aa0-4635-9c11-c57ea01a10ca)

Next up we need to open up our database and create a new table under our characters database.  Create a table named character_xprate with two rows in it named id which is an int unsigned and xprate which is just an int.  Set the id as the primary key.

Next we need to go into trinity_strings in the world database and add a new row with this in content_default:  Current Rate: %u  Take note of the entry number that gets generated.  Absolutely DO NOT LET IT USE ENTRY NUMBER 0.  It's a good idea to first create a new entry and for the content put DO NOT USE!  This particular entry gets ignored by the core so we cannot put anything that we need in there.  

Finally inside of src\server\game\Miscellaneous\Language.h we add the following line all the way at the bottom right after the last entry.  Change the number to whatever your entry id ended up being.

    // Custom
    LANG_CHAR_XPRATE                        = 185,


That should be it.  Build your source, restart the worldserver, log in, test it out.  Syntax is .xprate <rate>  to set a rate or .xprate to see your current rate.