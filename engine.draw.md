# QB64 OpenGL Engine

## engine.draw()

```vb 
SUB engine.draw (m_ref AS _UNSIGNED LONG)
```

- `m_ref` : Object/Mesh handle return by any of engine.create(), engine.create.point(), engine.create.quad(), etc

**Description**

Used to draw object/mesh created by engine.create(), engine.create.point(), engine.create.quad(), etc. It can NOT draw the mesh arrays handle.
It can ONLY be used in engine.main subroutine.

**Example**
```vb
'$INCLUDE:'engine_global.bas'

SCREEN _NEWIMAGE(640, 480, 32) 'create window of 640 x 480 with 32-bit color mode

myRectangle = engine.create.rect(100,100,100,50) 'create our mesh
engine.enable_drawing 'enable drawing
DO
    _LIMIT 1
LOOP

SUB engine.main()
    engine.draw myRectangle 'draw our rectangle :)
END SUB

'$INCLUDE:'engine_method.bas'
```