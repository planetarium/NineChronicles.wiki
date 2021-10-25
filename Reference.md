## Main Directory
| Path | Content |
| --- | --- |
| [Assets/_Scenes/](https://github.com/planetarium/NineChronicles/tree/development/nekoyume/Assets/_Scenes) | Contains scenes |
| [Assets/_Scripts/](https://github.com/planetarium/NineChronicles/tree/development/nekoyume/Assets/_Scripts) | Contains Nine Chronicle codes |
| [Assets/AddressableAssets/](https://github.com/planetarium/NineChronicles/tree/development/nekoyume/Assets/AddressableAssets) | Contains Nine Chronicle AddressableAssets |
| [Assets/Editor/](https://github.com/planetarium/NineChronicles/tree/development/nekoyume/Assets/Editor) | Contains Nine Chronicle editor codes |
| [Assets/Planetarium/](https://github.com/planetarium/NineChronicles/tree/development/nekoyume/Assets/Planetarium) | Contains some scripts used by Nine Chronicle |
| [Assets/Resources/](https://github.com/planetarium/NineChronicles/tree/development/nekoyume/Assets/Resources) | Contains almost all the resources used by the Nine Chronicle |
| [Assets/StreamingAssets/](https://github.com/planetarium/NineChronicles/tree/development/nekoyume/Assets/StreamingAssets) | Contains clo files from Nine Chronicle. clo files are mainly used to initialize the agent. |

## Main Class

### `IAgent`

Agent handles events from blockchain nodes.

```csharp
public interface IAgent
```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| Subject<long> | BlockIndexSubject |  | 
| long | BlockIndex |  | 
| PrivateKey | PrivateKey |  | 
| Address | Address |  | 
| BlockPolicySource | BlockPolicySource |  | 
| BlockRenderer | BlockRenderer |  | 
| ActionRenderer | ActionRenderer |  | 
| int | AppProtocolVersion |  | 
| Subject<BlockHash> | BlockTipHashSubject |  | 
| BlockHash | BlockTipHash |  | 

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| void | Initialize(CommandLineOptions options, PrivateKey privateKey, Action<bool> callback) |  | 
| void | EnqueueAction(GameAction gameAction) |  | 
| IValue | GetState(Address address) |  | 
| bool | IsActionStaged(Guid actionId, out TxId txId) |  | 
| FungibleAssetValue| GetBalance(Address address, Currency currency) |  | 

Inheritors

| Name | Summary | 
| --- | --- | 
| [Agent](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/BlockChain/Agent.cs) |  | 
| [RPCAgent](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/BlockChain/RPCAgent.cs) |  |

***

### `ActionHandler`

Manage block such as import, export..

```csharp
public abstract class ActionHandler
```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| bool | Pending |  | 
| Currency | GoldCurrency |  | 

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| void | Start(ActionRenderer renderer) |  | 
| void | UpdateCurrentAvatarState(AvatarState avatarState) |  | 

Inheritors

| Name | Summary | 
| --- | --- | 
| [ActionRenderHandler](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/BlockChain/ActionRenderHandler.cs) |  | 
| [ActionUnrenderHandler](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/BlockChain/ActionUnrenderHandler.cs)

***

### `ActionManager`

Creates an action of the game and puts it in the agent.

```csharp
public class ActionManager
```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| bool | IsLastBattleActionId(Guid actionId) |  | 

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| IObservable<ActionBase.ActionEvaluation<[CreateAvatar](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/CreateAvatar.cs)>> | CreateAvatar(int index, string nickName, int hair = 0, int lens = 0, int ear = 0, int tail = 0) |  | 
| IObservable<ActionBase.ActionEvaluation<[MimisbrunnrBattle](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/MimisbrunnrBattle.cs)>> | MimisbrunnrBattle(List<Costume> costumes,List<Equipment> equipments, List<Consumable> foods, int worldId, int stageId) |  | 
| IObservable<ActionBase.ActionEvaluation<[HackAndSlash](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/HackAndSlash.cs)>> | HackAndSlash(Player player, int worldId, int stageId, int playCount) |  | 
| IObservable<ActionBase.ActionEvaluation<[HackAndSlash](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/HackAndSlash.cs)>> | HackAndSlash(List<Costume> costumes, List<Equipment> equipments, List<Consumable> foods, int worldId, int stageId, int playCount) |  | 
| IObservable<ActionBase.ActionEvaluation<[CombinationConsumable](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/CombinationConsumable.cs)>> | CombinationConsumable(int recipeId, int slotIndex) |  | 
| IObservable<ActionBase.ActionEvaluation<[Sell](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/Sell.cs)>> | Sell(Guid tradableId, FungibleAssetValue price, int count, ItemSubType itemSubType) |  | 
| IObservable<ActionBase.ActionEvaluation<[SellCancellation](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/SellCancellation.cs)>> | SellCancellation(Address sellerAvatarAddress, Guid orderId, Guid tradableId, ItemSubType itemSubType) |  | 
| IObservable<ActionBase.ActionEvaluation<[UpdateSell](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/UpdateSell.cs)>> | UpdateSell(Guid orderId, Guid tradableId, FungibleAssetValue price, int count, ItemSubType itemSubType) |  | 
| IObservable<ActionBase.ActionEvaluation<[Buy](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/Buy.cs)>> | Buy(IEnumerable<PurchaseInfo> purchaseInfos, List<Nekoyume.UI.Model.ShopItem> shopItems) |  |
| IObservable<ActionBase.ActionEvaluation<[DailyReward](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/DailyReward.cs)>> | DailyReward() |  | 
| IObservable<ActionBase.ActionEvaluation<[ItemEnhancement](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/ItemEnhancement.cs)>> | ItemEnhancement(Guid itemId, Guid materialId, int slotIndex) |  |
| IObservable<ActionBase.ActionEvaluation<[RankingBattle](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/RankingBattle.cs)>> | RankingBattle(Address enemyAddress, List<Guid> costumeIds, List<Guid> equipmentIds, List<Guid> consumableIds) |  |
| IObservable<ActionBase.ActionEvaluation<[CombinationEquipment](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/CombinationEquipment.cs)>> | CombinationEquipment(int recipeId, int slotIndex, int? subRecipeId = null) |  |
| IObservable<ActionBase.ActionEvaluation<[RapidCombination](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/RapidCombination.cs)>> | RapidCombination(Address avatarAddress, int slotIndex) |  |
| IObservable<ActionBase.ActionEvaluation<[RedeemCode](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/RedeemCode.cs)>> | RedeemCode(string code) |  |
| IObservable<ActionBase.ActionEvaluation<[ChargeActionPoint](https://github.com/planetarium/lib9c/blob/development/Lib9c/Action/ChargeActionPoint.cs)>> | ChargeActionPoint() |  |
| void | PatchTableSheet(string tableName, string tableCsv) |   |





***

### `BlockManager`

Manage block such as import, export..

```csharp
public static class BlockManager
```

Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| string | GenesisBlockPath | Get the path of the genesis block | 

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| void | ExportBlock(Block<PolymorphicAction<ActionBase>> block, string path) | Encodes the block and exports it to a file | 
| void | Block<PolymorphicAction<ActionBase>> ImportBlock(string path) | Read a block from a file. | 
| void | Block<PolymorphicAction<ActionBase>> MineGenesisBlock(PendingActivationState[] pendingActivationStates) |  | 
| string | BlockPath(string filename) | Get the path of the block | 

***

### `BlockRenderHandler`

Handle the actions you need whenever a block is randomized.

```csharp
public class BlockRenderHandler
```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| void | Start(BlockRenderer blockRenderer) |  | 
| void | Stop() |  | 

***

### `ReorgInfo`



```csharp
public readonly struct ReorgInfo
```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| HashDigest<SHA256> | BranchpointHash |  | 
| HashDigest<SHA256> | OldTipHash |  | 
| HashDigest<SHA256> | NewTipHash |  | 

***

### `TransactionMap`



```csharp
public class TransactionMap
```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| bool | TryGetValue(Guid key, out TxId value) |  | 
| void | TryAdd(Guid key, TxId value) |  | 

***

### `StorePath`

```csharp
public static class StorePath
```
Enum

| Name | Summary | 
| --- | --- | 
| Production |  |
| Development|  |

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| string | GetDefaultStoragePath(Env? env = null) |  | 
| string | GetPrefixPath() |  | 

***

### `ErrorCode`

```csharp
public class ErrorCode
```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| (string, string, string) | GetErrorCode(Exception exc) |  | 

