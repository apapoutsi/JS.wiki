# Welcome to the JS wiki!
# JS

### x.png Code Example

image = new SimpleImage("x.png");-- load into variable

image.setZoom(20);-- set zoom option to 20 (10, 20, 30, ... whatever)

print(image);-- print image to the right, as usual



## pixel.setRed(255) Example

pixel = image.getPixel(0, 0);-- upper left pixel

pixel.setRed(255); -- set red value of that pixel



## Pixel Set Red/Green/Blue Functions

pixel.setRed(number); -- set the red value of the pixel to be the given number (0..255)

pixel.setGreen(number); -- set the green value

pixel.setBlue(number); -- set the blue value



## For-Loop 
### Example 1
Body 3 lines: set red, green, and blue all to 0
For-loop runs those lines, once for each pixel
What is the result? The result is a pure black rectangle. None of the original flower data is left; it all got changed to zeros.

```javascript
image = new SimpleImage("flowers.jpg");

for (pixel: image) {
  pixel.setRed(0);
  pixel.setGreen(0);
  pixel.setBlue(0);
}

print(image);
``` 

### Example 2
For each pixel, set red and green to 255, blue to 0
What is the result? Result is a solid yellow rectangle. The code overwrites the flower data, changing each pixel in the original image into a pure yellow pixel.


```javascript
image = new SimpleImage("flowers.jpg");

for (pixel: image) {
  pixel.setRed(255);
  pixel.setGreen(255);
  pixel.setBlue(0);
}

print(image);
``` 

### Example 3
For each pixel, set red to 0
What is the result? Look again at flowers.jpg.Yellow is made or red + green, so we know that the yellow parts of the image have high red and green values. So what happens if, for each pixel, we set red to 0? What are the RGB values for a typical pixel on the yellow flowers look like before this loop runs? What about after? The body code pixel.setRed(0); is run by the loop again and again, once for each pixel in the image. Since the yellow flowers are made with red + green light, setting the red to 0 for each pixel results is greenish flowers. The green leaves aren't changed much, since their red values were near 0 anyway.

```javascript
image = new SimpleImage("flowers.jpg");
for (pixel: image) {
  pixel.setRed(0);
}
print(image);
``` 

### Example 4
For each pixel, set green and blue to 0
The result is known as the "red channel"

```javascript
image = new SimpleImage("flowers.jpg");
for (pixel: image) {
  pixel.setGreen(0);
  pixel.setBlue(0);
}

print(image);
``` 

## Image Expressions

pixel.getRed() / pixel.getGreen() / pixel.getBlue()

We have not used them until now, but there are three pixel functions that retrieve the red, green or blue value out of a pixel -- these will be very handy to use in expressions.

pixel.getRed() -- retrieves the red value from a pixel

pixel.getGreen() -- retrieves the green value

pixel.getBlue() -- retrieves the blue value

Combine pixel.getRed() and pixel.setRed()

Suppose we want to double the red value of a pixel
More realistic operation -- relative
  // Doubles the pixel's red value

  old = pixel.getRed();

  pixel.setRed(old * 2);

The pixel.getRed() can be combined with pixel.setRed(number) to operate on a pixel. For example, the above code snippet doubles the pixel's red value. The first line retrieves the red value from the pixel and stores that value in an variable named old. Say in this case that the red value is 50. The second line computes old * 2 (100 in this case), and sets that value back into the pixel as its new red value. The net effect is to double the red value of the pixel from 50 to 100.

The old variable is not necessary
Reduce the whole get/set to one line

  pixel.setRed(pixel.getRed() * 2);

## Loops With Expressions

Previously, set red to 0 or 100 or 255 ... inflexible
Now can express relative changes

e.g. double the red value (set/get pattern):

  pixel.setRed(pixel.getRed() * 2);

e.g. halve the red value:

  pixel.setRed(pixel.getRed() * 0.5);

Before we could only express ideas like "set the red value to 200". Now we can express what new value we want in terms of the old value, like "triple the red value", or "set the red value to 75% of what it was".

## Image Puzzles
The green and blue values are all just random values in the range 0..255 ("snow")
The data of the real image is exclusively in the red values
In addition, the red values have all been divided by 10 (dark)
The green/blue snow is obscuring the real image
Write code to recover the real image
Solution code:
// Strategy: zero out blue and green as they
// are just garbage data.
// Then scale red up by 10x to see the real
// image in red.

