Welcome to the JS wiki!
JS

// x.png Code Example
image = new SimpleImage("x.png");            //-- load into variable
image.setZoom(20);                                       //-- set zoom option to 20 (10, 20, 30, ... whatever)
print(image);                                                    //-- print image to the right, as usual


<jas....

kkafkk


// pixel.setRed(255) Example
pixel = image.getPixel(0, 0);                       //-- upper left pixel
pixel.setRed(255);                                        //-- set red value of that pixel



// Pixel Set Red/Green/Blue Functions
pixel.setRed(number);                             //-- set the red value of the pixel to be the given number (0..255)
pixel.setGreen(number);                           //-- set the green value
pixel.setBlue(number);                             //-- set the blue value



// For-Loop Example 1
image = new SimpleImage("flowers.jpg");

for (pixel: image) {
  pixel.setRed(0);
  pixel.setGreen(0);
  pixel.setBlue(0);
}

print(image);


//Example 2
image = new SimpleImage("flowers.jpg");

for (pixel: image) {
  pixel.setRed(255);
  pixel.setGreen(255);
  pixel.setBlue(0);
}

print(image);


//Example 3
image = new SimpleImage("flowers.jpg");

for (pixel: image) {
  pixel.setRed(0);
}

print(image);

//Example 4
image = new SimpleImage("flowers.jpg");

for (pixel: image) {
  pixel.setGreen(0);
  pixel.setBlue(0);
}

print(image);


[Lina](123)
