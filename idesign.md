This page describes all interaction possibilites for the drawboard:

# Modes: 

- Selection Mode, allows manipulating existing elements
- Deletion Mode, allows removing existing Objects
- Line Mode, only allows creating new lines
- Circle Mode, only allows creating new circles
- Image Mode, only allows creating new Images 
- Text Mode, only allows creating new Texts
- Group Mode, group and de-group Elements

# Line Mode:
New lines are created by drag and drop
- mousedown  => set line start position
- mouseup    => set line end position
- mousemove  => let line follow mouseposition 

Line attributes such as style, color width are read from the tools panel after line end position was determined. 

# Circle/Ellipse Mode:

New circles are created by drag and drop. We create circles by drawing a square first
- mousedown  => set square bottom left corner
- mouseup    => set square top right corner
- mousemove  => let top right corner follow mouseposition 

Having the position of both corners, we can set the center of the circle as 
the point at the center of the line connecting both corners. 

The x radius equals square x length. 

The y radius equals sqaure y length.

Ellipse attributes such as style, color width are read from the tools panel after line end position was determined. 

# Selection Mode:

Objects can be manipulated in the following ways:
- Drag
- Rotate 
- Resize
- Restyle

Every Object has Action Spots. Once Selected the Spots will be shown on the Object.Also there will be one rotation spot for rotating the object

Dragging the Spots will resize the Object

Dragging the Object while selected, will move it

Dragging the Rotating Spot will rotate the Object

While selected, Objects can be restyled

# Deletion Mode

Selecting Objects will delete them

# Group Mode
Group Mode allows Selecting Multiple Elements, which will be highlighted.
It comes wih two Buttons: Group Elements and remove Group.

Group Elements: All selected Elements will be added to a group Element g.
Groups can be nested.

remove Group: All selected Elements will be removed from their group by removing the outer group Element

### Interaction in Group mode

When selecting an Element belonging to a group,  the whole group will be highlighted.

This is done by creating a Square containing all Elements of the group.

The square contains 8 Points to resize the group in any direction.
A ninth point is added in the center for rotation.

The group can be moved by dragging any element within the group.
When selecting an Element within the group, while the group is selected,
The Element or group below will be selected instead, allowing the same interaction.

Only one Selection per group layer is possible. Deselecting the upper layer, will remove the selection
of all inner layer