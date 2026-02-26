# Design of Chebyshev LPF and HPF (IIR Filters)
## CODE:
```scilab
clc;
clear;
close;
wp = input('Enter the pass band frequency (Radians)= ');
ws = input('Enter the stop band frequency (Radians)= ');
alphap = input('Enter the pass band attenuation (dB)= ');
alphas = input('Enter the stop band attenuation (dB)= ');
T = input('Enter the Value of sampling Time= ');
omegap = (2/T)*tan(wp/2);
disp(omegap,'omegap=');
omegas = (2/T)*tan(ws/2);
disp(omegas,'omegas=');
N = acosh(sqrt(((10^(0.1*alphas))-1)/((10^(0.1*alphap))-1))) / acosh(omegas/omegap);
disp(N,'N=');
N = ceil(N);
disp(N,'Round off value of N=');
omegac = omegap / (((10^(0.1*alphap))-1)^(1/(2*N)));
disp(omegac,'omegac=');
Epsilon = sqrt((10^(0.1*alphap))-1);
disp(Epsilon,'Epsilon=');
[pols, gn] = zpch1(N, Epsilon, 1);
disp(gn,'Gain');
disp(pols,'Poles');
s = poly(0,'s');
hs = poly(gn,'s','coeff') / real(poly(pols,'s'));
disp(hs,'Analog Normalized Chebyshev LPF');
hs_lpf = horner(hs, s/omegac);
disp(hs_lpf,'Analog Chebyshev LPF');
z = poly(0,'z');
Hz_lpf = horner(hs_lpf, (2/T)*((z-1)/(z+1)));
disp(Hz_lpf,'Digital LPF Transfer Function H(z)=');
figure(1);
HW1 = frmag(Hz_lpf,512);
w = 0:%pi/511:%pi;
plot(w/%pi, abs(HW1));
xlabel('Normalized Digital Frequency ×π rad/sample');
ylabel('Magnitude');
title('Frequency Response of Chebyshev IIR Low Pass Filter');
xgrid();
hs_hpf = horner(hs, omegac/s);
disp(hs_hpf,'Analog Chebyshev HPF');
Hz_hpf = horner(hs_hpf, (2/T)*((z-1)/(z+1)));
disp(Hz_hpf,'Digital HPF Transfer Function H(z)=');
figure(2);
HW2 = frmag(Hz_hpf,512);
plot(w/%pi, abs(HW2));
xlabel('Normalized Digital Frequency ×π rad/sample');
ylabel('Magnitude');
title('Frequency Response of Chebyshev IIR High Pass Filter');
xgrid();
```
## OUTPUT:
<img width="1920" height="1200" alt="Screenshot 2026-02-26 185754" src="https://github.com/user-attachments/assets/11be7385-3f4c-4c36-acaa-80923c11cdce" />
