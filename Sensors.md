#### Table of Contents

[Joint Encoder Value](#joint-encoder-value)<br>
[Signal Strength Value](#signal-strength-value)<br>
[Battery, Charge Value](#battery-charge-value)

<br>

This document explains how to obtain various sensor values from the RaccoonBot.  
You can use the acquired sensor values to program freely.

<br>

# Joint Encoder Value

## encoder(joint)

Returns the angle value of the specified joint of the RaccoonBot.<br>
If -1 is passed as the joint value, the values of all joints are returned in the form of a tuple.<br>

### Parameters

| Parameter | Range              | Description                     |
| --------- | ------------------ | ------------------------------- |
| joint     | (Integer, -1, 1~4) | Joint number, -1 for all joints |

### Return Value

#### Case 1: When joint is 1~4 (Single Joint)

| Return  | Description                       |
| ------- | --------------------------------- |
| (Float) | Angle value of a single joint (°) |

#### Case 2: When joint is -1 (All Joints)

| Return                          | Description                         |
| ------------------------------- | ----------------------------------- |
| (Tuple: deg1, deg2, deg3, deg4) | Angle values of all four joints (°) |

### Code

```python
from roboid import *

raccoon = Raccoon()
# Obtain and print the angle value of the first joint.
value = raccoon.encoder(1)
print(value)

# Obtain and print the angle value of the second joint.
value = raccoon.encoder(2)
print(value)

# Obtain and print the angle value of the third joint.
value = raccoon.encoder(3)
print(value)

# Obtain and print the angle value of the fourth joint.
value = raccoon.encoder(4)
print(value)

# Obtain and print the angle values of all joints.
value = raccoon.encoder(-1)
print(value)

```

---

<br><br><br><br>

---

---

<br><br><br><br>

# Signal Strength Value

## signal_strength()

Returns the signal strength value.  
This indicates the signal strength of the Bluetooth wireless communication between the RaccoonBot and the computer.  
A higher value indicates a stronger signal.<br>

### Return Value

| Return                                      | Description           |
| ------------------------------------------- | --------------------- |
| (Integer, -128 ~ 0 [dBm], Initial Value: 0) | Signal strength value |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Obtain and print the signal strength value.
value = raccoon.signal_strength()
print(value)
```

---

<br><br><br><br>

---

---

<br><br><br><br>

# Battery, Charge Value

## battery_state()

Returns the battery status value of the RaccoonBot.

### Return Value

| Return | Description |
| ------ | ----------- |
| 3      | Normal      |
| 2      | Medium      |
| 1      | Low         |
| 0      | Empty       |

### Code

```python
from roboid import *

raccoon = Raccoon()
# Obtain and print the battery status.
value = raccoon.battery_state()
print(value)
```

---

<br><br>

## charge_state()

Returns whether the RaccoonBot is currently charging.  
Returns 1 if power is connected or charging, otherwise returns 0.

### Return Value

| Return | Description  |
| ------ | ------------ |
| 1      | Charging     |
| 0      | Not charging |

### Code

```python
from roboid import *

raccoon = Raccoon()
# Obtain and print whether the RaccoonBot is charging.
value = raccoon.charge_state()
print(value)
```

---

<br><br>
