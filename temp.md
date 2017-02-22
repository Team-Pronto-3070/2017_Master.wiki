AUTO


import edu.wpi.first.wpilibj.smartdashboard.SmartDashboard;
/* methods:
public void autoC()-drive center
public void autoOutside(int side)-drive from outer start position to outer lift
public void autoOutsideCenter(int side)-drive from outer start position to center

sides: 1=left, 2=right
*/
public class Auto {
	
	// initializes classes
	private Drive drive = new Drive();
	private Shooter shooter = new Shooter();
	private ProntoGyro gyro = new ProntoGyro();
	
	public Auto(Drive drive) {
		// Auto constructor
		this.drive = drive;
	}
	
	// initial distance
	double[] rotations = drive.getDistanceTraveled();
	double initDist = rotations[2]; 
	// Difference in distance
	double diffDist; 
	// initial heading
	double initHeading = gyro.getHeading(); 
	// Flags for if we're turning
	boolean firstTurning = false;
	boolean secondTurning = false;
	
	// Turning distance
	double firstTurn = 0;
	double secondTurn = 0;
	
	// When it's time to shoot
	boolean robotShoot = false;
	
	// Things done during Autonomous
	public void autoSkeleton() {
		autoC();
	}

	public void autoC() {
		// autonomous code for the center to the center gearloading station
		// Drives straight for 5 meters, then stops
		
		// updates distance
		rotations = drive.getDistanceTraveled(); 
		// difference in distance
		diffDist = rotations[2] - initDist; 
		
		// If the robot has not gone 5 feet, drive straight forward
		if (diffDist < 5) {
			drive.driveRobotStraight();
		}
		// If the robot has gone 5 feet, let vision take over
		else {
			// TODO: implement vision here
			drive.drive(0, 0);
		}
	}

	public void autoOutside(int side) {
		// autonomous code for going to an outside gearloader
		// from the same side starting position
		
		// updates distance
		rotations = drive.getDistanceTraveled(); 
		// difference in distance
		diffDist = rotations[2] - initDist; 
		// difference in angle
		double diffAngle = gyro.getHeading()-initHeading; 
		
		// creates a case statement for the value of "side"
		switch(side) {
		// If side = value for right
		case Pronstants.AUTO_SIDE_LEFT: 
			// Set firstTurn to 60
			firstTurn = 60;
			break;
		// If side = value for right
		case Pronstants.AUTO_SIDE_RIGHT: 
			// Set firstTurn to -60
			firstTurn = -60;
			break;
		default:
			break;
		}
		
		// If the robot has not gone 5 feet, drive straight forward
		if (diffDist < 5 && !firstTurning) {
			drive.driveRobotStraight();
			robotShoot = false;
		}
		// If the robot has gone 5 feet and the first turn is not finished
		else if (!drive.turn(initHeading + firstTurn, Pronstants.AUTO_DRIVE_SPEED)) {
			// if so, turn it a number of degrees equal to "firstTurn",
			// reset the distance traveled, and set robotShoot to false
			
			// drive.turn(initHeading + firstTurn, Pronstants.AUTO_DRIVE_SPEED);
			drive.resetDistanceTraveled();
			robotShoot = false;
			firstTurning = true;
		}
		// checks if the first turn has finished
		else if (drive.turn(initHeading + firstTurn, Pronstants.AUTO_DRIVE_SPEED)) {
			// if so, start vision here and set robotShoot to true
			drive.drive(0, 0);
			robotShoot = true;
			// TODO: finish vision and implement here
		}
		
		// checks if robotShoot is true
		if (robotShoot) {
			// if so, start shooting
			shooter.shoot();
		}
		else {
			// If not true, don't shoot
			shooter.stopShooter();
		}
	}

