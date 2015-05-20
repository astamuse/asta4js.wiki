## bootstrap

To start a Asta4js page, we need invoke the init method of a global object reference "Aj". Additionally, calling init at document ready is recommended.

    ```javascript
    $(function(){
      Aj.init(function($scope){
        ...
      });
    });
    
    ```

All the real logic should be placed inside the passed callback function in which we can get a scope reference which affords developers two abilities:

1. Attach a observable variable reference

        ```javascript
        Aj.init(function($scope){
          $scope.data = {};
        });
        ```

    In the above, we declared a reference "data" which can be observed.

1. Attach monitor handler on the observable references of current scope. There are two type of monitor handler, snippet binding handler or observing handler. The details will be explained later, a simple sample as following shows how we bind the $scope.data to a DOM element by css selector:

        ```javascript
        $scope.snippet("body")
              .bind($scope.data, "#value-preview");
        ```

## snippet binding

As shown at above example, we need to declare a snippet which can be used to bind data to DOM. Commonly, a snippet represents a DOM node retrieved by the given css selector and all the declared DOM binding css selector will be limited under the current snippet node.

## binding meta

As shown at above example, we call the bind method of snippet to declare the relation between javascript model and DOM element, the first argument of bind is the observe target variable reference, and the second argument is called as binding meta which exactly tells the framework how to do binding.

To show the complete image of binding meta, the following example is a bit of complicated, but you can find the simplified version in the next section.

To bind the $scope.data.value to the DOM element "input[name=input1]"

    ```javascript
    $scope.snippet("body")
          .bind($scope.data, {
            value: {
               // the binding target
              _selector: "[name=input1]",
              // how to render value to the target DOM
              _render: function(target, newValue, oldValue){
                target.val(newValue);
              },
              // respond the DOM value change to assign new value the $scope.data.value
              _register_dom_change : function(target, changeHandler, bindContext){
                target.keyup(function(){
                  var v = $(this).val();
                  changeHandler(v, bindContext);
                });
                return function(){
                  changeHandler(target.val(), bindContext);
                };
              }
            },
          });
    ```

As the comments in the above, basically, we use "_selector" to declare the target DOM element and "_render" to implement the real rendering logic, if we want 2-way binding, "_register_dom_change" can be utilized to monitor the DOM value change, the returned function of "_register_dom_change" will be used to forcely assign current DOM's value to the corresponding model by framework.

## simplified meta

The raw format of binding meta allows developers to customize arbitrary rendering/binding logic, but it is exactly not convenient, thus the simplified declaration can be used for most common cases.

    ```javascript
    $scope.snippet("body")
          .bind($scope.data, {
            value: [
              Aj.form({name: "input1"}),
              "#data-preview"
            ]
          });
    ```

Rather than a plain object, an array can be used to bind certain data in multiple ways. Aj.form() is a convenient api to help us declare 2-way binding for html form elements. Aslo a plain string causes the target value to be bound to the inner text of target element by treating the string as a css selector, of course, in 1-way, from model to DOM.

## attribute operation

Not only the inner text or value can be bound to model, but aslo the DOM's attribution can be bound too. The raw format for binding attribution operation is as following:

    ```javascript
    $scope.snippet("body")
          .bind($scope.data, {
            borderSize:{
              _selector: "#data-preivew",
              _attr_op: "[border=]"
            }
          });
    ```

Obviousely, the attribution operation binding can only be 1-way, from model to DOM. The possible operations are as following:

1. attribution value assign(by $.attr())

    [border=] : set the value of "border" of current DOM to the value of current model

2. style property value assign

    [style:width=] : set value of "width" of current DOM's style to the value of current model

3. css class switch
    
    [class:(blue|red)?] : switch to the matched class in the given list by the value of current model, if absent, all the class in the given list will be removed from the target DOM.    

4. css class on/off

    [class:current?] : add/remove the given class from current DOM by treating the value of current model as boolean.

5. property assign(by $.prop())

    [checked?] : set the given property of current DOM by treating the value of current model as boolean.

*See [the difference between $.attr() and $.prop()](http://api.jquery.com/prop/)*

## simplified attribute operation meta

As convenience, the _attr_op can be combined to _selector by "@>" separator.

    ```javascript
    $scope.snippet("body")
          .bind($scope.data, {
            border: "#target-table@>[border=]",
            width: "#target-table@>[style:width=]",
            color: "#target-table@>[class:(blue|red)?]",
            height: "#target-table@>[class:current?]",
            checked: "#check-box@>[checked?]",
          });
    ```

