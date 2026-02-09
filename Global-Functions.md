#### Table of Contents

[Disposal, Parallel Operation, Port Output, Callback Functions](#disposal-parallel-operation-port-output-callback-functions)<br>
[Wait Functions](#wait-functions)<br>
[Condition Functions](#condition-functions)

<br>

# Disposal, Parallel Operation, Port Output, Callback Functions

## dispose()

Initializes the state of all robots and disconnects communication.

```python
from roboid import *

raccoon = Raccoon()
# Disposes of all robots.
dispose()
```

---

<br><br>

## parallel(function1, function2, ...)

Executes the input functions simultaneously.<br>
The input functions must be in the form of fn(). (The function name does not have to be fn.)<br>
There is no limit to the number of functions that can be entered, and all entered functions are executed simultaneously (parallel processing).<br>

### Parameters

| Parameter | Type          | Description               |
| --------- | ------------- | ------------------------- |
| function1 | Function      | First function to execute simultaneously |
| function2 | Function      | Second function to execute simultaneously |
| ...       | Function      | Additional functions to execute simultaneously |


### Code

```python
from roboid import *

raccoon = Raccoon()

# Moves joint 1 repeatedly between 60 and -60 degrees.
def move():
    while True:
        raccoon.degree_to(1, 60)
        raccoon.degree_to(1, -60)

# Plays the notes 'Do-Mi-Sol' repeatedly.
def music():
    while True:
        raccoon.note("C4", 0.5)
        raccoon.note("E4", 0.5)
        raccoon.note("G4", 0.5)

# Moves joint 1 while playing music.
parallel(move, music)

# Wait continuously until Ctrl+C is pressed.
wait(-1)
```

---

<br><br>


## parallel((function1, args1), (function2, args2), ...)

Executes the input functions simultaneously.<br>
The input functions must be in the form of fn(args). (The function name does not have to be fn.)<br>
There is no limit to the number of functions that can be entered, and all entered functions are executed simultaneously (parallel processing).<br>
When calling the input function fn, the args1, args2, ... passed to the parallel function are delivered as they are.<br>
Therefore, args1, args2, ... can be of any data type.

### Parameters

| Parameter | Type             | Description                   |
| --------- | ---------------- | ----------------------------- |
| function1 | Function         | First function to execute simultaneously   |
| function2 | Function         | Second function to execute simultaneously   |
| ...       | Function         | Additional functions to execute simultaneously |
| args1     | Any              | Data to pass when calling function1 |
| args2     | Any              | Data to pass when calling function2 |
| ...       | Any              | Data to pass for additional function calls |

### Code

```python
from roboid import *

raccoon1 = Raccoon(0)
raccoon2 = Raccoon(1)

# Moves joint 1 repeatedly between 60 and -60 degrees.
def move(robot):
    while True:
        robot.degree_to(1, 60)
        robot.degree_to(1, -60)

# Plays the notes 'Do-Mi-Sol' repeatedly.
def music(robot):
    while True:
        robot.note("C4", 0.5)
        robot.note("E4", 0.5)
        robot.note("G4", 0.5)

# Moves joint 1 while playing music.
parallel((move, raccoon1), (music, raccoon1), (move, raccoon2), (music, raccoon2))

# Wait continuously until Ctrl+C is pressed.
wait(-1)
```

---

<br><br>

## scan()

Prints the list of serial ports.

### Code

```python
from roboid import *

# Prints the list of serial ports.
scan()
```

---

<br><br>

## set_executable(execute)

Registers a callback function that is called approximately every 20msec.<br>
The callback function must be in the form of execute(). (The function name does not have to be execute.)<br>
It is guaranteed that all data written to the device within the callback function will be delivered in the same communication packet.<br>
If a callback function is registered, the command is delivered to the hardware robot after calling the callback function.<br>
The callback function is called approximately every 20msec; you should not cause delays within the callback function and ensure everything is processed within 20msec.

### Parameters

| Parameter | Type            | Description                                    |
| --------- | --------------- | ---------------------------------------------- |
| execute   | Function (callable) | Callback function to register                               |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Called approximately every 20msec.
def execute():
    print("raccoon encoder value : ", raccoon.encoder(-1))

set_executable(execute)  # Registers the callback function.
wait(-1)  # Wait continuously until Ctrl+C is pressed.
```

---

<br><br><br><br>

---
---

<br><br><br><br>


# Wait Functions

## wait(milliseconds)

Waits for the duration of milliseconds in units of 1/1000th of a second.<br>
If a negative value (e.g., -1) is entered, it waits indefinitely.

### Parameters

| Parameter   | Type   | Description          |
| ----------- | ------ | -------------------- |
| milliseconds | Float | Time to wait (float) [msec] |

### Code

```python
from roboid import *

wait(1000)  # Waits for 1 second.
wait(-1)    # Waits indefinitely.
```

---

<br><br>

## wait_until(evaluate)

Waits until the condition is met.<br>
The condition-checking function must be in the form of evaluate() and return True or False. (The function name does not have to be evaluate.)<br>
If the condition-checking function returns True, the wait_until function stops; if it returns False, it remains in the wait_until function.<br>
The condition-checking function is called approximately every 20msec; you should not cause delays within the function and ensure everything is processed within 20msec.


### Parameters

| Parameter | Type   | Description                 |
| --------- | ------ | --------------------------- |
| evaluate  | Function | Function to check the condition |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Function that checks the condition and returns True or False
def evaluate():
    return raccoon.teach_button() == 1

# Waits until the Pick button is pressed. 
wait_until(evaluate)
```

---

<br><br>

## wait_until(evaluate, args)

Waits until the condition is met.<br>
The condition-checking function must be in the form of evaluate(args) and return True or False. (The function name does not have to be evaluate.)<br>
If the condition-checking function returns True, the wait_until function stops; if it returns False, it remains in the wait_until function.<br>
The condition-checking function is called approximately every 20msec; you should not cause delays within the function and ensure everything is processed within 20msec.<br>
When calling the condition-checking function evaluate, the args passed to the wait_until function are delivered as they are.<br>
Therefore, args can be of any data type.

### Parameters

| Parameter | Type   | Description                 |
| --------- | ------ | --------------------------- |
| evaluate  | Function | Function to check the condition         |
| args      |        | Data to pass when calling evaluate |

### Code

```python
from roboid import *

raccoon1 = Raccoon(0)
raccoon2 = Raccoon(1)


# Function that checks the condition and returns True or False
def evaluate(robot):
    return robot.teach_button() == 1

# Waits until the Pick button of the first RaccoonBot is pressed. 
wait_until(evaluate, raccoon1)
# Waits until the Pick button of the second RaccoonBot is pressed. 
wait_until(evaluate, raccoon2)
```

---

<br><br>

## wait_until_ready()

Waits until all robots are ready.<br>
Used to ensure that multiple robots start operating at the same time.<br>
For example, let's say two dongles are connected to the computer and two Raccoon instances are created, but only one robot is turned on.<br>
If the wait_until_ready() function is not called, the first robot will start operating as soon as it is connected via communication.<br>
To make all robots start operating together after they are all connected by turning on the second robot's power, call the wait_until_ready() function after creating the Raccoon instances.<br>
If the number of created instances is less than the number of dongles connected to the computer, it waits until as many robots as the number of created instances are connected.<br>
If the number of dongles connected to the computer is less than the number of created instances, it waits until as many robots as the number of dongles connected to the computer are connected.

### Code

```python
from roboid import *

raccoon1 = Raccoon(0)
raccoon2 = Raccoon(1)

# Waits until all robots are ready.
wait_until_ready()

# Robots start operating
raccoon1.degree_to(1, 60, 100)
raccoon2.degree_to(1, -60, 100)
wait(1000)
```

---

<br><br><br><br>

---
---

<br><br><br><br>

# Condition Functions

## when_do(when, do)

Executes the do function when the condition of the when function is met.<br>
The condition-checking function must be in the form of when() and return True or False. (The function name does not have to be when.)<br>
The function to be executed when the condition is met must be in the form of do(). (The function name does not have to be do.)<br>
If the condition-checking function returns True, the do function is executed; if it returns False, the do function is not executed.<br>
The condition-checking function is called approximately every 20msec; you should not cause delays within the function and ensure everything is processed within 20msec.<br>
Unlike the [`wait_until`](#wait_untilevaluate) function, it does not wait until the condition is met, but only registers the when-do pair and moves on to the next line of code.<br>
Therefore, when calling the when_do function multiple times, the order is not important.


### Code

```python
from roboid import *

raccoon = Raccoon()

# Returns True when the Pick button is pressed.
def when_pick_pressed():
    return raccoon.teach_button() == 1

def do_move_joint():
    raccoon.degree_to(1, 45, 100)

# Returns True when the Play button is pressed.
def when_play_pressed():
    return raccoon.playback_button() == 1

def do_reset_joint():
    raccoon.degree_to(1, 0, 100)

# Moves or resets joint 1 depending on button input.
when_do(when_pick_pressed, do_move_joint)
when_do(when_play_pressed, do_reset_joint)

# Wait continuously until Ctrl+C is pressed.
wait(-1)
```

---

<br><br>


## when_do(when, do, args)

Executes the do function when the condition of the when function is met.<br>
The condition-checking function must be in the form of when(args) and return True or False. (The function name does not have to be when.)<br>
The function to be executed when the condition is met must be in the form of do(args). (The function name does not have to be do.)<br>
If the condition-checking function returns True, the do function is executed; if it returns False, the do function is not executed.<br>
The condition-checking function is called approximately every 20msec; you should not cause delays within the function and ensure everything is processed within 20msec.<br>
When calling the when and do functions, the args passed to the when_do function are delivered as they are.<br>
Therefore, args can be of any data type.<br>
Unlike the [`wait_until`](#wait_untilevaluate) function, it does not wait until the condition is met, but only registers the when-do pair and moves on to the next line of code.<br>
Therefore, when calling the when_do function multiple times, the order is not important.


### Code

```python
from roboid import *

raccoon1 = Raccoon(0)
raccoon2 = Raccoon(1)

# Returns True when the Pick button is pressed.
def when_pick_pressed(raccoon):
    return raccoon.teach_button() == 1

def do_move_joint(raccoon):
    raccoon.degree_to(1, 45, 100)

# Returns True when the Play button is pressed.
def when_play_pressed(raccoon):
    return raccoon.playback_button() == 1

def do_reset_joint(raccoon):
    raccoon.degree_to(1, 0, 100)

# Moves or resets joint 1 depending on button input.
when_do(when_pick_pressed, do_move_joint, raccoon1)
when_do(when_play_pressed, do_reset_joint, raccoon1)
when_do(when_pick_pressed, do_move_joint, raccoon2)
when_do(when_play_pressed, do_reset_joint, raccoon2)

# Wait continuously until Ctrl+C is pressed.
wait(-1)
```

---

<br><br>