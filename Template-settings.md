* `.json` file next to the template file
  *e.g.*
    ```
    pages/
      mypage.pug
      mypage.json
    ```

* Specifies settings local to the template
* Fields
  * `localized` (boolean) - Specifies if the field is localized

## Sample `mypage.json`
```json
{
  "keys": [
    ["title", { "localized": false }],
    ["date", { "localized": false }],
    ["tags", { "localized": false }],
    ["teaser", { "localized": false }],
    ["content1", { "localized": false }],
    ["image", { "localized": false }],
    ["content2", { "localized": false }]
  ]
}
```