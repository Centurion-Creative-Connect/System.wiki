## Description
銃のアニメーションは Model に付随する Animator コンポーネントを介して行われます。
この Animator は Animator Parameter を通して銃の情報を受け取ることが出来ます。

## Parameters
| Parameter Name  | Type    | Description |
| --------------- | ------- | ----------- |
| TriggerProgress | Float   | トリガーの引き度合い (ローカルのみ) | 
| CockingProgress | Float   | コッキングの引き度合い (ボルトアクション系のねじりを含まない) | 
| CockingTwist    | Float   | ボルトアクションのねじり度合い |
| HasBullet       | Bool    | 弾が装填されているかどうか |
| HasCocked       | Bool    | コッキングされた状態かどうか |
| State           | Int     | 銃の[State(状態)](gun-enums#state) |
| IsShooting      | Trigger | 銃を撃っている |
| IsShootingEmpty | Trigger | 銃を撃とうとしたがキャンセルされた |
| SelectorType    | Int     | 銃の[FireMode(射撃モード)](gun-enums#firemode) |