	public void autoOutsideCenter(int side) {
		// autonomous code for a non-center side
		//to the center gearloading station
		
		// updates distance
		rotations = drive.getDistanceTraveled(); 
		// difference in distance
		diffDist = rotations[2] - initDist; 
		// difference in angle
		double diffAngle = gyro.getHeading()-initHeading; 
				
		// creates a case statement for the value of "side"
		switch(side) {
			// checks if side = value for left
			case Pronstants.AUTO_SIDE_LEFT:
				// if so, set firstTurn to 90 and secondTurn to -90
				firstTurn = 90;
				secondTurn = -90;
				break;
			// checks if side = value for right
			case Pronstants.AUTO_SIDE_RIGHT:
				// if so, set firstTurn to -90 and secondTurn to 90
				firstTurn = -90;
				secondTurn = 90;
				break;
			default:
				break;
		}
		
		// checks if the robot has not gone 5 feet
		if (diffDist < 5 && !firstTurning) {
			//if so, drive straight forward
			drive.driveRobotStraight();
		}
		//checks if the robot has gone 5 feet and the first is not finished
		else if (drive.turn(initHeading + firstTurn, Pronstants.AUTO_DRIVE_SPEED) == false && !secondTurning) {
			//if so, turn it an amount of degrees equal to firstTurn
			// and reset the distance traveled
			drive.turn(initHeading + firstTurn, Pronstants.AUTO_DRIVE_SPEED);
			drive.resetDistanceTraveled();
			firstTurning = true;
		}
		//checks if the first turn has finished
		//and the robot has not traveled an additional 2 feet
		else if (rotations[2] < 2 && !secondTurning) {
			//if so, drive the robot straight
			initHeading += firstTurn;
			drive.driveRobotStraight();
		}
		//checks if the robot has traveled an additional 2 feet
		//and the second has not finished
		else if (drive.turn(initHeading + secondTurn, Pronstants.AUTO_DRIVE_SPEED) == false) {
			//if so, turn the robot to face the center gearloader (aka an amount
			// of degrees equal to secondTurn)
			drive.turn(initHeading + secondTurn, Pronstants.AUTO_DRIVE_SPEED);
			drive.resetDistanceTraveled();
			secondTurning = true;
		}
		//checks if the second turn has finished
		else if (drive.turn(initHeading + secondTurn, Pronstants.AUTO_DRIVE_SPEED) == true) {
			drive.drive(0, 0);
			//TODO: implement vision here
		}
	}
//	int counter = 0;
//	 counter ++;
//	 SmartDashboard.putString("DB/String 1", String.format("counter = %d",
//	 counter));
//	 double dashData = SmartDashboard.getNumber("DB/Slider 0", 0.0);
//	 SmartDashboard.putString("DB/String 2", String.format("dashData =
//	 %f", dashData));
//	 return;
	
	public void dummy1() {
		SmartDashboard.putString("DB/String 1", "Almost Got there, boys!");
	}

	public void dummy2() {
		SmartDashboard.putString("DB/String 2", "Diggity dun did it, boys!");
	}
	
	public void dummy3() {
		if (drive.turn(90, Pronstants.AUTO_DRIVE_SPEED) == false) {
			drive.turn(90, Pronstants.AUTO_DRIVE_SPEED);
		}
		else {
			drive.drive(0, 0);
		}
	}

SHOOTER




import com.ctre.CANTalon;

public class Shooter {
	//Defines talons for the shooter
	static CANTalon talHopper = new CANTalon(Pronstants.TALON_SHOOTER_2_PORT);
	static CANTalon talShooter = new CANTalon(Pronstants.TALON_SHOOTER_1_PORT);
	//shooter constructor
//	public Shooter()
//	{
//		//defines the talon variables
//		talS1 = new CANTalon(Pronstants.TALON_SHOOTER_1_PORT);
//		talS2 = new CANTalon(Pronstants.TALON_SHOOTER_2_PORT);
//		//sets a voltage ramp rate on the talons
//		talS1.setVoltageRampRate(Pronstants.RAMP_RATE);
//		talS2.setVoltageRampRate(Pronstants.RAMP_RATE);
//		//sets a current limit on the talons
//		talS1.setCurrentLimit(Pronstants.SHOOT_CURRENT_LIMIT);
//		talS1.setCurrentLimit(Pronstants.SHOOT_CURRENT_LIMIT);
//	}
//	public void checkShootInput(boolean button1, boolean button2) {
//		//maps shooter to joystick buttons
//		//checks if button1 is pressed and button2 is not
//		if (button1 && !button2) {
//			//If true, shoot up
//			talS1.set(Pronstants.AUTO_SHOOT_SPEED);
//			talS2.set(Pronstants.AUTO_SHOOT_SPEED);
//		}
//		//checks if button2 is pressed and button1 is not
//		if (button2 && !button1) {
//			//If true, shoot down
//			talS1.set(-Pronstants.AUTO_SHOOT_SPEED);
//			talS2.set(-Pronstants.AUTO_SHOOT_SPEED);
//		}
//		//checks if button1 and button2 are pressed
//		if (button1 && button2) {
//			//If true, set shooter to 0
//			//This prevents the shooter from trying to go in 2 directions at once
//			talS1.set(0);
//			talS2.set(0);
//		}
//		//In any other case, set shooter to 0
//		else {
//			talS1.set(0);
//			talS2.set(0);
//		}
//	}
	public void stopShooter(){
		talShooter.set(0);
		talHopper.set(0);
	}
	public void shoot(){
		talShooter.set(Pronstants.AUTO_SHOOT_SPEED);
		talHopper.set(Pronstants.AUTO_HOPPER_SPEED);
	}