```javascript
image = new SimpleImage("puzzle-gold.png");

for (pixel: image) {
  pixel.setGreen(0);
  pixel.setBlue(0);
  pixel.setRed(pixel.getRed() * 10);
}
```

## Grayscale Images

the RGB scale is calibrated so that when all three red/green/blue numbers of a pixel are equal, the pixel is a shade of gray. Making all the numbers equal, like red=50 green=50 blue=50 drains any bias towards red, green, or blue. If a pixel were red=50 green=75 blue=50 it would be a bit greenish, but making them all equal, it's not towards any particular hue. This works because the displays and other systems using RGB are calibrated so that the all-equal cases are on the black..gray..white spectrum.

Red Liberty Example Problem
 // Usually code combines setRed() with getRed(),
  // but this code gets a value from one color
  // and sets it into another color.
  // Visual result: grayscale image, since
  // red/blue/green are made equal for each pixel.

```javascript
image = new SimpleImage("liberty-red.jpg");
for (pixel: image) {
  pixel.setGreen(pixel.getRed());
  pixel.setBlue(pixel.getRed());
}
print(image);
```

## Converting Color To Grayscale

* How to covert a regular color image to grayscale?
* Problem: for each pixel, how dark/light is it (ignoring hue)
* Choose a few pixels out of flowers.jpg, each in a row below
* Q: which pixel is brightest? darkest?
* We compute average for each pixel
* Reminder: to average 3 numbers, add them up and divide by 3
* average = (red + green + blue)/3
* Average combines red/green/blue into one number
* The average measures how bright the pixel is 0..255
* Ignoring hue

### Grayscale Conversion Example

For this example, we'll write code to change the flowers.jpg image to grayscale, using the "average" strategy: for each pixel, compute the average of its red/green/blue values. This average number represents the brightness of the pixel 0..255. Then set the red, green, and blue values of the pixel to be that average number. The result is a grayscale version of the original color image. Once its working with flowers.jpg, try it with poppy.jpg or oranges.jpg. (Solution code available below)

```javascript
image = new SimpleImage("flowers.jpg");
for (pixel: image) {
avg = (pixel.getRed() + pixel.getGreen() + pixel.getBlue())/3;
  pixel.setRed(avg);
  pixel.setGreen(avg);
  pixel.setBlue(avg);  
}
print(image);
``` 


## Image Logic

### If-Statement Syntax
The if-statement has a true/false test which controls if some code is run or not. Here is an example if-statement shown inside a for-loop:

```javascript
image = new SimpleImage("flowers.jpg");
for (pixel: image) {
  if (pixel.getRed() > 160) {
    pixel.setRed(0);
    pixel.setGreen(0);
    pixel.setBlue(0);
  }
}

print(image);
```

### If Color Example

Goal: change the red sign to be blue

```javascript
image = new SimpleImage("stop.jpg");
for (pixel: image) {
  if (pixel.getRed() > 160) {
    pixel.setRed(0);
    pixel.setGreen(0);
    pixel.setBlue(255);
  }
}
print(image);
```

### The Problem With (red > 160) Test
Trying to change the stop sign to be blue, the test (red > 160) gets both white and red areas. The problem with that approach is that the red value is high in two kinds of cases -- the red part of the sign we want, but also parts of the scene that are near white. Recall that pure white is (255, 255, 255), so in whitish areas, all three values are high, so our (red > 160) test gets those too -- the white letters inside the sign are a clear example of this problem. 

The avg gives us a handy way to tell if a color is high relative to the others. A pixel is reddish if the red value is over the avg. So here the first pixel is reddish and the other two are not. Or in terms of code, the test will look like (pixel.getRed() > avg) -- this will add the "relative to the other colors" quality that the previous test was missing.

```javascript
image = new SimpleImage("stop.jpg");
for (pixel: image) {
  avg = (pixel.getRed() + pixel.getGreen() + pixel.getBlue())/3;
  if (pixel.getRed() > avg * 1.4) {
    pixel.setRed(0);
    pixel.setGreen(0);
    pixel.setBlue(255);
  }
}
print(image);
``` 

### Color Avg Test Example - Curb

Challenge: write code to detect the red curb, (a) change it to medium gray red=120 green=120 blue=120. (b) change just the red curb to be grayscale, which will look more realistic. Rather than changing the whole image to grayscale, we change just the red areas. Recall that the algorithm to change grayscale is to set red/green/blue values all to be the average value.

```javascript

image = new SimpleImage("curb.jpg");
for (pixel: image) {
  avg = (pixel.getRed() + pixel.getGreen() + pixel.getBlue())/3;
  if (pixel.getRed() > avg * 1.1) {
    pixel.setRed(avg);
    pixel.setGreen(avg);
    pixel.setBlue(avg);
  }
}
print(image);
```

