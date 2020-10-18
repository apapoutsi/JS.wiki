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

