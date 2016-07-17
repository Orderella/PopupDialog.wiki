The following examples can be found in the example project of PopupDialog

## Default popup dialog

This example creates a popup dialog with the standard view.

```swift
// Prepare the popup assets
let title = "THIS IS THE CUTE CAT DIALOG"
let message = "The above image shows a cute little christmas kitten, in case you don't know kitten. Or Santa. So, what to do next?"
let image = UIImage(named: "santa_cat")

// Create the dialog
let popup = PopupDialog(title: title, message: message, image: image)

// Create first button
let buttonOne = CancelButton(title: "CANCEL CAT") {
    self.kittenLabel.text = "You canceled the cat. Whatever that means..."
}

// Create second button
let buttonTwo = DefaultButton(title: "PLAY WITH CAT") {
    self.kittenLabel.text = "Phew, that was exhausting!"
}

// Create third button
let buttonThree = DefaultButton(title: "PET CAT") {
    self.kittenLabel.text = "The cat purrs happily :)"
}

// Add buttons to dialog
popup.addButtons([buttonOne, buttonTwo, buttonThree])

// Present dialog
self.presentViewController(popup, animated: true, completion: nil)
```

## Default popup dialog (without image)

```swift
// Prepare the popup
let title = "Where's the kitten?".uppercaseString
let message = "It seems there is no kitten in this dialog.\nHave you seen it anywhere?"

// Create the dialog
let popup = PopupDialog(title: title, message: message, transitionStyle: .ZoomIn, buttonAlignment: .Horizontal)

// Create first button
let buttonOne = CancelButton(title: "NO") {
    self.kittenLabel.text = "Oh noes :("
}

// Create second button
let buttonTwo = DefaultButton(title: "YES") {
    self.kittenLabel.text = "Ah! It's in the other dialog, isn't it?"
}

// Add buttons to dialog
popup.addButtons([buttonOne, buttonTwo])

// Present dialog
self.presentViewController(popup, animated: true, completion: nil)
```

## Custom view controller

This example instantiates a view controller with the corresponding nib. 

```swift
// Create a custom view controller
let ratingVC = RatingViewController(nibName: "RatingViewController", bundle: nil)

// Create the dialog
let popup = PopupDialog(viewController: ratingVC, transitionStyle: .BounceDown, buttonAlignment: .Horizontal)

// Create cancel button
let buttonOne = CancelButton(title: "CANCEL") {}

// Create rate button
let buttonTwo = DefaultButton(title: "RATE") {
    self.label.text = "You rated \(ratingVC.cosmosStarRating.rating) stars"
}

// Add buttons to dialog
popup.addButtons([buttonOne, buttonTwo])

// Present dialog
presentViewController(popup, animated: true, completion: nil)
```