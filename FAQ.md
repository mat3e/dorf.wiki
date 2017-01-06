## What are the biggest advantages of this lib?
_Domain Object Reactive Forms_ provides a consistent way of handling dynamic forms. Each field is a separate component, with HTML template and `field metadata` as an input parameter. There is no need for defining `metadata`. It is enough to provide `field definition`. Then the extension of `AbstractDorfDetailsComponent` is basically all you need for having a fully functional _reactive form_.

## Why `DorfMapper` is not an `@Injectable()` service?
The aim of the library was to minimize the development effort and make as many things as possible behind the scenes. `Mapper` is created by default, inside `AbstractDorfDetailsComponent`. This class is not a real component, so DI mechanism would not work. Then all the subclasses of `AbstractDorfDetailsComponent` (in theory there should be one for each _Domain Object_) would have to include `DorfMapper` as a parameter and pass it to parent's constructor.

## How to provide HTML for `AbstractDorfDetailsComponent`?
Example form HTML is defined in the library. It bases on OoTB directives, like `dorf-input`, `dorf-select` and `dorf-radio`. The name of the file is `dorf-details.view.html`. Easiest things to do:

* Using a copy of the file content (as shown in the online examples).
* Referencing this file in the components (`templateUrl: "../../node_modules/dorf/src/dorf-details.view.html"`).
* Writing npm script for copying the file into a different directory and then the usage of this copy (as shown in the repository examples).

    ```json
    "scripts": {
        "start": "npm run prepare && tsc && concurrently \"tsc -w\" \"lite-server\" ",
        "prepare": "copyfiles -f ./node_modules/dorf/src/dorf-details.view.html app/"
  },
    ```