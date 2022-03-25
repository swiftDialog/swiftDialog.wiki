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

## Textfields Properties (v1.10+)

Textfields can have one or more of three properties:

 - `secure`
 - `required`
 - `prompt` (only available in macOS 12+)

#### Secure

`secure` creates a field that hides the input as it is being typed. A lock icon indicates a field has this property.

_as a note of caution, if using a secure field to accept passwords, be aware that the entered string will still appear in cleartext when returned to stdout_ 

![image](https://user-images.githubusercontent.com/3598965/159697347-e1c5d102-2064-4f8d-a767-a17ef0ed6c7e.png)

#### Required

`required` creates a field that must be filled in before swiftDialog will exit. If a field is not filled, a highlight will appear indicating which field(s) require input. The title will be appended with an `*` character and the text `Required fields` will appear as a subtext to the list of text fields.

![image](https://user-images.githubusercontent.com/3598965/159698383-db0647f3-ddbd-43cf-ac85-78814cf0c070.png)


![image](https://user-images.githubusercontent.com/3598965/159698462-a9199a76-4bcf-4825-908c-48845a6c6cb2.png)

#### Prompt

`prompt="<prompt_text>` will inset some prompt text into the textfield. This text is not returned to stdout and disappears once you start typing in the text field area

![image](https://user-images.githubusercontent.com/3598965/159698757-80fb613e-05e9-461a-a257-c18c6630520e.png)

** Prompt text is macOS 12 only and is not supported on secure fields.


### Use

The added properties are optional and can be invoked on the command line by separating the properties with a comma (no spaces). For example:

`--textfield <field_label>,secure,required,prompt="<promt_text>"`

or in json with:

```json
{
  "textfield" : [
    {"title" : "<field_label>", "secure" : true, "required" : true, "prompt" : "<prompt_text>" }
  ]
}
```

 
