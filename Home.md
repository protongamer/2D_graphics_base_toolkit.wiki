# Welcome to the 2D_graphics_base_toolkit wiki!


## Describe all functions and how to use them


1. [How to use functions](#How-to-use-functions)
1. [Sliders](#Sliders)
1. [How to use functions](#How-to-use-functions)
1. [How to use functions](#How-to-use-functions)
1. [How to use functions](#How-to-use-functions)
1. [How to use functions](#How-to-use-functions)



### How to use functions
Any components are functions that return values(int, bool, float,...)
And don't forget to call at first init_toolkit() function in setup(), this init array of components states/values

For each components, you will have to put an order value of type component you will use(last argument of function).
> This let the toolkit to know which component is concerned on which value.

example of use:

```c
void setup(){
size(1024,768);
init_toolkit();
}

void draw(){
//Buttons components
int myVal = pushButton(100,100,0);//button 0
int myVal2 = pushButton(130,100,1);//button 1
int myVal3 = pushButton(150,100,2);//button 2
//Level component
float myVal4 = sliderY(100,300,0);//sliderY 0
print(myVal);
Serial.print("\t");
print(myVal2);
Serial.print("\t");
print(myVal3);
Serial.print("\t");
println(myVal4);
delay(1000);//
}
```

### Sliders

```c
int sliderY(int x, int y, int number);
```
Variable | Description
--- | --- 
x | Horizontal position
y | Vertical position
number | Component's Number to avoid conflict
return | int value between 0 and 100


```c
int middleSliderY(int x, int y, int number);
```
Variable | Description
--- | --- 
x | Horizontal position
y | Vertical position
number | Component's Number to avoid conflict
return | int value between -50 and 50


```c
int sliderX(int x, int y, int number);
```
Variable | Description
--- | --- 
x | Horizontal position
y | Vertical position
number | Component's Number to avoid conflict
return | int value between 0 and 100


```c
int middleSliderX(int x, int y, int number);
```
Variable | Description
--- | --- 
x | Horizontal position
y | Vertical position
number | Component's Number to avoid conflict
return | int value between -50 and 50