# Image Bluescreen

* Two images: image and back
* if-statement / avg -- detects red as usual
* Inside if:
* --1. Figure out x,y of pixel
* --2. Get pixel2 from back image (at x,y)
* --3. Make pixel the same as pixel2
* -- i.e. copy over red/green/blue values

### Example 1

```javascript
image = new SimpleImage("stop.jpg");
back = new SimpleImage("leaves.jpg");

for (pixel: image) {
  avg = (pixel.getRed() + pixel.getGreen() + pixel.getBlue())/3;
  if (pixel.getRed() > avg * 1.5) {
    x = pixel.getX();
    y = pixel.getY();
    pixel2 = back.getPixel(x, y);
    pixel.setRed(pixel2.getRed());
    pixel.setGreen(pixel2.getGreen());
    pixel.setBlue(pixel2.getBlue());
  }
}
print(image);
``` 

### Example 2: Abby Bluescreen

```javascript
// Here the pixel2 = ... computation is shortened to one line
image = new SimpleImage("abby.jpg");
back = new SimpleImage("leaves.jpg");

for (pixel: image) {
  avg = (pixel.getRed() + pixel.getGreen() + pixel.getBlue())/3;
  // your code here
  if (pixel.getGreen() > avg * 1.05) {
    // 1. Get pixel2 from back image at same x,y (one line)
    pixel2 = back.getPixel(pixel.getX(), pixel.getY());

    // 2. Copy pixel2 over to pixel
    pixel.setRed(pixel2.getRed());
    pixel.setGreen(pixel2.getGreen());
    pixel.setBlue(pixel2.getBlue());
  }
}
print(image);
```

### Monkey Bluescreen Like The Movies

```javascript
image = new SimpleImage("monkey.jpg");
back = new SimpleImage("moon.jpg");

for (pixel: image) {
  avg = (pixel.getRed() + pixel.getGreen() + pixel.getBlue())/3;
  // your code here
  if (pixel.getBlue() > avg * 0.92) {
    pixel2 = back.getPixel(pixel.getX(), pixel.getY());
    pixel.setRed(pixel2.getRed());
    pixel.setGreen(pixel2.getGreen());
    pixel.setBlue(pixel2.getBlue());
  }
}

print(image);
``` 

## Table Code

```javascript
table = new SimpleTable("baby-2010.csv");

for (row: table) {
  print(row);
}
```

## Table startsWith endsWith

Here we can look at all the names beginning with "Ab".

```javascript
table = new SimpleTable("baby-2010.csv");
for (row: table) {
  if (row.getField("name").startsWith("Ab")) {
    print(row);
  }
}
```

## Table Boolean Logic

