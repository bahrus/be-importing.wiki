*be-importing* also contains special utilities to help turn HTML that is optimized for above-the-fold streaming, and turning it into something that can scale repeatedly in an optimized way.

Say our streaming HTML looks as follows:

```html
<ways-of-science itemscope>
    <carrot-nosed-woman></carrot-nosed-woman>
    <a-duck></a-duck>
    <template 
        be-switched='
            On when ~carrotNosedWoman::weight-change equals ~aDuck::molting.
     '>
        <div>A witch!</div>
        <div>Burn her!</div>
    </template>
</ways-of-science>
```

Say this fragment needs to repeat thousands of times on the page.  This is where custom elements shine, due to their use of templates.  

But my performance measurements indicate that cloning a template within a template is slower than extracting out the contents of the template, and cloning the "freeze-dried" template with stubs that reference the template as needed.  This is something that the [blow-dry](https://github.com/bahrus/blow-dry) package helps with.

Of less significance, but still something to consider, are the behavior/enhancement "custom attributes" that adorn certain elements, such as the be-switched attribute.

While not huge in size, it does still contain quite a bit of information that needs to be unpacked by the enhancement.

Doing so repeatedly, for thousands of instances is wasteful.  So what this package provides is a way to look at 