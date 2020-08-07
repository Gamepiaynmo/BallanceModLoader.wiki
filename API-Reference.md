# API Reference

[转到中文](https://github.com/Gamepiaynmo/BallanceModLoader/wiki/API-Reference(zh))

### Logging

Sometimes you may want to do some logging so that once something goes wrong you can find what is the problem easier.

BML provides a simple Logger. You can access it by calling GetLogger() function of IMod interface.

This Logger only have 3 functions:

```c++
	virtual void Info(const char* fmt, ...);
	virtual void Warn(const char* fmt, ...);
	virtual void Error(const char* fmt, ...);
```

For different severe level of your log message.

### All Available Subscription Messages

Start to load Start Menu & Finish loading Start Menu.

```c++
virtual void OnPreStartMenu() {};
virtual void OnPostStartMenu() {};
```

Exit Game.

```c++
virtual void OnExitGame() {};
```

Start to load a level & Finish loading the level.

```c++
virtual void OnPreLoadLevel() {};
virtual void OnPostLoadLevel() {};
```

Start playing a level.

```c++
virtual void OnStartLevel() {};
```

Start to reset the level & Finish resetting the level.

```c++
virtual void OnPreResetLevel() {};
virtual void OnPostResetLevel() {};
```

Pause & Unpause.

```c++
virtual void OnPauseLevel() {};
virtual void OnUnpauseLevel() {};
```

Start to exit the level & Finished exiting the level.

```c++
virtual void OnPreExitLevel() {};
virtual void OnPostExitLevel() {};
```

Start to load next level & Finished loading next level.

```c++
virtual void OnPreNextLevel() {};
virtual void OnPostNextLevel() {};
```

Game over menu appears.

```c++
virtual void OnDead() {};
```

Arrive Balloon & Level finish menu appears. 

```c++
virtual void OnPreEndLevel() {};
virtual void OnPostEndLevel() {};
```

Time score counter active & inactive.

```c++
virtual void OnCounterActive() {};
virtual void OnCounterInactive() {};
```

Ball navigation active & inactive. Whether player can control the ball.

```c++
virtual void OnBallNavActive() {};
virtual void OnBallNavInactive() {};
```

Camera navigation active & inactive. Whether player can rotate the camera.

```c++
virtual void OnCamNavActive() {};
virtual void OnCamNavInactive() {};
```

When ball falls down.

```c++
virtual void OnBallOff() {};
```

Ball reached the check point flame & Finished loading next sector.

```c++
virtual void OnPreCheckpointReached() {};
virtual void OnPostCheckpointReached() {};
```

Arrive the Balloon, before OnPreEndLevel.

```c++
virtual void OnLevelFinish() {};
```

When ball falls down with zero extra lives. After OnBallOff.

```c++
virtual void OnGameOver() {};
```

When ball reaches an extra point ball, both large and small. 

```c++
virtual void OnExtraPoint() {};
```

Start to play sub life animation & Finish playing the animation.

```c++
virtual void OnPreSubLife() {};
virtual void OnPostSubLife() {};
```

Start to play life up animation & Finish playing the animation.

```c++
virtual void OnPreLifeUp() {};
virtual void OnPostLifeUp() {};
```

Mod initialization & release.

```c++
virtual void OnLoad() {};
virtual void OnUnload() {};
```

When a configuration entry is modified.

```c++
virtual void OnModifyConfig(CKSTRING category, CKSTRING key, IProperty* prop) {};
```

When Building Block "Object Load" is used to load a new nmo file.

```c++
virtual void OnLoadObject(CKSTRING filename, BOOL isMap, CKSTRING masterName,
	CK_CLASSID filterClass, BOOL addtoscene, BOOL reuseMeshes, BOOL reuseMaterials,
	BOOL dynamic, XObjectArray* objArray, CKObject* masterObj) {};
virtual void OnLoadScript(CKSTRING filename, CKBehavior* script) {};
```

Called in each game loop & render frame.

```c++
virtual void OnProcess() {};
virtual void OnRender(CK_RENDER_FLAGS flags) {};
```

When cheat mode is enabled & disabled.

```c++
virtual void OnCheatEnabled(bool enable) {};
```

### All Available Registries

Register a new player ball type.

```c++
virtual void RegisterBallType(CKSTRING ballFile, CKSTRING ballId, CKSTRING ballName, CKSTRING objName,
	float friction, float elasticity, float mass, CKSTRING collGroup, float linearDamp, float rotDamp,
	float force, float radius);
```

Register a new floor type.

```c++
virtual void RegisterFloorType(CKSTRING floorName, float friction, float elasticity, float mass,
	CKSTRING collGroup, bool enableColl);
```

Register a new modul ball type.

```c++
virtual void RegisterModulBall(CKSTRING modulName, bool fixed, float friction, float elasticity,
	float mass, CKSTRING collGroup, bool frozen, bool enableColl, bool calcMassCenter, float linearDamp,
	float rotDamp, float radius);
```

Register a new convex modul (Dome, Paper Ball).

```c++
virtual void RegisterModulConvex(CKSTRING modulName, bool fixed, float friction, float elasticity,
	float mass, CKSTRING collGroup, bool frozen, bool enableColl, bool calcMassCenter, float linearDamp,
	float rotDamp);
```

Register a new ball transformer type.

```c++
virtual void RegisterTrafo(CKSTRING modulName);
```

Register a new modul type.

```c++
virtual void RegisterModul(CKSTRING modulName);
```