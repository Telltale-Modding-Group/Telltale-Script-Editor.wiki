The Telltale Tool contains many GUI methods & classes. Here are a few essentials you should keep in your toolkit!

# Dialog Boxes
The humble Dialog Box - a simple, yet crucial, part of almost every user interface. The Telltale Tool has two known types of dialog boxes, and thankfully, they're both very easy to implement!

## Dialog Box - Okay

Displays some text along with a button to acknowledge it. That's literally it - nothing fancy here.

### Example
`DialogBox_Okay("This is a Dialog Box!")`

The above code produces the following result:

![Dialog Box - Okay](https://raw.githubusercontent.com/droyti/droyti.github.io/master/screenshots/dialog.png)

## Dialog Box - Yes / No

A dialog box that includes two buttons. The button the user clicks is returned as a boolean.

### Example

```
local dialogResult = DialogBox_YesNo("Are you sure you want to do that?")
if dialogResult then
  --If the user clicks yes, dialogResult will return true.
  DialogBox_Okay("You clicked yes!")
end
```

The above code produces the following result:

![Dialog Box - Yes / No](https://raw.githubusercontent.com/droyti/droyti.github.io/master/screenshots/areyousure.png)