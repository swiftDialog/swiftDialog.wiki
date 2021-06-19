(New in v1.2.0)

Dialog has the ability to take a list of values and display them as a dropdown with optional default selection.

![image](https://user-images.githubusercontent.com/3598965/122634936-5df07680-d124-11eb-863d-1ce7cebd3399.png)

## How to Use

```
--selecttitle <text>
            Title for dropdown selection

--selectvalues <text><csv>
            List of values to be displayed in the dropdown, specivied in CSV format
            e.g. "Option 1,Option 2,Option 3"

--selectdefault <text>
            Default option to be selected (must match one of the items in the list)

            If specified, the selected option will be sent to stdout in two forms:
              SelectedOption - Outputs the text of the option seelcted
              SelectedIndex  - Outputs the index of the option selected, starting at 0

              example output:
                SelectedOption: Option 1
                SelectedIndex: 0

            Output of select items is only shown if Dialog's exit code is 0
```

Values are specified in CSV format and passed in using the `--selectvalues` command line option
e.g. `--selectvalues "Option 1,Option 2,Option 3,Option 4, Option 5"`

![image](https://user-images.githubusercontent.com/3598965/122635303-6053d000-d126-11eb-94f1-6950f0e3d43e.png)

A label can be given to the list with the `--selecttitle` command line option.
e.g. `--selecttitle "Select an Option"`

![image](https://user-images.githubusercontent.com/3598965/122635336-9ee98a80-d126-11eb-8839-f859eb19688e.png)

The default option cen be set using the `--selectdefault` command line option
e.g. `--selectdefault "Option 4"`

![image](https://user-images.githubusercontent.com/3598965/122635358-c2143a00-d126-11eb-80b2-475a62b6ed9a.png)

If a default value is _not_ specified, and the user does not select an item from the list, no output is given.

## Output

Dialog will output the user selected value (or default value if given and the user selects no value) to `stdout` on exit. This output can be parsed by a script and acted on accordingly.

There are two lines in the output.
* The first line is the text of the list item and will be output as `SelectedOption: <text of item>`
* The second line is the index of the item selected and will be in the format `SelectedIndex: <index of item>`

The index starts at `0` so if the third item in the list is selected, the output of `SelectedIndex` will be `SelectedIndex: 2`

## Example reading output

given the following output:
```
SelectedOption: Option 4
SelectedIndex: 3
```

pass through grep and awk to obtain the value you want to process

` | grep "SelectedOption" | awk -F ": " '{print $NF}'`

or

` | grep "SelectedIndex" | awk -F ": " '{print $NF}'`
