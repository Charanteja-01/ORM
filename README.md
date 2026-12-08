# Ex02 Django ORM Web Application
# Date:
# AIM
To develop a Django application to store and retrieve data from a bank loan database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 cars

# PROGRAM

### 1. models.py

```python
from django.db import models

class Food(models.Model):
    name = models.CharField(max_length=100)
    category = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    quantity = models.IntegerField()

    def __str__(self):
        return self.name
```

### 2. admin.py

```python
from django.contrib import admin
from .models import Food

class FoodAdmin(admin.ModelAdmin):
    list_display = ('name', 'category', 'price', 'quantity')

admin.site.register(Food, FoodAdmin)
admin.site.site_header = "Swiggy Food Management"
admin.site.site_title = "Swiggy Admin"
admin.site.index_title = "Welcome to Swiggy"
```


# OUTPUT

<img width="1528" height="598" alt="image" src="https://github.com/user-attachments/assets/b6766614-e5ac-4f71-b7ee-01738ddd13f0" />


# RESULT
Thus the program for creating a database using ORM hass been executed successfully
