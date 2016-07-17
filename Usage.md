PopupDialog is a subclass of UIViewController and as such can be presented modally on any view controller.
It comes with two initializers, a generic one that allows you to pass in a custom view controller and a "convenience" initializer. The convenience initializer creates a standard dialog that can contain an image, title and a message.

# Initializers

### Generic Initializer

```swift
public init(viewController: T
            transitionStyle: PopupDialogTransitionStyle = .BounceUp,
            buttonAlignment: UILayoutConstraintAxis = .Vertical)
```

This initializer takes a custom view controller and adds its' view to the top of the popup dialog. You can also add buttons below your custom view controller just as with UIAlertController.

### Convenience Initializer

```swift
public init(title: String?,
            message: String?,
            image: UIImage? = nil,
            transitionStyle: PopupDialogTransitionStyle = .BounceUp,
            buttonAlignment: UILayoutConstraintAxis = .Vertical)
```

This initializer provides a standard layout. Title, message and image are optional, so if you omit either of those, they will not be displayed.

If you provide an image it will be pinned to the top/left/right of the dialog. The ratio of the image will be used to set the height of the image view, so no distortion will occur.

### Transition Style

Up to now, PopupDialog features the following transition animations

- `.BounceUp`:   Dialog bounces in from bottom and is dismissed to bottom
- `.BounceDown`: Dialog bounces in from top and is dismissed to top
- `.ZoomIn`:     Dialog zooms in and is dismissed by zooming out
- `.FadeIn`:     Dialog fades in and is dismissed by fading out

### Button alignment

Buttons can be aligned either `.Horizontal` or `.Vertical`, with the latter being the default. Please note distributing buttons horizontally might not be a good idea if you have more than two buttons.

- `.Vertical`: 
- `.Horizontal`:

# Buttons

### Default buttons

PopupDialog comes with three predefined buttons: `CancelButton`, `DefaultButton` and `DestructiveButton`. These resemble the style attribute of `UIAlertAction`. Buttons take only one single parameter, the title.

```swift
CancelButton(title: String)
DefaultButton(title: String)
DestructiveButton(title: String)
```

Moreover, you can create a custom button by subclassing `PopupDialogButton`. See examples for a simple example.

### Adding buttons to the dialog

You can add buttons to a popup dialog with two methods:

```swift
public func addButton(button: PopupDialogButton)
public func addButtons(buttons: [PopupDialogButton])
```

# Presenting a popup dialog

As mentioned above, PopupDialog is a subclass of UIViewController and can be easily presented

```swift
presentViewController(popup, animated: true, completion: nil)
```