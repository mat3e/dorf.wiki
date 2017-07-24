## Library Keywords
* _Domain Object_ - basically every object for which we want to create a form. Usually forms are created for the _main_ objects for the application pieces. And those pieces are often called _domains_.
* _Reactive Form_ - [Dynamic or Model-driven Form](https://angular.io/docs/ts/latest/cookbook/dynamic-form.html).
* _FieldComponent_ - DORF representation of a form field. E.g. `DorfSelectComponent`, `DorfInputComponent`. Built from _FieldMetadata_.
* _FieldMetadata_ - object which is used by _FieldComponent_. It also exposes [FormControl](https://angular.io/docs/ts/latest/api/forms/index/FormControl-class.html).
* _FieldDefinition_ - object which specifies e.g. label and validator for the form field. _FieldDefinition_ is provided by a dev and converted later to _FieldMetadata_.
* _Mapper_ - `DorfMapper` which converts `PropertiesToDorfDefinitionsMap` from a concrete _Domain Object_ into the array of _FieldMatadata_ objects, which are the future reactive form.


## API Documentation
[Generated documentation](https://mat3e.github.io/dorf/api/)


## DORF

**Definition** _<-mapper->_ **Metadata** _<->_ **Field** _<->_ **Form**