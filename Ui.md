This page covers the different helper behaviours we have for dealing with Unity's Ui.

# Action on button click

[Simple behaviour](https://github.com/WhateverDevs/Core/blob/master/Runtime/Ui/ActionOnButtonClick.cs) that abstracts
referencing to a Unity button so you can just focus on programming what happens when it is clicked.

# Close game on button click

[A perfect example](https://github.com/WhateverDevs/Core/blob/master/Runtime/Ui/CloseGameOnButtonClick.cs) of using the
previous class. It does what is promises.

# Easy subscribable button

[Behaviour](https://github.com/WhateverDevs/Core/blob/master/Runtime/Ui/EasySubscribableButton.cs) that abstracts the
weird Unity button events so you can just subscribe to an action which is far more comfortable.

# Easy update text

[Behaviour](https://github.com/WhateverDevs/Core/blob/master/Runtime/Ui/EasyUpdateText.cs) that abstracts referencing to
a text mesh pro text so you just focus on changing the text.

# Display version on text

[Example](https://github.com/WhateverDevs/Core/blob/master/Runtime/Ui/DisplayVersionOnText.cs) of implementing the
previous behaviour, displays the app version on a Text mesh pro text.

# Hidable Ui Element

[Behaviour](https://github.com/WhateverDevs/Core/blob/master/Runtime/Ui/HidableUiElement.cs) to be used when you want to
hide a Ui without disabling its game object. You can use the behaviour directly or inherit from it.

# Hidable and subscribable button

[Behaviour](https://github.com/WhateverDevs/Core/blob/master/Runtime/Ui/HidableAndSubscribableButton.cs) that merges the
functionality of the easy subscribable button and the hidable ui element.