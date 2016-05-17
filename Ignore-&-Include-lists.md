Currently the server and client configs are synchronized and the server will overwrite any changes made on the clients config, this will change.

To ignore a mod during the update/deletion process add it's file name to the MOD_IGNORE_LIST including extension:

    S:MOD_IGNORE_LIST <
       myMod.jar
       myBlocks.jar
    >

Configs by default are not synced, to include a config file in the sync process add it's file name to the CONFIG_INCLUDE_LIST including extension:

    S:CONFIG_INCLUDE_LIST <
       myConfig.cfg
       myClientConfig.cfg
    >