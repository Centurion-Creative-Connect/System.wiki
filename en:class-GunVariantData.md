EN | [[JA|ja:]]

## Description
**GunVariantData** holds and provides all relevant data for use in [[GunManager|en:class GunManager]] and [[ManagedGun|en:class ManagedGun]].

Which makes adding and summoning flexible amount of variants so much easier than cloning and pooling each single [[Gun|en:class Gun]] variants.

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
| Audio Data       | The Audio data for this variant.<br>@seealso [[GunAudioDataStore\|en:class GunAudioDataStore]] |
| Haptic Data      | The Haptic data for this variant.<br>@seealso [[GunHapticDataStore\|en:class GunHapticDataStore]] |
| Camera Data      | The Camera data for this variant.<br>@seealso [[GunCameraDataStore\|en:class GunCameraDataStore]] |
| Behaviour        | The [[Gun Behaviour\|en:Gun Behaviour]] for this variant. |
| Is Double Handed | Is this variant double-handed? |
| Use Re Pickup Delay For Main Handle | Make unable to pickup *MainHandle* after dropping it, for short period of time. |
| Use Re Pickup Delay For Sub Handle  | Make unable to pickup *SubHandle* after dropping it, for short period of time. |
| Model Offset     | *Model* offset transform. |
| Shooter Offset   | The transform where projectile come out from.<br>Z forward Y up. |
| Main Handle Offset | The transform where *MainHandle* should be at. |
| Main Handle Pitch Offset | (VR-ONLY) Adjust angle of *MainHandle* for more accurate holding angle. |
| Sub Handle Offset | The transform where *SubHandle* should be at. |
| Collider Setting  | The [Box Collider](https://docs.unity3d.com/ja/2019.4/ScriptReference/BoxCollider.html) setting for this variant. |
| Desktop Tooltip   | *MainHandle* tooltip for Desktop user. |
| Vr Tooltip        | *MainHandle* tooltip for VR user. |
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