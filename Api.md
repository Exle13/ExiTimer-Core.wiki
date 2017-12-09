# Core
forward _void_ **_ExiTimer_OnStart_**();

forward _void_ **_ExiTimer_OnEnd_**();

forward _void_ **_ExiTimer_OnChangeState_**(_bool_ state);


native _bool_ **ExiTimer_IsStarted**();

native _bool_ **ExiTimer_IsEnabled**();

native _void_ **ExiTimer_SetState**(_bool_ state);

native _int_ **ExiTimer_GetDirectory**(_char_[] buffer, _int_ maxlength);

native _int_ **ExiTimer_GetChatPrefix**(_char_[] buffer, _int_ maxlength);


# Configs
native _int_ **ExiTimer_GetConfigFile**(const _char_[] name, _char_[] buffer, _int_ maxlength);


# Database
    enum ExiTimerDB_Type
    {
        ExiTimerDB_MySQL,
        ExiTimerDB_SQLite
    };

forward _void_ **_ExiTimer_OnDBConnected_**(_Database_ db, _ExiTimerDB_Type_ type);

forward _void_ **_ExiTimer_OnDBReConnect_**();


native _Database_ **ExiTimer_GetDatabase**();

native _ExiTimerDB_Type_ **ExiTimer_GetDatabaseType**();

native _int_ **ExiTimer_GetDatabasePrefix**(_char_[] buffer, _int_ maxlength);


# Logging
native _void_ **ExiTimer_Log**(const _char_[] format, _any_ ...);

native _void_ **ExiTimer_LogError**(const _char_[] format, _any_ ...);


# Map
forward _void_ **_ExiTimer_OnMapStart_**(_int_ id, _char_[] name);

forward _void_ **_ExiTimer_OnMapEnd_**(_int_ id, _char_[] name);


native _bool_ **ExiTimer_MapIsStarted**();

native _int_ **ExiTimer_GetCurrentMapId**();

native _void_ **ExiTimer_GetCurrentMapName**(_char_[] buffer, _int_ maxlength);


# Menu
forward _void_ **_ExiTimer_OnAdminMenuReady_**();

forward _void_ **_ExiTimer_OnClientMenuReady_**();


native _void_ **ExiTimer_ReDisplayAdminMenu**(_int_ client);

native _void_ **ExiTimer_ReDisplayClientMenu**(_int_ client);


native _bool_ **ExiTimer_AddToAdminMenu**(const _char_[] name, _ItemCallBack_ callback, _DisplayCallBack_ display_callback);

native _bool_ **ExiTimer_AddToClientMenu**(const _char_[] name, _ItemCallBack_ callback, _DisplayCallBack_ display_callback);


native _bool_ **ExiTimer_AddedToAdminMenu**(const _char_[] name);

native _bool_ **ExiTimer_AddedToClientMenu**(const _char_[] name);


native _void_ **ExiTimer_UnRegisterMe**();


# Player
forward _void_ **_ExiTimer_OnClientStarted_**(_int_ client, _float_ time);

forward _Action_ **_ExiTimer_OnClientPreFinished_**(_int_ client, _float_ &time);

forward _void_ **_ExiTimer_OnClientFinished_**(_int_ client, _float_ time);

forward _void_ **_ExiTimer_OnClientPaused_**(_int_ client, _float_ time);

forward _void_ **_ExiTimer_OnClientUnPaused_**(_int_ client, _float_ time, _float_ time_paused);


native _void_ **ExiTimer_StartTimer**(_int_ client);

native _float_ **ExiTimer_StopTimer**(_int_ client, _bool_ finished = true);

native _float_ **ExiTimer_GetTimerTime**(_int_ client);

native _void_ **ExiTimer_PauseTimer**(_int_ client);

native _void_ **ExiTimer_UnPauseTimer**(_int_ client);