# Objects

[ incomplete ]

## Selection and Object Management
### create_object(name, col)
Created an empty object with the appropriate `name`. If `col` is provided, it will link the new object to that collection, otherwise it will link it to the active collection. Returns a reference to the newly created object.

### copy_object(tocopy, col)
Copies the provided `tocopy` object and places the new copy in the `col` collection. If the destination collection is not provided then it will put the new copy in the selected collection.

Convenience functions:
* duplicate_objects(tocopy, col)

### get_active_object()
Returns a reference to the active object in the scene. This is the equivalent of calling `bpy.context.active_object`.

Convenience functions:
* active_object()
* get_selected_object()
* selected_object()
* ao()
* so()

### get_selected_objects()
Returns a list of all selected objects, contained within `bpy.context.selected_objects`.

### get_all_objects()
Returns a list of all objects in the file, provided by `bpy.data.objects`.

Convenience functions:
* get_list_of_objects

### select_object(ref, make_active)
Takes the provided `ref` object and makes sure it is selected. If `make_active` is given `True`, then the object being selected will be made the actively selected object.

### select_all_objects(col)
Selects all objects in the scene. If `col` collection is provided, then it will only select the objects contained inside of that collection.

### deselect_object(ref)
Deselects the provided `ref` object.

### deselect_all_objects()
Deselects every object that is currently selected.

### delete_selected_objects()
Deletes all objects that are selected, the equivalent of calling `bpy.ops.object.delete()`.

### delete_object(ref)
Deletes the provided `ref` object.

### delete_objects(objlist)
Takes a list of objects (`objlist`), deletes all of them.

### instance_object(ref, newname, col)
Creates an instance of the `ref` object, gives it the name `newname` and moves it to the `col` collection (if provided).

### get_object(ref)
Get the `ref` object (expecting a string) and return a reference to it.

Convenience functions:
- get_obj(ref)

### object_exists(ref)
Returns a true or false value depending on if the `ref` object exists.

### rename_object(obj, newname)
Renames the `obj` object to `newname`.