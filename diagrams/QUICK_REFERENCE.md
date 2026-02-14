# PlantUML Quick Reference

## 🎨 Common PlantUML Syntax

### Entity Relationship Diagram

```plantuml
@startuml
entity "TableName" as table {
  primary_key(id: INT)
  --
  field1: VARCHAR
  field2: INT
}

table1 ||--o{ table2 : "relationship"
@enduml
```

### Class Diagram

```plantuml
@startuml
class ClassName {
  - privateField: type
  + publicField: type
  --
  + publicMethod(): returnType
  - privateMethod(): returnType
}

ClassA --|> ClassB : inheritance
ClassA --* ClassB : composition
ClassA --o ClassB : aggregation
ClassA --> ClassB : association
ClassA ..> ClassB : dependency
@enduml
```

### Sequence Diagram

```plantuml
@startuml
actor User
participant "System" as sys
database "DB" as db

User -> sys: request
activate sys
sys -> db: query
activate db
db --> sys: result
deactivate db
sys --> User: response
deactivate sys
@enduml
```

### Use Case Diagram

```plantuml
@startuml
actor User
actor Admin

rectangle System {
  usecase "Use Case 1" as UC1
  usecase "Use Case 2" as UC2
}

User --> UC1
Admin --> UC2
UC1 ..> UC2 : <<include>>
@enduml
```

### Activity Diagram

```plantuml
@startuml
start
:Activity 1;
if (condition?) then (yes)
  :Activity 2;
else (no)
  :Activity 3;
endif
stop
@enduml
```

### State Diagram

```plantuml
@startuml
[*] --> State1
State1 --> State2 : event
State2 --> [*]

state State1 {
  [*] --> SubState1
  SubState1 --> SubState2
}
@enduml
```

## 🎯 VS Code Shortcuts

| Action                 | Shortcut                                            |
| ---------------------- | --------------------------------------------------- |
| Preview diagram        | `Alt + D`                                           |
| Export current diagram | `Ctrl + Shift + P` → "PlantUML: Export"             |
| Export all diagrams    | `Ctrl + Shift + P` → "PlantUML: Export Workspace"   |
| Preview in browser     | `Ctrl + Shift + P` → "PlantUML: Preview in Browser" |

## 🖼️ Export Commands

```bash
# Export single file to PNG
plantuml diagram.puml

# Export to specific format
plantuml diagram.puml -tsvg
plantuml diagram.puml -tpdf
plantuml diagram.puml -teps

# Export all files in directory
plantuml *.puml

# Export to specific output directory
plantuml *.puml -o output/

# Export with specific DPI
plantuml diagram.puml -DPLANTUML_LIMIT_SIZE=8192
```

## 🎨 Styling

### Colors

```plantuml
' Predefined colors
#Red, #Blue, #Green, #Yellow, #Orange, #Purple

' Hex colors
#FF0000, #00FF00, #0000FF

' RGB colors
#[255,0,0]

' Named colors
AliceBlue, AntiqueWhite, Aqua, etc.
```

### Skinparam

```plantuml
@startuml
skinparam backgroundColor #EEEBDC
skinparam handwritten true
skinparam class {
  BackgroundColor PaleGreen
  ArrowColor SeaGreen
  BorderColor SpringGreen
}
@enduml
```

### Themes

```plantuml
@startuml
!theme cerulean
' or
!theme bluegray
!theme plain
!theme sketchy
@enduml
```

## 📐 Layout

```plantuml
' Left to right
left to right direction

' Top to bottom (default)
top to bottom direction

' Hide elements
hide members
hide methods
hide circle
hide stereotype

' Show only specific elements
show fields
show methods
```

## 🔤 Text Formatting

```plantuml
' Bold
<b>bold text</b>

' Italic
<i>italic text</i>

' Underline
<u>underlined text</u>

' Strike
<s>strikethrough text</s>

' Color
<color:red>red text</color>

' Size
<size:18>large text</size>

' Font
<font:courier>monospace text</font>
```

## 📝 Notes

```plantuml
' Note on element
note left of ClassName
  This is a note
end note

' Floating note
note "This is a floating note" as N1

' Note on link
ClassA --> ClassB
note on link
  This is a note on the link
end note
```

## 🔗 Links & References

```plantuml
' Hyperlink
[[http://example.com Link text]]

' Internal reference
[[#anchor Anchor text]]

' Tooltip
ClassA : field [[http://example.com{tooltip text}]]
```

## 📦 Includes & Imports

```plantuml
' Include external file
!include path/to/file.puml

' Include from URL
!include https://example.com/file.puml

' Include standard library
!include <C4/C4_Container>
```

## 🎭 Icons & Sprites

```plantuml
' Use icon font
!define ICONURL https://raw.githubusercontent.com/tupadr3/plantuml-icon-font-sprites/v2.4.0
!include ICONURL/common.puml
!include ICONURL/devicons2/react.puml

' Use sprite
DEV2_REACT(react,React,component)
```

## 🔍 Debugging

```plantuml
' Show debug info
!pragma debug true

' Limit size
!pragma PLANTUML_LIMIT_SIZE 8192

' Set DPI
scale 2
```

## 📊 Useful Patterns

### Conditional Compilation

```plantuml
!if %variable%=="value"
  ' Include this
!else
  ' Include that
!endif
```

### Variables

```plantuml
!$var = "value"
!$number = 42

' Use variable
title $var
```

### Functions

```plantuml
!function $double($x)
  !return $x * 2
!endfunction

' Use function
note right: $double(5)
```

## 🌐 Online Resources

- **Official Site:** https://plantuml.com/
- **Online Editor:** http://www.plantuml.com/plantuml/uml/
- **Real World Examples:** https://real-world-plantuml.com/
- **Icon Library:** https://github.com/tupadr3/plantuml-icon-font-sprites
- **C4 Model:** https://github.com/plantuml-stdlib/C4-PlantUML

## 💡 Tips & Tricks

1. **Use aliases** for long names: `class "VeryLongClassName" as VLC`
2. **Group related elements** with packages or rectangles
3. **Use colors** to highlight important elements
4. **Add notes** to explain complex parts
5. **Keep diagrams simple** - split complex diagrams into multiple files
6. **Use consistent naming** across all diagrams
7. **Version control** your diagrams with git
8. **Export to SVG** for scalable documentation
9. **Use themes** for consistent styling
10. **Test rendering** before committing

## 🐛 Common Issues

### Diagram too large

```plantuml
!pragma PLANTUML_LIMIT_SIZE 16384
scale 0.5
```

### Text overlapping

```plantuml
skinparam nodesep 100
skinparam ranksep 100
```

### Arrow crossing

```plantuml
' Use hidden arrows to adjust layout
ClassA -[hidden]-> ClassB
```

### Font issues

```plantuml
skinparam defaultFontName Arial
skinparam defaultFontSize 12
```

## 📚 Cheat Sheet

| Element     | Syntax                |
| ----------- | --------------------- | ---- |
| Class       | `class ClassName`     |
| Interface   | `interface IName`     |
| Abstract    | `abstract class Name` |
| Enum        | `enum EnumName`       |
| Package     | `package "name" {}`   |
| Note        | `note left: text`     |
| Inheritance | `A --                 | > B` |
| Composition | `A --* B`             |
| Aggregation | `A --o B`             |
| Association | `A --> B`             |
| Dependency  | `A ..> B`             |

---

**Need more help?** Check the [official documentation](https://plantuml.com/)!
