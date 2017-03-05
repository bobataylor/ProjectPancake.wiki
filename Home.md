<h1>Project Pancake </h1>
<p>Created by: Cameron Taylor, Danny Aromando, Ryan Weiper, and Omar Ouenniche</p>

<h2>About</h2>
<p>This project was created at the Make OHI/O Makeathon 2017.</p>
<p>
Project Pancake is out attempt at a pancake printer. The goal was have the user draw whatever shape they wanted for their pancake, upload it to an Arduino, and have the printer handle the rest (Pancake batter not included).</p>

<h2>Parts List</h2>
<table>
    <th>Part</th><th>Quantity</th><th>Price</th><th>Total</th>
    <tr><td><a href="https://www.amazon.com/gp/product/B00PNEQI7W/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1">Stepper Motor Nema 17</a></td><td>2</td><td>$12.99</td><td>$25.98</td></tr>
    <tr><td><a href="https://www.amazon.com/gp/product/B01GJJGRF2/ref=oh_aui_detailpage_o00_s01?ie=UTF8&psc=1">StepStick Stepper Motor Drivers</a></td><td>1</td><td>$9.99</td><td>$9.99</td></tr>
    <tr><td><a href="https://store-usa.arduino.cc/products/a000066?utm_source=redirects&utm_medium=store.arduino.cc&utm_campaign=303_Redirects">Arduino Uno</a></td><td>1</td><td>$24.95</td><td>$24.95</td></tr>
    <tr><td><a href="https://store-usa.arduino.cc/products/A000065?utm_source=redirects&utm_medium=store.arduino.cc&utm_campaign=303_Redirects">Arduino Wireless SD Shield</a></td><td>1</td><td>$17.49</td><td>$17.49</td></tr>
    <tr><td><a href="https://www.amazon.com/gp/product/B01MY9UKSJ/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1">Timing Belt and Pulleys</a></td><td>2</td><td>$19.88</td><td>$19.88</td></tr>
    <tr><td><a href="https://www.amazon.com/gp/product/B013DI05HI/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1">150mL Syringe</a></td><td>1</td><td>$9.99</td><td>$9.99</td></tr>
    
</table>

<h2>Known Issues</h2>
The largest issue with this design is the lack of a proper frame for carrying the print head. Given more time and better resources a better implementation would be easy.

There is an unsolved issue with the motor drivers (potentially) where one of the motors refuses to change direction and there is some bleed over from the signal to the other motor. We have not had the time to pursue the issue or find any solutions yet. We recommend using a breadboard and carefully laying out the wires and testing before doing any sort of soldering.

<h2>Acknowledgements</h2>