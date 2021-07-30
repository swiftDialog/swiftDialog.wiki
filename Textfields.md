**(New from v1.5.0)**

The `--textfield` option let you specify an area where the user can enter in some text before dismissing the dialog

It takes a parameter as text and uses that parameter as the textfield label both in the dialog UI and in reporting output

The results are sent to stdout when dialog exits in the following format:

`<textfield text> : <user input>`

or if using the `--json` option to enable json output:

```json
{
"<textfield text>" : "<user input>"
}
``` 

## Examples

If using the following dialog:

`dialog --textfield "Textfield 1"`

Will display the following dialog:

<img width="932" alt="image" src="https://user-images.githubusercontent.com/3598965/127644463-bbfc677b-82ee-46b0-9505-57ce42e65c17.png">

The user enters in a response:

<img width="932" alt="image" src="https://user-images.githubusercontent.com/3598965/127645381-d84de1a7-8bf5-4448-b717-efbbc99b7f9e.png">

which will result in the following output:

`Textfield 1 : This is what the user entered`

or when using `--json`

```json
{
"Textfield 1" : "This is what the user entered"
}
```

## Additional Textfields

Multiple textfields can be specified by adding additional `--textfield` options when calling dialog

e.g. `dialog --textfield "Textfield 1" --textfield "Textfield 2"`

<img width="932" alt="image" src="https://user-images.githubusercontent.com/3598965/127644534-8295a49c-0bd0-47d6-a4c2-4c1515143272.png">

You can specify up to 8 textfields. Each textfield will output as a seperate field in the output.

Example:

`dialog --textfield "First Name" --textfield "Surname" --textfield "Age" --textfield "Favourite Colour"`

results in the following output:

```
First Name : Joe
Surname : Bloggs
Age : 32
Favourite Colour : Red
```

`--json`
```json
{
"First Name" : "Joe",
"Surname" : "Bloggs",
"Age" : "32",
"Favourite Colour" : "Red"
}
```

