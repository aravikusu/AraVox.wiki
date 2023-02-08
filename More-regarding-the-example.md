How you display and use the information that AraVox generates is up to you, but there is an included example usage to help. It is simple and only accounts for general use, but showcases a possible flow.

The included example has two nodes that are important to it: an AraVoxController, and a Textbox which is a MarginContainer.

The TextBox has two exported variables: `name_label`, which is a RichTextLabel where we put the speaker's name, and `text_box_content`, where we put the actual message content.

Upon finished generation of the script, AraVoxController emits the `script_generation_finished` signal. This signal also includes the dictionary that AraVox generated. This is connected to the MarginContainer called `TextBox`.

On runtime, the following occurs:
Example.gd's `_ready()` tells the AraVoxController to generate the script. Upon being generated, the signal `script_generation_finished` is emitted, which is received by the Textbox. It then assigns the script and choices to their respective variables, and calls `advance_line`.

`advance_line` has most of the logic in it. it checks if we're currently in a branch, properly sets text to the `name_label` and `text_boxt_content_label`, and then calls `check_choices` to see if there are any choices on this line.

`check_choices` simply checks if the current line and branch combo has a choice, and then fills the `ChoiceBox` node with `ChoiceLabels`.

There are some input things, but I feel like those are relatively self-explanatory as to what they accomplish.