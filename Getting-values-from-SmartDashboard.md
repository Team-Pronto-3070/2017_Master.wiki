This code returns a counter that counts the number of times this code has been run, as well as the value from the slider.

counter ++;  
SmartDashboard.putString("DB/String 1", String.format("counter = %d", counter));  
double dashData = SmartDashboard.getNumber("DB/Slider 0", 0.0);  
SmartDashboard.putString("DB/String 2", String.format("dashData = %f", dashData));  
return;  

For more, see this link: http://wpilib.screenstepslive.com/s/4485/m/24192/l/272692?data-resolve-url=true&data-manual-id=24192