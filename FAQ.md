## How to deal with form HTML?
Example form HTML is defined in the library. It bases on OoTB directives, like `dorf-input`, `dorf-select` and `dorf-radio`. The name of its file is `dorf-details.view.html`. Easiest things to do:

* Using a copy of the file content (as shown in the online examples).
* Referencing this file in the components (`templateUrl: "../../node_modules/dorf/src/dorf-details.view.html"`).
* Writing npm script for copying the file into a different directory and then the usage of the shorter url (as shown in the repository examples).

    ```json
    "scripts": {
        "start": "npm run prepare && tsc && concurrently \"tsc -w\" \"lite-server\" ",
        "prepare": "copyfiles -f ./node_modules/dorf/src/dorf-details.view.html app/"
  },
    ```