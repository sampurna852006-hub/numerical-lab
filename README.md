# numerical-lab
A.	Newton forward interpolation:
clc 
clear all
close all
n=input(‘Enter the value’);
x=input(‘Enter the value of x’);
y=input(‘Enter the value of y’);
xx=input(‘Enter the interpolation point’);
h=x(2)-x(1);
p=(xx-x(1))/h;
for i=1:n
f(i,l)=y(i);
end
for j=2:n
for i=1:(n-j+1)
f(i,j)=f(i+1,j-1)-f(i,j-1);
end
end
fprintf(‘\n forward difference table \n’);
disp(f);
