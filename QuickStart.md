### Want to create a form field for object's property?
1. Create  `DorfFieldDefinition` which contains info about a label, validators and more (e.g. type of the input field).
    ```javascript
    get nameDefinition(): DorfInputDefinition {
        return {
            label: "Name",
            validator: Validators.required,
            type: "text"
        };
    }
    ```

2. Create _Component_ which extends `AbstractDorfDetailsComponent` and uses a template similar to _details.view.html_ from the library (or even directly _details.view.html_).
    ```javascript
    @Component({
        templateUrl: "../../dorf/details.view.html"
    })
    export class ExampleComponent extends AbstractDorfDetailsComponent<ExampleModel> implements OnInit
    ```

3. Inside your _Component_ override `getDomainObject` method for returning a domain object:
    ```javascript
    protected getDomainObject(): ExampleModel {
        return this.model;
    }
    ```
and `getFieldDefinitions` method for returning _propertyName-fieldDefinition_ map for your object:
    ```javascript
    protected getFieldDefinitions(): DorfPropertiesToDefinitionsMap<ExampleModel> {
        return {
            "name": this.model.nameDefinition
        }
    }
    ```

4. Call `super.ngOnInit();` inside your Component's `ngOnInit` method.

5. You are done! Enjoy your _Reactive Form_.
