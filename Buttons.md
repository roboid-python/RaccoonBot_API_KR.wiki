#### Table of Contents

[Teach Button](#teach-button)<br>
[Play Button](#play-button)<br>
[Delete Button](#delete-button)

<br>

This document explains how to detect input states such as pressed, clicked, and long-pressed using the RaccoonBot's buttons (Teach, Play, Delete) and return the results. <br>
Each button only determines the input state, and users can implement their desired actions using the returned values.

<br>

# Teach Button

## teach_button()

Detects whether the Teach button of the RaccoonBot is currently pressed. <br>
The state of the button can be checked in real-time, returning **0** or **1** depending on whether it is pressed.

### Return Values

| Return | Description                  |
| ------ | ---------------------------- |
| 1      | If the button is pressed     |
| 0      | If the button is not pressed |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Detects the pressed state of the Teach button and prints the value.
value = raccoon.teach_button()
print(value)
```

---

<br><br>

## teach_clicked()

Returns whether a click (short press) has occurred on the RaccoonBot's Teach button. <br>
Returns **True** if the button was pressed and released quickly; otherwise, returns **False**.

### Return Values

| Return | Description                             |
| ------ | --------------------------------------- |
| True   | If the button was clicked (short press) |
| False  | If the button was not clicked           |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Prints whether a click (short press) occurred on the Teach button.
value = raccoon.teach_clicked()
print(value)
```

---

<br><br>

## teach_long_pressed()

Returns whether a long press has occurred on the RaccoonBot's Teach button. <br>
Returns **True** if the button is held down for more than a certain period; otherwise, returns **False**.

### Return Values

| Return | Description                        |
| ------ | ---------------------------------- |
| True   | If the button was long-pressed     |
| False  | If the button was not long-pressed |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Detects the long-pressed state of the Teach button and prints the value.
value = raccoon.teach_long_pressed()
print(value)
```

---

<br><br><br><br>

---

---

<br><br><br><br>

# Play Button

## playback_button()

Detects whether the Play button of the RaccoonBot is currently pressed. <br>
The state of the button can be checked in real-time, returning **0** or **1** depending on whether it is pressed.

### Return Values

| Return | Description                  |
| ------ | ---------------------------- |
| 1      | If the button is pressed     |
| 0      | If the button is not pressed |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Detects the pressed state of the Play button and prints the value.
value = raccoon.playback_button()
print(value)
```

---

<br><br>

## playback_clicked()

Returns whether a click (short press) has occurred on the RaccoonBot's Play button. <br>
Returns **True** if the button was pressed and released quickly; otherwise, returns **False**.

### Return Values

| Return | Description                             |
| ------ | --------------------------------------- |
| True   | If the button was clicked (short press) |
| False  | If the button was not clicked           |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Prints whether a click (short press) occurred on the Play button.
value = raccoon.playback_clicked()
print(value)
```

---

<br><br>

## playback_long_pressed()

Returns whether a long press has occurred on the RaccoonBot's Play button. <br>
Returns **True** if the button is held down for more than a certain period; otherwise, returns **False**.

### Return Values

| Return | Description                        |
| ------ | ---------------------------------- |
| True   | If the button was long-pressed     |
| False  | If the button was not long-pressed |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Detects the long-pressed state of the Play button and prints the value.
value = raccoon.playback_long_pressed()
print(value)
```

---

<br><br><br><br>

---

---

<br><br><br><br>

# Delete Button

## delete_button()

Detects whether the Delete button of the RaccoonBot is currently pressed. <br>
The state of the button can be checked in real-time, returning **0** or **1** depending on whether it is pressed.

### Return Values

| Return | Description                  |
| ------ | ---------------------------- |
| 1      | If the button is pressed     |
| 0      | If the button is not pressed |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Detects the pressed state of the Delete button and prints the value.
value = raccoon.delete_button()
print(value)

```

---

<br><br>

## delete_clicked()

Returns whether a click (short press) has occurred on the RaccoonBot's Delete button. <br>
Returns **True** if the button was pressed and released quickly; otherwise, returns **False**.

### Return Values

| Return | Description                             |
| ------ | --------------------------------------- |
| True   | If the button was clicked (short press) |
| False  | If the button was not clicked           |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Prints whether a click (short press) occurred on the Delete button.
value = raccoon.delete_clicked()
print(value)
```

<br><br>

## delete_long_pressed()

Returns whether a long press has occurred on the RaccoonBot's Delete button. <br>
Returns **True** if the button is held down for more than a certain period; otherwise, returns **False**.

### Return Values

| Return | Description                        |
| ------ | ---------------------------------- |
| True   | If the button was long-pressed     |
| False  | If the button was not long-pressed |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Detects the long-pressed state of the Delete button and prints the value.
value = raccoon.delete_long_pressed()
print(value)
```

---

<br><br>
