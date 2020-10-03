# Objects

[ incomplete ]

## Selection and Object Management
### create_object(name, collection)
Created an empty object with the appropriate `name`. If `collection` is provided, it will link the new object to that collection, otherwise it will link it to the active collection. Returns a reference to the newly created object.

### copy_object(object, collection)
Copies the provided `object` and places the new copy in the `collection`. If the destination collection is not provided then it will put the new copy in the selected collection.

### get_active_object()
Returns a reference to the active object in the scene. This is the equivalent of calling `bpy.context.active_object`.

Convenience functions:
* active_object()
* get_selected_object()
* selected_object()
* ao()
* so()

### get_selected_objects
Returns a list of all selected objects, contained within `bpy.context.selected_objects`.

### get_all_objects()
Returns a list of all objects in the file, provided by `bpy.data.objects`.

Convenience functions:
* get_list_of_objects

### select_object(object, make_active)
Takes the provided `object` and makes sure it is selected. If `make_active` is given `True`, then the object being selected will be made the actively selected object.

### select_all_objects(collection)
Selects all objects in the scene. If `collection` is provided, then it will only select the objects contained inside of that collection.

### deselect_object(object)
Deselects the provided object.