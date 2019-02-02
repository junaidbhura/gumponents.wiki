![select-image](https://user-images.githubusercontent.com/2512525/52124683-f41dc200-2679-11e9-8466-485d7e4b7d27.gif)

This component is used to select an image within the editor. It provides an easy to use interface to select and remove an image.

## Usage

```js
import { SelectImage } = gumponents.components;

...

attributes: {
	image: {
		type: 'string',
	},
},

...

<SelectImage
	image={ image }
	placeholder="Choose an image"
	size="full"
	onChange={ image => setAttributes( { image } ) }
/>
```

## Props

#### value

The selected image ID for this control.

* Type: `Array`
* Required: Yes

#### size

The thumbnail size name of the image.

* Type: `String`
* Required: No

#### placeholder

Placeholder text value.

* Type: `String`
* Required: No

#### onChange

A function that receives the values of the control.

* Type: `Function`
* Required: Yes