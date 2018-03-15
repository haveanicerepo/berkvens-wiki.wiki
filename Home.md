## Linked Validation

When this button is clicked, it triggers the following actions:
- Gets all associated DOM elements via 'data-validation-parent="[data-validation-id]"'
- Checks to see if any of them are empty, if so:
    - Each element that is empty gets an individual error message
    - The trigger's other event handlers are removed

### To use this:
**1. Source/parent**  
```HTML
<button class="js-linked-validation" data-validation-id="exampleId">When I click this, validate something else</button>
```

**2. Associate(s)**  
```HTML
<p data-validation-parent="exampleId" data-validation-msg="Fill this out first"></p>
```

_An example_ where this is used, is on the button to activate the configurator for a plot. Before the contractor can activate it, it checks to see if the closing date has been filled out.

## Modal system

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

## Tooltip system
 tooltip system

## Editable content strings
```HTML
<div class="editable">
    <h2 class="editable__label">Naam:</h2>
    <span id="styleName-1" class="editable__text heading-2 heading-2--light">Puur</span>
    <button class="editable__button link js-change-content"
        type="button"
        data-editable-ajax="/Contractor/Contractor/TestingAjax"
        data-editable-target="styleName-1"
        data-editable-save="Opslaan"
        data-editable-maxlength="30">
            Wijzig
    </button>
</div>
```