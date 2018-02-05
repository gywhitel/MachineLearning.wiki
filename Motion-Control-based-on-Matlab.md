# State Space Model - Flexible shaft
A = [0,0,1,0;0,0,0,1;Kf/Jl,-Kf/Jl,-((n*n*dr+dr+df)/n*J+n*Ke/R),df/n*J;Kf/Jl,-Kf/Jl,df/Jl,-(df+dl)/Jl];  
B = [0;0;1/R;0];  
C = [0,0,n,0;0,0,0,1]  
D = [0;0]  

M = ss(A,B,C,D)
> Angular velocity of rotor,

> Angular velocity of 2nd load

## Poles and zeros
M_pz = zpk(M)

figure(1)

subplot(2,2,1)  
pzmap(M_pz(1));grid on

subplot(2,2,2)  
pzmap(M_pz(2));grid on

## Step response
t = 0:0.02:2;

subplot(2,2,3)
SR1 = step(M_pz(1),t);grid on
xlabel('t/s'),title('Step response rotors velocity')

subplot(2,2,4)
SR2 = step(M_pz(2),t);grid on
xlabel('t/s'),title('Step response of 2nd loads velocity')
![](https://github.com/gywhitel/Programming/blob/master/Photos/pz.png?raw=true)
## Frequency response
figure(2)
![](Programming/Photos/bode.png)
subplot(1,2,1)
bode(M_pz(1));grid on,title('Bode diagram of rotor')

subplot(1,2,2)
bode(M_pz(2));grid on,title('Bode diagram of 2nd load')

![](https://github.com/gywhitel/Programming/blob/master/Photos/bode.png?raw=true)