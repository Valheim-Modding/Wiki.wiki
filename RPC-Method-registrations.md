**BaseAI**

| Name                | Method                  | Params                | Registers to |
|---------------------|-------------------------|-----------------------|--------------|
| Alert               | RPC_Alert               | _NONE_                | ZNetView     |
| OnNearProjectileHit | RPC_OnNearProjectileHit | Vector3, Float, ZDOID | ZNetView     |

**Beehive**

| Name    | Method      | Params | Registers to |
|---------|-------------|--------|--------------|
| Extract | RPC_Extract | _NONE_ | ZNetView     |

**Character**

| Name       | Method         | Params      | Registers to |
|------------|----------------|-------------|--------------|
| Damage     | RPC_Damage     | HitData     | ZNetView     |
| Heal       | RPC_Heal       | Float, Bool | ZNetView     |
| AddNoise   | RPC_AddNoise   | Float       | ZNetView     |
| Stagger    | RPC_Stagger    | Vector3     | ZNetView     |
| ResetCloth | RPC_ResetCloth | _NONE_      | ZNetView     |
| SetTamed   | RPC_SetTamed   | Bool        | ZNetView     |

**Chat**

| Name        | Method          | Params                       | Registers to |
|-------------|-----------------|------------------------------|--------------|
| ChatMessage | RPC_ChatMessage | Vector3, Int, String, String | ZRoutedRpc   |

**Container**

| Name           | Method             | Params | Registers to |
|----------------|--------------------|--------|--------------|
| RequestOpen    | RPC_RequestOpen    | Long   | ZNetView     |
| OpenRespons    | RPC_OpenRespons    | Bool   | ZNetView     |
| RequestTakeAll | RPC_RequestTakeAll | Long   | ZNetView     |
| TakeAllRespons | RPC_TakeAllRespons | Bool   | ZNetView     |

**CookingStation**

| Name           | Method             | Params      | Registers to |
|----------------|--------------------|-------------|--------------|
| RemoveDoneItem | RPC_RemoveDoneItem | _NONE_      | ZNetView     |
| AddItem        | RPC_AddItem        | String      | ZNetView     |
| SetSlotVisual  | RPC_SetSlotVisual  | Int, String | ZNetView     |

**DamageText**

| Name       | Method         | Params   | Registers to |
|------------|----------------|----------|--------------|
| DamageText | RPC_DamageText | ZPackage | ZRoutedRpc   |

**Destructible**

| Name            | Method              | Params  | Registers to |
|-----------------|---------------------|---------|--------------|
| Damage          | RPC_Damage          | HitData | ZNetView     |
| CreateFragments | RPC_CreateFragments | _NONE_  | ZNetView     |

**Door**

| Name    | Method      | Params | Registers to |
|---------|-------------|--------|--------------|
| UseDoor | RPC_UseDoor | Bool   | ZNetView     |

**Fermenter**

| Name    | Method      | Params | Registers to |
|---------|-------------|--------|--------------|
| AddItem | RPC_AddItem | String | ZNetView     |
| Tap     | RPC_Tap     | _NONE_ | ZNetView     |

**Fireplace**

| Name    | Method      | Params | Registers to |
|---------|-------------|--------|--------------|
| AddFuel | RPC_AddFuel | _NONE_ | ZNetView     |

**Fish**

| Name          | Method            | Params | Registers to |
|---------------|-------------------|--------|--------------|
| RequestPickup | RPC_RequestPickup | _NONE_ | ZNetView     |
| Pickup        | RPC_Pickup        | _NONE_ | ZNetView     |

**FishingFloat**

| Name   | Method     | Params | Registers to |
|--------|------------|--------|--------------|
| Nibble | RPC_Nibble | ZDOID  | ZNetView     |

**FootStep**

| Name | Method   | Params       | Registers to |
|------|----------|--------------|--------------|
| Step | RPC_Step | Int, Vector3 | ZNetView     |

**Game**

| Name                    | Method                      | Params                       | Registers to |
|-------------------------|-----------------------------|------------------------------|--------------|
| SleepStart              | SleepStart                  | _NONE_                       | ZRoutedRpc   |
| SleepStop               | SleepStop                   | _NONE_                       | ZRoutedRpc   |
| Ping                    | RPC_Ping                    | Float                        | ZRoutedRpc   |
| Pong                    | RPC_Pong                    | Float                        | ZRoutedRpc   |
| DiscoverLocationRespons | RPC_DiscoverLocationRespons | String, Int, Vector3         | ZRoutedRpc   |
| DiscoverClosestLocation | RPC_DiscoverClosestLocation | String, Vector3, String, Int | ZRoutedRpc   |

**ItemDrop**

| Name       | Method         | Params | Registers to |
|------------|----------------|--------|--------------|
| RequestOwn | RPC_RequestOwn | _NONE_ | ZNetView     |

