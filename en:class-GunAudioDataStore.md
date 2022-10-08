EN | [[JP|jp:GunAudioDataStore]]

## Description
**GunAudioDataStore** stores [[AudioDataStores|en:class AudioDataStore]] for basic [[Guns|en:class GunBase]] to play sounds.

## Inspector Properties
| Property: | Function: |
| --- | --- |
| Collision Audio | [[CollisionAudioStore\|en:class CollisionAudioStore]] to play when a gun collide with objects. |
| Shooting Audio | audio to play when shooting a gun. |
| Empty Shooting Audio | audio to play when failing to shoot a gun. |
| Cocking Twist Audio | audio to play when a gun transitioning to [[InCockingTwisting state\|en:enum GunState]]. |
| Cocking Pull Audio | audio to play when a gun transitioning to [[InCockingPull to InCockingPush state\|en:enum GunState]]. |
| Cocking Release Audio | audio to play when a gun transitioning to [[Idle state\|en:enum GunState]].|

## Properties
| Property: | Function: |
| --- | --- |
| Collision | Returns *Collision Audio* (read-only) |
| Shooting | Returns *Shooting Audio* (read-only) |
| EmptyShooting | Returns *Empty Shooting Audio* (read-only) |
| CockingTwist | Returns *Cocking Twist Audio* (read-only) |
| CockingPull | Returns *Cocking Pull Audio* (read-only) |
| CockingRelease | Returns *Cocking Release Audio* (read-only) |