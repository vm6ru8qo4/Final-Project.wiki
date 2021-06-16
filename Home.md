# Project Proposal

## Topic
3D- Maze Escape Game;

## Goal
The players try to escape from the maze while traced by ghost fire and leading a cluster of people;

## Challenge
Ghost fire will expand, people will auto-follow player;

## Implementation Plan
### Cp1:
3D Visualization (BIM model / Unity Asset Store can be used) - the maze

### Cp2:
Kinematic Motion Control (Player: moving by mouse click & Object: Fire)

### Cp3:
Dynamic Rigidbody Control (Fire Extinguisher)

## Milestone
6/2 : Prototype Framework; Player Setup;

6/10 : Fire Effects & Follower Buildup;

6/11 : Water Buff & Gate Detection;

6/12 : Skybox & Music;

6/13 : WebGL Buildup;

***


# Project Report

## Environment Setup
### Hierarchy
Static: Office Maze, Gate, Effect;

Kinematic: Player, Follower1, Follower2, Water;

Dynamic: Fire Extinguisher;

Event System;

### Scenes
using package downloaded from Enscape Asset Store
![01](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/package%201.png)
using prefab to create an office maze
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.05.18.png)
win the game by finding this shining gate!
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.08.19.png)


### Effect
Fire
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.08.19.png)
Water
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.08.33.png)
Background Music
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.08.59.png)

### Game
Player
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.09.08.png)
Player Camera
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.09.17.png)
2 Followers
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.09.24.png)
2 Ghost Fire
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.09.41.png)
Water
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.09.48.png)
water particle system
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.10.01.png)

### Code
Followers
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.42.58.png)
Free Camera
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.03.png)

![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.18.png)
Ghost
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.32.png)
Player Control
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.38.png)
Pill
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.41.png)
Water
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.45.png)
Player
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.48.png)
Tracing camera
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.44.00.png)

## Work Division
En-Hui: Game set up and code building
Chia-Pei: Office Maze & report
Shih: Demo game