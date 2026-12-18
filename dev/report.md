# EventForge extraction report - foundry

source: E:\dev\truegear-mods\dump\foundry\dump.cs
generated: 2026-12-18T19:36:11 by eventforge 0.1.0

types: 2739   methods: 13966   candidates: 1643   kept: 1266

## Categories

| category | events | best |
|---|---|---|
| ui | 500 | DesyncOverlay.onClick_forceDisconnect_exitToMainMenu (0.98) |
| impact | 388 | DecorationCollider.OnCollisionEnter (0.99) |
| progression | 129 | NarrativeQuestSystem.completeQuestFromLockstepEvent (0.83) |
| item | 109 | InfoMessageSystem.nativeItemPickupCharacterInfoMessage (0.85) |
| death | 58 | InertiaAnchor.onParentDestroyCallback (0.70) |
| signal | 44 | BuildEntityEvent.processEvent (0.50) |
| movement | 18 | RenderCharacter.updateFootstepSound (0.69) |
| damage | 9 | NativelyManagedCritterController.onHurt (0.83) |
| combat | 9 | RaycastQueueManager.registerSphereCast (0.71) |
| status | 2 | BuildableObjectTemplate._isSimStateSleep (0.46) |

## Player candidates

- none found (declare the player type by hand in events.json -> "player")

## Top 60 events overall

