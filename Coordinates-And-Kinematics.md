#### Table of Contents

[Coordinate Control](#coordinate-control)<br>
[Forward Kinematics](#forward-kinematics)<br>
[Inverse Kinematics](#inverse-kinematics)

<br>

This document explains the conversion relationship between the joint angles and the 3D position coordinates of the RaccoonBot.  
You can control the position of each joint of the RaccoonBot using the `Coordinate-based Movement` command functions.  
Through `Forward Kinematics`, you can calculate 3D position coordinates from each joint angle of the RaccoonBot,  
and through `Inverse Kinematics`, you can find the robot arm joint angles corresponding to the target 3D position coordinates.

For a more detailed explanation of robot arm kinematics, click [4DoF Kinematics](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/4DoF-Kinematics).

<br>


# Coordinate Control

## can_move_to(x, y, z)

Checks if it is possible to move to the entered position coordinates (x, y, z).  
It determines whether the entered coordinate values are within the RaccoonBot's workspace and returns the result.  

The entered coordinates are based on the RaccoonBot's `wrist`.  


### Parameters

| Parameter | Description | Range | Dimension |
| -------- | -------- | --- | --- |
| x | Target x-coordinate | (Float) | cm | 
| y | Target y-coordinate | (Float) | cm | 
| z | Target z-coordinate | (Float) | cm | 


### Return Value

| Return | Description |
| -------------- | ---- |
| True | Coordinate is reachable |
| False | Coordinate is unreachable |


### Code

```python
from roboid import *

raccoon = Raccoon()

# Check if it is possible to move to the entered coordinates (5, 10, 5). 
value = raccoon.can_move_to(5, 10, 5)
print(value)
```

---

<br><br>

## can_move_by(dx, dy, dz)

Checks if it is possible to move by the specified distance (dx, dy, dz) from the current position.  
It determines whether the new coordinates, obtained by adding the entered coordinate changes to the current position, are within the RaccoonBot's workspace and returns the result.  

The entered coordinates are based on the RaccoonBot's `wrist`.

### Parameters

| Parameter | Description | Range | Dimension |
| -------- | -------- | --- | --- |
| dx | Movement distance along x-axis | (Float) | cm | 
| dy | Movement distance along y-axis | (Float) | cm | 
| dz | Movement distance along z-axis | (Float) | cm | 


### Return Value

| Return | Description |
| -------------- | ---- |
| True | Coordinate is reachable |
| False | Coordinate is unreachable |


### Code

```python
from roboid import *

raccoon = Raccoon()

# Check if it is possible to move by the entered distance (5, 10, 5) from the current position.
value = raccoon.can_move_by(5, 10, 5)
print(value)
```

---

<br><br>

## move_to(x, y, z, speed)

Moves the RaccoonBot's joints to the entered position coordinates (x, y, z).  
The entered coordinates are based on the RaccoonBot's `wrist`.  

This function calculates the angle of each joint from the position coordinates using the [`Inverse Kinematics`](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/4DoF-Kinematics#inverse-kinematics) formula  
and moves each joint of the RaccoonBot according to the specified speed.

### Parameters

| Parameter | Description | Range | Dimension |
| -------- | -------- | --- | --- |
| x | Target x-coordinate | (Float) | cm | 
| y | Target y-coordinate | (Float) | cm | 
| z | Target z-coordinate | (Float ≥ 0) | cm | 
| speed | Speed (Default: 100) | (Float between 0 ~ 100) | - | 


### Code

```python
from roboid import *

raccoon = Raccoon()

# Move to the entered coordinates (5, 10, 5) at a speed of 100.
raccoon.move_to(5, 10, 5)
```

---

<br><br>

## move_by(dx, dy, dz, speed)

Moves by the entered distance (dx, dy, dz) from the current position at the specified speed.  
The entered coordinates are based on the RaccoonBot's `wrist`.  

This function calculates the angle of each joint from the position coordinates using the [`Inverse Kinematics`](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/4DoF-Kinematics#inverse-kinematics) formula  
and moves each joint of the RaccoonBot according to the specified speed.

### Parameters

| Parameter | Description | Range | Dimension |
| -------- | -------- | --- | --- |
| dx | Movement distance along x-axis | (Float) | cm | 
| dy | Movement distance along y-axis | (Float) | cm | 
| dz | Movement distance along z-axis | (Float) | cm | 
| speed | Speed (Default: 100) | (Float between 0 ~ 100) | - | 

  
### Code

```python
from roboid import *

raccoon = Raccoon()

# Move by the entered distance (5, 10, 5) from the current position at a speed of 50.
raccoon.move_by(5, 10, 5, 50)
```

---

<br><br><br><br>

---
---

<br><br><br><br>


# Forward Kinematics

## deg_to_xyz(deg1, deg2, deg3, deg4, length)

Takes the angles of the four joints of the RaccoonBot as input, calculates, and returns the 3D coordinates (x, y, z).  
This function uses the [`Forward Kinematics`](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/4DoF-Kinematics#forward-kinematics) formula to calculate the actual position coordinates from the angles of the four joints.  

By setting the `length` value, you can obtain 3D coordinates (x, y, z) that account for the length of the End-Effector.  

### Parameters

| Parameter | Description | Range | Dimension |
| -------- | -------- | --- | --- |
| deg1 | Angle of Joint 1 | (Float, -120 ~ 120) | ° |
| deg2 | Angle of Joint 2 | (Float, -90 ~ 30) | ° |
| deg3 | Angle of Joint 3 | (Float, -150 ~ 0) | ° |
| deg4 | Angle of Joint 4 | (Float, -105 ~ 105) | ° |
| length | End-Effector length (Default: 0) | (Float ≥ 0) | cm | 


### Return Value

| Return | Description |
| -------------- | ---- |
| (Tuple: x, y, z) | 3D coordinates (Unit: cm) |


### Code

```python
from roboid import *

raccoon = Raccoon()

# Calculate coordinates (x, y, z) by entering joint angles (0, 0, 0, 0) and length (8.0).
value = raccoon.deg_to_xyz(0, 0, 0, 0, 8.0)
print(value)
```

---

<br><br>

## xyz(length)

Calculates and returns the 3D coordinates (x, y, z) from the current joint angles of the RaccoonBot.  
This function uses the [`Forward Kinematics`](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/4DoF-Kinematics#forward-kinematics) formula to calculate the actual position coordinates from the angles of the four joints.  

You can obtain the current actual position of the robot arm without having to manually enter the angles.  
By setting the `length` value, you can obtain 3D coordinates (x, y, z) that account for the length of the End-Effector.  

### Parameters

| Parameter | Description | Range | Dimension |
| -------- | -------- | --- | --- |
| length | End effector length (Default: 0) | (Float ≥ 0) | cm | 


### Return Value

| Return | Description |
| -------------- | ---- |
| (Tuple: x, y, z) | 3D coordinates (Unit: cm) |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Calculate and print the current joint angles as coordinates (x, y, z). 
value = raccoon.xyz()
print(value)
```

---

<br><br><br><br>

---
---

<br><br><br><br>


# Inverse Kinematics

## xyz_to_deg(x, y, z)

Takes 3D position coordinates (x, y, z) as input, calculates, and returns the angles (th1, th2, th3) of joints 1 to 3.  
This function uses the [`Inverse Kinematics`](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/4DoF-Kinematics#inverse-kinematics) formula to calculate the angles of each joint of the RaccoonBot from the entered position coordinates.  


### Parameters

| Parameter | Description | Range | Dimension |
| -------- | -------- | --- | --- |
| x | Target x-coordinate | (Float) | cm | 
| y | Target y-coordinate | (Float) | cm | 
| z | Target z-coordinate | (Float ≥ 0) | cm | 

### Return Value

| Return | Description |
| -------------- | ---- |
| (Tuple: th1, th2, th3) | Angles of joints 1, 2, 3 (°) |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Convert the entered coordinates (5, 10, 5) into joint angles and print them. 
value = raccoon.xyz_to_deg(5, 10, 5)
print(value)
```
---

<br>