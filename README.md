# class2
#Hierarchical inheritance
class Vehicle:
    def info(self):
        print("Thise is Vehicle")

class Car(Vehicle):
    def car_info(salf, name):
        print("Car name is:", name)

class Truck(Vehicle):
    def truck_info(self, name):
        print("Truck name is:", name)

#driver code
obj1 = Car()
obj1.info()
obj1.car_info('hehe')

obj2 = Truck()
obj2.info()
obj2.truck_info('Ford')
