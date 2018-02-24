Please, don't use 
### "Actions", "Common", "Components", "Images", and "Modules" 

in folder and file names, Why? We used this name in alias in webpack for us to easy import our "Actions", "Common", "Components", "Images", and "Modules"
example:
  ### importing Actions
  ```
   // hard way
   import todoAction from '../../stores/actions/todoAction';
   // easy way
   import todoAction from 'Actions/todoAction';
  ```

  ### importing Components
  ```
   // hard way
   import todoComponent from '../../Component/todoComponent ';
   // easy way
   import todoComponent from 'Component/todoComponent ';
  ```

  ### importing Images
  ```
   // hard way
   import logo from '../../Assets/images/icon/logo.png';
   // easy way
   import logo from 'Images/icon/login.png';
  ```
  
  and same with Common, Modules.