| score | id | category | signature |
|---|---|---|---|
| 0.99 | `DecorationCollider.OnCollisionEnter` | impact | `public void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.99 | `FracturedObject.applyExplosionForce` | impact | `public void applyExplosionForce(UnityEngine.Vector3 pos, float force, float radius)` |
| 0.99 | `ImmutableLadder.OnTriggerStay` | impact | `public void OnTriggerStay(UnityEngine.Collider other)` |
| 0.99 | `LadderDescentVolume.OnTriggerEnter` | impact | `public void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.99 | `LadderDescentVolume.OnTriggerStay` | impact | `public void OnTriggerStay(UnityEngine.Collider other)` |
| 0.98 | `DesyncOverlay.onClick_forceDisconnect_exitToMainMenu` | ui | `public void onClick_forceDisconnect_exitToMainMenu()` |
| 0.98 | `DynamiteGO.triggerExplosion` | impact | `public void triggerExplosion()` |
| 0.98 | `RecurringTradeOrderEntry.onClick_pause` | ui | `public void onClick_pause()` |
| 0.98 | `ResearchDetailsFrame.onClick_pauseResearch` | ui | `public void onClick_pauseResearch()` |
| 0.95 | `BouncePadGO.OnTriggerEnter` | impact | `public void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.95 | `LadderGO.OnTriggerStay` | impact | `public void OnTriggerStay(UnityEngine.Collider other)` |
| 0.95 | `MovingPlatformGO.OnTriggerStay` | impact | `public void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `ArchiveCenterDoor.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `ArchiveCenterDoor.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `ArchiveCenterPortal.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `DoorVicinityTrigger.OnTriggerStay` | impact | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `DynamiteGO.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `EnvironmentVolume.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `EnvironmentVolume.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `ExplodingProjectileExplosion2.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `ImmutableDoor.OnTriggerStay` | impact | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `InertiaAnchor.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `InertiaAnchor.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `RenderCharacterUpwardsMomentumStopper.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `TFHC_ForceShield_Shader_Sample.ForceShieldImpactDetection.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `TrainDoorVicinityTrigger.OnTriggerStay` | impact | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.93 | `SP_StrutManager.onClick_resumeAutoBuild` | ui | `public void onClick_resumeAutoBuild()` |
| 0.93 | `SpaceShipEntry.onClick_sell` | ui | `public void onClick_sell()` |
| 0.93 | `EscapeMenu.onClick_toMainMenu` | ui | `public void onClick_toMainMenu()` |
| 0.93 | `SettingsFrame.onClick_backToMainMenu` | ui | `public void onClick_backToMainMenu()` |
| 0.90 | `DecorationCollisionEvent.OnCollisionEnter` | impact | `public static void OnCollisionEnter(System.Collections.Generic.List<DecorationCollisionEvent> list, UnityEngine.Transform t)` |
| 0.88 | `ColorToolEntry.onClick_selectColor` | ui | `public void onClick_selectColor()` |
| 0.88 | `ConfigureAssemblyLineProducerActionEntry.onClick_selectEntry` | ui | `public void onClick_selectEntry()` |
| 0.88 | `ConfigureAssemblyLineProducerAlotEntry.onClick_selectEntry` | ui | `public void onClick_selectEntry()` |
| 0.88 | `MarketShipEntry.onClick_select` | ui | `public void onClick_select()` |
| 0.88 | `PlacementHelperGrid.OnAnalyzableObjectCollision` | impact | `public void OnAnalyzableObjectCollision(CharacterTabletUsabilityManager.IAnalyzable analyzableCollision, UnityEngine.Vector3 position, UnityEngine.Vector3 normal)` |
| 0.88 | `PlacementHelperGrid.OnBuildableObjectCollision` | impact | `public void OnBuildableObjectCollision(BuildableObjectGO buildableCollision, UnityEngine.Vector3 position, UnityEngine.Vector3 normal)` |
| 0.88 | `SP_BlastFurnace_ModeButton.onClick_modeSelect` | ui | `public void onClick_modeSelect()` |
| 0.88 | `SalesWarehouseConfigItemEntry.onClick_select` | ui | `public void onClick_select()` |
| 0.88 | `SessionSettingsCategoryEntry.onClick_showTab` | ui | `public void onClick_showTab()` |
| 0.88 | `SupplyRouteShipEntry.onClick_select` | ui | `public void onClick_select()` |
| 0.88 | `NewMarketOttFrame.onClick_ott_buy` | ui | `public void onClick_ott_buy()` |
| 0.88 | `NewMarketOttFrame.onClick_ott_sell` | ui | `public void onClick_ott_sell()` |
| 0.88 | `NewMarketRttFrame.onClick_rtt_buy` | ui | `public void onClick_rtt_buy()` |
| 0.88 | `NewMarketRttFrame.onClick_rtt_sell` | ui | `public void onClick_rtt_sell()` |
| 0.88 | `SkyPlatformSellShipConfirmationFrame.onClick_sell` | ui | `public void onClick_sell()` |
| 0.88 | `SkyPlatformSpaceShipFrame.onClick_buyShip` | ui | `public void onClick_buyShip()` |
| 0.85 | `InfoMessageSystem.nativeItemPickupCharacterInfoMessage` | item | `public static void nativeItemPickupCharacterInfoMessage(uint count, ulong itemTemplateId, ulong characterHash, uint totalCount)` |
| 0.85 | `InfoMessageSystem.showItemPickupCharacterInfoMessage` | item | `public static void showItemPickupCharacterInfoMessage(uint count, ItemTemplate itemTemplate, Character c, uint totalCount)` |
| 0.85 | `SPP_NppReactor.onClick_adjustControlRods` | ui | `public void onClick_adjustControlRods(int value)` |
| 0.83 | `CameraTool.onClick_selectCamera` | ui | `public void onClick_selectCamera(int idx)` |
| 0.83 | `ModListComparisonFrame.onClick_selectAll` | ui | `public void onClick_selectAll()` |
| 0.83 | `NarrativeQuestSystem.completeQuestFromLockstepEvent` | progression | `public void completeQuestFromLockstepEvent(ulong questId)` |
| 0.83 | `NativelyManagedCritterController.onHurt` | damage | `public void onHurt()` |
| 0.83 | `SPP_BlastFurnace_Main.onClick_closeModeSelectFrame` | ui | `public void onClick_closeModeSelectFrame()` |
| 0.83 | `SPP_BlastFurnace_Main.onClick_showModeSelectFrame` | ui | `public void onClick_showModeSelectFrame()` |
| 0.83 | `TrainTopGO.onTrainVehicleCollision` | impact | `public void onTrainVehicleCollision(float relativeSpeedInMetersPerSecond)` |
| 0.83 | `TrainVehicleGO.onTrainVehicleCollision` | impact | `public void onTrainVehicleCollision(float relativeSpeedInMetersPerSecond)` |
| 0.80 | `RenderCharacter.forceUpdateLastNonCollisionPos` | impact | `public void forceUpdateLastNonCollisionPos()` |
| 0.80 | `RenderCharacter.upperCollisionCB` | impact | `public void upperCollisionCB()` |

## combat (9)

| score | id | signature |
|---|---|---|
| 0.71 | `RaycastQueueManager.registerSphereCast` | `public static void registerSphereCast(RaycastQueueManager.RaycastCallbackHandler callback, UnityEngine.Transform t, float radius, UnityEngine.Vector3 direction, float maxDistance, UnityEngine.LayerMask layerMask, UnityEngine.Transform ignore_transform)` |
| 0.70 | `IconSceneManager.shoot` | `public void shoot(string iconName, string outputFolder)` |
| 0.66 | `SkyPlatformViz.OrbitalWeaponFired` | `public void OrbitalWeaponFired(Character character, UnityEngine.Vector3 position, bool firing)` |
| 0.62 | `projectileActorExplosion2.Fire` | `public void Fire()` |
| 0.60 | `CharacterManager.reloadMaxAmountCraftableFromNative` | `public static void reloadMaxAmountCraftableFromNative(ulong characterNameHash)` |
| 0.60 | `ImageCamera.shootImageJPG` | `public static byte[] shootImageJPG(UnityEngine.Vector3 cameraPos, UnityEngine.Quaternion cameraRot, bool isOrthographic, float orthographicSize)` |
| 0.60 | `ImageCamera.shootOrthographicImageSprite` | `public static UnityEngine.Sprite shootOrthographicImageSprite(UnityEngine.Vector2 fovCenter, int cameraPosY, UnityEngine.Vector2Int blockSizeImage, out UnityEngine.Texture2D out_tex2d)` |
| 0.60 | `ImageCamera.shootPerspectiveImageSprite` | `public static UnityEngine.Sprite shootPerspectiveImageSprite(UnityEngine.Vector3 fovCenter, UnityEngine.Vector2Int blockSizeImage, out UnityEngine.Texture2D out_tex2d)` |
| 0.54 | `StatusOverlaySystem.RayCast` | `public bool RayCast(UnityEngine.Vector3 pos, UnityEngine.Vector3 dir, float distance, out ulong outHitEntity, out float outDistance)` |

## damage (9)

| score | id | signature |
|---|---|---|
| 0.83 | `NativelyManagedCritterController.onHurt` | `public void onHurt()` |
| 0.61 | `DroneMinerGO.notifyAboutDroneTakeOff` | `public void notifyAboutDroneTakeOff(int droneIdx)` |
| 0.61 | `WalkwayGO.populateCSMForRailingHit` | `public void populateCSMForRailingHit(UnityEngine.Vector3 hitColliderNormal, ref UnityEngine.Vector3Int out_targetCube, ref BuildingManager.BuildOrientation out_buildOrientationY, int objectToAlignItemMode)` |
| 0.60 | `LaserBeam.orientLaserTowardsHitPoint` | `private void orientLaserTowardsHitPoint(UnityEngine.GameObject go, UnityEngine.Vector3 destination)` |
| 0.55 | `GalaxyRenderer_3D_Sector.TakeControlOfSector` | `private void TakeControlOfSector()` |
| 0.51 | `ExtensionMethods.findNearestHit(RaycastHit[],int)` | `public static int findNearestHit(UnityEngine.RaycastHit[] hitInfos, int count)` |
| 0.51 | `ExtensionMethods.findNearestHit(RaycastResult>)` | `public static int findNearestHit(System.Collections.Generic.List<UnityEngine.EventSystems.RaycastResult> hitInfos)` |
| 0.51 | `ExtensionMethods.findNearestRaycastHit` | `public static int findNearestRaycastHit(UnityEngine.RaycastHit[] hitInfos, int count)` |
| 0.51 | `RaycastHelperSystem.SortedRaycastHit` | `public static UnityEngine.RaycastHit SortedRaycastHit(UnityEngine.RaycastHit[] buffer, int results_count, UnityEngine.Transform origin)` |

## death (58)

| score | id | signature |
|---|---|---|
| 0.70 | `InertiaAnchor.onParentDestroyCallback` | `public void onParentDestroyCallback()` |
| 0.62 | `BlockScratchRenderer.destroyBlockScratchRenderer` | `public void destroyBlockScratchRenderer()` |
| 0.62 | `DebrisWithExplosionForce.destroy` | `public void destroy()` |
| 0.62 | `DecorationCollider.DestroyNearCamera` | `public void DestroyNearCamera()` |
| 0.62 | `DecorationCollider.DestroyNearMiningTarget` | `public void DestroyNearMiningTarget()` |
| 0.62 | `DynamiteGO.destroy` | `public void destroy()` |
| 0.62 | `ElevatorStationEntry.destroyEntry` | `public void destroyEntry()` |
| 0.62 | `HUDMarker.destroyWaypointMarker` | `public void destroyWaypointMarker()` |
| 0.62 | `LoadingIcon.destroy` | `public void destroy()` |
| 0.62 | `LoadingScreen.destroy` | `public void destroy()` |
| 0.62 | `PCT_GhostCamBase.customOnDestroy` | `public virtual void customOnDestroy()` |
| 0.62 | `ResearchDependencyEntry.destroy` | `public void destroy()` |
| 0.62 | `ResearchProgressEntry.destroy` | `public void destroy()` |
| 0.62 | `ResearchRecipeUnlockEntry.destroy` | `public void destroy()` |
| 0.62 | `SP_GeologicalScannerHeightEntry.destroy` | `public void destroy()` |
| 0.62 | `SP_GeologicalScannerLegendEntry.destroy` | `public void destroy()` |
| 0.62 | `SP_GeologicalScannerWidthEntry.destroy` | `public void destroy()` |
| 0.62 | `SessionSettingsEntry.destroy` | `public void destroy()` |
| 0.62 | `SkinColorVariationEntry.destroy` | `public void destroy()` |
| 0.62 | `TooltipCraftingRecipeEntry.destroy` | `public void destroy()` |
| 0.62 | `TooltipImageTextEntry.destroy` | `public void destroy()` |
| 0.62 | `WorldDecorScratchRenderer.Destroy` | `public void Destroy()` |
| 0.60 | `C3.StartExternalProcess.KillProcess` | `public static int KillProcess(uint pid)` |
| 0.59 | `C3.Prototype.TriggerDestroyEvent` | `internal void TriggerDestroyEvent(ulong entityId)` |
| 0.57 | `AudioManager.destroyTTSClip` | `public static void destroyTTSClip()` |
| 0.57 | `BuildableObjectTemplate.DestroyComputeRenderingPrototypes` | `public void DestroyComputeRenderingPrototypes(ComputeRendering.RenderingSystem renderingSystem, ComputeRendering.RenderContext renderContext)` |
| 0.57 | `C3.ETManager.Destroy` | `public void Destroy(ulong entityId)` |
| 0.57 | `CanvasBaker.DestroyBaker` | `public static void DestroyBaker(CanvasBaker baker)` |
| 0.57 | `DynamiteEntity.destroy` | `public void destroy()` |
| 0.57 | `FactoryStamper.destroyStampedEntities` | `public void destroyStampedEntities()` |
| 0.57 | `OcclusionCullingSystem.DestroyOcclusionQuery` | `public void DestroyOcclusionQuery(int queryHandle)` |
| 0.57 | `PCT_GhostCamCircle.customOnDestroy` | `public override void customOnDestroy()` |
| 0.57 | `PCT_GhostCamPOI.customOnDestroy` | `public override void customOnDestroy()` |
| 0.57 | `ResearchEntry.destroy` | `public void destroy()` |
| 0.57 | `TrainTopGO.destroy` | `public void destroy()` |
| 0.57 | `TrainTrackTemplate.DestroyComputeRenderingPrototypes` | `public void DestroyComputeRenderingPrototypes(ComputeRendering.RenderingSystem renderingSystem, ComputeRendering.RenderContext renderContext)` |
| 0.57 | `TrainTracksGO.destroy` | `public void destroy()` |
| 0.57 | `TrainVehicleGO.destroy` | `public void destroy()` |
| 0.57 | `UIModelPreview.DestroyChildObjectsByLayer` | `public static void DestroyChildObjectsByLayer(UnityEngine.Transform t, int layer)` |
| 0.57 | `UIModelPreview.DestroyChildObjectsByTag` | `public static void DestroyChildObjectsByTag(UnityEngine.Transform t, string tagName)` |
| 0.57 | `VisualSM.DestroyRenderingPrototypes` | `public void DestroyRenderingPrototypes()` |
| 0.56 | `MapMarker.destroy` | `private void destroy()` |
| 0.56 | `ShatterCube.DestroyCube` | `private void DestroyCube()` |
| 0.52 | `BuildingManager.Destroy` | `public static void Destroy()` |
| 0.52 | `CharacterManager.destroy` | `public static void destroy()` |
| 0.52 | `ChunkManager.destroy` | `public static void destroy()` |
| 0.52 | `ExplorationSystem.destroy` | `public static void destroy()` |
| 0.52 | `MapFrame.markerSelfDestroyCallback` | `public static void markerSelfDestroyCallback(MapMarker marker)` |
| 0.52 | `NarrativeSystem.Destroy` | `public static void Destroy()` |
| 0.52 | `SkyPlatformManager.destroy` | `public static void destroy()` |
| 0.51 | `BuildableEntityTrackingSystem.DestroyEntities` | `private void DestroyEntities(ulong chunkId, ulong templateId, System.Collections.Generic.List<ulong> entitiesToDestroy)` |
| 0.51 | `C3.Prototype.DestroyComponents` | `internal void DestroyComponents(ulong entityId)` |
| 0.51 | `FreightElevatorGO.destroyHelperIndicator` | `private void destroyHelperIndicator()` |
| 0.51 | `InventoryTrashButton._Destroy` | `private void _Destroy()` |
| 0.51 | `VisualSMProcessor.DestroyTransformsThatStartWith` | `private void DestroyTransformsThatStartWith(UnityEngine.Transform rootObject, UnityEngine.Transform transform, string prefix, System.Collections.Generic.List<UnityEngine.MeshRenderer> meshRenderersThatSupportInstancing)` |
| 0.46 | `GPUParticleSystemGroup.SafeDestroy` | `private static void SafeDestroy(UnityEngine.Object obj)` |
| 0.46 | `LongChunkSystem.native_longChunkDestroyEntity` | `private static void native_longChunkDestroyEntity(ulong longChunkId, ulong entityId)` |
| 0.46 | `OcclusionCullingSystem.SafeDestroy` | `private static void SafeDestroy(UnityEngine.Object obj)` |

## impact (388)

| score | id | signature |
|---|---|---|
| 0.99 | `DecorationCollider.OnCollisionEnter` | `public void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.99 | `FracturedObject.applyExplosionForce` | `public void applyExplosionForce(UnityEngine.Vector3 pos, float force, float radius)` |
| 0.99 | `ImmutableLadder.OnTriggerStay` | `public void OnTriggerStay(UnityEngine.Collider other)` |
| 0.99 | `LadderDescentVolume.OnTriggerEnter` | `public void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.99 | `LadderDescentVolume.OnTriggerStay` | `public void OnTriggerStay(UnityEngine.Collider other)` |
| 0.98 | `DynamiteGO.triggerExplosion` | `public void triggerExplosion()` |
| 0.95 | `BouncePadGO.OnTriggerEnter` | `public void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.95 | `LadderGO.OnTriggerStay` | `public void OnTriggerStay(UnityEngine.Collider other)` |
| 0.95 | `MovingPlatformGO.OnTriggerStay` | `public void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `ArchiveCenterDoor.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `ArchiveCenterDoor.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `ArchiveCenterPortal.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `DoorVicinityTrigger.OnTriggerStay` | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `DynamiteGO.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `EnvironmentVolume.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `EnvironmentVolume.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `ExplodingProjectileExplosion2.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `ImmutableDoor.OnTriggerStay` | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `InertiaAnchor.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `InertiaAnchor.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `RenderCharacterUpwardsMomentumStopper.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `TFHC_ForceShield_Shader_Sample.ForceShieldImpactDetection.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `TrainDoorVicinityTrigger.OnTriggerStay` | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.90 | `DecorationCollisionEvent.OnCollisionEnter` | `public static void OnCollisionEnter(System.Collections.Generic.List<DecorationCollisionEvent> list, UnityEngine.Transform t)` |
| 0.88 | `PlacementHelperGrid.OnAnalyzableObjectCollision` | `public void OnAnalyzableObjectCollision(CharacterTabletUsabilityManager.IAnalyzable analyzableCollision, UnityEngine.Vector3 position, UnityEngine.Vector3 normal)` |
| 0.88 | `PlacementHelperGrid.OnBuildableObjectCollision` | `public void OnBuildableObjectCollision(BuildableObjectGO buildableCollision, UnityEngine.Vector3 position, UnityEngine.Vector3 normal)` |
| 0.83 | `TrainTopGO.onTrainVehicleCollision` | `public void onTrainVehicleCollision(float relativeSpeedInMetersPerSecond)` |
| 0.83 | `TrainVehicleGO.onTrainVehicleCollision` | `public void onTrainVehicleCollision(float relativeSpeedInMetersPerSecond)` |
| 0.80 | `RenderCharacter.forceUpdateLastNonCollisionPos` | `public void forceUpdateLastNonCollisionPos()` |
| 0.80 | `RenderCharacter.upperCollisionCB` | `public void upperCollisionCB()` |
| 0.78 | `DecorationSystem.OnCollisionDestroy` | `public bool OnCollisionDestroy(UnityEngine.Transform transform)` |
| 0.75 | `SPP_BlastFurnace_Main.onClick_toggleBlastFurnace` | `public void onClick_toggleBlastFurnace()` |
| 0.74 | `CrashDumpGenerator.GenerateCrashDump` | `private void GenerateCrashDump(bool isFullDump)` |
| 0.74 | `ExplodingProjectileExplosion2.CheckCollision` | `private void CheckCollision(UnityEngine.Vector3 prevPos)` |
| 0.74 | `ExplodingProjectileExplosion2.Explode` | `private void Explode()` |
| 0.74 | `PlacementHelperCollision.updateCollisionAnimation` | `private void updateCollisionAnimation()` |
| 0.74 | `RenderCharacter.autoFixCollision` | `private void autoFixCollision()` |
| 0.69 | `DynamiteTriggerExplosionEvent.processBlockForDynamiteExplosion` | `private void processBlockForDynamiteExplosion(UnityEngine.Vector3Int worldPos, DynamiteEntity dynamiteEntity, ref int shatterCubeSpawnCounter, System.Collections.Generic.HashSet<ulong> hs_chunksWithinExplosionRadius)` |
| 0.69 | `GameRoot.triggerGameExit` | `public static void triggerGameExit(GameExitDestination destination)` |
| 0.68 | `ModListEntry.triggerMoveStartEvent` | `public void triggerMoveStartEvent()` |
| 0.68 | `ModListEntry.triggerMovedEvent` | `public void triggerMovedEvent()` |
| 0.68 | `RenderCharacter.triggerDynamiteThrow` | `public void triggerDynamiteThrow()` |
| 0.68 | `RenderCharacter.triggerExplosiveDetonator` | `public void triggerExplosiveDetonator()` |
| 0.68 | `RenderChunk.triggerInit` | `public void triggerInit(ulong chunkId, bool isGameLoad)` |
| 0.68 | `RenderChunk.triggerUnload` | `public void triggerUnload()` |
| 0.68 | `ScreenPanelProfile_Native.triggerCloseStrutManagerPanel` | `public void triggerCloseStrutManagerPanel()` |
| 0.68 | `TrainScheduleEntry_Stop.triggerMovedEvent` | `public void triggerMovedEvent()` |
| 0.67 | `RollingStatsTracker.pushValue` | `public void pushValue(long value)` |
| 0.65 | `ElevatorEditFrame.checkIfStationHeightDoesNotCollideWithOtherStations` | `public static bool checkIfStationHeightDoesNotCollideWithOtherStations(ulong compareId, int newHeight)` |
| 0.64 | `ItemTemplate._isDynamiteAABBExplosion` | `private bool _isDynamiteAABBExplosion()` |
| 0.64 | `ItemTemplate._isDynamiteRadialExplosion` | `private bool _isDynamiteRadialExplosion()` |
| 0.64 | `RenderCharacter.autoFixCollision_validateVoxelsEmpty` | `private static bool autoFixCollision_validateVoxelsEmpty(UnityEngine.Vector3 centeredPosition, UnityEngine.Vector3 offset)` |
| 0.64 | `AvailableQuestEntry.OnPointerEnter` | `public void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `AvailableQuestEntry.OnPointerExit` | `public void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `CharacterLogisticsSelectionSlot.OnPointerEnter` | `public void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `CharacterLogisticsSelectionSlot.OnPointerExit` | `public void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `CompanyLogoEntry.OnPointerEnter` | `public void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `CompanyLogoEntry.OnPointerExit` | `public void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `ConfigureAssemblyLinePainterColorEntry.OnPointerEnter` | `public void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `ConfigureAssemblyLinePainterColorEntry.OnPointerExit` | `public void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)` |
| ... | 328 more | |

## item (109)

| score | id | signature |
|---|---|---|
| 0.85 | `InfoMessageSystem.nativeItemPickupCharacterInfoMessage` | `public static void nativeItemPickupCharacterInfoMessage(uint count, ulong itemTemplateId, ulong characterHash, uint totalCount)` |
| 0.85 | `InfoMessageSystem.showItemPickupCharacterInfoMessage` | `public static void showItemPickupCharacterInfoMessage(uint count, ItemTemplate itemTemplate, Character c, uint totalCount)` |
| 0.80 | `DroneTransportLoadConditionFrame.onValueChange_conditionInventoryFillRate` | `public void onValueChange_conditionInventoryFillRate(bool value)` |
| 0.80 | `DroneTransportLoadConditionFrame.onValueChange_inventoryFillRate(float)` | `public void onValueChange_inventoryFillRate(float value)` |
| 0.80 | `DroneTransportLoadConditionFrame.onValueChange_inventoryFillRate(string)` | `public void onValueChange_inventoryFillRate(string value)` |
| 0.74 | `LoaderShaderTester.startPickupAnimation` | `private void startPickupAnimation()` |
| 0.73 | `ProducerSlot.OnDrop` | `public void OnDrop(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.72 | `MarketItemSlot.updateItemCount` | `public void updateItemCount(long amount)` |
| 0.72 | `ResearchProgressEntry.initItemTemplate` | `public void initItemTemplate(ItemTemplate itemTemplate, int amount)` |
| 0.70 | `CharacterJetpack.consumeFuelEventCallback` | `public void consumeFuelEventCallback()` |
| 0.70 | `DragManager.dropItemPointerUp` | `public static void dropItemPointerUp()` |
| 0.70 | `HandheldGameObject._manualEquip` | `public void _manualEquip()` |
| 0.70 | `HandheldGameObject.equipCallback` | `public virtual void equipCallback()` |
| 0.69 | `HotkeyBarSlot._Pickup` | `private void _Pickup()` |
| 0.68 | `CharacterFrame.onParentInventoryManagerHideFrame` | `public void onParentInventoryManagerHideFrame()` |
| 0.68 | `HotkeyBarSlot.OnDrop` | `public void OnDrop(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.68 | `InventoryDropButton.OnDrop` | `public void OnDrop(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.68 | `InventorySlot.OnDrop` | `public void OnDrop(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.68 | `InventoryTrashButton.OnDrop` | `public void OnDrop(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.68 | `SkyPlatformUpgradeFrame.onNewUpgradeComplete` | `public void onNewUpgradeComplete()` |
| 0.67 | `InteractableObjectManager.initDroppedItemGO` | `public void initDroppedItemGO(ulong relatedEntityId, ItemTemplate itemTemplate, int amount, ulong relatedChunkId)` |
| 0.67 | `HotkeyBar.PlayEquipSound` | `private static void PlayEquipSound()` |
| 0.67 | `HotkeyBar.PlayUnEquipSound` | `private static void PlayUnEquipSound()` |
| 0.65 | `BlueprintToolHH.equipCallback` | `public override void equipCallback()` |
| 0.65 | `ColorToolHH.equipCallback` | `public override void equipCallback()` |
| 0.65 | `HandheldGameObject.equip` | `public HandheldGameObject equip(Character relatedCharacter, ItemTemplate itemTemplate, UnityEngine.Transform parent, bool isStaticInit)` |
| 0.65 | `IconShortcutHelper.ToggleInventoryFrame` | `public void ToggleInventoryFrame()` |
| 0.65 | `OrbitalUplinkHH.equipCallback` | `public override void equipCallback()` |
| 0.64 | `InventoryFrame._createItemBufferQuickMoveItemEventsForAllSlots` | `private void _createItemBufferQuickMoveItemEventsForAllSlots(Character character, ulong parentEntityId, ulong inventoryId, InventorySlot slot)` |
| 0.64 | `InventorySlot._DropItem` | `private void _DropItem()` |
| 0.63 | `EntitlementManager.onParadoxInventoryLoadComplete` | `public static void onParadoxInventoryLoadComplete()` |
| 0.63 | `SkyPlatformRoot.onSkyPlatformUpgradeQueueModification` | `public static void onSkyPlatformUpgradeQueueModification()` |
| 0.62 | `ExplorationSystem.isSpecificRequiredItemAvailable` | `public bool isSpecificRequiredItemAvailable(ItemTemplate itemTemplate, uint amount, Character character)` |
| 0.61 | `DroneTransportLoadConditionFrame.validInventoryFillRate` | `private bool validInventoryFillRate(int value)` |
| 0.60 | `BuildableObjectGO.processItemFilterRefreshUpdate` | `public virtual void processItemFilterRefreshUpdate(uint filterIdx, ulong itemTemplateId, bool isFixed)` |
| 0.60 | `InfoMessage.initDroppedItemInfo` | `public void initDroppedItemInfo(InfoMessage.eMessageImportance setImportance)` |
| 0.60 | `DragManager.inventorySlotClicked` | `public static void inventorySlotClicked(InventorySlot clickedSlot, bool isDropEvent)` |
| 0.60 | `GameRoot.tryConsumeEscapeForGameMechanics` | `public static bool tryConsumeEscapeForGameMechanics()` |
| 0.60 | `InventoryFrame.viewInventoryAndCraftingModule` | `public static void viewInventoryAndCraftingModule()` |
| 0.60 | `NotificationManager_ResearchComplete.queueSkyPlatformUpgradeCompleteNotification` | `public static void queueSkyPlatformUpgradeCompleteNotification(SkyPlatformUpgradeTemplate sput, int amountCompletedUpgrades, float notificationTimer, float delayTimer)` |
| 0.59 | `C3.ModKit.Yaml.YamlTokenReader.ConsumeSpaces` | `private void ConsumeSpaces()` |
| 0.59 | `ConveyorDragMode.validateInventoryCount` | `private void validateInventoryCount(System.Collections.Generic.List<ConveyorDragMode.VoxelEntry> list_current, System.Collections.Generic.List<ConveyorDragMode.VoxelEntry> list_previous, out int out_missingItems_straight, out int out_missingItems_slope, out int requiredItems_straight, out int requiredItems_slope)` |
| 0.59 | `GameRoot.keyHandler_inventory` | `private void keyHandler_inventory()` |
| 0.59 | `HandheldGameObject.EquipCoroutine` | `private System.Collections.IEnumerator EquipCoroutine()` |
| 0.59 | `PipeDragMode.validateInventoryCount` | `private void validateInventoryCount(System.Collections.Generic.List<PipeDragMode.VoxelEntry> list_current, System.Collections.Generic.List<PipeDragMode.VoxelEntry> list_previous, out int out_missingItems, out int requiredItems)` |
| 0.59 | `SPP_ResearchEntity.refreshItemSlotVisibilityBasedOnScienceItemUnlock` | `private void refreshItemSlotVisibilityBasedOnScienceItemUnlock()` |
| 0.57 | `CharacterManager.validateItemRequirementTask` | `public static bool validateItemRequirementTask(ItemTemplate itemTemplate, int amount, ref int amountProgress)` |
| 0.55 | `Character.toggleItemMode` | `public void toggleItemMode(ulong itemTemplateId, int mode)` |
| 0.55 | `CharacterLogisticsSlotFrame.refreshSelectedItem` | `public void refreshSelectedItem()` |
| 0.55 | `DragManager.dumpItemPointerUp` | `public static void dumpItemPointerUp(bool crtlModifier)` |
| 0.55 | `HotkeyBarSlot.refreshItemCount` | `public void refreshItemCount(ulong inventoryPtr)` |
| 0.55 | `InventoryFrame.viewItemBufferModule` | `public static void viewItemBufferModule(ulong entityId)` |
| 0.55 | `LoaderGO.processItemFilterRefreshUpdate` | `public override void processItemFilterRefreshUpdate(uint filterIdx, ulong itemTemplateId, bool isFixed)` |
| 0.55 | `ShippingPadAllowedShipEntry.initForItemType` | `public void initForItemType(bool isAllowed, ItemTemplate cargoIT, bool shipCanBeUsed)` |
| 0.55 | `TooltipFrame.displayItem` | `public static void displayItem(ItemTemplate itemTemplate, int itemCount)` |
| 0.55 | `TooltipFrame.displayLockedItem` | `public static void displayLockedItem(ItemTemplate itemTemplate, InventoryFrame.UISlotType type, BuildableObjectTemplate.ItemBufferUIRow.ItemBufferUISlot.ItemBufferUIFlavorType flavorType)` |
| 0.55 | `TradeViewSlot.updateItemCount` | `public void updateItemCount(ulong storedItems, ulong capacity)` |
| 0.55 | `CharacterManager.increasePlayerInventorySizeByResearch` | `public static void increasePlayerInventorySizeByResearch(int additionalSlots)` |
| 0.55 | `SkyPlatformManager.nativeOnSkyPlatformUpgradeCompleteCallback` | `public static void nativeOnSkyPlatformUpgradeCompleteCallback(ulong sputId, int amountCompletedUpgrades)` |
| 0.54 | `BuildableEntityTrackingSystem.UpgradeEntities` | `private void UpgradeEntities(ulong chunkId, ulong oldTemplateId, ulong newTemplateId, System.Collections.Generic.List<ulong> entitiesToUpgrade)` |
| ... | 49 more | |

## movement (18)

| score | id | signature |
|---|---|---|
| 0.69 | `RenderCharacter.updateFootstepSound` | `private void updateFootstepSound(float speedToUse)` |
| 0.67 | `RenderCharacter.onSwimStateChanged` | `private void onSwimStateChanged(bool to)` |
| 0.65 | `ExplorationSystem.checkIfDoubleJumpIsEnabled` | `public bool checkIfDoubleJumpIsEnabled()` |
| 0.65 | `MapFrame.TeleportToPointCallback` | `public void TeleportToPointCallback(object data)` |
| 0.64 | `GameRoot.keyHandler_toggleSprint` | `private void keyHandler_toggleSprint()` |
| 0.64 | `GenericConstructionDroneGO.Teleport` | `protected void Teleport(UnityEngine.Vector3 to)` |
| 0.64 | `MiningDroneGO.teleportToInitialPositionOfInstruction` | `private void teleportToInitialPositionOfInstruction(DronePathInstruction dpi, int currentOperation)` |
| 0.62 | `LoadingScreen.advanceStep` | `public void advanceStep(string state, string unlocalizedState)` |
| 0.60 | `NativelyManagedCritterController.ShouldCrouch` | `public bool ShouldCrouch()` |
| 0.59 | `GameRoot.keyHandler_toggleAutoClimb` | `private void keyHandler_toggleAutoClimb()` |
| 0.59 | `YogsToolsSystem.DrawTeleportControls` | `private void DrawTeleportControls(C3.EditorGUI gui)` |
| 0.59 | `YogsToolsSystem.DrawTeleportToEntity` | `private void DrawTeleportToEntity(C3.EditorGUI gui)` |
| 0.54 | `MapFrame.WaitForChunkAndTeleport` | `private System.Collections.IEnumerator WaitForChunkAndTeleport(UnityEngine.Vector3Int world_position_int, Character clientCharacter)` |
| 0.52 | `TrainTrackTemplate.trackPathStep` | `public bool trackPathStep(char patternElement, ref TrainTrackTemplate.TrainTrackPathData data, uint repeatsAvailable, TrackPath<T0,T1>.TrackPathAdvanceDelegate<T0,T1><TrainTrackTemplate, TrainTrackTemplate.TrainTrackPathData> advance, bool isLastSegment)` |
| 0.52 | `TrainTrackTemplate.trackSlopeStep` | `public bool trackSlopeStep(ref TrainTrackTemplate.TrainTrackPathData data, uint repeatsAvailable, bool endOnSlope, TrackPath<T0,T1>.TrackPathAdvanceDelegate<T0,T1><TrainTrackTemplate, TrainTrackTemplate.TrainTrackPathData> advance)` |
| 0.51 | `GameRoot.CatchUpLockStepSimulation` | `private System.Collections.IEnumerator CatchUpLockStepSimulation()` |
| 0.51 | `ShippingPadConfigFrame.refreshStep3ForTabVisibility` | `private void refreshStep3ForTabVisibility()` |
| 0.51 | `TrainTrackTemplate.buildTrackPathStepData` | `private void buildTrackPathStepData(char patternElement, uint orientationY, bool isConnectedFront, TrainTrackTemplate stepTrackTemplate)` |

## progression (129)

| score | id | signature |
|---|---|---|
| 0.83 | `NarrativeQuestSystem.completeQuestFromLockstepEvent` | `public void completeQuestFromLockstepEvent(ulong questId)` |
| 0.78 | `EscapeMenu.onClick_respawn` | `public void onClick_respawn()` |
| 0.78 | `RespawnConfirmationFrame.onClick_respawn` | `public void onClick_respawn()` |
| 0.75 | `NotificationManager_ResearchComplete.queueExplorationUnlockCompleteNotification` | `public static void queueExplorationUnlockCompleteNotification(ExplorationUnlockTemplate eut)` |
| 0.75 | `AchievementSystem.progressQuestAchievement` | `public static void progressQuestAchievement(ulong questId)` |
| 0.70 | `NarrativeQuestSystem.isAnyAcceptedQuestComplete` | `public bool isAnyAcceptedQuestComplete()` |
| 0.70 | `NarrativeQuestSystem.isQuestComplete` | `public bool isQuestComplete(QuestTemplate qt)` |
| 0.69 | `Follower.RespawnIfNecessary` | `private void RespawnIfNecessary(UnityEngine.Vector3 target_position)` |
| 0.69 | `AchievementSystem.unlockAchievement` | `private static void unlockAchievement(AchievementDatabaseTemplate.GameAchievement achievement)` |
| 0.68 | `ArchiveVisitingSystem.OnCharacterEnteredPortal` | `public void OnCharacterEnteredPortal(RenderCharacter renderCharacter)` |
| 0.68 | `C3.ETManager.TriggerDeserializeSpawnEvents` | `public void TriggerDeserializeSpawnEvents(C3.ETManager.SaveData saveData)` |
| 0.68 | `ExplorationSystem.onEUTUnlock` | `public void onEUTUnlock(ExplorationUnlockTemplate eut, bool isSavegameCompatibilityUnlock)` |
| 0.68 | `ExplorationSystem.triggerUnlockEUTFromEvent` | `public void triggerUnlockEUTFromEvent(ExplorationUnlockTemplate eut, Character character)` |
| 0.68 | `GalaxyRenderer_3D_Planet.OnUnlock` | `public void OnUnlock()` |
| 0.68 | `GalaxyRenderer_3D_Sector.OnUnlock` | `public void OnUnlock()` |
| 0.68 | `GameRoot.triggerInfoDbUnlock` | `public static void triggerInfoDbUnlock(InfoDatabaseTemplate pageTemplate, Character relatedCharacter)` |
| 0.68 | `InventoryFrame.onPersonalLogisticsUnlock` | `public static void onPersonalLogisticsUnlock()` |
| 0.68 | `NarrativeQuestSystem.onNarrativeTriggerUnlockCallback` | `public void onNarrativeTriggerUnlockCallback()` |
| 0.68 | `NarrativeQuestSystem.onResearchCompleteCallback` | `public void onResearchCompleteCallback()` |
| 0.68 | `ResearchTreeEntry.NotifyComplete` | `public override void NotifyComplete()` |
| 0.68 | `SkyPlatformUpgradeFrame.onNewResearchComplete` | `public void onNewResearchComplete()` |
| 0.68 | `TaskElement.onTaskComplete` | `public virtual void onTaskComplete()` |
| 0.68 | `TaskElement_BuildingRequirement.onTaskComplete` | `public override void onTaskComplete()` |
| 0.68 | `TaskElement_NarrativeRequirement.onTaskComplete` | `public override void onTaskComplete()` |
| 0.68 | `TaskElement_StatsRequirement.onTaskComplete` | `public override void onTaskComplete()` |
| 0.66 | `UIFocusReceiver.LoseFocus` | `public virtual void LoseFocus()` |
| 0.65 | `CreativeModeCategoryContainer.refreshSpawnButtons` | `public void refreshSpawnButtons(string searchFilter)` |
| 0.65 | `ShatterCube.Spawn` | `public void Spawn(UnityEngine.Vector3 position, TerrainBlockType terrainBlockType, float despawn_time)` |
| 0.65 | `SteamDedicatedDistributionPlatform.ReportAchievement` | `public void ReportAchievement(string achievement)` |
| 0.65 | `SteamDistributionPlatform.ReportAchievement` | `public void ReportAchievement(string achievement)` |
| 0.63 | `CharacterManager.onPersonalMiningDroneCountUnlock` | `public static void onPersonalMiningDroneCountUnlock(int additionalMiningDrones)` |
| 0.63 | `CharacterManager.onPersonalMiningDroneSpeedUnlock` | `public static void onPersonalMiningDroneSpeedUnlock(long speedIncr_fpm)` |
| 0.63 | `ResearchSystem.onGalacticMarketItemVisibilityUnlock` | `public static void onGalacticMarketItemVisibilityUnlock(ulong itemTemplateId)` |
| 0.63 | `ResearchSystem.onShippingPadItemVisibilityUnlock` | `public static void onShippingPadItemVisibilityUnlock(ulong itemTemplateId)` |
| 0.63 | `ResearchSystem.onSkyPlatformItemVisibilityUnlock` | `public static void onSkyPlatformItemVisibilityUnlock(ulong itemTemplateId)` |
| 0.63 | `ScannerFrame.onNewScanningGroupUnlock` | `public static void onNewScanningGroupUnlock()` |
| 0.63 | `SkyPlatformRoot.onResearchComplete` | `public static void onResearchComplete()` |
| 0.62 | `ModelPreviewCameraRig.ModifyZoomLevel` | `public void ModifyZoomLevel(float addZoom)` |
| 0.62 | `C3.Prototype.TriggerSpawnCmpEvt` | `internal void TriggerSpawnCmpEvt(ulong entityId, bool isLoadedFromSave)` |
| 0.61 | `ScreenPanelFrame.LoseFocus` | `public override void LoseFocus()` |
| 0.60 | `AchievementSystem.checkAchievementStateOnLoad` | `public static void checkAchievementStateOnLoad()` |
| 0.60 | `AchievementSystem.progressFixedAchievement` | `public static void progressFixedAchievement(ulong fixedAchievementId)` |
| 0.60 | `AchievementSystem.progressMultiResearchAchievement` | `public static void progressMultiResearchAchievement(ulong researchId, long amountCompleted)` |
| 0.60 | `Beryl.BerylGameClient.sendJoinComplete` | `public void sendJoinComplete()` |
| 0.60 | `DynamiteEntity.spawnDynamiteGO` | `public void spawnDynamiteGO()` |
| 0.60 | `EnvironmentEffectSpawner.generateEffectSpawnList` | `public void generateEffectSpawnList(ulong chunkId, System.ReadOnlySpan<byte> terrain, EnvironmentEffectSpawningSystem.EffectSpawnList spawnList, System.ReadOnlySpan<AABB3D> occupiedBoundingBoxesSpan)` |
| 0.60 | `EnvironmentEffectSpawningSystem.spawnEffectsAsyncCB` | `public void spawnEffectsAsyncCB(ulong chunkId, System.ReadOnlySpan<byte> terrain, System.ReadOnlySpan<AABB3D> buildableEntityAABBs)` |
| 0.60 | `ExplorationSystem.unlockExplorationTierFromEvent` | `public void unlockExplorationTierFromEvent(ItemTemplate inputItemTemplate, Character character)` |
| 0.60 | `GameRoot._unlockGlobalInfoDbMessageFromSimulation` | `public static void _unlockGlobalInfoDbMessageFromSimulation(InfoDatabaseTemplate infoDbTemplateToUnlock)` |
| 0.60 | `GameRoot.characterEquipmentModeChangeUnlockCallback` | `public static void characterEquipmentModeChangeUnlockCallback(int equippedMode)` |
| 0.60 | `JoinSteamLobbyFrame.RefreshComplete` | `public void RefreshComplete(Steamworks.HServerListRequest hRequest, Steamworks.EMatchMakingServerResponse response)` |
| 0.60 | `NarrativeQuestSystem.acceptQuestFromLockstepEvent` | `public void acceptQuestFromLockstepEvent(ulong questId)` |
| 0.60 | `NotificationManager_ResearchComplete.queueResearchCompleteNotification` | `public static void queueResearchCompleteNotification(ResearchTemplate rt, float notificationTimer, float notificationTimerSubEntries, float delayTimer)` |
| 0.60 | `PumpjackGO.spawnDrill` | `public void spawnDrill(int drillDepth)` |
| 0.60 | `RespawnConfirmationFrame.PerformRespawn` | `public static bool PerformRespawn()` |
| 0.60 | `ScannableTrackingSystem.registerUnlock` | `public void registerUnlock(C3.HashId unlock)` |
| 0.60 | `ShatterCubeInstance.Spawn` | `public void Spawn(UnityEngine.Vector3 pos, TerrainBlockType terrainBlockType, ShatterCubeInstance.AxisFlag visibleAxisMask, float dissolveSpeed)` |
| 0.60 | `ShatterCubeSystem.SpawnShatterCube` | `public void SpawnShatterCube(ulong chunkId, v3i worldPos, TerrainBlockType tbt)` |
| 0.60 | `ShortRangeScanningSystem.UnlockScannableBOT` | `public void UnlockScannableBOT(BuildableObjectTemplate bot)` |
| 0.60 | `TaskElement_BuildingRequirement.overrideAsComplete` | `public override void overrideAsComplete()` |
| ... | 69 more | |

## signal (44)

| score | id | signature |
|---|---|---|
| 0.50 | `BuildEntityEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `CompleteQuestEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `CritterInteractionEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `CritterPickUpEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `CritterPlaceEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `DiscoverEntityEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `DrillBotInteraction.processEvent` | `public override void processEvent()` |
| 0.50 | `DroppedItemInteractionEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `DynamiteLandingEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `DynamitePickupEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `DynamitePlaceStationaryEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `DynamiteThrowEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `DynamiteTriggerExplosionEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `ExplorationTierUnlockEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `GrappleHookEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `ItemDropEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `OrbitalWeaponEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `PlaceDrillBotEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `QueueResearchEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `RemoveDrillBotEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `SectorUnlockEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `SpaceShipPurchaseEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `ToggleBuildableEntity.processEvent` | `public override void processEvent()` |
| 0.50 | `TrainVehicleHornEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `UpgradeEntityEvent.processEvent` | `public override void processEvent()` |
| 0.50 | `UseWaterToolEvent.processEvent` | `public override void processEvent()` |
| 0.45 | `CustomEscapeHandler.onToggle` | (UnityEvent field) |
| 0.45 | `DraggableListEntryDragHandle.onDragEnd` | (UnityEvent field) |
| 0.45 | `DraggableListEntryDragHandle.onDragStart` | (UnityEvent field) |
| 0.45 | `MTAssets.UltimateLODSystem.UltimateLevelOfDetail.onDoneScan` | (UnityEvent field) |
| 0.45 | `MTAssets.UltimateLODSystem.UltimateLevelOfDetail.onUndoScan` | (UnityEvent field) |
| 0.45 | `ModListComparisonEntry.onSubscribeClicked` | (UnityEvent field) |
| 0.45 | `ModListComparisonEntry.onToggle` | (UnityEvent field) |
| 0.45 | `ModListEntry.onMoveStart` | (UnityEvent field) |
| 0.45 | `ModListEntry.onMoved` | (UnityEvent field) |
| 0.45 | `ModListEntry.onStateChanged` | (UnityEvent field) |
| 0.45 | `ModListEntry.onToggle` | (UnityEvent field) |
| 0.45 | `TrainScheduleEntry_Condition.onMoveStart` | (UnityEvent field) |
| 0.45 | `TrainScheduleEntry_Condition.onMoved` | (UnityEvent field) |
| 0.45 | `TrainScheduleEntry_Condition.onResize` | (UnityEvent field) |
| 0.45 | `TrainScheduleEntry_Stop.onMoved` | (UnityEvent field) |
| 0.45 | `UIClosableContainer.onClose` | (UnityEvent field) |
| 0.45 | `UIFrameProxy.onClose` | (UnityEvent field) |
| 0.45 | `UIInputField.returnEvent` | (UnityEvent field) |

## status (2)

| score | id | signature |
|---|---|---|
| 0.46 | `BuildableObjectTemplate._isSimStateSleep` | `private bool _isSimStateSleep()` |
| 0.46 | `BuildableObjectTemplate._isSimStateSleepAndHasPerEntityState` | `private bool _isSimStateSleepAndHasPerEntityState()` |

## ui (500)

| score | id | signature |
|---|---|---|
| 0.98 | `DesyncOverlay.onClick_forceDisconnect_exitToMainMenu` | `public void onClick_forceDisconnect_exitToMainMenu()` |
| 0.98 | `RecurringTradeOrderEntry.onClick_pause` | `public void onClick_pause()` |
| 0.98 | `ResearchDetailsFrame.onClick_pauseResearch` | `public void onClick_pauseResearch()` |
| 0.93 | `SP_StrutManager.onClick_resumeAutoBuild` | `public void onClick_resumeAutoBuild()` |
| 0.93 | `SpaceShipEntry.onClick_sell` | `public void onClick_sell()` |
| 0.93 | `EscapeMenu.onClick_toMainMenu` | `public void onClick_toMainMenu()` |
| 0.93 | `SettingsFrame.onClick_backToMainMenu` | `public void onClick_backToMainMenu()` |
| 0.88 | `ColorToolEntry.onClick_selectColor` | `public void onClick_selectColor()` |
| 0.88 | `ConfigureAssemblyLineProducerActionEntry.onClick_selectEntry` | `public void onClick_selectEntry()` |
| 0.88 | `ConfigureAssemblyLineProducerAlotEntry.onClick_selectEntry` | `public void onClick_selectEntry()` |
| 0.88 | `MarketShipEntry.onClick_select` | `public void onClick_select()` |
| 0.88 | `SP_BlastFurnace_ModeButton.onClick_modeSelect` | `public void onClick_modeSelect()` |
| 0.88 | `SalesWarehouseConfigItemEntry.onClick_select` | `public void onClick_select()` |
| 0.88 | `SessionSettingsCategoryEntry.onClick_showTab` | `public void onClick_showTab()` |
| 0.88 | `SupplyRouteShipEntry.onClick_select` | `public void onClick_select()` |
| 0.88 | `NewMarketOttFrame.onClick_ott_buy` | `public void onClick_ott_buy()` |
| 0.88 | `NewMarketOttFrame.onClick_ott_sell` | `public void onClick_ott_sell()` |
| 0.88 | `NewMarketRttFrame.onClick_rtt_buy` | `public void onClick_rtt_buy()` |
| 0.88 | `NewMarketRttFrame.onClick_rtt_sell` | `public void onClick_rtt_sell()` |
| 0.88 | `SkyPlatformSellShipConfirmationFrame.onClick_sell` | `public void onClick_sell()` |
| 0.88 | `SkyPlatformSpaceShipFrame.onClick_buyShip` | `public void onClick_buyShip()` |
| 0.85 | `SPP_NppReactor.onClick_adjustControlRods` | `public void onClick_adjustControlRods(int value)` |
| 0.83 | `CameraTool.onClick_selectCamera` | `public void onClick_selectCamera(int idx)` |
| 0.83 | `ModListComparisonFrame.onClick_selectAll` | `public void onClick_selectAll()` |
| 0.83 | `SPP_BlastFurnace_Main.onClick_closeModeSelectFrame` | `public void onClick_closeModeSelectFrame()` |
| 0.83 | `SPP_BlastFurnace_Main.onClick_showModeSelectFrame` | `public void onClick_showModeSelectFrame()` |
| 0.78 | `AvailableQuestEntry.onClick_button` | `public void onClick_button()` |
| 0.78 | `Borodar.FarlandSkies.Core.Demo.BaseColorButton.OnClick` | `public void OnClick()` |
| 0.78 | `Borodar.FarlandSkies.Core.Demo.ColorPicker.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `Borodar.FarlandSkies.NebulaOne.PausetButton.OnClick` | `public void OnClick()` |
| 0.78 | `Borodar.FarlandSkies.NebulaOne.ResetButton.OnClick` | `public void OnClick()` |
| 0.78 | `CharacterLogisticsSelectionSlot.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `CharacterLogisticsSubFrame.onClick_toggleLogisticsSystem` | `public void onClick_toggleLogisticsSystem()` |
| 0.78 | `ColorToolEntry.onClick_delete` | `public void onClick_delete()` |
| 0.78 | `ColorToolEntry.onClick_edit` | `public void onClick_edit()` |
| 0.78 | `CompanyLogoEntry.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `ConfigureAssemblyLinePainterColorEntry.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `ConstructionWarehouseItemEntry.onClick_insert` | `public void onClick_insert()` |
| 0.78 | `ConstructionWarehouseItemEntry.onClick_take` | `public void onClick_take()` |
| 0.78 | `CraftingRecipeRowEntry.onClick_toggleRow` | `public void onClick_toggleRow()` |
| 0.78 | `CraftingRecipeRowHeader.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `CraftingSubFrame.onClick_toggleCategory` | `public void onClick_toggleCategory(bool isOn)` |
| 0.78 | `CraftingSubFrame.onClick_toggleCategoryHeaders` | `public void onClick_toggleCategoryHeaders()` |
| 0.78 | `CreativeModeEntry.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `DataSystemSignalSelectionSlot.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `DataSystemSlot.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `DataSystemSourceSlot.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `DebugItemSpawnButton.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `DebugToggle.onClick_cb` | `public void onClick_cb()` |
| 0.78 | `DesyncOverlay.onClick_continue` | `public void onClick_continue()` |
| 0.78 | `DesyncOverlay.onClick_continue_abort` | `public void onClick_continue_abort()` |
| 0.78 | `DesyncOverlay.onClick_continue_confirm` | `public void onClick_continue_confirm()` |
| 0.78 | `DesyncOverlay.onClick_forceDisconnect_restart` | `public void onClick_forceDisconnect_restart()` |
| 0.78 | `DropdownSample.OnButtonClick` | `public void OnButtonClick()` |
| 0.78 | `ElevatorStationEntry.onClick_confirmOrEditEntry` | `public void onClick_confirmOrEditEntry()` |
| 0.78 | `ElevatorStationEntry.onClick_deleteOrCancel` | `public void onClick_deleteOrCancel()` |
| 0.78 | `ElevatorStationEntry.onClick_valueChange` | `public void onClick_valueChange()` |
| 0.78 | `ExplorationUnlockTierContainer.onClick_unlock` | `public void onClick_unlock()` |
| 0.78 | `FeedbackSmiley.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `GameStartSettings.onClick_randomizeMapSeed` | `public void onClick_randomizeMapSeed()` |
| ... | 440 more | |

