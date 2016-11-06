### Library Keywords
* _Domain Object_ - basically every object for which we want to create a form. Usually forms are created for the _main_ objects from the parts of the application. And those parts are often called domains.
* _Reactive Form_ - [Dynamic or Model-driven Form](https://angular.io/docs/ts/latest/cookbook/dynamic-form.html)
* _FieldComponent_ - DORF representation of a form field. E.g. `DorfSelectComponent`, `DorfInputComponent`. Those components consume _FieldMetadata_ which is mapped from _FieldDefinition_.
* _FieldDefinition_ - object which specifies e.g. label and validator for the form field. _FieldDefinition_ is used as a value in `PropertiesToDorfDefinitionsMap`, which allows conversion to _FieldMetadata_.
* _FieldMetadata_ - object which is consumed by _FieldComponent_. It allows also the creation of the form, thanks to `formControl()` getters, which returns [FormControl](https://angular.io/docs/ts/latest/api/forms/index/FormControl-class.html).
* _Mapper_ - `DorfMapper` or its subtype which converts `PropertiesToDorfDefinitionsMap` for a concrete _Domain Object_ into the array of _FieldMatadata_ objects, which are the future form.