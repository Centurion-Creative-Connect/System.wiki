かきこみちゅう！

書いている情報は `0.2.0-dev` ベースです！

# Table of contents
- [はじめに](#はじめに)
- [インストール](#インストール)
  * [VRChat Creator Companion](#vrchat-creator-companion)
  * [Unity Package Manager](#unity-package-manager)
- [サンプルシーンを見てみる](#サンプルシーンを見てみる)
  * [基本構成](#基本構成)
    + [Gun](#gun)
    + [Player](#player)
    + [Game](#game)
  * [遊んでみる](#遊んでみる)
    + [ClientSim で遊ぶ](#clientsim-で遊ぶ)
    + [VRChat クライアントで遊ぶ](#vrchat-クライアントで遊ぶ)
- [サンプルシーンを改変する](#サンプルシーンを改変する)
  * [SFX を変える](#sfx-を変える)
    + [銃の SFX を変える](#銃の-sfx-を変える)
    + [ヒット時の SFX を変える](#ヒット時の-sfx-を変える)
    + [足音を変える](#足音を変える)
  * [銃のモデルを変える](#銃のモデルを変える)
  * [銃のアニメーションを変える](#銃のアニメーションを変える)
  * [銃の性能を変える](#銃の性能を変える)
  * [ヒット時の表示を変える](#ヒット時の表示を変える)
- [APIを使ってみる](#apiを使ってみる)
  * [ヒット時の処理を変更してみる](#ヒット時の処理を変更してみる)
  * [HPを追加してみる](#hpを追加してみる)
  * [新しい銃の挙動を作ってみる](#新しい銃の挙動を作ってみる)


# はじめに

Centurion System (以下 System) のガイドへようこそ！

ここでは System の基本的な使い方や、API を用いた高度な使い方を学ぶことができます

~~右のサイドバーから、あなたが必要な項目へ飛ぶことができるはずです~~

# インストール

System をインストールするには VRChat Creator Companion (以下VCC) でセットアップされた Unity Project が必要です

## VRChat Creator Companion

To be written

## Unity Package Manager

To be written

# サンプルシーンを見てみる

次に、サンプルシーンを開いて、System の構成を見ていきましょう

## 基本構成

基本的に、System に属しているモノは `Logics` 下に置かれています

`Logics` 内を見てみると、 3 つのモジュールに分かれています

### Gun

Gun モジュールにはおおまかにこれらのオブジェクトたちが所属しています

- [[GunVariantData|en:class GunVariantData]]
  - `Logics/System/GunManager/VariantData/` 下
  - [[ManagedGun|en:class ManagedGun]] によって使われる、銃に関する情報を保持してくれているモノ
- [[ManagedGun|en:class ManagedGun]]
  - `Logics/System/GunManager/ManagedGuns/` 下
  - 実際にシーン内で"召喚"している、銃の実体 (グローバル)
- [[GunManager|en:class GunManager]]
  - `Logics/System/GunManager`
  - [[ManagedGun|en:class ManagedGun]] と [[GunVariantData|en:class GunVariantData]] を組み付けてくれるモノ
  - [[銃に関するイベント|en:class GunManagerCallbackBase]] を発火してくれます！

### Player

Player モジュールにはおおまかにこれら 2 つのオブジェクトたちが所属しています

(path分かりづらくてｺﾞﾒﾝﾈ)

- [[ShooterPlayer|en:class ShooterPlayer]]
  - `Logics/System/GameManager/PlayerManager/` 下
  - 各プレイヤーに付与され、追従するコライダーやチームタグ、戦績(KD)等を保持しているモノ (グローバル)
- [[PlayerManager|en:class PlayerManager]]
  - `Logics/System/GameManager/PlayerManager`
  - [[ShooterPlayer|en:class ShooterPlayer]] (実体は [[PlayerBase|en:class PlayerBase]] ) に対して追従すべきプレイヤーを指定したりしてくれるモノ
  - [[プレイヤーに関するイベント|en:class PlayerManagerCallbackBase]] を発火してくれます！

### Game

上記の Gun, Player モジュールのイベントを使って、ヒット時の処理等をしてくれるオブジェクトたちが居ます(大雑把)

理想では GameManager は Gun, Player モジュールから参照されるべきではないはずですが、現状は参照されてしまっています(要修正)

- [[LocalPlayerFollower|en:class LocalPlayerFollower]]
  - `Logics/System/LocalPlayerFollower`
  - ローカルのプレイヤーのみに追従するモノ
  - ローカルのみに表示したいモノたちがこの下に入っています
- [[LocalHitEffect|en:class LocalHitEffect]]
  - `Logics/System/LocalPlayerFollower/Player/LocalHitEffect`
  - ローカルのヒットエフェクトを(GameManagerによる発火を元に)実際に出しているモノ
- [[GameManager|en:class GameManager]]
  - `Logics/System/GameManager`
  - [[PlayerManager|en:class PlayerManager]], [[GunManager|en:class GunManager]], [[AudioManager|en:class AudioManager]] などの参照を持ってくれているモノ
  - [[ローカルのヒットエフェクト|en:class LocalHitEffect]] を [[PlayerManager のイベント|en:class PlayerManagerCallbackBase]] によって再生したり <= ????? LocalHitEffect 自身が実行すべき
  - リモートのヒットエフェクト を [[PlayerManager のイベント|en:class PlayerManagerCallbackBase]] によって再生したり <= ????? PlayerManager から実行すべきイベント
  - 銃が撃てるかどうかの状態を [[GunManager のイベント|en:class GunManagerCallbackBase]] によって返したりします

## 遊んでみる

このシーンは既に VRChat で使えるようにセットアップされており、`ClientSim` を使うか、`Build & Test` によって VRChat クライアント上で遊んでみることができます

### ClientSim で遊ぶ

UnityEditor 上の再生ボタンを押すと実行されます

### VRChat クライアントで遊ぶ

VRCSDK の Control Panel 内 Builder タブから起動するクライアント数を指定し、`Build & Test` ボタンを押すことで実行されます

# サンプルシーンを改変する

ここからは、実際に System を触って、自分好みに改変していく方法を学びます

## SFX を変える

System で SFX は基本的に [[AudioDataStore|en:class AudioDataStore]] によって保持されています

これは、

- 複数の AudioClip を指定
- 音量のランダマイズ
- ピッチのランダマイズ

することができ、銃声や足音を保持するのに適しているはずです

ただ... SFX と言ってもいろいろな音がありますね！

ここでは

- 銃の SFX
- ヒット時の SFX
- 足音... の SFX?
  - 足**音** ってもう被ってないですか?

について学ぶことができます！

### 銃の SFX を変える

銃の SFX に関しては( [[GunManager|en:class GunManager]] を使う場合であれば) 下記のような構成になっています

- [[GunVariantData|en:class GunVariantData]] が
  - [[GunAudioDataStore|en:class GunAudioDataStore]] を持っており、これが複数の
    - [[AudioDataStore|en:class AudioDataStore]] を持っている

そして、サンプルシーンでこれらは下記の位置にあります

- [[GunVariantData|en:class GunVariantData]]
  - `Logics/System/GunManager/VariantData/`
- [[GunAudioDataStore|en:class GunAudioDataStore]]
  - `Logics/System/GunManager/AudioData/GunAudioDataStores/`
- [[AudioDataStore|en:class AudioDataStore]]
  - `Logics/System/GunManager/AudioData/AudioDataStores/`

つまり、

1. [[GunVariantData|en:class GunVariantData]] から **変更したい銃** の [[GunAudioDataStore|en:class GunAudioDataStore]] を探し、
2. [[GunAudioDataStore|en:class GunAudioDataStore]] から **変更したい音** の [[AudioDataStore|en:class AudioDataStore]] を探し、
3. [[AudioDataStore|en:class AudioDataStore]] の *Clips* を変更する

ことで銃の SFX を変更することができます

### ヒット時の SFX を変える

残念ながら(?)ヒット時の SFX は今のところ [[AudioDataStore|en:class AudioDataStore]] を使用しない構成となっています...

ですが下記のような構成になっており、ｽｺﾞｸｼﾝﾌﾟﾙ! です

- [[LocalHitEffect|en:class LocalHitEffect]] が AudioSource や [[HitDisplay|en:class HitDisplay]] を持っており、実際再生されるのは
  - AudioSource です

そして、サンプルシーンでこれらは下記の位置にあります

- [[LocalHitEffect|en:class LocalHitEffect]]
  - `Logics/System/LocalPlayerFollower/LocalHitEffect`
- AudioSource
  - `Logics/System/LocalPlayerFollower/LocalHitEffect/HitAudio`

つまり、

1. どうにかして [[LocalHitEffect|en:class LocalHitEffect]] を探し、*Hit Sound* に入っている AudioSource を見つける
2. AudioSource に入っている *Audio Clip* を変更する

ことでヒット時の SFX を変更することができます

### 足音を変える

足音に関しては下記のような構成になっています

- [[PlayerManager|en:class PlayerManager]] が
  - [[FootstepAudioStore|en:class FootstepAudioStore]] を持っており、これが複数の
    - [[AudioDataStore|en:class AudioDataStore]] を持っている

そして、サンプルシーンでこれらは下記の位置にあります

- [[PlayerManager|en:class PlayerManager]]
  - `Logics/System/PlayerManager`
- [[FootstepAudioStore|en:class FootstepAudioStore]]
  - `Logics/System/AudioData/FootstepAudioStore`
- [[AudioDataStore|en:class AudioDataStore]]
  - `Logics/System/AudioData/FootstepAudioStore/`

つまり、

1. [[PlayerManager|en:class PlayerManager]] から [[FootstepAudioStore|en:class FootstepAudioStore]] を探し、
2. [[FootstepAudioStore|en:class FootstepAudioStore]] から **変更したい音** の [[AudioDataStore|en:class AudioDataStore]] を探し、
3. [[AudioDataStore|en:class AudioDataStore]] の *Clips* を変更する

ことで足音を変えることができます

また、Collider に対する足音設定に関しては [[FootstepMarker|en:class FootstepMarker]] と [[FootstepGenerator|en:class FootstepGenerator]] を参照してください

## 銃を追加する



## ヒット時の表示を変える

# APIを使ってみる

## ヒット時の処理を変更してみる

## HPを追加してみる

## 新しい銃の挙動を作ってみる