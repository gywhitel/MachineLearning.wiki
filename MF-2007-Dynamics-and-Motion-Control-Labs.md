# Lab2

## Ex1
### Matlab
- state space model
```
M =
 
  A = 
               x1          x2          x3
   x1  -5.094e-06     0.01869           0
   x2      -3.201       -9825           0
   x3           1           0           0
 
  B = 
          u1
   x1      0
   x2  87.72
   x3      0
 
  C = 
       x1  x2  x3
   y1   1   0   0
   y2   0   0   1
 
  D = 
       u1
   y1   0
   y2   0
```
- poles and zeros of 2 TF
```
            1.6391
   1:  ----------------------
       (s+9825) (s+1.118e-05)
 
                1.6391
   2:  ------------------------
       s (s+9825) (s+1.118e-05)
```
- step response
- frequency response
![](https://raw.githubusercontent.com/gywhitel/Programming/master/Photos/Exer1.png)
### compare the step response for all states
- compare with poles
- Conclusion
### Simulink
- Transfre Function Model
- state space model
- 2 models perform the same?
### Simscape
- compare with simulink model
## Ex2 
> L = 0
### Matlab(input = Voltage/current)
- state space model
```
% Voltage as input

MV =
 
  A = 
               x1          x2
   x1           0           1
   x2           0  -1.118e-05
 
  B = 
             u1
   x1         0
   x2  0.004171
 
  C = 
       x1  x2
   y1   1   0
   y2   0   1
 
  D = 
       u1
   y1   0
   y2   0

% Current as input
MC =
 
  A = 
               x1          x2
   x1           0           1
   x2           0  -5.094e-06
 
  B = 
           u1
   x1       0
   x2  0.4671
 
  C = 
       x1  x2
   y1   1   0
   y2   0   1
 
  D = 
       u1
   y1   0
   y2   0
   ```
- poles and zeros of 2 TF
```
% Voltage

          0.0041709
   1:  ---------------
       s (s+1.118e-05)
 
         0.0041709
   2:  -------------
       (s+1.118e-05)

% Current

        0.46714
   1:  ---------------
       s (s+5.094e-06)
 
          0.46714
   2:  -------------
       (s+5.094e-06)
 
```
![](https://github.com/gywhitel/Programming/blob/master/Photos/ex2pz.png)
- step response
- frequency response
![](https://github.com/gywhitel/Programming/blob/master/Photos/ex2bode.png?raw=true)
### Simulink
- Transfre Function Model
- state space model
### compare dynamics with Ex1
### Simscape
## Ex3
> Coulomb friction

### simulink & simscape
- Step/ Sine wave 
- plot the **applied force**, **friction force**, **velocity**
## Ex4  Sensor simulation
### Simulink
- 2 resolutions 512/8192(pulse/resolution)
- 3 sampling intervals 100/10/1(ms)
- compare the simulated quantization level with theoretical level
### add the simulated sensor into Simscape
## Ex5 Flexible shaft
### Matlab
- state space model
- poles & zeros
    - why different?
- step response
- frequency response
### divide into 2 parts
- Ex2 + other part
- identical to state space model
### Simscape
- same step response with the state space model?
## Ex6 Hydraulic Actuator
### Simulink





---
# Lab3

