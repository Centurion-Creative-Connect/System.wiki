EN | [[JA|ja:]]

## Description
*GunVariantData* holds and provides all relevant data for use in [[GunManager|en:class GunManager]] and [[ManagedGun|en:class ManagedGun]].

Which makes adding variants so much easier than cloning and pooling each gun variants.

## Inspector Properties
| Property: | Function: |
| --- | --- |
| Unique Id        | The unique id for this variant.<br>Values should not be (> 0 or == 255) because<br>- (-1) is USED to reset managed guns.<br>- (255) is RESERVED as fallback variant. |
| Weapon Name      | Human-readable Weapon Name.<br>Should be able to be used for printing user information (e.x. weapon name in kill logs) |
| Holster Size     | Minimum required holster size for this variant. |
| Available Firing Modes | Sets of available [[firing modes\|en:enum FireMode]] for this variant.<br>This should not contain duplicated [[FireMode\|en:enum FireMode]] type as it cannot go further than that duplicated element. |
| Max Rounds Per Second  | How many rounds can be shot in one second. |
| Model            | The Gun Model for this variant.<br>[[Gun Animation\|en:Gun Animation]] will be played on this object if the [Animator](https://docs.unity3d.com/ja/2019.4/ScriptReference/Animator.html) component was attached. |
| Projectile Data  | The Projectile data for this variant.<br>@seealso [[ProjectileDataProvider\|en:class ProjectileDataProvider]], [[GunBulletDataStore\|en:class GunBulletDataStore]] |
| Audio Data       | |
| Haptic Data      | |
| Camera Data      | |
| Behaviour        | |
| Is Double Handed | |
| Use Re Pickup Delay For Main Handle | |
| Use Re Pickup Delay For Sub Handle  | |
| Model Offset     | |
| Shooter Offset   | |
| Main Handle Offset | |
| Main Handle Pitch Offset | |
| Sub Handle Offset | |
| Collider Setting  | |
| Desktop Tooltip   | |
| Vr Tooltip        | |
## Properties
| Property: | Function: |
| --- | --- |
|  UniqueId | b |
| WeaponName ||
| HolsterSize ||
| AvailableFiringModes ||
| MaxRoundsPerSecond ||
| Model ||
| ProjectileData ||
| AudioData ||
| CameraData ||
| HapticData ||
| Behaviour ||
| IsDoubleHanded ||
| UseRePickupDelayForMainHandle ||
| UseRePickupDelayForSubHandle ||
| ModelPositionOffset ||
| ModelRotationOffset ||
| FiringPositionOffset ||
| FiringRotationOffset ||
| MainHandlePositionOffset ||
| MainHandleRotationOffset ||
| SubHandlePositionOffset ||
| SubHandleRotationOffset ||
| MainHandlePitchOffset ||
| HasColliderSetting ||
| ColliderCenter ||
| ColliderSize ||
| TooltipMessage ||