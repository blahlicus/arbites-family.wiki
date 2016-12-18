# How to Use Tap Dance

For our tutorial over here, we will create a tap dance key that outputs 1 with i keypress, 2 with 2 keypresses, and 3 with 3 keypresses on a Diverge TM as an example.

To create a new tap dance key, follow the steps below:

* Plug in your Animus device.
* (Optional) Plug in another keyboard.
* Launch Arbites, a new window like this should appear:

![Arbites Screenshot](https://github.com/blahlicus/arbites-family/wiki/arbites-main-main-empty.PNG)

* Select "Select Device" and then select your device.


![Arbites Screenshot](https://github.com/blahlicus/arbites-family/wiki/arbites-select-device.PNG)
![Arbites Screenshot](https://github.com/blahlicus/arbites-family/wiki/arbites-select-device-2.PNG)

* A keyboard with the physical layout of your keyboard should appear.
* Following the [How to Rebind Keys](https://github.com/blahlicus/arbites-family/wiki/How-to-Rebind-Keys) guide, rebind one of your keys to `tapdance0` by using the Key Menu.

![Arbites Screenshot](https://github.com/blahlicus/arbites-family/wiki/arbites-tapdance-key.PNG)

* The above has assigned `tapdance0` to one of the keys on the keyboard, now we could specify what `tapdance0` does by selecting "Edit Tap Dance," then selecting `tapdance0` from the list of choices.

![Arbites Screenshot](https://github.com/blahlicus/arbites-family/wiki/arbites-select-tapdance.PNG)

* A new window should now pop up, in this example, we will create a tap dance key that outputs 1 with i keypress, 2 with 2 keypresses, and 3 with 3 keypresses, so we will press the "Add Key" button 3 times, after pressing the button 5 times, resize the window appropriately.

![Arbites Screenshot](https://github.com/blahlicus/arbites-family/wiki/arbites-tapdance-edit.PNG)

* Macros run from left to right, the keys act like ordinary keys as if you are editing them on a virtual keyboard, so to change one of the keys, simply click on the key and press a key on your physical keyboard or utilise the key menu like you would with the virtual keyboard.

![Arbites Screenshot](https://github.com/blahlicus/arbites-family/wiki/arbites-macro-edit-3.PNG)

* Once you are done adding keys to the macro, you may press "Save."

* Now we may wish to save our layout (which includes the macro) by pressing "Save Layout," Afterwards, we could upload the layout by selecting the appropriate port number and pressing "Apply."

### In-depth macro creation

This section contains some tips on advanced macro creation.

* The macro system in animus separates "key downs" from "key ups," and performs a "release all keys" action at the end of the macro, to toggle between a "key down" and "key up" mode, simply press the button on the lower right corner of the macro button. (see screenshot below)

![Arbites Screenshot](https://github.com/blahlicus/arbites-family/wiki/arbites-macro-state.PNG)

* Whilst animus macros could contain 8 keys per macro, it could not perform 8 keypresses simultaneously whilst running in 6KRO mode, to utilise 8 keys, animus must be running in NKRO mode.
* Animus macros are capable of pressing other macro keys, this means you could link multiple macros together like screenshotted below: (the example below will output "1234567890")


![Arbites Screenshot](https://github.com/blahlicus/arbites-family/wiki/arbites-macro-link.PNG)
![Arbites Screenshot](https://github.com/blahlicus/arbites-family/wiki/arbites-macro-link-2.PNG)


* **Whilst animus macros could link to other macros, do watch out on the dangers of the macro loop, if for example `macro0` ends with `macro1` and `macro1` ends with `macro0`, then it will cause your device to keep loop typing non-stop, making it virtually impossible to reset the device without major pains.**