**ItemStand**

| Name              | Method                | Params      | Registers to |
|-------------------|-----------------------|-------------|--------------|
| DropItem          | RPC_DropItem          | _NONE_      | ZNetView     |
| RequestOwn        | RPC_RequestOwn        | _NONE_      | ZNetView     |
| DestroyAttachment | RPC_DestroyAttachment | _NONE_      | ZNetView     |
| SetVisualItem     | RPC_SetVisualItem     | String, Int | ZNetView     |

**MasterClient**

| Name       | Method         | Params   | Registers to |
|------------|----------------|----------|--------------|
| ServerList | RPC_ServerList | ZPackage | ZRpc         |

**MessageHud**

| Name        | Method          | Params      | Registers to |
|-------------|-----------------|-------------|--------------|
| ShowMessage | RPC_ShowMessage | Int, String | ZRoutedRpc   |

**MineRock**

| Name | Method   | Params       | Registers to |
|------|----------|--------------|--------------|
| Hit  | RPC_Hit  | HitData, Int | ZNetView     |
| Hide | RPC_Hide | Int          | ZNetView     |

**MineRock5**

| Name          | Method            | Params       | Registers to |
|---------------|-------------------|--------------|--------------|
| Damage        | RPC_Damage        | HitData, Int | ZNetView     |
| SetAreaHealth | RPC_SetAreaHealth | Int, Float   | ZNetView     |

**Pickable**

| Name      | Method        | Params | Registers to |
|-----------|---------------|--------|--------------|
| SetPicked | RPC_SetPicked | Bool   | ZNetView     |
| Pick      | RPC_Pick      | _NONE_ | ZNetView     |

**PickableItem**

| Name | Method   | Params | Registers to |
|------|----------|--------|--------------|
| Pick | RPC_Pick | _NONE_ | ZNetView     |

**Player**

| Name       | Method         | Params           | Registers to |
|------------|----------------|------------------|--------------|
| OnDeath    | RPC_OnDeath    | _NONE_           | ZNetView     |
| Message    | RPC_Message    | Int, String, Int | ZNetView     |
| OnTargeted | RPC_OnTargeted | Bool, Bool       | ZNetView     |
| UseStamina | RPC_UseStamina | Float            | ZNetView     |

**PrivateArea**

| Name            | Method              | Params       | Registers to |
|-----------------|---------------------|--------------|--------------|
| ToggleEnabled   | RPC_ToggleEnabled   | Long         | ZNetView     |
| TogglePermitted | RPC_TogglePermitted | Long, String | ZNetView     |
| FlashShield     | RPC_FlashShield     | _NONE_       | ZNetView     |

**Projectile**

| Name  | Method    | Params | Registers to |
|-------|-----------|--------|--------------|
| OnHit | RPC_OnHit | _NONE_ | ZNetView     |

**RandEventSystem**

| Name     | Method       | Params                 | Registers to |
|----------|--------------|------------------------|--------------|
| SetEvent | RPC_SetEvent | String, Float, Vector3 | ZRoutedRpc   |

**SEMan**

| Name            | Method              | Params       | Registers to |
|-----------------|---------------------|--------------|--------------|
| AddStatusEffect | RPC_AddStatusEffect | String, Bool | ZNetView     |

**Ship**

| Name     | Method       | Params | Registers to |
|----------|--------------|--------|--------------|
| Stop     | RPC_Stop     | _NONE_ | ZNetView     |
| Forward  | RPC_Forward  | _NONE_ | ZNetView     |
| Backward | RPC_Backward | _NONE_ | ZNetView     |
| Rudder   | RPC_Rudder   | Float  | ZNetView     |

**ShipControlls**

| Name           | Method             | Params | Registers to |
|----------------|--------------------|--------|--------------|
| RequestControl | RPC_RequestControl | ZDOID  | ZNetView     |
| ReleaseControl | RPC_ReleaseControl | ZDOID  | ZNetView     |
| RequestRespons | RPC_RequestRespons | Bool   | ZNetView     |

**Smelter**

| Name           | Method             | Params | Registers to |
|----------------|--------------------|--------|--------------|
| AddOre         | RPC_AddOre         | String | ZNetView     |
| AddFuel        | RPC_AddFuel        | _NONE_ | ZNetView     |
| EmptyProcessed | RPC_EmptyProcessed | _NONE_ | ZNetView     |

**Talker**

| Name | Method  | Params              | Registers to |
|------|---------|---------------------|--------------|
| Say  | RPC_Say | Int, String, String | ZNetView     |

**Tameable**

| Name    | Method      | Params | Registers to |
|---------|-------------|--------|--------------|
| Command | RPC_Command | ZDOID  | ZNetView     |

**TeleportWorld**

