# Duplicate Spec Use Case

This is a Use Case for the **Pull Up Postcondition** Java Contract Refactoring. Before this is applied an Extract Super Class Java Refactoring is used to create an intermediate super class. 

## Initial Condition

Currently a Manufacturing Application supports multiple `Vehicle` types. All `Vehicle`s provide the method 'wheels' to provide an array of `Wheel`s used by the `Vehicle`. 

![](/raw-attachment/wiki/RefactoringDuplicateSpecUseCase/DuplicateSpec.png)
    
    /**
     * Abstract class for all Vehicles. (Using an abstract class so I can
     * write the contracts inline).
     */
    abstract class Vehicle {
        /**
         * @returns the number of wheels of the vehicle.
         */
        @Pure public Wheel [] wheels() {
            JC.ensures(JC.<Integer>result() >= 0);
    
            JC.assertTrue(false); // Abstract method
            return null;
        }
    }
    
    /**
     * Hovercrafts are Vehicles with no wheels. 
     */
    class Hovercraft extends Vehicle {
        /**
         * @returns the number of wheels of the vehicle.
         */
        @Pure public Wheel [] wheels() {
            JC.ensures(JC.<Integer>result() >= 0);
    
            return new Wheel[0];
        }
    }
    
    /**
     * Motorcycles are Vehicles with two wheels. 
     */
    class Motorcycle extends Vehicle {
        @Pure public Wheel [] wheels() {
            JC.ensures(JC.<Wheel[]>result().length == 2);
    
            return new Wheel[] { new SmallWheel(), new SmallWheel() };
        }
    }
    
    /**
     * Cars are small Vehicles with four wheels. 
     */
    class Car extends Vehicle {
        @Pure public Wheel [] wheels() {
            JC.ensures(JC.<Wheel[]>result().length == 4);
    
            return new Wheel[] { new SmallWheel(), new SmallWheel(), new SmallWheel(), new SmallWheel() };
        }
    }
    
    /**
     * Trucks are large vehicles with four wheels.
     */
    class Truck extends Vehicle{
        @Pure public Wheel [] wheels() {
            JC.ensures(JC.<Wheel[]>result().length == 4);
    
            return new Wheel[] { new BigWheel(), new BigWheel(), new BigWheel(), new BigWheel() };
        }
    }
    
    

## Problem

The duplicate postcondition on the `wheel` method of both `Car` and Truck` is regarded as a smell. 

## Solution

  1. In intermediate type `QuadVehicle` is introduced using the extract super class refactoring on 'Car'. This type represents all vehicles with four wheels. 
  2. Then the pull up postcondition refactoring is applied to the postcondition in the 'wheels' method. 
  3. The 'Truck' superclass is changed from 'Vehicle' to 'QuadVehicle?'. 
  4. Static checking highlights the fact that the postcondition in the `wheels` method of `Truck` is redundant, so it is removed. 

## After
    
    
    /**
     * Abstract class for all four wheeled Vehicles.
     */
    abstract class QuadVehicle {
        @Pure public Wheel [] wheels() {
            JC.ensures(JC.<Wheel[]>result().length == 4);
            
            JC.assertTrue(false); // Abstract method
            return null;
        }
    }
    
    /**
     * Cars are small Vehicles with four wheels. 
     */
    class Car extends QuadVehicle {
        @Pure public Wheel [] wheels() {
            return new Wheel[] { new SmallWheel(), new SmallWheel(), new SmallWheel(), new SmallWheel() };
        }
    }
    
    /**
     * Trucks are large vehicles with four wheels.
     */
    class Truck extends QuadVehicle{
        @Pure public Wheel [] wheels() {
            return new Wheel[] { new BigWheel(), new BigWheel(), new BigWheel(), new BigWheel() };
        }
    }
    
