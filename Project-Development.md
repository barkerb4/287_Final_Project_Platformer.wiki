For this project we needed to collect and understand background information

First we had to research and figure out how to create a basic 2-D platformer game. Next we needed to understand our model by creating a FSM on how we were going to implement our design into Verilog. After the FSM was complete we had implement these steps into a Verilog code. 

The first step of our project was to implement a VGA driver program into our module. We did this by implementing a code given to us by Peter Jamison called vga_driver_to_frame_buf. 

Once we implemented this file into our project file we had to figure out how to get our own image on the screen of the VGA screen. To do this we needed to convert a image we created into a mif file. We created an mif file by taking a matlab code given to us by Peter Jamison and the matlab code converted the image into a mif file.

Once the mif file was created we inserted it into the given code and now the vga would display the background we desired. After this we began to develop our module that allowed us to move the pixel across the screen. 

Then we had to implement our FSM into Verilog. We did this by creating a top level module that will take a pixel that is on the screen and move it to the direction desired based off of what key you have pressed on the FPGA 

Next we implemented the boundary conditions where the pixel will fall until it come into contact with a color "red"