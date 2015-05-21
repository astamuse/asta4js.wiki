- [_form](#_form)
- [_option and Aj.optionBind](#_option-and-ajoptionbind)
- [Aj.form](#ajform)

As being suggested in the starting sample, we can declare "\_register\_dom\_change" to register DOM change observing, which is the standard way to declare 2-way binding. 

Since most cases of 2-way binding are to observe traditional html form elements, a "\_form" extension can be used to declare form element related binding and there is also a high level api "Aj.form()" to help developers to declare \_form binding easier.

## _form

The raw \_form format is as following:

```javascript
$scope.snippet("body")
      .bind($scope.data, {
        age : {
          _form : {
            _name : "age",
            _default_change_event : "change",
            _extra_change_events : ["keyup", "blur", "click"]
          }
        }
      });
```

- \_name
    
    Assign a css selector "[name=xxx]" to "\_selector". if absent, the current property name will be treated as name.

- \_default\_change\_event
    
     A string value that suggests which event the framework should bind to DOM to handle the user input change. If  absent, "click" is as default for "input[type=checkbox]" and "input[type=radio]", "change" is as default for others.

- \_extra\_change\_events
    
    A array value that suggests extra events that the framework should bind to DOM and will be treated as empty if absent.
 
# _option and Aj.optionBind

There are 3 types of form elements ("select", "input[type=checkbox]" and "input[type=radio]") requiring option data. 


The following sample shows how to bind $scope.dataOption.bloodTypes as option of "select[name=bloodType]":

```javascript
$scope.dataOption = {
  "bloodTypes":["A", "B", "AB", "O"]
};

$scope.snippet("body")
      .bind($scope.data, {
        bloodType : {
          _form : {
            _option: {
              _var_ref : $scope.dataOption,
              bloodTypes : {}
            }
          }
        }
      });
```

The _var_ref is the observable reference root just as the binding root $scope.data, then we also says that bind the "bloodTypes" as option, here we follow the default binding by a empty object definination.

For checkbox and radio, things become a little bit complicated, the following sample shows how to bind $scope.dataOption.genders as option of "input[type=checkbox]\[name=bloodType]":

```javascript
$scope.dataOption = {
  "genders":[
    {
        "value": 0,
        "text": "female"
    },
    {
        "value": 1,
        "text": "male"
    }
  ]
}

$scope.snippet("body")
      .bind($scope.data, {
        sex : {
          _form: {
            _option:{
              _var_ref : $scope.dataOption,
              genders: {
                _duplicator: ".x-sex-group"
              }
            }
          }
        }
      });
```

We need to declare a "\_duplicator" to tell the framework how to generate the duplicated "input[type=checkbox]" elements which is usually contains a pair of input and label element. In this sample, the option data $scope.dataOption.genders is an array of object rather than primitive value, Asta4j will treat the value field as the value(of the input element) and text field as the display text(the inner text of label).

More complicated value/text retrieving can be performed by customized "\_value"/"\_text" function, the following sample shows how to bind $scope.dataOption.languages as option of "input[type=radio]\[name=language]" and also retrieve the value/text in customization:

```javascript
$scope.dataOption = {
  "languages": [
    {
      code: "en",
      name: "English"
    }, 
    {
      code: "ja",
      name: "Japanese"
    }
    {
      code: "zh", 
      name:"Chinese"
    }
  ]
}

$scope.snippet("body")
      .bind($scope.data, {
        language : {
          _form : {
            _option: {
              _var_ref : $scope.dataOption,
              languages:{
                _duplicator: ".x-lang-group"
                _item: {
                  _value: function(v){
                    return v.code;
                  },
                  _text: function(v){
                    return v.name;
                  }
                }
              }// end languages
            }//end _option
          }//end _form
        }
      });
```

Finally, there is a helper api "Aj.optionBind" which can make the above binding a little bit simpler:

```javascript
$scope.snippet("body")
      .bind($scope.data, {
        bloodType : {
          _form : {
            _option: Aj.optionBind($scope.dataOption, "bloodTypes")
          }
        }
        sex : {
          _form: {
            _option: Aj.optionBind($scope.dataOption, "genders", ".x-sex-group")
          }
        },
        language : {
          _form : {
            _option: Aj.optionBind($scope.dataOption, {
              languages:{
                _duplicator: ".x-lang-group"
                _item: {
                  _value: function(v){
                    return v.code;
                  },
                  _text: function(v){
                    return v.name;
                  }
                }
              }// end languages
            })//end _option
          }//end _form
        }
      });
```


## Aj.form

Aj.form accepts up to three arguments.

- ()
    
    If no argument is specified, a meta object of an empty "_form" will be returned.

    ```javascript
    $scope.snippet("body")
          .bind($scope.data, {
            age: Aj.form()
          });
    ```

    is as the same as:

    ```javascript
    $scope.snippet("body")
          .bind($scope.data, {
            age: {
              _form: {}
            }
          });
    ```

- (target)
    - string
    - object
- (target, event)
- (target, defaultChangeEvent, extraChangeEvent)
