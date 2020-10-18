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

image = new SimpleImage("flowers.jpg");

for (pixel: image) {
  pixel.setRed(0);
  pixel.setGreen(0);
  pixel.setBlue(0);
}

print(image);


### Example 2
For each pixel, set red and green to 255, blue to 0
What is the result? Result is a solid yellow rectangle. The code overwrites the flower data, changing each pixel in the original image into a pure yellow pixel.

image = new SimpleImage("flowers.jpg");

for (pixel: image) {
  pixel.setRed(255);
  pixel.setGreen(255);
  pixel.setBlue(0);
}

print(image);


### Example 3
For each pixel, set red to 0
What is the result? Look again at flowers.jpg.Yellow is made or red + green, so we know that the yellow parts of the image have high red and green values. So what happens if, for each pixel, we set red to 0? What are the RGB values for a typical pixel on the yellow flowers look like before this loop runs? What about after? The body code pixel.setRed(0); is run by the loop again and again, once for each pixel in the image. Since the yellow flowers are made with red + green light, setting the red to 0 for each pixel results is greenish flowers. The green leaves aren't changed much, since their red values were near 0 anyway.


image = new SimpleImage("flowers.jpg");

for (pixel: image) {
  pixel.setRed(0);
}

print(image);

### Example 4
For each pixel, set green and blue to 0
The result is known as the "red channel"

image = new SimpleImage("flowers.jpg");

for (pixel: image) {
  pixel.setGreen(0);
  pixel.setBlue(0);
}

print(image);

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

image = new SimpleImage("puzzle-gold.png");

for (pixel: image) {
  pixel.setGreen(0);
  pixel.setBlue(0);
  pixel.setRed(pixel.getRed() * 10);
}