| Name   | Method     | Params | Registers to |
|--------|------------|--------|--------------|
| SetTag | RPC_SetTag | String | ZNetView     |

**TerrainComp**

| Name           | Method             | Params   | Registers to |
|----------------|--------------------|----------|--------------|
| ApplyOperation | RPC_ApplyOperation | ZPackage | ZNetView     |

**TreeBase**

| Name   | Method     | Params  | Registers to |
|--------|------------|---------|--------------|
| Damage | RPC_Damage | HitData | ZNetView     |
| Grow   | RPC_Grow   | _NONE_  | ZNetView     |
| Shake  | RPC_Shake  | _NONE_  | ZNetView     |

**TreeLog**

| Name   | Method     | Params  | Registers to |
|--------|------------|---------|--------------|
| Damage | RPC_Damage | HitData | ZNetView     |

**Vagon**

| Name          | Method            | Params | Registers to |
|---------------|-------------------|--------|--------------|
| RequestOwn    | RPC_RequestOwn    | _NONE_ | ZNetView     |
| RequestDenied | RPC_RequestDenied | _NONE_ | ZNetView     |

**WearNTear**

| Name               | Method              | Params  | Registers to |
|--------------------|---------------------|---------|--------------|
| WNTDamage          | RPC_Damage          | HitData | ZNetView     |
| WNTRemove          | RPC_Remove          | _NONE_  | ZNetView     |
| WNTRepair          | RPC_Repair          | _NONE_  | ZNetView     |
| WNTHealthChanged   | RPC_HealthChanged   | Float   | ZNetView     |
| WNTCreateFragments | RPC_CreateFragments | _NONE_  | ZNetView     |

**ZDOMan**

| Name       | Method         | Params   | Registers to | Hash        |
|------------|----------------|----------|--------------|-------------|
| DestroyZDO | RPC_DestroyZDO | ZPackage | ZRoutedRpc   |   199378019 |
| RequestZDO | RPC_RequestZDO | ZDOID    | ZRoutedRpc   |  -362763758 |
| ZDOData    | RPC_ZDOData    | ZPackage | ZRpc         | -1975616347 |

**ZNet**

| Name            | Method              | Params        | Registers to | Hash        |
|-----------------|---------------------|---------------|--------------|-------------|
| PeerInfo        | RPC_PeerInfo        | ZPackage      | ZRpc         |  -725574882 |
| Disconnect      | RPC_Disconnect      | _NONE_        | ZRpc         |   838896224 |
| ServerHandshake | RPC_ServerHandshake | _NONE_        | ZRpc         |  1233642074 |
| Error           | RPC_Error           | Int           | ZRpc         |    22442200 |
| ClientHandshake | RPC_ClientHandshake | Bool          | ZRpc         |  1021693670 |
| RefPos          | RPC_RefPos          | Vector3, Bool | ZRpc         |  1664081997 |
| PlayerList      | RPC_PlayerList      | ZPackage      | ZRpc         |  -265949079 |
| RemotePrint     | RPC_RemotePrint     | String        | ZRpc         |   -23454927 |
| CharacterID     | RPC_CharacterID     | ZDOID         | ZRpc         |  1191884308 |
| Kick            | RPC_Kick            | String        | ZRpc         |   325352240 |
| Ban             | RPC_Ban             | String        | ZRpc         |   696030461 |
| Unban           | RPC_Unban           | String        | ZRpc         |  -508691474 |
| Save            | RPC_Save            | _NONE_        | ZRpc         | -1966746939 |
| PrintBanned     | RPC_PrintBanned     | _NONE_        | ZRpc         | -1263364653 |
| NetTime         | RPC_NetTime         | Double        | ZRpc         | -2045981424 |

**ZNetScene**

| Name        | Method          | Params                   | Registers to |
|-------------|-----------------|--------------------------|--------------|
| SpawnObject | RPC_SpawnObject | Vector3, Quaternion, Int | ZRoutedRpc   |

**ZoneSystem**

| Name          | Method            | Params       | Registers to | Hash        |
|---------------|-------------------|--------------|--------------|-------------|
| SetGlobalKey  | RPC_SetGlobalKey  | String       | ZRoutedRpc   | -1215329460 |
| GlobalKeys    | RPC_GlobalKeys    | List<string> | ZRoutedRpc   | -1090292557 |
| LocationIcons | RPC_LocationIcons | ZPackage     | ZRoutedRpc   | -1100589719 |

**ZRoutedRpc**

| Name      | Method        | Params   | Registers to | Hash        |
|-----------|---------------|----------|--------------|-------------|
| RoutedRPC | RPC_RoutedRPC | ZPackage | ZRpc         |  -667652280 |

**ZSyncAnimation**

| Name       | Method         | Params | Registers to |
|------------|----------------|--------|--------------|
| SetTrigger | RPC_SetTrigger | String | ZNetView     |