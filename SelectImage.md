![select-image](https://user-images.githubusercontent.com/2512525/53619432-5220d380-3c3f-11e9-8a93-d0504d9fc9ee.gif)

This component is used to select an image within the editor. It provides an easy to use interface to select and remove an image.

## Usage

```js
import { SelectImage } = gumponents.components;

...

attributes: {
	image: {
		type: 'object',
		default: null,
	},
},

...

<SelectImage
	image={ image }
	placeholder="Choose an image"
	size="full"
	onChange={ ( image, media ) => {
		setAttributes( { image: null } ); // The block editor doesn't update objects correctly? 🤷‍♂️
		setAttributes( { image } );
	} }
/>
```

## Props

#### image

The original saved image object attribute.

* Type: `Object`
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

A function that receives the values of the control. It returns an object, which needs to be saved as is. This object can also be used in conjunction with the `<Img />` component.

* Type: `Function`
* Required: Yes