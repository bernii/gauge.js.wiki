If you want to display the value of the gauge in text alongside the visual gauge (like on the homepage) follow these steps.

Start with a basic gauge.

### First

Add an empty HTML element which will hold the gauge value. This could be a paragraph tag, a div, a span, or anything. Give this element an id.
`<span id="gauge-value"></span>`

### Second

Now add a line of code when you're instantiating the gauge. We want to call the `setTextField` method and pass it the ID of the element we created in step 1.
`gauge.setTextField(document.getElementById("gauge-value"));`

You may also add the precision of the value by adding a whole number precision of digits to report after the period.  EG: 3.55 = 2, or 3.999 = 3
`gauge.setTextField(document.getElementById("gauge-value"), 2);`

Note. We're assuming you when you created a new Gauge object that you saved it into a variable called `gauge`

### Third

You're done!