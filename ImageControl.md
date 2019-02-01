![image-control](https://user-images.githubusercontent.com/2512525/52124187-583f8680-2678-11e9-8119-fbf842b88848.gif)

## Usage

```js
import { ImageControl } = gumponents.components;

<ImageControl
	label="Choose image"
	selectLabel="Choose image"
	removeLabel="Remove this image"
	size="thumbnail"
	value={ file ? parsedFile.id : null }
	onChange={ ( image, media ) => setAttributes( { image: image ? JSON.stringify( { id: image.id, url: image.src } ) : null } ) }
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

#### size

The thumbnail size name of the image.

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