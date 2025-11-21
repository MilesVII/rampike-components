# Rampike Components
A collection of custom elements

## Examples
### tabs
```html
<!-- tab handle -->
<ram-tab-button for="example-tabs" tab="one" tab-active="true">tab 0</ram-tab-button>
<ram-tab-button for="example-tabs" tab="two">tab 1</ram-tab-button>
<ram-tab-button for="example-tabs" tab="three">tab 2</ram-tab-button>
<!-- a container. requires id and tab to be set -->
<ram-tabs id="example-tabs" tab="one">
	<!--a tab-->
	<ram-tab key="one">
		first tab
	</ram-tab>
	<ram-tab key="two">
		another tab
	</ram-tab>
	<ram-tab key="three">
		a tab
	</ram-tab>
</ram-tabs>
```
### radio
a radio selector with optional animated slider. TODO: use regular input element

```html
<!--ram-radio defines a CSS variable --option-count-->
<ram-radio id="example-radio" value="one">
	<ram-radio-slider></ram-radio-slider>
	<ram-radio-option key="one">one</ram-radio-option>
	<ram-radio-option key="two">two</ram-radio-option>
</ram-radio>
```

```css
ram-radio {
	padding-block: 4px;
	display: grid;
	grid-template-columns: repeat(var(--option-count), 1fr);
	gap: 4px;
	outline: 2px solid red;
	border-radius: 4px;
}
ram-radio-slider {
	transition: all ease 1s;
	background-color: red;
	border-radius: 4px;
}
```

### pagination
```html
<rampike-pages id="example-pages" page="0" distance="3" pagecount="20"></rampike-pages>
```
emits a "pick" event
```ts
pagination.addEventListener("pick", ({ detail }): CustomEvent => console.log(detail.page));
```

### modal
a wrapper for a dialog with convenient backdrop filter. initialized as dialog+form folded inside, doesn't use shadow DOM

```html
<ram-modal id="chat-menu">
	<div>a popup, dropdown, whatever</div>
</ram-modal>
```

```css
ram-modal dialog {
	width: 100%;
	height: auto;
	max-width: none;
	max-height: none;
	border: none;
	padding: 0;
	margin: 0;
	background: transparent;
	backdrop-filter: blur(3px);
	outline: none;
}
ram-modal dialog>form {
	display: flex;
	margin: auto;
	width: fit-content;
	min-width: 80vw;
	max-height: 80vh;
	overflow-y: scroll;
	position: absolute;
	left: 50%;
	top: 50%;
	transform: translate(-50%, -50%);

	flex-flow: column nowrap;
	gap: 8px;
	padding: 8px;

	background: gray;
	border-radius: 8px;
}
```
