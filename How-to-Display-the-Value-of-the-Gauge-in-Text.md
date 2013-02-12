If you want to display the value of the gauge in text alongside the visual gauge (like on the homepage) follow these steps.

Start with a basic gauge.

### First

Add an empty HTML element which will hold the gauge value. This could be a paragraph tag, a div, a span, or anything. Give this element an id.
`<span id="gauge-value"></span>`

### Second

Now add a line of code when you're instantiating the gauge. We want to call the `setTextField` method and pass it the ID of the element we created in step 1.

`gauge.setTextField(document.getElementById("preview-textfield"));`

Note. We're assuming you when you created a new Gauge object that you saved it into a variable called `gauge`

### Third

You're done!