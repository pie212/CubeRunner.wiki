Welcome to the CubeRunner wiki!





--CREATING LEVELS---
1. create new empty scene and replace camera with MainCamera from prefabs
2. create floor and add slippery as physics material
![image](https://github.com/pie212/CubeRunner/assets/56770035/063bd55c-5fdb-4d70-aaf2-e9670f734004)
3. add game manager
4. add all these items from UI prefabs
![image](https://github.com/pie212/CubeRunner/assets/56770035/96e02144-d99b-47f7-af31-1f4d4b26242e)

5. Connect them 
![image](https://github.com/pie212/CubeRunner/assets/56770035/90c56c1b-e21f-49f4-bbb9-733b61c323a3)

6. make sure ground is ground
![image](https://github.com/pie212/CubeRunner/assets/56770035/9048010d-5f8d-4291-97a8-1b831fdee5f7)
7. also select player in camera follow
![image](https://github.com/pie212/CubeRunner/assets/56770035/caf170e5-fd2c-48b6-8b3a-1717cc6833dc)
8. make sure power up is enabled and the rest of the UIs disabled
![image](https://github.com/pie212/CubeRunner/assets/56770035/8a3bdbed-3a99-44b6-9bdf-01938bceffba)

9. Add event system from prefabs folder
![image](https://github.com/pie212/CubeRunner/assets/56770035/1a7bd8f4-737b-4a7d-99e3-41a4fe29640b)
10. add the EndTrigger at the end of the level
![image](https://github.com/pie212/CubeRunner/assets/56770035/f28f4265-5c5f-473a-ab96-6b9a8650acb1)
![image](https://github.com/pie212/CubeRunner/assets/56770035/14994965-f5e1-44f6-80e7-954cbb1467ed)

11. fill in the next level, so the level number that comes after this level ** Read level management page**     **you dont need to touch the LevelAllowed script in GameManager**
![image](https://github.com/pie212/CubeRunner/assets/56770035/6df960e0-6623-4b6d-acdc-39ea26b61ff1)
12. Creating own obstacles, you must have:
-Rigidbody
-Collider
-TAG: Obstacle
-Obstacles script

In the Obstacles script, there is a variable called IsForEffect:
If true -> Obstacle does not take effect from powerups or abilities
If false ->  Obstacle does take effect from powerups or abilities
