### rootApp
    - routes - all about routing / private or public route 
    - app.js which is the root application component

### Assets 
    - all about css and image or future assets like fonts and etc.
     * CSS 
       ```
       - components
         -- usable styles

       - modules
         -- Pages or modules styles

       - partials
         -- variables -> all about branding, example color scheme, font or etc.
         -- global -> global styles example: .text-primary { ... }
         -- utils
         -- helpers

       - styles.scss
         -- css root file.
       ```

### Components
    - dumb components

### Modules
    - smart components

### hoc
    - higher order components

### Stores
    -  all about handling our application state in redux which is actions and reducers
       * actions - compose of action creators and epics ( epics - request actions )
       * reducers - compose of reducers and model ( model or initial state)

### Common
    * config - application configuration
      example: application environment of development, production and testing or something.

    * constants - something not change or static
      example: company number, company email, API endpoints, headers in request and etc.

    * utils - application utility and helpers function
      example: ellipsis, methods, validations and etc

   