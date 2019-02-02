![file-control](https://user-images.githubusercontent.com/2512525/52123616-9c318c00-2676-11e9-910e-15daf6e144da.gif)

## Usage

```js
import { FileControl } = gumponents.components;

...

attributes: {
	file: {
		type: 'object',
		default: null,
	},
},

...

<FileControl
	label="Choose file"
	selectLabel="Choose video"
	removeLabel="Remove this video"
	onChange={ file => setAttributes( { file: file ? { id: file.id, name: file.filename } : null } ) }
	value={ file ? file.id : null }
/>
```

## Props

#### label

The label for the control.

* Type: `String`
* Required: No

#### help

The help text for the control.

* Type: `String`
* Required: No

#### selectLabel

The label for the select button.

* Type: `String`
* Required: No

#### removeLabel

The label for the remove button.

* Type: `String`
* Required: No

#### value

The selected file ID for this control.

* Type: `Array`
* Required: Yes

#### onChange

A function that receives the values of the control.

* Type: `Function`
* Required: Yes