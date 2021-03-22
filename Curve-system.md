> ## **UNTESTED LOGIC - MAY NOT BE FUNCTIONAL**

> ## WORK-IN-PROGRESS

Curve system is an experimental QOL element. It offers the possibility of creating bezier curves to be used by object interpolation or camera cutscene.

## Module: Create curve

### When placed anywhere

![](https://user-images.githubusercontent.com/3717860/111946108-25b4aa00-8adb-11eb-9b7a-30003f6ba8b1.png)

A dialog will be opened.

*   Player can choose the name of the curve logic

A persistent new object will be created ("Curve\_F"). It can be moved, deleted or double-clicked to adjust it's attributes.

## Module: Play on curve

Module can be placed only on any entity

### When placed on entity

![](https://user-images.githubusercontent.com/3717860/111946418-bf7c5700-8adb-11eb-8c78-b97313f6c334.png)

_Module can be placed on any object_

A dialog will be opened.

*   Choose the curve to use as path of animation
*   Define the time it takes the object to travel from start to finish

The object on which the module was placed will then proceed to travel on path created by the curve system.

## Context menu

![](https://user-images.githubusercontent.com/3717860/111946702-492c2480-8adc-11eb-97e2-d07bda31321e.png)

### Create new key

Displayed only when hovered or selected objects inherits from "Key\_F" or "Curve\_F".

A persistent new object will be created ("Key\_F"). It can be moved, deleted, copy-pasted or double-clicked to adjust it's attributes.

Every Key\_F object is paired to it's relevant Curve\_F. They can be moved anywhere, but their location is saved relative to their paired Curve\_F. When a paired Curve\_F object is moved, all it's children Key\_F are moved accordingly aswell.

![](https://user-images.githubusercontent.com/3717860/111947118-1cc4d800-8add-11eb-93ea-4b5ec97523a8.png)

Object Key\_F has a special attribute "Key weight" to change it's weight on calculated curve.