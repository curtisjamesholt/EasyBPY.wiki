# Transformations
[ improvement needed ]
## Multi-Purpose Functions
Multipurpose functions provides a range of features in one command, depending on what argument you provide them. This means the following functions can be used to both **get** and **set** transformation data on objects.

### location(ref = None, loc = None)

This function is used to set or get the location of a provided object. 
* If only `ref` is provided, it will return the location of the object.
* If both `ref` and `loc` are provided, then it will set the location of the object to the location provided (expects a list of 3 values for X, Y and Z).
* If only `loc` is provided, then it will set the location of the actively selected object (found with `active_object()`) to the provided location.
* If no arguments are provided, then it will get the location of the actively selected object (found with `active_object()`).

**Parameters** :
+ **ref** (String Name| Reference) : Object reference
+ **loc** (Vector) : Coordinates of point in global space represented by list of 3 values

**Returns** : None | Vector Location

### rotation(ref = None, rot = None)
This function is used to set or get the rotation of a provided object.
* If only `ref` is provided, it will return the rotation of the object.
* If both `ref` and `rot` are provided, then it will set the euler rotation of the object to the rotation provided (expects a list of 3 values for X, Y and Z).
* If only `rot` is provided, then it will set the euler rotation of the actively selected object (found with `active_object()`) to the provided rotation.
* If no arguments are provided, then it will get the euler rotation of the actively selected object (found with `active_object()`).

**Parameters** :
+ **ref** (String Name| Reference) : Object reference
+ **rot** (Euler) : Euler rotation to be assigned to object 

**Returns** : None | Euler Rotation

### scale(ref = None, scale = None)
* If only `ref` is provided, it will return the scale of the object.
* If both `ref` and `scale` are provided, then it will set the scale of the object to the scale provided (expects a list of 3 values for X, Y and Z).
* If only `scale` is provided, then it will set the scale of the actively selected object (found with `active_object()`) to the provided scale.
* If no arguments are provided, then it will get the scale of the actively selected object (found with `active_object()`).

**Parameters** :
+ **ref** (String Name| Reference) : Object reference
+ **scale** (Vector) : Scaling Vector

**Returns** : None | Vector Scale

***

## Applying Transformations
### apply_location(ref)
Applies the location of the object. The equivalent of calling `bpy.ops.object.transform_apply(location=True, rotation=False, scale=False)`.

### apply_rotation(ref)
Applies the rotation of the object. The equivalent of calling `bpy.ops.object.transform_apply(location=False, rotation=True, scale=False)`.

### apply_scale(ref)
Applies the scale of the object. The equivalent of calling `bpy.ops.object.transform_apply(location=False, rotation=False, scale=True)`.

### apply_all_transforms(ref)
Applies the location, rotation and scale of the object. The equivalent of calling `bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)`.

### apply_rotation_and_scale(ref)
Applies the rotation and scale of the object. The equivalent of calling `bpy.ops.object.transform_apply(location=False, rotation=True, scale=True)`.

***

## Translations
### translate_vector(vec, ref)
Translates objects by given vector in global coordinates

### translate_along_axis(val, axis, ref)
Translates `ref` objects by `val` along global `axis` specified with a list of 3 values.

Convenience functions:
* move_along_axis(val, axis, ref)

### translate_along_x(val, ref)

Convenience functions:
* move_along_x(val, ref)
* translate_along_global_x(val, ref)
* move_along_global_x(val, ref)
* translate_in_x(val, ref)
* move_in_x(val, ref)

### translate_along_y(val, ref)

Convenience functions:
* move_along_y(val, ref)
* translate_along_global_y(val, ref)
* move_along_global_y(val, ref)
* translate_in_y(val, ref)
* move_in_y(val, ref)

### translate_along_z(val, ref)

Convenience functions:
* move_along_z(val, ref)
* translate_along_global_z(val, ref)
* move_along_global_z(val, ref)
* translate_in_z(val, ref)
* move_in_z(val, ref)

### translate_along_local_axis(val, axis, ref)

### translate_along_local_x(val, ref)

Convenience functions:
* move_along_local_x(val, ref)

### translate_along_local_y(val, ref)

Convenience functions:
* move_along_local_y(val, ref)

### translate_along_local_z(val, ref)

Convenience functions:
* move_along_local_z(val, ref)

***

## Rotations
### rotate_vector(vec, ref)

### rotate_around_axis(deg, axis, ref, point)
Rotates `ref` objects by `deg` arounf global `axis` specified with a list of 3 values, about pivot `point`

### rotate_around_global_x(deg, ref, point)

Convenience functions:
* rotate_around_x(deg, ref, point)
* rotate_in_x(deg, ref, point)

### rotate_around_global_y(deg, ref, point)

Convenience functions:
* rotate_around_y(deg, ref, point)
* rotate_in_y(deg, ref, point)

### rotate_around_global_z(deg, ref, point)

Convenience functions:
* rotate_around_z(deg, ref, point)
* rotate_in_z(deg, ref, point)

### rotate_around_local_axis(deg, axis, ref, point)

### rotate_around_local_x(ref, deg, point)

### rotate_around_local_y(ref, deg, point)

### rotate_around_local_z(ref, deg, point)

***

## Scaling
Scaling functions work in local coordinates by default.

### scale_vector(vec, ref)
Scale `ref` objects by `vec` vector (list of 3 vales) in respective local axis

### scale_uniform(val, ref)
Scale `ref` objects uniformly by `val` along in local axes

### scale_along_axis(val, axis, ref, point)
Scale `ref` objects by `vel` local `axis` specified with a list of 3 values, about pivot `point`

### scale_along_x(val, ref, point)

Convenience functions:
* scale_along_local_x(val, ref, point)
* scale_in_x(val, ref, point)

### scale_along_y(val, ref, point)
Convenience functions:
* scale_along_local_x(val, ref, point)
* scale_in_x(val, ref, point)

### scale_along_z(val, ref, point)
Convenience functions:
* scale_along_local_x(val, ref, point)
* scale_in_x(val, ref, point)

### scale_along_global_axis(val, ref, point)

### scale_along_global_x(val, ref, point)

### scale_along_global_y(val, ref, point)

### scale_along_global_z(val, ref, point)

### scale_perpendicular_to_x(val, ref, point)
A behaviour similar to S > Shift + X

### scale_perpendicular_to_y(val, ref, point)
A behaviour similar to S > Shift + Y

### scale_perpendicular_to_z(val, ref, point)
A behaviour similar to S > Shift + Z