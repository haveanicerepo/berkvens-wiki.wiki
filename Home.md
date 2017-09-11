### Linked Validation

**1. Source/parent**
```HTML
<button class="js-linked-validation" data-validation-id="exampleId">When I click this, validate something else</button>
```

**2. Associate(s)**
```HTML
<p data-validation-parent="exampleId" data-validation-msg="Fill this out first"></p>
```

### Modal system

**Create the modal**
```HTML
<div class="modal" data-id="testModal">
    <button class="modal__close js-modal-close">
        <svg class="modal__close__icon"><use xlink:href="#close"></use></svg>
        <span class="modal__close__text">Sluiten</span>
    </button>
 
    <div class="modal__body">

    </div>
</div>
```

**Create the trigger**  
The data-modal-content is optional, and can be used to add dynamic content to the modal. Its value is json.
```HTML
<button class="button js-modal"
        data-modal-id="testModal"
        data-modal-content='{"title":"Test Modal", "inputId":1234}'>
    <span class="button__text">Show test modal</span>
</button>
```

**Add (optional) dynamic fields to modal**
```HTML
...
    <div class="modal__body">
        <!-- over here, the h2 tag will be filled with the title from the data-modal-content attribute -->
        <h2 class="js-modal-title"></h2>

        <!-- On input fields however, the value will be filled -->
        <input type="hidden" class="js-modal-inputId" />
    </div>
...
```

### Tooltip system
 tooltip system