# AiiDAlab widget development guide

This wiki page is for collecting tips and rules in order to develop robust and generic UI widgets implemented in using `ipywidgets` library.
The page is organized by the cases and examples.

## Good to follow rules

### Use `dlink` v.s. `observe`

(upcoming)

### Define a trait or use property?

When implementing a widget, it is *NOT* encouraged to define the attribute in the `__init__` method and use for outside the class with access to the attribute with dot access.
Every attribute that can be accessed by another object, should be exposed as a trait or a property.

:no_entry_sign: DO NOT:

```python
class MyWidget(ipw.VBox):
    def __init__(self):
        self.a = 0

w = MyWidget()
print(f"The value a of widget is: {w.a}")
```

:heavy_check_mark: DO (using the property to expose the interface):

```python
class MyWidget(ipw.VBox):
    def __init__(self):
        self._a = 0
    
    @property
    def a(self):
        return self._a

w = MyWidget()
print(f"The value a of widget is: {w.a}")
```

:heavy_check_mark: DO (using trait to expose the interface):

```python
class MyWidget(ipw.VBox):
    
    a = traitlets.Int()
    def __init__(self):
        self.a = 0

w = MyWidget()
print(f"The value a of widget is: {w.a}")
```

Then it comes with the question of when we use the property for attribute and when to use the trait as an interface.
The rule is *only use trait when needed*. The trait can serve as the interface that triggers the callback of the widget it is the functionality that cannot be easily fulfilled by defining the property. 

### Set default values for sub-widget after widget initialization

The rule is implemented for the widget that is constructed from sub-widgets and when the sub-widgets value can be changed by the operations (e.g. callbacks).

:no_entry_sign: DO NOT:

```python
class MyWidget(ipw.VBox):
    
    a = traitlets.Float()
    def __init__(self):
        self.sub_widget1 = ipw.IntSlider(value=78, description='Slider 1')
        self.sub_widget2 = ipw.Text(value='Hello World!', description='Text 1') 
        self.a = 0

        reset_button = ipw.Button(description='Reset')
        reset_button.on_click(self.reset)

        super().__init__(children=[self.sub_widget1, self.sub_widget2, reset_button])

    def reset(self):
        self.sub_widget1.value = 78
        self.sub_widget2.value = 'Hello World!'
        self.a = 0
```

Potential issues:
- The default value is set in two places in both the sub-widgets (or the trait) are created and in the `reset` callback function. 
- The trait value is changed in two places and may trigger callbacks that rely on the change and cause unexpected race conditions.

:heavy_check_mark: DO

```python
class MyWidget(ipw.VBox):
    
    a = traitlets.Float()
    def __init__(self):
        self.sub_widget1 = ipw.IntSlider(description='Slider 1')
        self.sub_widget2 = ipw.Text(description='Text 1') 

        reset_button = ipw.Button(description='Reset')
        reset_button.on_click(self.reset)

        super().__init__(children=[self.sub_widget1, self.sub_widget2, reset_button])
     
        # call reset to set the value for the sub-widgets
        self.reset()

    def reset(self):
        self.sub_widget1.value = 78
        self.sub_widget2.value = 'Hello World!'
        self.a = 0
```

Advantages:
- The default value is changed in one place in the `reset` callback function.

## Tips

### Trigger callback for mutable type trait

(upcoming)