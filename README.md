# Motor Start/Stop with Safety (OpenPLC, Ladder Logic)

Forward/reverse motor starter with seal-in, interlock, emergency stop and overload protection. Built and tested in the **OpenPLC Editor simulator**.

> This is a simulation. It has not been tested on physical PLC hardware.
> 

## Ladder diagram
![Ladder diagram in OpenPLC Editor](images/ladder_openplc.png)
## Inputs and outputs

| Name | Address | Type | Meaning |
|---|---|---|---|
| Start_Fwd | %IX0.0 | Input | Forward start button |
| Start_Rev | %IX0.1 | Input | Reverse start button |
| Stop_OK | %IX0.2 | Input | Stop button, 1 when not pressed |
| EStop_OK | %IX0.3 | Input | Emergency stop, 1 when healthy |
| OL_OK | %IX0.4 | Input | Overload, 1 when healthy |
| Motor_Fwd | %QX0.0 | Output | Forward contactor coil |
| Motor_Rev | %QX0.1 | Output | Reverse contactor coil |
| Run_Lamp | %QX0.2 | Output | Motor running lamp |
| Fault_Lamp | %QX0.3 | Output | E-stop or overload fault lamp |

## How it works

| Rung | Function | Logic |
|---|---|---|
| 1 | Forward | (Start_Fwd OR Motor_Fwd) AND Stop_OK AND EStop_OK AND OL_OK AND NOT Motor_Rev |
| 2 | Reverse | (Start_Rev OR Motor_Rev) AND Stop_OK AND EStop_OK AND OL_OK AND NOT Motor_Fwd |
| 3 | Run lamp | Motor_Fwd OR Motor_Rev |
| 4 | Fault lamp | NOT EStop_OK OR NOT OL_OK |

- **Seal-in:** the motor keeps running after the start button is released.
- **Interlock:** forward and reverse cannot run together.
- **Fail-safe stop:** Stop is meant to be wired normally closed, so a broken wire stops the motor.

## Test results

| Test | Expected result | Result |
|---|---|---|
| Press Start_Fwd | Motor_Fwd and Run_Lamp turn on | Passed |
| Release Start_Fwd | Motor keeps running (seal-in) | Passed |
| Press Start_Rev while running forward | Motor_Rev stays off (interlock) | Passed |
| Press Start_Rev when stopped | Motor_Rev and Run_Lamp turn on | Passed |
| Press Stop | Motor stops, no fault lamp | Passed |
| Press E-stop | Motor stops, fault lamp on | Passed |
| Release E-stop | Motor does not restart by itself | Passed |
| Overload trip | Motor stops, fault lamp on | Passed |

## Test screenshots

Click a test to see its screenshot.

<details>
<summary><b>1. Start</b>: All inputs are off, so Fault_Lamp is TRUE.</summary>
<br>

![Start](images/01_start.png)

</details>

<details>
<summary><b>2. Stop button healthy</b>: Stop_OK is forced TRUE.</summary>
<br>

![Stop button healthy](images/02_stop_ok.png)

</details>

<details>
<summary><b>3. All safety signals healthy</b>: Stop_OK, EStop_OK and OL_OK are TRUE, so Fault_Lamp is FALSE.</summary>
<br>

![All safety signals healthy](images/03_safety_ok.png)

</details>

<details>
<summary><b>4. Forward running</b>: Start_Fwd is TRUE, so Motor_Fwd and Run_Lamp are TRUE.</summary>
<br>

![Forward running](images/04_forward.png)

</details>

<details>
<summary><b>5. Seal-in</b>: Start_Fwd is released and the motor keeps running.</summary>
<br>

![Seal-in](images/05_seal_in.png)

</details>

<details>
<summary><b>6. Interlock</b>: Start_Rev is pressed while running forward. Motor_Rev stays FALSE.</summary>
<br>

![Interlock](images/06_interlock.png)

</details>

<details>
<summary><b>7. Emergency stop</b>: EStop_OK is FALSE: the motor stops and Fault_Lamp turns on.</summary>
<br>

![Emergency stop](images/07_estop.png)

</details>

<details>
<summary><b>8. No automatic restart</b>: E-stop is released and the motor stays off.</summary>
<br>

![No automatic restart](images/08_no_restart.png)

</details>

<details>
<summary><b>9. Reverse running</b>: Motor_Rev and Run_Lamp are TRUE.</summary>
<br>

![Reverse running](images/09_reverse.png)

</details>

<details>
<summary><b>10. Stop button</b>: Stop_OK is FALSE: the motor stops with no fault lamp.</summary>
<br>

![Stop button](images/10_stop.png)

</details>

<details>
<summary><b>11. Overload trip</b>: OL_OK is FALSE: the motor is off and Fault_Lamp is on.</summary>
<br>

![Overload trip](images/11_overload.png)

</details>

## Project files

| File or folder | Contents |
|---|---|
| `pous/programs` | Ladder program |
| `devices` | Device configuration |
| `project.json` | OpenPLC project file |

## How to run

1. Download this repository (**Code** > **Download ZIP**) and unzip it.
2. Open the folder in OpenPLC Editor.
3. Click the Play button to start the built-in simulator.
4. Force the inputs True or False to test.
   

## Tools used

OpenPLC Editor, Ladder Diagram (LD).
