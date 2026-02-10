## 1. Describe the problem
```
As a Car Mechanic
So I can keep track of my cars
I want to be able to store cars in my Garage
```

## 2. Class/function signature
```python
class Garage():
    # Parameters: None
    # Returns: None
    # Side effects: sets the store property to an empty list
    def __init__(self):
        pass

    # Parameters: car, a string, representing a car eg. 'honda civic'
    # Returns: None
    # Side effects: 
    #   - adds the car to the self.store list
    #   - raises a TypeError if non string value passed in

    def add_car(self, car):
        pass

    # Parameters: None
    # Returns: a list, eg. ['honda civic', 'fiat punto', 'mazda mx-5']
    # Side effects: None
    def list_cars(self):
        pass
```

## 3. Examples
```python
"""
when I instantiate a new Garage
it comes with an empty .store
"""
garage = Garage()

actual == garage.store
expected == []

assert actual == expected

"""
when I add a new car
I can see that new car in the .store
"""
garage = Garage()
garage.add_car('Volvo XC60')

actual = garage.store
expected = ['Volvo XC60']

assert actual == expected

"""
when I have added cars into my garage
I can see a list of them
"""
garage = Garage()
garage.add_car('Mazda mx5')
garage.add_car('Porsche 911')
garage.add_car('Tesla Model 3')

actual = garage.list_cars()
expected = ['Mazda mx5', 'Porsche 911', 'Tesla Model 3']

assert actual == expected

"""
When I try to add non string
Error is thrown
"""
import pytest

garage = Garage()
with pytest.raises(TypeError) as error:
    garage.add_car(5)

actual == str(error.value)
expected == 'Only strings allowed to represent a car'

assert actual == expected
```