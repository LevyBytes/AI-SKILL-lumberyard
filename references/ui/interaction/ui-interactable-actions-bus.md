# UiInteractableActionsBus

<a id="source-uiinteractableactionsbus"></a> <a id="source-gethoverendactionname"></a> <a id="source-gethoverstartactionname"></a> <a id="source-getpressedactionname"></a> <a id="source-getreleasedactionname"></a> <a id="source-sethoverendactionname"></a> <a id="source-sethoverstartactionname"></a> <a id="source-setpressedactionname"></a> <a id="source-setreleasedactionname"></a>

Handles action servicing for the `UiInteractableComponent`.

### GetHoverEndActionName

Gives back the name presently set for the hover end action.

**Syntax**

```
AZStd::string& GetHoverEndActionName()
```

### GetHoverStartActionName

Gives back the name presently set for the hover start action.

**Syntax**

```
AZStd::string& GetHoverStartActionName()
```

### GetPressedActionName

Gives back the name set for the pressed action.

**Syntax**

```
AZStd::string& GetPressedActionName()
```

### GetReleasedActionName

Gives back the name set for the released action.

**Syntax**

```
AZStd::string& GetReleasedActionName()
```

### SetHoverEndActionName

Assigns the name of the hover end action.

**Syntax**

```
SetHoverEndActionName(const AZStd::string& actionName)
```

### SetHoverStartActionName

Assigns the name of the hover start action.

**Syntax**

```
SetHoverStartActionName(const AZStd::string& actionName)
```

### SetPressedActionName

Assigns the name of the pressed action.

**Syntax**

```
SetPressedActionName(const AZStd::string& actionName)
```

### SetReleasedActionName

Assigns the name of the released action.

**Syntax**

```
SetReleasedActionName(const AZStd::string& actionName)
```
