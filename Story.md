## Story
* To compile JavaFX and run JavaFX need to setup seprately
    * To compile JavaFX needs import lib
    * To run JavaFx need ```javac --module-path %PATH_TO_FX% --add-modules javafx.controls <ClassName>.java```
    
* JavaFX LabeledText get fired while clicking the button
    * use "onAction" instead of "onMouseClicked"
