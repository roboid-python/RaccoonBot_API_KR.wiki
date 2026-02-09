#### 이 문서의 내용

[4DoF Kinematics](#4dof-kinematics)<br>
[Forward Kinematics (순기구학)](#forward-kinematics-순기구학)<br>
[Inverse Kinematics (역기구학)](#inverse-kinematics-역기구학)<br>

이 문서에서는 4DoF (4 자유도) 로봇팔을 제어할 때 사용되는 순기구학, 역기구학에 대해 설명합니다.

<br>

# 4DoF Kinematics
 
기구학은 로봇의 관절 좌표와 공간의 배치를 다루는 학문입니다.

실습에서는 로봇팔의 각 관절의 각도를 통해서 로봇팔의 말단 위치를 알아내는 방식을 **Forward Kinematics (순기구학)**,  
로봇팔의 말단 위치를 통해 로봇팔의 각 관절의 각도를 구하는 **Inverse Kinematics (역기구학)** 을 이용합니다.  

<div align="center">
<img src="https://github.com/user-attachments/assets/5a80982d-9776-4aa6-9c2c-fdba824075ee" width="724" height="186" alt="7_3-1" />
</div>
<br>
본 프로젝트에서는 말단의 집게를 <b>수평으로 고정</b>하여 사용하기에 <b>3DoF (3 자유도)</b> 모델을 분석하고, 이후에 추가적인 길이를 더해주는 방식으로 해석합니다.  
<p>  

<div align="center">
<img src="https://github.com/user-attachments/assets/17d3bd79-796f-4db8-8b7d-57dabf09db2e" width="500" height="500" alt="7_3-2" />
</div>
<br>

**라쿤 파라미터**
* **링크 길이:**
* $L_1 = 0$
* $L_2 = 10$
* $L_3 = 10$
* $L_4 = 6$
* **관절 각도:** $\theta_1, \theta_2, \theta_3$

로봇의 말단은 항상 **지면과 수평**으로 설정합니다.

<br><br>

---
---

<br><br>

# Forward Kinematics (순기구학)

각 관절의 각도를 기반으로 말단 장치(End-Effector)의 좌표를 구합니다.

<div align="center">
<img src="https://github.com/user-attachments/assets/17d3bd79-796f-4db8-8b7d-57dabf09db2e" width="500" height="500" alt="7_3-2" />
</div>

* **Z 좌표**

$$Z = L_1 + L_2 \sin(\theta_2) + L_3 \sin(\theta_2 + \theta_3)$$

* **P (수평 거리)**

$$P = L_2 \cos(\theta_2) + L_3 \cos(\theta_2+\theta_3) + L_4$$

* **X, Y 좌표**

$$X = P \cos(\theta_1), \quad Y = P \sin(\theta_1)$$

* **최종 정리**

$$X = (L_2 \cos(\theta_2) + L_3 \cos(\theta_2+\theta_3) + L_4)\cos(\theta_1)$$
$$Y = (L_2 \cos(\theta_2) + L_3 \cos(\theta_2+\theta_3) + L_4)\sin(\theta_1)$$
$$Z = L_1 + L_2 \sin(\theta_2) + L_3 \sin(\theta_2+\theta_3)$$


<br><br>

---
---

<br><br>

# Inverse Kinematics (역기구학)

말단 장치(End-Effector)의 위치 (X,Y,Z)를 기반으로 각도를 구합니다.

### 1. $\theta_1$ 계산
<div align="center">
<img src="https://github.com/user-attachments/assets/17d3bd79-796f-4db8-8b7d-57dabf09db2e" width="500" height="500" alt="7_3-2" />
</div>

$$\theta_1 = \text{atan2}(Y, X)$$

### 2. 평면 좌표 변환
<div align="center">
<img src="https://github.com/user-attachments/assets/9444fb13-d6f4-4907-894a-c51e8d229e8b" width="500" height="450" alt="7_3-3" />
</div>

$$H = Z, \quad W = \sqrt{X^2 + Y^2}$$
$$H' = H - L_4, \quad W' = W$$

### 3. 거리 D 계산 및 $\theta_3$ 계산 (코사인 법칙)
<div align="center">
<img src="https://github.com/user-attachments/assets/5522f899-9c55-426e-b2bc-21c3b8858b9d" width="300" height="250" alt="7_3-4" />
</div>

$$D = \sqrt{W'^2 + (H' - L_1)^2}$$
$$\cos(\theta_3) = \frac{L_2^2 + L_3^2 - D^2}{2 L_2 L_3}$$
$$\sin(\theta_3) = \pm \sqrt{1 - (\cos(\theta_3))^2}$$
$$\theta_3 = \text{atan2}(\sin(\theta_3), \cos(\theta_3))$$

### 4. $\theta_2$ 계산
<div align="center">
<img src="https://github.com/user-attachments/assets/21f32287-28f6-4697-b248-16e32f756627" width="300" height="250" alt="7_3-5" />
</div>

$$\beta = \text{atan2}(H'-L_1, W')$$
$$\cos(\alpha) = \frac{D^2 + L_2^2 - L_3^2}{2 L_2 D}$$
$$\sin(\alpha) = \pm \sqrt{1 - (\cos(\alpha))^2}$$
$$\alpha = \text{atan2}(\sin(\alpha), \cos(\alpha))$$
$$\theta_2 = \beta - \alpha$$
    