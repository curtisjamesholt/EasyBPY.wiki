# Animation and Keyframes
[ improvement needed ]
### add_keyframe(path, property, frame)
Adds a new Keyframe at the given frame and returns it. If no frame is provided it uses the current frame.  
Path is the reference to the data that contains the property and property is the name of the property(string).  
To insert a keyframe for the location of the selected object at the current frame:
`add_keyframe(so(),'location')`
### remove_keyframe(keyframe)
Deletes the provided Keyframe