# UiCursorBus: UiCursorBus, IncrementVisibleCounter, DecrementVisibleCounter, IsUiCursorVisible, SetUiCursor, GetUiCursorPosition

<a id="source-uicursorbus"></a> <a id="source-uicursorbus-1"></a> <a id="source-incrementvisiblecounter"></a> <a id="source-decrementvisiblecounter"></a> <a id="source-isuicursorvisible"></a> <a id="source-setuicursor"></a> <a id="source-getuicursorposition"></a>

The `UiCursorBus` holds the routines for working with the cursor in the game UI.

### IncrementVisibleCounter

Raises the UI cursor's visible counter. Pair this with a matching call to `DecrementVisibleCounter`.

**Syntax**

```
void IncrementVisibleCounter()
```

### DecrementVisibleCounter

Lowers the UI cursor's visible counter. Pair this with a matching call to `IncrementVisibleCounter`.

**Syntax**

```
void DecrementVisibleCounter()
```

### IsUiCursorVisible

Reports whether the UI cursor is shown at the moment.

**Syntax**

```
bool IsUiCursorVisible()
```

### SetUiCursor

Chooses the image used for the UI cursor.

**Syntax**

```
void SetUiCursor(const char* cursorImagePath) 
```

### GetUiCursorPosition

Hands back the UI cursor's position, in pixels, measured from the top left corner of the UI overlay viewport.

**Syntax**

```
AZ::Vector2 GetUiCursorPosition()
```
