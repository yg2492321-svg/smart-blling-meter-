Smart Meter Billing System

A C++ console application that models an electricity smart meter (Meter class) to record cumulative meter readings, validate input using exceptions, and calculate bills across consecutive billing cycles.

Features
Constructors & Dynamic Memory Allocation
Meter(): Default constructor that initializes meterID to 0, n to 0, readings to nullptr, and tariff to 5.0.
Meter(int id, int size): Parameterized constructor that sets meterID and n, initializes tariff to 5.0, dynamically allocates float[n], and zero-initializes all entries.
Constant Tariff Rate
const float tariff is set to 5.0 (Rs. per unit) via constructor initializer lists.
Input Validation with Exceptions (<stdexcept>)
Rejects fewer than 2 readings in main() ("At least two readings are required!").
Rejects n <= 0 when prompted via inputReadings() on a default-constructed Meter ("Invalid number of readings!").
Rejects negative readings ("Negative reading is not allowed!").
Rejects decreasing readings compared to the previous reading ("Reading cannot decrease!").
Billing Cycle Calculation (displayBill())
Computes and prints Opening Reading, Closing Reading, Units Used (closing - opening), and Bill Amount (units * tariff in Rs.) for each cycle from 1 to n - 1.
Resource Cleanup (~Meter())
Releases the dynamically allocated readings array with delete[] readings.
Class Overview (Meter)
Member	Type / Signature	Description
meterID	int	Unique identifier for the meter
n	int	Total number of readings
readings	float*	Dynamically allocated array of cumulative readings
tariff	const float	Fixed rate per unit (5.0)
Meter()	Constructor	Default-initializes fields without allocating readings
Meter(int id, int size)	Constructor	Allocates and zero-initializes readings of length size
inputReadings()	void	Reads and validates cumulative meter readings from std::cin
displayBill()	void	Prints the itemized bill for each billing cycle
~Meter()	Destructor	Frees readings memory
Build & Run

Save your source file (for example, as main.cpp) and compile it with a C++ compiler supporting C++11 or later:

bash
g++ -std=c++11 main.cpp -o smart_meter
./smart_meter

On Windows (MinGW / PowerShell):

powershell
g++ -std=c++11 main.cpp -o smart_meter.exe
.\smart_meter.exe
Example Usage
text
SMART METER BILLING SYSTEM
Enter Meter ID: 101
Enter total number of readings: 3
Parameterized Constructor Called
Enter meter readings:
100
150
220
----- SMART METER BILL -----
Meter ID: 101
Billing Cycle 1
Opening Reading: 100
Closing Reading: 150
Units Used: 50
Bill Amount: Rs. 250
Billing Cycle 2
Opening Reading: 150
Closing Reading: 220
Units Used: 70
Bill Amount: Rs. 350
Destructor Called - Memory Freed
