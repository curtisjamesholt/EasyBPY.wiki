# Transformations
[ improvement needed ]
## Multi-Purpose Functions
Multipurpose functions provides a range of features in one command, depending on what argument you provide them. This means the following functions can be used to both **get** and **set** transformation data on objects.

### location(obj, loc)
This function is used to set or get the location of a provided object. 
* If only `obj` is provided, it will return the location of the object.
* If both `obj` and `loc` are provided, then it will set the location of the object to the location provided (expects a list of 3 values for X, Y and Z).
* If only `loc` is provided, then it will set the location of the actively selected object (found with `active_object()`) to the provided location.
* If no arguments are provided, then it will get the location of the actively selected object (found with `active_object()`).

### rotation(obj, rot)
This function is used to set or get the rotation of a provided object.
* If only `obj` is provided, it will return the rotation of the object.
* If both `obj` and `rot` are provided, then it will set the euler rotation of the object to the rotation provided (expects a list of 3 values for X, Y and Z).
* If only `rot` is provided, then it will set the euler rotation of the actively selected object (found with `active_object()`) to the provided rotation.
* If no arguments are provided, then it will get the euler rotation of the actively selected object (found with `active_object()`).

### scale(obj, scale)
* If only `obj` is provided, it will return the scale of the object.
* If both `obj` and `scale` are provided, then it will set the scale of the object to the scale provided (expects a list of 3 values for X, Y and Z).
* If only `scale` is provided, then it will set the scale of the actively selected object (found with `active_object()`) to the provided scale.
* If no arguments are provided, then it will get the scale of the actively selected object (found with `active_object()`).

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
### translate_vector(ref, vec)

### translate_along_axis(ref, val, axis)

Convenience functions:
* move_along_axis(ref, val, axis)

### translate_along_x(ref, val)

Convenience functions:
* move_along_x(ref, val)

### translate_along_y(ref, val)

Convenience functions:
* move_along_y(ref, val)

### translate_along_z(ref, val)

Convenience functions:
* move_along_z(ref, val)

### translate_along_global_x(ref, val)

Convenience functions:
* move_along_global_x(ref, val)

### translate_along_global_y(ref, val)

Convenience functions:
* move_along_global_y(ref, val)

### translate_along_global_z(ref, val)

Convenience functions:
* move_along_global_z(ref, val)

### translate_along_local_x(ref, val)

Convenience functions:
* move_along_local_x(ref, val)

### translate_along_local_y(ref, val)

Convenience functions:
* move_along_local_y(ref, val)

### translate_along_local_z(ref, val)

Convenience functions:
* move_along_local_z(ref, val)

***

## Rotations
### rotate_vector(ref, vec)

### rotate_around_axis(ref, deg, axis, point)

### rotate_around_global_x(ref, deg, point)

### rotate_around_global_y(ref, deg, point)

### rotate_around_global_z(ref, deg, point)

### rotate_around_x(ref, deg, point)

### rotate_around_y(ref, deg, point)

### rotate_around_z(ref, deg, point)

### rotate_around_local_x(ref, deg, point)

### rotate_around_local_y(ref, deg, point)

### rotate_around_local_z(ref, deg, point)

### reverse_rotation_on_euler(rot)

***

## Scaling
### scale_vector(ref, vec)

### scale_uniform(ref, val, point)

### scale_along_axis(ref, factor, axis, point)

### scale_along_x(ref, factor, point)

### scale_along_y(ref, factor, point)

### scale_along_z(ref, factor, point)

### scale_along_local_x(ref, factor, point)

### scale_along_local_y(ref, factor, point)

### scale_along_local_z(ref, factor, point)

### scale_along_global_axis(ref, factor, point)

### scale_along_global_x(ref, factor, point)

### scale_along_global_y(ref, factor, point)

### scale_along_global_z(ref, factor, point)

### scale_perpendicular_to_x(ref, fac, point)

### scale_perpendicular_to_y(ref, fac, point)

### scale_perpendicular_to_z(ref, fac, point)