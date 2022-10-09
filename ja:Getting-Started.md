かきこみちゅう！ W.I.P！


## はじめに

Centurion System (以下 System) のガイドへようこそ!

ここでは System の基本的な使い方や、API を用いた高度な使い方を学ぶことができます

右のサイドバーから、あなたが必要な項目へ飛ぶことができるはずです

## インストール

System をインストールするには VRChat Creator Companion (以下VCC) でセットアップされた Unity Project が必要です

### VRChat Creator Companion

To be written

### Unity Package Manager

To be written

## サンプルシーンを見てみる

次に、サンプルシーンを開いて、System の構成を見ていきましょう

### 基本構成

基本的に、System に属しているモノは `Logics` 下に置かれています

`Logics` 内を見てみるとおおまかに 3 つのモジュールに分かれています

#### Gun

Gun モジュールにはおおまかにこれらのオブジェクトが所属しています

- [[GunVariantData|en:class GunVariantData]]
  - `Logics/System/GunManager/VariantData/` 下
  - [[ManagedGun|en:class ManagedGun]] によって使われる銃に関する情報を保持してくれているモノ
- [[ManagedGun|en:class ManagedGun]]
  - `Logics/System/GunManager/ManagedGuns/` 下
  - 実際にシーン内で"召喚"している銃の実体
- [[GunManager|en:class GunManager]]
  - `Logics/System/GunManager`
  - [[ManagedGun|en:class ManagedGun]] と [[GunVariantData|en:class GunVariantData]] を組み付けてくれるモノ

#### Player

### 遊んでみる

## サンプルシーンを改変する

### SFXを変える

### 銃モデルを変える

### アニメーションを作る

### 銃性能を変える

### ヒット時の表示/SFXを変える

## APIを使ってみる

### ヒット時の処理を変更してみる

### HPを追加してみる

### 新しい銃の挙動を作ってみる