> [!IMPORTANT]
> 必要なMigration作業量が多くなってしまっているため、わからないことがあれば気軽にご相談ください。

## TL;DR
Prefabをunpackせずに利用しており、その他Systemに関連するスクリプトが存在しない場合はそのまま更新することが可能です。

Prefabをunpackして利用している場合、[追加が必要なComponent](#追加が必要なComponent)、[今までの仕様と同等にするために必要なComponent](#今までの仕様と同等にするために必要なComponent)を追加する必要があります。

Systemに関連するスクリプトがある場合、それに対応したAssembly DefinitionとU# Assembly Definitionが必要です。

## 削除が必要なファイル

基本的にはVCCが削除してくれますが、更新後に下記のフォルダが残っている場合、削除してください。
- `Assets\Experimental\PlayerCounter`
- `Assets\ResetStatusDisplay`

## 対応が必要になるファイル

下記のAssemblyを参照しているCSharp-Assemblyに属するスクリプトは、新規でAssembly DefinitionとペアになるU# Assembly Definitionを作成し、Assembly Definition内のAssembly Definition Referenceを設定する必要があります。
- `VRC.Udon`
- `UdonSharp.Runtime`
- `CenturionCC.System`
- `CenturionCC.System.Commands`

> [!NOTE]
> `Assets\`下にある`.cs`ファイルで、上層に`Assembly Definition`アセットが無い物がAssembly-CSharp内に該当します。
> 更新後にコンパイルエラーが出るファイルと同層にAssembly Definition & U# Assembly Definitionを設定してください。

## 追加が必要なComponent

新しく追加され、追加が必要なComponentの説明です。これらが無い場合、独自でヒット状態のSyncを実装しなければ正常に動作しません。

> [!NOTE]
> `MassPlayerManager`Prefabを利用している場合は既に追加されているため、新しく追加する必要はありません。

### DamageDataSyncer

`0.6.0`以前は`PlayerBase`内でヒットデータをSyncしていましたが、これからは`DamageDataSyncer`がデータSyncをするようになります。

> [!TIP]
> `DamageDataSyncer`は必ずしも`PlayerBase`の数と同じである必要はありませんが、
> 二分の一の数である場合、二人のプレイヤーが一つの`DamageDataSyncer`を共有することになります。
> このとき、できるだけデータのロスを無くす処理をしていますが、Udonの仕様上、データロスが発生する可能性があります。

### DamageDataSyncerManager

上記の`DamageDataSyncer`を纏め、データの受け渡しをします。

### DamageDataResolver

`0.6.0`以前は`PlayerBase`内でヒットデータを受け取った場合にヒットという判定にしていましたが、これからは`DamageDataResolver`がヒット判定の有無を決定します。
`DamageDataResolver`は、上記の`DamageDataSyncerManager`からヒットデータを受け取り、判定が有効であった場合に`LastHitData`へデータを受け渡します。

### AutoReviver

`0.6.0`以前はヒット後の死んだ状態は時間ベースでの計算でしたが、`PlayerBase#IsDead`の追加によって死んだ状態を表現することができるようになりました。
また、蘇生処理を外部に出すことによって、個別の処理追加を容易にできるようになっています。これによって、`0.6.0`以前における自動蘇生の挙動を再現するためには、`AutoReviver`をScene上に追加する必要があります。

## 今までの仕様と同等にするために必要なComponent

機能が分割され、今までと同じようにするために追加が必要なComponentの説明です。追加をしなくても動作はしますが、0.6.0以前の挙動をしなくなります。

> [!NOTE]
> `MassGunManager`Prefabを利用している場合は既に追加されているため、新しく追加する必要はありませんが、エッジケースにおいて、若干の挙動の変更があります。

### ShootingRule

#### 概要

`GunManager`の機能として、新しく`ShootingRule`を設けました。これによって、撃てる状態を簡単にカスタマイズすることができるようになります。
この変更により、

- NoShootingInAirRule
- NoShootingWhileDeadRule
- NoShootingWhileNotInGameRule

が追加で実装され、これらComponentを追加することによって、プレイヤーの撃てる状態に対して制限を設けることができるようなりました。

#### `0.6.0`以前の挙動を再現する方法

下記のComponentをScene内に設置してください。

- NoShootingInAirRule
- NoShootingWhileDeadRule

> [!WARNING]
> `MassGunManager`Prefabに使用されている`DefaultShootingRuleSet`には、`NoShootingWhileNotInGameRule`が含まれているため、`0.6.0`以前の挙動とは異なります。

## Unity 2022について

Unity 2022の新規プロジェクトにて動作することを確認していますが、Unity 2019 -> 2022の段階で起こる可能性のある問題に関しては未テストです。
`0.6.0`からVRCSDK`3.5.0`と共存できるようになっているため、更新することが可能です。