* and && (two ampersands)
* or || (two vertical bars)
* not ! (exclamation mark, we're not doing this one)

### Boolean Logic Example 1

```javascript
table = new SimpleTable("baby-2010.csv");
for (row: table) {
  if (row.getField("name").startsWith("A") &&
      row.getField("name").endsWith("y")) {
    print(row);
  }
}
```
### Boolean Logic Example 2

Name starts with "A" and rank is <= 50


```javascript
table = new SimpleTable("baby-2010.csv");
for (row: table) {
  if (row.getField("name").startsWith("A") &&
  row.getField("rank") <= 50)
  {
    print(row);
  }
}
```

### Boolean Logic Example 3

Name starts with "X" or name starts with "Y" or name starts with "Z"


```javascript
table = new SimpleTable("baby-2010.csv");
for (row: table) {
 if (row.getField("name").startsWith("X") ||
 row.getField("name").startsWith("Y") ||
 row.getField("name").startsWith("Z") )
  {
    print(row);
  }
}
```

1. name starts with "Ab" or name starts with "Ac"

```javascript
table = new SimpleTable("baby-2010.csv");
for (row: table) {
  if (row.getField("name").startsWith("Ab") ||
      row.getField("name").startsWith("Ac"))
      {
    print(row);
  }
}
```

3. name starts with "O" and name ends with "a"

```javascript
table = new SimpleTable("baby-2010.csv");
for (row: table) {
  if (row.getField("name").startsWith("O") &&
      row.getField("name").endsWith("a"))
      {
    print(row);
  }
}
```

5. name ends with "a" and gender is "boy"

```javascript
table = new SimpleTable("baby-2010.csv");
for (row: table) {
  if (row.getField("name").endsWith("a") &&
      row.getField("gender") == "boy" )
      {
    print(row);
  }
}
```


## Table Counting

Three things to do counting:
1. Create a count variable and set it to 0 before the loop
count = 0;
2. Inside the if-statement, increase count by 1
count = count + 1;
--Above increases the value in count by 1 (if if-test is true)
--Evaluates the right hand side, then stores into variable (=)
3. Print the final value stored in count after the loop
print("count:", count);


How many boy names begin with "A"?

```javascript

table = new SimpleTable("baby-2010.csv");
count = 0;
for (row: table) {
  if (row.getField("name").startsWith("A") &&
  row.getField("gender") == "boy")
  {
   // print(row);
    count = count + 1;  // increases the value in count by 1
  }
}
print("count:", count);
```

## Table Counting Multiple

* Count multiple things in the loop
* Have multiple counters:
* count1 = 0; // boy counter
* count2 = 0; // girl counter
* Series of if-statements inside the loop (our official form)
* --x = x + 1; -- within if-statement, correct variable
* --Note the if-statements are not nested (more complex)
* After the loop, print both counters


Do more boy or girl names end with "y"? 

```javascript
table = new SimpleTable("baby-2010.csv");

count1 = 0;  // boy counter
count2 = 0;  // girl counter
for (row: table) {

  if (row.getField("name").endsWith("y") &&
      row.getField("gender") == "boy") {
    count1 = count1 + 1;
  }

  if (row.getField("name").endsWith("y") &&
      row.getField("gender") == "girl") {
    count2 = count2 + 1;
  }

}
print("boy count:", count1);
print("girl count:", count2);
```

Names ending in a, i o?


```javascript
table = new SimpleTable("baby-2010.csv");

count1 = 0;
count2 = 0;
count3 = 0;
for (row: table) {

  if (row.getField("name").endsWith("a")) {
    count1 = count1 + 1;
  }

  if (row.getField("name").endsWith("i")) {
    count2 = count2 + 1;
  }
  
  if (row.getField("name").endsWith("o")) {
    count3 = count3 + 1;
  }

}
print("a count:", count1);
print("i count:", count2);
print("o count:", count3);
```

count 3x sodas

```javascript
table = new SimpleTable("survey-2012.csv");
table.convertToLowerCase();

count1 = 0;
count2 = 0;
count3 = 0;
for (row: table) {

  if (row.getField("soda") == "sprite") {
    count1 = count1 + 1;
  }

  if (row.getField("soda") == "dr pepper") {
    count2 = count2 + 1;
  }
  
  if (row.getField("soda") == "coke") {
    count3 = count3 + 1;
  }

}
print("sprite count:", count1);
print("dr pepper count:", count2);
print("coke count:", count3);
```

count 3x sodas, including diet

```javascript
table = new SimpleTable("survey-2012.csv");
table.convertToLowerCase();
count1 = 0;
count2 = 0;
count3 = 0;
for (row: table) {

  if (row.getField("soda") == "sprite" ||
      row.getField("soda") == "diet sprite") {
    count1 = count1 + 1;
  }

  if (row.getField("soda") == "dr pepper" ||
      row.getField("soda") == "diet dr pepper") {
    count2 = count2 + 1;
  }
  
  if (row.getField("soda") == "coke" ||
      row.getField("soda") == "diet coke") {
    count3 = count3 + 1;
  }
}
print("sprite + diet count:", count1);
print("dr pepper + diet count:", count2);
print("coke + diet count:", count3);
```

Count soccer vs. football

```javascript
table = new SimpleTable("survey-2012.csv");
table.convertToLowerCase();
count1 = 0;
count2 = 0;
for (row: table) {

  if (row.getField("sport") == "soccer") {
    count1 = count1 + 1;
  }

  if (row.getField("sport") == "football") {
    count2 = count2 + 1;
  }
}
print("soccer count:", count1);
print("football count:", count2);
```

Soccer count, separate out male and female

```javascript
table = new SimpleTable("survey-2012.csv");
table.convertToLowerCase();
count1 = 0;
count2 = 0;
for (row: table) {

  if (row.getField("sport") == "soccer" &&
      row.getField("gender") == "male") {
    count1 = count1 + 1;
  }

  if (row.getField("sport") == "soccer"  &&
      row.getField("gender") == "female") {
    count2 = count2 + 1;
  }
}
print("soccer male:", count1);
print("soccer female:", count2);
```
```javascript
```
```javascript
```
```javascript
```
