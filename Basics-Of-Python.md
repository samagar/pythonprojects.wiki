[Classes](#classes)
## Classes
Classes are the foundation of object-oriented programming.
Classes represent real-world things you want to model in your programs: for example dogs, cars, and robots. 

You use a class to make objects, which are specific instances of dogs, cars,and robotsClasses can inherit from each other – you can write a class that extends the functionality of an existing class. 
This allows you to code efficiently for a wide variety of situations

### Naming Conventions
In Python class names are written in CamelCase.
Object names are written in lowercase with underscores. 
Modules that contain classes should still be named in lowercase with underscores

''' Creating & Using classes '''
Create class, Define Attributes and Methods.

class Car():
-Init is constructor in python. 
-Newly created object is passed to initialize variables
-Variables = attributes in class
-Self passes copy of object 
   def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year
        self.fuel_capacity = 15
        self.fuel_level = 0
    
# Class behaviour is in functions = methods in class
    def fill_tank(self):
        self.fuel_level = self.fuel_capacity
        print("Fuel tank is full.")
    def drive(self):
        print("The car is moving.")
# Creating an object from a class
my_car = Car('audi', 'a4', 2016)
# Accessing attribute values
print(my_car.make)
print(my_car.model)
print(my_car.year)
# Calling methods
my_car.fill_tank()
my_car.drive()
# Creating multiple objects
my_car = Car('audi', 'a4', 2016)
my_old_car = Car('subaru', 'outback', 2013)
my_truck = Car('toyota', 'tacoma', 2010)
audi
a4
2016
Fuel tank is full.
The car is moving.
In [3]:
''' Modifying attributes '''
# You can modify an attribute's value directly, or you can write methods 
# that manage updating values more carefully.
class car():
    def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year
        self.fuel_capacity = 15
        self.fuel_level = 0
    
# Writing a method to update an attribute's value
    def update_fuel_level(self, new_level):
        if new_level <= self.fuel_capacity:
            self.fuel_level = new_level
            print("Fuel Updated", self.fuel_level)
        else:
            print("The tank can't hold that much!")
# Writing a method to increment an attribute's value
    def add_fuel(self, amount):
        if (self.fuel_level + amount <= self.fuel_capacity):
            self.fuel_level += amount
            print("Added fuel.", self.fuel_level)
        else:
            print("The tank won't hold that much.")
            
    def drive(self):
        print("The car is moving.")
new_car = car("Honda","sedan","2015")
# Modify attribute directly
new_car.fuel_level = 11
print(new_car.fuel_level)
# Modify attribute using methods
new_car.update_fuel_level(12)
new_car.add_fuel(3)
11
Fuel Updated 12
Added fuel. 15
In [4]:
''' Class Inheritance '''
# When one class inherits from another, it automatically takes on 
# all the attributes and methods of the parent class. 
# The child class is free to introduce new attributes and methods, and override
# attributes and methods of the parent class.
# Electric car inherits class Car
class ElectricCar(Car): 
    def __init__(self, make, model, year):
        # Initialize electic car
        super().__init__(make, model, year)
        self.battery_size = 70
        self.charge_level = 0
        
    def charge(self):
        self.charge_level = 100
        print("The vehicle is fully charged.")
        
    def fill_tank(self):
        print("This car has no fuel tank")
# Using child methods and parent methods
my_ecar = ElectricCar('honda','sedan', 2016)
my_ecar1 = ElectricCar('Audi','Coupe', 2018)
my_ecar.charge()
my_ecar.drive()
my_ecar1.charge()
my_ecar1.drive()
my_ecar1.fill_tank()
The vehicle is fully charged.
The car is moving.
The vehicle is fully charged.
The car is moving.
This car has no fuel tank
In [5]:
''' Instance as Attributes '''
# A Battery class
class Battery():
    """A battery for an electric car."""
    def __init__(self, size=70):
        """Initialize battery attributes."""
        # Capacity in kWh, charge level in %.
        self.size = size
        self.charge_level = 0
    def get_range(self):
        """Return the battery's range."""
        if self.size == 70:
            return 240
        elif self.size == 85:
            return 270
# Using an instance as an attribute
class ElectricCar(Car):
    def __init__(self, make, model, year):
        """Initialize an electric car."""
        super().__init__(make, model, year)
        # Attribute specific to electric cars.
        self.battery = Battery(85)
 
    def charge(self):
        """Fully charge the vehicle."""
        self.battery.charge_level = 100
        print("The vehicle is fully charged.")
# Using the instance
my_ecar = ElectricCar('tesla', 'model x', 2016)
my_ecar.charge()
print(my_ecar.battery.get_range())
my_ecar.drive()
The vehicle is fully charged.
270
The car is moving.
In [6]:
''' Importing Classes - Modules '''
# Store common classes as separate modules and import as you need it.
# Module - "MyModule"-Saved as a file with Car and Electric Car class.
from MyModule import car, ElectricCar
my_beetle = car('volkswagen', 'beetle', 2016)
my_beetle.drive()
my_tesla = ElectricCar('tesla', 'model s',2016)
my_tesla.charge()
my_tesla.fill_tank()
my_tesla.drive()
The car is moving.
The vehicle is fully charged.
This car has no fuel tank
The car is moving.
In [ ]:
 